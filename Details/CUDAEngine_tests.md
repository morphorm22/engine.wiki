Start testing: Feb 13 05:51 MST
----------------------------------------------------------
1/5 Testing: PlatoTools_UnitTester
1/5 Test: PlatoTools_UnitTester
Command: "/projects/NT_Morph/engine/spack-build-4ovpctp/base/src/tools/unittest/PlatoTools_UnitTester"
Directory: /projects/NT_Morph/engine/spack-build-4ovpctp/base/src/tools/unittest
"PlatoTools_UnitTester" start time: Feb 13 05:51 MST
Output:
----------------------------------------------------------
[==========] Running 28 tests from 3 test suites.
[----------] Global test environment set-up.
[----------] 16 tests from PlatoTestInputData
[ RUN      ] PlatoTestInputData.UniqueStoreRecall
[       OK ] PlatoTestInputData.UniqueStoreRecall (0 ms)
[ RUN      ] PlatoTestInputData.NonUniqueStoreRecall
[       OK ] PlatoTestInputData.NonUniqueStoreRecall (0 ms)
[ RUN      ] PlatoTestInputData.NonUnique_size
[       OK ] PlatoTestInputData.NonUnique_size (0 ms)
[ RUN      ] PlatoTestInputData.NonUnique_getByName
[       OK ] PlatoTestInputData.NonUnique_getByName (0 ms)
[ RUN      ] PlatoTestInputData.NonUniqueSubData
[       OK ] PlatoTestInputData.NonUniqueSubData (0 ms)
[ RUN      ] PlatoTestInputData.NonUniqueSharedData
[       OK ] PlatoTestInputData.NonUniqueSharedData (0 ms)
[ RUN      ] PlatoTestInputData.ParseSharedData
[       OK ] PlatoTestInputData.ParseSharedData (0 ms)
[ RUN      ] PlatoTestInputData.ParseNestedNested
[       OK ] PlatoTestInputData.ParseNestedNested (0 ms)
[ RUN      ] PlatoTestInputData.ParseStage
[       OK ] PlatoTestInputData.ParseStage (0 ms)
[ RUN      ] PlatoTestInputData.Expand
[       OK ] PlatoTestInputData.Expand (0 ms)
[ RUN      ] PlatoTestInputData.ExpandMultiple
[       OK ] PlatoTestInputData.ExpandMultiple (0 ms)
[ RUN      ] PlatoTestInputData.ExpandChild
[       OK ] PlatoTestInputData.ExpandChild (0 ms)
[ RUN      ] PlatoTestInputData.ExpandChildWithDefine
[       OK ] PlatoTestInputData.ExpandChildWithDefine (0 ms)
[ RUN      ] PlatoTestInputData.ExpandNested
[       OK ] PlatoTestInputData.ExpandNested (0 ms)
[ RUN      ] PlatoTestInputData.ExpandNestedWithArray
[       OK ] PlatoTestInputData.ExpandNestedWithArray (0 ms)
[ RUN      ] PlatoTestInputData.RealValuedExpression
[       OK ] PlatoTestInputData.RealValuedExpression (0 ms)
[----------] 16 tests from PlatoTestInputData (1 ms total)

[----------] 11 tests from ParseCSMUtilities
[ RUN      ] ParseCSMUtilities.skipLinesWithComments
[       OK ] ParseCSMUtilities.skipLinesWithComments (0 ms)
[ RUN      ] ParseCSMUtilities.handleVariableSpacing
[       OK ] ParseCSMUtilities.handleVariableSpacing (0 ms)
[ RUN      ] ParseCSMUtilities.handleVariableOrdering
[       OK ] ParseCSMUtilities.handleVariableOrdering (0 ms)
[ RUN      ] ParseCSMUtilities.errorNoDespmtrKeyword
[       OK ] ParseCSMUtilities.errorNoDespmtrKeyword (0 ms)
[ RUN      ] ParseCSMUtilities.errorNoInitialKeyword
[       OK ] ParseCSMUtilities.errorNoInitialKeyword (0 ms)
[ RUN      ] ParseCSMUtilities.errorNoLboundKeyword
[       OK ] ParseCSMUtilities.errorNoLboundKeyword (0 ms)
[ RUN      ] ParseCSMUtilities.errorNoUboundKeyword
[       OK ] ParseCSMUtilities.errorNoUboundKeyword (0 ms)
[ RUN      ] ParseCSMUtilities.errorLboundGreaterThanUbound
[       OK ] ParseCSMUtilities.errorLboundGreaterThanUbound (0 ms)
[ RUN      ] ParseCSMUtilities.errorInitialLessThanLbound
[       OK ] ParseCSMUtilities.errorInitialLessThanLbound (0 ms)
[ RUN      ] ParseCSMUtilities.errorInitialGreaterThanUbound
[       OK ] ParseCSMUtilities.errorInitialGreaterThanUbound (0 ms)
[ RUN      ] ParseCSMUtilities.getCorrectDescriptors
[       OK ] ParseCSMUtilities.getCorrectDescriptors (0 ms)
[----------] 11 tests from ParseCSMUtilities (0 ms total)

[----------] 1 test from FreeFunctions
[ RUN      ] FreeFunctions.stripSpaces
[       OK ] FreeFunctions.stripSpaces (0 ms)
[----------] 1 test from FreeFunctions (0 ms total)

[----------] Global test environment tear-down
[==========] 28 tests from 3 test suites ran. (1 ms total)
[  PASSED  ] 28 tests.
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"PlatoTools_UnitTester" end time: Feb 13 05:51 MST
"PlatoTools_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

Unable to find executable: /projects/NT_Morph/engine/spack-build-4ovpctp/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
2/5 Testing: PlatoXMLGenerator_UnitTester
2/5 Test: PlatoXMLGenerator_UnitTester
Command: ""
Directory: /projects/NT_Morph/engine/spack-build-4ovpctp/base/src/input_generator/unittest
"PlatoXMLGenerator_UnitTester" start time: 
Output:
----------------------------------------------------------
<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"PlatoXMLGenerator_UnitTester" end time: Feb 13 05:51 MST
"PlatoXMLGenerator_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

3/5 Testing: Plato_Operations_UnitTester
3/5 Test: Plato_Operations_UnitTester
Command: "/projects/NT_Morph/engine/spack-build-4ovpctp/base/src/operations/unittest/Plato_Operations_UnitTester"
Directory: /projects/NT_Morph/engine/spack-build-4ovpctp/base/src/operations/unittest
"Plato_Operations_UnitTester" start time: Feb 13 05:51 MST
Output:
----------------------------------------------------------
[==========] Running 14 tests from 2 test suites.
[----------] Global test environment set-up.
[----------] 13 tests from LocalOperation
[ RUN      ] LocalOperation.SystemCall_Error_InputArraySizeMismatch
[       OK ] LocalOperation.SystemCall_Error_InputArraySizeMismatch (0 ms)
[ RUN      ] LocalOperation.SystemCall_Error_OptionsGreaterThanNumParam
[       OK ] LocalOperation.SystemCall_Error_OptionsGreaterThanNumParam (0 ms)
[ RUN      ] LocalOperation.SystemCall_InputArgumentSizeNotDefinedError
[       OK ] LocalOperation.SystemCall_InputArgumentSizeNotDefinedError (0 ms)
[ RUN      ] LocalOperation.SystemCall_InputArgumentLayoutNotDefinedError
[       OK ] LocalOperation.SystemCall_InputArgumentLayoutNotDefinedError (0 ms)
[ RUN      ] LocalOperation.SystemCall_InputArgumentLayourNotSupported_Error
[       OK ] LocalOperation.SystemCall_InputArgumentLayourNotSupported_Error (0 ms)
[ RUN      ] LocalOperation.SystemCall_constructor
[       OK ] LocalOperation.SystemCall_constructor (0 ms)
[ RUN      ] LocalOperation.SystemCallOperation_CallSerialGemma_Delete
Current working directory: /projects/NT_Morph/engine/spack-build-4ovpctp/base/src/operations/unittest
[       OK ] LocalOperation.SystemCallOperation_CallSerialGemma_Delete (2 ms)
[ RUN      ] LocalOperation.SystemCallOperation_Constructor
[       OK ] LocalOperation.SystemCallOperation_Constructor (0 ms)
[ RUN      ] LocalOperation.read_table_1
Token: '#f[Hz]' is not a number. String to double conversion will be skipped.
Token: 'SE[dB]' is not a number. String to double conversion will be skipped.
[       OK ] LocalOperation.read_table_1 (2 ms)
[ RUN      ] LocalOperation.read_table_2
Token: '#f[Hz]' is not a number. String to double conversion will be skipped.
Token: 'SE[dB]' is not a number. String to double conversion will be skipped.
[       OK ] LocalOperation.read_table_2 (2 ms)
[ RUN      ] LocalOperation.parse_tokens
[       OK ] LocalOperation.parse_tokens (0 ms)
[ RUN      ] LocalOperation.compute
[       OK ] LocalOperation.compute (0 ms)
[ RUN      ] LocalOperation.HarvestDataFromFile
Token: '#f[Hz]' is not a number. String to double conversion will be skipped.
Token: 'SE[dB]' is not a number. String to double conversion will be skipped.
[       OK ] LocalOperation.HarvestDataFromFile (2 ms)
[----------] 13 tests from LocalOperation (9 ms total)

[----------] 1 test from EnforceBounds
[ RUN      ] EnforceBounds.applyBounds
[       OK ] EnforceBounds.applyBounds (0 ms)
[----------] 1 test from EnforceBounds (0 ms total)

[----------] Global test environment tear-down
[==========] 14 tests from 2 test suites ran. (9 ms total)
[  PASSED  ] 14 tests.
<end of output>
Test time =   0.22 sec
----------------------------------------------------------
Test Passed.
"Plato_Operations_UnitTester" end time: Feb 13 05:51 MST
"Plato_Operations_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

4/5 Testing: PlatoSu2ToExodus_UnitTester
4/5 Test: PlatoSu2ToExodus_UnitTester
Command: "/projects/NT_Morph/engine/spack-build-4ovpctp/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester"
Directory: /projects/NT_Morph/engine/spack-build-4ovpctp/base/src/Su2ToExodus/unittest
"PlatoSu2ToExodus_UnitTester" start time: Feb 13 05:51 MST
Output:
----------------------------------------------------------
[==========] Running 9 tests from 1 test suite.
[----------] Global test environment set-up.
[----------] 9 tests from PlatoTestSu2ToExodus
[ RUN      ] PlatoTestSu2ToExodus.getNamedIntegerField
[       OK ] PlatoTestSu2ToExodus.getNamedIntegerField (0 ms)
[ RUN      ] PlatoTestSu2ToExodus.readElementConnectivity
[       OK ] PlatoTestSu2ToExodus.readElementConnectivity (0 ms)
[ RUN      ] PlatoTestSu2ToExodus.readNodeCoordinates
[       OK ] PlatoTestSu2ToExodus.readNodeCoordinates (0 ms)
[ RUN      ] PlatoTestSu2ToExodus.readMarks
[       OK ] PlatoTestSu2ToExodus.readMarks (0 ms)
[ RUN      ] PlatoTestSu2ToExodus.readMarks_ESP121Format
[       OK ] PlatoTestSu2ToExodus.readMarks_ESP121Format (0 ms)
[ RUN      ] PlatoTestSu2ToExodus.createNodeSetFromMark
[       OK ] PlatoTestSu2ToExodus.createNodeSetFromMark (0 ms)
[ RUN      ] PlatoTestSu2ToExodus.createSideSetFromMark
[       OK ] PlatoTestSu2ToExodus.createSideSetFromMark (0 ms)
[ RUN      ] PlatoTestSu2ToExodus.getFaceIndex
[       OK ] PlatoTestSu2ToExodus.getFaceIndex (0 ms)
[ RUN      ] PlatoTestSu2ToExodus.readSu2FileFromStream
[       OK ] PlatoTestSu2ToExodus.readSu2FileFromStream (4 ms)
[----------] 9 tests from PlatoTestSu2ToExodus (5 ms total)

[----------] Global test environment tear-down
[==========] 9 tests from 1 test suite ran. (5 ms total)
[  PASSED  ] 9 tests.
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"PlatoSu2ToExodus_UnitTester" end time: Feb 13 05:51 MST
"PlatoSu2ToExodus_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

5/5 Testing: PlatoMainUnitTester
5/5 Test: PlatoMainUnitTester
Command: "/projects/NT_Morph/engine/spack-build-4ovpctp/apps/services/unittest/PlatoMainUnitTester"
Directory: /projects/NT_Morph/engine/spack-build-4ovpctp/apps/services/unittest
"PlatoMainUnitTester" start time: Feb 13 05:51 MST
Output:
----------------------------------------------------------
[==========] Running 613 tests from 36 test suites.
[----------] Global test environment set-up.
[----------] 365 tests from PlatoTest
[ RUN      ] PlatoTest.GradFreeRadius
[       OK ] PlatoTest.GradFreeRadius (0 ms)
[ RUN      ] PlatoTest.GradFreeRosenbrock
[       OK ] PlatoTest.GradFreeRosenbrock (0 ms)
[ RUN      ] PlatoTest.GradFreeGoldsteinPrice
[       OK ] PlatoTest.GradFreeGoldsteinPrice (0 ms)
[ RUN      ] PlatoTest.GradFreeHimmelblau
[       OK ] PlatoTest.GradFreeHimmelblau (0 ms)
[ RUN      ] PlatoTest.GradFreeShiftedEllipse
[       OK ] PlatoTest.GradFreeShiftedEllipse (0 ms)
[ RUN      ] PlatoTest.GradFreeCircle
[       OK ] PlatoTest.GradFreeCircle (0 ms)
[ RUN      ] PlatoTest.output_restart_data_multivector_error
[       OK ] PlatoTest.output_restart_data_multivector_error (0 ms)
[ RUN      ] PlatoTest.output_restart_data_vector_error
[       OK ] PlatoTest.output_restart_data_vector_error (0 ms)
[ RUN      ] PlatoTest.output_restart_data_value_error
[       OK ] PlatoTest.output_restart_data_value_error (0 ms)
[ RUN      ] PlatoTest.output_restart_data_multivector
[       OK ] PlatoTest.output_restart_data_multivector (2 ms)
[ RUN      ] PlatoTest.output_restart_data_vector
[       OK ] PlatoTest.output_restart_data_vector (2 ms)
[ RUN      ] PlatoTest.output_restart_data_value
[       OK ] PlatoTest.output_restart_data_value (2 ms)
[ RUN      ] PlatoTest.read_restart_data_vector
[       OK ] PlatoTest.read_restart_data_vector (2 ms)
[ RUN      ] PlatoTest.read_restart_data_vector_error
[       OK ] PlatoTest.read_restart_data_vector_error (2 ms)
[ RUN      ] PlatoTest.read_restart_data_multivector
[       OK ] PlatoTest.read_restart_data_multivector (2 ms)
[ RUN      ] PlatoTest.read_restart_data_multivector_error
[       OK ] PlatoTest.read_restart_data_multivector_error (2 ms)
[ RUN      ] PlatoTest.read_restart_data_value
[       OK ] PlatoTest.read_restart_data_value (2 ms)
[ RUN      ] PlatoTest.read_restart_data_value_error
[       OK ] PlatoTest.read_restart_data_value_error (2 ms)
[ RUN      ] PlatoTest.IsParticleUnique
[       OK ] PlatoTest.IsParticleUnique (0 ms)
[ RUN      ] PlatoTest.PSO_DataMng
[       OK ] PlatoTest.PSO_DataMng (0 ms)
[ RUN      ] PlatoTest.PSO_IsFileOpenExeption
[       OK ] PlatoTest.PSO_IsFileOpenExeption (2 ms)
[ RUN      ] PlatoTest.PSO_IsVectorEmpty
[       OK ] PlatoTest.PSO_IsVectorEmpty (0 ms)
[ RUN      ] PlatoTest.PSO_PrintStoppingCriterion
[       OK ] PlatoTest.PSO_PrintStoppingCriterion (0 ms)
[ RUN      ] PlatoTest.PSO_PrintDiagnosticsInvalidArgumentsPSO
[       OK ] PlatoTest.PSO_PrintDiagnosticsInvalidArgumentsPSO (0 ms)
[ RUN      ] PlatoTest.PSO_PrintParticleData
[       OK ] PlatoTest.PSO_PrintParticleData (2 ms)
[ RUN      ] PlatoTest.PSO_PrintGlobalBestParticleData
[       OK ] PlatoTest.PSO_PrintGlobalBestParticleData (2 ms)
[ RUN      ] PlatoTest.PSO_PrintDiagnostics
[       OK ] PlatoTest.PSO_PrintDiagnostics (2 ms)
[ RUN      ] PlatoTest.PSO_PrintSolution
[       OK ] PlatoTest.PSO_PrintSolution (2 ms)
[ RUN      ] PlatoTest.PSO_PrintDiagnosticsInvalidArgumentsALPSO
[       OK ] PlatoTest.PSO_PrintDiagnosticsInvalidArgumentsALPSO (0 ms)
[ RUN      ] PlatoTest.PSO_PrintDiagnosticsALPSO
[       OK ] PlatoTest.PSO_PrintDiagnosticsALPSO (2 ms)
[ RUN      ] PlatoTest.PSO_checkInertiaMultiplier
[       OK ] PlatoTest.PSO_checkInertiaMultiplier (0 ms)
[ RUN      ] PlatoTest.PSO_updateTrustRegionMultiplier
[       OK ] PlatoTest.PSO_updateTrustRegionMultiplier (0 ms)
[ RUN      ] PlatoTest.PSO_computeBestObjFunStatistics
[       OK ] PlatoTest.PSO_computeBestObjFunStatistics (0 ms)
[ RUN      ] PlatoTest.PSO_findBestParticlePositions_BoundConstrainedStageMng
[       OK ] PlatoTest.PSO_findBestParticlePositions_BoundConstrainedStageMng (0 ms)
[ RUN      ] PlatoTest.PSO_BoundConstrainedStageMng
[       OK ] PlatoTest.PSO_BoundConstrainedStageMng (0 ms)
[ RUN      ] PlatoTest.PSO_AugmentedLagrangianStageMng
[       OK ] PlatoTest.PSO_AugmentedLagrangianStageMng (0 ms)
[ RUN      ] PlatoTest.PSO_ParserBCPSO
[       OK ] PlatoTest.PSO_ParserBCPSO (0 ms)
[ RUN      ] PlatoTest.PSO_ParserALPSO
[       OK ] PlatoTest.PSO_ParserALPSO (0 ms)
[ RUN      ] PlatoTest.PSO_ParserOutputStageName
[       OK ] PlatoTest.PSO_ParserOutputStageName (0 ms)
[ RUN      ] PlatoTest.PSO_ParserCriteriaData
[       OK ] PlatoTest.PSO_ParserCriteriaData (0 ms)
[ RUN      ] PlatoTest.PSO_SolveBCPSO_Rosenbrock

