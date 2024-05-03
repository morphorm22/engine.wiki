Start testing: May 03 03:22 MDT
----------------------------------------------------------
1/64 Testing: runPlatoXMLGeneratorUnitTester
1/64 Test: runPlatoXMLGeneratorUnitTester
Command: "/projects/NT_Morph/morphormtests/build/enginetests/unittests/PlatoXMLGenerator_UnitTester"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/unittests
"runPlatoXMLGeneratorUnitTester" start time: May 03 03:22 MDT
Output:
----------------------------------------------------------
[==========] Running 642 tests from 2 test suites.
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

[----------] 619 tests from PlatoTestXMLGenerator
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
[       OK ] PlatoTestXMLGenerator.parseProcedureDakotaVectorEntries (5 ms)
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
[       OK ] PlatoTestXMLGenerator.parseProcedure (33 ms)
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
[       OK ] PlatoTestXMLGenerator.SROM_SolveSromProblem_ReadSampleProbPairsFromFile (3 ms)
[ RUN      ] PlatoTestXMLGenerator.uncertainty_analyzeNewWorkflow
[       OK ] PlatoTestXMLGenerator.uncertainty_analyzeNewWorkflow (25 ms)
[ RUN      ] PlatoTestXMLGenerator.uncertainty_analyzeNewWorkflow_randomPlusDeterministic
[       OK ] PlatoTestXMLGenerator.uncertainty_analyzeNewWorkflow_randomPlusDeterministic (154 ms)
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
INFO: Using default value of "1" for parameter "shape_procedure_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.ShapeOptimization_num_shape_design_varibles_good_1 (4 ms)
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
INFO: Using default value of "1" for parameter "shape_procedure_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.ShapeOptimization_num_shape_design_varibles_good_2 (11 ms)
[ RUN      ] PlatoTestXMLGenerator.Clean_XML_Files
[       OK ] PlatoTestXMLGenerator.Clean_XML_Files (2 ms)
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
[       OK ] PlatoTestXMLGenerator.PreprocessNondeterministicLoadInputs_Error (2 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessNondeterministicLoadInputs
[       OK ] PlatoTestXMLGenerator.PreprocessNondeterministicLoadInputs (3 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Error
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Error (3 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Loads
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Loads (3 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Materials
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Materials (2 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Materials_1RandomAnd1Deterministic
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Materials_1RandomAnd1Deterministic (3 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_MaterialsPlusLoad
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_MaterialsPlusLoad (2 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_MaterialsPlusLoad_1RandomAnd1Deterministic
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_MaterialsPlusLoad_1RandomAnd1Deterministic (2 ms)
[ RUN      ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Loads_1RandomAnd1Deterministic
[       OK ] PlatoTestXMLGenerator.PreprocessSromProblemInputs_Loads_1RandomAnd1Deterministic (1 ms)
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
[       OK ] PlatoTestXMLGenerator.ParseInputDeck_Prune (3 ms)
[ RUN      ] PlatoTestXMLGenerator.ComputeNumberOfNodesNeeded_invalidDenominator
[       OK ] PlatoTestXMLGenerator.ComputeNumberOfNodesNeeded_invalidDenominator (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ComputeNumberOfNodesNeeded
[       OK ] PlatoTestXMLGenerator.ComputeNumberOfNodesNeeded (0 ms)
[ RUN      ] PlatoTestXMLGenerator.generateBatchScript
[       OK ] PlatoTestXMLGenerator.generateBatchScript (2 ms)
[ RUN      ] PlatoTestXMLGenerator.generateJSRunScript
[       OK ] PlatoTestXMLGenerator.generateJSRunScript (2 ms)
[ RUN      ] PlatoTestXMLGenerator.generateEngineBashScript
[       OK ] PlatoTestXMLGenerator.generateEngineBashScript (2 ms)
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
[       OK ] PlatoTestXMLGenerator.appendDecompLine (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_emptyMeshName
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_emptyMeshName (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_invalidNumProcessors
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_invalidNumProcessors (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_emptyInitialGuess
INFO: Parameter "initial_guess_file_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_emptyInitialGuess (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_noNeedToDecompose
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_noNeedToDecompose (1 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_hasBeenDecomped
INFO: Parameter "initial_guess_file_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForOptimizer_hasBeenDecomped (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_emptyMeshName
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_emptyMeshName (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_noObjectives
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_noObjectives (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_noNeedToDecompose
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_noNeedToDecompose (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_multipleObjectivesSameNumProcs
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_multipleObjectivesSameNumProcs (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_hasBeenDecomposed
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPerformers_hasBeenDecomposed (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesToMPILaunchScript
INFO: Parameter "initial_guess_file_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.appendDecompLinesToMPILaunchScript (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendEngineMPIRunLines
[       OK ] PlatoTestXMLGenerator.appendEngineMPIRunLines (2 ms)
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
[       OK ] PlatoTestXMLGenerator.appendConcatenateMeshFileLines (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendConcatenateMeshFileLines_runMeshNameNotSet
[       OK ] PlatoTestXMLGenerator.appendConcatenateMeshFileLines_runMeshNameNotSet (2 ms)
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
[       OK ] PlatoTestXMLGenerator.appendPruneAndRefineCommand_1 (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendPruneThresholdCommand
[       OK ] PlatoTestXMLGenerator.appendPruneThresholdCommand (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendPruneAndRefineCommand_invalidInput
[       OK ] PlatoTestXMLGenerator.appendPruneAndRefineCommand_invalidInput (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_1
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_1 (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_2
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_2 (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_3
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_3 (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_4
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_4 (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_missingMeshName
[       OK ] PlatoTestXMLGenerator.appendDecompLinesForPruneAndRefine_missingMeshName (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendPruneAndRefineLinesToMPIRunLaunchScript
[       OK ] PlatoTestXMLGenerator.appendPruneAndRefineLinesToMPIRunLaunchScript (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendPruneAndRefineThresholdLinesToMPIRunLaunchScript
[       OK ] PlatoTestXMLGenerator.appendPruneAndRefineThresholdLinesToMPIRunLaunchScript (2 ms)
[ RUN      ] PlatoTestXMLGenerator.Test
[       OK ] PlatoTestXMLGenerator.Test (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteDefineXmlFile_Loads
[       OK ] PlatoTestXMLGenerator.WriteDefineXmlFile_Loads (2 ms)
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
[ RUN      ] PlatoTestXMLGenerator.WriteDakotaInputFile_ERROR
[       OK ] PlatoTestXMLGenerator.WriteDakotaInputFile_ERROR (0 ms)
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
[       OK ] PlatoTestXMLGenerator.WriteDakotaInputFile_MDPS (12 ms)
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
[       OK ] PlatoTestXMLGenerator.WriteDakotaInputFile_DOE (10 ms)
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
[       OK ] PlatoTestXMLGenerator.WriteDakotaInputFile_SBGO (9 ms)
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
[       OK ] PlatoTestXMLGenerator.AppendMPIRunLinesToLaunchScript_PAPerformer (8 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFileForDakotaDriver_MultiObjective
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFileForDakotaDriver_MultiObjective (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteOnlyFirstOfMultiPlatoAnalyzeServiceOperationsXmlFilesForDakotaDriver_MultiObjective
[       OK ] PlatoTestXMLGenerator.WriteOnlyFirstOfMultiPlatoAnalyzeServiceOperationsXmlFilesForDakotaDriver_MultiObjective (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFileForDakotaDriver_SingleObjectiveSingleConstraint
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFileForDakotaDriver_SingleObjectiveSingleConstraint (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteOnlyFirstOfMultiPlatoAnalyzeServiceOperationsXmlFilesForDakotaDriver_SingleObjectiveMultiConstraint
[       OK ] PlatoTestXMLGenerator.WriteOnlyFirstOfMultiPlatoAnalyzeServiceOperationsXmlFilesForDakotaDriver_SingleObjectiveMultiConstraint (2 ms)
[ RUN      ] PlatoTestXMLGenerator.CheckThatDirectoryExists
[       OK ] PlatoTestXMLGenerator.CheckThatDirectoryExists (11 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFilesForDakotaDriver
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFilesForDakotaDriver (48 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoServicesInputXmlFilesForDakotaDriver
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.WritePlatoServicesInputXmlFilesForDakotaDriver (36 ms)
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
[       OK ] PlatoTestXMLGenerator.AppendTitleToDakotaDriverInputFile_MDPS (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendTitleToDakotaDriverInputFile_SBGO
[       OK ] PlatoTestXMLGenerator.AppendTitleToDakotaDriverInputFile_SBGO (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendEnvironmentToDakotaDriverInputFile_MDPS
[       OK ] PlatoTestXMLGenerator.AppendEnvironmentToDakotaDriverInputFile_MDPS (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendEnvironmentToDakotaDriverInputFile_SBGO
[       OK ] PlatoTestXMLGenerator.AppendEnvironmentToDakotaDriverInputFile_SBGO (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMethodsToDakotaDriverInputFile_MDPS
[       OK ] PlatoTestXMLGenerator.AppendMethodsToDakotaDriverInputFile_MDPS (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMethodsToDakotaDriverInputFile_SBGO
[       OK ] PlatoTestXMLGenerator.AppendMethodsToDakotaDriverInputFile_SBGO (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendModelsToDakotaDriverInputFile_SBGO
INFO: Parameter "sbgo_surrogate_output_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendModelsToDakotaDriverInputFile_SBGO (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendModelsToDakotaDriverInputFile_SBGO_OutputSurrogate
[       OK ] PlatoTestXMLGenerator.AppendModelsToDakotaDriverInputFile_SBGO_OutputSurrogate (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFile_ErrorNumberDesignVariablesDontMatchCsm
[       OK ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFile_ErrorNumberDesignVariablesDontMatchCsm (5 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFile
[       OK ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFile (5 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFileFromDescriptors
INFO: Parameter "csm_file" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendParametersToDakotaDriverInputFileFromDescriptors (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInterfaceToDakotaDriverInputFile_MDPS
[       OK ] PlatoTestXMLGenerator.AppendInterfaceToDakotaDriverInputFile_MDPS (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInterfaceToDakotaDriverInputFile_SBGO
[       OK ] PlatoTestXMLGenerator.AppendInterfaceToDakotaDriverInputFile_SBGO (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendResponsesToDakotaDriverInputFile_MDPS
[       OK ] PlatoTestXMLGenerator.AppendResponsesToDakotaDriverInputFile_MDPS (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendResponsesToDakotaDriverInputFile_SBGO_MultiObjective
[       OK ] PlatoTestXMLGenerator.AppendResponsesToDakotaDriverInputFile_SBGO_MultiObjective (2 ms)
[ RUN      ] PlatoTestXMLGenerator.generateAnalyzeBashScript
[       OK ] PlatoTestXMLGenerator.generateAnalyzeBashScript (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines
[       OK ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines_withPath
[       OK ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines_withPath (2 ms)
[ RUN      ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines_noPerformers
[       OK ] PlatoTestXMLGenerator.appendAnalyzeMPIRunLines_noPerformers (0 ms)
[ RUN      ] PlatoTestXMLGenerator.appendAnalyzeHelmholtzMPIRunLines
[       OK ] PlatoTestXMLGenerator.appendAnalyzeHelmholtzMPIRunLines (2 ms)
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
[       OK ] PlatoTestXMLGenerator.ParseMaterial_NonUniqueIDs (1 ms)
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
[       OK ] PlatoTestXMLGenerator.WritePlatoMainOperationsXmlFile (2 ms)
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
[ RUN      ] PlatoTestXMLGenerator.AppendQoISharedData_ErrorEmptyService
[       OK ] PlatoTestXMLGenerator.AppendQoISharedData_ErrorEmptyService (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendQoISharedData_EmptySharedData
[       OK ] PlatoTestXMLGenerator.AppendQoISharedData_EmptySharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendQoISharedData_ErrorDidNotMatchOuputServiceID
[       OK ] PlatoTestXMLGenerator.AppendQoISharedData_ErrorDidNotMatchOuputServiceID (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDeterministicQoIToPlatoMainOutput_non_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendDeterministicQoIToPlatoMainOutput_non_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDeterministicQoIToPlatoMainOutput_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendDeterministicQoIToPlatoMainOutput_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNormalizationSharedData_non_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendNormalizationSharedData_non_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendNormalizationSharedData_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendNormalizationSharedData_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendQoISharedData
[       OK ] PlatoTestXMLGenerator.AppendQoISharedData (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendQoISharedData_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendQoISharedData_multi_load_case (0 ms)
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
/projects/NT_Morph/engine/base/src/input_generator/unittest/XMLGeneratorInterfaceFile_UnitTester.cpp:2555: Skipped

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
[       OK ] PlatoTestXMLGenerator.Full_ParseStrengthConstraintMassMinOptions_DomainAwareLimits (10 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendWriteOuputOperation_OutputDataSetFalse
[       OK ] PlatoTestXMLGenerator.AppendWriteOuputOperation_OutputDataSetFalse (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendWriteOuputOperation_OutputDataSetTrueButEmptyOutputList
[       OK ] PlatoTestXMLGenerator.AppendWriteOuputOperation_OutputDataSetTrueButEmptyOutputList (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendWriteOuputOperation_Random
[       OK ] PlatoTestXMLGenerator.AppendWriteOuputOperation_Random (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendWriteOuputOperation_Deterministic
[       OK ] PlatoTestXMLGenerator.AppendWriteOuputOperation_Deterministic (0 ms)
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
[ RUN      ] PlatoTestXMLGenerator.AppendPlatoMainOutputStageDeterministic
[       OK ] PlatoTestXMLGenerator.AppendPlatoMainOutputStageDeterministic (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendPlatoMainOutputStageRandom
[       OK ] PlatoTestXMLGenerator.AppendPlatoMainOutputStageRandom (0 ms)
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
[       OK ] PlatoTestXMLGenerator.WritePlatoMainInputDeck (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendEnforceBoundsToPlatoMainOperationsFile
[       OK ] PlatoTestXMLGenerator.AppendEnforceBoundsToPlatoMainOperationsFile (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDeterministicQoIToOutputOperation_non_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendDeterministicQoIToOutputOperation_non_multi_load_case (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDeterministicQoIToOutputOperation_multi_load_case
[       OK ] PlatoTestXMLGenerator.AppendDeterministicQoIToOutputOperation_multi_load_case (0 ms)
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
[       OK ] PlatoTestXMLGenerator.AppendInitializeUniformDensityByRegionFieldOperation (2 ms)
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
[ RUN      ] PlatoTestXMLGenerator.AppendDeterministicQoiInputsToOutputOperation
[       OK ] PlatoTestXMLGenerator.AppendDeterministicQoiInputsToOutputOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendObjectiveGradientInputToOutputOperation
[       OK ] PlatoTestXMLGenerator.AppendObjectiveGradientInputToOutputOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendConstraintGradientInputToOutputOperation
[       OK ] PlatoTestXMLGenerator.AppendConstraintGradientInputToOutputOperation (0 ms)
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
[       OK ] PlatoTestXMLGenerator.WriteStochasticPlatoMainOperationsXmlFile (2 ms)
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
[       OK ] PlatoTestXMLGenerator.WriteCubitJournalFileTet10Conversion (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox_ErrorTooManyBlocks
[       OK ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox_ErrorTooManyBlocks (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox_ErrorTooFewBlocks
[       OK ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox_ErrorTooFewBlocks (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox
[       OK ] PlatoTestXMLGenerator.WriteCubitJournalFileSubBlockFromBoundingBox (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_Values
[       OK ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_Values (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_LowerBounds
[       OK ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_LowerBounds (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_UpperBounds
[       OK ] PlatoTestXMLGenerator.AppendInitializeValuesToPlatoMainOperationForShapeOptimization_UpperBounds (0 ms)
[ RUN      ] PlatoTestXMLGenerator.ValidDofsKeys
[       OK ] PlatoTestXMLGenerator.ValidDofsKeys (1 ms)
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
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForMassProperties_All (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForDisplacementCriterion
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForDisplacementCriterion (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForMassProperties_Subset
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeInputXmlFileForMassProperties_Subset (2 ms)
[ RUN      ] PlatoTestXMLGenerator.MaterialFunctionInterface_J2Plasticity
[       OK ] PlatoTestXMLGenerator.MaterialFunctionInterface_J2Plasticity (0 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFile
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationsXmlFile (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationXmlFileForNondeterministicUsecase
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationXmlFileForNondeterministicUsecase (5 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendRandomTractionVectorToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendRandomTractionVectorToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendLoadAndMaterialPropertiesToPlatoAnalyzeConstraintValueOperation
[       OK ] PlatoTestXMLGenerator.AppendLoadAndMaterialPropertiesToPlatoAnalyzeConstraintValueOperation (1 ms)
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
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFile (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFile_solver_tolerance
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFile_solver_tolerance (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFile_max_iterations
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFile_max_iterations (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFile_print_solver_stats
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFile_print_solver_stats (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFile_print_solver_type
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFile_print_solver_type (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFilePlasticity
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFilePlasticity (2 ms)
[ RUN      ] PlatoTestXMLGenerator.WriteAmgxInputFileThermoplasticity
[       OK ] PlatoTestXMLGenerator.WriteAmgxInputFileThermoplasticity (2 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendDeterminsiticQoI_InvalidKey
[       OK ] PlatoTestXMLGenerator.AppendDeterminsiticQoI_InvalidKey (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendVisualizationToPlatoAnalyzeOperation_NoOutputBlock
[       OK ] PlatoTestXMLGenerator.AppendVisualizationToPlatoAnalyzeOperation_NoOutputBlock (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation_ErrorEmptyUpdateFrequencyKey
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "update_problem_frequency" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation_ErrorEmptyUpdateFrequencyKey (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation_ErrorShapeOptimization
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation_ErrorShapeOptimization (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation_DoNotWriteUpdateProblemOperation
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation_DoNotWriteUpdateProblemOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation
INFO: Parameter "discretization" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AppendUpdateProblemToPlatoAnalyzeOperation (0 ms)
[ RUN      ] PlatoTestXMLGenerator.AppendMeshMapToPlatoAnalyzeOperation
[       OK ] PlatoTestXMLGenerator.AppendMeshMapToPlatoAnalyzeOperation (2 ms)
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
[       OK ] PlatoTestXMLGenerator.WritePlatoAnalyzeOperationXmlFileForHelmholtzFilter (2 ms)
[ RUN      ] PlatoTestXMLGenerator.XMLGXTKInputFile
[       OK ] PlatoTestXMLGenerator.XMLGXTKInputFile (3 ms)
[ RUN      ] PlatoTestXMLGenerator.XMLGXTKOperations
INFO: Parameter "method" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.XMLGXTKOperations (2 ms)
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
[       OK ] PlatoTestXMLGenerator.MultiScenario_InverseProblem_ConcentratedLoads (28 ms)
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
[       OK ] PlatoTestXMLGenerator.CriterionEvaluatorMultiScenarios (8 ms)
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
[       OK ] PlatoTestXMLGenerator.CriterionEvaluatorMultiScenarios_Parser (9 ms)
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
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 2, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 2, Material Model: isotropic_linear_thermal
[       OK ] PlatoTestXMLGenerator.CriterionEvaluatorMultiPhysics_MultiScenarios_Parser (10 ms)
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
[       OK ] PlatoTestXMLGenerator.LinearSolverFactory_Tacho (6 ms)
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
[       OK ] PlatoTestXMLGenerator.LinearSolverFactory_Tpetra (6 ms)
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
[       OK ] PlatoTestXMLGenerator.LinearSolverFactory_AmgX (5 ms)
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
[       OK ] PlatoTestXMLGenerator.LinearSolverTpetra_Parser (6 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_HeatSources (5 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_HeatSources_2 (11 ms)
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
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_HeatSources_Parse (11 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_BodyLoads (8 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_TwoBodyLoadsDefineButOneLoadUsedInScenario (7 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_BodyLoads_Parse (8 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_InverseProblem (8 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SrainEnergyMisfit_Parser (8 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SrainEnergyMisfit_Parser_2 (8 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_Compliance_InverseInactive_Parser (7 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_StateMisfitCriterion_Define (5 ms)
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
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_StateMisfitCriterion_Parser (7 ms)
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
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateThermal (6 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateMechanical (7 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateMechanical_ConcentratedLoads (5 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateMechanical_ConcentratedLoads_InputDeck (6 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical (7 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical_2
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical_2 (7 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearMechanical_3
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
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
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearThermoMechanical (18 ms)
[ RUN      ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearThermoMechanical_2
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateNonlinearThermoMechanical_2 (12 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateLinearThermoMechanical (9 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical (5 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectroThermal (6 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical_CurrentSources (6 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical_CurrentSources_Plus_PowerDensityCriteria (7 ms)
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
[       OK ] PlatoTestXMLGenerator.GenerateAnalyzeInputDeck_SteadyStateElectrical_CurrentSources_2PhasePowerDensityCriteria (15 ms)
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
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
[       OK ] PlatoTestXMLGenerator.AnalyzeNewtonRaphsonParamList (15 ms)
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
[       OK ] PlatoTestXMLGenerator.AnalyzeMechanicalResponseCriterion (9 ms)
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
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_thermal
[       OK ] PlatoTestXMLGenerator.AnalyzeThermalResponseCriterion (15 ms)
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
[       OK ] PlatoTestXMLGenerator.AnalyzeElectricalResponseCriterion (12 ms)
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
[       OK ] PlatoTestXMLGenerator.AnalyzeStateResponseCriterion_DofError (8 ms)
[----------] 619 tests from PlatoTestXMLGenerator (1040 ms total)

[----------] Global test environment tear-down
[==========] 642 tests from 2 test suites ran. (1041 ms total)
[  PASSED  ] 641 tests.
[  SKIPPED ] 1 test, listed below:
[  SKIPPED ] PlatoTestXMLGenerator.TOLSUpdateProblem
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runPlatoXMLGeneratorUnitTester" end time: May 03 03:22 MDT
"runPlatoXMLGeneratorUnitTester" time elapsed: 00:00:01
----------------------------------------------------------

2/64 Testing: runPlatoMainUnitTester
2/64 Test: runPlatoMainUnitTester
Command: "/projects/NT_Morph/morphormtests/build/enginetests/unittests/PlatoMainUnitTester"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/unittests
"runPlatoMainUnitTester" start time: May 03 03:22 MDT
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
[       OK ] PlatoTest.output_restart_data_multivector (9 ms)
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
[       OK ] PlatoTest.PSO_SolveBCPSO_Rosenbrock (6 ms)
[ RUN      ] PlatoTest.PSO_SolveBCPSO_GoldsteinPrice

NUM ITERATIONS = 235

OBJECTIVE: BEST = 3, MEAN = 3.0008, STDDEV = 0.00245993


****** Optimization stopping due to trust region multiplier tolerance being met. ******


CONTROL[0]: BEST = 4.89683e-09, MEAN = 0.000256772, STDDEV = 0.000977146
CONTROL[1]: BEST = -1, MEAN = -1.00029, STDDEV = 0.000899968
[       OK ] PlatoTest.PSO_SolveBCPSO_GoldsteinPrice (11 ms)
[ RUN      ] PlatoTest.PSO_SolveBCPSO_Himmelblau

NUM ITERATIONS = 170

OBJECTIVE: BEST = 1.90938e-11, MEAN = 0.00349812, STDDEV = 0.0103025


****** Optimization stopping due to global best objective function tolerance being met. ******


CONTROL[0]: BEST = 3, MEAN = 3.00199, STDDEV = 0.00722088
CONTROL[1]: BEST = 2, MEAN = 1.99479, STDDEV = 0.0145946
[       OK ] PlatoTest.PSO_SolveBCPSO_Himmelblau (1 ms)
[ RUN      ] PlatoTest.PSO_SolveBCPSO_Circle

NUM ITERATIONS = 152

OBJECTIVE: BEST = 3.78504e-09, MEAN = 0.000445692, STDDEV = 0.00123547


****** Optimization stopping due to mean objective function tolerance being met. ******


CONTROL[0]: BEST = 0.750061, MEAN = 0.750095, STDDEV = 0.0108191
CONTROL[1]: BEST = 0.599995, MEAN = 0.604313, STDDEV = 0.012977
[       OK ] PlatoTest.PSO_SolveBCPSO_Circle (1 ms)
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
[       OK ] PlatoTest.PSO_SolveBCPSO_Circle_Restart (23 ms)
[ RUN      ] PlatoTest.PSO_SolveBCPSO_Rocket
NUM ITERATIONS = 53
NUM FUNCTION EVALUATIONS = 530
OBJECTIVE: GLOBAL BEST = 6.07787e-09, MEAN = 4.87038e-07, STDDEV = 6.33946e-07


****** Optimization stopping due to standard deviation tolerance being met. ******


CONTROL[0]: BEST = 0.0752962, MEAN = 0.0754451, STDDEV = 0.00126933
CONTROL[1]: BEST = 0.00498871, MEAN = 0.00498831, STDDEV = 5.62329e-05
[       OK ] PlatoTest.PSO_SolveBCPSO_Rocket (13 ms)
[ RUN      ] PlatoTest.PSO_SolveALPSO_RosenbrockObj_RadiusConstr

NUM ITERATIONS = 67

OBJECTIVE: BEST = 1.3343e-06, MEAN = 0.000468306, STDDEV = 0.00128768

CONSTRAINT #0: BEST = -0.0204769, MEAN = -0.00581456, STDDEV = 0.00507206


****** Optimization stopping due to mean objective function tolerance being met. ******


CONTROL[0]: BEST = 0.999182, MEAN = 0.998832, STDDEV = 0.00140759
CONTROL[1]: BEST = 0.998284, MEAN = 0.998256, STDDEV = 0.00134735
[       OK ] PlatoTest.PSO_SolveALPSO_RosenbrockObj_RadiusConstr (9 ms)
[ RUN      ] PlatoTest.PSO_SolveALPSO_HimmelblauObj_ShiftedEllipseConstr

NUM ITERATIONS = 76

OBJECTIVE: BEST = 1.54608e-08, MEAN = 0.000460122, STDDEV = 0.00101871

CONSTRAINT #0: BEST = -0.201026, MEAN = -0.199011, STDDEV = 0.00126585


****** Optimization stopping due to mean objective function tolerance being met. ******


CONTROL[0]: BEST = -3.77929, MEAN = -3.78, STDDEV = 0.00141036
CONTROL[1]: BEST = -3.28318, MEAN = -3.28287, STDDEV = 0.00272672
[       OK ] PlatoTest.PSO_SolveALPSO_HimmelblauObj_ShiftedEllipseConstr (10 ms)
[ RUN      ] PlatoTest.PSO_SolveALPSO_CircleObj_RadiusConstr

NUM ITERATIONS = 36

OBJECTIVE: BEST = 4.45125e-06, MEAN = 0.000482769, STDDEV = 0.00094807

CONSTRAINT #0: BEST = -0.120369, MEAN = -0.0713898, STDDEV = 0.0264548


****** Optimization stopping due to mean objective function tolerance being met. ******


CONTROL[0]: BEST = 0.75211, MEAN = 0.7507, STDDEV = 0.00738217
CONTROL[1]: BEST = 0.600012, MEAN = 0.603995, STDDEV = 0.0149315
[       OK ] PlatoTest.PSO_SolveALPSO_CircleObj_RadiusConstr (1 ms)
[ RUN      ] PlatoTest.PSO_SolveALPSO_CircleObj_RadiusEqConstr

NUM ITERATIONS = 424

OBJECTIVE: BEST = 2.67802, MEAN = 2.6785, STDDEV = 0.000497697

CONSTRAINT #0: BEST = 5.53497e-06, MEAN = 8.4881e-05, STDDEV = 0.000665299


****** Optimization stopping due to standard deviation tolerance being met. ******


CONTROL[0]: BEST = 0.31337, MEAN = 0.313637, STDDEV = 0.00078129
CONTROL[1]: BEST = 0.949634, MEAN = 0.949587, STDDEV = 0.000368554
[       OK ] PlatoTest.PSO_SolveALPSO_CircleObj_RadiusEqConstr (57 ms)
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
[       OK ] PlatoTest.SynthesisOptimizationSubProblemTwo (2 ms)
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
[       OK ] PlatoTest.ReducedSpaceTrustRegionStageMngTestTwo (9 ms)
[ RUN      ] PlatoTest.PERF_KelleySachsBoundConstrainedTopo
[       OK ] PlatoTest.PERF_KelleySachsBoundConstrainedTopo (577 ms)
[ RUN      ] PlatoTest.PERF_KelleySachsBoundConstrainedTopo_LBFGS
[       OK ] PlatoTest.PERF_KelleySachsBoundConstrainedTopo_LBFGS (731 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedRosenbrock
[       OK ] PlatoTest.KelleySachsBoundConstrainedRosenbrock (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedCircle
[       OK ] PlatoTest.KelleySachsBoundConstrainedCircle (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne
[       OK ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedHimmelblauTwo
[       OK ] PlatoTest.KelleySachsBoundConstrainedHimmelblauTwo (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne_LBFGS
[       OK ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne_LBFGS (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne_NoHessian
[       OK ] PlatoTest.KelleySachsBoundConstrainedHimmelblauOne_NoHessian (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedGoldsteinPrice
[       OK ] PlatoTest.KelleySachsBoundConstrainedGoldsteinPrice (0 ms)
[ RUN      ] PlatoTest.KelleySachsBoundConstrainedGoldsteinPrice_LBFGS
[       OK ] PlatoTest.KelleySachsBoundConstrainedGoldsteinPrice_LBFGS (0 ms)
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
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianHimmelblauShiftedEllipse_1 (0 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianHimmelblauShiftedEllipse_2
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianHimmelblauShiftedEllipse_2 (0 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_1_LBFGS
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_1_LBFGS (0 ms)
[ RUN      ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_2_LBFGS
[       OK ] PlatoTest.KelleySachsAugmentedLagrangianRosenbrockRadius_2_LBFGS (0 ms)
[ RUN      ] PlatoTest.UnconstrainedMethodMovingAsymptotesDataMng
[       OK ] PlatoTest.UnconstrainedMethodMovingAsymptotesDataMng (0 ms)
[ RUN      ] PlatoTest.is_diagnostic_file_close
[       OK ] PlatoTest.is_diagnostic_file_close (0 ms)
[ RUN      ] PlatoTest.write_umma_diagnostics_header_plus_data
[       OK ] PlatoTest.write_umma_diagnostics_header_plus_data (2 ms)
[ RUN      ] PlatoTest.get_umma_stop_criterion_description
[       OK ] PlatoTest.get_umma_stop_criterion_description (0 ms)
[ RUN      ] PlatoTest.PERF_UnconstrainedMethodMovingAsymptotes
[       OK ] PlatoTest.PERF_UnconstrainedMethodMovingAsymptotes (1008 ms)
[ RUN      ] PlatoTest.DeviceProject
[       OK ] PlatoTest.DeviceProject (0 ms)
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
[       OK ] PlatoTest.StructuralTopologyOptimization_Solve (7 ms)
[ RUN      ] PlatoTest.StructuralTopologyOptimization_ComplianceObjective_Gradient_Hessian
[       OK ] PlatoTest.StructuralTopologyOptimization_ComplianceObjective_Gradient_Hessian (7 ms)
[ RUN      ] PlatoTest.StructuralTopologyOptimization_ApplySensitivityFilter
[       OK ] PlatoTest.StructuralTopologyOptimization_ApplySensitivityFilter (8 ms)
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
[       OK ] PlatoTest.ProxyCompliance (7 ms)
[ RUN      ] PlatoTest.ProxyVolume
[       OK ] PlatoTest.ProxyVolume (0 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoOptimalityCriteriaLightInterface
[       OK ] PlatoTest.PERF_SolveStrucTopoOptimalityCriteriaLightInterface (427 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_1
[       OK ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_1 (2340 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_2
[       OK ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_2 (767 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_3
[       OK ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_3 (1246 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_4
[       OK ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_4 (1259 ms)
[ RUN      ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_5
[       OK ] PlatoTest.PERF_SolveStrucTopoWithTrustRegionAugmentedLagrangianLight_5 (2783 ms)
[ DISABLED ] PlatoTest.DISABLED_PERF_CheckSimpleTopoProxyCriteria
[ RUN      ] PlatoTest.ReadCorrelationMatrixFile
[       OK ] PlatoTest.ReadCorrelationMatrixFile (2 ms)
[ RUN      ] PlatoTest.CopyCorrelationMatrix
[       OK ] PlatoTest.CopyCorrelationMatrix (0 ms)
[ RUN      ] PlatoTest.SetCorrelationMatrix
[       OK ] PlatoTest.SetCorrelationMatrix (1 ms)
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
[       OK ] PlatoTest.OutputCumulativeDistributionFunctionErrors (0 ms)
[ RUN      ] PlatoTest.OutputCumulativeDistributionFunction
[       OK ] PlatoTest.OutputCumulativeDistributionFunction (2 ms)
[ RUN      ] PlatoTest.Uniform
[       OK ] PlatoTest.Uniform (0 ms)
[ RUN      ] PlatoTest.Normal
[       OK ] PlatoTest.Normal (0 ms)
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
[       OK ] PlatoTest.BetaCDF2 (7 ms)
[ RUN      ] PlatoTest.PERF_PlotBetaCDF
[       OK ] PlatoTest.PERF_PlotBetaCDF (173 ms)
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
[       OK ] PlatoTest.PERF_SolveSromProblem_CorrelatedVars_BetaDistribution (598 ms)
[ RUN      ] PlatoTest.solve_srom_problem_beta
[       OK ] PlatoTest.solve_srom_problem_beta (32 ms)
[ RUN      ] PlatoTest.solve_srom_problem_uniform
[       OK ] PlatoTest.solve_srom_problem_uniform (1 ms)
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
[       OK ] PlatoTest.PERF_GradFreeSimpleRocketOptimization (112 ms)
[ RUN      ] PlatoTest.PERF_GradBasedSimpleRocketOptimizationWithLightInterface
NumIterationsDone = 289
NumFunctionEvaluations = 3558
BestObjectiveValue = 6.17386e-07
BestValue 1 = 0.0749444, BestValue 2 = 0.00500195
StoppingCriterion = 

****** Optimization stopping due to actual reduction tolerance being met. ******


[       OK ] PlatoTest.PERF_GradBasedSimpleRocketOptimizationWithLightInterface (85 ms)
[ RUN      ] PlatoTest.PERF_GradBasedSimpleRocketOptimizationWithLightInterface_LBFGS
NumIterationsDone = 324
NumFunctionEvaluations = 1686
BestObjectiveValue = 6.90982e-07
BestValue 1 = 0.0749405, BestValue 2 = 0.00500217
StoppingCriterion = 

****** Optimization stopping due to actual reduction tolerance being met. ******


[       OK ] PlatoTest.PERF_GradBasedSimpleRocketOptimizationWithLightInterface_LBFGS (44 ms)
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
[       OK ] PlatoTest.compute_sample_probability_pairs_OneRandVar (61 ms)
[ RUN      ] PlatoTest.compute_sample_probability_pairs_TwoRandVars
[       OK ] PlatoTest.compute_sample_probability_pairs_TwoRandVars (78 ms)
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
[       OK ] PlatoTest.PERF_generate_load_sroms_both_random_and_deterministic_loads (114 ms)
[ RUN      ] PlatoTest.PERF_generate_load_sroms_only_random_loads
[       OK ] PlatoTest.PERF_generate_load_sroms_only_random_loads (41 ms)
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
[       OK ] PlatoTest.SROM_SolveSromProblem (70 ms)
[ RUN      ] PlatoTest.SROM_ReadSampleProbabilityPairs
[       OK ] PlatoTest.SROM_ReadSampleProbabilityPairs (2 ms)
[ RUN      ] PlatoTest.SROM_ComputeSampleProbabilityPairs_HomogeneousElasticModulus_Beta
[       OK ] PlatoTest.SROM_ComputeSampleProbabilityPairs_HomogeneousElasticModulus_Beta (58 ms)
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
[       OK ] PlatoTest.SROM_BuildMaterialSroms (63 ms)
[ RUN      ] PlatoTest.SROM_ToString
[       OK ] PlatoTest.SROM_ToString (0 ms)
[ RUN      ] PlatoTest.SROM_CheckMaterialSet
[       OK ] PlatoTest.SROM_CheckMaterialSet (0 ms)
[ RUN      ] PlatoTest.SROM_ToString_ErrorAndDefaultValues
[       OK ] PlatoTest.SROM_ToString_ErrorAndDefaultValues (0 ms)
[ RUN      ] PlatoTest.SROM_BuildSrom_Material
[       OK ] PlatoTest.SROM_BuildSrom_Material (61 ms)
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


[       OK ] PlatoTest.PERF_MethodMovingAsymptotes_5Bars (994 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_RosenbrockRadius
NUMBER OF ITERATIONS = 75
BEST OBJECTIVE VALUE = 0.04567480496
BEST CONSTRAINT VALUE = 3.108592339e-08
SOLUTION
X(0, 0) = 0.7864152949
X(0, 1) = 0.6176981585


****** Optimization stopping due to control (i.e. design variable) stagnation. ******


[       OK ] PlatoTest.MethodMovingAsymptotes_RosenbrockRadius (42 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_HimmelblauShiftedEllipse_IPOPT
NUMBER OF ITERATIONS = 70
BEST OBJECTIVE VALUE = 5.43887587e-12
BEST CONSTRAINT VALUE = -0.1996032488
SOLUTION
X(0, 0) = -3.779310309
X(0, 1) = -3.283185663


****** Optimization stopping due to control (i.e. design variable) stagnation. ******


[       OK ] PlatoTest.MethodMovingAsymptotes_HimmelblauShiftedEllipse_IPOPT (252 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_GoldsteinPriceShiftedEllipse_IPOPT
NUMBER OF ITERATIONS = 74
BEST OBJECTIVE VALUE = 30.00000018
BEST CONSTRAINT VALUE = -0.2800140155
SOLUTION
X(0, 0) = -0.5999792119
X(0, 1) = -0.400013662


****** Optimization stopping due to control (i.e. design variable) stagnation. ******


[       OK ] PlatoTest.MethodMovingAsymptotes_GoldsteinPriceShiftedEllipse_IPOPT (214 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_GoldsteinPriceShiftedEllipse_KSAL
NUMBER OF ITERATIONS = 15
BEST OBJECTIVE VALUE = 3
BEST CONSTRAINT VALUE = -3.887873725e-07
SOLUTION
X(0, 0) = 0
X(0, 1) = -0.9999997084


****** Optimization stopping due to control (i.e. design variable) stagnation. ******


[       OK ] PlatoTest.MethodMovingAsymptotes_GoldsteinPriceShiftedEllipse_KSAL (1 ms)
[ RUN      ] PlatoTest.MethodMovingAsymptotes_CircleRadius
NUMBER OF ITERATIONS = 10
BEST OBJECTIVE VALUE = 2.677998513
BEST CONSTRAINT VALUE = -8.842526711e-11
SOLUTION
X(0, 0) = 0.3115711894
X(0, 1) = 0.9502228127


****** Optimization stopping due to control (i.e. design variable) stagnation. ******


[       OK ] PlatoTest.MethodMovingAsymptotes_CircleRadius (1 ms)
[ RUN      ] PlatoTest.WriteParameterStudyData_Constructor
[       OK ] PlatoTest.WriteParameterStudyData_Constructor (2 ms)
[ RUN      ] PlatoTest.FreeFunctions_tokenize
[       OK ] PlatoTest.FreeFunctions_tokenize (0 ms)
[----------] 365 tests from PlatoTest (14586 ms total)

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
[       OK ] PlatoSubproblemLibraryOverhangFilter.applySmall (0 ms)
[ RUN      ] PlatoSubproblemLibraryOverhangFilter.applyLarge
[       OK ] PlatoSubproblemLibraryOverhangFilter.applyLarge (8 ms)
[ RUN      ] PlatoSubproblemLibraryOverhangFilter.gradientCheck
[       OK ] PlatoSubproblemLibraryOverhangFilter.gradientCheck (5 ms)
[----------] 3 tests from PlatoSubproblemLibraryOverhangFilter (14 ms total)

[----------] 2 tests from PlatoSubproblemLibraryKernelThenHeavisideFilter
[ RUN      ] PlatoSubproblemLibraryKernelThenHeavisideFilter.applySmall
INFO: KernelThenProjectionFilter advanced continuation on parameters.
INFO: KernelThenProjectionFilter advanced continuation on parameters.
[       OK ] PlatoSubproblemLibraryKernelThenHeavisideFilter.applySmall (0 ms)
[ RUN      ] PlatoSubproblemLibraryKernelThenHeavisideFilter.gradientCheck
INFO: KernelThenProjectionFilter advanced continuation on parameters.
INFO: KernelThenProjectionFilter advanced continuation on parameters.
INFO: KernelThenProjectionFilter advanced continuation on parameters.
[       OK ] PlatoSubproblemLibraryKernelThenHeavisideFilter.gradientCheck (2 ms)
[----------] 2 tests from PlatoSubproblemLibraryKernelThenHeavisideFilter (2 ms total)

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
[       OK ] PlatoSubproblemLibraryRandom.randNormal (6 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randPass
[       OK ] PlatoSubproblemLibraryRandom.randPass (0 ms)
[ RUN      ] PlatoSubproblemLibraryRandom.randInt
[       OK ] PlatoSubproblemLibraryRandom.randInt (3 ms)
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
[----------] 29 tests from PlatoSubproblemLibraryRandom (10 ms total)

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
[       OK ] PlatoSubproblemLibraryNearestNeighborSearches.rigorousBruteForce (0 ms)
[----------] 3 tests from PlatoSubproblemLibraryNearestNeighborSearches (0 ms total)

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
[       OK ] PlatoSubproblemLibraryKernelFilter.medium (0 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.elementParallelVsSerialConsistencyCheck
time-based random seed: 1714728138
[       OK ] PlatoSubproblemLibraryKernelFilter.elementParallelVsSerialConsistencyCheck (0 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.searchMethodsBruteForceToMorton
k1:1.28746e-05,k2:1.21593e-05
[       OK ] PlatoSubproblemLibraryKernelFilter.searchMethodsBruteForceToMorton (0 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.searchMethodsMortonToRadixGrid
k1:0.00110507,k2:0.00147009
[       OK ] PlatoSubproblemLibraryKernelFilter.searchMethodsMortonToRadixGrid (2 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.reproduceConstant
[       OK ] PlatoSubproblemLibraryKernelFilter.reproduceConstant (0 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.reproduceLinear
[       OK ] PlatoSubproblemLibraryKernelFilter.reproduceLinear (1 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.reproduceQuadratic
[       OK ] PlatoSubproblemLibraryKernelFilter.reproduceQuadratic (3 ms)
[ RUN      ] PlatoSubproblemLibraryKernelFilter.consistentExchangers
[       OK ] PlatoSubproblemLibraryKernelFilter.consistentExchangers (2 ms)
[----------] 9 tests from PlatoSubproblemLibraryKernelFilter (11 ms total)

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
[       OK ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.rigorousRadixGrid (0 ms)
[ RUN      ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.rigorousBruteForce
[       OK ] PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches.rigorousBruteForce (0 ms)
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
[----------] 8 tests from PlatoSubproblemLibraryFixedRadiusNearestNeighborsSearches (0 ms total)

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
[       OK ] PlatoSubproblemLibraryBoundingBoxSearches.cylinderBoundingBoxMortonHierarchy (6 ms)
[ RUN      ] PlatoSubproblemLibraryBoundingBoxSearches.cylinderBoundingBoxBruteForce
[       OK ] PlatoSubproblemLibraryBoundingBoxSearches.cylinderBoundingBoxBruteForce (10 ms)
[----------] 4 tests from PlatoSubproblemLibraryBoundingBoxSearches (17 ms total)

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
[       OK ] PlatoSubproblemLibraryBasicDiscreteObjective.testSearcherPass (94 ms)
[----------] 2 tests from PlatoSubproblemLibraryBasicDiscreteObjective (94 ms total)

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
uncategorized                                     |8.299999998e-08|100            |1              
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
[       OK ] PlatoSubproblemLibraryOrthogonalGridUtilities.computeGridXYZCoordinates (3 ms)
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
[----------] 10 tests from PlatoSubproblemLibraryOrthogonalGridUtilities (3 ms total)

[----------] 2 tests from PlatoSubproblemLibraryRegularHex8
[ RUN      ] PlatoSubproblemLibraryRegularHex8.construction
[       OK ] PlatoSubproblemLibraryRegularHex8.construction (0 ms)
[ RUN      ] PlatoSubproblemLibraryRegularHex8.interpolateScalar
[       OK ] PlatoSubproblemLibraryRegularHex8.interpolateScalar (0 ms)
[----------] 2 tests from PlatoSubproblemLibraryRegularHex8 (0 ms total)

[----------] Global test environment tear-down
[==========] 613 tests from 36 test suites ran. (14745 ms total)
[  PASSED  ] 613 tests.

  YOU HAVE 2 DISABLED TESTS

<end of output>
Test time =  14.86 sec
----------------------------------------------------------
Test Passed.
"runPlatoMainUnitTester" end time: May 03 03:22 MDT
"runPlatoMainUnitTester" time elapsed: 00:00:14
----------------------------------------------------------

3/64 Testing: runPlatoOperationsUnitTester
3/64 Test: runPlatoOperationsUnitTester
Command: "/projects/NT_Morph/morphormtests/build/enginetests/unittests/Plato_Operations_UnitTester"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/unittests
"runPlatoOperationsUnitTester" start time: May 03 03:22 MDT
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
Current working directory: /projects/NT_Morph/morphormtests/build/enginetests/unittests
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
[----------] 13 tests from LocalOperation (10 ms total)

[----------] 1 test from EnforceBounds
[ RUN      ] EnforceBounds.applyBounds
[       OK ] EnforceBounds.applyBounds (0 ms)
[----------] 1 test from EnforceBounds (0 ms total)

[----------] Global test environment tear-down
[==========] 14 tests from 2 test suites ran. (10 ms total)
[  PASSED  ] 14 tests.
<end of output>
Test time =   0.09 sec
----------------------------------------------------------
Test Passed.
"runPlatoOperationsUnitTester" end time: May 03 03:22 MDT
"runPlatoOperationsUnitTester" time elapsed: 00:00:00
----------------------------------------------------------

4/64 Testing: runPlatoSu2ToExodusUnitTester
4/64 Test: runPlatoSu2ToExodusUnitTester
Command: "/projects/NT_Morph/morphormtests/build/enginetests/unittests/PlatoSu2ToExodus_UnitTester"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/unittests
"runPlatoSu2ToExodusUnitTester" start time: May 03 03:22 MDT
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
[       OK ] PlatoTestSu2ToExodus.readSu2FileFromStream (1 ms)
[----------] 9 tests from PlatoTestSu2ToExodus (2 ms total)

[----------] Global test environment tear-down
[==========] 9 tests from 1 test suite ran. (2 ms total)
[  PASSED  ] 9 tests.
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"runPlatoSu2ToExodusUnitTester" end time: May 03 03:22 MDT
"runPlatoSu2ToExodusUnitTester" time elapsed: 00:00:00
----------------------------------------------------------

5/64 Testing: runPlatoToolsUnitTester
5/64 Test: runPlatoToolsUnitTester
Command: "/projects/NT_Morph/morphormtests/build/enginetests/unittests/PlatoTools_UnitTester"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/unittests
"runPlatoToolsUnitTester" start time: May 03 03:22 MDT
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
[----------] 16 tests from PlatoTestInputData (2 ms total)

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
[==========] 28 tests from 3 test suites ran. (3 ms total)
[  PASSED  ] 28 tests.
<end of output>
Test time =   0.08 sec
----------------------------------------------------------
Test Passed.
"runPlatoToolsUnitTester" end time: May 03 03:22 MDT
"runPlatoToolsUnitTester" time elapsed: 00:00:00
----------------------------------------------------------

6/64 Testing: Analyze_CompMin3D_Restart_OC
6/64 Test: Analyze_CompMin3D_Restart_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_Restart_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_Restart_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_Restart_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_Restart_OC
"Analyze_CompMin3D_Restart_OC" start time: May 03 03:22 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_Restart_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_Restart_OC/Analyze_CompMin3D_Restart_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_Restart_OC/Analyze_CompMin3D_Restart_OC.ref.exo
<end of output>
Test time =   7.57 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_Restart_OC" end time: May 03 03:22 MDT
"Analyze_CompMin3D_Restart_OC" time elapsed: 00:00:07
----------------------------------------------------------

7/64 Testing: Analyze_MassProp3D_MMA
7/64 Test: Analyze_MassProp3D_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_MassProp3D_MMA/mpirun.source" "-DTEST_NAME=Analyze_MassProp3D_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_MassProp3D_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_MassProp3D_MMA
"Analyze_MassProp3D_MMA" start time: May 03 03:22 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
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
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_MassProp3D_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Operation: (platomain_1) Design Volume
Operation: (platomain_1) Initialize Field
Operation: (platomain_1) Compute Lower Bounds
Operation: (platomain_1) Compute Upper Bounds
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (plato_analyze_3) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        4.334762e+02   1.395703e+01   5.000000e-02   4.000000e-01  1.797693e+308

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        2.715894e+02   1.948398e+01  -5.944925e-02   6.000000e-01   1.618868e+02

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        1.349664e+02   8.641021e+00  -5.054698e-02   3.132556e-01   1.366230e+02

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        1.896014e+02   2.690578e+01  -6.540507e-02   3.474736e-01   5.463503e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        1.486624e+02   9.597862e+00  -7.006589e-02   4.260117e-01   4.093902e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        8.802670e+01   9.784977e+00  -6.976071e-02   3.929420e-01   6.063569e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        6.828444e+01   5.205739e+00  -5.330860e-02   3.662350e-01   1.974226e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        4.077081e+01   2.667861e+00  -4.805996e-02   4.469290e-01   2.751362e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        2.863786e+01   1.859937e+00  -2.926975e-02   3.921919e-01   1.213296e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        2.276793e+01   1.253265e+00  -1.806900e-02   3.208614e-01   5.869927e+00

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        1.962920e+01   1.054027e+00  -8.654983e-03   3.128224e-01   3.138731e+00

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_MassProp3D_MMA/Analyze_MassProp3D_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_MassProp3D_MMA/Analyze_MassProp3D_MMA.ref.exo
<end of output>
Test time = 147.24 sec
----------------------------------------------------------
Test Passed.
"Analyze_MassProp3D_MMA" end time: May 03 03:24 MDT
"Analyze_MassProp3D_MMA" time elapsed: 00:02:27
----------------------------------------------------------

8/64 Testing: Analyze_CompMin2D_OC
8/64 Test: Analyze_CompMin2D_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin2D_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin2D_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin2D_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin2D_OC
"Analyze_CompMin2D_OC" start time: May 03 03:24 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin2D_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin2D_OC/Analyze_CompMin2D_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin2D_OC/Analyze_CompMin2D_OC.ref.exo
<end of output>
Test time =   4.98 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin2D_OC" end time: May 03 03:24 MDT
"Analyze_CompMin2D_OC" time elapsed: 00:00:04
----------------------------------------------------------

9/64 Testing: Analyze_PruneRefine_2D
9/64 Test: Analyze_PruneRefine_2D
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_2D/mpirun.source" "-DTEST_NAME=Analyze_PruneRefine_2D" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_PruneRefine_2D" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_2D
"Analyze_PruneRefine_2D" start time: May 03 03:24 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator input_deck.i
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_2D/mpirun.source

Executing:
   /projects/NT_Morph/.spack-env/._view/omqigkazkmeisv2ppvw5xruht6gqna3x/bin/nem_slice -e -S  -l rib  -c -o lbracket.exo.nem -m mesh=2 lbracket.exo

Beginning nem_slice execution.
Input Mesh File = 'lbracket.exo
Using 32-bit integer mode for decomposition...
	total size of reverse connectivity array: 43,944 entries (356,400 bytes).
	memory allocated...(0.000721965000000005 seconds)
	max of 7 elements per node
Time to find surrounding elements: 0.0017216669999999962s
The entire load balance took 0.093528242 seconds.
nem_slice version 4.19
Performing an elemental load balance with the following parameters...
Machine Description
	architecture: mesh
	dimension(s): 2
	total number of processors: 2
Load Balance Parameters
	type: rib
	refinement: none
Weighting Parameters
	no weighting
Miscellaneous Options
	SPHERES are being treated as concentrated mass - connectivity exists
	WARNING: side id error checks turned off
ExodusII mesh information
	title: cubit(lbracket.exo): 09/01/2020: 14:13:44
	geometry dimension: 2
	number of nodes: 7,525	number of elements: 14,648
	number of element blocks: 1
	number of node sets: 1	number of side sets: 1
Time to read mesh parameters: 0.0009240169999999992s
Time to read mesh: 0.0014463869999999934s
Time to generate graph: 0.0017263480000000025s
ZOLTAN Load balancing method = 7 (RIB)
Using Zoltan version 3.9000000953674316, method RIB

  Build configuration:
  ZOLTAN_ID_TYPE: unsigned int (4 bytes)
  ZOLTAN_GNO_TYPE: ssize_t, (8 bytes)
  MPI_Datatype for ZOLTAN_ID_TYPE: MPI_UNSIGNED
  MPI_Datatype for ZOLTAN_GNO_TYPE: MPI_LONG
  Third party library: ParMetis version 4.0.3
  Third party library: METIS
      sizeof indextype = 4
      sizeof realtype = 4
ZOLTAN Parameter IMBALANCE_TOL[0] = 1.100000
ZOLTAN Parameter AUTO_MIGRATE = FALSE
ZOLTAN Parameter MIGRATE_ONLY_PROC_CHANGES = 1
ZOLTAN Parameter OBJ_WEIGHT_DIM = 0
ZOLTAN Parameter EDGE_WEIGHT_DIM = 0
ZOLTAN Parameter DEBUG_LEVEL = 1
ZOLTAN Parameter DEBUG_PROCESSOR = 0
ZOLTAN Parameter DETERMINISTIC = TRUE
ZOLTAN Parameter TIMER = 1 (wall)
ZOLTAN Parameter NUM_GID_ENTRIES = 1
ZOLTAN Parameter NUM_LID_ENTRIES = 0
ZOLTAN Parameter RETURN_LISTS = PARTITION ASSIGNMENTS
ZOLTAN Parameter NUM_GLOBAL_PARTS = 2
ZOLTAN Parameter NUM_LOCAL_PARTS = -1
ZOLTAN Parameter REMAP = 0
ZOLTAN Parameter SEED = 123456789 (123456789)
ZOLTAN Parameter LB_APPROACH = repartition
ZOLTAN Parameter RIB_OVERALLOC = 1.200000
ZOLTAN Parameter CHECK_GEOM = 1
ZOLTAN Parameter RIB_OUTPUT_LEVEL = 0
ZOLTAN Parameter AVERAGE_CUTS = 0
ZOLTAN Parameter KEEP_CUTS = 0
ZOLTAN Parameter REDUCE_DIMENSIONS = 0
ZOLTAN Parameter DEGENERATE_RATIO = 0.000000
ZOLTAN Parameter FINAL_OUTPUT = 0
ZOLTAN Parameter KEEP_CUTS = 0
ZOLTAN Parameter REDUCE_DIMENSIONS = 0
ZOLTAN Parameter DEGENERATE_RATIO = 10.000000
CNT STATS:  min = 7324  max = 7324  avg = 7324
Time to generate load balance: 0.0053727199999999975s
Time for elemental categorization: 0.007588038000000005s
Nodal categorization: 0.0001994429999999936s
Find procs for border nodes: 2.7318999999997873e-05s
Order elem cmaps: 8.780999999999373e-06s
Make cmaps consistent: 1.2134999999996454e-05s
Time to generate load-balance maps: 0.007846406s
Outputting load balance to file lbracket.exo.nem
QA Record:
	nem_slice
	4.19
	2024/05/03
	03:24:59
Time to write Nemesis file: 0.009589384000000006s
...nem_slice successful execution

Executing:
   /projects/NT_Morph/.spack-env/._view/omqigkazkmeisv2ppvw5xruht6gqna3x/bin/nem_spread  lbracket.exo.pex

nem_spread version 7.02 (2023/02/06)
Using 4 byte integers and 8 byte floating point values.
Reading the command file, lbracket.exo.pex

Exodus file (lbracket.exo)
	Title of file: 'cubit(lbracket.exo): 09/01/2020: 14:13:44'
	Dimensionality of problem =              2
	Number of nodes           =          7,525
	Number of elements        =         14,648
	Number of element blocks  =              1
	Number of node sets       =              1
	Number of side sets       =              1


Start to read in and distribute the load balance info
EXODUS II load-balance file: lbracket.exo.nem

Finished distributing load balance info

Load load balance information time: 0.005591389 (sec.)

Load exoII restart param info to each proc.

Load restart parameters time: 0.0004807539999999999 (sec.)

Load exoII mesh info to each proc.

	Time to read element block IDs:            0.0000
	Time to read node set IDs:                 0.0000
	Time to read side set IDs:                 0.0000
	Time to extract element block information: 0.0006
	Time to read nodal coordinates:            0.0001
	Time to read element blocks:               0.0002
	Time to read node sets:                    0.0000
	Time to categorize element types:          0.0000
	Time to read side sets:                    0.0000
01
Load mesh time: 0.008410655000000001 (sec.)

Write of parallel exodus complete
The average run time was: 0.023584s
...nem_spread successful execution
DECOMP Successful Execution

Executing:
   /projects/NT_Morph/.spack-env/._view/omqigkazkmeisv2ppvw5xruht6gqna3x/bin/nem_slice -e -S  -l rib  -c -o initial_guess_prune.exo.nem -m mesh=2 initial_guess_prune.exo

Beginning nem_slice execution.
Input Mesh File = 'initial_guess_prune.exo
Using 32-bit integer mode for decomposition...
	total size of reverse connectivity array: 43,944 entries (356,400 bytes).
	memory allocated...(0.00032255100000000425 seconds)
	max of 7 elements per node
Time to find surrounding elements: 0.0007742960000000076s
The entire load balance took 0.110688129 seconds.
nem_slice version 4.19
Performing an elemental load balance with the following parameters...
Machine Description
	architecture: mesh
	dimension(s): 2
	total number of processors: 2
Load Balance Parameters
	type: rib
	refinement: none
Weighting Parameters
	no weighting
Miscellaneous Options
	SPHERES are being treated as concentrated mass - connectivity exists
	WARNING: side id error checks turned off
ExodusII mesh information
	title: cubit(lbracket.exo): 09/01/2020: 14:13:44
	geometry dimension: 2
	number of nodes: 7,525	number of elements: 14,648
	number of element blocks: 1
	number of node sets: 1	number of side sets: 1
Time to read mesh parameters: 0.008730193000000011s
Time to read mesh: 0.007081830999999997s
Time to generate graph: 0.0007777840000000036s
ZOLTAN Load balancing method = 7 (RIB)
Using Zoltan version 3.9000000953674316, method RIB

  Build configuration:
  ZOLTAN_ID_TYPE: unsigned int (4 bytes)
  ZOLTAN_GNO_TYPE: ssize_t, (8 bytes)
  MPI_Datatype for ZOLTAN_ID_TYPE: MPI_UNSIGNED
  MPI_Datatype for ZOLTAN_GNO_TYPE: MPI_LONG
  Third party library: ParMetis version 4.0.3
  Third party library: METIS
      sizeof indextype = 4
      sizeof realtype = 4
ZOLTAN Parameter IMBALANCE_TOL[0] = 1.100000
ZOLTAN Parameter AUTO_MIGRATE = FALSE
ZOLTAN Parameter MIGRATE_ONLY_PROC_CHANGES = 1
ZOLTAN Parameter OBJ_WEIGHT_DIM = 0
ZOLTAN Parameter EDGE_WEIGHT_DIM = 0
ZOLTAN Parameter DEBUG_LEVEL = 1
ZOLTAN Parameter DEBUG_PROCESSOR = 0
ZOLTAN Parameter DETERMINISTIC = TRUE
ZOLTAN Parameter TIMER = 1 (wall)
ZOLTAN Parameter NUM_GID_ENTRIES = 1
ZOLTAN Parameter NUM_LID_ENTRIES = 0
ZOLTAN Parameter RETURN_LISTS = PARTITION ASSIGNMENTS
ZOLTAN Parameter NUM_GLOBAL_PARTS = 2
ZOLTAN Parameter NUM_LOCAL_PARTS = -1
ZOLTAN Parameter REMAP = 0
ZOLTAN Parameter SEED = 123456789 (123456789)
ZOLTAN Parameter LB_APPROACH = repartition
ZOLTAN Parameter RIB_OVERALLOC = 1.200000
ZOLTAN Parameter CHECK_GEOM = 1
ZOLTAN Parameter RIB_OUTPUT_LEVEL = 0
ZOLTAN Parameter AVERAGE_CUTS = 0
ZOLTAN Parameter KEEP_CUTS = 0
ZOLTAN Parameter REDUCE_DIMENSIONS = 0
ZOLTAN Parameter DEGENERATE_RATIO = 0.000000
ZOLTAN Parameter FINAL_OUTPUT = 0
ZOLTAN Parameter KEEP_CUTS = 0
ZOLTAN Parameter REDUCE_DIMENSIONS = 0
ZOLTAN Parameter DEGENERATE_RATIO = 10.000000
CNT STATS:  min = 7324  max = 7324  avg = 7324
Time to generate load balance: 0.0030405699999999924s
Time for elemental categorization: 0.002867586999999991s
Nodal categorization: 0.00010660700000000856s
Find procs for border nodes: 1.4538999999993973e-05s
Order elem cmaps: 4.3739999999875545e-06s
Make cmaps consistent: 6.50800000000229e-06s
Time to generate load-balance maps: 0.003007579999999996s
Outputting load balance to file initial_guess_prune.exo.nem
QA Record:
	nem_slice
	4.19
	2024/05/03
	03:24:59
Time to write Nemesis file: 0.006024622000000007s
...nem_slice successful execution

Executing:
   /projects/NT_Morph/.spack-env/._view/omqigkazkmeisv2ppvw5xruht6gqna3x/bin/nem_spread  initial_guess_prune.exo.pex


Exodus Library Warning/Error: [ex_get_qa] in file '/projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_2D/initial_guess_prune.exo'
	Warning: no qa records stored in file id 131072
	NetCDF: Invalid dimension ID or name
nem_spread version 7.02 (2023/02/06)
Using 4 byte integers and 8 byte floating point values.
Reading the command file, initial_guess_prune.exo.pex

Exodus file (initial_guess_prune.exo)
	Title of file: 'cubit(lbracket.exo): 09/01/2020: 14:13:44'
	Dimensionality of problem =              2
	Number of nodes           =          7,525
	Number of elements        =         14,648
	Number of element blocks  =              1
	Number of node sets       =              1
	Number of side sets       =              1


Start to read in and distribute the load balance info
EXODUS II load-balance file: initial_guess_prune.exo.nem

Finished distributing load balance info

Load load balance information time: 0.0068156330000000015 (sec.)

Load exoII restart param info to each proc.

Load restart parameters time: 0.0065088650000000026 (sec.)

Load exoII mesh info to each proc.

	Time to read element block IDs:            0.0000
	Time to read node set IDs:                 0.0000
	Time to read side set IDs:                 0.0000
	Time to extract element block information: 0.0005
	Time to read nodal coordinates:            0.0001
	Time to read element blocks:               0.0002
	Time to read node sets:                    0.0000
	Time to categorize element types:          0.0000
	Time to read side sets:                    0.0000
01
Load mesh time: 0.012174116000000006 (sec.)

Load exoII restart data info to each proc.

All output files opened simultaneously.
Reading 7 nodal variables...
	Time to read  vars for timestep 1: 0.00012954599999999428 (sec.)
01
	Time to write vars for timestep 1: 0.000298214000000005 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 2: 0.00013447299999999607 (sec.)
01
	Time to write vars for timestep 2: 0.0002842050000000096 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 3: 0.00011256399999999556 (sec.)
01
	Time to write vars for timestep 3: 0.0002769110000000047 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 4: 0.00011138299999999268 (sec.)
01
	Time to write vars for timestep 4: 0.00027607400000000115 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 5: 0.00011142100000000044 (sec.)
01
	Time to write vars for timestep 5: 0.0002753859999999886 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 6: 0.00013716700000000748 (sec.)
01
	Time to write vars for timestep 6: 0.0002914670000000036 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 7: 0.00011477700000001034 (sec.)
01
	Time to write vars for timestep 7: 0.00028764400000000356 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 8: 0.00011373600000000317 (sec.)
01
	Time to write vars for timestep 8: 0.0002938380000000046 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 9: 0.00011696299999999771 (sec.)
01
	Time to write vars for timestep 9: 0.0002643020000000079 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 10: 0.00014435999999999616 (sec.)
01
	Time to write vars for timestep 10: 0.0002685530000000047 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 11: 0.00014125299999999397 (sec.)
01
	Time to write vars for timestep 11: 0.0002673110000000062 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 12: 0.00014499199999999657 (sec.)
01
	Time to write vars for timestep 12: 0.00026494900000000043 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 13: 0.00014193999999999318 (sec.)
01
	Time to write vars for timestep 13: 0.00027782399999999596 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 14: 0.00014349199999999507 (sec.)
01
	Time to write vars for timestep 14: 0.0002685270000000045 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 15: 0.000144122999999996 (sec.)
01
	Time to write vars for timestep 15: 0.0002917820000000043 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 16: 0.00014113600000000004 (sec.)
01
	Time to write vars for timestep 16: 0.0002661300000000033 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 17: 0.00016334600000000865 (sec.)
01
	Time to write vars for timestep 17: 0.000274095000000002 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 18: 0.00014209499999999486 (sec.)
01
	Time to write vars for timestep 18: 0.0002789690000000039 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 19: 0.00014290299999999978 (sec.)
01
	Time to write vars for timestep 19: 0.0003465449999999898 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 20: 0.00014063500000000007 (sec.)
01
	Time to write vars for timestep 20: 0.00028564400000000156 (sec.)
Reading 7 nodal variables...
	Time to read  vars for timestep 21: 0.00015326499999999965 (sec.)
01
	Time to write vars for timestep 21: 0.00028371100000000593 (sec.)
Load restart data time: 0.013251536000000001 (sec.)

Write of parallel exodus complete
The average run time was: 0.071621s
...nem_spread successful execution
DECOMP Successful Execution
Mesh Name: initial_guess_prune.exo
Reading in input Mesh...
PerceptMesh:: opening initial_guess_prune.exo
PerceptMesh:: opening lbracket.exo
Beginning Transfer
Applying Transfer
Pruning mesh. 

Ensuring that the pruned mesh is not disjoint.


Returning 1 non-disjoint mesh region.

Total # of elements after pruning: 5932

Done pruning mesh. 
ZOLTAN Load balancing method = 3 (RCB)
Reblance::rebalance_dependent_entities rank_to_reb= ELEMENT_RANK dep_rank = NODE_RANK
Reblance::rebalance_dependent_entities rank_to_reb= ELEMENT_RANK dep_rank = EDGE_RANK
Reblance::rebalance_dependent_entities rank_to_reb= ELEMENT_RANK dep_rank = FACE_RANK
Reblance::rebalance_dependent_entities rank_to_reb= ELEMENT_RANK dep_rank = RANK_4
Saving mesh tmp_file_name_0.e ... done
PerceptMesh:: opening tmp_file_name_0.e
Beginning Transfer
Applying Transfer
Pruning mesh. 

Ensuring that the pruned mesh is not disjoint.


Returning 1 non-disjoint mesh region.

Total # of elements after pruning: 22223

Done pruning mesh. 
Writing output mesh..
Saving mesh pruned_mesh.exo ... done
Done writing output mesh..
epu --  E Pluribus Unum
	(Out of Many One -- see http://www.greatseal.com/mottoes/unum.html)
	ExodusII Parallel Unification Program
	(Version: 6.07) Modified: 2023/05/17
	Parallel Capability Not Enabled.

The following options were determined automatically:
	 basename = 'pruned_mesh'
	-processor_count 2
	-extension exo
	-Root_directory /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_2D

[0] Input(0): '/projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_2D/pruned_mesh.exo.2.0'
...
[0] Input(1): '/projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_2D/pruned_mesh.exo.2.1'

IO Word sizes: 8 bytes floating point and 4 bytes integer.

**** READ LOCAL (GLOBAL) INFO ****
Node map is not contiguous.
Finished reading/writing Global Info


**** GET BLOCK INFORMATION (INCL. ELEMENT ATTRIBUTES) ****
Global block count = 1

Getting element block info.
Element id map is not contiguous.


**** GET EDGE BLOCK INFORMATION (INCL. ELEMENT ATTRIBUTES) ****
Global edge block count = 0


**** GET FACE BLOCK INFORMATION (INCL. ELEMENT ATTRIBUTES) ****
Global face block count = 0

**** GET SIDE SETS *****

**** GET NODE SETS *****

**** BEGIN WRITING OUTPUT FILE *****
[0] Output:   './pruned_mesh.exo'
IO Word sizes: 8 bytes floating point and 4 bytes integer.
 Title: 

 Number of coordinates per node  =               2
 Number of nodes                 =          11,943
 Number of elements              =          22,223
 Number of element blocks        =               1
 Number of assemblies            =               0

 Number of nodal point sets      =               1
 Number of element side sets     =               1

 Number of edge blocks           =               0
 Number of face blocks           =               0

Writing global node number map...
Writing out master global elements information...

Reading and Writing element connectivity & attributes


Reading and Writing edge connectivity & attributes


Reading and Writing face connectivity & attributes



**** GET COORDINATE INFO ****
Wrote coordinate names...
Wrote coordinate information...

**** GET VARIABLE INFORMATION AND NAMES ****
Found 1 nodal variables.
	control  

Found 1 element variables.
	proc_rank  


**** GET TRANSIENT NODAL, GLOBAL, AND ELEMENT DATA VALUES ****

Number of time steps on input databases = 1

	Transferring step 1 to step 1 by 1
Wrote step      1, time 0.0000e+00		[100.0%, Elapsed=0.491ms, ETA=0s]    

Total Execution Time = 0.01 seconds, Maximum memory = 15 MiBytes.
******* END *******

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_PruneRefine_2D/Analyze_PruneRefine_2D.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_PruneRefine_2D/Analyze_PruneRefine_2D.ref.exo
<end of output>
Test time =   8.04 sec
----------------------------------------------------------
Test Passed.
"Analyze_PruneRefine_2D" end time: May 03 03:25 MDT
"Analyze_PruneRefine_2D" time elapsed: 00:00:08
----------------------------------------------------------

10/64 Testing: Analyze_PruneRefine_3D
10/64 Test: Analyze_PruneRefine_3D
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_3D/mpirun.source" "-DTEST_NAME=Analyze_PruneRefine_3D" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_PruneRefine_3D" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_3D
"Analyze_PruneRefine_3D" start time: May 03 03:25 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator input_deck.i
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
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
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_3D/mpirun.source

Executing:
   /projects/NT_Morph/.spack-env/._view/omqigkazkmeisv2ppvw5xruht6gqna3x/bin/nem_slice -e -S  -l rib  -c -o lbracket3D.exo.nem -m mesh=2 lbracket3D.exo

Beginning nem_slice execution.
Input Mesh File = 'lbracket3D.exo
Using 32-bit integer mode for decomposition...
	total size of reverse connectivity array: 40,760 entries (220,544 bytes).
	memory allocated...(0.00021748700000000232 seconds)
	max of 36 elements per node
Time to find surrounding elements: 0.0009404679999999999s
The entire load balance took 0.10362985000000001 seconds.
nem_slice version 4.19
Performing an elemental load balance with the following parameters...
Machine Description
	architecture: mesh
	dimension(s): 2
	total number of processors: 2
Load Balance Parameters
	type: rib
	refinement: none
Weighting Parameters
	no weighting
Miscellaneous Options
	SPHERES are being treated as concentrated mass - connectivity exists
	WARNING: side id error checks turned off
ExodusII mesh information
	geometry dimension: 3
	number of nodes: 2,395	number of elements: 10,190
	number of element blocks: 1
	number of node sets: 1	number of side sets: 2
Time to read mesh parameters: 0.0007365589999999977s
Time to read mesh: 0.0012659049999999977s
Time to generate graph: 0.0009450970000000058s
ZOLTAN Load balancing method = 7 (RIB)
Using Zoltan version 3.9000000953674316, method RIB

  Build configuration:
  ZOLTAN_ID_TYPE: unsigned int (4 bytes)
  ZOLTAN_GNO_TYPE: ssize_t, (8 bytes)
  MPI_Datatype for ZOLTAN_ID_TYPE: MPI_UNSIGNED
  MPI_Datatype for ZOLTAN_GNO_TYPE: MPI_LONG
  Third party library: ParMetis version 4.0.3
  Third party library: METIS
      sizeof indextype = 4
      sizeof realtype = 4
ZOLTAN Parameter IMBALANCE_TOL[0] = 1.100000
ZOLTAN Parameter AUTO_MIGRATE = FALSE
ZOLTAN Parameter MIGRATE_ONLY_PROC_CHANGES = 1
ZOLTAN Parameter OBJ_WEIGHT_DIM = 0
ZOLTAN Parameter EDGE_WEIGHT_DIM = 0
ZOLTAN Parameter DEBUG_LEVEL = 1
ZOLTAN Parameter DEBUG_PROCESSOR = 0
ZOLTAN Parameter DETERMINISTIC = TRUE
ZOLTAN Parameter TIMER = 1 (wall)
ZOLTAN Parameter NUM_GID_ENTRIES = 1
ZOLTAN Parameter NUM_LID_ENTRIES = 0
ZOLTAN Parameter RETURN_LISTS = PARTITION ASSIGNMENTS
ZOLTAN Parameter NUM_GLOBAL_PARTS = 2
ZOLTAN Parameter NUM_LOCAL_PARTS = -1
ZOLTAN Parameter REMAP = 0
ZOLTAN Parameter SEED = 123456789 (123456789)
ZOLTAN Parameter LB_APPROACH = repartition
ZOLTAN Parameter RIB_OVERALLOC = 1.200000
ZOLTAN Parameter CHECK_GEOM = 1
ZOLTAN Parameter RIB_OUTPUT_LEVEL = 0
ZOLTAN Parameter AVERAGE_CUTS = 0
ZOLTAN Parameter KEEP_CUTS = 0
ZOLTAN Parameter REDUCE_DIMENSIONS = 0
ZOLTAN Parameter DEGENERATE_RATIO = 0.000000
ZOLTAN Parameter FINAL_OUTPUT = 0
ZOLTAN Parameter KEEP_CUTS = 0
ZOLTAN Parameter REDUCE_DIMENSIONS = 0
ZOLTAN Parameter DEGENERATE_RATIO = 10.000000
CNT STATS:  min = 5095  max = 5095  avg = 5095
Time to generate load balance: 0.0040217840000000005s
Time for elemental categorization: 0.019624141999999997s
Nodal categorization: 0.00015451099999999607s
Find procs for border nodes: 2.698200000000872e-05s
Order elem cmaps: 1.9500000000005624e-05s
Make cmaps consistent: 2.6075000000000403e-05s
Time to generate load-balance maps: 0.019861116999999998s
Outputting load balance to file lbracket3D.exo.nem
QA Record:
	nem_slice
	4.19
	2024/05/03
	03:25:07
Time to write Nemesis file: 0.007198155999999997s
...nem_slice successful execution

Executing:
   /projects/NT_Morph/.spack-env/._view/omqigkazkmeisv2ppvw5xruht6gqna3x/bin/nem_spread  lbracket3D.exo.pex

nem_spread version 7.02 (2023/02/06)
Using 4 byte integers and 8 byte floating point values.
Reading the command file, lbracket3D.exo.pex

Exodus file (lbracket3D.exo)
	Title of file: ''
	Dimensionality of problem =              3
	Number of nodes           =          2,395
	Number of elements        =         10,190
	Number of element blocks  =              1
	Number of node sets       =              1
	Number of side sets       =              2


Start to read in and distribute the load balance info
EXODUS II load-balance file: lbracket3D.exo.nem

Finished distributing load balance info

Load load balance information time: 0.0051777379999999994 (sec.)

Load exoII restart param info to each proc.

Load restart parameters time: 0.0003420569999999998 (sec.)

Load exoII mesh info to each proc.

	Time to read element block IDs:            0.0000
	Time to read node set IDs:                 0.0000
	Time to read side set IDs:                 0.0000
	Time to extract element block information: 0.0004
	Time to read nodal coordinates:            0.0001
	Time to read element blocks:               0.0002
	Time to read node sets:                    0.0000
	Time to categorize element types:          0.0000
	Time to read side sets:                    0.0000
01
Load mesh time: 0.008122764000000001 (sec.)

Write of parallel exodus complete
The average run time was: 0.021546s
...nem_spread successful execution
DECOMP Successful Execution

Executing:
   /projects/NT_Morph/.spack-env/._view/omqigkazkmeisv2ppvw5xruht6gqna3x/bin/nem_slice -e -S  -l rib  -c -o initial_guess_prune.exo.nem -m mesh=2 initial_guess_prune.exo

Beginning nem_slice execution.
Input Mesh File = 'initial_guess_prune.exo
Using 32-bit integer mode for decomposition...
	total size of reverse connectivity array: 40,760 entries (220,544 bytes).
	memory allocated...(9.902100000000469e-05 seconds)
	max of 36 elements per node
Time to find surrounding elements: 0.00040585799999999506s
The entire load balance took 0.116748431 seconds.
nem_slice version 4.19
Performing an elemental load balance with the following parameters...
Machine Description
	architecture: mesh
	dimension(s): 2
	total number of processors: 2
Load Balance Parameters
	type: rib
	refinement: none
Weighting Parameters
	no weighting
Miscellaneous Options
	SPHERES are being treated as concentrated mass - connectivity exists
	WARNING: side id error checks turned off
ExodusII mesh information
	geometry dimension: 3
	number of nodes: 2,395	number of elements: 10,190
	number of element blocks: 1
	number of node sets: 1	number of side sets: 2
Time to read mesh parameters: 0.008709050999999995s
Time to read mesh: 0.007011789000000004s
Time to generate graph: 0.0004084480000000057s
ZOLTAN Load balancing method = 7 (RIB)
Using Zoltan version 3.9000000953674316, method RIB

  Build configuration:
  ZOLTAN_ID_TYPE: unsigned int (4 bytes)
  ZOLTAN_GNO_TYPE: ssize_t, (8 bytes)
  MPI_Datatype for ZOLTAN_ID_TYPE: MPI_UNSIGNED
  MPI_Datatype for ZOLTAN_GNO_TYPE: MPI_LONG
  Third party library: ParMetis version 4.0.3
  Third party library: METIS
      sizeof indextype = 4
      sizeof realtype = 4
ZOLTAN Parameter IMBALANCE_TOL[0] = 1.100000
ZOLTAN Parameter AUTO_MIGRATE = FALSE
ZOLTAN Parameter MIGRATE_ONLY_PROC_CHANGES = 1
ZOLTAN Parameter OBJ_WEIGHT_DIM = 0
ZOLTAN Parameter EDGE_WEIGHT_DIM = 0
ZOLTAN Parameter DEBUG_LEVEL = 1
ZOLTAN Parameter DEBUG_PROCESSOR = 0
ZOLTAN Parameter DETERMINISTIC = TRUE
ZOLTAN Parameter TIMER = 1 (wall)
ZOLTAN Parameter NUM_GID_ENTRIES = 1
ZOLTAN Parameter NUM_LID_ENTRIES = 0
ZOLTAN Parameter RETURN_LISTS = PARTITION ASSIGNMENTS
ZOLTAN Parameter NUM_GLOBAL_PARTS = 2
ZOLTAN Parameter NUM_LOCAL_PARTS = -1
ZOLTAN Parameter REMAP = 0
ZOLTAN Parameter SEED = 123456789 (123456789)
ZOLTAN Parameter LB_APPROACH = repartition
ZOLTAN Parameter RIB_OVERALLOC = 1.200000
ZOLTAN Parameter CHECK_GEOM = 1
ZOLTAN Parameter RIB_OUTPUT_LEVEL = 0
ZOLTAN Parameter AVERAGE_CUTS = 0
ZOLTAN Parameter KEEP_CUTS = 0
ZOLTAN Parameter REDUCE_DIMENSIONS = 0
ZOLTAN Parameter DEGENERATE_RATIO = 0.000000
ZOLTAN Parameter FINAL_OUTPUT = 0
ZOLTAN Parameter KEEP_CUTS = 0
ZOLTAN Parameter REDUCE_DIMENSIONS = 0
ZOLTAN Parameter DEGENERATE_RATIO = 10.000000
CNT STATS:  min = 5095  max = 5095  avg = 5095
Time to generate load balance: 0.0019734710000000044s
Time for elemental categorization: 0.009742898s
Nodal categorization: 9.530000000000649e-05s
Find procs for border nodes: 1.734200000000352e-05s
Order elem cmaps: 1.2399999999995748e-05s
Make cmaps consistent: 1.305499999999793e-05s
Time to generate load-balance maps: 0.009887578999999994s
Outputting load balance to file initial_guess_prune.exo.nem
QA Record:
	nem_slice
	4.19
	2024/05/03
	03:25:07
Time to write Nemesis file: 0.005941264000000002s
...nem_slice successful execution

Executing:
   /projects/NT_Morph/.spack-env/._view/omqigkazkmeisv2ppvw5xruht6gqna3x/bin/nem_spread  initial_guess_prune.exo.pex


Exodus Library Warning/Error: [ex_get_qa] in file '/projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_3D/initial_guess_prune.exo'
	Warning: no qa records stored in file id 131072
	NetCDF: Invalid dimension ID or name
nem_spread version 7.02 (2023/02/06)
Using 4 byte integers and 8 byte floating point values.
Reading the command file, initial_guess_prune.exo.pex

Exodus file (initial_guess_prune.exo)
	Title of file: ''
	Dimensionality of problem =              3
	Number of nodes           =          2,395
	Number of elements        =         10,190
	Number of element blocks  =              1
	Number of node sets       =              1
	Number of side sets       =              2


Start to read in and distribute the load balance info
EXODUS II load-balance file: initial_guess_prune.exo.nem

Finished distributing load balance info

Load load balance information time: 0.006179470999999999 (sec.)

Load exoII restart param info to each proc.

Load restart parameters time: 0.007169649 (sec.)

Load exoII mesh info to each proc.

	Time to read element block IDs:            0.0000
	Time to read node set IDs:                 0.0000
	Time to read side set IDs:                 0.0000
	Time to extract element block information: 0.0005
	Time to read nodal coordinates:            0.0001
	Time to read element blocks:               0.0002
	Time to read node sets:                    0.0000
	Time to categorize element types:          0.0000
	Time to read side sets:                    0.0000
01
Load mesh time: 0.014637038000000005 (sec.)

Load exoII restart data info to each proc.

All output files opened simultaneously.
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 1: 9.058199999999877e-05 (sec.)
01
	Time to write vars for timestep 1: 0.00021022999999999875 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 2: 7.179000000000213e-05 (sec.)
01
	Time to write vars for timestep 2: 0.00016966200000000098 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 3: 6.942000000000059e-05 (sec.)
01
	Time to write vars for timestep 3: 0.0001646790000000009 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 4: 7.006000000000373e-05 (sec.)
01
	Time to write vars for timestep 4: 0.00016869800000000185 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 5: 6.89160000000022e-05 (sec.)
01
	Time to write vars for timestep 5: 0.00016458800000000023 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 6: 6.955600000000534e-05 (sec.)
01
	Time to write vars for timestep 6: 0.00016778700000000257 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 7: 6.970900000000113e-05 (sec.)
01
	Time to write vars for timestep 7: 0.0001672849999999962 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 8: 6.959000000000132e-05 (sec.)
01
	Time to write vars for timestep 8: 0.0001666540000000022 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 9: 6.913599999999742e-05 (sec.)
01
	Time to write vars for timestep 9: 0.00016688200000000014 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 10: 6.945899999999394e-05 (sec.)
01
	Time to write vars for timestep 10: 0.00016702999999999857 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 11: 6.94749999999994e-05 (sec.)
01
	Time to write vars for timestep 11: 0.00016750499999999835 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 12: 6.988800000000406e-05 (sec.)
01
	Time to write vars for timestep 12: 0.00016726999999999714 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 13: 7.062599999999725e-05 (sec.)
01
	Time to write vars for timestep 13: 0.0001674990000000015 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 14: 6.912599999999575e-05 (sec.)
01
	Time to write vars for timestep 14: 0.00016701499999999952 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 15: 6.990499999999511e-05 (sec.)
01
	Time to write vars for timestep 15: 0.00016883699999999807 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 16: 6.995800000000191e-05 (sec.)
01
	Time to write vars for timestep 16: 0.00017681199999999841 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 17: 6.894699999999976e-05 (sec.)
01
	Time to write vars for timestep 17: 0.0001689830000000045 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 18: 6.941400000000375e-05 (sec.)
01
	Time to write vars for timestep 18: 0.00016659499999999855 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 19: 6.878700000000071e-05 (sec.)
01
	Time to write vars for timestep 19: 0.00016823700000000164 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 20: 7.367699999999422e-05 (sec.)
01
	Time to write vars for timestep 20: 0.00016247099999999737 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 21: 8.35620000000023e-05 (sec.)
01
	Time to write vars for timestep 21: 0.00016191999999999596 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 22: 8.198300000000075e-05 (sec.)
01
	Time to write vars for timestep 22: 0.0001648409999999989 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 23: 8.249200000000345e-05 (sec.)
01
	Time to write vars for timestep 23: 0.00016439399999999826 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 24: 8.413100000000118e-05 (sec.)
01
	Time to write vars for timestep 24: 0.00015698599999999785 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 25: 7.465899999999775e-05 (sec.)
01
	Time to write vars for timestep 25: 0.00013938099999999398 (sec.)
Reading 1 element variables...
Reading 6 nodal variables...
	Time to read  vars for timestep 26: 7.586400000000187e-05 (sec.)
01
	Time to write vars for timestep 26: 0.00014353199999999483 (sec.)
Load restart data time: 0.010998142999999995 (sec.)

Write of parallel exodus complete
The average run time was: 0.062260s
...nem_spread successful execution
DECOMP Successful Execution
Mesh Name: initial_guess_prune.exo
Reading in input Mesh...
PerceptMesh:: opening initial_guess_prune.exo
PerceptMesh:: opening lbracket3D.exo
Beginning Transfer
Applying Transfer
Pruning mesh. 

Ensuring that the pruned mesh is not disjoint.


Returning 1 non-disjoint mesh region.

Total # of elements after pruning: 8346

Done pruning mesh. 
ZOLTAN Load balancing method = 3 (RCB)
Reblance::rebalance_dependent_entities rank_to_reb= ELEMENT_RANK dep_rank = NODE_RANK
Reblance::rebalance_dependent_entities rank_to_reb= ELEMENT_RANK dep_rank = EDGE_RANK
Reblance::rebalance_dependent_entities rank_to_reb= ELEMENT_RANK dep_rank = FACE_RANK
Reblance::rebalance_dependent_entities rank_to_reb= ELEMENT_RANK dep_rank = RANK_4
Saving mesh tmp_file_name_0.e ... done
PerceptMesh:: opening tmp_file_name_0.e
Beginning Transfer
Applying Transfer
Pruning mesh. 

Ensuring that the pruned mesh is not disjoint.


Returning 1 non-disjoint mesh region.

Total # of elements after pruning: 62204

Done pruning mesh. 
Writing output mesh..
Saving mesh pruned_mesh.exo ... done
Done writing output mesh..
epu --  E Pluribus Unum
	(Out of Many One -- see http://www.greatseal.com/mottoes/unum.html)
	ExodusII Parallel Unification Program
	(Version: 6.07) Modified: 2023/05/17
	Parallel Capability Not Enabled.

The following options were determined automatically:
	 basename = 'pruned_mesh'
	-processor_count 2
	-extension exo
	-Root_directory /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_3D

[0] Input(0): '/projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_3D/pruned_mesh.exo.2.0'
...
[0] Input(1): '/projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_PruneRefine_3D/pruned_mesh.exo.2.1'

IO Word sizes: 8 bytes floating point and 4 bytes integer.

**** READ LOCAL (GLOBAL) INFO ****
Node map is not contiguous.
Finished reading/writing Global Info


**** GET BLOCK INFORMATION (INCL. ELEMENT ATTRIBUTES) ****
Global block count = 1

Getting element block info.
Element id map is not contiguous.


**** GET EDGE BLOCK INFORMATION (INCL. ELEMENT ATTRIBUTES) ****
Global edge block count = 0


**** GET FACE BLOCK INFORMATION (INCL. ELEMENT ATTRIBUTES) ****
Global face block count = 0

**** GET SIDE SETS *****

**** GET NODE SETS *****

**** BEGIN WRITING OUTPUT FILE *****
[0] Output:   './pruned_mesh.exo'
IO Word sizes: 8 bytes floating point and 4 bytes integer.
 Title: 

 Number of coordinates per node  =               3
 Number of nodes                 =          13,219
 Number of elements              =          62,204
 Number of element blocks        =               1
 Number of assemblies            =               0

 Number of nodal point sets      =               1
 Number of element side sets     =               2

 Number of edge blocks           =               0
 Number of face blocks           =               0

Writing global node number map...
Writing out master global elements information...

Reading and Writing element connectivity & attributes


Reading and Writing edge connectivity & attributes


Reading and Writing face connectivity & attributes



**** GET COORDINATE INFO ****
Wrote coordinate names...
Wrote coordinate information...

**** GET VARIABLE INFORMATION AND NAMES ****
Found 1 nodal variables.
	control  

Found 1 element variables.
	proc_rank  


**** GET TRANSIENT NODAL, GLOBAL, AND ELEMENT DATA VALUES ****

Number of time steps on input databases = 1

	Transferring step 1 to step 1 by 1
Wrote step      1, time 0.0000e+00		[100.0%, Elapsed=0.746ms, ETA=0s]    

Total Execution Time = 0.01 seconds, Maximum memory = 18 MiBytes.
******* END *******

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        2.197495e+02   3.300785e+01   0.000000e+00   1.000000e+00  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        1.766272e+03   3.966310e+02   0.000000e+00   4.499433e-01   1.546523e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        9.740594e+01   1.752485e+01   0.000000e+00   4.329723e-01   1.668867e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        5.017116e+02   1.203315e+02   0.000000e+00   4.932288e-01   4.043057e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        2.292256e+01   3.400575e+00   0.000000e+00   4.999874e-01   4.787891e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        5.784135e+01   1.778824e+01   0.000000e+00   4.454540e-01   3.491879e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        1.933039e+01   4.097215e+00   0.000000e+00   3.175050e-01   3.851097e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        1.918576e+01   2.947646e+00   0.000000e+00   2.371749e-01   1.446257e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        2.302700e+01   6.346814e+00   0.000000e+00   2.666804e-01   3.841242e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        1.577612e+01   1.730914e+00   0.000000e+00   4.999787e-01   7.250878e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        1.455514e+01   1.922957e+00   0.000000e+00   3.745497e-01   1.220983e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        1.344528e+01   1.344092e+00   0.000000e+00   2.404188e-01   1.109859e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        1.286600e+01   1.592652e+00   0.000000e+00   2.094557e-01   5.792852e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        1.225611e+01   1.463754e+00   0.000000e+00   2.094544e-01   6.098900e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        1.176095e+01   1.557877e+00   0.000000e+00   1.948167e-01   4.951527e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        1.131987e+01   1.613167e+00   0.000000e+00   1.715550e-01   4.410824e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        1.094422e+01   1.618820e+00   0.000000e+00   2.044349e-01   3.756517e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        1.065757e+01   1.648610e+00   0.000000e+00   1.619667e-01   2.866486e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        1.044537e+01   1.648715e+00   0.000000e+00   1.686634e-01   2.122040e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        1.025717e+01   1.631537e+00   0.000000e+00   2.570883e-01   1.881995e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        3.128668e+01   3.456590e+00   0.000000e+00   2.568072e-01   2.102951e+01

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_PruneRefine_3D/Analyze_PruneRefine_3D.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_PruneRefine_3D/Analyze_PruneRefine_3D.ref.exo
<end of output>
Test time =  79.00 sec
----------------------------------------------------------
Test Passed.
"Analyze_PruneRefine_3D" end time: May 03 03:26 MDT
"Analyze_PruneRefine_3D" time elapsed: 00:01:18
----------------------------------------------------------

11/64 Testing: Analyze_LocalConstraint_3D
11/64 Test: Analyze_LocalConstraint_3D
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_LocalConstraint_3D/mpirun.source" "-DTEST_NAME=Analyze_LocalConstraint_3D" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_LocalConstraint_3D" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_LocalConstraint_3D
"Analyze_LocalConstraint_3D" start time: May 03 03:26 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator input_deck.i
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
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
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_LocalConstraint_3D/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        1.075743e+02   2.568487e+01   0.000000e+00   1.000000e+00  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        4.562980e+02   2.462956e+02   0.000000e+00   4.499941e-01   3.487236e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        6.163683e+01   1.746317e+01   0.000000e+00   4.499837e-01   3.946612e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        7.440933e+01   3.974072e+01   0.000000e+00   4.999467e-01   1.277250e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        2.074061e+01   6.786759e+00   0.000000e+00   4.999988e-01   5.366872e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        3.511971e+01   1.059896e+01   0.000000e+00   4.535464e-01   1.437910e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        2.168465e+01   4.833449e+00   0.000000e+00   3.175121e-01   1.343506e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        1.781302e+01   6.026615e+00   0.000000e+00   2.222421e-01   3.871628e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        1.203270e+01   2.786262e+00   0.000000e+00   4.163923e-01   5.780326e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        9.344754e+00   3.260262e+00   0.000000e+00   3.142127e-01   2.687944e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        1.305391e+01   3.331336e+00   0.000000e+00   2.240390e-01   3.709161e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        1.177826e+01   3.203456e+00   0.000000e+00   2.461578e-01   1.275653e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        1.132093e+01   2.972903e+00   0.000000e+00   1.881561e-01   4.573338e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        1.072229e+01   3.048086e+00   0.000000e+00   1.834542e-01   5.986350e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        1.028970e+01   2.746353e+00   0.000000e+00   2.647586e-01   4.325971e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        1.345205e+01   3.894747e+00   0.000000e+00   1.896907e-01   3.162350e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        1.310793e+01   3.399889e+00   0.000000e+00   2.061052e-01   3.441161e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        1.293308e+01   3.881670e+00   0.000000e+00   1.826077e-01   1.748524e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        1.272071e+01   3.624648e+00   0.000000e+00   2.581494e-01   2.123659e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        1.252113e+01   3.827151e+00   0.000000e+00   2.522143e-01   1.995795e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        1.575432e+01   4.810925e+00   0.000000e+00   2.135586e-01   3.233187e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
21        22        1.560888e+01   4.659056e+00   0.000000e+00   1.588169e-01   1.454431e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
22        23        1.551150e+01   4.745325e+00   0.000000e+00   1.481762e-01   9.738029e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
23        24        1.542235e+01   4.585685e+00   0.000000e+00   1.277377e-01   8.914279e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
24        25        1.534333e+01   4.775611e+00   0.000000e+00   1.448498e-01   7.902395e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
25        26        1.876711e+01   5.639092e+00   0.000000e+00   1.847735e-01   3.423782e+00

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_LocalConstraint_3D/Analyze_LocalConstraint_3D.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_LocalConstraint_3D/Analyze_LocalConstraint_3D.ref.exo
<end of output>
Test time =  13.94 sec
----------------------------------------------------------
Test Passed.
"Analyze_LocalConstraint_3D" end time: May 03 03:26 MDT
"Analyze_LocalConstraint_3D" time elapsed: 00:00:13
----------------------------------------------------------

12/64 Testing: Analyze_CompMin3D_2Load_OC
12/64 Test: Analyze_CompMin3D_2Load_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_2Load_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2Load_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_2Load_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_2Load_OC
"Analyze_CompMin3D_2Load_OC" start time: May 03 03:26 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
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
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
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
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_2Load_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_2Load_OC/Analyze_CompMin3D_2Load_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_2Load_OC/Analyze_CompMin3D_2Load_OC.ref.exo
<end of output>
Test time =  40.05 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_2Load_OC" end time: May 03 03:27 MDT
"Analyze_CompMin3D_2Load_OC" time elapsed: 00:00:40
----------------------------------------------------------

13/64 Testing: Analyze_CompMin3D_MultiBlock_OC
13/64 Test: Analyze_CompMin3D_MultiBlock_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_MultiBlock_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_MultiBlock_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_MultiBlock_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_MultiBlock_OC
"Analyze_CompMin3D_MultiBlock_OC" start time: May 03 03:27 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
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
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_MultiBlock_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_MultiBlock_OC/Analyze_CompMin3D_MultiBlock_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_MultiBlock_OC/Analyze_CompMin3D_MultiBlock_OC.ref.exo
<end of output>
Test time =   7.18 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_MultiBlock_OC" end time: May 03 03:27 MDT
"Analyze_CompMin3D_MultiBlock_OC" time elapsed: 00:00:07
----------------------------------------------------------

14/64 Testing: Analyze_CompMin3D_Orthotropic_OC
14/64 Test: Analyze_CompMin3D_Orthotropic_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_Orthotropic_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_Orthotropic_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_Orthotropic_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_Orthotropic_OC
"Analyze_CompMin3D_Orthotropic_OC" start time: May 03 03:27 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "2.0" for parameter "filter_radius_scale" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_Orthotropic_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_Orthotropic_OC/Analyze_CompMin3D_Orthotropic_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_Orthotropic_OC/Analyze_CompMin3D_Orthotropic_OC.ref.exo
<end of output>
Test time =  52.39 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_Orthotropic_OC" end time: May 03 03:28 MDT
"Analyze_CompMin3D_Orthotropic_OC" time elapsed: 00:00:52
----------------------------------------------------------

15/64 Testing: Analyze_CompMin3D_2_constraints_MMA
15/64 Test: Analyze_CompMin3D_2_constraints_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_2_constraints_MMA/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2_constraints_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_2_constraints_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_2_constraints_MMA
"Analyze_CompMin3D_2_constraints_MMA" start time: May 03 03:28 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_heaviside_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_2_constraints_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
0         1        3.022571e+00   2.347918e-01  -7.838449e-03   4.953282e+00   4.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
1         2        3.557528e+00   3.322176e-01  -3.056164e-02   1.458796e+00   2.000000e-01   5.349565e-01

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
2         3        4.339953e+00   4.866243e-01  -1.858602e-02   2.904921e-01   2.000000e-01   7.824258e-01

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
3         4        2.859283e+00   2.356866e-01  -1.366003e-02   3.472481e-02   1.999959e-01   1.480670e+00

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
4         5        2.051473e+00   1.387537e-01  -7.201002e-03   8.852926e-03   1.999693e-01   8.078104e-01

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
5         6        1.704670e+00   1.046857e-01  -4.183710e-03  -2.181088e-03   1.887753e-01   3.468025e-01

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
6         7        1.512808e+00   8.681606e-02  -2.108571e-03  -3.284001e-03   1.625166e-01   1.918616e-01

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
7         8        1.391962e+00   7.636031e-02  -1.599100e-03  -3.824765e-03   1.740000e-01   1.208469e-01

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
8         9        1.294935e+00   6.792362e-02  -1.473721e-03  -5.517564e-03   1.971147e-01   9.702653e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
9        10        1.202072e+00   5.999236e-02  -1.515847e-03  -6.452101e-03   1.996603e-01   9.286285e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
10        11        1.117831e+00   5.305708e-02  -1.495017e-03  -5.690317e-03   1.998732e-01   8.424085e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
11        12        1.048989e+00   4.747626e-02  -1.360353e-03  -5.022788e-03   1.998914e-01   6.884277e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
12        13        9.928166e-01   4.303610e-02  -1.283825e-03  -4.789244e-03   1.998813e-01   5.617189e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
13        14        9.436571e-01   3.923554e-02  -1.263758e-03  -5.005294e-03   1.998872e-01   4.915949e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
14        15        8.983155e-01   3.583040e-02  -1.287011e-03  -6.876604e-03   1.998904e-01   4.534167e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
15        16        8.553517e-01   3.287221e-02  -1.278037e-03  -7.447530e-03   1.998879e-01   4.296380e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
16        17        8.181531e-01   3.040634e-02  -1.252011e-03  -6.967965e-03   1.998848e-01   3.719853e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
17        18        7.863433e-01   2.849641e-02  -1.116787e-03  -6.799662e-03   1.999012e-01   3.180988e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
18        19        7.606221e-01   2.698557e-02  -9.507669e-04  -5.838534e-03   1.998975e-01   2.572118e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
19        20        7.405887e-01   2.591647e-02  -7.655411e-04  -4.418172e-03   1.998920e-01   2.003341e-02

Iter   F-count          F(X)        Norm(F')         H1(X)          H2(X)        abs(dX)        abs(dF)
20        21        7.257470e-01   2.510720e-02  -5.973381e-04  -1.185098e-03   1.999349e-01   1.484170e-02

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_2_constraints_MMA/Analyze_CompMin3D_2_constraints_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_2_constraints_MMA/Analyze_CompMin3D_2_constraints_MMA.ref.exo
<end of output>
Test time = 228.31 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_2_constraints_MMA" end time: May 03 03:32 MDT
"Analyze_CompMin3D_2_constraints_MMA" time elapsed: 00:03:48
----------------------------------------------------------

16/64 Testing: Analyze_CompMin3D_2Loads_1Performer_OC
16/64 Test: Analyze_CompMin3D_2Loads_1Performer_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_2Loads_1Performer_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2Loads_1Performer_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_2Loads_1Performer_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_2Loads_1Performer_OC
"Analyze_CompMin3D_2Loads_1Performer_OC" start time: May 03 03:32 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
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
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_CompMin3D_2Loads_1Performer_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_2Loads_1Performer_OC/Analyze_CompMin3D_2Loads_1Performer_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_CompMin3D_2Loads_1Performer_OC/Analyze_CompMin3D_2Loads_1Performer_OC.ref.exo
<end of output>
Test time =   7.41 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_2Loads_1Performer_OC" end time: May 03 03:32 MDT
"Analyze_CompMin3D_2Loads_1Performer_OC" time elapsed: 00:00:07
----------------------------------------------------------

17/64 Testing: Analyze_DisplacementCriterion_MMA
17/64 Test: Analyze_DisplacementCriterion_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_DisplacementCriterion_MMA/mpirun.source" "-DTEST_NAME=Analyze_DisplacementCriterion_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_DisplacementCriterion_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_DisplacementCriterion_MMA
"Analyze_DisplacementCriterion_MMA" start time: May 03 03:32 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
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
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "2.0" for parameter "filter_radius_scale" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "initial_density_value" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_DisplacementCriterion_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        3.000000e+01   3.524067e-01   7.192815e-01   5.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        2.684812e+01   3.524067e-01   1.376401e-01   2.932482e-01   3.151882e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        2.514230e+01   3.524067e-01  -6.908329e-03   2.526365e-01   1.705822e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.349306e+01   3.524067e-01  -2.347729e-02   2.714998e-01   1.649231e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        2.244923e+01   3.524067e-01  -1.794410e-02   2.220343e-01   1.043836e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        2.162508e+01   3.524067e-01  -1.772233e-02   2.283929e-01   8.241439e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        2.091006e+01   3.524067e-01  -1.927892e-02   2.365359e-01   7.150274e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        2.005837e+01   3.524067e-01  -4.389220e-02   2.321342e-01   8.516892e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        1.861787e+01   3.524067e-01  -5.691543e-02   2.587943e-01   1.440499e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        1.703451e+01   3.524067e-01  -4.826507e-02   2.589586e-01   1.583356e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        1.566933e+01   3.524067e-01  -4.241440e-02   2.888777e-01   1.365183e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        1.466157e+01   3.524067e-01  -2.720487e-02   2.707663e-01   1.007758e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        1.400382e+01   3.524067e-01  -1.483966e-02   2.020018e-01   6.577495e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        1.364652e+01   3.524067e-01  -4.555357e-03   1.128766e-01   3.573045e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        1.348934e+01   3.524067e-01  -1.108280e-03   6.052527e-02   1.571762e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        1.340848e+01   3.524067e-01  -3.378005e-04   4.330446e-02   8.086519e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        1.334565e+01   3.524067e-01  -2.119507e-04   3.951109e-02   6.282425e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        1.328560e+01   3.524067e-01  -1.853034e-04   4.136838e-02   6.005341e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        1.322633e+01   3.524067e-01  -1.888441e-04   3.262306e-02   5.926750e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        1.316127e+01   3.524067e-01  -1.934045e-04   4.033919e-02   6.506740e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        1.309535e+01   3.524067e-01  -2.175990e-04   4.523740e-02   6.591905e-02

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_DisplacementCriterion_MMA/Analyze_DisplacementCriterion_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_DisplacementCriterion_MMA/Analyze_DisplacementCriterion_MMA.ref.exo
<end of output>
Test time = 522.95 sec
----------------------------------------------------------
Test Passed.
"Analyze_DisplacementCriterion_MMA" end time: May 03 03:40 MDT
"Analyze_DisplacementCriterion_MMA" time elapsed: 00:08:42
----------------------------------------------------------

18/64 Testing: Analyze_FixedBlocks_NoEnforceBounds_OC
18/64 Test: Analyze_FixedBlocks_NoEnforceBounds_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_FixedBlocks_NoEnforceBounds_OC/mpirun.source" "-DTEST_NAME=Analyze_FixedBlocks_NoEnforceBounds_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator FixedBlocks.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_FixedBlocks_NoEnforceBounds_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_FixedBlocks_NoEnforceBounds_OC
"Analyze_FixedBlocks_NoEnforceBounds_OC" start time: May 03 03:40 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator FixedBlocks.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "initial_density_value" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_FixedBlocks_NoEnforceBounds_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Operation: (platomain_1) Design Volume
Operation: (platomain_1) Initialize Field
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Compute Lower Bounds
Operation: (platomain_1) Compute Upper Bounds
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_FixedBlocks_NoEnforceBounds_OC/Analyze_FixedBlocks_NoEnforceBounds_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_FixedBlocks_NoEnforceBounds_OC/Analyze_FixedBlocks_NoEnforceBounds_OC.ref.exo
<end of output>
Test time = 132.95 sec
----------------------------------------------------------
Test Passed.
"Analyze_FixedBlocks_NoEnforceBounds_OC" end time: May 03 03:43 MDT
"Analyze_FixedBlocks_NoEnforceBounds_OC" time elapsed: 00:02:12
----------------------------------------------------------

19/64 Testing: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/64 Test: Analyze_FixedBlocks_DefaultEnforceBounds_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_FixedBlocks_DefaultEnforceBounds_OC/mpirun.source" "-DTEST_NAME=Analyze_FixedBlocks_DefaultEnforceBounds_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator FixedBlocks.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_FixedBlocks_DefaultEnforceBounds_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_FixedBlocks_DefaultEnforceBounds_OC
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" start time: May 03 03:43 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator FixedBlocks.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "isosurface_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "initial_density_value" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_FixedBlocks_DefaultEnforceBounds_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Operation: (platomain_1) Design Volume
Operation: (platomain_1) Initialize Field
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Compute Lower Bounds
Operation: (platomain_1) Compute Upper Bounds
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_FixedBlocks_DefaultEnforceBounds_OC/Analyze_FixedBlocks_DefaultEnforceBounds_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_FixedBlocks_DefaultEnforceBounds_OC/Analyze_FixedBlocks_DefaultEnforceBounds_OC.ref.exo
<end of output>
Test time = 133.59 sec
----------------------------------------------------------
Test Passed.
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" end time: May 03 03:45 MDT
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" time elapsed: 00:02:13
----------------------------------------------------------

20/64 Testing: Analyze_Helmholtz3D_Projection_OC
20/64 Test: Analyze_Helmholtz3D_Projection_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Helmholtz3D_Projection_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_Projection_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Helmholtz3D_Projection_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Helmholtz3D_Projection_OC
"Analyze_Helmholtz3D_Projection_OC" start time: May 03 03:45 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_service" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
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
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Helmholtz3D_Projection_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Helmholtz3D_Projection_OC/Analyze_Helmholtz3D_Projection_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Helmholtz3D_Projection_OC/Analyze_Helmholtz3D_Projection_OC.ref.exo
<end of output>
Test time =  19.36 sec
----------------------------------------------------------
Test Passed.
"Analyze_Helmholtz3D_Projection_OC" end time: May 03 03:45 MDT
"Analyze_Helmholtz3D_Projection_OC" time elapsed: 00:00:19
----------------------------------------------------------

21/64 Testing: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/64 Test: Analyze_Helmholtz3D_SurfaceLengthScale_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_SurfaceLengthScale_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_OC
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" start time: May 03 03:45 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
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
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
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
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_OC/Analyze_Helmholtz3D_SurfaceLengthScale_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_OC/Analyze_Helmholtz3D_SurfaceLengthScale_OC.ref.exo
<end of output>
Test time = 291.51 sec
----------------------------------------------------------
Test Passed.
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" end time: May 03 03:50 MDT
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" time elapsed: 00:04:51
----------------------------------------------------------

22/64 Testing: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/64 Test: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" start time: May 03 03:50 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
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
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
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
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC.ref.exo
<end of output>
Test time = 185.58 sec
----------------------------------------------------------
Test Passed.
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" end time: May 03 03:53 MDT
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" time elapsed: 00:03:05
----------------------------------------------------------

23/64 Testing: Analyze_Thermal_Opt_MMA
23/64 Test: Analyze_Thermal_Opt_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Thermal_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Thermal_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Thermal_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Thermal_Opt_MMA
"Analyze_Thermal_Opt_MMA" start time: May 03 03:53 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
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
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Thermal_Opt_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        1.666205e+03   3.381591e+02  -6.078471e-15   2.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        6.705365e+02   9.407438e+01   9.321645e-03   8.000000e-01   9.956684e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        4.032227e+02   4.627689e+01  -1.640712e-02   3.056309e-01   2.673138e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.103935e+02   1.923251e+01  -1.427942e-02   2.653003e-01   1.928292e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        1.287898e+02   1.021007e+01  -1.288800e-02   2.881776e-01   8.160369e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        9.297109e+01   7.118785e+00  -1.009045e-02   2.525482e-01   3.581873e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        8.037308e+01   6.012140e+00  -4.829263e-03   2.491443e-01   1.259801e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        7.534636e+01   5.454078e+00  -2.717898e-03   2.151037e-01   5.026721e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        7.261433e+01   5.103938e+00  -1.639056e-03   2.198858e-01   2.732029e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        7.101364e+01   4.884630e+00  -9.717682e-04   2.252594e-01   1.600689e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        7.010486e+01   4.751361e+00  -5.824144e-04   2.096773e-01   9.087819e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        6.957849e+01   4.667292e+00  -3.630854e-04   2.249686e-01   5.263668e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        6.925083e+01   4.611994e+00  -2.485358e-04   2.266419e-01   3.276635e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        6.903174e+01   4.571430e+00  -1.738005e-04   2.280248e-01   2.190910e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        6.889280e+01   4.543690e+00  -1.059577e-04   2.196967e-01   1.389398e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        6.880578e+01   4.523091e+00  -7.899624e-05   2.210240e-01   8.701222e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        6.874169e+01   4.507561e+00  -6.094266e-05   2.138227e-01   6.409547e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        6.868646e+01   4.494728e+00  -5.084920e-05   2.555941e-01   5.523155e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        6.863878e+01   4.483468e+00  -3.989838e-05   2.458259e-01   4.767807e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        6.859728e+01   4.474421e+00  -3.706775e-05   3.752416e-01   4.150276e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        6.855535e+01   4.466738e+00  -3.315029e-05   3.910544e-01   4.192876e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
21        22        6.851766e+01   4.460491e+00  -2.727558e-05   4.037443e-01   3.768231e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
22        23        6.848371e+01   4.455092e+00  -2.368299e-05   4.979334e-01   3.395944e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
23        24        6.845011e+01   4.450128e+00  -2.229951e-05   4.191651e-01   3.360023e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
24        25        6.841643e+01   4.445536e+00  -1.951712e-05   3.882191e-01   3.367315e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
25        26        6.838493e+01   4.441952e+00  -1.748057e-05   4.065159e-01   3.149704e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
26        27        6.835559e+01   4.439038e+00  -1.582556e-05   4.989072e-01   2.934295e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
27        28        6.832970e+01   4.435964e+00  -1.395400e-05   4.762293e-01   2.588994e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
28        29        6.830447e+01   4.433233e+00  -1.246214e-05   4.731831e-01   2.523535e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
29        30        6.828049e+01   4.430788e+00  -1.165683e-05   3.764589e-01   2.397928e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
30        31        6.825149e+01   4.428255e+00  -1.421127e-05   4.960027e-01   2.899654e-02

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Thermal_Opt_MMA/Analyze_Thermal_Opt_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Thermal_Opt_MMA/Analyze_Thermal_Opt_MMA.ref.exo
<end of output>
Test time =  37.15 sec
----------------------------------------------------------
Test Passed.
"Analyze_Thermal_Opt_MMA" end time: May 03 03:54 MDT
"Analyze_Thermal_Opt_MMA" time elapsed: 00:00:37
----------------------------------------------------------

24/64 Testing: Analyze_Tmech_Opt_MMA
24/64 Test: Analyze_Tmech_Opt_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Tmech_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Tmech_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Tmech_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Tmech_Opt_MMA
"Analyze_Tmech_Opt_MMA" start time: May 03 03:54 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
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
INFO: Using default value of "uniform" for parameter "initialize_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Tmech_Opt_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        1.696805e+01   2.984103e+00  -6.078471e-15   2.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        7.113206e+00   8.151998e-01   1.022829e-02   8.000000e-01   9.854846e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        4.291736e+00   4.349912e-01  -1.726395e-02   2.551721e-01   2.821469e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.381939e+00   1.996684e-01  -1.326349e-02   2.249009e-01   1.909798e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        1.603775e+00   1.175349e-01  -8.521274e-03   2.322507e-01   7.781640e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        1.218996e+00   8.186091e-02  -6.454115e-03   2.127477e-01   3.847787e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        1.030620e+00   6.562360e-02  -4.078602e-03   2.309889e-01   1.883760e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        9.370445e-01   5.801538e-02  -2.566756e-03   2.068586e-01   9.357555e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        8.856698e-01   5.415126e-02  -1.599225e-03   2.045292e-01   5.137468e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        8.554811e-01   5.176949e-02  -1.114430e-03   2.187580e-01   3.018876e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        8.378129e-01   5.027783e-02  -7.304729e-04   2.137841e-01   1.766812e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        8.279585e-01   4.932713e-02  -4.594300e-04   2.190431e-01   9.854469e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        8.228689e-01   4.878311e-02  -2.603845e-04   2.098154e-01   5.089576e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        8.200057e-01   4.845600e-02  -1.728247e-04   2.110842e-01   2.863165e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        8.179351e-01   4.821381e-02  -1.151351e-04   1.903635e-01   2.070684e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        8.164993e-01   4.803603e-02  -8.545588e-05   1.712793e-01   1.435781e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        8.155263e-01   4.790752e-02  -6.187472e-05   1.955261e-01   9.729328e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        8.149276e-01   4.781568e-02  -4.513957e-05   1.864341e-01   5.987557e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        8.145599e-01   4.774594e-02  -3.491938e-05   1.818746e-01   3.677062e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        8.143420e-01   4.769436e-02  -2.914117e-05   1.688296e-01   2.178378e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        8.142010e-01   4.765580e-02  -2.468973e-05   1.543691e-01   1.410094e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
21        22        8.140894e-01   4.762689e-02  -1.721734e-05   1.977098e-01   1.116503e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
22        23        8.139789e-01   4.760457e-02  -1.318826e-05   1.790572e-01   1.104999e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
23        24        8.138617e-01   4.758421e-02  -9.880036e-06   1.823329e-01   1.171435e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
24        25        8.137436e-01   4.756853e-02  -8.379816e-06   1.694717e-01   1.181431e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
25        26        8.136352e-01   4.755697e-02  -8.005827e-06   2.171685e-01   1.084251e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
26        27        8.135291e-01   4.754541e-02  -7.825886e-06   2.468517e-01   1.060619e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
27        28        8.134906e-01   4.753871e-02  -5.280604e-06   2.090688e-01   3.851630e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
28        29        8.134751e-01   4.753256e-02  -5.152263e-06   2.701496e-01   1.545454e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
29        30        8.134258e-01   4.752403e-02  -5.045973e-06   3.631208e-01   4.931964e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
30        31        8.133988e-01   4.751708e-02  -3.673601e-06   2.728096e-01   2.705990e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
31        32        8.133819e-01   4.751394e-02  -2.410470e-06   2.920356e-01   1.682377e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
32        33        8.133665e-01   4.751336e-02  -2.134173e-06   2.818678e-01   1.542018e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
33        34        8.133777e-01   4.751318e-02  -1.763694e-06   3.385119e-01   1.121545e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
34        35        8.134030e-01   4.751140e-02  -1.432213e-06   2.576472e-01   2.524715e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
35        36        8.134194e-01   4.750893e-02  -1.354158e-06   3.615439e-01   1.642646e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
36        37        8.134523e-01   4.751196e-02  -6.158999e-07   2.282542e-01   3.285891e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
37        38        8.134760e-01   4.751519e-02  -4.823134e-07   1.396031e-01   2.369040e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
38        39        8.134823e-01   4.751677e-02  -3.371342e-07   1.658774e-01   6.322551e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
39        40        8.134833e-01   4.751788e-02  -2.043413e-07   1.593925e-01   1.007454e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
40        41        8.134895e-01   4.751995e-02  -1.087071e-07   1.023199e-01   6.198124e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
41        42        8.134917e-01   4.752123e-02  -8.866239e-08   1.314437e-01   2.200533e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
42        43        8.134852e-01   4.752172e-02  -8.970256e-08   1.489853e-01   6.521125e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
43        44        8.134795e-01   4.752202e-02  -6.682772e-08   1.502139e-01   5.628855e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
44        45        8.134769e-01   4.752242e-02  -4.525470e-08   1.354510e-01   2.635216e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
45        46        8.134760e-01   4.752276e-02  -2.289941e-08   9.280778e-02   8.518995e-07

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
46        47        8.134762e-01   4.752305e-02  -1.017436e-08   6.847209e-02   1.617723e-07

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
47        48        8.134765e-01   4.752310e-02  -4.135300e-09   5.347517e-02   2.860830e-07

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
48        49        8.134777e-01   4.752335e-02   3.170449e-10   3.677639e-02   1.209588e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
49        50        8.134773e-01   4.752327e-02  -4.766023e-10   3.054155e-02   3.970285e-07

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
50        51        8.134772e-01   4.752323e-02   3.236490e-09   2.256222e-02   7.709934e-08

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Tmech_Opt_MMA/Analyze_Tmech_Opt_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Tmech_Opt_MMA/Analyze_Tmech_Opt_MMA.ref.exo
<end of output>
Test time = 900.28 sec
----------------------------------------------------------
Test Passed.
"Analyze_Tmech_Opt_MMA" end time: May 03 04:09 MDT
"Analyze_Tmech_Opt_MMA" time elapsed: 00:15:00
----------------------------------------------------------

25/64 Testing: Analyze_Tmech_PNorm_Opt_MMA
25/64 Test: Analyze_Tmech_PNorm_Opt_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Tmech_PNorm_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Tmech_PNorm_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Tmech_PNorm_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Tmech_PNorm_Opt_MMA
"Analyze_Tmech_PNorm_Opt_MMA" start time: May 03 04:09 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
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
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Tmech_PNorm_Opt_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        3.854792e+06   1.544109e+06  -6.078471e-15   2.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        3.710248e+06   5.999461e+05  -8.775179e-02   8.000000e-01   1.445443e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        2.652318e+06   2.020615e+05  -7.537084e-02   4.296566e-01   1.057930e+06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.203683e+06   1.384966e+05  -5.313466e-02   4.997684e-01   4.486351e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        2.134252e+06   2.446531e+05  -5.594983e-02   4.999830e-01   6.943084e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        2.062769e+06   2.204590e+05  -4.050572e-02   4.999834e-01   7.148290e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        1.913566e+06   1.940606e+05  -3.387078e-02   4.999947e-01   1.492032e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        1.835284e+06   2.008638e+05  -3.511422e-02   4.999948e-01   7.828176e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        1.817866e+06   2.283491e+05  -2.901867e-02   4.999965e-01   1.741879e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        1.636282e+06   1.237790e+05  -2.336489e-02   4.999968e-01   1.815836e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        1.544311e+06   1.320800e+05  -1.891624e-02   4.999983e-01   9.197078e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        1.508761e+06   1.022840e+05  -1.938714e-02   4.999916e-01   3.554994e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        1.430176e+06   1.172974e+05  -1.719447e-02   4.999933e-01   7.858514e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        1.395226e+06   9.589050e+04  -1.505470e-02   4.999947e-01   3.494980e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        1.312240e+06   9.262551e+04  -1.533986e-02   4.999885e-01   8.298626e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        1.200660e+06   6.439054e+04  -1.068796e-02   4.999919e-01   1.115801e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        1.096321e+06   5.575809e+04  -6.905197e-03   4.999577e-01   1.043394e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        1.014414e+06   5.188268e+04  -4.756848e-03   3.873845e-01   8.190671e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        9.481587e+05   4.715048e+04  -3.658141e-03   4.462890e-01   6.625518e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        8.936424e+05   4.492287e+04  -3.077630e-03   4.643572e-01   5.451632e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        8.450889e+05   4.266915e+04  -2.794899e-03   3.733000e-01   4.855346e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
21        22        8.025677e+05   4.189275e+04  -2.700422e-03   4.184020e-01   4.252119e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
22        23        7.775617e+05   5.264155e+04  -3.247165e-03   4.999330e-01   2.500607e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
23        24        7.461874e+05   4.323206e+04  -4.076514e-03   4.999933e-01   3.137422e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
24        25        7.161145e+05   4.426726e+04  -3.160684e-03   4.999354e-01   3.007290e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
25        26        6.941297e+05   4.103854e+04  -3.420796e-03   4.999881e-01   2.198484e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
26        27        6.722804e+05   4.309179e+04  -2.942324e-03   4.999120e-01   2.184930e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
27        28        6.481241e+05   3.586361e+04  -2.893219e-03   4.999528e-01   2.415635e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
28        29        6.249012e+05   3.547843e+04  -1.929172e-03   4.998661e-01   2.322284e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
29        30        6.052776e+05   3.330035e+04  -1.334865e-03   4.040479e-01   1.962362e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
30        31        5.901147e+05   3.278543e+04  -1.003899e-03   3.139541e-01   1.516292e+04

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Tmech_PNorm_Opt_MMA/Analyze_Tmech_PNorm_Opt_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Tmech_PNorm_Opt_MMA/Analyze_Tmech_PNorm_Opt_MMA.ref.exo
<end of output>
Test time = 548.67 sec
----------------------------------------------------------
Test Passed.
"Analyze_Tmech_PNorm_Opt_MMA" end time: May 03 04:18 MDT
"Analyze_Tmech_PNorm_Opt_MMA" time elapsed: 00:09:08
----------------------------------------------------------

26/64 Testing: Analyze_VolAvgTensile_MMA
26/64 Test: Analyze_VolAvgTensile_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_VolAvgTensile_MMA/mpirun.source" "-DTEST_NAME=Analyze_VolAvgTensile_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_VolAvgTensile_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_VolAvgTensile_MMA
"Analyze_VolAvgTensile_MMA" start time: May 03 04:18 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Parameter "filter_heaviside_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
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
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_VolAvgTensile_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        1.080048e+01   3.928770e+00  -1.355550e-02   3.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        5.977540e+00   1.729093e+00  -1.257327e-02   9.999953e-02   4.822942e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        3.726146e+00   9.251407e-01  -1.076632e-02   9.999897e-02   2.251394e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.470900e+00   5.409752e-01  -9.057983e-03   9.999866e-02   1.255246e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        1.955572e+00   3.971386e-01  -4.394499e-03   9.999824e-02   5.153275e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        1.657899e+00   3.186644e-01  -3.744971e-03   9.999782e-02   2.976727e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        1.414500e+00   2.548874e-01  -3.715772e-03   9.999788e-02   2.433998e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        1.205330e+00   2.020493e-01  -3.644235e-03   9.999808e-02   2.091699e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        1.076041e+00   1.660043e-01  -2.651132e-03   9.999753e-02   1.292888e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        1.005137e+00   1.474434e-01  -1.670633e-03   9.999765e-02   7.090397e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        9.663265e-01   1.378220e-01  -1.023654e-03   9.999723e-02   3.881045e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        9.429020e-01   1.322833e-01  -7.130595e-04   9.999734e-02   2.342456e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        9.260409e-01   1.283557e-01  -5.665911e-04   9.999675e-02   1.686111e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        9.132193e-01   1.252985e-01  -4.517077e-04   9.999420e-02   1.282155e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        9.032362e-01   1.228176e-01  -3.752919e-04   9.998646e-02   9.983155e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        8.949554e-01   1.207439e-01  -3.394485e-04   9.999023e-02   8.280745e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        8.880103e-01   1.190750e-01  -2.930271e-04   9.997337e-02   6.945127e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        8.826097e-01   1.178065e-01  -2.285629e-04   9.998550e-02   5.400541e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        8.782565e-01   1.167760e-01  -1.801166e-04   9.997178e-02   4.353205e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        8.744466e-01   1.158355e-01  -1.574732e-04   9.997557e-02   3.809979e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        8.532164e-01   1.036433e-01  -4.875750e-04   9.998418e-02   2.123012e-02

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_VolAvgTensile_MMA/Analyze_VolAvgTensile_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_VolAvgTensile_MMA/Analyze_VolAvgTensile_MMA.ref.exo
<end of output>
Test time =   7.04 sec
----------------------------------------------------------
Test Passed.
"Analyze_VolAvgTensile_MMA" end time: May 03 04:18 MDT
"Analyze_VolAvgTensile_MMA" time elapsed: 00:00:07
----------------------------------------------------------

27/64 Testing: Analyze_Thermomechanics_MMA_IPOPT
27/64 Test: Analyze_Thermomechanics_MMA_IPOPT
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Thermomechanics_MMA_IPOPT/mpirun.source" "-DTEST_NAME=Analyze_Thermomechanics_MMA_IPOPT" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Thermomechanics_MMA_IPOPT" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Thermomechanics_MMA_IPOPT
"Analyze_Thermomechanics_MMA_IPOPT" start time: May 03 04:18 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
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
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_Thermomechanics_MMA_IPOPT/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        2.705320e+01   3.021707e+00   0.000000e+00   5.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        1.719441e+01   1.390017e+00  -5.030576e-02   3.011430e-01   9.858785e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        1.110857e+01   7.698865e-01  -2.251107e-02   2.344889e-01   6.085842e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        8.827219e+00   5.869307e-01  -9.864236e-03   2.873759e-01   2.281353e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        8.016076e+00   5.175289e-01  -4.255851e-03   2.040012e-01   8.111431e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        7.649492e+00   4.855247e-01  -2.803529e-03   2.254064e-01   3.665834e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        7.434978e+00   4.664214e-01  -1.553243e-03   1.845269e-01   2.145145e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        7.295427e+00   4.545342e-01  -1.102700e-03   1.779262e-01   1.395512e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        7.191073e+00   4.459108e-01  -8.484776e-04   1.574387e-01   1.043533e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        7.084742e+00   4.371817e-01  -9.039840e-04   1.323150e-01   1.063310e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        6.918876e+00   4.235021e-01  -1.543124e-03   1.949826e-01   1.658665e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        6.616935e+00   4.010538e-01  -3.621327e-03   2.356861e-01   3.019406e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        6.270642e+00   3.781154e-01  -3.952378e-03   2.416156e-01   3.462938e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        5.989133e+00   3.598374e-01  -3.692349e-03   2.608370e-01   2.815088e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        5.784181e+00   3.460619e-01  -2.613176e-03   3.050484e-01   2.049518e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        5.651288e+00   3.366671e-01  -1.866949e-03   3.668478e-01   1.328926e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        5.565481e+00   3.297176e-01  -1.270944e-03   3.187218e-01   8.580698e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        5.512751e+00   3.247619e-01  -8.605527e-04   3.287700e-01   5.272998e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        5.479393e+00   3.208097e-01  -5.061973e-04   3.134166e-01   3.335798e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        5.457416e+00   3.179022e-01  -3.647669e-04   3.668969e-01   2.197749e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        5.440773e+00   3.154280e-01  -2.788849e-04   3.152616e-01   1.664274e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
21        22        5.427365e+00   3.134094e-01  -2.250813e-04   3.127864e-01   1.340856e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
22        23        5.416751e+00   3.117270e-01  -1.797367e-04   4.700444e-01   1.061332e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
23        24        5.407821e+00   3.102994e-01  -1.513776e-04   3.486725e-01   8.930668e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
24        25        5.400261e+00   3.090983e-01  -1.279075e-04   4.071210e-01   7.559100e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
25        26        5.393638e+00   3.080223e-01  -1.078934e-04   3.922690e-01   6.623145e-03

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Thermomechanics_MMA_IPOPT/Analyze_Thermomechanics_MMA_IPOPT.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_Thermomechanics_MMA_IPOPT/Analyze_Thermomechanics_MMA_IPOPT.ref.exo
<end of output>
Test time =  82.90 sec
----------------------------------------------------------
Test Passed.
"Analyze_Thermomechanics_MMA_IPOPT" end time: May 03 04:19 MDT
"Analyze_Thermomechanics_MMA_IPOPT" time elapsed: 00:01:22
----------------------------------------------------------

28/64 Testing: Analyze_MultiScenario
28/64 Test: Analyze_MultiScenario
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_MultiScenario/mpirun.source" "-DTEST_NAME=Analyze_MultiScenario" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_MultiScenario" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_MultiScenario
"Analyze_MultiScenario" start time: May 03 04:19 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator input_deck.i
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
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-4" for parameter "control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "norm_gradient_tolerance" because it was not set. Context: Optimization Parameters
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
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_MultiScenario/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_MultiScenario/Analyze_MultiScenario.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_MultiScenario/Analyze_MultiScenario.ref.exo
<end of output>
Test time = 173.05 sec
----------------------------------------------------------
Test Passed.
"Analyze_MultiScenario" end time: May 03 04:22 MDT
"Analyze_MultiScenario" time elapsed: 00:02:53
----------------------------------------------------------

29/64 Testing: Analyze_ParallelESP_MMA
29/64 Test: Analyze_ParallelESP_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_ParallelESP_MMA/mpirun.source" "-DXMLGEN_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/regression/Analyze_ParallelESP_MMA" "-DOUT_FILE=rocker_opt.csm" "-DGOLD_FILE=solution.csm.gold" "-DNUMDIFF_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-n6uqnrn33dc5b2cwxgkexyrfdgksocq7/bin/numdiff" "-DNUMDIFF_ABSOLUTE=FALSE" "-DNUMDIFF_TOLERANCE=1e-2" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgennumdifftest.cmake"
Directory: /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_ParallelESP_MMA
"Analyze_ParallelESP_MMA" start time: May 03 04:22 MDT
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-asqdpjc6e34nb3c4mjb5pkthd5qpdrby/bin/XMLGenerator plato_input_deck.i
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Setting the control_stagnation_tolerance parameter to -1. Explicitly set this value to something else if desired.
INFO: Setting the objective_stagnation_tolerance parameter to -1. Explicitly set this value to something else if desired.
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "update_problem_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "shape_procedure_output_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_ParallelESP_MMA/mpirun.source
source /projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_ParallelESP_MMA/mpirun.source
/projects/NT_Morph/morphormtests/build/enginetests/regression/Analyze_ParallelESP_MMA/mpirun.source: line 1: plato-cli: command not found
CMake Error at /projects/NT_Morph/morphormtests/base/config/runxmlgennumdifftest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.37 sec
----------------------------------------------------------
Test Failed.
"Analyze_ParallelESP_MMA" end time: May 03 04:22 MDT
"Analyze_ParallelESP_MMA" time elapsed: 00:00:00
----------------------------------------------------------

30/64 Testing: Elastic_Tet4_timing
30/64 Test: Elastic_Tet4_timing
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DANALYZE_EXECUTABLE=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ebjytgco5n46fedtc2xr64eoxrl3qjsl/bin/analyze" "-DCONFIG_FILE=input.xml" "-DRUN_TIME=3.0" "-DNUM_RUNS=2" "-P" "/projects/NT_Morph/morphormtests/tools/timer.cmake"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/regression/Elastic_Tet4
"Elastic_Tet4_timing" start time: May 03 04:22 MDT
Output:
----------------------------------------------------------
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"Elastic_Tet4_timing" end time: May 03 04:22 MDT
"Elastic_Tet4_timing" time elapsed: 00:00:00
----------------------------------------------------------

31/64 Testing: Elastic_Tet4_regression
31/64 Test: Elastic_Tet4_regression
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DANALYZE_EXECUTABLE=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ebjytgco5n46fedtc2xr64eoxrl3qjsl/bin/analyze" "-DCONFIG_FILE=input.xml" "-DOUTPUT_DATA=output_data" "-DGOLD_DATA=/projects/NT_Morph/morphormtests/analyzetests/regression/Elastic_Tet4/gold_data.exo" "-DDIFF_CONF=/projects/NT_Morph/morphormtests/analyzetests/regression/Elastic_Tet4/exo.diff" "-DDIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-P" "/projects/NT_Morph/morphormtests/tools/compare.cmake"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/regression/Elastic_Tet4
"Elastic_Tet4_regression" start time: May 03 04:22 MDT
Output:
----------------------------------------------------------
Teuchos::GlobalMPISession::GlobalMPISession(): started processor with name strallc and rank 0!
 Reading input File: input.xml

Running Analyze Version 0.0.0

Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Running Scenario with name: 'single_scenario_use_case' and ID: '1'

Summary: GraphTools (Metis)
===========================
  Time
             time for reordering:   0.436350 s

TachoSolver: Analyze Linear System
==================================
Summary: SymbolicFactorize
==========================
  Time
             time for symbolic factorization:                   0.022759 s
             time for allocation of supernode data structure:   0.627951 s
             time for additional calculations:                  0.000575 s
             total time spent:                                  0.651285 s

  Linear system A
             number of equations:                                 111042
             number of nonzeros:                                 4764438 ( 0.04 % )

  Factors U
             number of nonzeros:                                74780034 ( 0.30 % )
             number of subgraphs:                                      1
             number of supernodes:                                 15014
             height of supernodal tree:                               38
             number of leaf supernodes:                             4185
             max number of children in tree:                           3
             size of largest supernode:                             1614
             size of largest schur size:                            2975

  Memory
             memory used:                                         8.7938 MB
             peak memory used:                                  296.5985 MB

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools, Cholesky (SerialFactorization)
=====================================================
  Time
             time for copying A into supernodes:                0.067999 s
             time for numeric factorization:                    3.179379 s
             total time spent:                                  3.247378 s

  Memory
             memory used in factorization:                       639.796 MB
             peak memory used in factorization:                  707.343 MB

  FLOPs
             gflop   for numeric factorization:                  112.192 GFLOP
             gflop/s for numeric factorization:                   35.287 GFLOP/s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools, Cholesky (SerialSolve:   1)
==================================================
  Time
             time for extra work e.g.,copy rhs:                 0.000666 s
             time for numeric solve:                            0.111729 s
             total time spent:                                  0.112395 s
  Memory
             memory used in solve:                               639.796 MB

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.245522e-06	Residual norm: 3.174853e-02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.245522e-06	Residual norm: 1.684507e-14



REPORT: State data not provided by physics so no data will be output to file.
TachoSolver: Release
====================
Summary: NumericTools (Release)
===============================
  Memory
             memory used now:                                      0.000 MB
             peak memory used:                                   707.343 MB


   *****************************************************************
              EXODIFF	(Version: 3.26) Modified: 2023-05-01
              Authors:  Richard Drake, rrdrake@sandia.gov           
                        Greg Sjaardema, gdsjaar@sandia.gov          
              Run on    2024/05/03   04:22:58 MDT
   *****************************************************************

Reading first file ... 
Reading second file ... 
  FILE 1: /projects/NT_Morph/morphormtests/build/analyzetests/regression/Elastic_Tet4/output_data_scenario_id_1.exo
   Title: Analyze output
          Dim = 3, Nodes = 37014, Elements = 202560, Faces = 0, Edges = 0
          Element Blocks = 1, Face Blocks = 0, Edge Blocks = 0, Nodesets = 1, Sidesets = 1
    Vars: Global = 0, Nodal = 3, Element = 0, Face = 0, Edge = 0, Nodeset = 0, Sideset = 0, Times = 1

  FILE 2: /projects/NT_Morph/morphormtests/analyzetests/regression/Elastic_Tet4/gold_data.exo
   Title: cubit(soap.exo): 11/10/2021: 09:44:52
          Dim = 3, Nodes = 37014, Elements = 202560, Faces = 0, Edges = 0
          Element Blocks = 1, Face Blocks = 0, Edge Blocks = 0, Nodesets = 1, Sidesets = 1
    Vars: Global = 0, Nodal = 4, Element = 0, Face = 0, Edge = 0, Nodeset = 0, Sideset = 0, Times = 1

  COMMAND FILE: /projects/NT_Morph/morphormtests/analyzetests/regression/Elastic_Tet4/exo.diff


Nodal coordinates will be compared:
   ...             tol:    1e-05 (relative), floor:        0
Time step values will be compared:
   ...             tol:    1e-06 (relative), floor:        0
No Global variables on either file.
Nodal variables to be compared:
   displacement X  tol:    0.001 (relative), floor:    1e-09
   displacement Y          0.001 (relative),           1e-09
   displacement Z          0.001 (relative),           1e-09
No Element variables on either file.
No Element Attribute variables on either file.
No Nodeset variables on either file.
No Sideset variables on either file.
Sideset Distribution Factors will be compared:
   ...             tol:    1e-06 (relative), floor:        0
No Edgeblock variables on either file.
No Faceblock variables on either file.

  ==============================================================
   NOTE: All node and element ids are reported as global ids.

Sideset Distribution Factors:
  --------- Time step 1, 0.0000000e+00 ~ 0.0000000e+00, rel diff:  0.00000e+00 ---------
Nodal variables:

exodiff: Files are the same

<end of output>
Test time =   8.24 sec
----------------------------------------------------------
Test Passed.
"Elastic_Tet4_regression" end time: May 03 04:22 MDT
"Elastic_Tet4_regression" time elapsed: 00:00:08
----------------------------------------------------------

32/64 Testing: Elastic_Tri3_timing
32/64 Test: Elastic_Tri3_timing
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DANALYZE_EXECUTABLE=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ebjytgco5n46fedtc2xr64eoxrl3qjsl/bin/analyze" "-DCONFIG_FILE=input.xml" "-DRUN_TIME=3.0" "-DNUM_RUNS=2" "-P" "/projects/NT_Morph/morphormtests/tools/timer.cmake"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/regression/Elastic_Tri3
"Elastic_Tri3_timing" start time: May 03 04:22 MDT
Output:
----------------------------------------------------------
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"Elastic_Tri3_timing" end time: May 03 04:22 MDT
"Elastic_Tri3_timing" time elapsed: 00:00:00
----------------------------------------------------------

33/64 Testing: Elastic_Tri3_regression
33/64 Test: Elastic_Tri3_regression
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vr5jvc2wk3dhq2kggss7itj2gvmvmhky/bin/cmake" "-DANALYZE_EXECUTABLE=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ebjytgco5n46fedtc2xr64eoxrl3qjsl/bin/analyze" "-DCONFIG_FILE=input.xml" "-DOUTPUT_DATA=output_data" "-DGOLD_DATA=/projects/NT_Morph/morphormtests/analyzetests/regression/Elastic_Tri3/gold_data.exo" "-DDIFF_CONF=/projects/NT_Morph/morphormtests/analyzetests/regression/Elastic_Tri3/exo.diff" "-DDIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wfefjsxidtzva7mswaxo5zi3rpzi5xyc/bin/exodiff" "-P" "/projects/NT_Morph/morphormtests/tools/compare.cmake"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/regression/Elastic_Tri3
"Elastic_Tri3_regression" start time: May 03 04:22 MDT
Output:
----------------------------------------------------------
Teuchos::GlobalMPISession::GlobalMPISession(): started processor with name strallc and rank 0!
 Reading input File: input.xml

Running Analyze Version 0.0.0

Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Running Scenario with name: 'single_scenario_use_case' and ID: '1'

TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                    978

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.004485 s
             time for numeric factorization:                    0.013188 s
             total time spent:                                  0.017673 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000971 s
             total time spent:                                  0.000978 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 1.292892e+01	Residual norm: 2.207940e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 1.292892e+01	Residual norm: 7.959250e-15

TachoSolver: Release
====================

   *****************************************************************
              EXODIFF	(Version: 3.26) Modified: 2023-05-01
              Authors:  Richard Drake, rrdrake@sandia.gov           
                        Greg Sjaardema, gdsjaar@sandia.gov          
              Run on    2024/05/03   04:22:59 MDT
   *****************************************************************

Reading first file ... 
Reading second file ... 
  FILE 1: /projects/NT_Morph/morphormtests/build/analyzetests/regression/Elastic_Tri3/output_data_scenario_id_1.exo
   Title: Analyze output
          Dim = 2, Nodes = 489, Elements = 896, Faces = 0, Edges = 0
          Element Blocks = 1, Face Blocks = 0, Edge Blocks = 0, Nodesets = 1, Sidesets = 1
    Vars: Global = 0, Nodal = 3, Element = 7, Face = 0, Edge = 0, Nodeset = 0, Sideset = 0, Times = 1

  FILE 2: /projects/NT_Morph/morphormtests/analyzetests/regression/Elastic_Tri3/gold_data.exo
   Title: Analyze output
          Dim = 2, Nodes = 489, Elements = 896, Faces = 0, Edges = 0
          Element Blocks = 1, Face Blocks = 0, Edge Blocks = 0, Nodesets = 1, Sidesets = 1
    Vars: Global = 0, Nodal = 3, Element = 7, Face = 0, Edge = 0, Nodeset = 0, Sideset = 0, Times = 1

  COMMAND FILE: /projects/NT_Morph/morphormtests/analyzetests/regression/Elastic_Tri3/exo.diff


Nodal coordinates will be compared:
   ...             tol:    1e-05 (relative), floor:        0
Time step values will be compared:
   ...             tol:    1e-06 (relative), floor:        0
No Global variables on either file.
Nodal variables to be compared:
   displacement X  tol:   0.0001 (relative), floor:    1e-08
   displacement Y         0.0001 (relative),           1e-08
Element variables to be compared:
   vonmises        tol:   0.0001 (relative), floor:    1e-08
   strain XX              0.0001 (relative),           1e-08
   strain YY              0.0001 (relative),           1e-08
   strain XY              0.0001 (relative),           1e-08
   stress XX              0.0001 (relative),           1e-08
   stress YY              0.0001 (relative),           1e-08
   stress XY              0.0001 (relative),           1e-08
No Element Attribute variables on either file.
No Nodeset variables on either file.
No Sideset variables on either file.
Sideset Distribution Factors will be compared:
   ...             tol:    1e-06 (relative), floor:        0
No Edgeblock variables on either file.
No Faceblock variables on either file.

  ==============================================================
   NOTE: All node and element ids are reported as global ids.

Sideset Distribution Factors:
  --------- Time step 1, 0.0000000e+00 ~ 0.0000000e+00, rel diff:  0.00000e+00 ---------
Nodal variables:
Element variables:

exodiff: Files are the same

<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"Elastic_Tri3_regression" end time: May 03 04:22 MDT
"Elastic_Tri3_regression" time elapsed: 00:00:00
----------------------------------------------------------

34/64 Testing: runBLASUnitTests
34/64 Test: runBLASUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/BLASUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runBLASUnitTests" start time: May 03 04:22 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.14e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000125 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (4.59e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.53e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (1.04e-05 sec)
4. PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest ... [Passed] (0.0072 sec)
5. PlatoAnalyzeUnitTests_PlatoMathHelpers_copy_UnitTest ... [Passed] (0.00367 sec)
6. PlatoAnalyzeUnitTests_PlatoMathHelpers_scale_UnitTest ... [Passed] (0.00951 sec)
7. PlatoAnalyzeUnitTests_PlatoMathHelpers_update_UnitTest ... [Passed] (0.00295 sec)

Total Time: 0.0237 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runBLASUnitTests" end time: May 03 04:22 MDT
"runBLASUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

35/64 Testing: runPlatoMathHelpersUnitTests
35/64 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runPlatoMathHelpersUnitTests" start time: May 03 04:22 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 8.64e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest ... [Passed] (0.0141 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_Rect_UnitTest ... [Passed] (5.23e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_Rect2_UnitTest ... [Passed] (8.82e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_is_same_UnitTest ... [Passed] (3.79e-05 sec)
4. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect_UnitTest ... [Passed] (0.000278 sec)
5. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_1_UnitTest ... [Passed] (0.000133 sec)
6. PlatoAnalyzeUnitTests_PlatoMathHelpers_SortColumnEntries_UnitTest ... [Passed] (0.00999 sec)
7. PlatoAnalyzeUnitTests_PlatoMathHelpers_ToFromFull_UnitTest ... [Passed] (0.006 sec)
8. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_2_UnitTest ... [Passed] (0.000244 sec)
9. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMinusEqualsMatrix_UnitTest ... [Passed] (0.00392 sec)
10. PlatoAnalyzeUnitTests_PlatoMathHelpers_GetDataAsNonBlock_UnitTest ... [Passed] (1.95e-05 sec)
11. PlatoAnalyzeUnitTests_PlatoMathHelpers_RowSum_UnitTest ... [Passed] (8.52e-06 sec)
12. PlatoAnalyzeUnitTests_PlatoMathHelpers_InverseMultiply_1_UnitTest ... [Passed] (8.56e-06 sec)
13. PlatoAnalyzeUnitTests_PlatoMathHelpers_InverseMultiply_2_UnitTest ... [Passed] (6.96e-06 sec)
14. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbRowSummedInverseMultiply_UnitTest ... [Passed] (2.49e-05 sec)
15. PlatoAnalyzeUnitTests_PlatoMathHelpers_RowSummedInverseMultiply_UnitTest ... [Passed] (1.12e-05 sec)
16. PlatoAnalyzeUnitTests_PlatoMathHelpers_CondenseMatrix_1_UnitTest ... [Passed] (0.000183 sec)
17. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbMatrixMinusMatrix_1_UnitTest ... [Passed] (3.14e-05 sec)
18. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbMatrixMinusMatrix_2_UnitTest ... [Passed] (2.78e-05 sec)
19. PlatoAnalyzeUnitTests_PlatoMathHelpers_VectorTimesMatrixPlusVector_UnitTest ... [Passed] (1.45e-05 sec)
20. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMinusMatrix_1_UnitTest ... [Passed] (4.64e-05 sec)
21. PlatoAnalyzeUnitTests_PlatoMathHelpers_InvertLocalMatrices_UnitTest ... [Passed] (4.66e-05 sec)
22. PlatoAnalyzeUnitTests_PlatoMathHelpers_ConditionalExpression_UnitTest ... [Passed] (8.28e-06 sec)
23. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixTimesVectorPlusVector_UnitTest ... [Passed] (0.00458 sec)
24. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_3_UnitTest ... [Passed] (0.000162 sec)
25. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect2_UnitTest ... [Passed] (0.00019 sec)
26. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeBlockMatrix_UnitTest ... [Passed] (4.98e-05 sec)
27. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeNonBlockMatrix_UnitTest ... [Passed] (2.25e-05 sec)
28. PlatoAnalyzeUnitTests_PlatoMathHelpers_diagonalAveAbs_UnitTest ... [Passed] (2.79e-05 sec)
29. PlatoAnalyzeUnitTests_PlatoMathHelpers_shiftDiagonal_UnitTest ... [Passed] (0.0165 sec)
30. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeSymmetricMatrix_UnitTest ... [Passed] (0.00335 sec)

Total Time: 0.0605 sec

Summary: total = 31, run = 31, passed = 31, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathHelpersUnitTests" end time: May 03 04:22 MDT
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

36/64 Testing: runCrsMatrixUtilsUnitTests
36/64 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runCrsMatrixUtilsUnitTests" start time: May 03 04:22 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.94e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (1.16e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (4.82e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (2.95e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (2.49e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (4.15e-05 sec)

Total Time: 0.000217 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: May 03 04:22 MDT
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

37/64 Testing: runElementUnitTests
37/64 Test: runElementUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/ElementUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runElementUnitTests" start time: May 03 04:22 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.3e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (9.28e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (8.12e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (4.69e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.29e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (6.18e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (7.01e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (1.24e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (2.77e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (8.19e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (7.12e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (9.92e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (0.000136 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (1.62e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000597 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000523 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (3.95e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (8.85e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.46e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (9.89e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (8.38e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000369 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (0.000154 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.34e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (7.05e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (6.64e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (1.8e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (8.52e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (1.63e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (5.78e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (5.9e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (2.42e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (8.35e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (6.7e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.51e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (0.00012 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (6.62e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (3.16e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (8.61e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (6.45e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (7.67e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (6.74e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (0.000182 sec)
42. Tet10_IntegrateExpression_UnitTest ... [Passed] (0.0129 sec)
43. Tet10_JacobianParentCoords_UnitTest ... [Passed] (5.3e-05 sec)
44. Tet10_SurfaceArea_UnitTest ... [Passed] (2.3e-05 sec)
45. Tet4_Tet4_Constants_UnitTest ... [Passed] (6.23e-06 sec)
46. Tet4_Tet4_FaceCubPoints_UnitTest ... [Passed] (1.03e-05 sec)
47. Tet4_Tet4_FaceCubWeights_UnitTest ... [Passed] (4.78e-06 sec)
48. Tet4_MechanicsTet4_CubWeightsSum_UnitTest ... [Passed] (5.29e-06 sec)
49. Tri3_Tri3_Constants_UnitTest ... [Passed] (4.7e-06 sec)
50. Tri3_Tri3_FaceCubPoints_UnitTest ... [Passed] (9.3e-06 sec)
51. Tri3_Tri3_FaceCubWeights_UnitTest ... [Passed] (4.94e-06 sec)
52. Tri3_MechanicsTri3_Constants_UnitTest ... [Passed] (4.56e-06 sec)
53. Tri3_BasisFunctions_UnitTest ... [Passed] (7.63e-06 sec)
54. Tri3_BasisFunctionGradients_UnitTest ... [Passed] (2.68e-05 sec)
55. Tri6_Tri6_Constants_UnitTest ... [Passed] (4.52e-06 sec)
56. Tri6_Tri6_FaceCubPoints_UnitTest ... [Passed] (1.32e-05 sec)
57. Tri6_Tri6_FaceCubWeights_UnitTest ... [Passed] (5.81e-06 sec)
58. Tri6_MechanicsTri6_Constants_UnitTest ... [Passed] (4.43e-06 sec)
59. Tri6_BasisFunctions_UnitTest ... [Passed] (0.000162 sec)
60. Tri6_BasisFunctionGradients_UnitTest ... [Passed] (5.3e-05 sec)
61. Tri6_JacobianParentCoords_UnitTest ... [Passed] (2.13e-05 sec)

Total Time: 0.0166 sec

Summary: total = 62, run = 62, passed = 62, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runElementUnitTests" end time: May 03 04:22 MDT
"runElementUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

38/64 Testing: runLinearMaterialModelUnitTests
38/64 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runLinearMaterialModelUnitTests" start time: May 03 04:22 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.83e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000285 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000259 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (7.97e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (0.000152 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000101 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (9.23e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (9.13e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (9.22e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (0.000102 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (8.79e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (0.000118 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000383 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (0.000165 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (0.000154 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (0.000149 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (0.000145 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (0.000143 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (0.000141 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (0.000138 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (0.000136 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (0.000135 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (0.000132 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (0.000133 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (0.000147 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (0.000133 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (0.000134 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (0.000133 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (0.000132 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (0.000132 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (0.000132 sec)

Total Time: 0.00477 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: May 03 04:23 MDT
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

39/64 Testing: runMaterialBasisUnitTests
39/64 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runMaterialBasisUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.87e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000481 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.00017 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000185 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000187 sec)

Total Time: 0.00115 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.08 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: May 03 04:23 MDT
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

40/64 Testing: runMeshMapUnitTests
40/64 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/MeshMapUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runMeshMapUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.5e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0245 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00848 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00317 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00126 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00537 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.4e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.16e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00392 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00358 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00326 sec)
10. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00382 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00352 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00392 sec)
13. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.222 sec)
14. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.44 sec)

Total Time: 8.75 sec

Summary: total = 15, run = 15, passed = 15, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   8.93 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: May 03 04:23 MDT
"runMeshMapUnitTests" time elapsed: 00:00:08
----------------------------------------------------------

41/64 Testing: runPlatoMaterialModelUnitTests
41/64 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runPlatoMaterialModelUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.65e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000384 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (3.07e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000359 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00296 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000318 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00295 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000278 sec)

Total Time: 0.00748 sec

Summary: total = 7, run = 7, passed = 7, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.14 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: May 03 04:23 MDT
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

42/64 Testing: runPlatoMathTypesUnitTests
42/64 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runPlatoMathTypesUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.23e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000749 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000173 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.98e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.67e-05 sec)

Total Time: 0.00112 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.07 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: May 03 04:23 MDT
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

43/64 Testing: runPlatoSpatialModelUnitTests
43/64 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runPlatoSpatialModelUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.19e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMask_UnitTest ... [Passed] (0.0135 sec)
1. PlatoAnalyzeUnitTests_PlatoModel_UnitTest ... [Passed] (0.012 sec)
2. PlatoAnalyzeUnitTests_DefaultBlockNotMarkedAsFixed_UnitTest ... [Passed] (0.00682 sec)
3. PlatoAnalyzeUnitTests_FixedBlockIsMarked_UnitTest ... [Passed] (0.00445 sec)
4. PlatoAnalyzeUnitTests_DefaultBlockWorksetControlUnchanged_UnitTest ... [Passed] (0.00492 sec)
5. PlatoAnalyzeUnitTests_FixedBlockWorksetControlGivesOnes_UnitTest ... [Passed] (0.00367 sec)

Total Time: 0.0456 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.22 sec
----------------------------------------------------------
Test Passed.
"runPlatoSpatialModelUnitTests" end time: May 03 04:23 MDT
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

44/64 Testing: runReadDataUnitTests
44/64 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/ReadDataUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runReadDataUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.69e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (1.16e-05 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (1.24e-05 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (2.39e-05 sec)
3. PlatoAnalyzeUnitTests_readCSV_UnitTest ... [Passed] (0.0137 sec)
4. PlatoAnalyzeUnitTests_uniformSpatialBasis_UnitTest ... [Passed] (0.0112 sec)

Total Time: 0.0251 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runReadDataUnitTests" end time: May 03 04:23 MDT
"runReadDataUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

45/64 Testing: runTensorNormUnitTests
45/64 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/TensorNormUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runTensorNormUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.45e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000397 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000154 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000131 sec)

Total Time: 0.000811 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.09 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: May 03 04:23 MDT
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

46/64 Testing: runAugLagStressCriterionUnitTests
46/64 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runAugLagStressCriterionUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.24e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000447 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000141 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_PerDomain_UnitTest ... [Passed] (0.000112 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000283 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000102 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (6.27e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (5.71e-05 sec)
7. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (5.4e-05 sec)
8. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest ... [Passed] (0.00755 sec)
9. PlatoAnalyzeUnitTests_MassCriterion_Normalized_Evaluate_UnitTest ... Function: F-0 Value: 0.500000
[Passed] (0.00957 sec)
10. PlatoAnalyzeUnitTests_MassCriterion_NotNormalized_Evaluate_UnitTest ... Function: F-0 Value: 1.000000
[Passed] (0.00401 sec)
11. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises3D_UnitTest ... [Passed] (0.00776 sec)
12. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_VonMises_GradZ_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 50207046.981768
Function: F-0 Value: 45533059.797369
Function: F-0 Value: 52674803.143654
Function: F-0 Value: 43322624.796691
1.00000000e-01     2.33664326e+07     2.33664326e+07     1.26659870e-07
Function: F-0 Value: 48061264.320850
Function: F-0 Value: 47593934.968050
Function: F-0 Value: 48296217.545403
Function: F-0 Value: 47361554.635824
1.00000000e-02     2.33664326e+07     2.33664326e+07     1.21816993e-06
Function: F-0 Value: 47850541.550597
Function: F-0 Value: 47803808.684683
Function: F-0 Value: 47873920.850102
Function: F-0 Value: 47780455.114070
1.00000000e-03     2.33664326e+07     2.33664326e+07     5.96046448e-07
Function: F-0 Value: 47829507.515634
Function: F-0 Value: 47824834.229112
Function: F-0 Value: 47831844.287542
Function: F-0 Value: 47822497.714494
1.00000000e-04     2.33664326e+07     2.33664326e+07     7.57761300e-05
Function: F-0 Value: 47827404.494247
Function: F-0 Value: 47826937.165595
Function: F-0 Value: 47827638.159859
Function: F-0 Value: 47826703.502555
1.00000000e-05     2.33664326e+07     2.33664326e+07     1.11264735e-03
Function: F-0 Value: 47827194.195929
Function: F-0 Value: 47827147.463063
Function: F-0 Value: 47827217.562374
Function: F-0 Value: 47827124.096644
1.00000000e-06     2.33664326e+07     2.33664326e+07     2.78902426e-03
Function: F-0 Value: 47827173.166135
Function: F-0 Value: 47827168.492849
Function: F-0 Value: 47827175.502778
Function: F-0 Value: 47827166.156205
1.00000000e-07     2.33664326e+07     2.33664328e+07     2.28799857e-01
Function: F-0 Value: 47827171.063156
Function: F-0 Value: 47827170.595827
Function: F-0 Value: 47827171.296820
Function: F-0 Value: 47827170.362163
1.00000000e-08     2.33664326e+07     2.33664309e+07     1.70835110e+00
Function: F-0 Value: 47827170.852858
Function: F-0 Value: 47827170.806125
Function: F-0 Value: 47827170.876225
Function: F-0 Value: 47827170.782759
1.00000000e-09     2.33664326e+07     2.33664159e+07     1.67336886e+01
Function: F-0 Value: 47827170.831828
Function: F-0 Value: 47827170.827155
Function: F-0 Value: 47827170.834165
Function: F-0 Value: 47827170.824818
1.00000000e-10     2.33664326e+07     2.33666102e+07     1.77602289e+02
[Passed] (0.00742 sec)
13. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_VonMises_GradZ_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 1722331116.072480
Function: F-0 Value: 1563669850.470085
Function: F-0 Value: 1806049905.636606
Function: F-0 Value: 1488587888.641851
1.00000000e-01     7.93190090e+08     7.93190090e+08     1.87158585e-05
Function: F-0 Value: 1649507458.463578
Function: F-0 Value: 1633643633.418872
Function: F-0 Value: 1657482619.632679
Function: F-0 Value: 1625754830.057480
1.00000000e-02     7.93190090e+08     7.93190090e+08     6.38961792e-05
Function: F-0 Value: 1642354487.018361
Function: F-0 Value: 1640768106.815402
Function: F-0 Value: 1643148108.978091
Function: F-0 Value: 1639975348.432697
1.00000000e-03     7.93190090e+08     7.93190090e+08     2.57921219e-03
Function: F-0 Value: 1641640473.435670
Function: F-0 Value: 1641481835.417669
Function: F-0 Value: 1641719796.762621
Function: F-0 Value: 1641402520.726488
1.00000000e-04     7.93190090e+08     7.93190090e+08     4.72031832e-02
Function: F-0 Value: 1641569084.902664
Function: F-0 Value: 1641553221.100871
Function: F-0 Value: 1641577016.846746
Function: F-0 Value: 1641545289.243146
1.00000000e-05     7.93190090e+08     7.93190089e+08     3.63671541e-01
Function: F-0 Value: 1641561946.177611
Function: F-0 Value: 1641560359.797425
Function: F-0 Value: 1641562739.368134
Function: F-0 Value: 1641559566.607767
1.00000000e-06     7.93190090e+08     7.93190094e+08     4.16032100e+00
Function: F-0 Value: 1641561232.306382
Function: F-0 Value: 1641561073.668362
Function: F-0 Value: 1641561311.625393
Function: F-0 Value: 1641560994.349368
1.00000000e-07     7.93190090e+08     7.93190117e+08     2.74260008e+01
Function: F-0 Value: 1641561160.919280
Function: F-0 Value: 1641561145.055471
Function: F-0 Value: 1641561168.851178
Function: F-0 Value: 1641561137.123569
1.00000000e-08     7.93190090e+08     7.93190557e+08     4.66910915e+02
Function: F-0 Value: 1641561153.780565
Function: F-0 Value: 1641561152.194188
Function: F-0 Value: 1641561154.573752
Function: F-0 Value: 1641561151.400989
1.00000000e-09     7.93190090e+08     7.93188016e+08     2.07423377e+03
Function: F-0 Value: 1641561153.066690
Function: F-0 Value: 1641561152.908057
Function: F-0 Value: 1641561153.146017
Function: F-0 Value: 1641561152.828736
1.00000000e-10     7.93190090e+08     7.93152650e+08     3.74396563e+04
[Passed] (0.0681 sec)
14. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_VonMises_GradU_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 48072512.597966
Function: F-0 Value: 47582769.430236
Function: F-0 Value: 48318797.144914
Function: F-0 Value: 47339305.994030
1.00000000e-01     2.44871183e+06     2.44871183e+06     1.01514161e-07
Function: F-0 Value: 47851662.649996
Function: F-0 Value: 47802688.412677
Function: F-0 Value: 47876163.876597
Function: F-0 Value: 47778215.397145
1.00000000e-02     2.44871183e+06     2.44871183e+06     1.13202259e-06
Function: F-0 Value: 47829619.588336
Function: F-0 Value: 47824722.164684
Function: F-0 Value: 47832068.441220
Function: F-0 Value: 47822273.593911
1.00000000e-03     2.44871183e+06     2.44871183e+06     8.83080065e-06
Function: F-0 Value: 47827415.701144
Function: F-0 Value: 47826925.958779
Function: F-0 Value: 47827660.573738
Function: F-0 Value: 47826681.089007
1.00000000e-04     2.44871183e+06     2.44871183e+06     1.87024008e-04
Function: F-0 Value: 47827195.316615
Function: F-0 Value: 47827146.342378
Function: F-0 Value: 47827219.803747
Function: F-0 Value: 47827121.855274
1.00000000e-05     2.44871183e+06     2.44871183e+06     4.83527780e-04
Function: F-0 Value: 47827173.278204
Function: F-0 Value: 47827168.380780
Function: F-0 Value: 47827175.726916
Function: F-0 Value: 47827165.932068
1.00000000e-06     2.44871183e+06     2.44871183e+06     1.60111533e-03
Function: F-0 Value: 47827171.074363
Function: F-0 Value: 47827170.584621
Function: F-0 Value: 47827171.319234
Function: F-0 Value: 47827170.339749
1.00000000e-07     2.44871183e+06     2.44871205e+06     2.21393243e-01
Function: F-0 Value: 47827170.853979
Function: F-0 Value: 47827170.805005
Function: F-0 Value: 47827170.878466
Function: F-0 Value: 47827170.780518
1.00000000e-08     2.44871183e+06     2.44871185e+06     2.89199105e-02
Function: F-0 Value: 47827170.831940
Function: F-0 Value: 47827170.827043
Function: F-0 Value: 47827170.834389
Function: F-0 Value: 47827170.824594
1.00000000e-09     2.44871183e+06     2.44869168e+06     2.01497359e+01
Function: F-0 Value: 47827170.829737
Function: F-0 Value: 47827170.829247
Function: F-0 Value: 47827170.829982
Function: F-0 Value: 47827170.829002
1.00000000e-10     2.44871183e+06     2.44864573e+06     6.60949829e+01
[Passed] (0.0036 sec)
15. PlatoAnalyzeUnitTests_StrengthConstraintCriterion_VonMises_GradU_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 41742969.703702
Function: F-0 Value: 41310319.886200
Function: F-0 Value: 41960564.825017
Function: F-0 Value: 41095260.784706
1.00000000e-01     2.16324542e+06     2.16324542e+06     1.19209290e-07
Function: F-0 Value: 41547858.806684
Function: F-0 Value: 41504593.897621
Function: F-0 Value: 41569503.943499
Function: F-0 Value: 41482974.120969
1.00000000e-02     2.16324542e+06     2.16324542e+06     1.24098733e-06
Function: F-0 Value: 41528385.413142
Function: F-0 Value: 41524058.922309
Function: F-0 Value: 41530548.785362
Function: F-0 Value: 41521895.803691
1.00000000e-03     2.16324542e+06     2.16324542e+06     1.73784792e-06
Function: F-0 Value: 41526438.450423
Function: F-0 Value: 41526005.801340
Function: F-0 Value: 41526654.776233
Function: F-0 Value: 41525789.478066
1.00000000e-04     2.16324542e+06     2.16324542e+06     6.90431334e-05
Function: F-0 Value: 41526243.757917
Function: F-0 Value: 41526200.493009
Function: F-0 Value: 41526265.390384
Function: F-0 Value: 41526178.860567
1.00000000e-05     2.16324542e+06     2.16324542e+06     3.79905012e-03
Function: F-0 Value: 41526224.288704
Function: F-0 Value: 41526219.962213
Function: F-0 Value: 41526226.451950
Function: F-0 Value: 41526217.798968
1.00000000e-06     2.16324542e+06     2.16324544e+06     2.43502352e-02
Function: F-0 Value: 41526222.341783
Function: F-0 Value: 41526221.909134
Function: F-0 Value: 41526222.558108
Function: F-0 Value: 41526221.692810
1.00000000e-07     2.16324542e+06     2.16324486e+06     5.51827997e-01
Function: F-0 Value: 41526222.147091
Function: F-0 Value: 41526222.103826
Function: F-0 Value: 41526222.168724
Function: F-0 Value: 41526222.082194
1.00000000e-08     2.16324542e+06     2.16324398e+06     1.43968885e+00
Function: F-0 Value: 41526222.127622
Function: F-0 Value: 41526222.123295
Function: F-0 Value: 41526222.129785
Function: F-0 Value: 41526222.121132
1.00000000e-09     2.16324542e+06     2.16324752e+06     2.09933693e+00
Function: F-0 Value: 41526222.125675
Function: F-0 Value: 41526222.125242
Function: F-0 Value: 41526222.125891
Function: F-0 Value: 41526222.125026
1.00000000e-10     2.16324542e+06     2.16320778e+06     3.76370929e+01
[Passed] (0.0179 sec)

Total Time: 0.128 sec

Summary: total = 16, run = 16, passed = 16, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.28 sec
----------------------------------------------------------
Test Passed.
"runAugLagStressCriterionUnitTests" end time: May 03 04:23 MDT
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

47/64 Testing: runAugLagStressUnitTests
47/64 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runAugLagStressUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 8.72e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (8.37e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.81e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (8.1e-05 sec)
3. PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest ... [Passed] (0.0137 sec)
4. PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateTensileEnergyDensity2D_UnitTest ... [Passed] (0.00265 sec)
5. PlatoAnalyzeUnitTests_AugLagQuadratic_EvalTensileEnergyScalarFuncBase2D_UnitTest ... Function: F-0 Value: 775.077291
[Passed] (0.00279 sec)
6. PlatoAnalyzeUnitTests_AugLagQuadratic_CheckThermalVonMises3D_UnitTest ... [Passed] (0.00567 sec)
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
[Passed] (0.00536 sec)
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
[Passed] (0.00304 sec)
9. PlatoAnalyzeUnitTests_AugLagQuadratic_FiniteDiff_TensileEnergyScalarFuncBaseGradU_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
Function: F-0 Value: 19.990642
Function: F-0 Value: 19.558206
Function: F-0 Value: 20.209945
Function: F-0 Value: 19.345041
1.00000000e-01     2.16214940e+00     2.16214940e+00     1.87810212e-10
Function: F-0 Value: 19.795033
Function: F-0 Value: 19.751790
Function: F-0 Value: 19.816685
Function: F-0 Value: 19.730199
1.00000000e-02     2.16214940e+00     2.16214940e+00     3.59534624e-12
Function: F-0 Value: 19.775563
Function: F-0 Value: 19.771239
Function: F-0 Value: 19.777726
Function: F-0 Value: 19.769077
1.00000000e-03     2.16214940e+00     2.16214940e+00     1.07602816e-11
Function: F-0 Value: 19.773617
Function: F-0 Value: 19.773185
Function: F-0 Value: 19.773834
Function: F-0 Value: 19.772969
1.00000000e-04     2.16214940e+00     2.16214940e+00     4.29388525e-10
Function: F-0 Value: 19.773423
Function: F-0 Value: 19.773379
Function: F-0 Value: 19.773444
Function: F-0 Value: 19.773358
1.00000000e-05     2.16214940e+00     2.16214940e+00     5.59449820e-10
Function: F-0 Value: 19.773403
Function: F-0 Value: 19.773399
Function: F-0 Value: 19.773405
Function: F-0 Value: 19.773397
1.00000000e-06     2.16214940e+00     2.16214941e+00     4.82270668e-09
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773401
Function: F-0 Value: 19.773402
Function: F-0 Value: 19.773401
1.00000000e-07     2.16214940e+00     2.16214954e+00     1.39529767e-07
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
[Passed] (0.00388 sec)
10. PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateTensileEnergyDensity3D_UnitTest ... [Passed] (0.00266 sec)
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
[Passed] (0.00173 sec)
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
[Passed] (0.00328 sec)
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
[Passed] (0.00152 sec)
14. PlatoAnalyzeUnitTests_AugLagQuadratic_FiniteDiff_TensileEnergyCriterionGradU_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.16214940e+00     2.16214940e+00     1.87810212e-10
1.00000000e-02     2.16214940e+00     2.16214940e+00     3.59534624e-12
1.00000000e-03     2.16214940e+00     2.16214940e+00     1.07602816e-11
1.00000000e-04     2.16214940e+00     2.16214940e+00     4.29388525e-10
1.00000000e-05     2.16214940e+00     2.16214940e+00     5.59449820e-10
1.00000000e-06     2.16214940e+00     2.16214941e+00     4.82270668e-09
1.00000000e-07     2.16214940e+00     2.16214954e+00     1.39529767e-07
1.00000000e-08     2.16214940e+00     2.16215259e+00     3.18894234e-06
1.00000000e-09     2.16214940e+00     2.16209687e+00     5.25294505e-05
1.00000000e-10     2.16214940e+00     2.16208385e+00     6.55560673e-05
[Passed] (0.00448 sec)
15. PlatoAnalyzeUnitTests_AugLagQuadratic_UpdateMultipliers1_UnitTest ... [Passed] (0.00248 sec)
16. PlatoAnalyzeUnitTests_AugLagQuadratic_UpdateMultipliers2_UnitTest ... [Passed] (0.00238 sec)
17. PlatoAnalyzeUnitTests_AugLag_VonMises3D_UnitTest ... [Passed] (1.07e-05 sec)
18. PlatoAnalyzeUnitTests_AugLag_VonMises2D_UnitTest ... [Passed] (8.57e-06 sec)
19. PlatoAnalyzeUnitTests_AugLag_VonMises1D_UnitTest ... [Passed] (8.3e-06 sec)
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
[Passed] (0.00155 sec)
21. PlatoAnalyzeUnitTests_AugLagGeneral_FiniteDiff_CriterionGradU_2D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     7.67211177e-01     7.67211177e-01     1.67197478e-10
1.00000000e-02     7.67211177e-01     7.67211177e-01     8.41438030e-13
1.00000000e-03     7.67211177e-01     7.67211177e-01     1.00682795e-11
1.00000000e-04     7.67211177e-01     7.67211177e-01     1.73118631e-10
1.00000000e-05     7.67211177e-01     7.67211177e-01     1.39224077e-10
1.00000000e-06     7.67211177e-01     7.67211179e-01     2.11542117e-09
1.00000000e-07     7.67211177e-01     7.67211158e-01     1.92748757e-08
1.00000000e-08     7.67211177e-01     7.67212286e-01     1.10945187e-06
1.00000000e-09     7.67211177e-01     7.67198897e-01     1.22798378e-05
1.00000000e-10     7.67211177e-01     7.67265510e-01     5.43335437e-05
[Passed] (0.00148 sec)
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
[Passed] (0.00284 sec)
23. PlatoAnalyzeUnitTests_AugLagGeneral_FiniteDiff_CriterionGradU_3D_UnitTest ...         
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     1.10155417e+01     1.10155417e+01     1.75914749e-09
1.00000000e-02     1.10155417e+01     1.10155417e+01     3.20454774e-12
1.00000000e-03     1.10155417e+01     1.10155417e+01     3.35216299e-11
1.00000000e-04     1.10155417e+01     1.10155417e+01     1.37690570e-09
1.00000000e-05     1.10155417e+01     1.10155417e+01     9.85604842e-09
1.00000000e-06     1.10155417e+01     1.10155417e+01     1.19339276e-08
1.00000000e-07     1.10155417e+01     1.10155413e+01     4.59575851e-07
1.00000000e-08     1.10155417e+01     1.10155587e+01     1.69960907e-05
1.00000000e-09     1.10155417e+01     1.10155192e+01     2.25574549e-05
1.00000000e-10     1.10155417e+01     1.10158875e+01     3.45740530e-04
[Passed] (0.00304 sec)
24. PlatoAnalyzeUnitTests_AugLagGeneral_computeStructuralMass_UnitTest ... [Passed] (0.00239 sec)
25. PlatoAnalyzeUnitTests_AugLag_CellDensity_UnitTest ... [Passed] (1.03e-05 sec)
26. PlatoAnalyzeUnitTests_MassPlusTensileEnergy2D_UnitTest ... Function: F-0 Value: 0.500000
Function: F-1 Value: 775.077291
[Passed] (0.00114 sec)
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
[Passed] (0.00253 sec)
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
[Passed] (0.00386 sec)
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
[Passed] (0.00255 sec)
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
[Passed] (0.00406 sec)

Total Time: 0.0817 sec

Summary: total = 31, run = 31, passed = 31, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.21 sec
----------------------------------------------------------
Test Passed.
"runAugLagStressUnitTests" end time: May 03 04:23 MDT
"runAugLagStressUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

48/64 Testing: runCriterionStateResponseUnitTests
48/64 Test: runCriterionStateResponseUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/CriterionStateResponseUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runCriterionStateResponseUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.24e-06)

Running unit tests ...

0. CriterionStateResponse_print_criteria_evaluator_diagnostics_UnitTest ... [Passed] (0.00319 sec)
1. CriterionStateResponse_TestFileCSV_1_UnitTest ... [Passed] (0.00261 sec)
2. CriterionStateResponse_TestFileCSV_2_UnitTest ... [Passed] (0.000246 sec)
3. CriterionStateResponse_TestFileCSV_3_UnitTest ... [Passed] (0.000223 sec)
4. CriterionStateResponse_TestFileCSV_4_UnitTest ... [Passed] (0.00803 sec)
5. CriterionStateResponse_TestFileCSV_5_UnitTest ... [Passed] (0.000227 sec)
6. CriterionStateResponse_TestFileCSV_6_UnitTest ... [Passed] (0.000261 sec)
7. CriterionStateResponse_StateMisfit_AllDofsActive_UnitTest ... [Passed] (0.0157 sec)
8. CriterionStateResponse_StateMisfit_ActiveDofDispY_UnitTest ... [Passed] (0.012 sec)
9. CriterionStateResponse_Value_UnitTest ... [Passed] (0.00853 sec)
10. CriterionStateResponse_Value_TwoSideSets_UnitTest ... [Passed] (0.00742 sec)
11. CriterionStateResponse_Value_OneSideSet_TwoDofs_UnitTest ... [Passed] (0.00498 sec)
12. CriterionStateResponse_Value_TwoSideSet_TwoDofs_UnitTest ... [Passed] (0.00764 sec)

Total Time: 0.0713 sec

Summary: total = 13, run = 13, passed = 13, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.20 sec
----------------------------------------------------------
Test Passed.
"runCriterionStateResponseUnitTests" end time: May 03 04:23 MDT
"runCriterionStateResponseUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

49/64 Testing: runEllipticNitscheUnitTests
49/64 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runEllipticNitscheUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7.12e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000504 sec)
1. EllipticNitscheTests_StrainTensor_UnitTest ... [Passed] (0.00808 sec)
2. EllipticNitscheTests_StressTensor_UnitTest ... [Passed] (0.00887 sec)
3. EllipticNitscheTests_ComputeSideCellVolumes_UnitTest ... [Passed] (0.00298 sec)
4. EllipticNitscheTests_ComputeSideCellFaceAreas_UnitTest ... [Passed] (0.00329 sec)
5. EllipticNitscheTests_ComputeCharacteristicLength_UnitTest ... [Passed] (0.00332 sec)
6. EllipticNitscheTests_NitscheTrialElasticStressEvaluator_UnitTest ... [Passed] (0.00391 sec)
7. EllipticNitscheTests_NitscheTestElasticStressEvaluator_UnitTest ... [Passed] (0.00239 sec)
8. EllipticNitscheTests_NitscheDispMisfitEvaluator_UnitTest ... [Passed] (0.00241 sec)
9. EllipticNitscheTests_LinearMechanicalNitscheBC_UnitTest ... [Passed] (0.00251 sec)
10. EllipticNitscheTests_NitscheTrialHeatFluxEvaluator_UnitTest ... [Passed] (0.00242 sec)
11. EllipticNitscheTests_NitscheTestHeatFluxEvaluator_UnitTest ... [Passed] (0.00162 sec)
12. EllipticNitscheTests_NitscheDispMisfitEvaluator2_UnitTest ... [Passed] (0.00161 sec)
13. EllipticNitscheTests_NitscheTempMisfitEvaluator_UnitTest ... [Passed] (0.00165 sec)
14. EllipticNitscheTests_LinearThermalNitscheBC_UnitTest ... [Passed] (0.00166 sec)
15. EllipticNitscheTests_NitscheTrialHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00174 sec)
16. EllipticNitscheTests_NitscheTestHyperElasticStressEvaluator_UnitTest ... [Passed] (0.0017 sec)
17. EllipticNitscheTests_NitscheTrialThermalHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00141 sec)
18. EllipticNitscheTests_NitscheTestThermalHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00129 sec)
19. EllipticNitscheTests_NitscheNonLinearMechanics_UnitTest ... [Passed] (0.00136 sec)
20. EllipticNitscheTests_NitscheNonlinearThermoMechanics_UnitTest ... [Passed] (0.00139 sec)
21. EllipticNitscheTests_FactoryNitscheEvaluator_NonlinearThermoMechanics_UnitTest ... [Passed] (0.00138 sec)

Total Time: 0.0579 sec

Summary: total = 22, run = 22, passed = 22, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.22 sec
----------------------------------------------------------
Test Passed.
"runEllipticNitscheUnitTests" end time: May 03 04:23 MDT
"runEllipticNitscheUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

50/64 Testing: runElastic_Tet10UnitTests
50/64 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runElastic_Tet10UnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.84e-06)

Running unit tests ...

0. DerivativeTests_InternalElasticEnergy3D_UnitTest ... [Passed] (0.0191 sec)
1. Tet10_ConfigWorkset_UnitTest ... [Passed] (0.00487 sec)
2. Tet10_StateWorkset_UnitTest ... [Passed] (0.00443 sec)
3. Tet10_ComputeGradientMatrix_UnitTest ... [Passed] (0.00362 sec)
4. Tet10_ComputeStresses_UnitTest ... [Passed] (0.00302 sec)
5. Tet10_ElastostaticResidual3D_UnitTest ... [Passed] (0.00369 sec)
6. Tet10_ElastostaticResidual3D_NaturalBC_UnitTest ... [Passed] (0.0034 sec)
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
             time for copying A into supernodes:                0.000215 s
             time for numeric factorization:                    0.000972 s
             total time spent:                                  0.001187 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000296 s
             total time spent:                                  0.000302 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 6.698248e-06	Residual norm: 2.635231e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 6.698248e-06	Residual norm: 1.745827e-15

TachoSolver: Release
====================
[Passed] (0.0113 sec)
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
             time for copying A into supernodes:                0.000076 s
             time for numeric factorization:                    0.001680 s
             total time spent:                                  0.001756 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000294 s
             total time spent:                                  0.000298 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 6.698248e-06	Residual norm: 2.635231e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 6.698248e-06	Residual norm: 1.679248e-15

TachoSolver: Release
====================
[Passed] (0.0165 sec)

Total Time: 0.0701 sec

Summary: total = 9, run = 9, passed = 9, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runElastic_Tet10UnitTests" end time: May 03 04:23 MDT
"runElastic_Tet10UnitTests" time elapsed: 00:00:00
----------------------------------------------------------

51/64 Testing: runElastostaticTotalLagrangianUnitTests
51/64 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runElastostaticTotalLagrangianUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.79e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000117 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (6.07e-05 sec)
2. ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest ... [Passed] (0.00867 sec)
3. ElastostaticTotalLagrangianTests_Residual_UnitTest ... [Passed] (0.00843 sec)
4. ElastostaticTotalLagrangianTests_CriterionKirchhoffEnergyPotential_UnitTest ... [Passed] (0.00273 sec)
5. ElastostaticTotalLagrangianTests_CriterionNeoHookeanEnergyPotential_UnitTest ... [Passed] (0.00295 sec)
6. ElastostaticTotalLagrangianTests_Example_Uniaxial_UnitTest ... [Passed] (0.00311 sec)
7. ElastostaticTotalLagrangianTests_Example_Biaxial_UnitTest ... [Passed] (0.00308 sec)
8. ElastostaticTotalLagrangianTests_Example_SimpleShear_UnitTest ... [Passed] (0.00253 sec)
9. ElastostaticTotalLagrangianTests_Example_PureShear_UnitTest ... [Passed] (0.00205 sec)
10. ElastostaticTotalLagrangianTests_StressEvaluatorKirchhoffTensor_Uniaxial_UnitTest ... [Passed] (0.00195 sec)
11. ElastostaticTotalLagrangianTests_StressEvaluatorNeoHookeanTensor_Uniaxial_UnitTest ... [Passed] (0.00214 sec)
12. ElastostaticTotalLagrangianTests_ErsatzNominalStressEvaluatorNeoHookeanMaterial_Uniaxial_UnitTest ... [Passed] (0.00215 sec)
13. ElastostaticTotalLagrangianTests_NominalStressEvaluatorNeoHookeanMaterial_Uniaxial_UnitTest ... [Passed] (0.00169 sec)

Total Time: 0.0419 sec

Summary: total = 14, run = 14, passed = 14, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.21 sec
----------------------------------------------------------
Test Passed.
"runElastostaticTotalLagrangianUnitTests" end time: May 03 04:23 MDT
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

52/64 Testing: runElastostaticUnitTests
52/64 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runElastostaticUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.22e-05)

Running unit tests ...

0. DerivativeTests_InternalElasticEnergy3D_UnitTest ... [Passed] (0.0138 sec)
1. DerivativeTests_StressPNorm3D_UnitTest ... [Passed] (0.0145 sec)
2. DerivativeTests_EffectiveEnergy3D_ShearCellProblem_UnitTest ... [Passed] (0.00719 sec)
3. DerivativeTests_EffectiveEnergy3D_NormalCellProblem_UnitTest ... [Passed] (0.00585 sec)
4. DerivativeTests_referenceStrain3D_UnitTest ... [Passed] (0.0038 sec)
5. DerivativeTests_Volume3D_UnitTest ... [Passed] (0.0041 sec)
6. ElastostaticTests_ConcentratedLoad_WRK_ANA_UnitTest ... [Passed] (0.00264 sec)
7. ElastostaticTests_ConcentratedLoad_WRK_OPT_UnitTest ... [Passed] (0.00274 sec)
8. ElastostaticTests_3D_UnitTest ... [Passed] (0.00281 sec)
9. ElastostaticTests_StressEvaluatorErsatzHookesLaw_2D_UnitTest ... [Passed] (0.0013 sec)
10. ElastostaticTests_StressEvaluatorErsatzHookesLaw_3D_UnitTest ... [Passed] (0.00265 sec)
11. ElastostaticTests_StressEvaluatorHookesLaw_2D_UnitTest ... [Passed] (0.00118 sec)
12. ElastostaticTests_StressEvaluatorHookesLaw_3D_UnitTest ... [Passed] (0.00256 sec)
13. ElastostaticTests_CriterionElasticEnergyPotential_GeneralHookesLaw_2D_UnitTest ... [Passed] (0.0013 sec)
14. ElastostaticTests_CriterionStrainEnergyMisfit_2D_UnitTest ... [Passed] (0.00137 sec)
15. ElastostaticTests_CriterionElasticEnergyPotential_ErsatzHookesLaw_2D_UnitTest ... [Passed] (0.00135 sec)
16. ElastostaticTests_Residual3D_UnitTest ... [Passed] (0.00364 sec)

Total Time: 0.0731 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.20 sec
----------------------------------------------------------
Test Passed.
"runElastostaticUnitTests" end time: May 03 04:23 MDT
"runElastostaticUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

53/64 Testing: runElectroelasticUnitTests
53/64 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runElectroelasticUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.59e-06)

Running unit tests ...

0. ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest ... [Passed] (0.0185 sec)

Total Time: 0.0187 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runElectroelasticUnitTests" end time: May 03 04:23 MDT
"runElectroelasticUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

54/64 Testing: runElectrostaticsUnitTests
54/64 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runElectrostaticsUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.92e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest ... [Passed] (0.00878 sec)
1. PlatoAnalyzeUnitTests_CurrentDensityEvaluator_Constant_UnitTest ... [Passed] (0.00815 sec)
2. PlatoAnalyzeUnitTests_MaterialElectricalConductivity_Error_UnitTest ... [Passed] (0.000446 sec)
3. PlatoAnalyzeUnitTests_MaterialElectricalConductivity_UnitTest ... [Passed] (0.000321 sec)
4. PlatoAnalyzeUnitTests_MaterialDielectric_UnitTest ... [Passed] (0.000235 sec)
5. PlatoAnalyzeUnitTests_MaterialElectricalConductivityTwoPhaseAlloy_UnitTest ... [Passed] (0.000221 sec)
6. PlatoAnalyzeUnitTests_CurrentSourceTwoPhaseLight_UnitTest ... [Passed] (0.00317 sec)
7. PlatoAnalyzeUnitTests_CurrentSourceTwoPhaseDark_UnitTest ... [Passed] (0.00297 sec)
8. PlatoAnalyzeUnitTests_SingleDiode_UnitTest ... [Passed] (0.00309 sec)
9. PlatoAnalyzeUnitTests_CriterionPowerSurfaceDensityTwoPhase_Dark_UnitTest ... [Passed] (0.00305 sec)
10. PlatoAnalyzeUnitTests_CriterionPowerSurfaceDensityTwoPhase_Light_UnitTest ... [Passed] (0.00203 sec)
11. PlatoAnalyzeUnitTests_CriterionVolumeTwoPhase_UnitTest ... [Passed] (0.00191 sec)
12. PlatoAnalyzeUnitTests_ResidualSteadyStateCurrent_ConstantPotential_UnitTest ... [Passed] (0.0022 sec)
13. PlatoAnalyzeUnitTests_ResidualSteadyStateCurrent_NonConstantPotential_UnitTest ... [Passed] (0.00234 sec)

Total Time: 0.0392 sec

Summary: total = 14, run = 14, passed = 14, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.21 sec
----------------------------------------------------------
Test Passed.
"runElectrostaticsUnitTests" end time: May 03 04:23 MDT
"runElectrostaticsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

55/64 Testing: runElectroThermalUnitTests
55/64 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runElectroThermalUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.6e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest ... [Passed] (0.00841 sec)
1. PlatoAnalyzeUnitTests_VolumetricForceJouleHeating_UnitTest ... [Passed] (0.00879 sec)
2. PlatoAnalyzeUnitTests_ProblemEvaluatorElectricalThermal_UnitTest ... TachoSolver: Release
====================
TachoSolver: Release
====================
[Passed] (0.016 sec)

Total Time: 0.0334 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runElectroThermalUnitTests" end time: May 03 04:23 MDT
"runElectroThermalUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

56/64 Testing: runMultipointConstraintUnitTests
56/64 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runMultipointConstraintUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.91e-06)

Running unit tests ...

0. MultipointConstraintTests_BuildCondensedSystem_UnitTest ... [Passed] (0.0106 sec)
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
             time for copying A into supernodes:                0.000044 s
             time for numeric factorization:                    0.000059 s
             total time spent:                                  0.000103 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000045 s

TachoSolver: Release
====================
[Passed] (0.00749 sec)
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
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000019 s

TachoSolver: Release
====================
[Passed] (0.00815 sec)

Total Time: 0.0265 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runMultipointConstraintUnitTests" end time: May 03 04:23 MDT
"runMultipointConstraintUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

57/64 Testing: runSolutionFunctionUnitTests
57/64 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runSolutionFunctionUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.5e-06)

Running unit tests ...

0. DerivativeTests_Solution2D_UnitTest ... 

REPORT: Solution Type: Measure the solution in the specified direction.
Normal Vector: 1 1



REPORT: Solution in given direction: 0.5

[Passed] (0.00868 sec)
1. DerivativeTests_Solution2D_Mag_UnitTest ... 

REPORT: Solution Type: Measure the solution in the specified direction.
Normal Vector: 1 1



REPORT: Solution in given direction: 0.5

[Passed] (0.00822 sec)

Total Time: 0.0171 sec

Summary: total = 2, run = 2, passed = 2, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.20 sec
----------------------------------------------------------
Test Passed.
"runSolutionFunctionUnitTests" end time: May 03 04:23 MDT
"runSolutionFunctionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

58/64 Testing: runSolverInterfaceUnitTests
58/64 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runSolverInterfaceUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.16e-05)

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
             time for copying A into supernodes:                0.000055 s
             time for numeric factorization:                    0.000238 s
             total time spent:                                  0.000293 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000051 s
             total time spent:                                  0.000058 s

TachoSolver: Release
====================
[Passed] (0.00116 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000369 sec)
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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000003 s
             total time spent:                                  0.000009 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

TachoSolver: Release
====================
[Passed] (0.000224 sec)
3. SolverInterfaceTests_MatrixConversionEpetra_UnitTest ... [Passed] (0.00994 sec)
4. SolverInterfaceTests_VectorConversionToEpetraVector_UnitTest ... [Passed] (0.00641 sec)
5. SolverInterfaceTests_VectorConversionToEpetraVector_invalidInput_UnitTest ... [Passed] (0.00246 sec)
6. SolverInterfaceTests_VectorConversionFromEpetraVector_UnitTest ... [Passed] (0.00252 sec)
7. SolverInterfaceTests_VectorConversionFromEpetraVector_invalidInput_UnitTest ... [Passed] (0.00246 sec)
8. SolverInterfaceTests_VectorConversionFromEpetraVector_invalidOutputContainerProvided_UnitTest ... [Passed] (0.00231 sec)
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


		Solution time: 0.000729 (sec.)
		total iterations: 20
[Passed] (0.00458 sec)
10. SolverInterfaceTests_MatrixConversionTpetra_UnitTest ... [Passed] (0.00351 sec)
11. SolverInterfaceTests_MatrixConversionTpetra_wrongSize_UnitTest ... [Passed] (0.00313 sec)
12. SolverInterfaceTests_VectorConversionToTpetraVector_UnitTest ... [Passed] (0.00126 sec)
13. SolverInterfaceTests_VectorConversionToTpetraVector_invalidInput_UnitTest ... [Passed] (0.00123 sec)
14. SolverInterfaceTests_VectorConversionFromTpetraVector_UnitTest ... [Passed] (0.00122 sec)
15. SolverInterfaceTests_VectorConversionFromTpetraVector_invalidInput_UnitTest ... [Passed] (0.00117 sec)
16. SolverInterfaceTests_VectorConversionFromTpetraVector_invalidOutputContainerProvided_UnitTest ... [Passed] (0.00119 sec)
17. SolverInterfaceTests_TpetraElastic2D_UnitTest ... [Passed] (0.02 sec)
18. SolverInterfaceTests_TpetraSolver_accept_parameterlist_input_UnitTest ... [Passed] (0.0135 sec)
19. SolverInterfaceTests_TpetraSolver_valid_input_UnitTest ... [Passed] (0.00118 sec)
20. SolverInterfaceTests_TpetraSolver_invalid_solver_stack_UnitTest ... [Passed] (0.00115 sec)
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
             time for numeric factorization:                    0.000194 s
             total time spent:                                  0.000207 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000070 s
             total time spent:                                  0.000072 s

TachoSolver: Release
====================
[Passed] (0.00249 sec)

Total Time: 0.0839 sec

Summary: total = 22, run = 22, passed = 22, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runSolverInterfaceUnitTests" end time: May 03 04:23 MDT
"runSolverInterfaceUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

59/64 Testing: runThermoelasticUnitTests
59/64 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runThermoelasticUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.66e-06)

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
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000060 s
             total time spent:                                  0.000106 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 2.172556e-01	Residual norm: 2.159347e+00

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 2.172556e-01	Residual norm: 4.308486e-16

TachoSolver: Release
====================
[Passed] (0.0163 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000014 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 2.828427e-01	Residual norm: 2.828427e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 2.828427e-01	Residual norm: 4.674548e-17

TachoSolver: Release
====================
[Passed] (0.00886 sec)
2. ThermoelasticTests_InternalThermoelasticEnergy3D_UnitTest ... [Passed] (0.0075 sec)

Total Time: 0.0328 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runThermoelasticUnitTests" end time: May 03 04:23 MDT
"runThermoelasticUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

60/64 Testing: runThermoelastostaticTotalLagrangianUnitTests
60/64 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runThermoelastostaticTotalLagrangianUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.08e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest ... [Passed] (0.00852 sec)
1. ThermoelastostaticTotalLagrangianTests_tComputeThermalDefGrad_UnitTest ... [Passed] (0.00816 sec)
2. ThermoelastostaticTotalLagrangianTests_Example_Uniaxial_UnitTest ... [Passed] (0.00326 sec)
3. ThermoelastostaticTotalLagrangianTests_Example_Biaxial_UnitTest ... [Passed] (0.00334 sec)
4. ThermoelastostaticTotalLagrangianTests_Example_PureShear_UnitTest ... [Passed] (0.00333 sec)
5. ThermoelastostaticTotalLagrangianTests_KineticPullBackOperation_1_UnitTest ... [Passed] (0.00254 sec)
6. ThermoelastostaticTotalLagrangianTests_KineticPullBackOperation_2_UnitTest ... [Passed] (0.00193 sec)
7. ThermoelastostaticTotalLagrangianTests_NominalStressTensor_UnitTest ... [Passed] (0.00197 sec)
8. ThermoelastostaticTotalLagrangianTests_getCell2PKS_UnitTest ... [Passed] (4.29e-05 sec)
9. ThermoelastostaticTotalLagrangianTests_Residual_UnitTest ... [Passed] (0.00804 sec)
10. ThermoelastostaticTotalLagrangianTests_ErsatzNominalStressEvaluatorNeoHookeanMaterial_Uniaxial_UnitTest ... [Passed] (0.00166 sec)
11. ThermoelastostaticTotalLagrangianTests_NominalStressEvaluatorNeoHookeanMaterial_Uniaxial_UnitTest ... [Passed] (0.00159 sec)

Total Time: 0.0446 sec

Summary: total = 12, run = 12, passed = 12, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runThermoelastostaticTotalLagrangianUnitTests" end time: May 03 04:23 MDT
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

61/64 Testing: runThermostaticUnitTests
61/64 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runThermostaticUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.16e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000358 sec)
1. DerivativeTests_InternalThermalFlux_UnitTest ... [Passed] (0.00732 sec)
2. DerivativeTests_InternalThermalFluxTwoPhaseAlloy_UnitTest ... [Passed] (0.00866 sec)
3. DerivativeTests_NeumannConvectiveFlux_UnitTest ... [Passed] (0.00333 sec)
4. DerivativeTests_ThermostaticResidual3D_UnitTest ... [Passed] (0.0103 sec)
5. DerivativeTests_InternalThermalEnergy3D_UnitTest ... [Passed] (0.00669 sec)
6. DerivativeTests_FluxPNorm3D_UnitTest ... [Passed] (0.00472 sec)
7. ThermostaticTests_LocalMeasureThermalFluxes_UnitTest ... [Passed] (0.00164 sec)

Total Time: 0.0432 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runThermostaticUnitTests" end time: May 03 04:23 MDT
"runThermostaticUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

62/64 Testing: runVolumeAverageCriterionUnitTests
62/64 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runVolumeAverageCriterionUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.34e-06)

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
             time for copying A into supernodes:                0.000048 s
             time for numeric factorization:                    0.000065 s
             total time spent:                                  0.000113 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000011 s

TachoSolver: Release
====================
[Passed] (0.0166 sec)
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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

TachoSolver: Release
====================
[Passed] (0.00697 sec)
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
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000019 s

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
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000019 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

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
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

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
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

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
             total time spent:                                  0.000030 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.685802e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000030 s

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
[Passed] (0.0218 sec)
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
[Passed] (0.00385 sec)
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
[Passed] (0.00375 sec)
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
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.737948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.621790e-12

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.503563e-12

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
             total time spent:                                  0.000030 s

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
             time for copying A into supernodes:                0.000007 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.603116e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000047 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.083168e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.871707e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000030 s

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
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.853873e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.788085e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468718e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.474287e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.714559e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     7.40296713e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     8.73967565e-13
1.00000000e-03     2.24863477e+00     2.24863477e+00     1.14428467e-11
1.00000000e-04     2.24863477e+00     2.24863477e+00     1.54794400e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     1.57567293e-09
1.00000000e-06     2.24863477e+00     2.24863478e+00     1.20709815e-08
TachoSolver: Release
====================
[Passed] (0.0196 sec)

Total Time: 0.0727 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.20 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: May 03 04:23 MDT
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

63/64 Testing: runTachoSolverUnitTests
63/64 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runTachoSolverUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.71e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.3981e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.868e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000059 s
             total time spent:                                  0.000093 s

ExternalInterface:: factorize time 0.000113043
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000069 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.00017855
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000005 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 6.241e-05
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

ExternalInterface:: analyze time 5.11e-06
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3.75e-07
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000003 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000066 s

ExternalInterface:: factorize time 7.0054e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 7.2447e-05
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000003 s
             time for numeric factorization:                    0.000015 s
             total time spent:                                  0.000018 s

results after refactoring (numeric only) matrix
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 6.6794e-05
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.000895 sec)

Total Time: 0.00102 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.13 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: May 03 04:23 MDT
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

64/64 Testing: runHelmholtzFilterUnitTests
64/64 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/morphormtests/build/analyzetests/unittests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/morphormtests/build/analyzetests/unittests
"runHelmholtzFilterUnitTests" start time: May 03 04:23 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.05e-06)

Running unit tests ...

0. HelmholtzFilterTests_HelmholtzFilterEvaluator_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                    441

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.001093 s
             time for numeric factorization:                    0.002689 s
             total time spent:                                  0.003783 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000511 s
             total time spent:                                  0.000519 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 2.100000e+01	Residual norm: 4.875178e-02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 2.100000e+01	Residual norm: 3.321567e-15

TachoSolver: Release
====================
[Passed] (0.0179 sec)
1. HelmholtzFilterTests_HelmholtzProblemError_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                    125

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000101 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000021 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 1.118034e+01	Residual norm: 1.026584e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 1.118034e+01	Residual norm: 2.983224e-17

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000097 s
             total time spent:                                  0.000107 s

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
[Passed] (0.00755 sec)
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


		Solution time: 0.000296 (sec.)
		total iterations: 5
Epetra Lin. Solve   0.0 second(s),    5 iteration(s), 2.4e-15 achieved relative tolerance (1.0e-14 requested)
[Passed] (0.00322 sec)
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


		Solution time: 0.000351 (sec.)
		total iterations: 9
Epetra Lin. Solve   0.0 second(s),    9 iteration(s), 6.3e-16 achieved relative tolerance (1.0e-14 requested)
[Passed] (0.0054 sec)
4. HelmholtzFilterTests_HelmholtzUniformFieldTest_Tet10_UnitTest ... 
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


		Solution time: 0.007755 (sec.)
		total iterations: 15
Epetra Lin. Solve   0.0 second(s),   15 iteration(s), 4.1e-15 achieved relative tolerance (1.0e-14 requested)
[Passed] (0.0215 sec)

Total Time: 0.0557 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.21 sec
----------------------------------------------------------
Test Passed.
"runHelmholtzFilterUnitTests" end time: May 03 04:23 MDT
"runHelmholtzFilterUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

End testing: May 03 04:23 MDT

large = 1124.01 sec*proc

medium = 913.51 sec*proc

small =  21.64 sec*proc

