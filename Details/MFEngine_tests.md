Start testing: Nov 26 12:42 MST
----------------------------------------------------------
Unable to find executable: /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/PlatoTools_UnitTester
1/26 Testing: PlatoTools_UnitTester
1/26 Test: PlatoTools_UnitTester
Command: ""
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest
"PlatoTools_UnitTester" start time: 
Output:
----------------------------------------------------------
<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"PlatoTools_UnitTester" end time: Nov 26 12:42 MST
"PlatoTools_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

Unable to find executable: /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
2/26 Testing: PlatoXMLGenerator_UnitTester
2/26 Test: PlatoXMLGenerator_UnitTester
Command: ""
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest
"PlatoXMLGenerator_UnitTester" start time: 
Output:
----------------------------------------------------------
<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"PlatoXMLGenerator_UnitTester" end time: Nov 26 12:42 MST
"PlatoXMLGenerator_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

Unable to find executable: /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Plato_Operations_UnitTester
3/26 Testing: Plato_Operations_UnitTester
3/26 Test: Plato_Operations_UnitTester
Command: ""
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest
"Plato_Operations_UnitTester" start time: 
Output:
----------------------------------------------------------
<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"Plato_Operations_UnitTester" end time: Nov 26 12:42 MST
"Plato_Operations_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

Unable to find executable: /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
4/26 Testing: PlatoSu2ToExodus_UnitTester
4/26 Test: PlatoSu2ToExodus_UnitTester
Command: ""
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest
"PlatoSu2ToExodus_UnitTester" start time: 
Output:
----------------------------------------------------------
<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"PlatoSu2ToExodus_UnitTester" end time: Nov 26 12:42 MST
"PlatoSu2ToExodus_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

Unable to find executable: /projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/PlatoMainUnitTester
5/26 Testing: PlatoMainUnitTester
5/26 Test: PlatoMainUnitTester
Command: ""
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest
"PlatoMainUnitTester" start time: 
Output:
----------------------------------------------------------
<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"PlatoMainUnitTester" end time: Nov 26 12:42 MST
"PlatoMainUnitTester" time elapsed: 00:00:00
----------------------------------------------------------

6/26 Testing: Analyze_CompMin3D_Restart_OC
6/26 Test: Analyze_CompMin3D_Restart_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_Restart_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_Restart_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_CompMin3D_Restart_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_Restart_OC
"Analyze_CompMin3D_Restart_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_Restart_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_Restart_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_Restart_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_CompMin3D_Restart_OC" end time: Nov 26 12:42 MST
"Analyze_CompMin3D_Restart_OC" time elapsed: 00:00:00
----------------------------------------------------------

7/26 Testing: Analyze_MassProp3D_MMA
7/26 Test: Analyze_MassProp3D_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_MassProp3D_MMA/mpirun.source" "-DTEST_NAME=Analyze_MassProp3D_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_MassProp3D_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_MassProp3D_MMA
"Analyze_MassProp3D_MMA" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_MassProp3D_MMA/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_MassProp3D_MMA/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_MassProp3D_MMA/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_MassProp3D_MMA" end time: Nov 26 12:42 MST
"Analyze_MassProp3D_MMA" time elapsed: 00:00:00
----------------------------------------------------------

8/26 Testing: Analyze_CompMin2D_OC
8/26 Test: Analyze_CompMin2D_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin2D_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin2D_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_CompMin2D_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin2D_OC
"Analyze_CompMin2D_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin2D_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin2D_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin2D_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_CompMin2D_OC" end time: Nov 26 12:42 MST
"Analyze_CompMin2D_OC" time elapsed: 00:00:00
----------------------------------------------------------

9/26 Testing: Analyze_CompMin3D_2Load_OC
9/26 Test: Analyze_CompMin3D_2Load_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2Load_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2Load_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_CompMin3D_2Load_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2Load_OC
"Analyze_CompMin3D_2Load_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2Load_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2Load_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2Load_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_CompMin3D_2Load_OC" end time: Nov 26 12:42 MST
"Analyze_CompMin3D_2Load_OC" time elapsed: 00:00:00
----------------------------------------------------------