NUM ITERATIONS = 430

OBJECTIVE: BEST = 7.32448e-09, MEAN = 0.000270479, STDDEV = 0.000758293


****** Optimization stopping due to mean objective function tolerance being met. ******


CONTROL[0]: BEST = 0.999914, MEAN = 1.0021, STDDEV = 0.00620596
CONTROL[1]: BEST = 0.999829, MEAN = 1.00459, STDDEV = 0.0133573
[       OK ] PlatoTest.PSO_SolveBCPSO_Rosenbrock (27 ms)
[ RUN      ] PlatoTest.PSO_SolveBCPSO_GoldsteinPrice

NUM ITERATIONS = 235

OBJECTIVE: BEST = 3, MEAN = 3.0008, STDDEV = 0.00245993


****** Optimization stopping due to trust region multiplier tolerance being met. ******


CONTROL[0]: BEST = 4.89683e-09, MEAN = 0.000256772, STDDEV = 0.000977146
CONTROL[1]: BEST = -1, MEAN = -1.00029, STDDEV = 0.000899968
[       OK ] PlatoTest.PSO_SolveBCPSO_GoldsteinPrice (28 ms)
[ RUN      ] PlatoTest.PSO_SolveBCPSO_Himmelblau

NUM ITERATIONS = 170

OBJECTIVE: BEST = 1.90938e-11, MEAN = 0.00349812, STDDEV = 0.0103025


****** Optimization stopping due to global best objective function tolerance being met. ******


CONTROL[0]: BEST = 3, MEAN = 3.00199, STDDEV = 0.00722088
CONTROL[1]: BEST = 2, MEAN = 1.99479, STDDEV = 0.0145946
[       OK ] PlatoTest.PSO_SolveBCPSO_Himmelblau (5 ms)
[ RUN      ] PlatoTest.PSO_SolveBCPSO_Circle

NUM ITERATIONS = 152

OBJECTIVE: BEST = 3.78504e-09, MEAN = 0.000445692, STDDEV = 0.00123547


****** Optimization stopping due to mean objective function tolerance being met. ******


CONTROL[0]: BEST = 0.750061, MEAN = 0.750095, STDDEV = 0.0108191
CONTROL[1]: BEST = 0.599995, MEAN = 0.604313, STDDEV = 0.012977
[       OK ] PlatoTest.PSO_SolveBCPSO_Circle (5 ms)
[ RUN      ] PlatoTest.PSO_SolveBCPSO_Circle_Restart

NUM ITERATIONS = 50

OBJECTIVE: BEST = 0.000321426, MEAN = 0.0880995, STDDEV = 0.129021


****** Optimization stopping due to exceeding maximum number of iterations. ******


CONTROL[0]: BEST = 0.764641, MEAN = 0.669556, STDDEV = 0.203056
CONTROL[1]: BEST = 0.607316, MEAN = 0.514805, STDDEV = 0.129107

NUM ITERATIONS = 139

OBJECTIVE: BEST = 2.3378e-11, MEAN = 0.00421394, STDDEV = 0.0115692


****** Optimization stopping due to global best objective function tolerance being met. ******


CONTROL[0]: BEST = 0.749997, MEAN = 0.764554, STDDEV = 0.0503761
CONTROL[1]: BEST = 0.600003, MEAN = 0.587043, STDDEV = 0.0277125
[       OK ] PlatoTest.PSO_SolveBCPSO_Circle_Restart (21 ms)
[ RUN      ] PlatoTest.PSO_SolveBCPSO_Rocket
NUM ITERATIONS = 53
NUM FUNCTION EVALUATIONS = 530
OBJECTIVE: GLOBAL BEST = 6.07787e-09, MEAN = 4.87038e-07, STDDEV = 6.33946e-07


****** Optimization stopping due to standard deviation tolerance being met. ******


CONTROL[0]: BEST = 0.0752962, MEAN = 0.0754451, STDDEV = 0.00126933
CONTROL[1]: BEST = 0.00498871, MEAN = 0.00498831, STDDEV = 5.62329e-05
[       OK ] PlatoTest.PSO_SolveBCPSO_Rocket (41 ms)
[ RUN      ] PlatoTest.PSO_SolveALPSO_RosenbrockObj_RadiusConstr

NUM ITERATIONS = 67

OBJECTIVE: BEST = 1.3343e-06, MEAN = 0.000468306, STDDEV = 0.00128768

CONSTRAINT #0: BEST = -0.0204769, MEAN = -0.00581456, STDDEV = 0.00507206


****** Optimization stopping due to mean objective function tolerance being met. ******


CONTROL[0]: BEST = 0.999182, MEAN = 0.998832, STDDEV = 0.00140759
CONTROL[1]: BEST = 0.998284, MEAN = 0.998256, STDDEV = 0.00134735
[       OK ] PlatoTest.PSO_SolveALPSO_RosenbrockObj_RadiusConstr (73 ms)
[ RUN      ] PlatoTest.PSO_SolveALPSO_HimmelblauObj_ShiftedEllipseConstr

NUM ITERATIONS = 76

OBJECTIVE: BEST = 1.54608e-08, MEAN = 0.000460122, STDDEV = 0.00101871

CONSTRAINT #0: BEST = -0.201026, MEAN = -0.199011, STDDEV = 0.00126585


****** Optimization stopping due to mean objective function tolerance being met. ******


CONTROL[0]: BEST = -3.77929, MEAN = -3.78, STDDEV = 0.00141036
CONTROL[1]: BEST = -3.28318, MEAN = -3.28287, STDDEV = 0.00272672
[       OK ] PlatoTest.PSO_SolveALPSO_HimmelblauObj_ShiftedEllipseConstr (82 ms)
[ RUN      ] PlatoTest.PSO_SolveALPSO_CircleObj_RadiusConstr

NUM ITERATIONS = 36

OBJECTIVE: BEST = 4.45125e-06, MEAN = 0.000482769, STDDEV = 0.00094807

CONSTRAINT #0: BEST = -0.120369, MEAN = -0.0713898, STDDEV = 0.0264548


****** Optimization stopping due to mean objective function tolerance being met. ******


CONTROL[0]: BEST = 0.75211, MEAN = 0.7507, STDDEV = 0.00738217
CONTROL[1]: BEST = 0.600012, MEAN = 0.603995, STDDEV = 0.0149315
[       OK ] PlatoTest.PSO_SolveALPSO_CircleObj_RadiusConstr (11 ms)
[ RUN      ] PlatoTest.PSO_SolveALPSO_CircleObj_RadiusEqConstr

NUM ITERATIONS = 424

OBJECTIVE: BEST = 2.67802, MEAN = 2.6785, STDDEV = 0.000497697

CONSTRAINT #0: BEST = 5.53497e-06, MEAN = 8.4881e-05, STDDEV = 0.000665299


****** Optimization stopping due to standard deviation tolerance being met. ******


