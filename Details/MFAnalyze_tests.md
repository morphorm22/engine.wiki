Start testing: Oct 11 09:38 MDT
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runPlatoMathHelpersUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.13e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest ... [Passed] (0.00706 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_Rect_UnitTest ... [Passed] (3.93e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_Rect2_UnitTest ... [Passed] (6.25e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_is_same_UnitTest ... [Passed] (2.82e-05 sec)
4. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect_UnitTest ... [Passed] (0.000139 sec)
5. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_1_UnitTest ... [Passed] (9.74e-05 sec)
6. PlatoAnalyzeUnitTests_PlatoMathHelpers_SortColumnEntries_UnitTest ... [Passed] (0.00512 sec)
7. PlatoAnalyzeUnitTests_PlatoMathHelpers_ToFromFull_UnitTest ... [Passed] (0.00973 sec)
8. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_2_UnitTest ... 
 pth::is_same(tMatrixAB->rowMap(), tSlowDumbMatrixAB->rowMap()) = 1 == true : passed
 pth::is_equivalent(tMatrixAB->rowMap(), tMatrixAB->columnIndices(), tMatrixAB->entries(), tSlowDumbMatrixAB->columnIndices(), tSlowDumbMatrixAB->entries()) = 0 == true : FAILED ==> /projects/MFNT_Morph/analyze/unit_tests/PlatoMathHelpersTest.cpp:428
 [FAILED]  (0.00999 sec) PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_2_UnitTest
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMathHelpersTest.cpp:412
 
9. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMinusEqualsMatrix_UnitTest ... [Passed] (0.00306 sec)
10. PlatoAnalyzeUnitTests_PlatoMathHelpers_GetDataAsNonBlock_UnitTest ... [Passed] (1.7e-05 sec)
11. PlatoAnalyzeUnitTests_PlatoMathHelpers_RowSum_UnitTest ... [Passed] (7.84e-06 sec)
12. PlatoAnalyzeUnitTests_PlatoMathHelpers_InverseMultiply_1_UnitTest ... [Passed] (6.99e-06 sec)
13. PlatoAnalyzeUnitTests_PlatoMathHelpers_InverseMultiply_2_UnitTest ... [Passed] (6.06e-06 sec)
14. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbRowSummedInverseMultiply_UnitTest ... [Passed] (2.09e-05 sec)
15. PlatoAnalyzeUnitTests_PlatoMathHelpers_RowSummedInverseMultiply_UnitTest ... [Passed] (1.04e-05 sec)
16. PlatoAnalyzeUnitTests_PlatoMathHelpers_CondenseMatrix_1_UnitTest ... [Passed] (0.000184 sec)
17. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbMatrixMinusMatrix_1_UnitTest ... [Passed] (2.64e-05 sec)
18. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbMatrixMinusMatrix_2_UnitTest ... [Passed] (2.35e-05 sec)
19. PlatoAnalyzeUnitTests_PlatoMathHelpers_VectorTimesMatrixPlusVector_UnitTest ... [Passed] (1.27e-05 sec)
20. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMinusMatrix_1_UnitTest ... [Passed] (4.02e-05 sec)
21. PlatoAnalyzeUnitTests_PlatoMathHelpers_InvertLocalMatrices_UnitTest ... [Passed] (3.87e-05 sec)
22. PlatoAnalyzeUnitTests_PlatoMathHelpers_ConditionalExpression_UnitTest ... [Passed] (7.66e-06 sec)
23. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixTimesVectorPlusVector_UnitTest ... [Passed] (0.00342 sec)
24. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_3_UnitTest ... [Passed] (0.000142 sec)
25. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect2_UnitTest ... [Passed] (0.000158 sec)
26. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect3_UnitTest ... 
 pth::is_same(tMatrixB1A1->rowMap(), tSlowDumbMatrixB1A1->rowMap()) = 1 == true : passed
 pth::is_equivalent(tMatrixB1A1->rowMap(), tMatrixB1A1->columnIndices(), tMatrixB1A1->entries(), tSlowDumbMatrixB1A1->columnIndices(), tSlowDumbMatrixB1A1->entries()) = 1 == true : passed
 pth::is_same(tMatrixA1B3->rowMap(), tSlowDumbMatrixA1B3->rowMap()) = 0 == true : FAILED ==> /projects/MFNT_Morph/analyze/unit_tests/PlatoMathHelpersTest.cpp:1614
 pth::is_equivalent(tMatrixA1B3->rowMap(), tMatrixA1B3->columnIndices(), tMatrixA1B3->entries(), tSlowDumbMatrixA1B3->columnIndices(), tSlowDumbMatrixA1B3->entries()) = 0 == true : FAILED ==> /projects/MFNT_Morph/analyze/unit_tests/PlatoMathHelpersTest.cpp:1615
 pth::is_same(tMatrixA2B3->rowMap(), tSlowDumbMatrixA2B3->rowMap()) = 0 == true : FAILED ==> /projects/MFNT_Morph/analyze/unit_tests/PlatoMathHelpersTest.cpp:1619
 pth::is_equivalent(tMatrixA2B3->rowMap(), tMatrixA2B3->columnIndices(), tMatrixA2B3->entries(), tSlowDumbMatrixA2B3->columnIndices(), tSlowDumbMatrixA2B3->entries()) = 1 == true : passed
 [FAILED]  (9.59e-05 sec) PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect3_UnitTest
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMathHelpersTest.cpp:1415
 
27. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeBlockMatrix_UnitTest ... [Passed] (3.75e-05 sec)
28. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeNonBlockMatrix_UnitTest ... [Passed] (1.66e-05 sec)
29. PlatoAnalyzeUnitTests_PlatoMathHelpers_diagonalAveAbs_UnitTest ... [Passed] (2.17e-05 sec)
30. PlatoAnalyzeUnitTests_PlatoMathHelpers_shiftDiagonal_UnitTest ... [Passed] (0.0163 sec)
31. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeSymmetricMatrix_UnitTest ... [Passed] (0.00287 sec)

The following tests FAILED:
    8. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_2_UnitTest ... 
    26. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect3_UnitTest ... 

Total Time: 0.0592 sec

Summary: total = 32, run = 32, passed = 30, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[47656,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =   2.29 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Oct 11 09:38 MDT
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/BLASUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runBLASUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.84e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.82e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.24e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (9.47e-06 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.19e-06 sec)
4. PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest ... [Passed] (0.00294 sec)
5. PlatoAnalyzeUnitTests_PlatoMathHelpers_copy_UnitTest ... [Passed] (0.0107 sec)
6. PlatoAnalyzeUnitTests_PlatoMathHelpers_scale_UnitTest ... [Passed] (0.0035 sec)
7. PlatoAnalyzeUnitTests_PlatoMathHelpers_update_UnitTest ... [Passed] (0.00378 sec)

Total Time: 0.0212 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runBLASUnitTests" end time: Oct 11 09:38 MDT
"runBLASUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/ElectroThermalUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runElectroThermalUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest ... [Passed] (0.00337 sec)
1. PlatoAnalyzeUnitTests_VolumetricForceJouleHeating_UnitTest ... [Passed] (0.0111 sec)
2. PlatoAnalyzeUnitTests_ProblemEvaluatorElectricalThermal_UnitTest ... TachoSolver: Release
====================
TachoSolver: Release
====================
[Passed] (0.0188 sec)

Total Time: 0.0334 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runElectroThermalUnitTests" end time: Oct 11 09:38 MDT
"runElectroThermalUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runEllipticNitscheUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.39e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000299 sec)
1. EllipticNitscheTests_StrainTensor_UnitTest ... [Passed] (0.00296 sec)
2. EllipticNitscheTests_StressTensor_UnitTest ... [Passed] (0.0108 sec)
3. EllipticNitscheTests_ComputeSideCellVolumes_UnitTest ... [Passed] (0.00397 sec)
4. EllipticNitscheTests_ComputeSideCellFaceAreas_UnitTest ... [Passed] (0.00382 sec)
5. EllipticNitscheTests_ComputeCharacteristicLength_UnitTest ... [Passed] (0.00399 sec)
6. EllipticNitscheTests_NitscheTrialElasticStressEvaluator_UnitTest ... [Passed] (0.00341 sec)
7. EllipticNitscheTests_NitscheTestElasticStressEvaluator_UnitTest ... [Passed] (0.0027 sec)
8. EllipticNitscheTests_NitscheDispMisfitEvaluator_UnitTest ... [Passed] (0.00269 sec)
9. EllipticNitscheTests_LinearMechanicalNitscheBC_UnitTest ... [Passed] (0.00281 sec)
10. EllipticNitscheTests_NitscheTrialHeatFluxEvaluator_UnitTest ... [Passed] (0.0019 sec)
11. EllipticNitscheTests_NitscheTestHeatFluxEvaluator_UnitTest ... [Passed] (0.00184 sec)
12. EllipticNitscheTests_NitscheDispMisfitEvaluator2_UnitTest ... [Passed] (0.00183 sec)
13. EllipticNitscheTests_NitscheTempMisfitEvaluator_UnitTest ... [Passed] (0.00186 sec)
14. EllipticNitscheTests_LinearThermalNitscheBC_UnitTest ... [Passed] (0.00189 sec)
15. EllipticNitscheTests_NitscheTrialHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00149 sec)
16. EllipticNitscheTests_NitscheTestHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00145 sec)
17. EllipticNitscheTests_NitscheTrialThermalHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00149 sec)
18. EllipticNitscheTests_NitscheTestThermalHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00139 sec)
19. EllipticNitscheTests_NitscheNonLinearMechanics_UnitTest ... [Passed] (0.00143 sec)
20. EllipticNitscheTests_NitscheNonlinearThermoMechanics_UnitTest ... [Passed] (0.00149 sec)
21. EllipticNitscheTests_FactoryNitscheEvaluator_NonlinearThermoMechanics_UnitTest ... [Passed] (0.00149 sec)