10/26 Testing: Analyze_CompMin3D_MultiBlock_OC
10/26 Test: Analyze_CompMin3D_MultiBlock_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_MultiBlock_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_MultiBlock_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_CompMin3D_MultiBlock_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_MultiBlock_OC
"Analyze_CompMin3D_MultiBlock_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_MultiBlock_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_MultiBlock_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_MultiBlock_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_CompMin3D_MultiBlock_OC" end time: Nov 26 12:42 MST
"Analyze_CompMin3D_MultiBlock_OC" time elapsed: 00:00:00
----------------------------------------------------------

11/26 Testing: Analyze_CompMin3D_Orthotropic_OC
11/26 Test: Analyze_CompMin3D_Orthotropic_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_Orthotropic_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_Orthotropic_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_CompMin3D_Orthotropic_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_Orthotropic_OC
"Analyze_CompMin3D_Orthotropic_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_Orthotropic_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_Orthotropic_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_Orthotropic_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_CompMin3D_Orthotropic_OC" end time: Nov 26 12:42 MST
"Analyze_CompMin3D_Orthotropic_OC" time elapsed: 00:00:00
----------------------------------------------------------

12/26 Testing: Analyze_CompMin3D_2_constraints_KSAL
12/26 Test: Analyze_CompMin3D_2_constraints_KSAL
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2_constraints_KSAL/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2_constraints_KSAL" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_CompMin3D_2_constraints_KSAL" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2_constraints_KSAL
"Analyze_CompMin3D_2_constraints_KSAL" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2_constraints_KSAL/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2_constraints_KSAL/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2_constraints_KSAL/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_CompMin3D_2_constraints_KSAL" end time: Nov 26 12:42 MST
"Analyze_CompMin3D_2_constraints_KSAL" time elapsed: 00:00:00
----------------------------------------------------------

13/26 Testing: Analyze_CompMin3D_2Loads_1Performer_OC
13/26 Test: Analyze_CompMin3D_2Loads_1Performer_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2Loads_1Performer_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2Loads_1Performer_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_CompMin3D_2Loads_1Performer_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2Loads_1Performer_OC
"Analyze_CompMin3D_2Loads_1Performer_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2Loads_1Performer_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2Loads_1Performer_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_CompMin3D_2Loads_1Performer_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_CompMin3D_2Loads_1Performer_OC" end time: Nov 26 12:42 MST
"Analyze_CompMin3D_2Loads_1Performer_OC" time elapsed: 00:00:00
----------------------------------------------------------

14/26 Testing: Analyze_DisplacementCriterion_MMA
14/26 Test: Analyze_DisplacementCriterion_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_DisplacementCriterion_MMA/mpirun.source" "-DTEST_NAME=Analyze_DisplacementCriterion_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_DisplacementCriterion_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_DisplacementCriterion_MMA
"Analyze_DisplacementCriterion_MMA" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_DisplacementCriterion_MMA/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_DisplacementCriterion_MMA/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_DisplacementCriterion_MMA/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_DisplacementCriterion_MMA" end time: Nov 26 12:42 MST
"Analyze_DisplacementCriterion_MMA" time elapsed: 00:00:00
----------------------------------------------------------

15/26 Testing: Analyze_FixedBlocks_NoEnforceBounds_OC
15/26 Test: Analyze_FixedBlocks_NoEnforceBounds_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_FixedBlocks_NoEnforceBounds_OC/mpirun.source" "-DTEST_NAME=Analyze_FixedBlocks_NoEnforceBounds_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator FixedBlocks.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_FixedBlocks_NoEnforceBounds_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_FixedBlocks_NoEnforceBounds_OC
"Analyze_FixedBlocks_NoEnforceBounds_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator FixedBlocks.i
../../base/src/input_generator/XMLGenerator FixedBlocks.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_FixedBlocks_NoEnforceBounds_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_FixedBlocks_NoEnforceBounds_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_FixedBlocks_NoEnforceBounds_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_FixedBlocks_NoEnforceBounds_OC" end time: Nov 26 12:42 MST
"Analyze_FixedBlocks_NoEnforceBounds_OC" time elapsed: 00:00:00
----------------------------------------------------------