CONTROL[0]: BEST = 0.31337, MEAN = 0.313637, STDDEV = 0.00078129
CONTROL[1]: BEST = 0.949634, MEAN = 0.949587, STDDEV = 0.000368554
[       OK ] PlatoTest.PSO_SolveALPSO_CircleObj_RadiusEqConstr (462 ms)
[ RUN      ] PlatoTest.ProxyApp
[       OK ] PlatoTest.ProxyApp (0 ms)
[ RUN      ] PlatoTest.ProxyPerformer
[       OK ] PlatoTest.ProxyPerformer (0 ms)
[ RUN      ] PlatoTest.HessianLBFGS
[       OK ] PlatoTest.HessianLBFGS (0 ms)
[ RUN      ] PlatoTest.AlgebraicRocketModel
Time = 0.000000,	 Thrust = 0.000000,	 Pressure = 3500000.000000
Time = 0.100000,	 Thrust = 6796.776934,	 Pressure = 3189475.868906
Time = 0.200000,	 Thrust = 6867.466659,	 Pressure = 3222646.886585
Time = 0.300000,	 Thrust = 6938.714081,	 Pressure = 3256079.602945
Time = 0.400000,	 Thrust = 7010.522207,	 Pressure = 3289775.428410
Time = 0.500000,	 Thrust = 7082.894052,	 Pressure = 3323735.777493
Time = 0.600000,	 Thrust = 7155.832637,	 Pressure = 3357962.068799
Time = 0.700000,	 Thrust = 7229.340995,	 Pressure = 3392455.725026
Time = 0.800000,	 Thrust = 7303.422167,	 Pressure = 3427218.172967
Time = 0.900000,	 Thrust = 7378.079202,	 Pressure = 3462250.843510
Time = 1.000000,	 Thrust = 7453.315158,	 Pressure = 3497555.171645
Time = 1.100000,	 Thrust = 7529.133102,	 Pressure = 3533132.596459
Time = 1.200000,	 Thrust = 7605.536110,	 Pressure = 3568984.561141
Time = 1.300000,	 Thrust = 7682.527265,	 Pressure = 3605112.512986
Time = 1.400000,	 Thrust = 7760.109660,	 Pressure = 3641517.903390
Time = 1.500000,	 Thrust = 7838.286398,	 Pressure = 3678202.187858
Time = 1.600000,	 Thrust = 7917.060590,	 Pressure = 3715166.826005
Time = 1.700000,	 Thrust = 7996.435353,	 Pressure = 3752413.281553
Time = 1.800000,	 Thrust = 8076.413817,	 Pressure = 3789943.022338
Time = 1.900000,	 Thrust = 8156.999118,	 Pressure = 3827757.520309
Time = 2.000000,	 Thrust = 8238.194402,	 Pressure = 3865858.251529
Time = 2.100000,	 Thrust = 8320.002823,	 Pressure = 3904246.696179
Time = 2.200000,	 Thrust = 8402.427544,	 Pressure = 3942924.338558
Time = 2.300000,	 Thrust = 8485.471737,	 Pressure = 3981892.667086
Time = 2.400000,	 Thrust = 8569.138584,	 Pressure = 4021153.174302
Time = 2.500000,	 Thrust = 8653.431272,	 Pressure = 4060707.356871
Time = 2.600000,	 Thrust = 8738.353002,	 Pressure = 4100556.715582
Time = 2.700000,	 Thrust = 8823.906979,	 Pressure = 4140702.755352
Time = 2.800000,	 Thrust = 8910.096420,	 Pressure = 4181146.985224
Time = 2.900000,	 Thrust = 8996.924549,	 Pressure = 4221890.918373
Time = 3.000000,	 Thrust = 9084.394600,	 Pressure = 4262936.072103
Time = 3.100000,	 Thrust = 9172.509815,	 Pressure = 4304283.967855
Time = 3.200000,	 Thrust = 9261.273446,	 Pressure = 4345936.131201
Time = 3.300000,	 Thrust = 9350.688751,	 Pressure = 4387894.091851
Time = 3.400000,	 Thrust = 9440.759000,	 Pressure = 4430159.383654
Time = 3.500000,	 Thrust = 9531.487471,	 Pressure = 4472733.544597
Time = 3.600000,	 Thrust = 9622.877450,	 Pressure = 4515618.116809
Time = 3.700000,	 Thrust = 9714.932231,	 Pressure = 4558814.646561
Time = 3.800000,	 Thrust = 9807.655120,	 Pressure = 4602324.684271
Time = 3.900000,	 Thrust = 9901.049429,	 Pressure = 4646149.784500
Time = 4.000000,	 Thrust = 9995.118479,	 Pressure = 4690291.505959
Time = 4.100000,	 Thrust = 10089.865601,	 Pressure = 4734751.411506
Time = 4.200000,	 Thrust = 10185.294136,	 Pressure = 4779531.068152
Time = 4.300000,	 Thrust = 10281.407429,	 Pressure = 4824632.047059
Time = 4.400000,	 Thrust = 10378.208840,	 Pressure = 4870055.923544
Time = 4.500000,	 Thrust = 10475.701734,	 Pressure = 4915804.277078
Time = 4.600000,	 Thrust = 10573.889486,	 Pressure = 4961878.691292
Time = 4.700000,	 Thrust = 10672.775479,	 Pressure = 5008280.753973
Time = 4.800000,	 Thrust = 10772.363106,	 Pressure = 5055012.057070
Time = 4.900000,	 Thrust = 10872.655769,	 Pressure = 5102074.196693
Time = 5.000000,	 Thrust = 10973.656877,	 Pressure = 5149468.773115
Time = 5.100000,	 Thrust = 11075.369851,	 Pressure = 5197197.390776
Time = 5.200000,	 Thrust = 11177.798117,	 Pressure = 5245261.658282
Time = 5.300000,	 Thrust = 11280.945113,	 Pressure = 5293663.188404
Time = 5.400000,	 Thrust = 11384.814285,	 Pressure = 5342403.598088
Time = 5.500000,	 Thrust = 11489.409087,	 Pressure = 5391484.508447
Time = 5.600000,	 Thrust = 11594.732983,	 Pressure = 5440907.544768
Time = 5.700000,	 Thrust = 11700.789446,	 Pressure = 5490674.336514
Time = 5.800000,	 Thrust = 11807.581956,	 Pressure = 5540786.517322
Time = 5.900000,	 Thrust = 11915.114005,	 Pressure = 5591245.725007
Time = 6.000000,	 Thrust = 12023.389091,	 Pressure = 5642053.601564
Time = 6.100000,	 Thrust = 12132.410723,	 Pressure = 5693211.793166
Time = 6.200000,	 Thrust = 12242.182417,	 Pressure = 5744721.950170
Time = 6.300000,	 Thrust = 12352.707699,	 Pressure = 5796585.727117
Time = 6.400000,	 Thrust = 12463.990105,	 Pressure = 5848804.782732
Time = 6.500000,	 Thrust = 12576.033179,	 Pressure = 5901380.779926
Time = 6.600000,	 Thrust = 12688.840471,	 Pressure = 5954315.385800
Time = 6.700000,	 Thrust = 12802.415546,	 Pressure = 6007610.271644
Time = 6.800000,	 Thrust = 12916.761972,	 Pressure = 6061267.112939
Time = 6.900000,	 Thrust = 13031.883330,	 Pressure = 6115287.589358
Time = 7.000000,	 Thrust = 13147.783208,	 Pressure = 6169673.384769
Time = 7.100000,	 Thrust = 13264.465203,	 Pressure = 6224426.187236
Time = 7.200000,	 Thrust = 13381.932921,	 Pressure = 6279547.689019
Time = 7.300000,	 Thrust = 13500.189979,	 Pressure = 6335039.586578
Time = 7.400000,	 Thrust = 13619.240000,	 Pressure = 6390903.580574
Time = 7.500000,	 Thrust = 13739.086617,	 Pressure = 6447141.375867
Time = 7.600000,	 Thrust = 13859.733473,	 Pressure = 6503754.681522
Time = 7.700000,	 Thrust = 13981.184218,	 Pressure = 6560745.210809
Time = 7.800000,	 Thrust = 14103.442513,	 Pressure = 6618114.681203
Time = 7.900000,	 Thrust = 14226.512026,	 Pressure = 6675864.814388
Time = 8.000000,	 Thrust = 14350.396436,	 Pressure = 6733997.336257
Time = 8.100000,	 Thrust = 14475.099430,	 Pressure = 6792513.976911
Time = 8.200000,	 Thrust = 14600.624703,	 Pressure = 6851416.470668
Time = 8.300000,	 Thrust = 14726.975961,	 Pressure = 6910706.556056
Time = 8.400000,	 Thrust = 14854.156917,	 Pressure = 6970385.975818
Time = 8.500000,	 Thrust = 14982.171294,	 Pressure = 7030456.476916
Time = 8.600000,	 Thrust = 15111.022824,	 Pressure = 7090919.810527
Time = 8.700000,	 Thrust = 15240.715249,	 Pressure = 7151777.732051
Time = 8.800000,	 Thrust = 15371.252317,	 Pressure = 7213032.001107
Time = 8.900000,	 Thrust = 15502.637789,	 Pressure = 7274684.381535
Time = 9.000000,	 Thrust = 15634.875430,	 Pressure = 7336736.641401
Time = 9.100000,	 Thrust = 15767.969020,	 Pressure = 7399190.552996
Time = 9.200000,	 Thrust = 15901.922342,	 Pressure = 7462047.892837
Time = 9.300000,	 Thrust = 16036.739193,	 Pressure = 7525310.441670
Time = 9.400000,	 Thrust = 16172.423377,	 Pressure = 7588979.984471
Time = 9.500000,	 Thrust = 16308.978705,	 Pressure = 7653058.310446
Time = 9.600000,	 Thrust = 16446.409000,	 Pressure = 7717547.213033
Time = 9.700000,	 Thrust = 16584.718094,	 Pressure = 7782448.489908
Time = 9.800000,	 Thrust = 16723.909825,	 Pressure = 7847763.942977
Time = 9.900000,	 Thrust = 16863.988044,	 Pressure = 7913495.378386
[       OK ] PlatoTest.AlgebraicRocketModel (0 ms)
[ RUN      ] PlatoTest.IsOperationDefinedCheck
[       OK ] PlatoTest.IsOperationDefinedCheck (0 ms)
[ RUN      ] PlatoTest.IsSharedDataLayoutDefinedCheck
[       OK ] PlatoTest.IsSharedDataLayoutDefinedCheck (0 ms)
[ RUN      ] PlatoTest.IsSharedDataArgumentDefinedCheck
[       OK ] PlatoTest.IsSharedDataArgumentDefinedCheck (0 ms)
[ RUN      ] PlatoTest.KokkosVector
[       OK ] PlatoTest.KokkosVector (0 ms)
[ RUN      ] PlatoTest.KokkosReductionOperations
[       OK ] PlatoTest.KokkosReductionOperations (0 ms)
[ RUN      ] PlatoTest.KokkosNonlinearProgrammingUpdate
[       OK ] PlatoTest.KokkosNonlinearProgrammingUpdate (0 ms)
[ RUN      ] PlatoTest.SingleOperationInputDataTest
[       OK ] PlatoTest.SingleOperationInputDataTest (0 ms)
[ RUN      ] PlatoTest.MultipleOperationsInputDataTest
[       OK ] PlatoTest.MultipleOperationsInputDataTest (0 ms)
[ RUN      ] PlatoTest.StageInputDataTest
[       OK ] PlatoTest.StageInputDataTest (0 ms)
[ RUN      ] PlatoTest.OptimalityCriteriaEngineStageData
[       OK ] PlatoTest.OptimalityCriteriaEngineStageData (0 ms)
[ RUN      ] PlatoTest.DistributedReductions_minloc
[       OK ] PlatoTest.DistributedReductions_minloc (0 ms)
[ RUN      ] PlatoTest.StandardVectorReductions_minloc
[       OK ] PlatoTest.StandardVectorReductions_minloc (0 ms)
[ RUN      ] PlatoTest.CommWrapperIsInit

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_CommWrapper.hpp
FUNCTION: int Plato::CommWrapper::size() const
LINE:179
MESSAGE: NULL MPI COMMUNICATOR DETECTED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_CommWrapper.hpp
FUNCTION: int Plato::CommWrapper::myProcID() const
LINE:202
MESSAGE: NULL MPI COMMUNICATOR DETECTED.
[       OK ] PlatoTest.CommWrapperIsInit (0 ms)
[ RUN      ] PlatoTest.size
[       OK ] PlatoTest.size (0 ms)
[ RUN      ] PlatoTest.scale
[       OK ] PlatoTest.scale (0 ms)
[ RUN      ] PlatoTest.entryWiseProduct
[       OK ] PlatoTest.entryWiseProduct (0 ms)
[ RUN      ] PlatoTest.modulus
[       OK ] PlatoTest.modulus (0 ms)
[ RUN      ] PlatoTest.dot
[       OK ] PlatoTest.dot (0 ms)
[ RUN      ] PlatoTest.data
[       OK ] PlatoTest.data (0 ms)
[ RUN      ] PlatoTest.fill
[       OK ] PlatoTest.fill (0 ms)
[ RUN      ] PlatoTest.create
[       OK ] PlatoTest.create (0 ms)
[ RUN      ] PlatoTest.MultiVector
[       OK ] PlatoTest.MultiVector (0 ms)
[ RUN      ] PlatoTest.StandardMultiVector_setData
[       OK ] PlatoTest.StandardMultiVector_setData (0 ms)
[ RUN      ] PlatoTest.StandardVectorReductionOperations
[       OK ] PlatoTest.StandardVectorReductionOperations (0 ms)
[ RUN      ] PlatoTest.DistributedReductionOperations
[       OK ] PlatoTest.DistributedReductionOperations (0 ms)
[ RUN      ] PlatoTest.DistributedVector
[       OK ] PlatoTest.DistributedVector (0 ms)
[ RUN      ] PlatoTest.IsFileOpenExeption
[       OK ] PlatoTest.IsFileOpenExeption (2 ms)
[ RUN      ] PlatoTest.IsVectorEmpty
[       OK ] PlatoTest.IsVectorEmpty (0 ms)
[ RUN      ] PlatoTest.CheckForCCSAdiagnosticsErrors
[       OK ] PlatoTest.CheckForCCSAdiagnosticsErrors (4 ms)
[ RUN      ] PlatoTest.PrintCCSAdiagnosticsInvalidArguments
[       OK ] PlatoTest.PrintCCSAdiagnosticsInvalidArguments (2 ms)
[ RUN      ] PlatoTest.PrintCCSAdiagnosticsHeader
[       OK ] PlatoTest.PrintCCSAdiagnosticsHeader (2 ms)
[ RUN      ] PlatoTest.PrintDiagnosticsOneConstraintsCCSA
[       OK ] PlatoTest.PrintDiagnosticsOneConstraintsCCSA (2 ms)
[ RUN      ] PlatoTest.PrintDiagnosticsTwoConstraintsCCSA
[       OK ] PlatoTest.PrintDiagnosticsTwoConstraintsCCSA (2 ms)
[ RUN      ] PlatoTest.PrintOptimalityCriteriaDiagnosticsInvalidArguments
[       OK ] PlatoTest.PrintOptimalityCriteriaDiagnosticsInvalidArguments (2 ms)
[ RUN      ] PlatoTest.PrintDiagnosticsOneConstraintsOC
[       OK ] PlatoTest.PrintDiagnosticsOneConstraintsOC (2 ms)
[ RUN      ] PlatoTest.PrintDiagnosticsTwoConstraintsOC
[       OK ] PlatoTest.PrintDiagnosticsTwoConstraintsOC (2 ms)
[ RUN      ] PlatoTest.PrintKsbcDiagnosticsInvalidArguments
[       OK ] PlatoTest.PrintKsbcDiagnosticsInvalidArguments (0 ms)
[ RUN      ] PlatoTest.PrintDiagnosticsKSBC
[       OK ] PlatoTest.PrintDiagnosticsKSBC (2 ms)
[ RUN      ] PlatoTest.PrintDiagnosticsKSAL_1
[       OK ] PlatoTest.PrintDiagnosticsKSAL_1 (2 ms)
[ RUN      ] PlatoTest.PrintDiagnosticsKSAL_2
[       OK ] PlatoTest.PrintDiagnosticsKSAL_2 (2 ms)
[ RUN      ] PlatoTest.PrintKsalDiagnosticsInvalidArguments
[       OK ] PlatoTest.PrintKsalDiagnosticsInvalidArguments (0 ms)
[ RUN      ] PlatoTest.TestStoppingCriterionOutputAlgorithm
[       OK ] PlatoTest.TestStoppingCriterionOutputAlgorithm (0 ms)
[ RUN      ] PlatoTest.OptimalityCriteriaObjectiveTest
[       OK ] PlatoTest.OptimalityCriteriaObjectiveTest (0 ms)
[ RUN      ] PlatoTest.OptimalityCriteriaInequalityTestOne
[       OK ] PlatoTest.OptimalityCriteriaInequalityTestOne (0 ms)
[ RUN      ] PlatoTest.OptimalityCriteriaDataMng
[       OK ] PlatoTest.OptimalityCriteriaDataMng (0 ms)
[ RUN      ] PlatoTest.OptimalityCriteriaStageMngSimpleTest
[       OK ] PlatoTest.OptimalityCriteriaStageMngSimpleTest (0 ms)
[ RUN      ] PlatoTest.SynthesisOptimizationSubProblemOne
[       OK ] PlatoTest.SynthesisOptimizationSubProblemOne (0 ms)
[ RUN      ] PlatoTest.SynthesisOptimizationSubProblemTwo
[       OK ] PlatoTest.SynthesisOptimizationSubProblemTwo (6 ms)
[ RUN      ] PlatoTest.OptimalityCriteria
[       OK ] PlatoTest.OptimalityCriteria (0 ms)
[ RUN      ] PlatoTest.HostOptimalityCriteriaUpdate
[       OK ] PlatoTest.HostOptimalityCriteriaUpdate (0 ms)
[ RUN      ] PlatoTest.DualDataFactory
[       OK ] PlatoTest.DualDataFactory (0 ms)
[ RUN      ] PlatoTest.StateDataFactory
[       OK ] PlatoTest.StateDataFactory (0 ms)
[ RUN      ] PlatoTest.ControlDataFactory
[       OK ] PlatoTest.ControlDataFactory (0 ms)
[ RUN      ] PlatoTest.ReducedSpaceTrustRegionStageMngTestOne
[       OK ] PlatoTest.ReducedSpaceTrustRegionStageMngTestOne (17 ms)
[ RUN      ] PlatoTest.ReducedSpaceTrustRegionStageMngTestTwo
[       OK ] PlatoTest.ReducedSpaceTrustRegionStageMngTestTwo (10 ms)
[ RUN      ] PlatoTest.PERF_KelleySachsBoundConstrainedTopo
[       OK ] PlatoTest.PERF_KelleySachsBoundConstrainedTopo (718 ms)
[ RUN      ] PlatoTest.PERF_KelleySachsBoundConstrainedTopo_LBFGS
[       OK ] PlatoTest.PERF_KelleySachsBoundConstrainedTopo_LBFGS (1052 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedRosenbrock
[       OK ] PlatoTest.KelleySachsBoundConstrainedRosenbrock (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedCircle
[       OK ] PlatoTest.KelleySachsBoundConstrainedCircle (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne
[       OK ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedHimmelblauTwo
[       OK ] PlatoTest.KelleySachsBoundConstrainedHimmelblauTwo (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne_LBFGS
[       OK ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne_LBFGS (1 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne_NoHessian
[       OK ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne_NoHessian (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedGoldsteinPrice
[       OK ] PlatoTest.KelleySachsBoundConstrainedGoldsteinPrice (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedGoldsteinPrice_LBFGS
[       OK ] PlatoTest.KelleySachsBoundConstrainedGoldsteinPrice_LBFGS (4 ms)
[ RUN      ] PlatoTest.LinearCriterionHessian
[       OK ] PlatoTest.LinearCriterionHessian (0 ms)
[ RUN      ] PlatoTest.CentralDifferenceHessian
[       OK ] PlatoTest.CentralDifferenceHessian (0 ms)
[ RUN      ] PlatoTest.TrustRegionAlgorithmDataMng
[       OK ] PlatoTest.TrustRegionAlgorithmDataMng (0 ms)
[ RUN      ] PlatoTest.RosenbrockCriterion
[       OK ] PlatoTest.RosenbrockCriterion (0 ms)
[ RUN      ] PlatoTest.CircleCriterion
[       OK ] PlatoTest.CircleCriterion (0 ms)
[ RUN      ] PlatoTest.RadiusCriterion
[       OK ] PlatoTest.RadiusCriterion (0 ms)
[ RUN      ] PlatoTest.AnalyticalGradient
[       OK ] PlatoTest.AnalyticalGradient (0 ms)
[ RUN      ] PlatoTest.AnalyticalHessian
[       OK ] PlatoTest.AnalyticalHessian (0 ms)
[ RUN      ] PlatoTest.Preconditioner
[       OK ] PlatoTest.Preconditioner (0 ms)
[ RUN      ] PlatoTest.CriterionList
[       OK ] PlatoTest.CriterionList (0 ms)
[ RUN      ] PlatoTest.GradientOperatorList
[       OK ] PlatoTest.GradientOperatorList (0 ms)
[ RUN      ] PlatoTest.LinearOperatorList
[       OK ] PlatoTest.LinearOperatorList (0 ms)
[ RUN      ] PlatoTest.SteihaugTointSolver
[       OK ] PlatoTest.SteihaugTointSolver (0 ms)
[ RUN      ] PlatoTest.TrustRegionStepMng
[       OK ] PlatoTest.TrustRegionStepMng (0 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_1
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_1 (0 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_2
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_2 (0 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianCircleRadius_1
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianCircleRadius_1 (0 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianCircleRadius_2
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianCircleRadius_2 (0 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianGoldsteinPriceShiftedEllipse_1
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianGoldsteinPriceShiftedEllipse_1 (0 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianGoldsteinPriceShiftedEllipse_2
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianGoldsteinPriceShiftedEllipse_2 (0 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianHimmelblauShiftedEllipse_1
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianHimmelblauShiftedEllipse_1 (2 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianHimmelblauShiftedEllipse_2
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianHimmelblauShiftedEllipse_2 (3 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_1_LBFGS
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_1_LBFGS (2 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_2_LBFGS
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_2_LBFGS (2 ms)
[ RUN      ] PlatoTest.UnconstrainedMethodMovingAsymptotesDataMng
[       OK ] PlatoTest.UnconstrainedMethodMovingAsymptotesDataMng (0 ms)
[ RUN      ] PlatoTest.is_diagnostic_file_close
[       OK ] PlatoTest.is_diagnostic_file_close (0 ms)
[ RUN      ] PlatoTest.write_umma_diagnostics_header_plus_data
[       OK ] PlatoTest.write_umma_diagnostics_header_plus_data (8 ms)
[ RUN      ] PlatoTest.get_umma_stop_criterion_description
[       OK ] PlatoTest.get_umma_stop_criterion_description (0 ms)
[ RUN      ] PlatoTest.PERF_UnconstrainedMethodMovingAsymptotes
[       OK ] PlatoTest.PERF_UnconstrainedMethodMovingAsymptotes (1311 ms)
[ RUN      ] PlatoTest.DeviceProject
[       OK ] PlatoTest.DeviceProject (1 ms)
[ RUN      ] PlatoTest.DeviceComputeActiveAndInactiveSet
[       OK ] PlatoTest.DeviceComputeActiveAndInactiveSet (0 ms)
[ RUN      ] PlatoTest.HostProject
[       OK ] PlatoTest.HostProject (0 ms)
[ RUN      ] PlatoTest.CheckInitialGuessIsSet
[       OK ] PlatoTest.CheckInitialGuessIsSet (0 ms)
[ RUN      ] PlatoTest.CheckBounds
[       OK ] PlatoTest.CheckBounds (0 ms)
[ RUN      ] PlatoTest.CheckInitialGuess
[       OK ] PlatoTest.CheckInitialGuess (0 ms)
[ RUN      ] PlatoTest.HostComputeActiveAndInactiveSet
[       OK ] PlatoTest.HostComputeActiveAndInactiveSet (0 ms)
[ RUN      ] PlatoTest.StructuralTopologyOptimization_ElementStiffnessMatrix
[       OK ] PlatoTest.StructuralTopologyOptimization_ElementStiffnessMatrix (0 ms)
[ RUN      ] PlatoTest.StructuralTopologyOptimization_Solve
[       OK ] PlatoTest.StructuralTopologyOptimization_Solve (9 ms)
[ RUN      ] PlatoTest.StructuralTopologyOptimization_ComplianceObjective_Gradient_Hessian
[       OK ] PlatoTest.StructuralTopologyOptimization_ComplianceObjective_Gradient_Hessian (9 ms)
[ RUN      ] PlatoTest.StructuralTopologyOptimization_ApplySensitivityFilter
[       OK ] PlatoTest.StructuralTopologyOptimization_ApplySensitivityFilter (9 ms)
[ RUN      ] PlatoTest.EpetraVectorSize
[       OK ] PlatoTest.EpetraVectorSize (0 ms)
[ RUN      ] PlatoTest.EpetraVectorScale
[       OK ] PlatoTest.EpetraVectorScale (0 ms)
[ RUN      ] PlatoTest.EpetraVectorEntryWiseProduct
[       OK ] PlatoTest.EpetraVectorEntryWiseProduct (0 ms)
[ RUN      ] PlatoTest.EpetraVectorModulus
[       OK ] PlatoTest.EpetraVectorModulus (0 ms)
[ RUN      ] PlatoTest.EpetraVectorDot
[       OK ] PlatoTest.EpetraVectorDot (0 ms)
[ RUN      ] PlatoTest.EpetraVectorFill
[       OK ] PlatoTest.EpetraVectorFill (0 ms)
[ RUN      ] PlatoTest.EpetraVectorCreate
[       OK ] PlatoTest.EpetraVectorCreate (0 ms)
[ RUN      ] PlatoTest.EpetraVectorData
[       OK ] PlatoTest.EpetraVectorData (0 ms)
[ RUN      ] PlatoTest.ProxyCompliance
[       OK ] PlatoTest.ProxyCompliance (9 ms)
[ RUN      ] PlatoTest.ProxyVolume
[       OK ] PlatoTest.ProxyVolume (0 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoOptimalityCriteriaLightInterface
[       OK ] PlatoTest.PERF_SolveStrucTopoOptimalityCriteriaLightInterface (561 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_1
[       OK ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_1 (2958 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_2
[       OK ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_2 (964 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_3
[       OK ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_3 (1521 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_4
[       OK ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_4 (1877 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_5
[       OK ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_5 (3804 ms)
[ DISABLED ] PlatoTest.DISABLED_PERF_CheckSimpleTopoProxyCriteria
[ RUN      ] PlatoTest.ReadCorrelationMatrixFile
[       OK ] PlatoTest.ReadCorrelationMatrixFile (2 ms)
[ RUN      ] PlatoTest.CopyCorrelationMatrix
[       OK ] PlatoTest.CopyCorrelationMatrix (0 ms)
[ RUN      ] PlatoTest.SetCorrelationMatrix
[       OK ] PlatoTest.SetCorrelationMatrix (2 ms)
[ RUN      ] PlatoTest.ComputeCorrelationMisfit
[       OK ] PlatoTest.ComputeCorrelationMisfit (0 ms)
[ RUN      ] PlatoTest.SromCorrelation
[       OK ] PlatoTest.SromCorrelation (0 ms)
[ RUN      ] PlatoTest.stats_mean
[       OK ] PlatoTest.stats_mean (0 ms)
[ RUN      ] PlatoTest.stats_stddev
[       OK ] PlatoTest.stats_stddev (0 ms)
[ RUN      ] PlatoTest.stats_stddev_one_value
[       OK ] PlatoTest.stats_stddev_one_value (0 ms)
[ RUN      ] PlatoTest.ComputeMonteCarloDataErrors
[       OK ] PlatoTest.ComputeMonteCarloDataErrors (0 ms)
[ RUN      ] PlatoTest.ComputeMonteCarloData
[       OK ] PlatoTest.ComputeMonteCarloData (0 ms)
[ RUN      ] PlatoTest.ComputeUnnormalizedSamples

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_ErrorChecks.hpp
FUNCTION: void Plato::error::check_dimension_mismatch(const Plato::Vector<ScalarType, OrdinalType>&, const Plato::Vector<ScalarType, OrdinalType>&) [with ScalarType = double; OrdinalType = long unsigned int]
LINE:149
MESSAGE: DIMENSION MISMATCH! VEC_1 DIM = 11 AND VEC_2 DIM = 9.
[       OK ] PlatoTest.ComputeUnnormalizedSamples (0 ms)
[ RUN      ] PlatoTest.PrintCumulativeDistributionFunctionToFile
[       OK ] PlatoTest.PrintCumulativeDistributionFunctionToFile (2 ms)
[ RUN      ] PlatoTest.OutputCumulativeDistributionFunctionErrors

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_ErrorChecks.hpp
FUNCTION: void Plato::error::check_null_comm(const Plato::CommWrapper&)
LINE:122
MESSAGE: NULL MPI COMMUNICATOR DETECTED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_ErrorChecks.hpp
FUNCTION: void Plato::error::check_dimension_mismatch(const Plato::Vector<ScalarType, OrdinalType>&, const Plato::Vector<ScalarType, OrdinalType>&) [with ScalarType = double; OrdinalType = long unsigned int]
LINE:149
MESSAGE: DIMENSION MISMATCH! VEC_1 DIM = 6 AND VEC_2 DIM = 5.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_ErrorChecks.hpp
FUNCTION: void Plato::error::check_dimension_mismatch(const Plato::Vector<ScalarType, OrdinalType>&, const Plato::Vector<ScalarType, OrdinalType>&) [with ScalarType = double; OrdinalType = long unsigned int]
LINE:149
MESSAGE: DIMENSION MISMATCH! VEC_1 DIM = 6 AND VEC_2 DIM = 5.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_ErrorChecks.hpp
FUNCTION: void Plato::error::check_dimension_mismatch(const Plato::Vector<ScalarType, OrdinalType>&, const Plato::Vector<ScalarType, OrdinalType>&) [with ScalarType = double; OrdinalType = long unsigned int]
LINE:149
MESSAGE: DIMENSION MISMATCH! VEC_1 DIM = 5 AND VEC_2 DIM = 6.
[       OK ] PlatoTest.OutputCumulativeDistributionFunctionErrors (8 ms)
[ RUN      ] PlatoTest.OutputCumulativeDistributionFunction
[       OK ] PlatoTest.OutputCumulativeDistributionFunction (2 ms)
[ RUN      ] PlatoTest.Uniform
[       OK ] PlatoTest.Uniform (0 ms)
[ RUN      ] PlatoTest.Normal
[       OK ] PlatoTest.Normal (2 ms)
[ RUN      ] PlatoTest.SromCDF
[       OK ] PlatoTest.SromCDF (0 ms)
[ RUN      ] PlatoTest.RawMoments
[       OK ] PlatoTest.RawMoments (0 ms)
[ RUN      ] PlatoTest.CentralMoments
[       OK ] PlatoTest.CentralMoments (0 ms)
[ RUN      ] PlatoTest.factorial
[       OK ] PlatoTest.factorial (0 ms)
[ RUN      ] PlatoTest.Beta
[       OK ] PlatoTest.Beta (0 ms)
[ RUN      ] PlatoTest.PochhammerSymbol
[       OK ] PlatoTest.PochhammerSymbol (0 ms)
[ RUN      ] PlatoTest.BetaMoment
[       OK ] PlatoTest.BetaMoment (0 ms)
[ RUN      ] PlatoTest.ComputeShapeParameters
[       OK ] PlatoTest.ComputeShapeParameters (0 ms)
[ RUN      ] PlatoTest.IncompleteBeta
[       OK ] PlatoTest.IncompleteBeta (0 ms)
[ RUN      ] PlatoTest.BetaPDF
[       OK ] PlatoTest.BetaPDF (0 ms)
[ RUN      ] PlatoTest.BetaCDF
[       OK ] PlatoTest.BetaCDF (0 ms)
[ RUN      ] PlatoTest.BetaCDF2
[       OK ] PlatoTest.BetaCDF2 (14 ms)
[ RUN      ] PlatoTest.PERF_PlotBetaCDF
[       OK ] PlatoTest.PERF_PlotBetaCDF (186 ms)
[ RUN      ] PlatoTest.BetaDistribution
[       OK ] PlatoTest.BetaDistribution (0 ms)
[ RUN      ] PlatoTest.SromObjectiveTestOne
[       OK ] PlatoTest.SromObjectiveTestOne (0 ms)
[ RUN      ] PlatoTest.SromObjectiveTestTwo_UncorrelatedTwoDimRandVec
[       OK ] PlatoTest.SromObjectiveTestTwo_UncorrelatedTwoDimRandVec (0 ms)
[ RUN      ] PlatoTest.SromObjectiveTestTwo_CorrelatedTwoDimRandVec
[       OK ] PlatoTest.SromObjectiveTestTwo_CorrelatedTwoDimRandVec (0 ms)
[ RUN      ] PlatoTest.SromConstraint
[       OK ] PlatoTest.SromConstraint (0 ms)
[ RUN      ] PlatoTest.NormalDistribution
[       OK ] PlatoTest.NormalDistribution (0 ms)
[ RUN      ] PlatoTest.PERF_SolveSromProblem_CorrelatedVars_BetaDistribution
[       OK ] PlatoTest.PERF_SolveSromProblem_CorrelatedVars_BetaDistribution (752 ms)
[ RUN      ] PlatoTest.solve_srom_problem_beta
[       OK ] PlatoTest.solve_srom_problem_beta (44 ms)
[ RUN      ] PlatoTest.solve_srom_problem_uniform
[       OK ] PlatoTest.solve_srom_problem_uniform (7 ms)
[ RUN      ] PlatoTest.SetSampleProbabilityPairsInitialGuess_UniformSampleInitialGuess
[       OK ] PlatoTest.SetSampleProbabilityPairsInitialGuess_UniformSampleInitialGuess (0 ms)
[ RUN      ] PlatoTest.OutputSromDiagnostics
[       OK ] PlatoTest.OutputSromDiagnostics (2 ms)
[ RUN      ] PlatoTest.EvaluateHimmelblau
[       OK ] PlatoTest.EvaluateHimmelblau (0 ms)
[ RUN      ] PlatoTest.EvaluateGoldsteinPrice
[       OK ] PlatoTest.EvaluateGoldsteinPrice (0 ms)
[ RUN      ] PlatoTest.EvaluateShiftedEllipse
[       OK ] PlatoTest.EvaluateShiftedEllipse (0 ms)
[ RUN      ] PlatoTest.GradBasedRocketObjectiveGradFree
[       OK ] PlatoTest.GradBasedRocketObjectiveGradFree (0 ms)
[ RUN      ] PlatoTest.GradBasedRocketObjective
[       OK ] PlatoTest.GradBasedRocketObjective (0 ms)
[ RUN      ] PlatoTest.Cylinder
[       OK ] PlatoTest.Cylinder (0 ms)
[ RUN      ] PlatoTest.PERF_GradFreeSimpleRocketOptimization
BestObjectiveValue = 4.78997e-08
NumFunctionEvaluations = 4573
Best1: 0.0757576, Best2: 0.0049697
[       OK ] PlatoTest.PERF_GradFreeSimpleRocketOptimization (342 ms)
[ RUN      ] PlatoTest.PERF_GradBasedSimpleRocketOptimizationWithLightInterface
NumIterationsDone = 289
NumFunctionEvaluations = 3558
BestObjectiveValue = 6.17386e-07
BestValue 1 = 0.0749444, BestValue 2 = 0.00500195
StoppingCriterion = 

****** Optimization stopping due to actual reduction tolerance being met. ******


[       OK ] PlatoTest.PERF_GradBasedSimpleRocketOptimizationWithLightInterface (262 ms)
[ RUN      ] PlatoTest.PERF_GradBasedSimpleRocketOptimizationWithLightInterface_LBFGS
NumIterationsDone = 324
NumFunctionEvaluations = 1686
BestObjectiveValue = 6.90982e-07
BestValue 1 = 0.0749405, BestValue 2 = 0.00500217
StoppingCriterion = 

****** Optimization stopping due to actual reduction tolerance being met. ******


[       OK ] PlatoTest.PERF_GradBasedSimpleRocketOptimizationWithLightInterface_LBFGS (149 ms)
[ RUN      ] PlatoTest.check_input_mean

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_mean(const Plato::srom::RandomVariable&)
LINE:117
MESSAGE: Check Input Mean: MEAN IS NOT DEFINED.
[       OK ] PlatoTest.check_input_mean (0 ms)
[ RUN      ] PlatoTest.check_input_lower_bound

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_lower_bound(const Plato::srom::RandomVariable&)
LINE:134
MESSAGE: Check Input Lower Bound: LOWER BOUND IS NOT DEFINED.
[       OK ] PlatoTest.check_input_lower_bound (0 ms)
[ RUN      ] PlatoTest.check_input_upper_bound

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_upper_bound(const Plato::srom::RandomVariable&)
LINE:151
MESSAGE: Check Input Upper Bound: UPPER BOUND IS NOT DEFINED.
[       OK ] PlatoTest.check_input_upper_bound (0 ms)
[ RUN      ] PlatoTest.check_input_standard_deviation

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_standard_deviation(const Plato::srom::RandomVariable&)
LINE:100
MESSAGE: Check Input Standard Deviation: STANDARD DEVIATION IS NOT DEFINED.
[       OK ] PlatoTest.check_input_standard_deviation (0 ms)
[ RUN      ] PlatoTest.check_input_number_samples

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:74
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:82
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES SHOULD BE GREATER THAN ZERO. INPUT NUMBER OF SAMPLES = -1.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:82
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES SHOULD BE GREATER THAN ZERO. INPUT NUMBER OF SAMPLES = 0.
[       OK ] PlatoTest.check_input_number_samples (0 ms)
[ RUN      ] PlatoTest.check_input_statistics_uniform

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_lower_bound(const Plato::srom::RandomVariable&)
LINE:134
MESSAGE: Check Input Lower Bound: LOWER BOUND IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_upper_bound(const Plato::srom::RandomVariable&)
LINE:151
MESSAGE: Check Input Upper Bound: UPPER BOUND IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:74
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_lower_bound(const Plato::srom::RandomVariable&)
LINE:134
MESSAGE: Check Input Lower Bound: LOWER BOUND IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:74
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:74
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:82
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES SHOULD BE GREATER THAN ZERO. INPUT NUMBER OF SAMPLES = 0.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:82
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES SHOULD BE GREATER THAN ZERO. INPUT NUMBER OF SAMPLES = -1.
[       OK ] PlatoTest.check_input_statistics_uniform (0 ms)
[ RUN      ] PlatoTest.check_input_statistics_normal

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_mean(const Plato::srom::RandomVariable&)
LINE:117
MESSAGE: Check Input Mean: MEAN IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_upper_bound(const Plato::srom::RandomVariable&)
LINE:151
MESSAGE: Check Input Upper Bound: UPPER BOUND IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_lower_bound(const Plato::srom::RandomVariable&)
LINE:134
MESSAGE: Check Input Lower Bound: LOWER BOUND IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:74
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:82
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES SHOULD BE GREATER THAN ZERO. INPUT NUMBER OF SAMPLES = 0.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:82
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES SHOULD BE GREATER THAN ZERO. INPUT NUMBER OF SAMPLES = -1.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_standard_deviation(const Plato::srom::RandomVariable&)
LINE:100
MESSAGE: Check Input Standard Deviation: STANDARD DEVIATION IS NOT DEFINED.
[       OK ] PlatoTest.check_input_statistics_normal (0 ms)
[ RUN      ] PlatoTest.check_input_statistics_beta

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_mean(const Plato::srom::RandomVariable&)
LINE:117
MESSAGE: Check Input Mean: MEAN IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_upper_bound(const Plato::srom::RandomVariable&)
LINE:151
MESSAGE: Check Input Upper Bound: UPPER BOUND IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_lower_bound(const Plato::srom::RandomVariable&)
LINE:134
MESSAGE: Check Input Lower Bound: LOWER BOUND IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:74
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES IS NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:82
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES SHOULD BE GREATER THAN ZERO. INPUT NUMBER OF SAMPLES = 0.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_number_samples(const Plato::srom::RandomVariable&)
LINE:82
MESSAGE: Check Input Number Samples: NUMBER OF SAMPLES SHOULD BE GREATER THAN ZERO. INPUT NUMBER OF SAMPLES = -1.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_standard_deviation(const Plato::srom::RandomVariable&)
LINE:100
MESSAGE: Check Input Standard Deviation: STANDARD DEVIATION IS NOT DEFINED.
[       OK ] PlatoTest.check_input_statistics_beta (0 ms)
[ RUN      ] PlatoTest.define_input_statistics

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::check_input_mean(const Plato::srom::RandomVariable&)
LINE:117
MESSAGE: Check Input Mean: MEAN IS NOT DEFINED.
[       OK ] PlatoTest.define_input_statistics (0 ms)
[ RUN      ] PlatoTest.define_random_samples_initial_guess_method
[       OK ] PlatoTest.define_random_samples_initial_guess_method (0 ms)
[ RUN      ] PlatoTest.define_distribution
[       OK ] PlatoTest.define_distribution (0 ms)
[ RUN      ] PlatoTest.compute_uniform_random_variable_statistics
[       OK ] PlatoTest.compute_uniform_random_variable_statistics (0 ms)
[ RUN      ] PlatoTest.compute_sample_probability_pairs_error
[       OK ] PlatoTest.compute_sample_probability_pairs_error (6 ms)
[ RUN      ] PlatoTest.random_sample_initial_guess
[       OK ] PlatoTest.random_sample_initial_guess (0 ms)
[ RUN      ] PlatoTest.compute_sample_probability_pairs
[       OK ] PlatoTest.compute_sample_probability_pairs (6 ms)
[ RUN      ] PlatoTest.compute_sample_probability_pairs_OneRandVar
[       OK ] PlatoTest.compute_sample_probability_pairs_OneRandVar (46 ms)
[ RUN      ] PlatoTest.compute_sample_probability_pairs_TwoRandVars
[       OK ] PlatoTest.compute_sample_probability_pairs_TwoRandVars (77 ms)
[ RUN      ] PlatoTest.compute_sample_probability_pairs_error_undefined_distribution
[       OK ] PlatoTest.compute_sample_probability_pairs_error_undefined_distribution (0 ms)
[ RUN      ] PlatoTest.compute_sample_probability_pairs_error_empty_random_var_set

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromSolve.hpp
FUNCTION: bool Plato::srom::compute_sample_probability_pairs(const std::vector<Plato::srom::RandomVariable>&, std::vector<Plato::srom::SromVariable>&)
LINE:489
MESSAGE: Compute Sample Probability Pairs: Input set of random variables is empty.
[       OK ] PlatoTest.compute_sample_probability_pairs_error_empty_random_var_set (0 ms)
[ RUN      ] PlatoTest.compute_sample_probability_pairs_error_undefined_input_statistics_uniform
[       OK ] PlatoTest.compute_sample_probability_pairs_error_undefined_input_statistics_uniform (0 ms)
[ RUN      ] PlatoTest.post_process_random_load_error

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_load_sample_probability_pair(const std::vector<Plato::srom::SromVariable>&, Plato::srom::SampleProbabilityPairs&, Plato::srom::SampleProbabilityPairs&, Plato::srom::SampleProbabilityPairs&)
LINE:179
MESSAGE: INPUT SET OF RANDOM VARIABLES IS EMPTY.
[       OK ] PlatoTest.post_process_random_load_error (0 ms)
[ RUN      ] PlatoTest.post_process_random_load_OneRandomRotation
[       OK ] PlatoTest.post_process_random_load_OneRandomRotation (0 ms)
[ RUN      ] PlatoTest.post_process_random_load_TwoRandomRotations
[       OK ] PlatoTest.post_process_random_load_TwoRandomRotations (0 ms)
[ RUN      ] PlatoTest.post_process_random_load_ThreeRandomRotations
[       OK ] PlatoTest.post_process_random_load_ThreeRandomRotations (0 ms)
[ RUN      ] PlatoTest.expand_random_rotations_about_xyz
[       OK ] PlatoTest.expand_random_rotations_about_xyz (0 ms)
[ RUN      ] PlatoTest.expand_random_rotations_about_xy
[       OK ] PlatoTest.expand_random_rotations_about_xy (0 ms)
[ RUN      ] PlatoTest.expand_random_rotations_about_xz
[       OK ] PlatoTest.expand_random_rotations_about_xz (0 ms)
[ RUN      ] PlatoTest.expand_random_rotations_about_yz
[       OK ] PlatoTest.expand_random_rotations_about_yz (0 ms)
[ RUN      ] PlatoTest.expand_random_rotations_about_x
[       OK ] PlatoTest.expand_random_rotations_about_x (0 ms)
[ RUN      ] PlatoTest.expand_random_rotations_about_y
[       OK ] PlatoTest.expand_random_rotations_about_y (0 ms)
[ RUN      ] PlatoTest.expand_random_rotations_about_z
[       OK ] PlatoTest.expand_random_rotations_about_z (0 ms)
[ RUN      ] PlatoTest.expand_random_rotations_error

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_rotations(const Plato::srom::SampleProbabilityPairs&, const Plato::srom::SampleProbabilityPairs&, const Plato::srom::SampleProbabilityPairs&, std::vector<Plato::srom::RandomRotations>&)
LINE:434
MESSAGE: INPUT SET OF SAMPLE PROBABILITY PAIRS ARE EMPTY. LOAD VECTOR IS DETERMINISTIC.
[       OK ] PlatoTest.expand_random_rotations_error (0 ms)
[ RUN      ] PlatoTest.expand_random_loads_about_z
[       OK ] PlatoTest.expand_random_loads_about_z (0 ms)
[ RUN      ] PlatoTest.expand_random_loads_about_y
[       OK ] PlatoTest.expand_random_loads_about_y (0 ms)
[ RUN      ] PlatoTest.expand_random_loads_about_x
[       OK ] PlatoTest.expand_random_loads_about_x (0 ms)
[ RUN      ] PlatoTest.expand_random_loads_about_yz
[       OK ] PlatoTest.expand_random_loads_about_yz (0 ms)
[ RUN      ] PlatoTest.expand_random_loads_about_xz
[       OK ] PlatoTest.expand_random_loads_about_xz (0 ms)
[ RUN      ] PlatoTest.expand_random_loads_about_xy
[       OK ] PlatoTest.expand_random_loads_about_xy (0 ms)
[ RUN      ] PlatoTest.expand_random_loads_about_xyz
[       OK ] PlatoTest.expand_random_loads_about_xyz (0 ms)
[ RUN      ] PlatoTest.expand_random_loads_error_1

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_expand_random_loads_inputs(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&)
LINE:452
MESSAGE: VECTOR OF RANDOM ROTATIONS IS EMPTY.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_loads(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:477
MESSAGE: ONE OF THE INPUT ARGUMENTS IS NOT PROPERLY DEFINED.
[       OK ] PlatoTest.expand_random_loads_error_1 (0 ms)
[ RUN      ] PlatoTest.expand_random_loads_error_2

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_vector_values(const std::vector<double>&)
LINE:108
MESSAGE: Check Vector Values: Element '0' is not a finite number.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_expand_random_loads_inputs(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&)
LINE:457
MESSAGE: A NON-FINITE NUMBER WAS DETECTED IN VECTOR 3D.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_loads(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:477
MESSAGE: ONE OF THE INPUT ARGUMENTS IS NOT PROPERLY DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_vector_values(const std::vector<double>&)
LINE:108
MESSAGE: Check Vector Values: Element '1' is not a finite number.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_expand_random_loads_inputs(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&)
LINE:457
MESSAGE: A NON-FINITE NUMBER WAS DETECTED IN VECTOR 3D.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_loads(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:477
MESSAGE: ONE OF THE INPUT ARGUMENTS IS NOT PROPERLY DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_vector_values(const std::vector<double>&)
LINE:108
MESSAGE: Check Vector Values: Element '2' is not a finite number.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_expand_random_loads_inputs(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&)
LINE:457
MESSAGE: A NON-FINITE NUMBER WAS DETECTED IN VECTOR 3D.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_loads(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:477
MESSAGE: ONE OF THE INPUT ARGUMENTS IS NOT PROPERLY DEFINED.
[       OK ] PlatoTest.expand_random_loads_error_2 (0 ms)
[ RUN      ] PlatoTest.expand_random_loads_error_3

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_vector_values(const std::vector<double>&)
LINE:108
MESSAGE: Check Vector Values: Element '0' is not a finite number.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::apply_rotation_matrix(const std::vector<double>&, std::vector<double>&)
LINE:128
MESSAGE: A NON-FINITE NUMBER WAS DETECTED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_loads(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:489
MESSAGE: APPLICATION OF ROTATION MATRIX WAS UNSUCCESSFUL.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_vector_values(const std::vector<double>&)
LINE:108
MESSAGE: Check Vector Values: Element '1' is not a finite number.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::apply_rotation_matrix(const std::vector<double>&, std::vector<double>&)
LINE:128
MESSAGE: A NON-FINITE NUMBER WAS DETECTED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_loads(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:489
MESSAGE: APPLICATION OF ROTATION MATRIX WAS UNSUCCESSFUL.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_vector_values(const std::vector<double>&)
LINE:108
MESSAGE: Check Vector Values: Element '2' is not a finite number.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::apply_rotation_matrix(const std::vector<double>&, std::vector<double>&)
LINE:128
MESSAGE: A NON-FINITE NUMBER WAS DETECTED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_loads(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:489
MESSAGE: APPLICATION OF ROTATION MATRIX WAS UNSUCCESSFUL.
[       OK ] PlatoTest.expand_random_loads_error_3 (0 ms)
[ RUN      ] PlatoTest.expand_random_load_cases_error

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_load_cases(const std::vector<Plato::srom::RandomLoad>&, std::vector<Plato::srom::RandomLoadCase>&)
LINE:565
MESSAGE: THE NEW SET OF RANDOM LOADS IS EMPTY.
[       OK ] PlatoTest.expand_random_load_cases_error (0 ms)
[ RUN      ] PlatoTest.expand_random_load_cases_one_load
[       OK ] PlatoTest.expand_random_load_cases_one_load (0 ms)
[ RUN      ] PlatoTest.expand_random_load_cases_two_load
[       OK ] PlatoTest.expand_random_load_cases_two_load (0 ms)
[ RUN      ] PlatoTest.expand_random_and_deterministic_loads_error

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_and_deterministic_loads(const std::vector<Plato::srom::Load>&, std::vector<Plato::srom::Load>&, std::vector<Plato::srom::Load>&)
LINE:602
MESSAGE: INPUT SET OF LOADS IS EMPTY.
[       OK ] PlatoTest.expand_random_and_deterministic_loads_error (0 ms)
[ RUN      ] PlatoTest.expand_random_and_deterministic_loads_only_random_loads
[       OK ] PlatoTest.expand_random_and_deterministic_loads_only_random_loads (0 ms)
[ RUN      ] PlatoTest.expand_random_and_deterministic_loads
[       OK ] PlatoTest.expand_random_and_deterministic_loads (0 ms)
[ RUN      ] PlatoTest.set_load_components_errors

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::set_load_components(const std::vector<std::__cxx11::basic_string<char> >&, std::vector<double>&)
LINE:669
MESSAGE: Set Load Components: Input load vector is empty.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::set_load_components(const std::vector<std::__cxx11::basic_string<char> >&, std::vector<double>&)
LINE:677
MESSAGE: Set Load Components: Input vector dimensions = 2. Only 3-dimensional problems are supported.
[       OK ] PlatoTest.set_load_components_errors (0 ms)
[ RUN      ] PlatoTest.set_load_components
[       OK ] PlatoTest.set_load_components (0 ms)
[ RUN      ] PlatoTest.generate_set_random_rotations_errors

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_load_sample_probability_pair(const std::vector<Plato::srom::SromVariable>&, Plato::srom::SampleProbabilityPairs&, Plato::srom::SampleProbabilityPairs&, Plato::srom::SampleProbabilityPairs&)
LINE:179
MESSAGE: INPUT SET OF RANDOM VARIABLES IS EMPTY.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::generate_set_random_rotations(const std::vector<Plato::srom::SromVariable>&, std::vector<Plato::srom::RandomRotations>&)
LINE:726
MESSAGE: FAILED TO EXPAND SAMPLE-PROBABILITY PAIRS.
[       OK ] PlatoTest.generate_set_random_rotations_errors (0 ms)
[ RUN      ] PlatoTest.generate_set_random_rotations
[       OK ] PlatoTest.generate_set_random_rotations (0 ms)
[ RUN      ] PlatoTest.check_load_parameters

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:640
MESSAGE: APPLICATION TYPE IS NOT DEFINE.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:640
MESSAGE: APPLICATION TYPE IS NOT DEFINE.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:646
MESSAGE: LOAD TYPE IS NOT DEFINE.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:652
MESSAGE: LOAD VALUES/COMPONENTS ARE NOT DEFINE, VALUES VECTOR IS EMPTY.
[       OK ] PlatoTest.check_load_parameters (0 ms)
[ RUN      ] PlatoTest.check_deterministic_loads

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:640
MESSAGE: APPLICATION TYPE IS NOT DEFINE.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_deterministic_loads(const std::vector<Plato::srom::Load>&)
LINE:853
MESSAGE: Check Deterministic Loads: Parameters of deterministic load number '0' are not all defined.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:640
MESSAGE: APPLICATION TYPE IS NOT DEFINE.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_deterministic_loads(const std::vector<Plato::srom::Load>&)
LINE:853
MESSAGE: Check Deterministic Loads: Parameters of deterministic load number '0' are not all defined.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:646
MESSAGE: LOAD TYPE IS NOT DEFINE.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_deterministic_loads(const std::vector<Plato::srom::Load>&)
LINE:853
MESSAGE: Check Deterministic Loads: Parameters of deterministic load number '0' are not all defined.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:652
MESSAGE: LOAD VALUES/COMPONENTS ARE NOT DEFINE, VALUES VECTOR IS EMPTY.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_deterministic_loads(const std::vector<Plato::srom::Load>&)
LINE:853
MESSAGE: Check Deterministic Loads: Parameters of deterministic load number '0' are not all defined.
[       OK ] PlatoTest.check_deterministic_loads (0 ms)
[ RUN      ] PlatoTest.append_deterministic_loads
[       OK ] PlatoTest.append_deterministic_loads (0 ms)
[ RUN      ] PlatoTest.set_random_load_parameters_error

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:640
MESSAGE: APPLICATION TYPE IS NOT DEFINE.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::set_random_load_parameters(const Plato::srom::Load&, std::vector<Plato::srom::RandomLoad>&)
LINE:699
MESSAGE: ONE OR MORE LOAD PARAMETERS ARE NOT DEFINED.
[       OK ] PlatoTest.set_random_load_parameters_error (0 ms)
[ RUN      ] PlatoTest.set_random_load_parameters
[       OK ] PlatoTest.set_random_load_parameters (0 ms)
[ RUN      ] PlatoTest.generate_set_random_loads_error

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::set_load_components(const std::vector<std::__cxx11::basic_string<char> >&, std::vector<double>&)
LINE:669
MESSAGE: Set Load Components: Input load vector is empty.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::generate_set_random_loads(const Plato::srom::Load&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:749
MESSAGE: FAILED TO SET ARRAY OF LOAD COMPONENTS.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_expand_random_loads_inputs(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&)
LINE:452
MESSAGE: VECTOR OF RANDOM ROTATIONS IS EMPTY.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_loads(const std::vector<double>&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:477
MESSAGE: ONE OF THE INPUT ARGUMENTS IS NOT PROPERLY DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::generate_set_random_loads(const Plato::srom::Load&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:755
MESSAGE: FAILED TO EXPAND SET OF RANDOM LOADS.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:640
MESSAGE: APPLICATION TYPE IS NOT DEFINE.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::set_random_load_parameters(const Plato::srom::Load&, std::vector<Plato::srom::RandomLoad>&)
LINE:699
MESSAGE: ONE OR MORE LOAD PARAMETERS ARE NOT DEFINED.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::generate_set_random_loads(const Plato::srom::Load&, const std::vector<Plato::srom::RandomRotations>&, std::vector<Plato::srom::RandomLoad>&)
LINE:761
MESSAGE: FAILED TO SET LOAD TYPE, APPLICATION TYPE AND APPLICATION IDENTIFIER.
[       OK ] PlatoTest.generate_set_random_loads_error (0 ms)
[ RUN      ] PlatoTest.generate_set_random_loads
[       OK ] PlatoTest.generate_set_random_loads (0 ms)
[ RUN      ] PlatoTest.generate_output_random_load_cases_errors

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::generate_output_random_load_cases(const std::vector<Plato::srom::Load>&, std::vector<Plato::srom::RandomLoadCase>&)
LINE:903
MESSAGE: SET OF RANDOM LOAD CASES IS EMPTY.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_load_parameters(const Plato::srom::Load&)
LINE:640
MESSAGE: APPLICATION TYPE IS NOT DEFINE.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::check_deterministic_loads(const std::vector<Plato::srom::Load>&)
LINE:853
MESSAGE: Check Deterministic Loads: Parameters of deterministic load number '0' are not all defined.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::generate_output_random_load_cases(const std::vector<Plato::srom::Load>&, std::vector<Plato::srom::RandomLoadCase>&)
LINE:909
MESSAGE: AN ERROR WAS DETECTED WITH THE INPUT SET OF DETERMINISTIC LOADS.
[       OK ] PlatoTest.generate_output_random_load_cases_errors (0 ms)
[ RUN      ] PlatoTest.generate_output_random_load_cases
[       OK ] PlatoTest.generate_output_random_load_cases (0 ms)
[ RUN      ] PlatoTest.generate_load_sroms_error

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::expand_random_and_deterministic_loads(const std::vector<Plato::srom::Load>&, std::vector<Plato::srom::Load>&, std::vector<Plato::srom::Load>&)
LINE:602
MESSAGE: INPUT SET OF LOADS IS EMPTY.

FILE: /projects/NT_Morph/engine/base/src/optimize/Plato_SromLoadUtils.hpp
FUNCTION: bool Plato::srom::build_load_sroms(const std::vector<Plato::srom::Load>&, std::vector<Plato::srom::RandomLoadCase>&)
LINE:935
MESSAGE: FAILED TO GENERATE THE SETS OF RANDOM AND DETERMINISTIC LOADS.
[       OK ] PlatoTest.generate_load_sroms_error (0 ms)
[ RUN      ] PlatoTest.PERF_generate_load_sroms_both_random_and_deterministic_loads
[       OK ] PlatoTest.PERF_generate_load_sroms_both_random_and_deterministic_loads (111 ms)
[ RUN      ] PlatoTest.PERF_generate_load_sroms_only_random_loads
[       OK ] PlatoTest.PERF_generate_load_sroms_only_random_loads (92 ms)
[ RUN      ] PlatoTest.SROM_ToLower
[       OK ] PlatoTest.SROM_ToLower (0 ms)
[ RUN      ] PlatoTest.SROM_WriteAndReadData
[       OK ] PlatoTest.SROM_WriteAndReadData (2 ms)
[ RUN      ] PlatoTest.SROM_SetRandomVariablesId
[       OK ] PlatoTest.SROM_SetRandomVariablesId (0 ms)
[ RUN      ] PlatoTest.SROM_PostProcessSampleProbabilityPairs_Error
[       OK ] PlatoTest.SROM_PostProcessSampleProbabilityPairs_Error (0 ms)
[ RUN      ] PlatoTest.SROM_PostProcessSampleProbabilityPairs
[       OK ] PlatoTest.SROM_PostProcessSampleProbabilityPairs (0 ms)
[ RUN      ] PlatoTest.TestProcessToPostProcessSampleProbPairsFromInputFile
[       OK ] PlatoTest.TestProcessToPostProcessSampleProbPairsFromInputFile (2 ms)
[ RUN      ] PlatoTest.SROM_SolveSromProblem
[       OK ] PlatoTest.SROM_SolveSromProblem (73 ms)
[ RUN      ] PlatoTest.SROM_ReadSampleProbabilityPairs
[       OK ] PlatoTest.SROM_ReadSampleProbabilityPairs (2 ms)
[ RUN      ] PlatoTest.SROM_ComputeSampleProbabilityPairs_HomogeneousElasticModulus_Beta
[       OK ] PlatoTest.SROM_ComputeSampleProbabilityPairs_HomogeneousElasticModulus_Beta (39 ms)
[ RUN      ] PlatoTest.SROM_SplitRandomAndDeterministicMaterials_Error
[       OK ] PlatoTest.SROM_SplitRandomAndDeterministicMaterials_Error (0 ms)
[ RUN      ] PlatoTest.SROM_SplitRandomAndDeterministicMaterials
[       OK ] PlatoTest.SROM_SplitRandomAndDeterministicMaterials (0 ms)
[ RUN      ] PlatoTest.SROM_CheckInputSetOfMaterials_Error
[       OK ] PlatoTest.SROM_CheckInputSetOfMaterials_Error (0 ms)
[ RUN      ] PlatoTest.SROM_InitializeRandomMaterialSet
[       OK ] PlatoTest.SROM_InitializeRandomMaterialSet (0 ms)
[ RUN      ] PlatoTest.SROM_UpdateRandomMaterialSet
[       OK ] PlatoTest.SROM_UpdateRandomMaterialSet (0 ms)
[ RUN      ] PlatoTest.SROM_AppendRandomMaterialProperties
[       OK ] PlatoTest.SROM_AppendRandomMaterialProperties (0 ms)
[ RUN      ] PlatoTest.SROM_AppendDeterministicMaterialProperties
[       OK ] PlatoTest.SROM_AppendDeterministicMaterialProperties (0 ms)
[ RUN      ] PlatoTest.SROM_BuildRandomMaterialSet
[       OK ] PlatoTest.SROM_BuildRandomMaterialSet (0 ms)
[ RUN      ] PlatoTest.SROM_InitializeRandomMaterialCases_Error
[       OK ] PlatoTest.SROM_InitializeRandomMaterialCases_Error (0 ms)
[ RUN      ] PlatoTest.SROM_InitializeRandomMaterialCases
[       OK ] PlatoTest.SROM_InitializeRandomMaterialCases (0 ms)
[ RUN      ] PlatoTest.SROM_UpdateRandomMaterialCases_Error
[       OK ] PlatoTest.SROM_UpdateRandomMaterialCases_Error (0 ms)
[ RUN      ] PlatoTest.SROM_UpdateRandomMaterialCases
[       OK ] PlatoTest.SROM_UpdateRandomMaterialCases (0 ms)
[ RUN      ] PlatoTest.SROM_AppendRandomMaterialSet_Error
[       OK ] PlatoTest.SROM_AppendRandomMaterialSet_Error (0 ms)
[ RUN      ] PlatoTest.SROM_AppendRandomMaterialSet
[       OK ] PlatoTest.SROM_AppendRandomMaterialSet (0 ms)
[ RUN      ] PlatoTest.SROM_AppendDeterministicMaterials_Error
[       OK ] PlatoTest.SROM_AppendDeterministicMaterials_Error (0 ms)
[ RUN      ] PlatoTest.SROM_AppendDeterministicMaterials_Test1
[       OK ] PlatoTest.SROM_AppendDeterministicMaterials_Test1 (0 ms)
[ RUN      ] PlatoTest.SROM_AppendDeterministicMaterials_Test2
[       OK ] PlatoTest.SROM_AppendDeterministicMaterials_Test2 (0 ms)
[ RUN      ] PlatoTest.SROM_AssignMaterialCaseIdentificationNumber_Error
[       OK ] PlatoTest.SROM_AssignMaterialCaseIdentificationNumber_Error (0 ms)
[ RUN      ] PlatoTest.SROM_AssignMaterialCaseIdentificationNumber
[       OK ] PlatoTest.SROM_AssignMaterialCaseIdentificationNumber (0 ms)
[ RUN      ] PlatoTest.SROM_BuildMaterialSroms_Error
[       OK ] PlatoTest.SROM_BuildMaterialSroms_Error (0 ms)
[ RUN      ] PlatoTest.SROM_BuildMaterialSroms
[       OK ] PlatoTest.SROM_BuildMaterialSroms (90 ms)
[ RUN      ] PlatoTest.SROM_ToString
[       OK ] PlatoTest.SROM_ToString (0 ms)
[ RUN      ] PlatoTest.SROM_CheckMaterialSet
[       OK ] PlatoTest.SROM_CheckMaterialSet (0 ms)
[ RUN      ] PlatoTest.SROM_ToString_ErrorAndDefaultValues
[       OK ] PlatoTest.SROM_ToString_ErrorAndDefaultValues (0 ms)
[ RUN      ] PlatoTest.SROM_BuildSrom_Material
[       OK ] PlatoTest.SROM_BuildSrom_Material (90 ms)
[ RUN      ] PlatoTest.IsZero
[       OK ] PlatoTest.IsZero (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceMeasure
[       OK ] PlatoTest.MeanPlusVarianceMeasure (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceGradient
[       OK ] PlatoTest.MeanPlusVarianceGradient (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceGradient_checkInputProbabilityValues_Error1
[       OK ] PlatoTest.MeanPlusVarianceGradient_checkInputProbabilityValues_Error1 (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceGradient_checkInputProbabilityValues_Error2
[       OK ] PlatoTest.MeanPlusVarianceGradient_checkInputProbabilityValues_Error2 (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceGradient_parseFunction_Error
[       OK ] PlatoTest.MeanPlusVarianceGradient_parseFunction_Error (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceGradient_parseCriterionValueDataLayout_Error
[       OK ] PlatoTest.MeanPlusVarianceGradient_parseCriterionValueDataLayout_Error (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceGradient_getMyProbability_Error
[       OK ] PlatoTest.MeanPlusVarianceGradient_getMyProbability_Error (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceGradient_addArgument_Error
[       OK ] PlatoTest.MeanPlusVarianceGradient_addArgument_Error (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceGradient_getDataLayout_Error
[       OK ] PlatoTest.MeanPlusVarianceGradient_getDataLayout_Error (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceGradient_getOutputArgument_Error
[       OK ] PlatoTest.MeanPlusVarianceGradient_getOutputArgument_Error (0 ms)
[ RUN      ] PlatoTest.MeanPlusVarianceGradient_getStatisticMeasure_Error
[       OK ] PlatoTest.MeanPlusVarianceGradient_getStatisticMeasure_Error (0 ms)
[ RUN      ] PlatoTest.compute_sample_set_mean_global_value
[       OK ] PlatoTest.compute_sample_set_mean_global_value (0 ms)
[ RUN      ] PlatoTest.compute_sample_set_mean_field_value
[       OK ] PlatoTest.compute_sample_set_mean_field_value (0 ms)
[ RUN      ] PlatoTest.compute_sample_set_standard_deviation_global_value_1
[       OK ] PlatoTest.compute_sample_set_standard_deviation_global_value_1 (0 ms)
[ RUN      ] PlatoTest.compute_sample_set_standard_deviation_global_value_2
[       OK ] PlatoTest.compute_sample_set_standard_deviation_global_value_2 (0 ms)
[ RUN      ] PlatoTest.compute_sample_set_standard_deviation_field_value
[       OK ] PlatoTest.compute_sample_set_standard_deviation_field_value (0 ms)
[ RUN      ] PlatoTest.compute_sample_set_mean_plus_std_dev_gradient
[       OK ] PlatoTest.compute_sample_set_mean_plus_std_dev_gradient (0 ms)
[ RUN      ] PlatoTest.compute_sample_set_mean_global_value_error
[       OK ] PlatoTest.compute_sample_set_mean_global_value_error (0 ms)
[ RUN      ] PlatoTest.compute_sample_set_standard_deviation_global_value_error
[       OK ] PlatoTest.compute_sample_set_standard_deviation_global_value_error (0 ms)
[ RUN      ] PlatoTest.compute_sample_set_standard_deviation_field_value_error
[       OK ] PlatoTest.compute_sample_set_standard_deviation_field_value_error (0 ms)
[ RUN      ] PlatoTest.compute_sample_set_mean_plus_std_dev_gradient_error
[       OK ] PlatoTest.compute_sample_set_mean_plus_std_dev_gradient_error (0 ms)
[ RUN      ] PlatoTest.CcsaTestObjective
[       OK ] PlatoTest.CcsaTestObjective (0 ms)
[ RUN      ] PlatoTest.CcsaTestInequality
[       OK ] PlatoTest.CcsaTestInequality (0 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_Parser
[       OK ] PlatoTest.MethodMovingAsymptotes_Parser (0 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_PrintDiagnosticsOneConstraints
[       OK ] PlatoTest.MethodMovingAsymptotes_PrintDiagnosticsOneConstraints (2 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_PrintDiagnosticsTwoConstraints
[       OK ] PlatoTest.MethodMovingAsymptotes_PrintDiagnosticsTwoConstraints (2 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_PrintStoppingCriterion
[       OK ] PlatoTest.MethodMovingAsymptotes_PrintStoppingCriterion (0 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotesOperations_initialize
[       OK ] PlatoTest.MethodMovingAsymptotesOperations_initialize (0 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotesOperations_updateInitialAsymptotes
[       OK ] PlatoTest.MethodMovingAsymptotesOperations_updateInitialAsymptotes (0 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotesOperations_updateCurrentAsymptotesMultipliers
[       OK ] PlatoTest.MethodMovingAsymptotesOperations_updateCurrentAsymptotesMultipliers (0 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotesOperations_updateCurrentAsymptotes
[       OK ] PlatoTest.MethodMovingAsymptotesOperations_updateCurrentAsymptotes (0 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotesOperations_updateSubProblemBounds
[       OK ] PlatoTest.MethodMovingAsymptotesOperations_updateSubProblemBounds (0 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotesOperations_updateObjectiveApproximationFunctionData
[       OK ] PlatoTest.MethodMovingAsymptotesOperations_updateObjectiveApproximationFunctionData (0 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotesOperations_updateConstraintApproximationFunctionsData
[       OK ] PlatoTest.MethodMovingAsymptotesOperations_updateConstraintApproximationFunctionsData (0 ms)
[ RUN      ] PlatoTest.PERF_MethodMovingAsymptotes_5Bars

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit https://github.com/coin-or/Ipopt
******************************************************************************

NUMBER OF ITERATIONS = 500
BEST OBJECTIVE VALUE = 1.33996
BEST CONSTRAINT VALUE = -2.75771e-08
SOLUTION
X(0, 0) = 6.016015468
X(0, 1) = 5.309173481
X(0, 2) = 4.494329248
X(0, 3) = 3.501474716
X(0, 4) = 2.15266691


****** Optimization stopping due to exceeding maximum number of iterations. ******


[       OK ] PlatoTest.PERF_MethodMovingAsymptotes_5Bars (1021 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_RosenbrockRadius
NUMBER OF ITERATIONS = 77
BEST OBJECTIVE VALUE = 0.04567476506
BEST CONSTRAINT VALUE = 3.593528242e-07
SOLUTION
X(0, 0) = 0.7864151878
X(0, 1) = 0.6176985605


****** Optimization stopping due to control (i.e. design variable) stagnation. ******


[       OK ] PlatoTest.MethodMovingAsymptotes_RosenbrockRadius (366 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_HimmelblauShiftedEllipse_IPOPT
NUMBER OF ITERATIONS = 70
BEST OBJECTIVE VALUE = 5.438875904e-12
BEST CONSTRAINT VALUE = -0.1996032488
SOLUTION
X(0, 0) = -3.779310309
X(0, 1) = -3.283185663


****** Optimization stopping due to control (i.e. design variable) stagnation. ******


[       OK ] PlatoTest.MethodMovingAsymptotes_HimmelblauShiftedEllipse_IPOPT (256 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_GoldsteinPriceShiftedEllipse_IPOPT
NUMBER OF ITERATIONS = 74
BEST OBJECTIVE VALUE = 30.00000018
BEST CONSTRAINT VALUE = -0.2800140155
SOLUTION
X(0, 0) = -0.5999792119
X(0, 1) = -0.400013662


****** Optimization stopping due to control (i.e. design variable) stagnation. ******


[       OK ] PlatoTest.MethodMovingAsymptotes_GoldsteinPriceShiftedEllipse_IPOPT (216 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_GoldsteinPriceShiftedEllipse_KSAL
NUMBER OF ITERATIONS = 15
BEST OBJECTIVE VALUE = 3
BEST CONSTRAINT VALUE = -3.887873729e-07
SOLUTION
X(0, 0) = 0
X(0, 1) = -0.9999997084


****** Optimization stopping due to control (i.e. design variable) stagnation. ******


[       OK ] PlatoTest.MethodMovingAsymptotes_GoldsteinPriceShiftedEllipse_KSAL (7 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_CircleRadius
NUMBER OF ITERATIONS = 10
BEST OBJECTIVE VALUE = 2.677998513
BEST CONSTRAINT VALUE = -8.842493404e-11
SOLUTION
X(0, 0) = 0.3115711894
X(0, 1) = 0.9502228127


****** Optimization stopping due to control (i.e. design variable) stagnation. ******


[       OK ] PlatoTest.MethodMovingAsymptotes_CircleRadius (10 ms)
[ RUN      ] PlatoTest.WriteParameterStudyData_Constructor
[       OK ] PlatoTest.WriteParameterStudyData_Constructor (1 ms)
[ RUN      ] PlatoTest.FreeFunctions_tokenize
[       OK ] PlatoTest.FreeFunctions_tokenize (0 ms)
[----------] 365 tests from PlatoTest (20017 ms total)

[----------] 2 tests from Vector3DVariations
[ RUN      ] Vector3DVariations.strToEnum
[       OK ] Vector3DVariations.strToEnum (0 ms)
[ RUN      ] Vector3DVariations.vary
[       OK ] Vector3DVariations.vary (0 ms)
[----------] 2 tests from Vector3DVariations (0 ms total)

[----------] 1 test from UniqueCounter
[ RUN      ] UniqueCounter.simple
[       OK ] UniqueCounter.simple (0 ms)
[----------] 1 test from UniqueCounter (0 ms total)

[----------] 1 test from PlatoSubproblemLibraryTriangle
[ RUN      ] PlatoSubproblemLibraryTriangle.construct
[       OK ] PlatoSubproblemLibraryTriangle.construct (0 ms)
[----------] 1 test from PlatoSubproblemLibraryTriangle (0 ms total)

[----------] 3 tests from PlatoSubproblemLibraryOverhangFilter
[ RUN      ] PlatoSubproblemLibraryOverhangFilter.applySmall
[       OK ] PlatoSubproblemLibraryOverhangFilter.applySmall (1 ms)
[ RUN      ] PlatoSubproblemLibraryOverhangFilter.applyLarge
[       OK ] PlatoSubproblemLibraryOverhangFilter.applyLarge (54 ms)
[ RUN      ] PlatoSubproblemLibraryOverhangFilter.gradientCheck
[       OK ] PlatoSubproblemLibraryOverhangFilter.gradientCheck (24 ms)
[----------] 3 tests from PlatoSubproblemLibraryOverhangFilter (81 ms total)

[----------] 2 tests from PlatoSubproblemLibraryKernelThenHeavisideFilter
[ RUN      ] PlatoSubproblemLibraryKernelThenHeavisideFilter.applySmall
INFO: KernelThenProjectionFilter advanced continuation on parameters.
INFO: KernelThenProjectionFilter advanced continuation on parameters.
[       OK ] PlatoSubproblemLibraryKernelThenHeavisideFilter.applySmall (0 ms)
[ RUN      ] PlatoSubproblemLibraryKernelThenHeavisideFilter.gradientCheck
INFO: KernelThenProjectionFilter advanced continuation on parameters.
INFO: KernelThenProjectionFilter advanced continuation on parameters.
INFO: KernelThenProjectionFilter advanced continuation on parameters.
[       OK ] PlatoSubproblemLibraryKernelThenHeavisideFilter.gradientCheck (12 ms)
[----------] 2 tests from PlatoSubproblemLibraryKernelThenHeavisideFilter (13 ms total)

[----------] 8 tests from PlatoSubproblemLibraryStandardization
[ RUN      ] PlatoSubproblemLibraryStandardization.solveBipolarNormalize
[       OK ] PlatoSubproblemLibraryStandardization.solveBipolarNormalize (0 ms)
[ RUN      ] PlatoSubproblemLibraryStandardization.getMedianIndexes
[       OK ] PlatoSubproblemLibraryStandardization.getMedianIndexes (0 ms)
[ RUN      ] PlatoSubproblemLibraryStandardization.solveSkew
[       OK ] PlatoSubproblemLibraryStandardization.solveSkew (0 ms)
[ RUN      ] PlatoSubproblemLibraryStandardization.getSkew
[       OK ] PlatoSubproblemLibraryStandardization.getSkew (0 ms)
[ RUN      ] PlatoSubproblemLibraryStandardization.simple
[       OK ] PlatoSubproblemLibraryStandardization.simple (0 ms)
[ RUN      ] PlatoSubproblemLibraryStandardization.lowestFraction
[       OK ] PlatoSubproblemLibraryStandardization.lowestFraction (0 ms)
[ RUN      ] PlatoSubproblemLibraryStandardization.transform
[       OK ] PlatoSubproblemLibraryStandardization.transform (0 ms)
[ RUN      ] PlatoSubproblemLibraryStandardization.zeroStd
[       OK ] PlatoSubproblemLibraryStandardization.zeroStd (0 ms)
[----------] 8 tests from PlatoSubproblemLibraryStandardization (0 ms total)

[----------] 29 tests from PlatoSubproblemLibraryRandom
[ RUN      ] PlatoSubproblemLibraryRandom.linearCongruentialGenerator_determinism
[       OK ] PlatoSubproblemLibraryRandom.linearCongruentialGenerator_determinism (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randomSubsetIndexesEdgeCases
[       OK ] PlatoSubproblemLibraryRandom.randomSubsetIndexesEdgeCases (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randomSubsetIndexesBasic
[       OK ] PlatoSubproblemLibraryRandom.randomSubsetIndexesBasic (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randomSubsetBasic
[       OK ] PlatoSubproblemLibraryRandom.randomSubsetBasic (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randomSubsetEdgeCases
[       OK ] PlatoSubproblemLibraryRandom.randomSubsetEdgeCases (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randomProperSubset
[       OK ] PlatoSubproblemLibraryRandom.randomProperSubset (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randMode
[       OK ] PlatoSubproblemLibraryRandom.randMode (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.deterministicMode
[       OK ] PlatoSubproblemLibraryRandom.deterministicMode (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randIntVector
[       OK ] PlatoSubproblemLibraryRandom.randIntVector (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randNormal
[       OK ] PlatoSubproblemLibraryRandom.randNormal (9 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randPass
[       OK ] PlatoSubproblemLibraryRandom.randPass (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randInt
[       OK ] PlatoSubproblemLibraryRandom.randInt (14 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.rand
[       OK ] PlatoSubproblemLibraryRandom.rand (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randRange
[       OK ] PlatoSubproblemLibraryRandom.randRange (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randRangeVector
[       OK ] PlatoSubproblemLibraryRandom.randRangeVector (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.permutation
[       OK ] PlatoSubproblemLibraryRandom.permutation (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.permutationsShortOuput
[       OK ] PlatoSubproblemLibraryRandom.permutationsShortOuput (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.permutationsLongOuput
[       OK ] PlatoSubproblemLibraryRandom.permutationsLongOuput (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.smallBatchDivisible
[       OK ] PlatoSubproblemLibraryRandom.smallBatchDivisible (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.smallBatchNotDivisible
[       OK ] PlatoSubproblemLibraryRandom.smallBatchNotDivisible (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.largeBatchDivisible
[       OK ] PlatoSubproblemLibraryRandom.largeBatchDivisible (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.largeBatchNotDivisible
[       OK ] PlatoSubproblemLibraryRandom.largeBatchNotDivisible (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.exactlyOneBatch
[       OK ] PlatoSubproblemLibraryRandom.exactlyOneBatch (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.oneBatch
[       OK ] PlatoSubproblemLibraryRandom.oneBatch (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.twoBatch
[       OK ] PlatoSubproblemLibraryRandom.twoBatch (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.singletonBatches
[       OK ] PlatoSubproblemLibraryRandom.singletonBatches (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.distinctBatches
[       OK ] PlatoSubproblemLibraryRandom.distinctBatches (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randomDivision
[       OK ] PlatoSubproblemLibraryRandom.randomDivision (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randomDivisions
[       OK ] PlatoSubproblemLibraryRandom.randomDivisions (0 ms)
[----------] 29 tests from PlatoSubproblemLibraryRandom (24 ms total)

[----------] 4 tests from PlatoSubproblemLibraryParameterData
[ RUN      ] PlatoSubproblemLibraryParameterData.kernel_basic
[       OK ] PlatoSubproblemLibraryParameterData.kernel_basic (0 ms)
[ RUN      ] PlatoSubproblemLibraryParameterData.kernel_detailed
[       OK ] PlatoSubproblemLibraryParameterData.kernel_detailed (0 ms)
[ RUN      ] PlatoSubproblemLibraryParameterData.neural_network_basic
[       OK ] PlatoSubproblemLibraryParameterData.neural_network_basic (0 ms)
[ RUN      ] PlatoSubproblemLibraryParameterData.neural_network_detailed
[       OK ] PlatoSubproblemLibraryParameterData.neural_network_detailed (0 ms)
[----------] 4 tests from PlatoSubproblemLibraryParameterData (0 ms total)

[----------] 2 tests from PlatoSubproblemLibraryParallelExchangerInterface
[ RUN      ] PlatoSubproblemLibraryParallelExchangerInterface.test_parallel_exchanger_interface
[       OK ] PlatoSubproblemLibraryParallelExchangerInterface.test_parallel_exchanger_interface (0 ms)
[ RUN      ] PlatoSubproblemLibraryParallelExchangerInterface.test_parallel_exchanger_globals
[       OK ] PlatoSubproblemLibraryParallelExchangerInterface.test_parallel_exchanger_globals (0 ms)
[----------] 2 tests from PlatoSubproblemLibraryParallelExchangerInterface (0 ms total)

[----------] 3 tests from PlatoSubproblemLibraryNearestNeighborSearches
[ RUN      ] PlatoSubproblemLibraryNearestNeighborSearches.simplePoints_recommended
[       OK ] PlatoSubproblemLibraryNearestNeighborSearches.simplePoints_recommended (0 ms)
[ RUN      ] PlatoSubproblemLibraryNearestNeighborSearches.simplePoints_bruteForceNearestNeighbor
[       OK ] PlatoSubproblemLibraryNearestNeighborSearches.simplePoints_bruteForceNearestNeighbor (0 ms)
[ RUN      ] PlatoSubproblemLibraryNearestNeighborSearches.rigorousBruteForce
[       OK ] PlatoSubproblemLibraryNearestNeighborSearches.rigorousBruteForce (1 ms)
[----------] 3 tests from PlatoSubproblemLibraryNearestNeighborSearches (1 ms total)

[----------] 9 tests from PlatoSubproblemLibraryMpiWrapperInterface
[ RUN      ] PlatoSubproblemLibraryMpiWrapperInterface.send_and_recv_int
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperInterface.send_and_recv_int (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperInterface.send_and_recv_float
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperInterface.send_and_recv_float (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperInterface.send_and_recv_double
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperInterface.send_and_recv_double (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperInterface.allgather_int
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperInterface.allgather_int (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperInterface.allgather_float
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperInterface.allgather_float (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperInterface.allgather_double
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperInterface.allgather_double (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperInterface.allreducesum_int
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperInterface.allreducesum_int (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperInterface.allreducesum_float
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperInterface.allreducesum_float (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperInterface.allreducesum_double
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperInterface.allreducesum_double (0 ms)
[----------] 9 tests from PlatoSubproblemLibraryMpiWrapperInterface (0 ms total)

[----------] 9 tests from PlatoSubproblemLibraryMpiWrapperImplementation
[ RUN      ] PlatoSubproblemLibraryMpiWrapperImplementation.send_and_recv_int
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperImplementation.send_and_recv_int (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperImplementation.send_and_recv_float
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperImplementation.send_and_recv_float (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperImplementation.send_and_recv_double
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperImplementation.send_and_recv_double (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperImplementation.allgather_int
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperImplementation.allgather_int (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperImplementation.allgather_float
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperImplementation.allgather_float (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperImplementation.allgather_double
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperImplementation.allgather_double (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperImplementation.allreducesum_int
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperImplementation.allreducesum_int (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperImplementation.allreducesum_float
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperImplementation.allreducesum_float (0 ms)
[ RUN      ] PlatoSubproblemLibraryMpiWrapperImplementation.allreducesum_double
test not run; must be run in parallel
[       OK ] PlatoSubproblemLibraryMpiWrapperImplementation.allreducesum_double (0 ms)
[----------] 9 tests from PlatoSubproblemLibraryMpiWrapperImplementation (0 ms total)

[----------] 1 test from PlatoSubproblemLibraryMeshScaleAgent
[ RUN      ] PlatoSubproblemLibraryMeshScaleAgent.test_mesh_scale_agents
[       OK ] PlatoSubproblemLibraryMeshScaleAgent.test_mesh_scale_agents (0 ms)
[----------] 1 test from PlatoSubproblemLibraryMeshScaleAgent (0 ms total)

[----------] 2 tests from PlatoSubproblemLibraryMeshAbstraction
[ RUN      ] PlatoSubproblemLibraryMeshAbstraction.mesh_interface
[       OK ] PlatoSubproblemLibraryMeshAbstraction.mesh_interface (0 ms)
[ RUN      ] PlatoSubproblemLibraryMeshAbstraction.randomSubsetOfStructuredGrid
[       OK ] PlatoSubproblemLibraryMeshAbstraction.randomSubsetOfStructuredGrid (0 ms)
[----------] 2 tests from PlatoSubproblemLibraryMeshAbstraction (0 ms total)

[----------] 9 tests from PlatoSubproblemLibraryKernelFilter
[ RUN      ] PlatoSubproblemLibraryKernelFilter.small
[       OK ] PlatoSubproblemLibraryKernelFilter.small (0 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.medium
[       OK ] PlatoSubproblemLibraryKernelFilter.medium (2 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.elementParallelVsSerialConsistencyCheck
time-based random seed: 1707828685
[       OK ] PlatoSubproblemLibraryKernelFilter.elementParallelVsSerialConsistencyCheck (1 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.searchMethodsBruteForceToMorton
k1:5.38826e-05,k2:5.38826e-05
[       OK ] PlatoSubproblemLibraryKernelFilter.searchMethodsBruteForceToMorton (0 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.searchMethodsMortonToRadixGrid
k1:0.00415993,k2:0.00670004
[       OK ] PlatoSubproblemLibraryKernelFilter.searchMethodsMortonToRadixGrid (11 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.reproduceConstant
[       OK ] PlatoSubproblemLibraryKernelFilter.reproduceConstant (2 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.reproduceLinear
[       OK ] PlatoSubproblemLibraryKernelFilter.reproduceLinear (9 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.reproduceQuadratic
[       OK ] PlatoSubproblemLibraryKernelFilter.reproduceQuadratic (13 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.consistentExchangers
[       OK ] PlatoSubproblemLibraryKernelFilter.consistentExchangers (11 ms)
[----------] 9 tests from PlatoSubproblemLibraryKernelFilter (51 ms total)

[----------] 2 tests from PlatoSubproblemLibraryGradientCheck
[ RUN      ] PlatoSubproblemLibraryGradientCheck.simpleAccurate
[       OK ] PlatoSubproblemLibraryGradientCheck.simpleAccurate (0 ms)
[ RUN      ] PlatoSubproblemLibraryGradientCheck.simpleInaccurate
[       OK ] PlatoSubproblemLibraryGradientCheck.simpleInaccurate (0 ms)
[----------] 2 tests from PlatoSubproblemLibraryGradientCheck (0 ms total)

[----------] 2 tests from PlatoSubproblemLibraryGlobalUtilities
[ RUN      ] PlatoSubproblemLibraryGlobalUtilities.basic
a pleasant message
a fatal message
[       OK ] PlatoSubproblemLibraryGlobalUtilities.basic (0 ms)
[ RUN      ] PlatoSubproblemLibraryGlobalUtilities.vectors
[3]:{0.100000,-3.000000,4.200000}[4]:{1,0,1,0}
[7]:{-3.000000,1.000000,4.000000,2.000000,-1.000000,0.000000,7.000000}
[       OK ] PlatoSubproblemLibraryGlobalUtilities.vectors (0 ms)
[----------] 2 tests from PlatoSubproblemLibraryGlobalUtilities (0 ms total)

[----------] 44 tests from PlatoSubproblemLibraryFreeHelpers
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.fractionalSphericalSector
[       OK ] PlatoSubproblemLibraryFreeHelpers.fractionalSphericalSector (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.computeOverhang
[       OK ] PlatoSubproblemLibraryFreeHelpers.computeOverhang (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.checkHeavisideDerivative_threshold
[       OK ] PlatoSubproblemLibraryFreeHelpers.checkHeavisideDerivative_threshold (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.checkHeavisideDerivative_noThreshold
[       OK ] PlatoSubproblemLibraryFreeHelpers.checkHeavisideDerivative_noThreshold (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.checkTANHDerivative_finite_difference
[       OK ] PlatoSubproblemLibraryFreeHelpers.checkTANHDerivative_finite_difference (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.checkTANHEval
[       OK ] PlatoSubproblemLibraryFreeHelpers.checkTANHEval (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.checkTANHDerivative
[       OK ] PlatoSubproblemLibraryFreeHelpers.checkTANHDerivative (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.fillWithIndex
[       OK ] PlatoSubproblemLibraryFreeHelpers.fillWithIndex (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.randomOrthogonal
[       OK ] PlatoSubproblemLibraryFreeHelpers.randomOrthogonal (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.randomOrthogonalWithZeros
[       OK ] PlatoSubproblemLibraryFreeHelpers.randomOrthogonalWithZeros (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.solveHyperplaneSeparators
[       OK ] PlatoSubproblemLibraryFreeHelpers.solveHyperplaneSeparators (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.solveBisector
[       OK ] PlatoSubproblemLibraryFreeHelpers.solveBisector (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.pointToPlaneDistance
[       OK ] PlatoSubproblemLibraryFreeHelpers.pointToPlaneDistance (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.simpleBinaryBoolVector
[       OK ] PlatoSubproblemLibraryFreeHelpers.simpleBinaryBoolVector (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.longBinaryBoolVector
[       OK ] PlatoSubproblemLibraryFreeHelpers.longBinaryBoolVector (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.isPrime
[       OK ] PlatoSubproblemLibraryFreeHelpers.isPrime (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.transferVectorTypes
[       OK ] PlatoSubproblemLibraryFreeHelpers.transferVectorTypes (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.testAxpy
[       OK ] PlatoSubproblemLibraryFreeHelpers.testAxpy (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.subsetsOfSets
[       OK ] PlatoSubproblemLibraryFreeHelpers.subsetsOfSets (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.factorials
[       OK ] PlatoSubproblemLibraryFreeHelpers.factorials (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.chooses
[       OK ] PlatoSubproblemLibraryFreeHelpers.chooses (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.multichooses
[       OK ] PlatoSubproblemLibraryFreeHelpers.multichooses (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.sortDescending
[       OK ] PlatoSubproblemLibraryFreeHelpers.sortDescending (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.cumulativeSumInt
[       OK ] PlatoSubproblemLibraryFreeHelpers.cumulativeSumInt (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.cumulativeSumDouble
[       OK ] PlatoSubproblemLibraryFreeHelpers.cumulativeSumDouble (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.sumInt
[       OK ] PlatoSubproblemLibraryFreeHelpers.sumInt (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.sumDouble
[       OK ] PlatoSubproblemLibraryFreeHelpers.sumDouble (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.meanDouble
[       OK ] PlatoSubproblemLibraryFreeHelpers.meanDouble (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.productInt
[       OK ] PlatoSubproblemLibraryFreeHelpers.productInt (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.productDouble
[       OK ] PlatoSubproblemLibraryFreeHelpers.productDouble (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.logProductInt
[       OK ] PlatoSubproblemLibraryFreeHelpers.logProductInt (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.logProductDouble
[       OK ] PlatoSubproblemLibraryFreeHelpers.logProductDouble (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.countBool
[       OK ] PlatoSubproblemLibraryFreeHelpers.countBool (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.countBoolVec
[       OK ] PlatoSubproblemLibraryFreeHelpers.countBoolVec (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.countPtr
[       OK ] PlatoSubproblemLibraryFreeHelpers.countPtr (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.maxInt
[       OK ] PlatoSubproblemLibraryFreeHelpers.maxInt (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.maxDouble
[       OK ] PlatoSubproblemLibraryFreeHelpers.maxDouble (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.minInt
[       OK ] PlatoSubproblemLibraryFreeHelpers.minInt (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.minDouble
[       OK ] PlatoSubproblemLibraryFreeHelpers.minDouble (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.invertVectorToMap
[       OK ] PlatoSubproblemLibraryFreeHelpers.invertVectorToMap (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.safeFree
[       OK ] PlatoSubproblemLibraryFreeHelpers.safeFree (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.filenamePrefix
[       OK ] PlatoSubproblemLibraryFreeHelpers.filenamePrefix (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.determinant3X3
[       OK ] PlatoSubproblemLibraryFreeHelpers.determinant3X3 (0 ms)
[ RUN      ] PlatoSubproblemLibraryFreeHelpers.linearInterpolation
[       OK ] PlatoSubproblemLibraryFreeHelpers.linearInterpolation (0 ms)
[----------] 44 tests from PlatoSubproblemLibraryFreeHelpers (0 ms total)

[----------] 8 tests from PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches
[ RUN      ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.simpleRadixGrid
[       OK ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.simpleRadixGrid (0 ms)
[ RUN      ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.rigorousRadixGrid
[       OK ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.rigorousRadixGrid (1 ms)
[ RUN      ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.rigorousBruteForce
[       OK ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.rigorousBruteForce (1 ms)
[ RUN      ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.handleZeroRadius_recommended
[       OK ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.handleZeroRadius_recommended (0 ms)
[ RUN      ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.handleZeroRadius_boundingBoxBruteForce
[       OK ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.handleZeroRadius_boundingBoxBruteForce (0 ms)
[ RUN      ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.handleZeroRadius_boundingBoxMortonHierarchy
[       OK ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.handleZeroRadius_boundingBoxMortonHierarchy (0 ms)
[ RUN      ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.handleZeroRadius_bruteForceFixedRadiusNearestNeighbors
[       OK ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.handleZeroRadius_bruteForceFixedRadiusNearestNeighbors (0 ms)
[ RUN      ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.handleZeroRadius_radixGridFixedRadiusNearestNeighbors
[       OK ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.handleZeroRadius_radixGridFixedRadiusNearestNeighbors (0 ms)
[----------] 8 tests from PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches (3 ms total)

[----------] 12 tests from PlatoSubproblemLibraryDenseMatrixImplementation
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.matvec_simple
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.matvec_simple (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.matvec_simpleTranspose
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.matvec_simpleTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.matvec_anotherTranspose
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.matvec_anotherTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.fill
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.fill (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.fillByRowMajor
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.fillByRowMajor (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.identity
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.identity (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.aXpY
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.aXpY (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.product
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.product (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.productLeftTranspose
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.productLeftTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.productRightTranspose
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.productRightTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.productBothTranspose
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.productBothTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixImplementation.scale
[       OK ] PlatoSubproblemLibraryDenseMatrixImplementation.scale (0 ms)
[----------] 12 tests from PlatoSubproblemLibraryDenseMatrixImplementation (0 ms total)

[----------] 21 tests from PlatoSubproblemLibraryDenseMatrixBuilder
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.matvec_simple
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.matvec_simple (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.matvec_simpleTranspose
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.matvec_simpleTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.matvec_anotherTranspose
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.matvec_anotherTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.fill
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.fill (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.fillByRowMajor
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.fillByRowMajor (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.submatrix
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.submatrix (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.outerProduct
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.outerProduct (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.getBuilder
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.getBuilder (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.identity
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.identity (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.aXpY
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.aXpY (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.product
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.product (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.productLeftTranspose
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.productLeftTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.productRightTranspose
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.productRightTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.productBothTranspose
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.productBothTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.scale
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.scale (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.dotSelf
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.dotSelf (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.dotOther
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.dotOther (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.getDiagonal
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.getDiagonal (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.permuteColumns
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.permuteColumns (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.scaleColumns
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.scaleColumns (0 ms)
[ RUN      ] PlatoSubproblemLibraryDenseMatrixBuilder.getRowAndColumn
[       OK ] PlatoSubproblemLibraryDenseMatrixBuilder.getRowAndColumn (0 ms)
[----------] 21 tests from PlatoSubproblemLibraryDenseMatrixBuilder (0 ms total)

[----------] 5 tests from PlatoSubproblemLibraryConjugateGradient
[ RUN      ] PlatoSubproblemLibraryConjugateGradient.twoByTwo
[       OK ] PlatoSubproblemLibraryConjugateGradient.twoByTwo (0 ms)
[ RUN      ] PlatoSubproblemLibraryConjugateGradient.threeByThree
[       OK ] PlatoSubproblemLibraryConjugateGradient.threeByThree (0 ms)
[ RUN      ] PlatoSubproblemLibraryConjugateGradient.singular
[       OK ] PlatoSubproblemLibraryConjugateGradient.singular (0 ms)
[ RUN      ] PlatoSubproblemLibraryConjugateGradient.nonSymmetric
[       OK ] PlatoSubproblemLibraryConjugateGradient.nonSymmetric (0 ms)
[ RUN      ] PlatoSubproblemLibraryConjugateGradient.nonPositiveDefinite
[       OK ] PlatoSubproblemLibraryConjugateGradient.nonPositiveDefinite (0 ms)
[----------] 5 tests from PlatoSubproblemLibraryConjugateGradient (0 ms total)

[----------] 8 tests from PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.constructor
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.constructor (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.getNonZeros
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.getNonZeros (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.matVec
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.matVec (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.matVecTranspose
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.matVecTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.matVecToReduced
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.matVecToReduced (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.matVecToReducedTranspose
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.matVecToReducedTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.sendAndRecv
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.sendAndRecv (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.transpose
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation.transpose (0 ms)
[----------] 8 tests from PlatoSubproblemLibraryCompressedRowSparseMatrixImplementation (0 ms total)

[----------] 9 tests from PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.constructor
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.constructor (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.getNonZeros
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.getNonZeros (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.matVec
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.matVec (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.matVecTranspose
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.matVecTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.matVecToReduced
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.matVecToReduced (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.matVecToReducedTranspose
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.matVecToReducedTranspose (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.sendAndRecv
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.sendAndRecv (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.transpose
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.transpose (0 ms)
[ RUN      ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.OutOfRowOrderContruction
[       OK ] PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder.OutOfRowOrderContruction (0 ms)
[----------] 9 tests from PlatoSubproblemLibraryCompressedRowSparseMatrixBuilder (0 ms total)

[----------] 4 tests from PlatoSubproblemLibraryBoundingBoxSearches
[ RUN      ] PlatoSubproblemLibraryBoundingBoxSearches.rigorousBoundingBoxMortonHierarchy
[       OK ] PlatoSubproblemLibraryBoundingBoxSearches.rigorousBoundingBoxMortonHierarchy (0 ms)
[ RUN      ] PlatoSubproblemLibraryBoundingBoxSearches.rigorousBoundingBoxBruteForce
[       OK ] PlatoSubproblemLibraryBoundingBoxSearches.rigorousBoundingBoxBruteForce (0 ms)
[ RUN      ] PlatoSubproblemLibraryBoundingBoxSearches.cylinderBoundingBoxMortonHierarchy
[       OK ] PlatoSubproblemLibraryBoundingBoxSearches.cylinderBoundingBoxMortonHierarchy (44 ms)
[ RUN      ] PlatoSubproblemLibraryBoundingBoxSearches.cylinderBoundingBoxBruteForce
[       OK ] PlatoSubproblemLibraryBoundingBoxSearches.cylinderBoundingBoxBruteForce (57 ms)
[----------] 4 tests from PlatoSubproblemLibraryBoundingBoxSearches (102 ms total)

[----------] 5 tests from PlatoSubproblemLibraryBoundingBoxMortonHierachy
[ RUN      ] PlatoSubproblemLibraryBoundingBoxMortonHierachy.properties
[       OK ] PlatoSubproblemLibraryBoundingBoxMortonHierachy.properties (0 ms)
[ RUN      ] PlatoSubproblemLibraryBoundingBoxMortonHierachy.utilitiesGetSizers
[       OK ] PlatoSubproblemLibraryBoundingBoxMortonHierachy.utilitiesGetSizers (0 ms)
[ RUN      ] PlatoSubproblemLibraryBoundingBoxMortonHierachy.utilitiesSmallestTwoPower
[       OK ] PlatoSubproblemLibraryBoundingBoxMortonHierachy.utilitiesSmallestTwoPower (0 ms)
[ RUN      ] PlatoSubproblemLibraryBoundingBoxMortonHierachy.utilitiesIndexesToPlaceTwoNodes
[       OK ] PlatoSubproblemLibraryBoundingBoxMortonHierachy.utilitiesIndexesToPlaceTwoNodes (0 ms)
[ RUN      ] PlatoSubproblemLibraryBoundingBoxMortonHierachy.codeSortSimple
[       OK ] PlatoSubproblemLibraryBoundingBoxMortonHierachy.codeSortSimple (0 ms)
[----------] 5 tests from PlatoSubproblemLibraryBoundingBoxMortonHierachy (0 ms total)

[----------] 2 tests from PlatoSubproblemLibraryAxisAlignedBoundBox
[ RUN      ] PlatoSubproblemLibraryAxisAlignedBoundBox.overlapAndContains
[       OK ] PlatoSubproblemLibraryAxisAlignedBoundBox.overlapAndContains (0 ms)
[ RUN      ] PlatoSubproblemLibraryAxisAlignedBoundBox.grow
[       OK ] PlatoSubproblemLibraryAxisAlignedBoundBox.grow (0 ms)
[----------] 2 tests from PlatoSubproblemLibraryAxisAlignedBoundBox (0 ms total)

[----------] 2 tests from PlatoSubproblemLibraryBasicDiscreteObjective
[ RUN      ] PlatoSubproblemLibraryBasicDiscreteObjective.testObjective
[       OK ] PlatoSubproblemLibraryBasicDiscreteObjective.testObjective (0 ms)
[ RUN      ] PlatoSubproblemLibraryBasicDiscreteObjective.testSearcherPass
[       OK ] PlatoSubproblemLibraryBasicDiscreteObjective.testSearcherPass (384 ms)
[----------] 2 tests from PlatoSubproblemLibraryBasicDiscreteObjective (384 ms total)

[----------] 4 tests from PlatoSubproblemLibraryBasicDenseVectorOperations
[ RUN      ] PlatoSubproblemLibraryBasicDenseVectorOperations.dot
[       OK ] PlatoSubproblemLibraryBasicDenseVectorOperations.dot (0 ms)
[ RUN      ] PlatoSubproblemLibraryBasicDenseVectorOperations.axpy
[       OK ] PlatoSubproblemLibraryBasicDenseVectorOperations.axpy (0 ms)
[ RUN      ] PlatoSubproblemLibraryBasicDenseVectorOperations.scale
[       OK ] PlatoSubproblemLibraryBasicDenseVectorOperations.scale (0 ms)
[ RUN      ] PlatoSubproblemLibraryBasicDenseVectorOperations.multiply
[       OK ] PlatoSubproblemLibraryBasicDenseVectorOperations.multiply (0 ms)
[----------] 4 tests from PlatoSubproblemLibraryBasicDenseVectorOperations (0 ms total)

[----------] 1 test from PlatoSubproblemLibraryAbstractAuthority
[ RUN      ] PlatoSubproblemLibraryAbstractAuthority.basic
hello, world!
hello, world!
[       OK ] PlatoSubproblemLibraryAbstractAuthority.basic (0 ms)
[----------] 1 test from PlatoSubproblemLibraryAbstractAuthority (0 ms total)

[----------] 2 tests from PlatoSubproblemLibraryPoint
[ RUN      ] PlatoSubproblemLibraryPoint.allocation
[       OK ] PlatoSubproblemLibraryPoint.allocation (0 ms)
[ RUN      ] PlatoSubproblemLibraryPoint.charSet
[       OK ] PlatoSubproblemLibraryPoint.charSet (0 ms)
[----------] 2 tests from PlatoSubproblemLibraryPoint (0 ms total)

[----------] 13 tests from PlatoSubproblemLibraryVector
[ RUN      ] PlatoSubproblemLibraryVector.allocation
[       OK ] PlatoSubproblemLibraryVector.allocation (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.set_and_get
[       OK ] PlatoSubproblemLibraryVector.set_and_get (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.euclideanNorm
[       OK ] PlatoSubproblemLibraryVector.euclideanNorm (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.normalize
[       OK ] PlatoSubproblemLibraryVector.normalize (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.add
[       OK ] PlatoSubproblemLibraryVector.add (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.subtract
[       OK ] PlatoSubproblemLibraryVector.subtract (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.operatorEquals
[       OK ] PlatoSubproblemLibraryVector.operatorEquals (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.multiply
[       OK ] PlatoSubproblemLibraryVector.multiply (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.crossProduct
[       OK ] PlatoSubproblemLibraryVector.crossProduct (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.dotProduct
[       OK ] PlatoSubproblemLibraryVector.dotProduct (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.angleBetween
[       OK ] PlatoSubproblemLibraryVector.angleBetween (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.operatorEqualsEquals
[       OK ] PlatoSubproblemLibraryVector.operatorEqualsEquals (0 ms)
[ RUN      ] PlatoSubproblemLibraryVector.getBoundingBox
[       OK ] PlatoSubproblemLibraryVector.getBoundingBox (0 ms)
[----------] 13 tests from PlatoSubproblemLibraryVector (0 ms total)

[----------] 7 tests from PlatoTimersTree
[ RUN      ] PlatoTimersTree.simple
Plato Timers:
partition                                         |seconds        |percentage     |entrances      
optimizer                                         |0              |0              |1              
filter                                            |1              |33.33333333    |1              
mesh_services                                     |2              |66.66666667    |2              
[       OK ] PlatoTimersTree.simple (0 ms)
[ RUN      ] PlatoTimersTree.complex
[       OK ] PlatoTimersTree.complex (0 ms)
[ RUN      ] PlatoTimersTree.expectedGracefulFailureFromEmptyStack
[       OK ] PlatoTimersTree.expectedGracefulFailureFromEmptyStack (0 ms)
[ RUN      ] PlatoTimersTree.expectedGracefulFailureFromPrematureEnding
[       OK ] PlatoTimersTree.expectedGracefulFailureFromPrematureEnding (0 ms)
[ RUN      ] PlatoTimersTree.expectSuccessAllPartitionEnumMapped
Plato Timers:
partition                                         |seconds        |percentage     |entrances      
optimizer                                         |0              |0              |0              
filter                                            |0              |0              |0              
mesh_services                                     |0              |0              |0              
file_input_output                                 |0              |0              |0              
physics_compute                                   |0              |0              |0              
aggregator                                        |0              |0              |0              
uncategorized                                     |2.540000001e-07|100            |1              
[       OK ] PlatoTimersTree.expectSuccessAllPartitionEnumMapped (0 ms)
[ RUN      ] PlatoTimersTree.expectedGracefulFailureAllPartitionEnumMapped
Plato Timers:
partition                                         |seconds        |percentage     |entrances      
optimizer                                         |0              |0              |0              
filter                                            |0              |0              |0              
mesh_services                                     |0              |0              |0              
file_input_output                                 |0              |0              |0              
physics_compute                                   |0              |0              |0              
aggregator                                        |0              |0              |0              
uncategorized                                     |0              |0              |0              
get_string_from_partition_enum: could not match partition (7); displayed time should not be trusted. 
[       OK ] PlatoTimersTree.expectedGracefulFailureAllPartitionEnumMapped (0 ms)
[ RUN      ] PlatoTimersTree.expectedGracefulFailureBeginPartitionOutOfBounds
[       OK ] PlatoTimersTree.expectedGracefulFailureBeginPartitionOutOfBounds (0 ms)
[----------] 7 tests from PlatoTimersTree (0 ms total)

[----------] 10 tests from PlatoSubproblemLibraryOrthogonalGridUtilities
[ RUN      ] PlatoSubproblemLibraryOrthogonalGridUtilities.constructor
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.constructor (0 ms)
[ RUN      ] PlatoSubproblemLibraryOrthogonalGridUtilities.getGridDimensions
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.getGridDimensions (0 ms)
[ RUN      ] PlatoSubproblemLibraryOrthogonalGridUtilities.computeGridXYZCoordinates
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.computeGridXYZCoordinates (25 ms)
[ RUN      ] PlatoSubproblemLibraryOrthogonalGridUtilities.getSerializedIndex
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.getSerializedIndex (0 ms)
[ RUN      ] PlatoSubproblemLibraryOrthogonalGridUtilities.getSupportIndices
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.getSupportIndices (0 ms)
[ RUN      ] PlatoSubproblemLibraryOrthogonalGridUtilities.getContainingGridElement
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.getContainingGridElement (0 ms)
[ RUN      ] PlatoSubproblemLibraryOrthogonalGridUtilities.getSurroundingIndices
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.getSurroundingIndices (0 ms)
[ RUN      ] PlatoSubproblemLibraryOrthogonalGridUtilities.interpolateScalar
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.interpolateScalar (0 ms)
[ RUN      ] PlatoSubproblemLibraryOrthogonalGridUtilities.computePointUVWCoordinates
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.computePointUVWCoordinates (0 ms)
[ RUN      ] PlatoSubproblemLibraryOrthogonalGridUtilities.computeGridPointUVWCoordinates
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.computeGridPointUVWCoordinates (0 ms)
[----------] 10 tests from PlatoSubproblemLibraryOrthogonalGridUtilities (26 ms total)

[----------] 2 tests from PlatoSubproblemLibraryRegularHex8
[ RUN      ] PlatoSubproblemLibraryRegularHex8.construction
[       OK ] PlatoSubproblemLibraryRegularHex8.construction (0 ms)
[ RUN      ] PlatoSubproblemLibraryRegularHex8.interpolateScalar
[       OK ] PlatoSubproblemLibraryRegularHex8.interpolateScalar (0 ms)
[----------] 2 tests from PlatoSubproblemLibraryRegularHex8 (0 ms total)

[----------] Global test environment tear-down
[==========] 613 tests from 36 test suites ran. (20710 ms total)
[  PASSED  ] 613 tests.

  YOU HAVE 2 DISABLED TESTS

<end of output>
Test time =  20.95 sec
----------------------------------------------------------
Test Passed.
"PlatoMainUnitTester" end time: Feb 13 05:51 MST
"PlatoMainUnitTester" time elapsed: 00:00:20
----------------------------------------------------------

End testing: Feb 13 05:51 MST

large =  20.95 sec*proc

small =   0.48 sec*proc

