Start testing: Jan 09 03:33 MST
----------------------------------------------------------
1/5 Testing: PlatoTools_UnitTester
1/5 Test: PlatoTools_UnitTester
Command: "/projects/NT_Morph/engine/build/base/src/tools/unittest/PlatoTools_UnitTester"
Directory: /projects/NT_Morph/engine/build/base/src/tools/unittest
"PlatoTools_UnitTester" start time: Jan 09 03:33 MST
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
[----------] 16 tests from PlatoTestInputData (0 ms total)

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
[==========] 28 tests from 3 test suites ran. (0 ms total)
[  PASSED  ] 28 tests.
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"PlatoTools_UnitTester" end time: Jan 09 03:33 MST
"PlatoTools_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

2/5 Testing: PlatoXMLGenerator_UnitTester
2/5 Test: PlatoXMLGenerator_UnitTester
Command: "/projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester"
Directory: /projects/NT_Morph/engine/build/base/src/input_generator/unittest
"PlatoXMLGenerator_UnitTester" start time: Jan 09 03:33 MST
Output:
----------------------------------------------------------
[==========] Running 635 tests from 2 test suites.
[----------] Global test environment set-up.
[----------] 23 tests from UnitTesterUtilities
[ RUN      ] UnitTesterUtilities.TestChildrenABXY
[       OK ] UnitTesterUtilities.TestChildrenABXY (0 ms)
[ RUN      ] UnitTesterUtilities.TestChildrenAAXY
[       OK ] UnitTesterUtilities.TestChildrenAAXY (0 ms)
[ RUN      ] UnitTesterUtilities.TestChildrenABXX
[       OK ] UnitTesterUtilities.TestChildrenABXX (0 ms)
[ RUN      ] UnitTesterUtilities.TestChildrenABAXYZ
[       OK ] UnitTesterUtilities.TestChildrenABAXYZ (0 ms)
[ RUN      ] UnitTesterUtilities.TestChildrenExpectFailToPassABXX
Did not find child at index 0.
Child  = "File"
Gold  = "File2"
Array[0] = ( File2 , test) 
Array[1] = ( File , test) 
1
[       OK ] UnitTesterUtilities.TestChildrenExpectFailToPassABXX (0 ms)
[ RUN      ] UnitTesterUtilities.TestChildrenExpectFailToPassAAXY
Did not find child value at index 0.
Child Value = "test2"
Gold Value = "test"
Gold children values are:
Array[0] = ( File , test) 
Array[1] = ( File , test2) 
1
[       OK ] UnitTesterUtilities.TestChildrenExpectFailToPassAAXY (0 ms)
[ RUN      ] UnitTesterUtilities.TestChildrenExpectFailToPassABAXYY
Did not find child value at index 2.
Child Value = "test"
Gold Value = "test3"
Gold children values are:
Array[0] = ( File , test) 
Array[1] = ( File2 , test2) 
Array[2] = ( File , test3) 
1
[       OK ] UnitTesterUtilities.TestChildrenExpectFailToPassABAXYY (0 ms)
[ RUN      ] UnitTesterUtilities.TestChildrenExpectFailToPassABCXYX
Did not find child value at index 2.
Child Value = "test3"
Gold Value = "test"
Gold children values are:
Array[0] = ( File , test) 
Array[1] = ( File2 , test2) 
Array[2] = ( File3 , test) 
1
[       OK ] UnitTesterUtilities.TestChildrenExpectFailToPassABCXYX (0 ms)
[ RUN      ] UnitTesterUtilities.TestChildrenExpectFailToPassTooManyKeyValues
Too many key-value pairs.
Golden pairs are:
Array[0] = ( File , test) 
Array[1] = ( File2 , test2) 
Array[2] = ( File3 , test3) 
1
[       OK ] UnitTesterUtilities.TestChildrenExpectFailToPassTooManyKeyValues (0 ms)
[ RUN      ] UnitTesterUtilities.TestChildrenExpectFailToPassTooFewKeyValues
1
[       OK ] UnitTesterUtilities.TestChildrenExpectFailToPassTooFewKeyValues (0 ms)
[ RUN      ] UnitTesterUtilities.TestChildrenExpectFailToPassEmptyNode
Empty children (so sad).
These were the golden values you thought you were testing:
Array[0] = ( File , test) 
1
[       OK ] UnitTesterUtilities.TestChildrenExpectFailToPassEmptyNode (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesABXY
[       OK ] UnitTesterUtilities.TestAttributesABXY (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesAAXY
[       OK ] UnitTesterUtilities.TestAttributesAAXY (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesABXX
[       OK ] UnitTesterUtilities.TestAttributesABXX (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesAAXX
[       OK ] UnitTesterUtilities.TestAttributesAAXX (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesABAXYZ
[       OK ] UnitTesterUtilities.TestAttributesABAXYZ (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesExpectFailToPassABXY
Did not find child value at index 0.
Child Value = "list"
Gold Value = "E"
Gold children values are:
Array[0] = ( var , E) 
Array[1] = ( in , list) 
1
[       OK ] UnitTesterUtilities.TestAttributesExpectFailToPassABXY (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesExpectFailToPassAAXY
Did not find child value at index 0.
Child Value = "list"
Gold Value = "E"
Gold children values are:
Array[0] = ( in , E) 
Array[1] = ( in , list) 
1
[       OK ] UnitTesterUtilities.TestAttributesExpectFailToPassAAXY (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesExpectFailToPassABXX
Did not find child at index 0.
Child  = "param"
Gold  = "in"
Array[0] = ( in , E) 
Array[1] = ( param , E) 
1
[       OK ] UnitTesterUtilities.TestAttributesExpectFailToPassABXX (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesExpectFailToPassABAXYZ
Did not find child value at index 2.
Child Value = "X"
Gold Value = "Z"
Gold children values are:
Array[0] = ( param , X) 
Array[1] = ( in , Y) 
Array[2] = ( param , Z) 
1
[       OK ] UnitTesterUtilities.TestAttributesExpectFailToPassABAXYZ (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesExpectFailToPassNoAttributes
Empty attributes.
These were the golden values you thought you were testing:
Array[0] = ( param , X) 
Array[1] = ( in , Y) 
1
[       OK ] UnitTesterUtilities.TestAttributesExpectFailToPassNoAttributes (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesExpectFailToPassTooManyAttributes
1
[       OK ] UnitTesterUtilities.TestAttributesExpectFailToPassTooManyAttributes (0 ms)
[ RUN      ] UnitTesterUtilities.TestAttributesExpectFailToPassTooManyGoldPairs
Too many key-value pairs.
Golden pairs are:
Array[0] = ( param , X) 
Array[1] = ( in , Y) 
Array[2] = ( param , Z) 
1
[       OK ] UnitTesterUtilities.TestAttributesExpectFailToPassTooManyGoldPairs (0 ms)
[----------] 23 tests from UnitTesterUtilities (0 ms total)

[----------] 612 tests from PlatoTestXMLGenerator
[ RUN      ] PlatoTestXMLGenerator.ComputeGreatestDivisor
[       OK ] PlatoTestXMLGenerator.ComputeGreatestDivisor (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TransformTokens
[       OK ] PlatoTestXMLGenerator.TransformTokens (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseTagValues
[       OK ] PlatoTestXMLGenerator.ParseTagValues (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseUncertainty_ErrorInvalidMean
[       OK ] PlatoTestXMLGenerator.ParseUncertainty_ErrorInvalidMean (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseUncertainty_ErrorMeanMinusStdLesserThanLowerBound
[       OK ] PlatoTestXMLGenerator.ParseUncertainty_ErrorMeanMinusStdLesserThanLowerBound (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseUncertainty_ErrorMeanPlusStdGreaterThanUpperBound
[       OK ] PlatoTestXMLGenerator.ParseUncertainty_ErrorMeanPlusStdGreaterThanUpperBound (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseUncertainty_OneRandomVar
[       OK ] PlatoTestXMLGenerator.ParseUncertainty_OneRandomVar (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseUncertainty_TwoRandomVar
[       OK ] PlatoTestXMLGenerator.ParseUncertainty_TwoRandomVar (0 ms)
[ RUN      ] PlatoTestXMLGenerator.parseSingleValue
[       OK ] PlatoTestXMLGenerator.parseSingleValue (0 ms)
[ RUN      ] PlatoTestXMLGenerator.parseSingleUnLoweredValue
[       OK ] PlatoTestXMLGenerator.parseSingleUnLoweredValue (0 ms)
[ RUN      ] PlatoTestXMLGenerator.parseTokens
[       OK ] PlatoTestXMLGenerator.parseTokens (0 ms)
[ RUN      ] PlatoTestXMLGenerator.parseCommentTokens
[       OK ] PlatoTestXMLGenerator.parseCommentTokens (0 ms)
[ RUN      ] PlatoTestXMLGenerator.parseProcedureDakotaVectorEntries
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.parseProcedureDakotaVectorEntries (1 ms)
[ RUN      ] PlatoTestXMLGenerator.parseProcedure
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_file_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_heaviside_min" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "filter_heaviside_max" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "filter_heaviside_max" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.parseProcedure (20 ms)
[ RUN      ] PlatoTestXMLGenerator.parseProcedure_MeshMap
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.parseProcedure_MeshMap (3 ms)
[ RUN      ] PlatoTestXMLGenerator.parseMesh
ERROR: No value specified after "name" keyword.
Did not recognize: bad_keyword 
ERROR: Unrecognized keyword.
[       OK ] PlatoTestXMLGenerator.parseMesh (0 ms)
[ RUN      ] PlatoTestXMLGenerator.parseBlocks
[       OK ] PlatoTestXMLGenerator.parseBlocks (0 ms)
[ RUN      ] PlatoTestXMLGenerator.parseCriteria
[       OK ] PlatoTestXMLGenerator.parseCriteria (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SROM_SolveSromProblem_ReadSampleProbPairsFromFile
[       OK ] PlatoTestXMLGenerator.SROM_SolveSromProblem_ReadSampleProbPairsFromFile (2 ms)
[ RUN      ] PlatoTestXMLGenerator.uncertainty_analyzeNewWorkflow
[       OK ] PlatoTestXMLGenerator.uncertainty_analyzeNewWorkflow (23 ms)
[ RUN      ] PlatoTestXMLGenerator.uncertainty_analyzeNewWorkflow_randomPlusDeterministic
[       OK ] PlatoTestXMLGenerator.uncertainty_analyzeNewWorkflow_randomPlusDeterministic (123 ms)
[ RUN      ] PlatoTestXMLGenerator.appendMMAOptions_topology
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_use_ipopt_sub_problem_solver" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "100" for parameter "max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_use_ipopt_sub_problem_solver" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.appendMMAOptions_topology (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendMMAOptions_shape
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Setting the control_stagnation_tolerance parameter to -1. Explicitly set this value to something else if desired.
INFO: Setting the objective_stagnation_tolerance parameter to -1. Explicitly set this value to something else if desired.
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_use_ipopt_sub_problem_solver" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "100" for parameter "max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_use_ipopt_sub_problem_solver" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.appendMMAOptions_shape (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendUMMAOptions_shape
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.appendUMMAOptions_shape (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ShapeOptimization_num_shape_design_varibles_good_1
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Setting the control_stagnation_tolerance parameter to -1. Explicitly set this value to something else if desired.
INFO: Setting the objective_stagnation_tolerance parameter to -1. Explicitly set this value to something else if desired.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_use_ipopt_sub_problem_solver" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "shape_study_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.ShapeOptimization_num_shape_design_varibles_good_1 (3 ms)
[ RUN      ] PlatoTestXMLGenerator.ShapeOptimization_num_shape_design_varibles_good_2
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Setting the control_stagnation_tolerance parameter to -1. Explicitly set this value to something else if desired.
INFO: Setting the objective_stagnation_tolerance parameter to -1. Explicitly set this value to something else if desired.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_use_ipopt_sub_problem_solver" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "shape_study_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.ShapeOptimization_num_shape_design_varibles_good_2 (10 ms)
[ RUN      ] PlatoTestXMLGenerator.Clean_XML_Files
[       OK ] PlatoTestXMLGenerator.Clean_XML_Files (0 ms)
[ RUN      ] PlatoTestXMLGenerator.Parallel_AnalysisWorkflow
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.Parallel_AnalysisWorkflow (3 ms)
[ RUN      ] PlatoTestXMLGenerator.Parallel_AnalyzeMechanicalResponseCriterion_PlusHelmholtz
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_service" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_service" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_elastic
INFO: Using default value of "1.0" for parameter "boundary_sticking_penalty" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.Parallel_AnalyzeMechanicalResponseCriterion_PlusHelmholtz (7 ms)
[ RUN      ] PlatoTestXMLGenerator.MultiScenario_InverseProblem_ConcentratedLoads
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.MultiScenario_InverseProblem_ConcentratedLoads (9 ms)
[ RUN      ] PlatoTestXMLGenerator.CriterionEvaluatorMultiScenarios
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.CriterionEvaluatorMultiScenarios (4 ms)
[ RUN      ] PlatoTestXMLGenerator.CriterionEvaluatorMultiScenarios_Parser
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.CriterionEvaluatorMultiScenarios_Parser (5 ms)
[ RUN      ] PlatoTestXMLGenerator.CriterionEvaluatorMultiPhysics_MultiScenarios_Parser
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 2, Material Model: isotropic_linear_thermal
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 2, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 2, Material Model: isotropic_linear_thermal
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 2, Material Model: isotropic_linear_thermal
[       OK ] PlatoTestXMLGenerator.CriterionEvaluatorMultiPhysics_MultiScenarios_Parser (6 ms)
[ RUN      ] PlatoTestXMLGenerator.LinearSolverFactory_Tacho
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.LinearSolverFactory_Tacho (3 ms)
[ RUN      ] PlatoTestXMLGenerator.LinearSolverFactory_ParallelSetup_RequestedTacho_SwitchToTpetra
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.LinearSolverFactory_ParallelSetup_RequestedTacho_SwitchToTpetra (3 ms)
[ RUN      ] PlatoTestXMLGenerator.LinearSolverFactory_Tpetra
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.LinearSolverFactory_Tpetra (3 ms)
[ RUN      ] PlatoTestXMLGenerator.LinearSolverFactory_AmgX
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.LinearSolverFactory_AmgX (3 ms)
[ RUN      ] PlatoTestXMLGenerator.LinearSolverTpetra_Parser
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.LinearSolverTpetra_Parser (4 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseLinearSolverOptions
[       OK ] PlatoTestXMLGenerator.ParseLinearSolverOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_HeatSources
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_HeatSources (3 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_HeatSources_2
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_HeatSources_2 (3 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_HeatSources_Parse
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_HeatSources_Parse (4 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_BodyLoads
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_BodyLoads (3 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_TwoBodyLoadsDefineButOneLoadUsedInScenario
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_TwoBodyLoadsDefineButOneLoadUsedInScenario (3 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_BodyLoads_Parse
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_BodyLoads_Parse (4 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_InverseProblem
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_InverseProblem (3 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SrainEnergyMisfit_Parser
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SrainEnergyMisfit_Parser (4 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SrainEnergyMisfit_Parser_2
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SrainEnergyMisfit_Parser_2 (4 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_Compliance_InverseInactive_Parser
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_Compliance_InverseInactive_Parser (4 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_StateMisfitCriterion_Define
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_StateMisfitCriterion_Define (3 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_StateMisfitCriterion_Parser
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_StateMisfitCriterion_Parser (4 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateThermal
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateThermal (4 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateMechanical
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateMechanical (4 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateMechanical_ConcentratedLoads
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateMechanical_ConcentratedLoads (3 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateMechanical_ConcentratedLoads_InputDeck
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateMechanical_ConcentratedLoads_InputDeck (4 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "penalty_exponent" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Parameter "minimum_ersatz_material_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Using default value of "500.0" for parameter "hyperbolic_projection_sharpness" because it was not set. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Using default value of "0.0" for parameter "hyperbolic_projection_threshold" because it was not set. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Parameter "penalty_exponent" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
INFO: Parameter "minimum_ersatz_material_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
INFO: Using default value of "500.0" for parameter "hyperbolic_projection_sharpness" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
INFO: Using default value of "0.0" for parameter "hyperbolic_projection_threshold" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical (5 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical_2
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "penalty_exponent" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Parameter "minimum_ersatz_material_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Using default value of "500.0" for parameter "hyperbolic_projection_sharpness" because it was not set. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Using default value of "0.0" for parameter "hyperbolic_projection_threshold" because it was not set. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Parameter "penalty_exponent" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
INFO: Parameter "minimum_ersatz_material_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
INFO: Using default value of "500.0" for parameter "hyperbolic_projection_sharpness" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
INFO: Using default value of "0.0" for parameter "hyperbolic_projection_threshold" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical_2 (6 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical_3
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "penalty_exponent" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Parameter "minimum_ersatz_material_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Parameter "penalty_exponent" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
INFO: Parameter "minimum_ersatz_material_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
INFO: Using default value of "500.0" for parameter "hyperbolic_projection_sharpness" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
INFO: Using default value of "0.0" for parameter "hyperbolic_projection_threshold" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_kirchhoff
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical_3 (6 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearThermoMechanical
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "penalty_exponent" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "minimum_ersatz_material_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "penalty_exponent" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "minimum_ersatz_material_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Using default value of "500.0" for parameter "hyperbolic_projection_sharpness" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Using default value of "0.0" for parameter "hyperbolic_projection_threshold" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearThermoMechanical (7 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateLinearThermoMechanical
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_linear_thermoelastic
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_linear_thermoelastic
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_thermoelastic
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_thermoelastic
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateLinearThermoMechanical (5 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "out_of_plane_thickness" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: copper, Material Model: isotropic_electrical
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical (2 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectroThermal
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "out_of_plane_thickness" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: copper, Material Model: isotropic_electrothermal
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: copper, Material Model: isotropic_electrothermal
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: copper, Material Model: isotropic_electrothermal
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectroThermal (11 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical_CurrentSources
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "electrical_resistance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: silver, Material Model: isotropic_electrical
INFO: Parameter "electrical_resistance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: silicon, Material Model: isotropic_electrical
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical_CurrentSources (5 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical_CurrentSources_Plus_PowerDensityCriteria
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "electrical_resistance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: silver, Material Model: isotropic_electrical
INFO: Parameter "electrical_resistance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: silicon, Material Model: isotropic_electrical
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical_CurrentSources_Plus_PowerDensityCriteria (5 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical_CurrentSources_2PhasePowerDensityCriteria
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical_CurrentSources_2PhasePowerDensityCriteria (5 ms)
[ RUN      ] PlatoTestXMLGenerator.ReadMetaData_NewtonRaphsonBlock
[       OK ] PlatoTestXMLGenerator.ReadMetaData_NewtonRaphsonBlock (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AnalyzeNewtonRaphsonParamList
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "penalty_exponent" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "minimum_ersatz_material_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Using default value of "500.0" for parameter "hyperbolic_projection_sharpness" because it was not set. Context: Material ID: steel, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Using default value of "0.0" for parameter "hyperbolic_projection_threshold" because it was not set. Context: Material ID: steel, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "penalty_exponent" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Parameter "minimum_ersatz_material_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Using default value of "500.0" for parameter "hyperbolic_projection_sharpness" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
INFO: Using default value of "0.0" for parameter "hyperbolic_projection_threshold" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_thermal_hyperelastic_kirchhoff
[       OK ] PlatoTestXMLGenerator.AnalyzeNewtonRaphsonParamList (7 ms)
[ RUN      ] PlatoTestXMLGenerator.AnalyzeMechanicalResponseCriterion
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.AnalyzeMechanicalResponseCriterion (4 ms)
[ RUN      ] PlatoTestXMLGenerator.AnalyzeThermalResponseCriterion
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_thermal
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_thermal
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_thermal
[       OK ] PlatoTestXMLGenerator.AnalyzeThermalResponseCriterion (4 ms)
[ RUN      ] PlatoTestXMLGenerator.AnalyzeElectricalResponseCriterion
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "electrical_resistance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_electrical
INFO: Parameter "out_of_plane_thickness" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_electrical
[       OK ] PlatoTestXMLGenerator.AnalyzeElectricalResponseCriterion (4 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_ThermoMechanicalSurfaceResponse
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_linear_thermoelastic
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_linear_thermoelastic
INFO: Parameter "emissivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_thermoelastic
INFO: Parameter "stefan_boltzmann_constant" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_thermoelastic
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_ThermoMechanicalSurfaceResponse (6 ms)
[ RUN      ] PlatoTestXMLGenerator.AnalyzeStateResponseCriterion_DofError
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AnalyzeStateResponseCriterion_DofError (3 ms)
[ RUN      ] PlatoTestXMLGenerator.isDefaultHyperbolicProjectionNeeded_OptionOne
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "filter_heaviside_max" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.25" for parameter "filter_heaviside_update" because it was not set. Context: Optimization Parameters
INFO: Using default value of "10" for parameter "filter_projection_update_interval" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "filter_projection_start_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "filter_use_additive_continuation" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.isDefaultHyperbolicProjectionNeeded_OptionOne (3 ms)
[ RUN      ] PlatoTestXMLGenerator.isDefaultHyperbolicProjectionNeeded_OptionTwo
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.isDefaultHyperbolicProjectionNeeded_OptionTwo (2 ms)
[ RUN      ] PlatoTestXMLGenerator.isDefaultUpdateProblemOperationNeeded
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.isDefaultUpdateProblemOperationNeeded (2 ms)
[ RUN      ] PlatoTestXMLGenerator.DefaultUpdateProblemOperationsAdded
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_heaviside_min" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "use_continuation" because it was not set. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Using default value of "500.0" for parameter "hyperbolic_projection_sharpness" because it was not set. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Using default value of "0.0" for parameter "hyperbolic_projection_threshold" because it was not set. Context: Material ID: steel, Material Model: isotropic_hyperelastic_neohookean
INFO: Using default value of "false" for parameter "use_continuation" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_neohookean
INFO: Using default value of "500.0" for parameter "hyperbolic_projection_sharpness" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_neohookean
INFO: Using default value of "0.0" for parameter "hyperbolic_projection_threshold" because it was not set. Context: Material ID: aluminum, Material Model: isotropic_hyperelastic_neohookean
[       OK ] PlatoTestXMLGenerator.DefaultUpdateProblemOperationsAdded (6 ms)
[ RUN      ] PlatoTestXMLGenerator.Partial_ParseStrengthConstraintMassMinOptions
[       OK ] PlatoTestXMLGenerator.Partial_ParseStrengthConstraintMassMinOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.Partial_ParseStrengthConstraintMassMinOptions_DomainAwareLimits
[       OK ] PlatoTestXMLGenerator.Partial_ParseStrengthConstraintMassMinOptions_DomainAwareLimits (0 ms)
[ RUN      ] PlatoTestXMLGenerator.Full_ParseStrengthConstraintMassMinOptions_DomainAwareLimits
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.Full_ParseStrengthConstraintMassMinOptions_DomainAwareLimits (5 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteDakotaInputFile_ERROR
[       OK ] PlatoTestXMLGenerator.WriteDakotaInputFile_ERROR (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteDakotaInputFile_OneVar_MDPS
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WriteDakotaInputFile_OneVar_MDPS (1 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteDakotaInputFile_MDPS
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WriteDakotaInputFile_MDPS (1 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteDakotaInputFile_DOE
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WriteDakotaInputFile_DOE (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteDakotaInputFile_SBGO
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "100" for parameter "max_iterations" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WriteDakotaInputFile_SBGO (2 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertMogaInputs
[       OK ] PlatoTestXMLGenerator.InsertMogaInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertMultiDimParamStudyInputs
[       OK ] PlatoTestXMLGenerator.InsertMultiDimParamStudyInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertInputsMMA
[       OK ] PlatoTestXMLGenerator.InsertInputsMMA (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertLevelsetBasedShapeOptimizationInputs
[       OK ] PlatoTestXMLGenerator.InsertLevelsetBasedShapeOptimizationInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertKelleySachsTrustRegionInputs
[       OK ] PlatoTestXMLGenerator.InsertKelleySachsTrustRegionInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertProjectionFilterInputs
[       OK ] PlatoTestXMLGenerator.InsertProjectionFilterInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertSymmetryFilterInputs
[       OK ] PlatoTestXMLGenerator.InsertSymmetryFilterInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertPlatoFilterInputs
[       OK ] PlatoTestXMLGenerator.InsertPlatoFilterInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertFixedBlocksInputs
[       OK ] PlatoTestXMLGenerator.InsertFixedBlocksInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertPruneAndRefineInputs
[       OK ] PlatoTestXMLGenerator.InsertPruneAndRefineInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertOptimalityCriteriaInputs
[       OK ] PlatoTestXMLGenerator.InsertOptimalityCriteriaInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertRestartInputs
[       OK ] PlatoTestXMLGenerator.InsertRestartInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertDerivativeCheckerInputs
[       OK ] PlatoTestXMLGenerator.InsertDerivativeCheckerInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertGeneralOptimizationInputs
[       OK ] PlatoTestXMLGenerator.InsertGeneralOptimizationInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertShapeOptimizationInputs
[       OK ] PlatoTestXMLGenerator.InsertShapeOptimizationInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.InsertTopologyOptimizationInputs
[       OK ] PlatoTestXMLGenerator.InsertTopologyOptimizationInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDefinesFileToInterfaceFile
[       OK ] PlatoTestXMLGenerator.AppendDefinesFileToInterfaceFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendPerformersToInterfaceFile_SingleObjective
[       OK ] PlatoTestXMLGenerator.AppendPerformersToInterfaceFile_SingleObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendSharedDataToInterfaceFile_SingleObjective
[       OK ] PlatoTestXMLGenerator.AppendSharedDataToInterfaceFile_SingleObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendSharedDataToInterfaceFile_MultiObjective
[       OK ] PlatoTestXMLGenerator.AppendSharedDataToInterfaceFile_MultiObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeMeshesStageToInterfaceFile_MultiPhysicsPerformers
[       OK ] PlatoTestXMLGenerator.AppendInitializeMeshesStageToInterfaceFile_MultiPhysicsPerformers (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeCriteriaStagesToInterfaceFile_SingleObjective
[       OK ] PlatoTestXMLGenerator.AppendComputeCriteriaStagesToInterfaceFile_SingleObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeCriteriaStagesToInterfaceFile_MultiObjective
[       OK ] PlatoTestXMLGenerator.AppendComputeCriteriaStagesToInterfaceFile_MultiObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDakotaDriverOptionsToInterfaceFile_SingleObjective
[       OK ] PlatoTestXMLGenerator.AppendDakotaDriverOptionsToInterfaceFile_SingleObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDakotaDriverOptionsToInterfaceFile_MultiObjective
[       OK ] PlatoTestXMLGenerator.AppendDakotaDriverOptionsToInterfaceFile_MultiObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDakotaDriverOptionsToInterfaceFile_SingleObjectiveSingleConstraint
[       OK ] PlatoTestXMLGenerator.AppendDakotaDriverOptionsToInterfaceFile_SingleObjectiveSingleConstraint (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateGeometryOnChangeToPlatoMainOperationsFile
[       OK ] PlatoTestXMLGenerator.AppendUpdateGeometryOnChangeToPlatoMainOperationsFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendReinitializeToPlatoMainOperationsFile
[       OK ] PlatoTestXMLGenerator.AppendReinitializeToPlatoMainOperationsFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeCriterionValueToPlatoMainOperationsFile
[       OK ] PlatoTestXMLGenerator.AppendComputeCriterionValueToPlatoMainOperationsFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendConcurrentEvaluationsToDefinesFile
[       OK ] PlatoTestXMLGenerator.AppendConcurrentEvaluationsToDefinesFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMPIRunLinesToLaunchScript_PAPerformer
[       OK ] PlatoTestXMLGenerator.AppendMPIRunLinesToLaunchScript_PAPerformer (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFileForDakotaDriver_MultiObjective
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFileForDakotaDriver_MultiObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteOnlyFirstOfMultiPlatoAnalyzeServiceOperationsXmlFilesForDakotaDriver_MultiObjective
[       OK ] PlatoTestXMLGenerator.WriteOnlyFirstOfMultiPlatoAnalyzeServiceOperationsXmlFilesForDakotaDriver_MultiObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFileForDakotaDriver_SingleObjectiveSingleConstraint
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFileForDakotaDriver_SingleObjectiveSingleConstraint (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteOnlyFirstOfMultiPlatoAnalyzeServiceOperationsXmlFilesForDakotaDriver_SingleObjectiveMultiConstraint
[       OK ] PlatoTestXMLGenerator.WriteOnlyFirstOfMultiPlatoAnalyzeServiceOperationsXmlFilesForDakotaDriver_SingleObjectiveMultiConstraint (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckThatDirectoryExists
[       OK ] PlatoTestXMLGenerator.CheckThatDirectoryExists (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFilesForDakotaDriver
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFilesForDakotaDriver (11 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoServicesInputXmlFilesForDakotaDriver
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WritePlatoServicesInputXmlFilesForDakotaDriver (8 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckDakotaWorkflow_ErrorEmpty
INFO: Parameter "dakota_workflow" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.CheckDakotaWorkflow_ErrorEmpty (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckDakotaWorkflow_ErrorNotSupported
INFO: Parameter "dakota_workflow" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.CheckDakotaWorkflow_ErrorNotSupported (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckDakotaWorkflow_MDPS
[       OK ] PlatoTestXMLGenerator.CheckDakotaWorkflow_MDPS (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckDakotaWorkflow_SBGO
[       OK ] PlatoTestXMLGenerator.CheckDakotaWorkflow_SBGO (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendTitleToDakotaDriverInputFile_MDPS
[       OK ] PlatoTestXMLGenerator.AppendTitleToDakotaDriverInputFile_MDPS (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendTitleToDakotaDriverInputFile_SBGO
[       OK ] PlatoTestXMLGenerator.AppendTitleToDakotaDriverInputFile_SBGO (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendEnvironmentToDakotaDriverInputFile_MDPS
[       OK ] PlatoTestXMLGenerator.AppendEnvironmentToDakotaDriverInputFile_MDPS (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendEnvironmentToDakotaDriverInputFile_SBGO
[       OK ] PlatoTestXMLGenerator.AppendEnvironmentToDakotaDriverInputFile_SBGO (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMethodsToDakotaDriverInputFile_MDPS
[       OK ] PlatoTestXMLGenerator.AppendMethodsToDakotaDriverInputFile_MDPS (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMethodsToDakotaDriverInputFile_SBGO
[       OK ] PlatoTestXMLGenerator.AppendMethodsToDakotaDriverInputFile_SBGO (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendModelsToDakotaDriverInputFile_SBGO
INFO: Parameter "sbgo_surrogate_output_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendModelsToDakotaDriverInputFile_SBGO (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendModelsToDakotaDriverInputFile_SBGO_OutputSurrogate
[       OK ] PlatoTestXMLGenerator.AppendModelsToDakotaDriverInputFile_SBGO_OutputSurrogate (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFile_ErrorNumberDesignVariablesDontMatchCsm
[       OK ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFile_ErrorNumberDesignVariablesDontMatchCsm (1 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFile
[       OK ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFile (1 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFileFromDescriptors
INFO: Parameter "csm_file" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFileFromDescriptors (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInterfaceToDakotaDriverInputFile_MDPS
[       OK ] PlatoTestXMLGenerator.AppendInterfaceToDakotaDriverInputFile_MDPS (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInterfaceToDakotaDriverInputFile_SBGO
[       OK ] PlatoTestXMLGenerator.AppendInterfaceToDakotaDriverInputFile_SBGO (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendResponsesToDakotaDriverInputFile_MDPS
[       OK ] PlatoTestXMLGenerator.AppendResponsesToDakotaDriverInputFile_MDPS (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendResponsesToDakotaDriverInputFile_SBGO_MultiObjective
[       OK ] PlatoTestXMLGenerator.AppendResponsesToDakotaDriverInputFile_SBGO_MultiObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.Test
[       OK ] PlatoTestXMLGenerator.Test (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteDefineXmlFile_Loads
[       OK ] PlatoTestXMLGenerator.WriteDefineXmlFile_Loads (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PrepareProbabilitiesForDefineXmlFile
[       OK ] PlatoTestXMLGenerator.PrepareProbabilitiesForDefineXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PrepareRandomTractionsForDefineXmlFile_AllRandomLoads_1LoadPerLoadCase_3Dim
[       OK ] PlatoTestXMLGenerator.PrepareRandomTractionsForDefineXmlFile_AllRandomLoads_1LoadPerLoadCase_3Dim (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PrepareRandomTractionsForDefineXmlFile_AllRandomLoads_2LoadPerLoadCase_3Dim
[       OK ] PlatoTestXMLGenerator.PrepareRandomTractionsForDefineXmlFile_AllRandomLoads_2LoadPerLoadCase_3Dim (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PrepareRandomTractionsForDefineXmlFile_2RandomLoadsAnd1DeterministicLoadPerLoadCase_3Dim
[       OK ] PlatoTestXMLGenerator.PrepareRandomTractionsForDefineXmlFile_2RandomLoadsAnd1DeterministicLoadPerLoadCase_3Dim (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PrepareRandomTractionsForDefineXmlFile_AllRandomLoads_2LoadPerLoadCase_2Dim
[       OK ] PlatoTestXMLGenerator.PrepareRandomTractionsForDefineXmlFile_AllRandomLoads_2LoadPerLoadCase_2Dim (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PrepareRandomTractionsForDefineXmlFile_2RandomLoadsAnd1DeterministicLoadPerLoadCase_2Dim
[       OK ] PlatoTestXMLGenerator.PrepareRandomTractionsForDefineXmlFile_2RandomLoadsAnd1DeterministicLoadPerLoadCase_2Dim (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendProbabilitiesToDefineXmlFile
[       OK ] PlatoTestXMLGenerator.AppendProbabilitiesToDefineXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMaterialPropertiesToDefineXmlFile
[       OK ] PlatoTestXMLGenerator.AppendMaterialPropertiesToDefineXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ReturnMaterialPropertiesTagsForDefineXmlFile
[       OK ] PlatoTestXMLGenerator.ReturnMaterialPropertiesTagsForDefineXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ReturnRandomTractionsTags
[       OK ] PlatoTestXMLGenerator.ReturnRandomTractionsTags (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendRandomTractionsToDefineXmlFile
[       OK ] PlatoTestXMLGenerator.AppendRandomTractionsToDefineXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PrepareRandomMaterialPropertiesForDefineXmlFile
[       OK ] PlatoTestXMLGenerator.PrepareRandomMaterialPropertiesForDefineXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendBasicAttributesToDefineXmlFile_ErrorZeroNumSamples
[       OK ] PlatoTestXMLGenerator.AppendBasicAttributesToDefineXmlFile_ErrorZeroNumSamples (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendBasicAttributesToDefineXmlFile_ErrorZeroPerformers
[       OK ] PlatoTestXMLGenerator.AppendBasicAttributesToDefineXmlFile_ErrorZeroPerformers (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendBasicAttributesToDefineXmlFile
[       OK ] PlatoTestXMLGenerator.AppendBasicAttributesToDefineXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendWriteOutputPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendWriteOutputPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeQoiStatisticsOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeQoiStatisticsOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoMainOperationsXmlFile
INFO: Parameter "filter_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_power" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initialize_method" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initial_density_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WritePlatoMainOperationsXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveGradientStage
[       OK ] PlatoTestXMLGenerator.AppendObjectiveGradientStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveGradientStage_shape_multi_performer
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendObjectiveGradientStage_shape_multi_performer (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveValueStage
[       OK ] PlatoTestXMLGenerator.AppendObjectiveValueStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveValueStage_MultiObjective
[       OK ] PlatoTestXMLGenerator.AppendObjectiveValueStage_MultiObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveValueOperation_non_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendObjectiveValueOperation_non_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveValueOperation_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendObjectiveValueOperation_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendAggregateObjectiveValueOperation_non_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendAggregateObjectiveValueOperation_non_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendAggregateObjectiveValueOperation_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendAggregateObjectiveValueOperation_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendAggregateObjectiveGradientOperation_non_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendAggregateObjectiveGradientOperation_non_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendAggregateObjectiveGradientOperation_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendAggregateObjectiveGradientOperation_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendCacheStateStage
[       OK ] PlatoTestXMLGenerator.AppendCacheStateStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendCacheStateStage_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendCacheStateStage_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateProblemStage
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendUpdateProblemStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendSharedData
INFO: Parameter "filter_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendSharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendTopologySharedData_ErrorEmptyService
[       OK ] PlatoTestXMLGenerator.AppendTopologySharedData_ErrorEmptyService (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendTopologySharedData
[       OK ] PlatoTestXMLGenerator.AppendTopologySharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNormalizationSharedData_non_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendNormalizationSharedData_non_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNormalizationSharedData_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendNormalizationSharedData_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendPhysicsPerformers_EmptyService
[       OK ] PlatoTestXMLGenerator.AppendPhysicsPerformers_EmptyService (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendPhysicsPerformers
[       OK ] PlatoTestXMLGenerator.AppendPhysicsPerformers (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendPhysicsPerformersWithHelmholtz
[       OK ] PlatoTestXMLGenerator.AppendPhysicsPerformersWithHelmholtz (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendTopologySharedDataWithHelmholtz
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendTopologySharedDataWithHelmholtz (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendTopologySharedDataWithHelmholtzAndProjection
[       OK ] PlatoTestXMLGenerator.AppendTopologySharedDataWithHelmholtzAndProjection (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveSharedDataWithHelmholtz
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendObjectiveSharedDataWithHelmholtz (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendConstraintSharedDataWithHelmholtz
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendConstraintSharedDataWithHelmholtz (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendCriteriaSharedDataWithHelmholtz
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendCriteriaSharedDataWithHelmholtz (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendCriteriaSharedDataWithHelmholtzAndProjection
[       OK ] PlatoTestXMLGenerator.AppendCriteriaSharedDataWithHelmholtzAndProjection (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveGradientStageWithHelmholtz
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendObjectiveGradientStageWithHelmholtz (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendConstraintGradientStageWithHelmholtz
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendConstraintGradientStageWithHelmholtz (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveValueStageWithHelmholtz
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendObjectiveValueStageWithHelmholtz (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveValueStageWithHelmholtzAndProjection
[       OK ] PlatoTestXMLGenerator.AppendObjectiveValueStageWithHelmholtzAndProjection (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendConstraintGradientStageWithHelmholtzAndProjection
[       OK ] PlatoTestXMLGenerator.AppendConstraintGradientStageWithHelmholtzAndProjection (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendConstraintOptions
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendConstraintOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMultipleConstraints
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendMultipleConstraints (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TOLSGenerateModelInput
[       OK ] PlatoTestXMLGenerator.TOLSGenerateModelInput (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TOLSGenerateModelOutput
[       OK ] PlatoTestXMLGenerator.TOLSGenerateModelOutput (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TOLSInitialGuessData
[       OK ] PlatoTestXMLGenerator.TOLSInitialGuessData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TOLSInitialGuessStage
[       OK ] PlatoTestXMLGenerator.TOLSInitialGuessStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TOLSUpperBoundSD
[       OK ] PlatoTestXMLGenerator.TOLSUpperBoundSD (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TOLSUpperBoundStage
[       OK ] PlatoTestXMLGenerator.TOLSUpperBoundStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TOLSLowerBoundSD
[       OK ] PlatoTestXMLGenerator.TOLSLowerBoundSD (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TOLSLowerBoundStage
[       OK ] PlatoTestXMLGenerator.TOLSLowerBoundStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TOLSUpdateProblem
/projects/NT_Morph/engine/base/src/input_generator/unittest/XMLGeneratorInterfaceFile_UnitTester.cpp:2395: Skipped


[  SKIPPED ] PlatoTestXMLGenerator.TOLSUpdateProblem (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TOLSObjGradient
[       OK ] PlatoTestXMLGenerator.TOLSObjGradient (0 ms)
[ RUN      ] PlatoTestXMLGenerator.LSTOAppendObjectiveGradientStage
[       OK ] PlatoTestXMLGenerator.LSTOAppendObjectiveGradientStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeGeometryOperation
[       OK ] PlatoTestXMLGenerator.AppendInitializeGeometryOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDefaultQOIToOutputOperation
[       OK ] PlatoTestXMLGenerator.AppendDefaultQOIToOutputOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitialGuessStageForShapeOptimization
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitialGuessStageForShapeOptimization (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendLowerBoundStageForShapeOptimization
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendLowerBoundStageForShapeOptimization (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpperBoundStageForShapeOptimization
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendUpperBoundStageForShapeOptimization (0 ms)
[ RUN      ] PlatoTestXMLGenerator.generateAnalyzeBashScript
[       OK ] PlatoTestXMLGenerator.generateAnalyzeBashScript (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines
[       OK ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines_withPath
[       OK ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines_withPath (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines_noPerformers
[       OK ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines_noPerformers (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendAnalyzeHelmholtzMPIRunLines
[       OK ] PlatoTestXMLGenerator.appendAnalyzeHelmholtzMPIRunLines (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ComputeNumberOfNodesNeeded_invalidDenominator
[       OK ] PlatoTestXMLGenerator.ComputeNumberOfNodesNeeded_invalidDenominator (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ComputeNumberOfNodesNeeded
[       OK ] PlatoTestXMLGenerator.ComputeNumberOfNodesNeeded (0 ms)
[ RUN      ] PlatoTestXMLGenerator.generateBatchScript
[       OK ] PlatoTestXMLGenerator.generateBatchScript (0 ms)
[ RUN      ] PlatoTestXMLGenerator.generateJSRunScript
[       OK ] PlatoTestXMLGenerator.generateJSRunScript (0 ms)
[ RUN      ] PlatoTestXMLGenerator.generateEngineBashScript
[       OK ] PlatoTestXMLGenerator.generateEngineBashScript (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumOptProcs_numProcsNotSpecified
[       OK ] PlatoTestXMLGenerator.getNumOptProcs_numProcsNotSpecified (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumOptProcs_numProcsSpecified
[       OK ] PlatoTestXMLGenerator.getNumOptProcs_numProcsSpecified (0 ms)
[ RUN      ] PlatoTestXMLGenerator.determineMPIEnvAndSeparationStrings
[       OK ] PlatoTestXMLGenerator.determineMPIEnvAndSeparationStrings (0 ms)
[ RUN      ] PlatoTestXMLGenerator.determineMPILaunchStrings_useLaunch
[       OK ] PlatoTestXMLGenerator.determineMPILaunchStrings_useLaunch (0 ms)
[ RUN      ] PlatoTestXMLGenerator.determineMPILaunchStrings_dontUseLaunch
[       OK ] PlatoTestXMLGenerator.determineMPILaunchStrings_dontUseLaunch (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLine
[       OK ] PlatoTestXMLGenerator.appendDecompLine (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_emptyMeshName
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_emptyMeshName (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_invalidNumProcessors
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_invalidNumProcessors (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_emptyInitialGuess
INFO: Parameter "initial_guess_file_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_emptyInitialGuess (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_noNeedToDecompose
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_noNeedToDecompose (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_hasBeenDecomped
INFO: Parameter "initial_guess_file_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_hasBeenDecomped (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_emptyMeshName
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_emptyMeshName (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_noObjectives
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_noObjectives (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_noNeedToDecompose
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_noNeedToDecompose (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_multipleObjectivesSameNumProcs
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_multipleObjectivesSameNumProcs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_hasBeenDecomposed
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_hasBeenDecomposed (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesToMPILaunchScript
INFO: Parameter "initial_guess_file_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.appendDecompLinesToMPILaunchScript (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendEngineMPIRunLines
[       OK ] PlatoTestXMLGenerator.appendEngineMPIRunLines (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumBufferLayers
[       OK ] PlatoTestXMLGenerator.getNumBufferLayers (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumBufferLayers_invalidInput_1
[       OK ] PlatoTestXMLGenerator.getNumBufferLayers_invalidInput_1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumBufferLayers_invalidInput_2
[       OK ] PlatoTestXMLGenerator.getNumBufferLayers_invalidInput_2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumBufferLayers_invalidInput_3
[       OK ] PlatoTestXMLGenerator.getNumBufferLayers_invalidInput_3 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getPruneString
[       OK ] PlatoTestXMLGenerator.getPruneString (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendConcatenateMeshFileLines
[       OK ] PlatoTestXMLGenerator.appendConcatenateMeshFileLines (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendConcatenateMeshFileLines_runMeshNameNotSet
[       OK ] PlatoTestXMLGenerator.appendConcatenateMeshFileLines_runMeshNameNotSet (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getExtensionString
[       OK ] PlatoTestXMLGenerator.getExtensionString (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfRefines_invalidInput_1
[       OK ] PlatoTestXMLGenerator.getNumberOfRefines_invalidInput_1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfRefines_invalidInput_2
[       OK ] PlatoTestXMLGenerator.getNumberOfRefines_invalidInput_2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfRefines_invalidInput_3
[       OK ] PlatoTestXMLGenerator.getNumberOfRefines_invalidInput_3 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfRefines_1
[       OK ] PlatoTestXMLGenerator.getNumberOfRefines_1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfRefines_2
[       OK ] PlatoTestXMLGenerator.getNumberOfRefines_2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getMaxNumberOfObjectiveProcs
[       OK ] PlatoTestXMLGenerator.getMaxNumberOfObjectiveProcs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_1
[       OK ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_2
[       OK ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_3
[       OK ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_3 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_invalidInput_1
[       OK ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_invalidInput_1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_invalidInput_2
[       OK ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_invalidInput_2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_invalidInput_3
[       OK ] PlatoTestXMLGenerator.getNumberOfPruneAndRefineProcs_invalidInput_3 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendPruneAndRefineCommand_1
[       OK ] PlatoTestXMLGenerator.appendPruneAndRefineCommand_1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendPruneThresholdCommand
[       OK ] PlatoTestXMLGenerator.appendPruneThresholdCommand (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendPruneAndRefineCommand_invalidInput
[       OK ] PlatoTestXMLGenerator.appendPruneAndRefineCommand_invalidInput (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_1
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_2
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_3
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_3 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_4
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_4 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_missingMeshName
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_missingMeshName (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendPruneAndRefineLinesToMPIRunLaunchScript
[       OK ] PlatoTestXMLGenerator.appendPruneAndRefineLinesToMPIRunLaunchScript (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendPruneAndRefineThresholdLinesToMPIRunLaunchScript
[       OK ] PlatoTestXMLGenerator.appendPruneAndRefineThresholdLinesToMPIRunLaunchScript (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CriterionSharpnessControl
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.CriterionSharpnessControl (7 ms)
[ RUN      ] PlatoTestXMLGenerator.CriterionGlobalOverhangAngleControl
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.CriterionGlobalOverhangAngleControl (5 ms)
[ RUN      ] PlatoTestXMLGenerator.CriterionLocalOverhangAngleControl
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.CriterionLocalOverhangAngleControl (4 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckFixedBlocksData_Case1
[       OK ] PlatoTestXMLGenerator.CheckFixedBlocksData_Case1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckFixedBlocksData_Case2
[       OK ] PlatoTestXMLGenerator.CheckFixedBlocksData_Case2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckFixedBlocksData_Case3
[       OK ] PlatoTestXMLGenerator.CheckFixedBlocksData_Case3 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckFixedBlocksData_Case4
[       OK ] PlatoTestXMLGenerator.CheckFixedBlocksData_Case4 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseObjective_ErrorNoType
[       OK ] PlatoTestXMLGenerator.ParseObjective_ErrorNoType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseObjective_ErrorNoCriteria
[       OK ] PlatoTestXMLGenerator.ParseObjective_ErrorNoCriteria (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseObjective_ErrorNoServices
[       OK ] PlatoTestXMLGenerator.ParseObjective_ErrorNoServices (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseObjective_ErrorNoScenarios
[       OK ] PlatoTestXMLGenerator.ParseObjective_ErrorNoScenarios (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseObjective_ErrorMultipleCriteriaInSingleCriterionObjective
[       OK ] PlatoTestXMLGenerator.ParseObjective_ErrorMultipleCriteriaInSingleCriterionObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseObjective_ErrorWeightsForSingleCriterion
[       OK ] PlatoTestXMLGenerator.ParseObjective_ErrorWeightsForSingleCriterion (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseObjective_DefaultWeights
[       OK ] PlatoTestXMLGenerator.ParseObjective_DefaultWeights (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseObjective_InvalidObjectiveType
[       OK ] PlatoTestXMLGenerator.ParseObjective_InvalidObjectiveType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseObjective_SingleCriterion
[       OK ] PlatoTestXMLGenerator.ParseObjective_SingleCriterion (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseObjective_WeightedSum
[       OK ] PlatoTestXMLGenerator.ParseObjective_WeightedSum (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_ErrorNoCriteriaID
[       OK ] PlatoTestXMLGenerator.ParseCriteria_ErrorNoCriteriaID (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_ErrorDuplicateIDs
[       OK ] PlatoTestXMLGenerator.ParseCriteria_ErrorDuplicateIDs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_InvalidCriterionType
[       OK ] PlatoTestXMLGenerator.ParseCriteria_InvalidCriterionType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_NoCriterionType
[       OK ] PlatoTestXMLGenerator.ParseCriteria_NoCriterionType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_Compliance
[       OK ] PlatoTestXMLGenerator.ParseCriteria_Compliance (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_Volume
[       OK ] PlatoTestXMLGenerator.ParseCriteria_Volume (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_Displacement
[       OK ] PlatoTestXMLGenerator.ParseCriteria_Displacement (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_Displacement_no_displacement_direction
[       OK ] PlatoTestXMLGenerator.ParseCriteria_Displacement_no_displacement_direction (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_Displacement_no_location_type
[       OK ] PlatoTestXMLGenerator.ParseCriteria_Displacement_no_location_type (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_Displacement_no_location_name
[       OK ] PlatoTestXMLGenerator.ParseCriteria_Displacement_no_location_name (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_StressPNorm
[       OK ] PlatoTestXMLGenerator.ParseCriteria_StressPNorm (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_ErrorInvalidStressPNormMeasure
[       OK ] PlatoTestXMLGenerator.ParseCriteria_ErrorInvalidStressPNormMeasure (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_StressPNormMeasure
[       OK ] PlatoTestXMLGenerator.ParseCriteria_StressPNormMeasure (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_ErrorStressPNormVolumeScalingNoMeasure
[       OK ] PlatoTestXMLGenerator.ParseCriteria_ErrorStressPNormVolumeScalingNoMeasure (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_ErrorStressPNormVolumeScalingNotBool
[       OK ] PlatoTestXMLGenerator.ParseCriteria_ErrorStressPNormVolumeScalingNotBool (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_StressPNormVolumeScaling
[       OK ] PlatoTestXMLGenerator.ParseCriteria_StressPNormVolumeScaling (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_StressPNormMeasureAndVolumeScalingDefaultToEmptyString
[       OK ] PlatoTestXMLGenerator.ParseCriteria_StressPNormMeasureAndVolumeScalingDefaultToEmptyString (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_MassProperties
[       OK ] PlatoTestXMLGenerator.ParseCriteria_MassProperties (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseCriteria_ThreeCriteria
[       OK ] PlatoTestXMLGenerator.ParseCriteria_ThreeCriteria (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseMaterial_ErrorEmptyMaterialBlock
[       OK ] PlatoTestXMLGenerator.ParseMaterial_ErrorEmptyMaterialBlock (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseMaterial_ErrorInvalidMaterialModel
[       OK ] PlatoTestXMLGenerator.ParseMaterial_ErrorInvalidMaterialModel (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseMaterial_ErrorEmptyMaterialProperties
[       OK ] PlatoTestXMLGenerator.ParseMaterial_ErrorEmptyMaterialProperties (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseMaterial_NonUniqueIDs
[       OK ] PlatoTestXMLGenerator.ParseMaterial_NonUniqueIDs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseMaterial_OneMaterial
[       OK ] PlatoTestXMLGenerator.ParseMaterial_OneMaterial (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseConstraint_ErrorEmptyConstraintMetadata
[       OK ] PlatoTestXMLGenerator.ParseConstraint_ErrorEmptyConstraintMetadata (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseConstraint_ErrorEmptyCriterion
[       OK ] PlatoTestXMLGenerator.ParseConstraint_ErrorEmptyCriterion (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseConstraint_ErrorEmptyService
[       OK ] PlatoTestXMLGenerator.ParseConstraint_ErrorEmptyService (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseConstraint_EmptyTarget
[       OK ] PlatoTestXMLGenerator.ParseConstraint_EmptyTarget (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseConstraint_Default
[       OK ] PlatoTestXMLGenerator.ParseConstraint_Default (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_ErrorInvalidPhysics
[       OK ] PlatoTestXMLGenerator.ParseScenario_ErrorInvalidPhysics (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_ErrorInvalidDimensions
[       OK ] PlatoTestXMLGenerator.ParseScenario_ErrorInvalidDimensions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_ErrorNoPhysics
[       OK ] PlatoTestXMLGenerator.ParseScenario_ErrorNoPhysics (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_ErrorNoDimensions
[       OK ] PlatoTestXMLGenerator.ParseScenario_ErrorNoDimensions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_NoLoads

WARNING: Load ids are not defined for scenario with id ('').
[       OK ] PlatoTestXMLGenerator.ParseScenario_NoLoads (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_ErrorNoBoundaryConditions
[       OK ] PlatoTestXMLGenerator.ParseScenario_ErrorNoBoundaryConditions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_ExistingInputDeckNoBoundaryConditions
[       OK ] PlatoTestXMLGenerator.ParseScenario_ExistingInputDeckNoBoundaryConditions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_ExistingInputDeckNoLoads
[       OK ] PlatoTestXMLGenerator.ParseScenario_ExistingInputDeckNoLoads (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_ExistingInputDeckNoDimensions
[       OK ] PlatoTestXMLGenerator.ParseScenario_ExistingInputDeckNoDimensions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_ErrorInvalidScenarioBlockID
[       OK ] PlatoTestXMLGenerator.ParseScenario_ErrorInvalidScenarioBlockID (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario
[       OK ] PlatoTestXMLGenerator.ParseScenario (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_DefaultMainValues
[       OK ] PlatoTestXMLGenerator.ParseScenario_DefaultMainValues (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseScenario_WithAssembly
[       OK ] PlatoTestXMLGenerator.ParseScenario_WithAssembly (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseService_ErrorInvalidCode
[       OK ] PlatoTestXMLGenerator.ParseService_ErrorInvalidCode (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseService_NoCode
[       OK ] PlatoTestXMLGenerator.ParseService_NoCode (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseService_InvalidID
[       OK ] PlatoTestXMLGenerator.ParseService_InvalidID (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseService
[       OK ] PlatoTestXMLGenerator.ParseService (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseService_Defaults
[       OK ] PlatoTestXMLGenerator.ParseService_Defaults (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseOutput_EmptyOutputMetadata
[       OK ] PlatoTestXMLGenerator.ParseOutput_EmptyOutputMetadata (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseOutput_ErrorInvalidQoI
[       OK ] PlatoTestXMLGenerator.ParseOutput_ErrorInvalidQoI (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseOutput_ErrorInvalidRandomQoI
[       OK ] PlatoTestXMLGenerator.ParseOutput_ErrorInvalidRandomQoI (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseOutput_DeterministicOnly
[       OK ] PlatoTestXMLGenerator.ParseOutput_DeterministicOnly (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseOutput_RandomOnly
[       OK ] PlatoTestXMLGenerator.ParseOutput_RandomOnly (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseAssembly_DefaultMainValues
[       OK ] PlatoTestXMLGenerator.ParseAssembly_DefaultMainValues (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseAssembly_ErrorEmptyAssemblyBlock
[       OK ] PlatoTestXMLGenerator.ParseAssembly_ErrorEmptyAssemblyBlock (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseAssembly_ErrorInvalidAssemblyType
[       OK ] PlatoTestXMLGenerator.ParseAssembly_ErrorInvalidAssemblyType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseAssembly_ErrorEmptyAssemblyType
[       OK ] PlatoTestXMLGenerator.ParseAssembly_ErrorEmptyAssemblyType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseAssembly_ErrorEmptyAssemblyChild
[       OK ] PlatoTestXMLGenerator.ParseAssembly_ErrorEmptyAssemblyChild (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseAssembly_ErrorEmptyAssemblyParent
[       OK ] PlatoTestXMLGenerator.ParseAssembly_ErrorEmptyAssemblyParent (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseAssembly_NonUniqueIDs
[       OK ] PlatoTestXMLGenerator.ParseAssembly_NonUniqueIDs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseAssembly_OneAssembly
[       OK ] PlatoTestXMLGenerator.ParseAssembly_OneAssembly (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseAssembly_TwoAssembly
[       OK ] PlatoTestXMLGenerator.ParseAssembly_TwoAssembly (0 ms)
[ RUN      ] PlatoTestXMLGenerator.Split
[       OK ] PlatoTestXMLGenerator.Split (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseRun_ErrorInvalidKeyword
[       OK ] PlatoTestXMLGenerator.ParseRun_ErrorInvalidKeyword (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseRun_ErrorNoType
[       OK ] PlatoTestXMLGenerator.ParseRun_ErrorNoType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseRun_ErrorInvalidType
[       OK ] PlatoTestXMLGenerator.ParseRun_ErrorInvalidType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseRun_ErrorNoCriterionOrCommand
[       OK ] PlatoTestXMLGenerator.ParseRun_ErrorNoCriterionOrCommand (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseRun_criterion
[       OK ] PlatoTestXMLGenerator.ParseRun_criterion (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseRun_command
[       OK ] PlatoTestXMLGenerator.ParseRun_command (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ValidDofsKeys
[       OK ] PlatoTestXMLGenerator.ValidDofsKeys (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ReturnObjectivesComputedByPlatoAnalyze
[       OK ] PlatoTestXMLGenerator.ReturnObjectivesComputedByPlatoAnalyze (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ReturnConstraintsComputedByPlatoAnalyze
[       OK ] PlatoTestXMLGenerator.ReturnConstraintsComputedByPlatoAnalyze (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNaturalBoundaryCondition_ErrorInvalidType
[       OK ] PlatoTestXMLGenerator.AppendNaturalBoundaryCondition_ErrorInvalidType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNaturalBoundaryCondition_Traction
[       OK ] PlatoTestXMLGenerator.AppendNaturalBoundaryCondition_Traction (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNaturalBoundaryCondition_UniformPressure
[       OK ] PlatoTestXMLGenerator.AppendNaturalBoundaryCondition_UniformPressure (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNaturalBoundaryCondition_UniformSurfacePotential
[       OK ] PlatoTestXMLGenerator.AppendNaturalBoundaryCondition_UniformSurfacePotential (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNaturalBoundaryCondition_UniformSurfaceFlux
[       OK ] PlatoTestXMLGenerator.AppendNaturalBoundaryCondition_UniformSurfaceFlux (0 ms)
[ RUN      ] PlatoTestXMLGenerator.LoadTag_ErrorInvalidType
[       OK ] PlatoTestXMLGenerator.LoadTag_ErrorInvalidType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.LoadTag
[       OK ] PlatoTestXMLGenerator.LoadTag (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForMassProperties_All
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForMassProperties_All (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForDisplacementCriterion
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForDisplacementCriterion (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForMassProperties_Subset
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForMassProperties_Subset (0 ms)
[ RUN      ] PlatoTestXMLGenerator.MaterialFunctionInterface_J2Plasticity
[       OK ] PlatoTestXMLGenerator.MaterialFunctionInterface_J2Plasticity (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFile
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationXmlFileForNondeterministicUsecase
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationXmlFileForNondeterministicUsecase (1 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendRandomTractionVectorToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendRandomTractionVectorToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendLoadAndMaterialPropertiesToPlatoAnalyzeConstraintValueOperation
[       OK ] PlatoTestXMLGenerator.AppendLoadAndMaterialPropertiesToPlatoAnalyzeConstraintValueOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMaterialPropertiesToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendMaterialPropertiesToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.MaterialFunctionInterface_ErrorInvalidCategory
[       OK ] PlatoTestXMLGenerator.MaterialFunctionInterface_ErrorInvalidCategory (0 ms)
[ RUN      ] PlatoTestXMLGenerator.MaterialFunctionInterface_Elastic
[       OK ] PlatoTestXMLGenerator.MaterialFunctionInterface_Elastic (0 ms)
[ RUN      ] PlatoTestXMLGenerator.MaterialFunctionInterface_ThermoElastic
[       OK ] PlatoTestXMLGenerator.MaterialFunctionInterface_ThermoElastic (0 ms)
[ RUN      ] PlatoTestXMLGenerator.MaterialFunctionInterface_OrthotropicLinearElastic
[       OK ] PlatoTestXMLGenerator.MaterialFunctionInterface_OrthotropicLinearElastic (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ReturnMaterialPropertyTagsForPlatoAnalyzeOperationXmlFile_ErrorNoSamples
[       OK ] PlatoTestXMLGenerator.ReturnMaterialPropertyTagsForPlatoAnalyzeOperationXmlFile_ErrorNoSamples (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ReturnMaterialPropertyTagsForPlatoAnalyzeOperationXmlFile
[       OK ] PlatoTestXMLGenerator.ReturnMaterialPropertyTagsForPlatoAnalyzeOperationXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFile
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFile_solver_tolerance
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFile_solver_tolerance (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFile_max_iterations
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFile_max_iterations (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFile_print_solver_stats
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFile_print_solver_stats (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFile_print_solver_type
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFile_print_solver_type (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFilePlasticity
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFilePlasticity (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFileThermoplasticity
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFileThermoplasticity (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDeterminsiticQoI_InvalidKey
[       OK ] PlatoTestXMLGenerator.AppendDeterminsiticQoI_InvalidKey (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendVisualizationToPlatoAnalyzeOperation_NoOutputBlock
[       OK ] PlatoTestXMLGenerator.AppendVisualizationToPlatoAnalyzeOperation_NoOutputBlock (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation_DoNotWriteUpdateProblemOperation
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation_DoNotWriteUpdateProblemOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMeshMapToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendMeshMapToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeObjectiveValueToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeObjectiveValueToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeObjectiveValueWithTargetToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeObjectiveValueWithTargetToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeObjectiveGradientToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeObjectiveGradientToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeConstraintValueToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeConstraintValueToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeConstraintGradientToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeConstraintGradientToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeSolutionToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeSolutionToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeRandomConstraintValueToPlatoAnalyzeOperation_EmptyOptimizationType
[       OK ] PlatoTestXMLGenerator.AppendComputeRandomConstraintValueToPlatoAnalyzeOperation_EmptyOptimizationType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeRandomConstraintValueToPlatoAnalyzeOperation_EmptyConstraint
[       OK ] PlatoTestXMLGenerator.AppendComputeRandomConstraintValueToPlatoAnalyzeOperation_EmptyConstraint (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeRandomConstraintValueToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeRandomConstraintValueToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeRandomConstraintGradientToPlatoAnalyzeOperation_EmptyOptimizationType
[       OK ] PlatoTestXMLGenerator.AppendComputeRandomConstraintGradientToPlatoAnalyzeOperation_EmptyOptimizationType (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeRandomConstraintGradientToPlatoAnalyzeOperation_Empty
[       OK ] PlatoTestXMLGenerator.AppendComputeRandomConstraintGradientToPlatoAnalyzeOperation_Empty (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeRandomConstraintGradientToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeRandomConstraintGradientToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeRandomObjectiveValueToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeRandomObjectiveValueToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeRandomObjectiveGradientToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeRandomObjectiveGradientToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.IsPlatoAnalyzePerformer
[       OK ] PlatoTestXMLGenerator.IsPlatoAnalyzePerformer (0 ms)
[ RUN      ] PlatoTestXMLGenerator.IsTopologyOptimizationProblem
[       OK ] PlatoTestXMLGenerator.IsTopologyOptimizationProblem (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationXmlFileForHelmholtzFilter
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationXmlFileForHelmholtzFilter (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendBlockMetadataToPlatoMainInputDeck_EmptyBlockNode
[       OK ] PlatoTestXMLGenerator.AppendBlockMetadataToPlatoMainInputDeck_EmptyBlockNode (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendBlockMetadataToPlatoMainInputDeck_ErrorEmptyBlockID
[       OK ] PlatoTestXMLGenerator.AppendBlockMetadataToPlatoMainInputDeck_ErrorEmptyBlockID (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendBlockMetadataToPlatoMainInputDeck_ErrorEmptyMaterialID
[       OK ] PlatoTestXMLGenerator.AppendBlockMetadataToPlatoMainInputDeck_ErrorEmptyMaterialID (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendBlockMetadataToPlatoMainInputDeck
[       OK ] PlatoTestXMLGenerator.AppendBlockMetadataToPlatoMainInputDeck (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMeshMetadataToPlatoMainInputDeck_ErrorEmptyMeshFile
[       OK ] PlatoTestXMLGenerator.AppendMeshMetadataToPlatoMainInputDeck_ErrorEmptyMeshFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMeshMetadataToPlatoMainInputDeck
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendMeshMetadataToPlatoMainInputDeck (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOutputMetadataToPlatoMainInputDeck
[       OK ] PlatoTestXMLGenerator.AppendOutputMetadataToPlatoMainInputDeck (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoMainInputDeck
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WritePlatoMainInputDeck (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendEnforceBoundsToPlatoMainOperationsFile
[       OK ] PlatoTestXMLGenerator.AppendEnforceBoundsToPlatoMainOperationsFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendQoiStatisticsToOutputOperation
[       OK ] PlatoTestXMLGenerator.AppendQoiStatisticsToOutputOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendAggregateDataToPlatoMainOperation_non_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendAggregateDataToPlatoMainOperation_non_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendAggregateDataToPlatoMainOperation_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendAggregateDataToPlatoMainOperation_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendSetLowerBoundsToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendSetLowerBoundsToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendSetUpperBoundsToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendSetUpperBoundsToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFixedBlocksIdentificationNumbersToOperation_NoFixedBlocks
[       OK ] PlatoTestXMLGenerator.AppendFixedBlocksIdentificationNumbersToOperation_NoFixedBlocks (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFixedBlocksIdentificationNumbersToOperation
[       OK ] PlatoTestXMLGenerator.AppendFixedBlocksIdentificationNumbersToOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFixedSidesetsIdentificationNumbersToOperation_NoFixedSidesets
[       OK ] PlatoTestXMLGenerator.AppendFixedSidesetsIdentificationNumbersToOperation_NoFixedSidesets (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFixedSidesetsIdentificationNumbersToOperation
[       OK ] PlatoTestXMLGenerator.AppendFixedSidesetsIdentificationNumbersToOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFixedNodesetsIdentificationNumbersToOperation_NoFixedNodesets
[       OK ] PlatoTestXMLGenerator.AppendFixedNodesetsIdentificationNumbersToOperation_NoFixedNodesets (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFixedNodesetsIdentificationNumbersToOperation
[       OK ] PlatoTestXMLGenerator.AppendFixedNodesetsIdentificationNumbersToOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeVolumeGradientToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeVolumeGradientToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendComputeVolumeToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendComputeVolumeToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.IsVolumeConstraintDefined_No
[       OK ] PlatoTestXMLGenerator.IsVolumeConstraintDefined_No (0 ms)
[ RUN      ] PlatoTestXMLGenerator.IsVolumeConstraintDefined_ConstraintDefiendButItIsNotVolume
[       OK ] PlatoTestXMLGenerator.IsVolumeConstraintDefined_ConstraintDefiendButItIsNotVolume (0 ms)
[ RUN      ] PlatoTestXMLGenerator.IsVolumeConstraintDefined1_Yes
[       OK ] PlatoTestXMLGenerator.IsVolumeConstraintDefined1_Yes (0 ms)
[ RUN      ] PlatoTestXMLGenerator.IsVolumeConstraintDefined2_Yes
[       OK ] PlatoTestXMLGenerator.IsVolumeConstraintDefined2_Yes (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDesignVolumeToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendDesignVolumeToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.IsVolumeConstraintDefinedAndComputedByPlatomain_UnconstrainedProblem
[       OK ] PlatoTestXMLGenerator.IsVolumeConstraintDefinedAndComputedByPlatomain_UnconstrainedProblem (0 ms)
[ RUN      ] PlatoTestXMLGenerator.IsVolumeConstraintDefinedAndComputedByPlatomain_NoVolumeConstraint
[       OK ] PlatoTestXMLGenerator.IsVolumeConstraintDefinedAndComputedByPlatomain_NoVolumeConstraint (0 ms)
[ RUN      ] PlatoTestXMLGenerator.IsVolumeConstraintDefinedAndComputedByPlatomain_VolumeDefinedButPerformerNotPlatoMain
[       OK ] PlatoTestXMLGenerator.IsVolumeConstraintDefinedAndComputedByPlatomain_VolumeDefinedButPerformerNotPlatoMain (0 ms)
[ RUN      ] PlatoTestXMLGenerator.IsVolumeConstraintDefinedAndComputedByPlatomain_Yes
[       OK ] PlatoTestXMLGenerator.IsVolumeConstraintDefinedAndComputedByPlatomain_Yes (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeFieldToPlatoMainOperation_ReadFileKey
INFO: Parameter "restart_iteration" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeFieldToPlatoMainOperation_ReadFileKey (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeFieldToPlatoMainOperation_DensityKey
INFO: Parameter "initialize_method" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initial_density_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeFieldToPlatoMainOperation_DensityKey (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeFieldOperation_LevelSetKey
INFO: Parameter "initialize_method" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "levelset_material_box_min" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeFieldOperation_LevelSetKey (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeFieldOperation_DensityKey
INFO: Parameter "initialize_method" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initial_density_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeFieldOperation_DensityKey (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetOperation_InvalidKey
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetOperation_InvalidKey (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetOperation_PrimitivesKey
INFO: Parameter "levelset_material_box_min" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetOperation_PrimitivesKey (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetOperation_SwissCheeseKey
INFO: Parameter "levelset_sphere_radius" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "levelset_sphere_packing_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "levelset_sphere_radius" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "levelset_sphere_packing_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetOperation_SwissCheeseKey (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetSwissCheeseOperation_ErrorEmptyFileName
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetSwissCheeseOperation_ErrorEmptyFileName (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetSwissCheeseOperation_NoSphereRadiusAndPackagingAndNodeSetDefinition
INFO: Parameter "levelset_sphere_radius" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "levelset_sphere_packing_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "levelset_sphere_radius" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "levelset_sphere_packing_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetSwissCheeseOperation_NoSphereRadiusAndPackagingAndNodeSetDefinition (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetSwissCheeseOperation_NoSpherePackagingAndNodeSetDefinition
INFO: Parameter "levelset_sphere_packing_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetSwissCheeseOperation_NoSpherePackagingAndNodeSetDefinition (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetSwissCheeseOperation_NoNodeSetDefinition
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetSwissCheeseOperation_NoNodeSetDefinition (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetSwissCheeseOperation
INFO: Parameter "levelset_sphere_radius" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "levelset_sphere_packing_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "levelset_sphere_radius" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "levelset_sphere_packing_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetSwissCheeseOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetPrimitivesOperation_ErrorEmptyFileName
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetPrimitivesOperation_ErrorEmptyFileName (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetPrimitivesOperation_NoMaterialBoxOption
INFO: Parameter "levelset_material_box_min" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetPrimitivesOperation_NoMaterialBoxOption (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeLevelsetPrimitivesOperation
[       OK ] PlatoTestXMLGenerator.AppendInitializeLevelsetPrimitivesOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendLevelsetMaterialBox_DoNotDefine
INFO: Parameter "levelset_material_box_min" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendLevelsetMaterialBox_DoNotDefine (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendLevelsetMaterialBox
[       OK ] PlatoTestXMLGenerator.AppendLevelsetMaterialBox (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeFieldFromFileOperation_ErrorEmptyFileName
INFO: Parameter "initial_guess_file_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeFieldFromFileOperation_ErrorEmptyFileName (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeFieldFromFileOperation1
INFO: Parameter "restart_iteration" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendInitializeFieldFromFileOperation1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeFieldFromFileOperation2
[       OK ] PlatoTestXMLGenerator.AppendInitializeFieldFromFileOperation2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeDensityFieldOperation
[       OK ] PlatoTestXMLGenerator.AppendInitializeDensityFieldOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeUniformDensityByRegionFieldOperation
[       OK ] PlatoTestXMLGenerator.AppendInitializeUniformDensityByRegionFieldOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterGradientToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendFilterGradientToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterControlToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendFilterControlToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendStochasticQoiToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendStochasticQoiToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendStochasticCriterionValueOperation
[       OK ] PlatoTestXMLGenerator.AppendStochasticCriterionValueOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendStochasticCriterionGradientOperation
[       OK ] PlatoTestXMLGenerator.AppendStochasticCriterionGradientOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendStochasticObjectiveGradientToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendStochasticObjectiveGradientToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendStochasticObjectiveValueToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendStochasticObjectiveValueToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOutputToPlatoMainOperation_THROW
[       OK ] PlatoTestXMLGenerator.AppendOutputToPlatoMainOperation_THROW (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOutputToPlatoMainOperation
INFO: Parameter "write_restart_file" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "isosurface_output_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "max_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "output_method" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendOutputToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendSurfaceExtractionToOutputOperation
INFO: Parameter "output_method" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendSurfaceExtractionToOutputOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDefaultQoiToOutputOperation
[       OK ] PlatoTestXMLGenerator.AppendDefaultQoiToOutputOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendChildrenToOutputOperation
INFO: Parameter "write_restart_file" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "isosurface_output_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "max_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendChildrenToOutputOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNonDeterministicQoiInputsToOutputOperation
[       OK ] PlatoTestXMLGenerator.AppendNonDeterministicQoiInputsToOutputOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterOptionsToPlatoMainOperation
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_power" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_projection_start_iteration" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_projection_update_interval" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_use_additive_continuation" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_min" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_update" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_max" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_power" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendFilterOptionsToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterOptionsToOperationOneParameter
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_power" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendFilterOptionsToOperationOneParameter (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterOptionsToOperationAllParameters
[       OK ] PlatoTestXMLGenerator.AppendFilterOptionsToOperationAllParameters (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteStochasticPlatoMainOperationsXmlFile
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_power" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "write_restart_file" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "isosurface_output_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "max_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "output_method" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initialize_method" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initial_density_value" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WriteStochasticPlatoMainOperationsXmlFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterOptionsWithProjectionToPlatoMainOperation
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_power" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_projection_start_iteration" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_projection_update_interval" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_use_additive_continuation" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_min" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_update" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_max" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendFilterOptionsWithProjectionToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterOptionsWithProjectionToPlatoMainOperationDefaultFilter
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_power" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendFilterOptionsWithProjectionToPlatoMainOperationDefaultFilter (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterOptionsWithProjectionToPlatoMainOperationHelmholtzFilter
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendFilterOptionsWithProjectionToPlatoMainOperationHelmholtzFilter (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterOptionsWithProjectionToPlatoMainOperationHelmholtzFilterWithProjection
INFO: Parameter "filter_projection_start_iteration" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_projection_update_interval" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_use_additive_continuation" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_min" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_update" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_max" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendFilterOptionsWithProjectionToPlatoMainOperationHelmholtzFilterWithProjection (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterGradientToPlatoMainOperationForProjection
[       OK ] PlatoTestXMLGenerator.AppendFilterGradientToPlatoMainOperationForProjection (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterControlToPlatoMainOperationForProjection
[       OK ] PlatoTestXMLGenerator.AppendFilterControlToPlatoMainOperationForProjection (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendWaitForFileToPlatoMainOperation
[       OK ] PlatoTestXMLGenerator.AppendWaitForFileToPlatoMainOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteCubitJournalFileTet10Conversion
[       OK ] PlatoTestXMLGenerator.WriteCubitJournalFileTet10Conversion (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox_ErrorTooManyBlocks
[       OK ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox_ErrorTooManyBlocks (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox_ErrorTooFewBlocks
[       OK ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox_ErrorTooFewBlocks (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox
[       OK ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_Values
[       OK ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_Values (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_LowerBounds
[       OK ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_LowerBounds (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_UpperBounds
[       OK ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_UpperBounds (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ReadMetaData_PruneBlock_Defaults
tPair.first: allow_nonmanifold
tPair.first: id
tPair.first: initial_guess_field_name
tPair.first: initial_guess_mesh
tPair.first: mesh_to_be_pruned
tPair.first: name
tPair.first: number_buffer_layers
tPair.first: number_of_refines
tPair.first: prune_path
tPair.first: prune_threshold
tPair.first: pruned_mesh
tPair.first: spatial_dimensions
[       OK ] PlatoTestXMLGenerator.ReadMetaData_PruneBlock_Defaults (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ParseInputDeck_Prune
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "oc" for parameter "optimization_algorithm" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.ParseInputDeck_Prune (1 ms)
[ RUN      ] PlatoTestXMLGenerator.ReadMetaData_WriteVars
tPair.first: id
tPair.first: name
tPair.first: node_ids
tPair.first: variable
[       OK ] PlatoTestXMLGenerator.ReadMetaData_WriteVars (0 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_WriteVars
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_WriteVars (4 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendTrustRegionKelleySachsOptions
INFO: Parameter "max_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_expansion_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_contraction_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_initial_radius_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_max_radius_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "hessian_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_min_trust_region_radius" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "limited_memory_storage" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "norm_gradient_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "stationarity_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_outer_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "control_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_outer_actual_reduction_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_ratio_low" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_ratio_mid" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_ratio_high" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "max_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendTrustRegionKelleySachsOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ConstraintValueOperation_ErrorInvalidCode
[       OK ] PlatoTestXMLGenerator.ConstraintValueOperation_ErrorInvalidCode (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ConstraintValueOperation_PlatoMain
[       OK ] PlatoTestXMLGenerator.ConstraintValueOperation_PlatoMain (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ConstraintValueOperation_PlatoAnalyze
[       OK ] PlatoTestXMLGenerator.ConstraintValueOperation_PlatoAnalyze (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ConstraintGradientOperation_ErrorInvalidCode
[       OK ] PlatoTestXMLGenerator.ConstraintGradientOperation_ErrorInvalidCode (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ConstraintGradientOperation_PlatoMain
[       OK ] PlatoTestXMLGenerator.ConstraintGradientOperation_PlatoMain (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ConstraintGradientOperation_PlatoAnalyze
[       OK ] PlatoTestXMLGenerator.ConstraintGradientOperation_PlatoAnalyze (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SetKeyValue
[       OK ] PlatoTestXMLGenerator.SetKeyValue (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SetValueKeywordToIgnoreIfEmpty
[       OK ] PlatoTestXMLGenerator.SetValueKeywordToIgnoreIfEmpty (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TransformKeyTokens
[       OK ] PlatoTestXMLGenerator.TransformKeyTokens (0 ms)
[ RUN      ] PlatoTestXMLGenerator.TransformValueTokens
[       OK ] PlatoTestXMLGenerator.TransformValueTokens (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendChilds
[       OK ] PlatoTestXMLGenerator.AppendChilds (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendAttributes
[       OK ] PlatoTestXMLGenerator.AppendAttributes (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendQoiStatisticsSharedData
[       OK ] PlatoTestXMLGenerator.AppendQoiStatisticsSharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNondeterministicSharedData
[       OK ] PlatoTestXMLGenerator.AppendNondeterministicSharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNondeterministicCriterionSharedData_ErrorEmptyObjectiveList
[       OK ] PlatoTestXMLGenerator.AppendNondeterministicCriterionSharedData_ErrorEmptyObjectiveList (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNondeterministicCriterionSharedData
[       OK ] PlatoTestXMLGenerator.AppendNondeterministicCriterionSharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendLowerBoundsSharedData
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendLowerBoundsSharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpperBoundsSharedData
[       OK ] PlatoTestXMLGenerator.AppendUpperBoundsSharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDesignVolumeSaredData
[       OK ] PlatoTestXMLGenerator.AppendDesignVolumeSaredData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveSharedData
INFO: Parameter "filter_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendObjectiveSharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendConstraintSharedData
INFO: Parameter "filter_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendConstraintSharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendControlSharedData
[       OK ] PlatoTestXMLGenerator.AppendControlSharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendTopologySharedDataForNondeterministicUseCase_ErrorEmptyObjectiveList
[       OK ] PlatoTestXMLGenerator.AppendTopologySharedDataForNondeterministicUseCase_ErrorEmptyObjectiveList (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendTopologySharedDataForNondeterministicUseCase
[       OK ] PlatoTestXMLGenerator.AppendTopologySharedDataForNondeterministicUseCase (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendPlatoMainPerformer
[       OK ] PlatoTestXMLGenerator.AppendPlatoMainPerformer (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendPhysicsPerformersForNondeterministicUsecase_ErrorEmptyObjectiveList
[       OK ] PlatoTestXMLGenerator.AppendPhysicsPerformersForNondeterministicUsecase_ErrorEmptyObjectiveList (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendPhysicsPerformersForNondeterministicUsecase
[       OK ] PlatoTestXMLGenerator.AppendPhysicsPerformersForNondeterministicUsecase (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterControlOperation
[       OK ] PlatoTestXMLGenerator.AppendFilterControlOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterCriterionGradientSamplesOperation
[       OK ] PlatoTestXMLGenerator.AppendFilterCriterionGradientSamplesOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendFilterCriterionGradientOperation
[       OK ] PlatoTestXMLGenerator.AppendFilterCriterionGradientOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitialGuessStage
[       OK ] PlatoTestXMLGenerator.AppendInitialGuessStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNondeterministicOperation
[       OK ] PlatoTestXMLGenerator.AppendNondeterministicOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendCacheStateStageForNondeterministicUsecase_EmptyStage
[       OK ] PlatoTestXMLGenerator.AppendCacheStateStageForNondeterministicUsecase_EmptyStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendCacheStateStageForNondeterministicUsecase
[       OK ] PlatoTestXMLGenerator.AppendCacheStateStageForNondeterministicUsecase (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateProblemStageForNondeterministicUsecase_EmptyStage
[       OK ] PlatoTestXMLGenerator.AppendUpdateProblemStageForNondeterministicUsecase_EmptyStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateProblemStageForNondeterministicUsecase
[       OK ] PlatoTestXMLGenerator.AppendUpdateProblemStageForNondeterministicUsecase (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendLowerBoundStage
[       OK ] PlatoTestXMLGenerator.AppendLowerBoundStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendLowerBoundStage_TypeNotEqualToplogy
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendLowerBoundStage_TypeNotEqualToplogy (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpperBoundStage
[       OK ] PlatoTestXMLGenerator.AppendUpperBoundStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpperBoundStage_TypeNotEqualToplogy
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendUpperBoundStage_TypeNotEqualToplogy (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDesignVolumeStage
[       OK ] PlatoTestXMLGenerator.AppendDesignVolumeStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendConstraintValueStage
[       OK ] PlatoTestXMLGenerator.AppendConstraintValueStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendConstraintGradientStage
[       OK ] PlatoTestXMLGenerator.AppendConstraintGradientStage (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNondeterministicParameters
[       OK ] PlatoTestXMLGenerator.AppendNondeterministicParameters (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendSampleObjectiveValueOperation
[       OK ] PlatoTestXMLGenerator.AppendSampleObjectiveValueOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendEvaluateNondeterministicCriterionValueOperation
[       OK ] PlatoTestXMLGenerator.AppendEvaluateNondeterministicCriterionValueOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveValueStageForNondeterministicUsecase
[       OK ] PlatoTestXMLGenerator.AppendObjectiveValueStageForNondeterministicUsecase (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendSampleObjectiveGradientOperation
[       OK ] PlatoTestXMLGenerator.AppendSampleObjectiveGradientOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendEvaluateNondeterministicCriterionGradientOperation
[       OK ] PlatoTestXMLGenerator.AppendEvaluateNondeterministicCriterionGradientOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveGradientStageForNondeterministicUsecase
[       OK ] PlatoTestXMLGenerator.AppendObjectiveGradientStageForNondeterministicUsecase (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOC_Options
INFO: Parameter "control_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "objective_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "norm_gradient_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "update_problem_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOC_Options (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmMMA_Options
INFO: Parameter "mma_asymptote_expansion" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_asymptote_contraction" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_max_sub_problem_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "control_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "objective_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_output_subproblem_diagnostics" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_sub_problem_initial_penalty" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_sub_problem_penalty_multiplier" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_sub_problem_feasibility_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "update_problem_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_use_ipopt_sub_problem_solver" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "update_problem_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmMMA_Options (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOptions_ErrorOptimizerNotSupported
[       OK ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOptions_ErrorOptimizerNotSupported (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOptionsKSBC
INFO: Parameter "max_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_max_trust_region_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_initial_radius_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_max_radius_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "hessian_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_min_trust_region_radius" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "limited_memory_storage" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "norm_gradient_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "stationarity_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_outer_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "control_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_outer_actual_reduction_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "update_problem_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_ratio_low" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_ratio_mid" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_ratio_high" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "max_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOptionsKSBC (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOptionsMMA
INFO: Parameter "mma_asymptote_expansion" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_asymptote_contraction" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_max_sub_problem_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "control_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "objective_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_output_subproblem_diagnostics" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_sub_problem_initial_penalty" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_sub_problem_penalty_multiplier" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_sub_problem_feasibility_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "update_problem_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_use_ipopt_sub_problem_solver" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOptionsMMA (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOptionsOC
INFO: Parameter "control_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "objective_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "norm_gradient_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "update_problem_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOptionsOC (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOption_ErrorOptimizerNotSupported
[       OK ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOption_ErrorOptimizerNotSupported (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOption
INFO: Parameter "mma_move_limit" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_asymptote_expansion" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_asymptote_contraction" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_max_sub_problem_iterations" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "control_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "objective_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_output_subproblem_diagnostics" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_sub_problem_initial_penalty" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_sub_problem_penalty_multiplier" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_sub_problem_feasibility_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "update_problem_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mma_use_ipopt_sub_problem_solver" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendOptimizationAlgorithmOption (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationOutputOptions
[       OK ] PlatoTestXMLGenerator.AppendOptimizationOutputOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationCacheStateOptions
[       OK ] PlatoTestXMLGenerator.AppendOptimizationCacheStateOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationUpdateProblemOptions
[       OK ] PlatoTestXMLGenerator.AppendOptimizationUpdateProblemOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationVariablesOptions
[       OK ] PlatoTestXMLGenerator.AppendOptimizationVariablesOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationObjectiveOptions
[       OK ] PlatoTestXMLGenerator.AppendOptimizationObjectiveOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationConstraintOptionsThrow
[       OK ] PlatoTestXMLGenerator.AppendOptimizationConstraintOptionsThrow (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationConstraintOptions
[       OK ] PlatoTestXMLGenerator.AppendOptimizationConstraintOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendOptimizationBoundConstraintsOptions
[       OK ] PlatoTestXMLGenerator.AppendOptimizationBoundConstraintsOptions (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteInterfaceXmlFile_ErrorEmptyObjective
INFO: Parameter "verbose" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WriteInterfaceXmlFile_ErrorEmptyObjective (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteInterfaceXmlFile_ErrorMultipleObjectives
INFO: Parameter "verbose" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WriteInterfaceXmlFile_ErrorMultipleObjectives (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckRandomLoadIdentificationNumbers
[       OK ] PlatoTestXMLGenerator.CheckRandomLoadIdentificationNumbers (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckOutputMaterialSetType_Error
[       OK ] PlatoTestXMLGenerator.CheckOutputMaterialSetType_Error (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckOutputLoadSetType_Error
[       OK ] PlatoTestXMLGenerator.CheckOutputLoadSetType_Error (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckOutputLoadSetSize_Error
[       OK ] PlatoTestXMLGenerator.CheckOutputLoadSetSize_Error (0 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckOutputLoadSetApplicationName_Error
[       OK ] PlatoTestXMLGenerator.CheckOutputLoadSetApplicationName_Error (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PostprocessMaterialOutputs_ErrorEmptyRandomMaterialCases
[       OK ] PlatoTestXMLGenerator.PostprocessMaterialOutputs_ErrorEmptyRandomMaterialCases (0 ms)
[ RUN      ] PlatoTestXMLGenerator.BuildMaterialSet_ErrorEmptyMaterialList
[       OK ] PlatoTestXMLGenerator.BuildMaterialSet_ErrorEmptyMaterialList (0 ms)
[ RUN      ] PlatoTestXMLGenerator.BuildMaterialSet
[       OK ] PlatoTestXMLGenerator.BuildMaterialSet (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PostprocessMaterialOutputs
[       OK ] PlatoTestXMLGenerator.PostprocessMaterialOutputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.RandomMetaData_Set_ErrorUndefinedLoadCaseID
[       OK ] PlatoTestXMLGenerator.RandomMetaData_Set_ErrorUndefinedLoadCaseID (0 ms)
[ RUN      ] PlatoTestXMLGenerator.RandomMetaData_Append_ErrorUndefinedBlockID
[       OK ] PlatoTestXMLGenerator.RandomMetaData_Append_ErrorUndefinedBlockID (0 ms)
[ RUN      ] PlatoTestXMLGenerator.RandomMetaData_Append_ErrorUndefinedMaterialID
[       OK ] PlatoTestXMLGenerator.RandomMetaData_Append_ErrorUndefinedMaterialID (0 ms)
[ RUN      ] PlatoTestXMLGenerator.RandomMetaData_Append_ErrorUndefinedCategory
[       OK ] PlatoTestXMLGenerator.RandomMetaData_Append_ErrorUndefinedCategory (0 ms)
[ RUN      ] PlatoTestXMLGenerator.RandomMetaData_Append_ErrorUndefinedProperties
[       OK ] PlatoTestXMLGenerator.RandomMetaData_Append_ErrorUndefinedProperties (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SetBlockIdentificationNumber_Error1
[       OK ] PlatoTestXMLGenerator.SetBlockIdentificationNumber_Error1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SetBlockIdentificationNumber_Error2
[       OK ] PlatoTestXMLGenerator.SetBlockIdentificationNumber_Error2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SetBlockIdentificationNumber_Error3
[       OK ] PlatoTestXMLGenerator.SetBlockIdentificationNumber_Error3 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SetBlockIdentificationNumber1
[       OK ] PlatoTestXMLGenerator.SetBlockIdentificationNumber1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SetBlockIdentificationNumber2
[       OK ] PlatoTestXMLGenerator.SetBlockIdentificationNumber2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.BuildBlockIDtoMaterialIDmap_Error1
[       OK ] PlatoTestXMLGenerator.BuildBlockIDtoMaterialIDmap_Error1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.BuildBlockIDtoMaterialIDmap_Error2
[       OK ] PlatoTestXMLGenerator.BuildBlockIDtoMaterialIDmap_Error2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.BuildBlockIDtoMaterialIDmap
[       OK ] PlatoTestXMLGenerator.BuildBlockIDtoMaterialIDmap (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessNondeterministicMaterialInputs_Error1
[       OK ] PlatoTestXMLGenerator.PreprocessNondeterministicMaterialInputs_Error1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessNondeterministicMaterialInputs_Error2
[       OK ] PlatoTestXMLGenerator.PreprocessNondeterministicMaterialInputs_Error2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessNondeterministicMaterialInputs
[       OK ] PlatoTestXMLGenerator.PreprocessNondeterministicMaterialInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendRandomMaterial_Error
[       OK ] PlatoTestXMLGenerator.AppendRandomMaterial_Error (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendRandomMaterial_DeterministicMaterialCase
[       OK ] PlatoTestXMLGenerator.AppendRandomMaterial_DeterministicMaterialCase (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendRandomMaterial_RandomMaterialCase
[       OK ] PlatoTestXMLGenerator.AppendRandomMaterial_RandomMaterialCase (0 ms)
[ RUN      ] PlatoTestXMLGenerator.BuildMaterialIdToRandomMaterialMap_Error
[       OK ] PlatoTestXMLGenerator.BuildMaterialIdToRandomMaterialMap_Error (0 ms)
[ RUN      ] PlatoTestXMLGenerator.BuildMaterialIdToRandomMaterialMap
[       OK ] PlatoTestXMLGenerator.BuildMaterialIdToRandomMaterialMap (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SplitUncertaintiesIntoCategories_Error1
[       OK ] PlatoTestXMLGenerator.SplitUncertaintiesIntoCategories_Error1 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SplitUncertaintiesIntoCategories_Error2
[       OK ] PlatoTestXMLGenerator.SplitUncertaintiesIntoCategories_Error2 (0 ms)
[ RUN      ] PlatoTestXMLGenerator.SplitUncertaintiesIntoCategories
[       OK ] PlatoTestXMLGenerator.SplitUncertaintiesIntoCategories (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessNondeterministicLoadInputs_Error
[       OK ] PlatoTestXMLGenerator.PreprocessNondeterministicLoadInputs_Error (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessNondeterministicLoadInputs
[       OK ] PlatoTestXMLGenerator.PreprocessNondeterministicLoadInputs (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Error
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Error (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Loads
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Loads (0 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Materials
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Materials (1 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Materials_1RandomAnd1Deterministic
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Materials_1RandomAnd1Deterministic (1 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_MaterialsPlusLoad
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_MaterialsPlusLoad (1 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_MaterialsPlusLoad_1RandomAnd1Deterministic
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_MaterialsPlusLoad_1RandomAnd1Deterministic (1 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Loads_1RandomAnd1Deterministic
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Loads_1RandomAnd1Deterministic (1 ms)
[ RUN      ] PlatoTestXMLGenerator.XMLGXTKInputFile
[       OK ] PlatoTestXMLGenerator.XMLGXTKInputFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.XMLGXTKOperations
INFO: Parameter "method" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.XMLGXTKOperations (0 ms)
[----------] 612 tests from PlatoTestXMLGenerator (556 ms total)

[----------] Global test environment tear-down
[==========] 635 tests from 2 test suites ran. (556 ms total)
[  PASSED  ] 634 tests.
[  SKIPPED ] 1 test, listed below:
[  SKIPPED ] PlatoTestXMLGenerator.TOLSUpdateProblem
<end of output>
Test time =   0.65 sec
----------------------------------------------------------
Test Passed.
"PlatoXMLGenerator_UnitTester" end time: Jan 09 03:33 MST
"PlatoXMLGenerator_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

3/5 Testing: Plato_Operations_UnitTester
3/5 Test: Plato_Operations_UnitTester
Command: "/projects/NT_Morph/engine/build/base/src/operations/unittest/Plato_Operations_UnitTester"
Directory: /projects/NT_Morph/engine/build/base/src/operations/unittest
"Plato_Operations_UnitTester" start time: Jan 09 03:33 MST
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
Current working directory: /projects/NT_Morph/engine/build/base/src/operations/unittest
[       OK ] LocalOperation.SystemCallOperation_CallSerialGemma_Delete (2 ms)
[ RUN      ] LocalOperation.SystemCallOperation_Constructor
[       OK ] LocalOperation.SystemCallOperation_Constructor (0 ms)
[ RUN      ] LocalOperation.read_table_1
Token: '#f[Hz]' is not a number. String to double conversion will be skipped.
Token: 'SE[dB]' is not a number. String to double conversion will be skipped.
[       OK ] LocalOperation.read_table_1 (1 ms)
[ RUN      ] LocalOperation.read_table_2
Token: '#f[Hz]' is not a number. String to double conversion will be skipped.
Token: 'SE[dB]' is not a number. String to double conversion will be skipped.
[       OK ] LocalOperation.read_table_2 (1 ms)
[ RUN      ] LocalOperation.parse_tokens
[       OK ] LocalOperation.parse_tokens (0 ms)
[ RUN      ] LocalOperation.compute
[       OK ] LocalOperation.compute (0 ms)
[ RUN      ] LocalOperation.HarvestDataFromFile
Token: '#f[Hz]' is not a number. String to double conversion will be skipped.
Token: 'SE[dB]' is not a number. String to double conversion will be skipped.
[       OK ] LocalOperation.HarvestDataFromFile (1 ms)
[----------] 13 tests from LocalOperation (8 ms total)

[----------] 1 test from EnforceBounds
[ RUN      ] EnforceBounds.applyBounds
[       OK ] EnforceBounds.applyBounds (0 ms)
[----------] 1 test from EnforceBounds (0 ms total)

[----------] Global test environment tear-down
[==========] 14 tests from 2 test suites ran. (8 ms total)
[  PASSED  ] 14 tests.
<end of output>
Test time =   0.28 sec
----------------------------------------------------------
Test Passed.
"Plato_Operations_UnitTester" end time: Jan 09 03:33 MST
"Plato_Operations_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

4/5 Testing: PlatoSu2ToExodus_UnitTester
4/5 Test: PlatoSu2ToExodus_UnitTester
Command: "/projects/NT_Morph/engine/build/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester"
Directory: /projects/NT_Morph/engine/build/base/src/Su2ToExodus/unittest
"PlatoSu2ToExodus_UnitTester" start time: Jan 09 03:33 MST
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
[       OK ] PlatoTestSu2ToExodus.readSu2FileFromStream (0 ms)
[----------] 9 tests from PlatoTestSu2ToExodus (0 ms total)

[----------] Global test environment tear-down
[==========] 9 tests from 1 test suite ran. (0 ms total)
[  PASSED  ] 9 tests.
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"PlatoSu2ToExodus_UnitTester" end time: Jan 09 03:33 MST
"PlatoSu2ToExodus_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

Unable to find executable: /projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
5/5 Testing: PlatoMainUnitTester
5/5 Test: PlatoMainUnitTester
Command: ""
Directory: /projects/NT_Morph/engine/build/apps/services/unittest
"PlatoMainUnitTester" start time: 
Output:
----------------------------------------------------------
<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"PlatoMainUnitTester" end time: Jan 09 03:33 MST
"PlatoMainUnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Jan 09 03:33 MST

large =   0.00 sec*proc

small =   1.26 sec*proc