16/26 Testing: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/26 Test: Analyze_FixedBlocks_DefaultEnforceBounds_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_FixedBlocks_DefaultEnforceBounds_OC/mpirun.source" "-DTEST_NAME=Analyze_FixedBlocks_DefaultEnforceBounds_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator FixedBlocks.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_FixedBlocks_DefaultEnforceBounds_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_FixedBlocks_DefaultEnforceBounds_OC
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator FixedBlocks.i
../../base/src/input_generator/XMLGenerator FixedBlocks.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_FixedBlocks_DefaultEnforceBounds_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_FixedBlocks_DefaultEnforceBounds_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_FixedBlocks_DefaultEnforceBounds_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" end time: Nov 26 12:42 MST
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" time elapsed: 00:00:00
----------------------------------------------------------

17/26 Testing: Analyze_Helmholtz3D_Projection_OC
17/26 Test: Analyze_Helmholtz3D_Projection_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_Projection_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_Projection_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_Helmholtz3D_Projection_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_Projection_OC
"Analyze_Helmholtz3D_Projection_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_Projection_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_Projection_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_Projection_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_Helmholtz3D_Projection_OC" end time: Nov 26 12:42 MST
"Analyze_Helmholtz3D_Projection_OC" time elapsed: 00:00:00
----------------------------------------------------------

18/26 Testing: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/26 Test: Analyze_Helmholtz3D_SurfaceLengthScale_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_SurfaceLengthScale_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_SurfaceLengthScale_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_Helmholtz3D_SurfaceLengthScale_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_SurfaceLengthScale_OC
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_SurfaceLengthScale_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_SurfaceLengthScale_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_SurfaceLengthScale_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" end time: Nov 26 12:42 MST
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" time elapsed: 00:00:00
----------------------------------------------------------

19/26 Testing: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/26 Test: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" end time: Nov 26 12:42 MST
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" time elapsed: 00:00:00
----------------------------------------------------------

20/26 Testing: Analyze_Uncertain_Load_OC
20/26 Test: Analyze_Uncertain_Load_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Uncertain_Load_OC/mpirun.source" "-DTEST_NAME=Analyze_Uncertain_Load_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_Uncertain_Load_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Uncertain_Load_OC
"Analyze_Uncertain_Load_OC" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Uncertain_Load_OC/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Uncertain_Load_OC/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Uncertain_Load_OC/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_Uncertain_Load_OC" end time: Nov 26 12:42 MST
"Analyze_Uncertain_Load_OC" time elapsed: 00:00:00
----------------------------------------------------------

21/26 Testing: Analyze_Thermal_Opt_MMA
21/26 Test: Analyze_Thermal_Opt_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Thermal_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Thermal_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_Thermal_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Thermal_Opt_MMA
"Analyze_Thermal_Opt_MMA" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Thermal_Opt_MMA/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Thermal_Opt_MMA/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Thermal_Opt_MMA/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_Thermal_Opt_MMA" end time: Nov 26 12:42 MST
"Analyze_Thermal_Opt_MMA" time elapsed: 00:00:00
----------------------------------------------------------

22/26 Testing: Analyze_Tmech_Opt_MMA
22/26 Test: Analyze_Tmech_Opt_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Tmech_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Tmech_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_Tmech_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Tmech_Opt_MMA
"Analyze_Tmech_Opt_MMA" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Tmech_Opt_MMA/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Tmech_Opt_MMA/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Tmech_Opt_MMA/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_Tmech_Opt_MMA" end time: Nov 26 12:42 MST
"Analyze_Tmech_Opt_MMA" time elapsed: 00:00:00
----------------------------------------------------------