Total Time: 0.0574 sec

Summary: total = 22, run = 22, passed = 22, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runEllipticNitscheUnitTests" end time: Oct 11 09:38 MDT
"runEllipticNitscheUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runLinearMaterialModelUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.7e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000145 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.00011 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.61e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (6.45e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.35e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.21e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.22e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.33e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.27e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.24e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.13e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000156 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (6.05e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.48e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (5.28e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (5.48e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (5.49e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (5.1e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (5.54e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (5.06e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (7.02e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.46e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.38e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.34e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.38e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.39e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.35e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.39e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.36e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.36e-05 sec)

Total Time: 0.00214 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Oct 11 09:38 MDT
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runPlatoMaterialModelUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.66e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000184 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.24e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.00015 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00111 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000116 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00114 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000107 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000271 sec)

Total Time: 0.00322 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Oct 11 09:38 MDT
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/MaterialBasisUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runMaterialBasisUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.44e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000295 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (9.42e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (8.61e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (9.37e-05 sec)

Total Time: 0.000663 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Oct 11 09:38 MDT
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/ReadDataUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runReadDataUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.93e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (8.99e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (6.2e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.2e-05 sec)
3. PlatoAnalyzeUnitTests_readCSV_UnitTest ... [Passed] (0.00558 sec)
4. PlatoAnalyzeUnitTests_uniformSpatialBasis_UnitTest ... [Passed] (0.0141 sec)

Total Time: 0.0199 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runReadDataUnitTests" end time: Oct 11 09:38 MDT
"runReadDataUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runPlatoSpatialModelUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.96e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMask_UnitTest ... [Passed] (0.00534 sec)
1. PlatoAnalyzeUnitTests_PlatoModel_UnitTest ... [Passed] (0.0107 sec)
2. PlatoAnalyzeUnitTests_DefaultBlockNotMarkedAsFixed_UnitTest ... [Passed] (0.00359 sec)
3. PlatoAnalyzeUnitTests_FixedBlockIsMarked_UnitTest ... [Passed] (0.0036 sec)
4. PlatoAnalyzeUnitTests_DefaultBlockWorksetControlUnchanged_UnitTest ... [Passed] (0.00404 sec)
5. PlatoAnalyzeUnitTests_FixedBlockWorksetControlGivesOnes_UnitTest ... [Passed] (0.00317 sec)

Total Time: 0.0307 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runPlatoSpatialModelUnitTests" end time: Oct 11 09:38 MDT
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/ElementUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runElementUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.33e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.86e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.98e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.16e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.47e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.3e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.7e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.82e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.02e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.2e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.47e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.77e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.25e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.61e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000179 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000188 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.4e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.14e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.98e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.47e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.88e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000136 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.71e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.27e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.7e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.48e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.64e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.5e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (6.31e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.03e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.03e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.61e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.18e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.47e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.02e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.41e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.41e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.12e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.02e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.72e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.07e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.5e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.63e-05 sec)
42. Tet10_IntegrateExpression_UnitTest ... [Passed] (0.00429 sec)
43. Tet10_JacobianParentCoords_UnitTest ... [Passed] (2.67e-05 sec)
44. Tet10_SurfaceArea_UnitTest ... [Passed] (1.13e-05 sec)
45. Tet4_Tet4_Constants_UnitTest ... [Passed] (2.91e-06 sec)
46. Tet4_Tet4_FaceCubPoints_UnitTest ... [Passed] (5.02e-06 sec)
47. Tet4_Tet4_FaceCubWeights_UnitTest ... [Passed] (2.36e-06 sec)
48. Tet4_MechanicsTet4_CubWeightsSum_UnitTest ... [Passed] (2.67e-06 sec)
49. Tri3_Tri3_Constants_UnitTest ... [Passed] (2.29e-06 sec)
50. Tri3_Tri3_FaceCubPoints_UnitTest ... [Passed] (4.87e-06 sec)
51. Tri3_Tri3_FaceCubWeights_UnitTest ... [Passed] (2.4e-06 sec)
52. Tri3_MechanicsTri3_Constants_UnitTest ... [Passed] (2.34e-06 sec)
53. Tri3_BasisFunctions_UnitTest ... [Passed] (3.5e-06 sec)
54. Tri3_BasisFunctionGradients_UnitTest ... [Passed] (1.34e-05 sec)
55. Tri6_Tri6_Constants_UnitTest ... [Passed] (2.31e-06 sec)
56. Tri6_Tri6_FaceCubPoints_UnitTest ... [Passed] (6.47e-06 sec)
57. Tri6_Tri6_FaceCubWeights_UnitTest ... [Passed] (2.49e-06 sec)
58. Tri6_MechanicsTri6_Constants_UnitTest ... [Passed] (2.34e-06 sec)
59. Tri6_BasisFunctions_UnitTest ... [Passed] (7.93e-05 sec)
60. Tri6_BasisFunctionGradients_UnitTest ... [Passed] (2.53e-05 sec)
61. Tri6_JacobianParentCoords_UnitTest ... [Passed] (1.02e-05 sec)

Total Time: 0.00586 sec

Summary: total = 62, run = 62, passed = 62, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runElementUnitTests" end time: Oct 11 09:38 MDT
"runElementUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runPlatoMathTypesUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.01e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000527 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000128 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (5.02e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.28e-05 sec)

Total Time: 0.000851 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Oct 11 09:38 MDT
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/TensorNormUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runTensorNormUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.47e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000264 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (8.24e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (6.74e-05 sec)

Total Time: 0.000515 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Oct 11 09:38 MDT
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (7.32e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.11e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.32e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.39e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.95e-06 sec)

Total Time: 0.000133 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Oct 11 09:38 MDT
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/ThermostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runThermostaticUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.84e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000164 sec)
1. DerivativeTests_InternalThermalFlux_UnitTest ... [Passed] (0.00315 sec)
2. DerivativeTests_InternalThermalFluxTwoPhaseAlloy_UnitTest ... [Passed] (0.0109 sec)
3. DerivativeTests_NeumannConvectiveFlux_UnitTest ... [Passed] (0.00387 sec)
4. DerivativeTests_ThermostaticResidual3D_UnitTest ... [Passed] (0.0112 sec)
5. DerivativeTests_InternalThermalEnergy3D_UnitTest ... [Passed] (0.00653 sec)
6. DerivativeTests_FluxPNorm3D_UnitTest ... [Passed] (0.00531 sec)
7. ThermostaticTests_LocalMeasureThermalFluxes_UnitTest ... [Passed] (0.00165 sec)

Total Time: 0.043 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runThermostaticUnitTests" end time: Oct 11 09:38 MDT
"runThermostaticUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/ElastostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runElastostaticUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.09e-06)

Running unit tests ...

0. DerivativeTests_InternalElasticEnergy3D_UnitTest ... [Passed] (0.0061 sec)
1. DerivativeTests_StressPNorm3D_UnitTest ... [Passed] (0.00935 sec)
2. DerivativeTests_EffectiveEnergy3D_ShearCellProblem_UnitTest ... [Passed] (0.0039 sec)
3. DerivativeTests_EffectiveEnergy3D_NormalCellProblem_UnitTest ... [Passed] (0.00421 sec)
4. DerivativeTests_referenceStrain3D_UnitTest ... [Passed] (0.00368 sec)
5. DerivativeTests_Volume3D_UnitTest ... [Passed] (0.00291 sec)
6. ElastostaticTests_3D_UnitTest ... [Passed] (0.00287 sec)
7. ElastostaticTests_StressEvaluatorErsatzHookesLaw_2D_UnitTest ... [Passed] (0.00125 sec)
8. ElastostaticTests_StressEvaluatorErsatzHookesLaw_3D_UnitTest ... [Passed] (0.00266 sec)
9. ElastostaticTests_StressEvaluatorHookesLaw_2D_UnitTest ... [Passed] (0.00111 sec)
10. ElastostaticTests_StressEvaluatorHookesLaw_3D_UnitTest ... [Passed] (0.0026 sec)
11. ElastostaticTests_CriterionElasticEnergyPotential_GeneralHookesLaw_2D_UnitTest ... [Passed] (0.00136 sec)
12. ElastostaticTests_CriterionElasticEnergyPotential_ErsatzHookesLaw_2D_UnitTest ... [Passed] (0.00126 sec)
13. ElastostaticTests_Residual3D_UnitTest ... [Passed] (0.00361 sec)

Total Time: 0.0472 sec

Summary: total = 14, run = 14, passed = 14, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runElastostaticUnitTests" end time: Oct 11 09:38 MDT
"runElastostaticUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runElastic_Tet10UnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

0. DerivativeTests_InternalElasticEnergy3D_UnitTest ... [Passed] (0.00702 sec)
1. Tet10_ConfigWorkset_UnitTest ... [Passed] (0.0136 sec)
2. Tet10_StateWorkset_UnitTest ... [Passed] (0.00691 sec)
3. Tet10_ComputeGradientMatrix_UnitTest ... [Passed] (0.00549 sec)
4. Tet10_ComputeStresses_UnitTest ... [Passed] (0.00457 sec)
5. Tet10_ElastostaticResidual3D_UnitTest ... [Passed] (0.00467 sec)
6. Tet10_ElastostaticResidual3D_NaturalBC_UnitTest ... [Passed] (0.00359 sec)
7. Tet10_ElastostaticResidual3D_TractionBC_Solution_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                    375

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000227 s
             time for numeric factorization:                    0.006678 s
             total time spent:                                  0.006905 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000118 s
             total time spent:                                  0.000124 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 6.698248e-06	Residual norm: 2.635231e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 6.698248e-06	Residual norm: 1.437367e-15

TachoSolver: Release
====================
[Passed] (0.0163 sec)
8. Tet10_ElastostaticResidual3D_PressureBC_Solution_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                    375

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000069 s
             time for numeric factorization:                    0.006545 s
             total time spent:                                  0.006613 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000097 s
             total time spent:                                  0.000099 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 6.698248e-06	Residual norm: 2.635231e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 6.698248e-06	Residual norm: 1.453583e-15

TachoSolver: Release
====================
[Passed] (0.015 sec)

Total Time: 0.0774 sec

Summary: total = 9, run = 9, passed = 9, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runElastic_Tet10UnitTests" end time: Oct 11 09:38 MDT
"runElastic_Tet10UnitTests" time elapsed: 00:00:00
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/ThermoelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runThermoelasticUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.22e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest ... TachoSolver: Analyze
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
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000103 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 2.172556e-01	Residual norm: 2.159347e+00

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 2.172556e-01	Residual norm: 2.540316e-16

TachoSolver: Release
====================
[Passed] (0.00994 sec)
1. PlatoAnalyzeUnitTests_VolAvgStressPNormShear_3D_UnitTest ... TachoSolver: Analyze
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
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 2.828427e-01	Residual norm: 2.828427e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 2.828427e-01	Residual norm: 4.674548e-17

TachoSolver: Release
====================
[Passed] (0.0078 sec)
2. ThermoelasticTests_InternalThermoelasticEnergy3D_UnitTest ... [Passed] (0.0055 sec)

Total Time: 0.0234 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runThermoelasticUnitTests" end time: Oct 11 09:38 MDT
"runThermoelasticUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/AugLagStressUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runAugLagStressUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.13e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.37e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.44e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.02e-05 sec)
3. PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest ... [Passed] (0.00528 sec)
4. PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateTensileEnergyDensity2D_UnitTest ... [Passed] (0.00965 sec)
5. PlatoAnalyzeUnitTests_AugLagQuadratic_EvalTensileEnergyScalarFuncBase2D_UnitTest ... Function: F-0 Value: 775.077291
[Passed] (0.00399 sec)
6. PlatoAnalyzeUnitTests_AugLagQuadratic_CheckThermalVonMises3D_UnitTest ... [Passed] (0.0092 sec)
7. PlatoAnalyzeUnitTests_AugLagQuadratic_FiniteDiff_TensileEnergyScalarFuncBaseGradZ_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 21.308384
Function: F-0 Value: 18.331803
Function: F-0 Value: 22.941536
Function: F-0 Value: 16.978984
1.00000000e-01     1.48750849e+01     1.48750834e+01     1.48466976e-06
Function: F-0 Value: 19.922620
Function: F-0 Value: 19.625116
Function: F-0 Value: 20.072776
Function: F-0 Value: 19.477761
1.00000000e-02     1.48750849e+01     1.48750849e+01     1.48588697e-10
Function: F-0 Value: 19.788281
Function: F-0 Value: 19.758531
Function: F-0 Value: 19.803170
Function: F-0 Value: 19.743670
1.00000000e-03     1.48750849e+01     1.48750849e+01     4.23128199e-12
Function: F-0 Value: 19.774889
Function: F-0 Value: 19.771914
Function: F-0 Value: 19.776376
Function: F-0 Value: 19.770426
1.00000000e-04     1.48750849e+01     1.48750849e+01     2.77431411e-11
Function: F-0 Value: 19.773550
Function: F-0 Value: 19.773252
Function: F-0 Value: 19.773699
Function: F-0 Value: 19.773104
1.00000000e-05     1.48750849e+01     1.48750849e+01     5.76219961e-10
Function: F-0 Value: 19.773416
Function: F-0 Value: 19.773386
Function: F-0 Value: 19.773431
Function: F-0 Value: 19.773371
1.00000000e-06     1.48750849e+01     1.48750849e+01     1.14092735e-09
Function: F-0 Value: 19.773403
Function: F-0 Value: 19.773400
Function: F-0 Value: 19.773404
Function: F-0 Value: 19.773398
1.00000000e-07     1.48750849e+01     1.48750848e+01     7.64266535e-08
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
1.00000000e-08     1.48750849e+01     1.48750847e+01     2.36298773e-07
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
1.00000000e-09     1.48750849e+01     1.48750837e+01     1.24290098e-06
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
1.00000000e-10     1.48750849e+01     1.48751944e+01     1.09483342e-04
[Passed] (0.00787 sec)
8. PlatoAnalyzeUnitTests_AugLagQuadratic_FiniteDiff_TensileEnergyScalarFuncBaseGradU_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 0.240806
Function: F-0 Value: 0.234634
Function: F-0 Value: 0.243943
Function: F-0 Value: 0.231599
1.00000000e-01     3.08591213e-02     3.08591212e-02     1.38084523e-10
Function: F-0 Value: 0.238011
Function: F-0 Value: 0.237394
Function: F-0 Value: 0.238320
Function: F-0 Value: 0.237086
1.00000000e-02     3.08591213e-02     3.08591213e-02     1.45300438e-14
Function: F-0 Value: 0.237733
Function: F-0 Value: 0.237672
Function: F-0 Value: 0.237764
Function: F-0 Value: 0.237641
1.00000000e-03     3.08591213e-02     3.08591213e-02     3.48287371e-13
Function: F-0 Value: 0.237706
Function: F-0 Value: 0.237700
Function: F-0 Value: 0.237709
Function: F-0 Value: 0.237696
1.00000000e-04     3.08591213e-02     3.08591213e-02     8.29294966e-12
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237702
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237702
1.00000000e-05     3.08591213e-02     3.08591213e-02     2.02509780e-11
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
1.00000000e-06     3.08591213e-02     3.08591213e-02     3.59479807e-13
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
1.00000000e-07     3.08591213e-02     3.08591249e-02     3.52459863e-09
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
1.00000000e-08     3.08591213e-02     3.08591284e-02     7.10969381e-09
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
1.00000000e-09     3.08591213e-02     3.08586027e-02     5.18627168e-07
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
Function: F-0 Value: 0.237703
1.00000000e-10     3.08591213e-02     3.08635062e-02     4.38485786e-06
[Passed] (0.00354 sec)
9. PlatoAnalyzeUnitTests_AugLagQuadratic_FiniteDiff_TensileEnergyScalarFuncBaseGradU_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 19.990642
Function: F-0 Value: 19.558206
Function: F-0 Value: 20.209945
Function: F-0 Value: 19.345041
1.00000000e-01     2.16214940e+00     2.16214940e+00     1.87814209e-10
Function: F-0 Value: 19.795033
Function: F-0 Value: 19.751790
Function: F-0 Value: 19.816685
Function: F-0 Value: 19.730199
1.00000000e-02     2.16214940e+00     2.16214940e+00     3.59934305e-12
Function: F-0 Value: 19.775563
Function: F-0 Value: 19.771239
Function: F-0 Value: 19.777726
Function: F-0 Value: 19.769077
1.00000000e-03     2.16214940e+00     2.16214940e+00     1.07642784e-11
Function: F-0 Value: 19.773617
Function: F-0 Value: 19.773185
Function: F-0 Value: 19.773834
Function: F-0 Value: 19.772969
1.00000000e-04     2.16214940e+00     2.16214940e+00     4.29392522e-10
Function: F-0 Value: 19.773423
Function: F-0 Value: 19.773379
Function: F-0 Value: 19.773444
Function: F-0 Value: 19.773358
1.00000000e-05     2.16214940e+00     2.16214940e+00     5.59445823e-10
Function: F-0 Value: 19.773403
Function: F-0 Value: 19.773399
Function: F-0 Value: 19.773405
Function: F-0 Value: 19.773397
1.00000000e-06     2.16214940e+00     2.16214941e+00     4.82270268e-09
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773402
Function: F-0 Value: 19.773401
1.00000000e-07     2.16214940e+00     2.16214954e+00     1.39529763e-07
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
1.00000000e-08     2.16214940e+00     2.16215259e+00     3.18894234e-06
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
1.00000000e-09     2.16214940e+00     2.16209687e+00     5.25294505e-05
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
1.00000000e-10     2.16214940e+00     2.16208385e+00     6.55560673e-05
[Passed] (0.00526 sec)
10. PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateTensileEnergyDensity3D_UnitTest ... [Passed] (0.00355 sec)
11. PlatoAnalyzeUnitTests_AugLagQuadratic_FiniteDiff_TensileEnergyCriterionGradZ_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-02     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-03     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-04     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-05     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-06     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-07     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-08     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-09     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-10     0.00000000e+00     0.00000000e+00     0.00000000e+00
[Passed] (0.00181 sec)
12. PlatoAnalyzeUnitTests_AugLagQuadratic_FiniteDiff_TensileEnergyCriterionGradZ_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-02     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-03     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-04     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-05     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-06     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-07     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-08     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-09     0.00000000e+00     0.00000000e+00     0.00000000e+00
1.00000000e-10     0.00000000e+00     0.00000000e+00     0.00000000e+00
[Passed] (0.00336 sec)
13. PlatoAnalyzeUnitTests_AugLagQuadratic_FiniteDiff_TensileEnergyCriterionGradU_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     3.08591213e-02     3.08591212e-02     1.38084523e-10
1.00000000e-02     3.08591213e-02     3.08591213e-02     1.45300438e-14
1.00000000e-03     3.08591213e-02     3.08591213e-02     3.48287371e-13
1.00000000e-04     3.08591213e-02     3.08591213e-02     8.29294966e-12
1.00000000e-05     3.08591213e-02     3.08591213e-02     2.02509780e-11
1.00000000e-06     3.08591213e-02     3.08591213e-02     3.59479807e-13
1.00000000e-07     3.08591213e-02     3.08591249e-02     3.52459863e-09
1.00000000e-08     3.08591213e-02     3.08591284e-02     7.10969381e-09
1.00000000e-09     3.08591213e-02     3.08586027e-02     5.18627168e-07
1.00000000e-10     3.08591213e-02     3.08635062e-02     4.38485786e-06
[Passed] (0.00186 sec)
14. PlatoAnalyzeUnitTests_AugLagQuadratic_FiniteDiff_TensileEnergyCriterionGradU_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.16214940e+00     2.16214940e+00     1.87405647e-10
1.00000000e-02     2.16214940e+00     2.16214940e+00     1.90070182e-13
1.00000000e-03     2.16214940e+00     2.16214940e+00     3.97779587e-11
1.00000000e-04     2.16214940e+00     2.16214940e+00     5.00446795e-10
1.00000000e-05     2.16214940e+00     2.16214940e+00     4.47156090e-10
1.00000000e-06     2.16214940e+00     2.16214939e+00     9.68421165e-09
1.00000000e-07     2.16214940e+00     2.16214935e+00     5.58694890e-08
1.00000000e-08     2.16214940e+00     2.16215117e+00     1.76785687e-06
1.00000000e-09     2.16214940e+00     2.16208562e+00     6.37797105e-05
1.00000000e-10     2.16214940e+00     2.16212825e+00     2.11471464e-05
[Passed] (0.00429 sec)
15. PlatoAnalyzeUnitTests_AugLagQuadratic_UpdateMultipliers1_UnitTest ... [Passed] (0.00258 sec)
16. PlatoAnalyzeUnitTests_AugLagQuadratic_UpdateMultipliers2_UnitTest ... [Passed] (0.00254 sec)
17. PlatoAnalyzeUnitTests_AugLag_VonMises3D_UnitTest ... [Passed] (1.13e-05 sec)
18. PlatoAnalyzeUnitTests_AugLag_VonMises2D_UnitTest ... [Passed] (8.75e-06 sec)
19. PlatoAnalyzeUnitTests_AugLag_VonMises1D_UnitTest ... [Passed] (8.43e-06 sec)
20. PlatoAnalyzeUnitTests_AugLagGeneral_FiniteDiff_CriterionGradZ_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.71228138e-02     8.71228138e-02     8.74300632e-16
1.00000000e-02     8.71228138e-02     8.71228138e-02     1.63757896e-15
1.00000000e-03     8.71228138e-02     8.71228138e-02     3.77198273e-14
1.00000000e-04     8.71228138e-02     8.71228138e-02     5.92817462e-13
1.00000000e-05     8.71228138e-02     8.71228138e-02     1.99770755e-12
1.00000000e-06     8.71228138e-02     8.71228138e-02     2.20571339e-11
1.00000000e-07     8.71228138e-02     8.71228130e-02     7.27343394e-10
1.00000000e-08     8.71228138e-02     8.71228182e-02     4.45369737e-09
1.00000000e-09     8.71228138e-02     8.71227350e-02     7.88130295e-08
1.00000000e-10     8.71228138e-02     8.71241967e-02     1.38298062e-06
[Passed] (0.00156 sec)
21. PlatoAnalyzeUnitTests_AugLagGeneral_FiniteDiff_CriterionGradU_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     7.67211177e-01     7.67211177e-01     1.67197478e-10
1.00000000e-02     7.67211177e-01     7.67211177e-01     8.41438030e-13
1.00000000e-03     7.67211177e-01     7.67211177e-01     1.00682795e-11
1.00000000e-04     7.67211177e-01     7.67211177e-01     1.73118631e-10
1.00000000e-05     7.67211177e-01     7.67211177e-01     1.39224077e-10
1.00000000e-06     7.67211177e-01     7.67211179e-01     2.11542117e-09
1.00000000e-07     7.67211177e-01     7.67211158e-01     1.92748757e-08
1.00000000e-08     7.67211177e-01     7.67211635e-01     4.58121025e-07
1.00000000e-09     7.67211177e-01     7.67198897e-01     1.22798378e-05
1.00000000e-10     7.67211177e-01     7.67265510e-01     5.43335437e-05
[Passed] (0.00156 sec)
22. PlatoAnalyzeUnitTests_AugLagGeneral_FiniteDiff_CriterionGradZ_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.43566483e-02     8.43566483e-02     1.94289029e-16
1.00000000e-02     8.43566483e-02     8.43566483e-02     1.66533454e-15
1.00000000e-03     8.43566483e-02     8.43566483e-02     5.71764858e-14
1.00000000e-04     8.43566483e-02     8.43566483e-02     5.47520362e-13
1.00000000e-05     8.43566483e-02     8.43566483e-02     1.00114361e-13
1.00000000e-06     8.43566483e-02     8.43566483e-02     2.13793844e-11
1.00000000e-07     8.43566483e-02     8.43566479e-02     4.74720444e-10
1.00000000e-08     8.43566483e-02     8.43566411e-02     7.22857720e-09
1.00000000e-09     8.43566483e-02     8.43566420e-02     6.30339134e-09
1.00000000e-10     8.43566483e-02     8.43565958e-02     5.25626840e-08
[Passed] (0.00295 sec)
23. PlatoAnalyzeUnitTests_AugLagGeneral_FiniteDiff_CriterionGradU_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     1.10155417e+01     1.10155417e+01     1.75914749e-09
1.00000000e-02     1.10155417e+01     1.10155417e+01     2.49400500e-12
1.00000000e-03     1.10155417e+01     1.10155417e+01     2.40465425e-11
1.00000000e-04     1.10155417e+01     1.10155417e+01     7.96628541e-10
1.00000000e-05     1.10155417e+01     1.10155417e+01     8.90865692e-09
1.00000000e-06     1.10155417e+01     1.10155417e+01     9.56545243e-09
1.00000000e-07     1.10155417e+01     1.10155413e+01     4.59575851e-07
1.00000000e-08     1.10155417e+01     1.10155587e+01     1.69960907e-05
1.00000000e-09     1.10155417e+01     1.10155180e+01     2.37416928e-05
1.00000000e-10     1.10155417e+01     1.10157927e+01     2.51001498e-04
[Passed] (0.00313 sec)
24. PlatoAnalyzeUnitTests_AugLagGeneral_computeStructuralMass_UnitTest ... [Passed] (0.00258 sec)
25. PlatoAnalyzeUnitTests_AugLag_CellDensity_UnitTest ... [Passed] (1.08e-05 sec)
26. PlatoAnalyzeUnitTests_MassPlusTensileEnergy2D_UnitTest ... Function: F-0 Value: 0.500000
Function: F-1 Value: 775.077291
[Passed] (0.00116 sec)
27. PlatoAnalyzeUnitTests_MassPlusVonMises_GradZ_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 0.142453
Function: F-1 Value: 0.347163
Function: F-0 Value: 0.123025
Function: F-1 Value: 0.338451
Function: F-0 Value: 0.153105
Function: F-1 Value: 0.351519
Function: F-0 Value: 0.114188
Function: F-1 Value: 0.334095
1.00000000e-01     1.29759370e-01     1.29759360e-01     1.00659802e-08
Function: F-0 Value: 0.133411
Function: F-1 Value: 0.343243
Function: F-0 Value: 0.131469
Function: F-1 Value: 0.342371
Function: F-0 Value: 0.134391
Function: F-1 Value: 0.343678
Function: F-0 Value: 0.130507
Function: F-1 Value: 0.341936
1.00000000e-02     1.29759370e-01     1.29759370e-01     1.01310627e-12
Function: F-0 Value: 0.132534
Function: F-1 Value: 0.342851
Function: F-0 Value: 0.132340
Function: F-1 Value: 0.342763
Function: F-0 Value: 0.132631
Function: F-1 Value: 0.342894
Function: F-0 Value: 0.132243
Function: F-1 Value: 0.342720
1.00000000e-03     1.29759370e-01     1.29759370e-01     1.06026299e-14
Function: F-0 Value: 0.132446
Function: F-1 Value: 0.342811
Function: F-0 Value: 0.132427
Function: F-1 Value: 0.342803
Function: F-0 Value: 0.132456
Function: F-1 Value: 0.342816
Function: F-0 Value: 0.132417
Function: F-1 Value: 0.342798
1.00000000e-04     1.29759370e-01     1.29759370e-01     2.90878432e-14
Function: F-0 Value: 0.132438
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132436
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132439
Function: F-1 Value: 0.342808
Function: F-0 Value: 0.132435
Function: F-1 Value: 0.342806
1.00000000e-05     1.29759370e-01     1.29759370e-01     7.27989891e-12
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-06     1.29759370e-01     1.29759370e-01     1.83821014e-11
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-07     1.29759370e-01     1.29759370e-01     4.11829321e-10
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-08     1.29759370e-01     1.29759375e-01     5.40783290e-09
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-09     1.29759370e-01     1.29759259e-01     1.11165585e-07
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-10     1.29759370e-01     1.29759629e-01     2.58908757e-07
[Passed] (0.00255 sec)
28. PlatoAnalyzeUnitTests_MassPlusVonMises_GradZ_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 0.482992
Function: F-1 Value: 0.340109
Function: F-0 Value: 0.416961
Function: F-1 Value: 0.331674
Function: F-0 Value: 0.519178
Function: F-1 Value: 0.344327
Function: F-0 Value: 0.386912
Function: F-1 Value: 0.327456
1.00000000e-01     3.61615967e-01     3.61615935e-01     3.24261188e-08
Function: F-0 Value: 0.452264
Function: F-1 Value: 0.336313
Function: F-0 Value: 0.445665
Function: F-1 Value: 0.335470
Function: F-0 Value: 0.455595
Function: F-1 Value: 0.336735
Function: F-0 Value: 0.442395
Function: F-1 Value: 0.335048
1.00000000e-02     3.61615967e-01     3.61615967e-01     3.24618110e-12
Function: F-0 Value: 0.449284
Function: F-1 Value: 0.335934
Function: F-0 Value: 0.448624
Function: F-1 Value: 0.335849
Function: F-0 Value: 0.449615
Function: F-1 Value: 0.335976
Function: F-0 Value: 0.448295
Function: F-1 Value: 0.335807
1.00000000e-03     3.61615967e-01     3.61615967e-01     3.49165141e-14
Function: F-0 Value: 0.448987
Function: F-1 Value: 0.335896
Function: F-0 Value: 0.448921
Function: F-1 Value: 0.335887
Function: F-0 Value: 0.449020
Function: F-1 Value: 0.335900
Function: F-0 Value: 0.448888
Function: F-1 Value: 0.335883
1.00000000e-04     3.61615967e-01     3.61615967e-01     1.10816911e-12
Function: F-0 Value: 0.448958
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448951
Function: F-1 Value: 0.335891
Function: F-0 Value: 0.448961
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448948
Function: F-1 Value: 0.335891
1.00000000e-05     3.61615967e-01     3.61615967e-01     9.27258270e-13
Function: F-0 Value: 0.448955
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448955
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-06     3.61615967e-01     3.61615967e-01     1.48051016e-11
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-07     3.61615967e-01     3.61615967e-01     6.23573138e-10
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-08     3.61615967e-01     3.61615962e-01     5.15698390e-09
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-09     3.61615967e-01     3.61615922e-01     4.49399756e-08
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-10     3.61615967e-01     3.61616292e-01     3.25134366e-07
[Passed] (0.00399 sec)
29. PlatoAnalyzeUnitTests_MassPlusVonMises_GradU_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 0.133336
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.131542
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.134240
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.130652
Function: F-1 Value: 0.342807
1.00000000e-01     8.96965385e-03     8.96965385e-03     5.75928194e-16
Function: F-0 Value: 0.132526
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132347
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132616
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132257
Function: F-1 Value: 0.342807
1.00000000e-02     8.96965385e-03     8.96965385e-03     1.63029312e-14
Function: F-0 Value: 0.132446
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132428
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132455
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132419
Function: F-1 Value: 0.342807
1.00000000e-03     8.96965385e-03     8.96965385e-03     1.28950670e-13
Function: F-0 Value: 0.132438
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132436
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132439
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132435
Function: F-1 Value: 0.342807
1.00000000e-04     8.96965385e-03     8.96965385e-03     1.79543706e-12
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-05     8.96965385e-03     8.96965386e-03     5.00467896e-12
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-06     8.96965385e-03     8.96965383e-03     2.87646035e-11
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-07     8.96965385e-03     8.96965414e-03     2.85798588e-10
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-08     8.96965385e-03     8.96966205e-03     8.19613764e-09
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-09     8.96965385e-03     8.96952882e-03     1.25030625e-07
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
Function: F-0 Value: 0.132437
Function: F-1 Value: 0.342807
1.00000000e-10     8.96965385e-03     8.97000067e-03     3.46814160e-07
[Passed] (0.00252 sec)
30. PlatoAnalyzeUnitTests_MassPlusVonMises_GradU_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 0.451789
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.446133
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.454637
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.443325
Function: F-1 Value: 0.335892
1.00000000e-01     2.82793451e-02     2.82793451e-02     1.43635104e-15
Function: F-0 Value: 0.449237
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448672
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.449520
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448389
Function: F-1 Value: 0.335892
1.00000000e-02     2.82793451e-02     2.82793451e-02     1.64174230e-14
Function: F-0 Value: 0.448983
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448926
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.449011
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448898
Function: F-1 Value: 0.335892
1.00000000e-03     2.82793451e-02     2.82793451e-02     4.55677163e-14
Function: F-0 Value: 0.448957
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448952
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448960
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448949
Function: F-1 Value: 0.335892
1.00000000e-04     2.82793451e-02     2.82793451e-02     1.30381816e-12
Function: F-0 Value: 0.448955
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448955
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-05     2.82793451e-02     2.82793451e-02     6.94744956e-12
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-06     2.82793451e-02     2.82793451e-02     6.61422306e-11
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-07     2.82793451e-02     2.82793448e-02     3.43697983e-10
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-08     2.82793451e-02     2.82793705e-02     2.53764687e-08
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-09     2.82793451e-02     2.82792123e-02     1.32830312e-07
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
Function: F-0 Value: 0.448954
Function: F-1 Value: 0.335892
1.00000000e-10     2.82793451e-02     2.82792308e-02     1.14326595e-07
[Passed] (0.00404 sec)

Total Time: 0.0913 sec

Summary: total = 31, run = 31, passed = 31, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.33 sec
----------------------------------------------------------
Test Passed.
"runAugLagStressUnitTests" end time: Oct 11 09:38 MDT
"runAugLagStressUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runElectrostaticsUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.23e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest ... [Passed] (0.00343 sec)
1. PlatoAnalyzeUnitTests_CurrentDensityEvaluator_Constant_UnitTest ... [Passed] (0.00862 sec)
2. PlatoAnalyzeUnitTests_MaterialElectricalConductivity_Error_UnitTest ... [Passed] (0.000292 sec)
3. PlatoAnalyzeUnitTests_MaterialElectricalConductivity_UnitTest ... [Passed] (0.00023 sec)
4. PlatoAnalyzeUnitTests_MaterialDielectric_UnitTest ... [Passed] (0.000159 sec)
5. PlatoAnalyzeUnitTests_MaterialElectricalConductivityTwoPhaseAlloy_UnitTest ... [Passed] (0.000158 sec)
6. PlatoAnalyzeUnitTests_DarkCurrentDensityQuadratic_UnitTest ... [Passed] (0.000145 sec)
7. PlatoAnalyzeUnitTests_LightGeneratedCurrentDensityConstant_UnitTest ... [Passed] (0.000103 sec)
8. PlatoAnalyzeUnitTests_LightCurrentDensityTwoPhaseAlloy_UnitTest ... [Passed] (0.00205 sec)
9. PlatoAnalyzeUnitTests_DarkCurrentDensityTwoPhaseAlloy_UnitTest ... [Passed] (0.00205 sec)
10. PlatoAnalyzeUnitTests_SingleDiode_UnitTest ... [Passed] (0.00214 sec)
11. PlatoAnalyzeUnitTests_CriterionPowerSurfaceDensityTwoPhase_UnitTest ... [Passed] (0.00192 sec)
12. PlatoAnalyzeUnitTests_CriterionVolumeTwoPhase_UnitTest ... [Passed] (0.00132 sec)
13. PlatoAnalyzeUnitTests_ResidualSteadyStateCurrent_ConstantPotential_UnitTest ... [Passed] (0.00166 sec)
14. PlatoAnalyzeUnitTests_ResidualSteadyStateCurrent_NonConstantPotential_UnitTest ... [Passed] (0.00162 sec)

Total Time: 0.0261 sec

Summary: total = 15, run = 15, passed = 15, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runElectrostaticsUnitTests" end time: Oct 11 09:38 MDT
"runElectrostaticsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/ElectroelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runElectroelasticUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.12e-06)

Running unit tests ...

0. ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest ... [Passed] (0.00808 sec)

Total Time: 0.00818 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runElectroelasticUnitTests" end time: Oct 11 09:38 MDT
"runElectroelasticUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runSolutionFunctionUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.74e-06)

Running unit tests ...

0. DerivativeTests_Solution2D_UnitTest ... 

REPORT: Solution Type: Measure the solution in the specified direction.
Normal Vector: 1 1



REPORT: Solution in given direction: 0.5

[Passed] (0.00712 sec)
1. DerivativeTests_Solution2D_Mag_UnitTest ... 

REPORT: Solution Type: Measure the solution in the specified direction.
Normal Vector: 1 1



REPORT: Solution in given direction: 0.5

[Passed] (0.00391 sec)

Total Time: 0.0112 sec

Summary: total = 2, run = 2, passed = 2, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runSolutionFunctionUnitTests" end time: Oct 11 09:38 MDT
"runSolutionFunctionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runSolverInterfaceUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.35e-06)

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
             time for copying A into supernodes:                0.000032 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000007 s

TachoSolver: Release
====================
[Passed] (0.000515 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000175 sec)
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
[Passed] (0.000142 sec)
3. SolverInterfaceTests_MatrixConversionEpetra_UnitTest ... [Passed] (0.00426 sec)
4. SolverInterfaceTests_VectorConversionToEpetraVector_UnitTest ... [Passed] (0.00935 sec)
5. SolverInterfaceTests_VectorConversionToEpetraVector_invalidInput_UnitTest ... [Passed] (0.00344 sec)
6. SolverInterfaceTests_VectorConversionFromEpetraVector_UnitTest ... [Passed] (0.00343 sec)
7. SolverInterfaceTests_VectorConversionFromEpetraVector_invalidInput_UnitTest ... [Passed] (0.00299 sec)
8. SolverInterfaceTests_VectorConversionFromEpetraVector_invalidOutputContainerProvided_UnitTest ... [Passed] (0.00298 sec)
9. SolverInterfaceTests_EpetraElastic2D_UnitTest ... 
		*******************************************************
		***** Problem: Epetra::VbrRowMatrix
		***** Preconditioned GMRES solution
		***** ILU(0) domain decomp. with overlap = 1 
		***** left row-sum scaling
		***** NOTE: convergence VARIES when the total number of
		*****       processors is changed.
		*******************************************************

                iter:    0           residual = 1.000000e+00

*********************************************************************
*****  Condition number estimate for subdomain preconditioner on PE 0 = 1.0461e+02
*********************************************************************

		*******************************************************
		*****       Subdomain overlapping requires 1.000e+00 times
		*****       the memory used for the nonoverlapped
		*****       subdomain matrix.

		*******************************************************

                iter:    1           residual = 2.486204e-01
                iter:    2           residual = 1.293108e-01
                iter:    3           residual = 5.180438e-02
                iter:    4           residual = 1.892536e-02
                iter:    5           residual = 5.192401e-03
                iter:    6           residual = 2.184582e-03
                iter:    7           residual = 1.016474e-03
                iter:    8           residual = 1.982088e-04
                iter:    9           residual = 3.390335e-05
                iter:   10           residual = 7.470146e-06
                iter:   11           residual = 1.836648e-06
                iter:   12           residual = 2.793658e-07
                iter:   13           residual = 3.895556e-08
                iter:   14           residual = 3.629621e-09
                iter:   15           residual = 5.319250e-10
                iter:   16           residual = 4.477966e-11
                iter:   17           residual = 3.137220e-12
                iter:   18           residual = 3.083901e-13
                iter:   19           residual = 2.543472e-14
                iter:   20           residual = 1.430416e-15


		Solution time: 0.001090 (sec.)
		total iterations: 20
[Passed] (0.00618 sec)
10. SolverInterfaceTests_MatrixConversionTpetra_UnitTest ... [Passed] (0.00444 sec)
11. SolverInterfaceTests_MatrixConversionTpetra_wrongSize_UnitTest ... [Passed] (0.00333 sec)
12. SolverInterfaceTests_VectorConversionToTpetraVector_UnitTest ... [Passed] (0.00149 sec)
13. SolverInterfaceTests_VectorConversionToTpetraVector_invalidInput_UnitTest ... [Passed] (0.00139 sec)
14. SolverInterfaceTests_VectorConversionFromTpetraVector_UnitTest ... [Passed] (0.00147 sec)
15. SolverInterfaceTests_VectorConversionFromTpetraVector_invalidInput_UnitTest ... [Passed] (0.0014 sec)
16. SolverInterfaceTests_VectorConversionFromTpetraVector_invalidOutputContainerProvided_UnitTest ... [Passed] (0.00139 sec)
17. SolverInterfaceTests_TpetraElastic2D_UnitTest ... [Passed] (0.0194 sec)
18. SolverInterfaceTests_TpetraSolver_accept_parameterlist_input_UnitTest ... [Passed] (0.0135 sec)
19. SolverInterfaceTests_TpetraSolver_valid_input_UnitTest ... [Passed] (0.00128 sec)
20. SolverInterfaceTests_TpetraSolver_invalid_solver_stack_UnitTest ... [Passed] (0.00112 sec)
21. SolverInterfaceTests_TachoElastic2D_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                    162

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000559 s
             total time spent:                                  0.000573 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000019 s

TachoSolver: Release
====================
[Passed] (0.00279 sec)

Total Time: 0.0869 sec

Summary: total = 22, run = 22, passed = 22, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.33 sec
----------------------------------------------------------
Test Passed.
"runSolverInterfaceUnitTests" end time: Oct 11 09:38 MDT
"runSolverInterfaceUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runAugLagStressCriterionUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.87e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.00075 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000128 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.00023 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000114 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (6.47e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (5.76e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (5.67e-05 sec)
7. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest ... [Passed] (0.00579 sec)
8. PlatoAnalyzeUnitTests_MassCriterion_Normalized_Evaluate_UnitTest ... Function: F-0 Value: 0.500000
[Passed] (0.0103 sec)
9. PlatoAnalyzeUnitTests_MassCriterion_NotNormalized_Evaluate_UnitTest ... Function: F-0 Value: 1.000000
[Passed] (0.00413 sec)
10. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises3D_UnitTest ... [Passed] (0.00673 sec)
11. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_VonMises_GradZ_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 5.318615
Function: F-0 Value: 4.808023
Function: F-0 Value: 5.588742
Function: F-0 Value: 4.567061
1.00000000e-01     2.55254644e+00     2.55254644e+00     1.99840144e-14
Function: F-0 Value: 5.084033
Function: F-0 Value: 5.032982
Function: F-0 Value: 5.109704
Function: F-0 Value: 5.007602
1.00000000e-02     2.55254644e+00     2.55254644e+00     5.95079541e-14
Function: F-0 Value: 5.061011
Function: F-0 Value: 5.055906
Function: F-0 Value: 5.063565
Function: F-0 Value: 5.053355
1.00000000e-03     2.55254644e+00     2.55254644e+00     6.66577904e-13
Function: F-0 Value: 5.058714
Function: F-0 Value: 5.058203
Function: F-0 Value: 5.058969
Function: F-0 Value: 5.057948
1.00000000e-04     2.55254644e+00     2.55254644e+00     7.32747196e-14
Function: F-0 Value: 5.058484
Function: F-0 Value: 5.058433
Function: F-0 Value: 5.058509
Function: F-0 Value: 5.058407
1.00000000e-05     2.55254644e+00     2.55254644e+00     5.10791409e-12
Function: F-0 Value: 5.058461
Function: F-0 Value: 5.058456
Function: F-0 Value: 5.058464
Function: F-0 Value: 5.058453
1.00000000e-06     2.55254644e+00     2.55254644e+00     5.08408426e-10
Function: F-0 Value: 5.058459
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058459
Function: F-0 Value: 5.058458
1.00000000e-07     2.55254644e+00     2.55254646e+00     1.96976506e-08
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
1.00000000e-08     2.55254644e+00     2.55254643e+00     1.13885945e-08
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
1.00000000e-09     2.55254644e+00     2.55254484e+00     1.59530678e-06
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
1.00000000e-10     2.55254644e+00     2.55256557e+00     1.91288564e-05
[Passed] (0.00451 sec)
12. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_VonMises_GradZ_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 19.872779
Function: F-0 Value: 17.985386
Function: F-0 Value: 20.870519
Function: F-0 Value: 17.093952
1.00000000e-01     9.43548284e+00     9.43548284e+00     8.88178420e-15
Function: F-0 Value: 19.005899
Function: F-0 Value: 18.817189
Function: F-0 Value: 19.100786
Function: F-0 Value: 18.723364
1.00000000e-02     9.43548284e+00     9.43548284e+00     1.13686838e-13
Function: F-0 Value: 18.920804
Function: F-0 Value: 18.901933
Function: F-0 Value: 18.930245
Function: F-0 Value: 18.892503
1.00000000e-03     9.43548284e+00     9.43548284e+00     2.36433095e-12
Function: F-0 Value: 18.912310
Function: F-0 Value: 18.910423
Function: F-0 Value: 18.913254
Function: F-0 Value: 18.909480
1.00000000e-04     9.43548284e+00     9.43548284e+00     7.99715849e-12
Function: F-0 Value: 18.911461
Function: F-0 Value: 18.911272
Function: F-0 Value: 18.911555
Function: F-0 Value: 18.911178
1.00000000e-05     9.43548284e+00     9.43548284e+00     2.64378741e-10
Function: F-0 Value: 18.911376
Function: F-0 Value: 18.911357
Function: F-0 Value: 18.911386
Function: F-0 Value: 18.911348
1.00000000e-06     9.43548284e+00     9.43548284e+00     1.66000902e-09
Function: F-0 Value: 18.911368
Function: F-0 Value: 18.911366
Function: F-0 Value: 18.911369
Function: F-0 Value: 18.911365
1.00000000e-07     9.43548284e+00     9.43548277e+00     6.82100261e-08
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911366
1.00000000e-08     9.43548284e+00     9.43548256e+00     2.81372849e-07
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
1.00000000e-09     9.43548284e+00     9.43547936e+00     3.47881516e-06
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
1.00000000e-10     9.43548284e+00     9.43551311e+00     3.02719648e-05
[Passed] (0.00555 sec)
13. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_VonMises_GradU_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 5.093929
Function: F-0 Value: 5.023175
Function: F-0 Value: 5.129587
Function: F-0 Value: 4.988079
1.00000000e-01     3.53766945e-01     3.53766945e-01     3.48054918e-14
Function: F-0 Value: 5.061997
Function: F-0 Value: 5.054922
Function: F-0 Value: 5.065538
Function: F-0 Value: 5.051387
1.00000000e-02     3.53766945e-01     3.53766945e-01     5.27689004e-13
Function: F-0 Value: 5.058812
Function: F-0 Value: 5.058105
Function: F-0 Value: 5.059166
Function: F-0 Value: 5.057751
1.00000000e-03     3.53766945e-01     3.53766945e-01     4.03899136e-12
Function: F-0 Value: 5.058494
Function: F-0 Value: 5.058423
Function: F-0 Value: 5.058529
Function: F-0 Value: 5.058388
1.00000000e-04     3.53766945e-01     3.53766945e-01     7.16782189e-11
Function: F-0 Value: 5.058462
Function: F-0 Value: 5.058455
Function: F-0 Value: 5.058466
Function: F-0 Value: 5.058451
1.00000000e-05     3.53766945e-01     3.53766945e-01     1.60728431e-10
Function: F-0 Value: 5.058459
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058459
Function: F-0 Value: 5.058458
1.00000000e-06     3.53766945e-01     3.53766944e-01     6.31230623e-10
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058459
Function: F-0 Value: 5.058458
1.00000000e-07     3.53766945e-01     3.53766931e-01     1.38058772e-08
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
1.00000000e-08     3.53766945e-01     3.53767208e-01     2.63009730e-07
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
1.00000000e-09     3.53766945e-01     3.53762279e-01     4.66638050e-06
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
Function: F-0 Value: 5.058458
1.00000000e-10     3.53766945e-01     3.53799212e-01     3.22670388e-05
[Passed] (0.00311 sec)
14. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_VonMises_GradU_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 19.032994
Function: F-0 Value: 18.790326
Function: F-0 Value: 19.155211
Function: F-0 Value: 18.669871
1.00000000e-01     1.21333557e+00     1.21333557e+00     7.34967642e-14
Function: F-0 Value: 18.923503
Function: F-0 Value: 18.899236
Function: F-0 Value: 18.935645
Function: F-0 Value: 18.887112
1.00000000e-02     1.21333557e+00     1.21333557e+00     7.21644966e-13
Function: F-0 Value: 18.912580
Function: F-0 Value: 18.910153
Function: F-0 Value: 18.913793
Function: F-0 Value: 18.908940
1.00000000e-03     1.21333557e+00     1.21333557e+00     4.13380441e-12
Function: F-0 Value: 18.911488
Function: F-0 Value: 18.911245
Function: F-0 Value: 18.911609
Function: F-0 Value: 18.911124
1.00000000e-04     1.21333557e+00     1.21333557e+00     2.95947711e-11
Function: F-0 Value: 18.911379
Function: F-0 Value: 18.911355
Function: F-0 Value: 18.911391
Function: F-0 Value: 18.911342
1.00000000e-05     1.21333557e+00     1.21333557e+00     5.21053423e-10
Function: F-0 Value: 18.911368
Function: F-0 Value: 18.911365
Function: F-0 Value: 18.911369
Function: F-0 Value: 18.911364
1.00000000e-06     1.21333557e+00     1.21333557e+00     4.73583395e-11
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911366
1.00000000e-07     1.21333557e+00     1.21333556e+00     1.71240910e-08
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
1.00000000e-08     1.21333557e+00     1.21333705e+00     1.47205506e-06
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
1.00000000e-09     1.21333557e+00     1.21333107e+00     4.50834630e-06
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
Function: F-0 Value: 18.911367
1.00000000e-10     1.21333557e+00     1.21333462e+00     9.55632621e-07
[Passed] (0.00457 sec)

Total Time: 0.0464 sec

Summary: total = 15, run = 15, passed = 15, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.28 sec
----------------------------------------------------------
Test Passed.
"runAugLagStressCriterionUnitTests" end time: Oct 11 09:38 MDT
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runMultipointConstraintUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.91e-06)

Running unit tests ...

0. MultipointConstraintTests_BuildCondensedSystem_UnitTest ... [Passed] (0.00427 sec)
1. MultipointConstraintTests_Elastic2DTieMPC_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                     12

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000060 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000135 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000014 s

TachoSolver: Release
====================
[Passed] (0.0111 sec)
2. MultipointConstraintTests_Elastic3DPbcMPC_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                     54

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000067 s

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
[Passed] (0.0119 sec)

Total Time: 0.0274 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runMultipointConstraintUnitTests" end time: Oct 11 09:38 MDT
"runMultipointConstraintUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.59e-06)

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
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000084 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 2.012121e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000014 s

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
[Passed] (0.00799 sec)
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
[Passed] (0.00812 sec)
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
             time for numeric factorization:                    0.000072 s
             total time spent:                                  0.000079 s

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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000061 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.569136e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.400581e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.694600e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.237166e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.722538e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.495105e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.362815e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.570089e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.388810e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.826046e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.113703e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.185438e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.564168e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.234850e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.653340e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.823684e-13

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
[Passed] (0.0191 sec)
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
             total time spent:                                  0.000011 s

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
[Passed] (0.00392 sec)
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
             total time spent:                                  0.000011 s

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
[Passed] (0.00392 sec)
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
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.977042e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.160929e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.265998e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 2.204685e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.692602e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.727943e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 2.140070e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.759422e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.562929e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.314602e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.635489e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.159910e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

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
             total time spent:                                  0.000058 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.466948e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.492774e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.675023e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.361806e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.085003e-12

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
[Passed] (0.0193 sec)

Total Time: 0.0625 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Oct 11 09:38 MDT
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (6.01e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.13e-05 sec)
2. ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest ... [Passed] (0.00326 sec)
3. ElastostaticTotalLagrangianTests_Residual_UnitTest ... [Passed] (0.00863 sec)
4. ElastostaticTotalLagrangianTests_CriterionKirchhoffEnergyPotential_UnitTest ... [Passed] (0.00161 sec)
5. ElastostaticTotalLagrangianTests_CriterionNeoHookeanEnergyPotential_UnitTest ... [Passed] (0.00171 sec)
6. ElastostaticTotalLagrangianTests_Example_Uniaxial_UnitTest ... [Passed] (0.00177 sec)
7. ElastostaticTotalLagrangianTests_Example_Biaxial_UnitTest ... [Passed] (0.00177 sec)
8. ElastostaticTotalLagrangianTests_Example_SimpleShear_UnitTest ... [Passed] (0.00176 sec)
9. ElastostaticTotalLagrangianTests_Example_PureShear_UnitTest ... [Passed] (0.00176 sec)
10. ElastostaticTotalLagrangianTests_StressEvaluatorKirchhoffTensor_Uniaxial_UnitTest ... [Passed] (0.0014 sec)
11. ElastostaticTotalLagrangianTests_StressEvaluatorNeoHookeanTensor_Uniaxial_UnitTest ... [Passed] (0.00124 sec)
12. ElastostaticTotalLagrangianTests_ErsatzNominalStressEvaluatorNeoHookeanMaterial_Uniaxial_UnitTest ... [Passed] (0.00126 sec)
13. ElastostaticTotalLagrangianTests_NominalStressEvaluatorNeoHookeanMaterial_Uniaxial_UnitTest ... [Passed] (0.00123 sec)

Total Time: 0.0277 sec

Summary: total = 14, run = 14, passed = 14, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runElastostaticTotalLagrangianUnitTests" end time: Oct 11 09:38 MDT
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.96e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest ... [Passed] (0.00359 sec)
1. ThermoelastostaticTotalLagrangianTests_tComputeThermalDefGrad_UnitTest ... [Passed] (0.00804 sec)
2. ThermoelastostaticTotalLagrangianTests_Example_Uniaxial_UnitTest ... [Passed] (0.00179 sec)
3. ThermoelastostaticTotalLagrangianTests_Example_Biaxial_UnitTest ... [Passed] (0.00201 sec)
4. ThermoelastostaticTotalLagrangianTests_Example_PureShear_UnitTest ... [Passed] (0.00247 sec)
5. ThermoelastostaticTotalLagrangianTests_KineticPullBackOperation_1_UnitTest ... [Passed] (0.00181 sec)
6. ThermoelastostaticTotalLagrangianTests_KineticPullBackOperation_2_UnitTest ... [Passed] (0.0018 sec)
7. ThermoelastostaticTotalLagrangianTests_NominalStressTensor_UnitTest ... [Passed] (0.00147 sec)
8. ThermoelastostaticTotalLagrangianTests_getCell2PKS_UnitTest ... [Passed] (2.63e-05 sec)
9. ThermoelastostaticTotalLagrangianTests_Residual_UnitTest ... [Passed] (0.00567 sec)
10. ThermoelastostaticTotalLagrangianTests_ErsatzNominalStressEvaluatorNeoHookeanMaterial_Uniaxial_UnitTest ... [Passed] (0.00169 sec)
11. ThermoelastostaticTotalLagrangianTests_NominalStressEvaluatorNeoHookeanMaterial_Uniaxial_UnitTest ... [Passed] (0.00145 sec)

Total Time: 0.032 sec

Summary: total = 12, run = 12, passed = 12, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runThermoelastostaticTotalLagrangianUnitTests" end time: Oct 11 09:38 MDT
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runHelmholtzFilterUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.09e-06)

Running unit tests ...

0. HelmholtzFilterTests_LengthScaleKeywordError_UnitTest ... [Passed] (0.0031 sec)
1. HelmholtzFilterTests_HelmholtzProblemError_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                    125

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000066 s
             time for numeric factorization:                    0.000784 s
             total time spent:                                  0.000850 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000032 s
             total time spent:                                  0.000038 s

TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000682 s
             total time spent:                                  0.000698 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000031 s

TachoSolver: Release
====================
[Passed] (0.0206 sec)
2. HelmholtzFilterTests_Helmholtz2DUniformFieldTest_UnitTest ... 
		*******************************************************
		***** Problem: Epetra::VbrRowMatrix
		***** Preconditioned GMRES solution
		***** ILU(0) domain decomp. with overlap = 1 
		***** left row-sum scaling
		***** NOTE: convergence VARIES when the total number of
		*****       processors is changed.
		*******************************************************

                iter:    0           residual = 1.000000e+00

*********************************************************************
*****  Condition number estimate for subdomain preconditioner on PE 0 = 5.8391e+00
*********************************************************************

		*******************************************************
		*****       Subdomain overlapping requires 1.000e+00 times
		*****       the memory used for the nonoverlapped
		*****       subdomain matrix.

		*******************************************************

                iter:    1           residual = 1.424447e-03
                iter:    2           residual = 1.119829e-06
                iter:    3           residual = 2.083960e-09
                iter:    4           residual = 1.843538e-12
                iter:    5           residual = 2.310323e-15


		Solution time: 0.000578 (sec.)
		total iterations: 5
Epetra Lin. Solve   0.0 second(s),    5 iteration(s), 2.3e-15 achieved relative tolerance (1.0e-14 requested)
[Passed] (0.00584 sec)
3. HelmholtzFilterTests_HelmholtzUniformFieldTest_Tet4_UnitTest ... 
		*******************************************************
		***** Problem: Epetra::VbrRowMatrix
		***** Preconditioned GMRES solution
		***** ILU(0) domain decomp. with overlap = 1 
		***** left row-sum scaling
		***** NOTE: convergence VARIES when the total number of
		*****       processors is changed.
		*******************************************************

                iter:    0           residual = 1.000000e+00

*********************************************************************
*****  Condition number estimate for subdomain preconditioner on PE 0 = 2.4721e+00
*********************************************************************

		*******************************************************
		*****       Subdomain overlapping requires 1.000e+00 times
		*****       the memory used for the nonoverlapped
		*****       subdomain matrix.

		*******************************************************

                iter:    1           residual = 1.084833e-02
                iter:    2           residual = 1.719361e-04
                iter:    3           residual = 3.498286e-06
                iter:    4           residual = 8.594347e-08
                iter:    5           residual = 2.203038e-09
                iter:    6           residual = 4.359715e-11
                iter:    7           residual = 9.850315e-13
                iter:    8           residual = 2.497639e-14
                iter:    9           residual = 4.223442e-16


		Solution time: 0.000647 (sec.)
		total iterations: 9
Epetra Lin. Solve   0.0 second(s),    9 iteration(s), 6.2e-16 achieved relative tolerance (1.0e-14 requested)
[Passed] (0.00748 sec)
4. HelmholtzFilterTests_HelmholtzUniformFieldTest_Hex8_UnitTest ... 
		*******************************************************
		***** Problem: Epetra::VbrRowMatrix
		***** Preconditioned GMRES solution
		***** ILU(0) domain decomp. with overlap = 1 
		***** left row-sum scaling
		***** NOTE: convergence VARIES when the total number of
		*****       processors is changed.
		*******************************************************

                iter:    0           residual = 1.000000e+00

*********************************************************************
*****  Condition number estimate for subdomain preconditioner on PE 0 = 1.3635e+00
*********************************************************************

		*******************************************************
		*****       Subdomain overlapping requires 1.000e+00 times
		*****       the memory used for the nonoverlapped
		*****       subdomain matrix.

		*******************************************************

                iter:    1           residual = 5.564578e-03
                iter:    2           residual = 3.053513e-05
                iter:    3           residual = 1.669000e-07
                iter:    4           residual = 1.245143e-09
                iter:    5           residual = 7.841476e-12
                iter:    6           residual = 6.524743e-14
                iter:    7           residual = 5.742698e-16


		Solution time: 0.000609 (sec.)
		total iterations: 7
Epetra Lin. Solve   0.0 second(s),    7 iteration(s), 6.9e-16 achieved relative tolerance (1.0e-14 requested)
[Passed] (0.00613 sec)
5. HelmholtzFilterTests_HelmholtzUniformFieldTest_Tet10_UnitTest ... 
		*******************************************************
		***** Problem: Epetra::VbrRowMatrix
		***** Preconditioned GMRES solution
		***** ILU(0) domain decomp. with overlap = 1 
		***** left row-sum scaling
		***** NOTE: convergence VARIES when the total number of
		*****       processors is changed.
		*******************************************************

                iter:    0           residual = 1.000000e+00

*********************************************************************
*****  Condition number estimate for subdomain preconditioner on PE 0 = 2.0871e+01
*********************************************************************

		*******************************************************
		*****       Subdomain overlapping requires 1.000e+00 times
		*****       the memory used for the nonoverlapped
		*****       subdomain matrix.

		*******************************************************

                iter:    1           residual = 1.860782e-01
                iter:    2           residual = 1.466580e-02
                iter:    3           residual = 2.062601e-03
                iter:    4           residual = 2.397641e-04
                iter:    5           residual = 2.610291e-05
                iter:    6           residual = 2.731638e-06
                iter:    7           residual = 2.644173e-07
                iter:    8           residual = 2.873309e-08
                iter:    9           residual = 3.295887e-09
                iter:   10           residual = 3.369873e-10
                iter:   11           residual = 3.146082e-11
                iter:   12           residual = 3.305344e-12
                iter:   13           residual = 3.373544e-13
                iter:   14           residual = 3.820900e-14
                iter:   15           residual = 4.078862e-15


		Solution time: 0.007592 (sec.)
		total iterations: 15
Epetra Lin. Solve   0.0 second(s),   15 iteration(s), 4.1e-15 achieved relative tolerance (1.0e-14 requested)
[Passed] (0.0216 sec)
6. HelmholtzFilterTests_HelmholtzUniformFieldTest_Hex27_UnitTest ... 
		*******************************************************
		***** Problem: Epetra::VbrRowMatrix
		***** Preconditioned GMRES solution
		***** ILU(0) domain decomp. with overlap = 1 
		***** left row-sum scaling
		***** NOTE: convergence VARIES when the total number of
		*****       processors is changed.
		*******************************************************

                iter:    0           residual = 1.000000e+00

*********************************************************************
*****  Condition number estimate for subdomain preconditioner on PE 0 = 9.3450e+00
*********************************************************************

		*******************************************************
		*****       Subdomain overlapping requires 1.000e+00 times
		*****       the memory used for the nonoverlapped
		*****       subdomain matrix.

		*******************************************************

                iter:    1           residual = 5.479268e-02
                iter:    2           residual = 9.216707e-04
                iter:    3           residual = 2.603692e-05
                iter:    4           residual = 5.464865e-07
                iter:    5           residual = 1.721966e-08
                iter:    6           residual = 3.890073e-10
                iter:    7           residual = 1.023681e-11
                iter:    8           residual = 2.142354e-13
                iter:    9           residual = 5.221524e-15


		Solution time: 0.011040 (sec.)
		total iterations: 9
Epetra Lin. Solve   0.0 second(s),    9 iteration(s), 5.3e-15 achieved relative tolerance (1.0e-14 requested)
[Passed] (0.0343 sec)

Total Time: 0.0992 sec

Summary: total = 7, run = 7, passed = 7, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.34 sec
----------------------------------------------------------
Test Passed.
"runHelmholtzFilterUnitTests" end time: Oct 11 09:38 MDT
"runHelmholtzFilterUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/TachoSolverUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runTachoSolverUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.42e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.8086e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.285e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000075 s

ExternalInterface:: factorize time 9.1556e-05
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
             time for extra work e.g.,copy rhs:                 0.000001 s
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

tacho:: solve time (10) = 0.000191494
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

tacho:: solve time (10) = 0.000173685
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

ExternalInterface:: analyze time 1.1314e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.775e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000059 s

ExternalInterface:: factorize time 7.1336e-05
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

tacho:: solve time (10) = 0.00016813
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

tacho:: solve time (10) = 0.000174492
tacho:: relative error = 2.1883e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.0011 sec)

