Start testing: Mar 06 04:12 MST
----------------------------------------------------------
1/5 Testing: PlatoTools_UnitTester
1/5 Test: PlatoTools_UnitTester
Command: "/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/tools/unittest/PlatoTools_UnitTester"
Directory: /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/tools/unittest
"PlatoTools_UnitTester" start time: Mar 06 04:12 MST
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
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"PlatoTools_UnitTester" end time: Mar 06 04:12 MST
"PlatoTools_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

Unable to find executable: /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
2/5 Testing: PlatoXMLGenerator_UnitTester
2/5 Test: PlatoXMLGenerator_UnitTester
Command: ""
Directory: /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest
"PlatoXMLGenerator_UnitTester" start time: 
Output:
----------------------------------------------------------
<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"PlatoXMLGenerator_UnitTester" end time: Mar 06 04:12 MST
"PlatoXMLGenerator_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

3/5 Testing: Plato_Operations_UnitTester
3/5 Test: Plato_Operations_UnitTester
Command: "/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/operations/unittest/Plato_Operations_UnitTester"
Directory: /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/operations/unittest
"Plato_Operations_UnitTester" start time: Mar 06 04:12 MST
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
Current working directory: /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/operations/unittest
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
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"Plato_Operations_UnitTester" end time: Mar 06 04:12 MST
"Plato_Operations_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

4/5 Testing: PlatoSu2ToExodus_UnitTester
4/5 Test: PlatoSu2ToExodus_UnitTester
Command: "/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester"
Directory: /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/Su2ToExodus/unittest
"PlatoSu2ToExodus_UnitTester" start time: Mar 06 04:12 MST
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
[       OK ] PlatoTestSu2ToExodus.readSu2FileFromStream (3 ms)
[----------] 9 tests from PlatoTestSu2ToExodus (4 ms total)

[----------] Global test environment tear-down
[==========] 9 tests from 1 test suite ran. (4 ms total)
[  PASSED  ] 9 tests.
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"PlatoSu2ToExodus_UnitTester" end time: Mar 06 04:12 MST
"PlatoSu2ToExodus_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

Unable to find executable: /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/PlatoMainUnitTester
5/5 Testing: PlatoMainUnitTester
5/5 Test: PlatoMainUnitTester
Command: ""
Directory: /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest
"PlatoMainUnitTester" start time: 
Output:
----------------------------------------------------------
<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"PlatoMainUnitTester" end time: Mar 06 04:12 MST
"PlatoMainUnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Mar 06 04:12 MST

large =   0.00 sec*proc

small =   0.47 sec*proc