23/26 Testing: Analyze_Tmech_PNorm_Opt_MMA
23/26 Test: Analyze_Tmech_PNorm_Opt_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Tmech_PNorm_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Tmech_PNorm_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_Tmech_PNorm_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Tmech_PNorm_Opt_MMA
"Analyze_Tmech_PNorm_Opt_MMA" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Tmech_PNorm_Opt_MMA/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Tmech_PNorm_Opt_MMA/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Tmech_PNorm_Opt_MMA/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_Tmech_PNorm_Opt_MMA" end time: Nov 26 12:42 MST
"Analyze_Tmech_PNorm_Opt_MMA" time elapsed: 00:00:00
----------------------------------------------------------

24/26 Testing: Analyze_VolAvgTensile_MMA
24/26 Test: Analyze_VolAvgTensile_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_VolAvgTensile_MMA/mpirun.source" "-DTEST_NAME=Analyze_VolAvgTensile_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_VolAvgTensile_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_VolAvgTensile_MMA
"Analyze_VolAvgTensile_MMA" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_VolAvgTensile_MMA/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_VolAvgTensile_MMA/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_VolAvgTensile_MMA/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_VolAvgTensile_MMA" end time: Nov 26 12:42 MST
"Analyze_VolAvgTensile_MMA" time elapsed: 00:00:00
----------------------------------------------------------

25/26 Testing: Analyze_Thermomechanics_MMA_IPOPT
25/26 Test: Analyze_Thermomechanics_MMA_IPOPT
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Thermomechanics_MMA_IPOPT/mpirun.source" "-DTEST_NAME=Analyze_Thermomechanics_MMA_IPOPT" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_Thermomechanics_MMA_IPOPT" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/engine/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Thermomechanics_MMA_IPOPT
"Analyze_Thermomechanics_MMA_IPOPT" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Thermomechanics_MMA_IPOPT/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Thermomechanics_MMA_IPOPT/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_Thermomechanics_MMA_IPOPT/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_Thermomechanics_MMA_IPOPT" end time: Nov 26 12:42 MST
"Analyze_Thermomechanics_MMA_IPOPT" time elapsed: 00:00:00
----------------------------------------------------------

26/26 Testing: Analyze_ParallelESP_MMA
26/26 Test: Analyze_ParallelESP_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_ParallelESP_MMA/mpirun.source" "-DXMLGEN_COMMAND=../../base/src/input_generator/XMLGenerator plato_input_deck.i" "-DDATA_DIR=/projects/NT_Morph/engine/examples/Analyze_ParallelESP_MMA" "-DOUT_FILE=rocker_opt.csm" "-DGOLD_FILE=solution.csm.gold" "-DNUMDIFF_COMMAND=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h/bin/numdiff" "-DNUMDIFF_ABSOLUTE=FALSE" "-DNUMDIFF_TOLERANCE=1e-8" "-P" "/projects/NT_Morph/engine/base/config/runxmlgennumdifftest.cmake"
Directory: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_ParallelESP_MMA
"Analyze_ParallelESP_MMA" start time: Nov 26 12:42 MST
Output:
----------------------------------------------------------
Running the command:
../../base/src/input_generator/XMLGenerator plato_input_deck.i
../../base/src/input_generator/XMLGenerator plato_input_deck.i
bash: line 1: ../../base/src/input_generator/XMLGenerator: No such file or directory
Running the command:
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_ParallelESP_MMA/mpirun.source
source /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_ParallelESP_MMA/mpirun.source
bash: line 1: /projects/NT_Morph/engine/spack-build-3irf4nu/examples/Analyze_ParallelESP_MMA/mpirun.source: No such file or directory
CMake Error at /projects/NT_Morph/engine/base/config/runxmlgennumdifftest.cmake:16 (message):
  run failed


<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Failed.
"Analyze_ParallelESP_MMA" end time: Nov 26 12:42 MST
"Analyze_ParallelESP_MMA" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 26 12:42 MST

large =   0.06 sec*proc

medium =   0.17 sec*proc

small =   0.06 sec*proc