Total Time: 0.00118 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Oct 11 09:38 MDT
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/MeshMapUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests
"runMeshMapUnitTests" start time: Oct 11 09:38 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.18e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0111 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00648 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00283 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00115 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00586 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.4e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.36e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00376 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00353 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00332 sec)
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
        = rel_err(0.8, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00369 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00354 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

FILE: /projects/MFNT_Morph/analyze/src/Plato_MeshMap.hpp
FUNCTION: void Plato::Geometry::MeshMap<ScalarT>::setMatrixValues(Plato::Mesh, Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT, Plato::Geometry::MeshMap<ScalarT>::VectorArrayT, Plato::Geometry::MeshMap<ScalarT>::SparseMatrix&) [with ElementT = Plato::Quad4; ScalarT = double; Plato::Mesh = std::shared_ptr<Plato::EngineMesh>; Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT = Kokkos::View<int*, Kokkos::HostSpace>; Plato::Geometry::MeshMap<ScalarT>::VectorArrayT = Kokkos::View<double**, Kokkos::LayoutRight, Kokkos::HostSpace>]
LINE:269
MESSAGE: WARNING: NO PARENT ELEMENT COULD BE FOUND FOR AT LEAST ONE MAPPED NODE IN MESH MAP. TRY INCREASING SEARCH TOLERANCE 



 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
 [FAILED]  (0.00129 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00375 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.215 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.32 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.62 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[47834,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.88 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Oct 11 09:39 MDT
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Oct 11 09:39 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.7e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.2e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (4e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (7e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000116 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.4e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (4.3e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.3e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000631 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Oct 11 09:39 MDT
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Oct 11 09:39 MDT
