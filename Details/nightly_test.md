+ echo 'Building Morphorm Nightly Test Suite!'
Building Morphorm Nightly Test Suite!
+ echo 'Cleaning build directory!'
Cleaning build directory!
+ ENGINE_WIKI=/projects/NT_Morph/nightly/engine.wiki
+ cd /projects/NT_Morph
++ pwd
+ export ROOT_DIR=/projects/NT_Morph
+ ROOT_DIR=/projects/NT_Morph
+ rm -rf spack engine analyze moris morphormtests
+ rm -rf .spack-env
+ rm spack.yaml spack.lock
rm: cannot remove 'spack.lock': No such file or directory
+ git clone git@github.com:spack/spack.git
Cloning into 'spack'...
ssh: Could not resolve hostname github.com: Temporary failure in name resolution
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
+ git clone git@github.com:Morphorm/engine.git
Cloning into 'engine'...
ssh: Could not resolve hostname github.com: Temporary failure in name resolution
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
+ git clone git@github.com:Morphorm/analyze.git
Cloning into 'analyze'...
ssh: Could not resolve hostname github.com: Temporary failure in name resolution
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
+ git clone git@github.com:Morphorm/morphormtests.git
Cloning into 'morphormtests'...
ssh: Could not resolve hostname github.com: Temporary failure in name resolution
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
+ git clone git@github.com:kkmaute/moris
Cloning into 'moris'...
ssh: Could not resolve hostname github.com: Temporary failure in name resolution
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
+ cd /projects/NT_Morph/spack
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 25: cd: /projects/NT_Morph/spack: No such file or directory
+ git checkout v0.23.1
fatal: not a git repository (or any of the parent directories): .git
+ cd /projects/NT_Morph
+ source ./spack/share/spack/setup-env.sh
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 30: ./spack/share/spack/setup-env.sh: No such file or directory
+ spack env create -d /projects/NT_Morph
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 31: spack: command not found
+ spack env activate /projects/NT_Morph
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 32: spack: command not found
+ spack clean -m
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 35: spack: command not found
+ spack rm -a
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 36: spack: command not found
+ spack compiler find
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 39: spack: command not found
+ spack compiler rm gcc@12.3.0
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 40: spack: command not found
+ spack compiler rm gcc@11.4.0
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 41: spack: command not found
+ spack compiler rm clang@15.0.7
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 42: spack: command not found
+ echo 'Building MORIS-Free Morphorm!'
Building MORIS-Free Morphorm!
+ spack repo add /projects/NT_Morph/engine/share/spack-repo/plato
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 46: spack: command not found
+ spack develop --path /projects/NT_Morph/engine -b /projects/NT_Morph/engine/build platoengine@develop
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 47: spack: command not found
+ spack develop --path /projects/NT_Morph/analyze -b /projects/NT_Morph/analyze/build platoanalyze@develop
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 48: spack: command not found
+ spack develop --path /projects/NT_Morph/morphormtests -b /projects/NT_Morph/morphormtests/build morphormtests@main
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 49: spack: command not found
+ spack develop --path /projects/NT_Morph/moris -b /projects/NT_Morph/moris/build moris@main
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 50: spack: command not found
+ spack add morphormtests@main+hex '^platoanalyze@develop~cuda~amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+analyze_tests~xtk' '^openblas' '^netlib-lapack'
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 51: spack: command not found
+ spack config add packages:all:variants:build_type=RelWithDebInfo
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 54: spack: command not found
+ pushd /projects/NT_Morph/nightly/engine.wiki
/projects/NT_Morph/nightly/engine.wiki /projects/NT_Morph
+ git checkout master
Already on 'master'
Your branch is up to date with 'origin/master'.
+ git pull origin master
ssh: Could not resolve hostname github.com: Temporary failure in name resolution
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
+ git branch -D working
error: branch 'working' not found
+ git checkout -b working
Switched to a new branch 'working'
+ popd
/projects/NT_Morph
++ date
+ echo '{"schemaVersion":1,"label":"Today is","message":"Mon Jan 19 01:00:02 AM MST 2026","color":"blue"}'
+ echo 'Building MORIS-Free Morphorm!'
Building MORIS-Free Morphorm!
+ spack concretize -f -U
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 75: spack: command not found
+ echo 'Installing Morphorm!'
Installing Morphorm!
+ spack install
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 79: spack: command not found
+ '[' 127 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"MF Build","message":"Failed","color":"red"}'
+ ENG_BUILD_DIR=/projects/NT_Morph/engine/build
+ echo ''

+ echo 'Test location is /projects/NT_Morph/engine/build'
Test location is /projects/NT_Morph/engine/build
+ echo ''

+ ctest --test-dir /projects/NT_Morph/engine/build
Internal ctest changing into directory: /projects/NT_Morph/engine/build
Failed to change working directory to "/projects/NT_Morph/engine/build" : No such file or directory
+ '[' 1 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"MFEng Tests","message":"Failed","color":"red"}'
+ MFMORPH_BUILD_DIR=/projects/NT_Morph/morphormtests/build
+ echo ''

+ echo 'Test location is /projects/NT_Morph/morphormtests/build'
Test location is /projects/NT_Morph/morphormtests/build
+ echo ''

+ ctest --test-dir /projects/NT_Morph/morphormtests/build
Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
+ '[' 1 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"MFMorp Tests","message":"Failed","color":"red"}'
+ cp /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/MFEngine_tests.md
cp: cannot stat '/projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log': No such file or directory
+ cp /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/MFMorphorm_tests.md
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
+ echo 'Building CUDA Morphorm!'
Building CUDA Morphorm!
+ cd /projects/NT_Morph
+ spack clean -m
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 151: spack: command not found
+ spack rm -a
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 152: spack: command not found
+ cd moris
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 156: cd: moris: No such file or directory
+ rm -rf 'build*'
+ cd morphormtests
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 157: cd: morphormtests: No such file or directory
+ rm -rf 'build*'
+ cd engine
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 158: cd: engine: No such file or directory
+ rm -rf 'build*'
+ cd analyze
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 159: cd: analyze: No such file or directory
+ rm -rf 'build*'
+ spack rm morphormtests@main+hex '^platoanalyze@develop~cuda~amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+analyze_tests~xtk' '^openblas' '^netlib-lapack'
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 162: spack: command not found
+ spack add morphormtests@main+cuda+hex '^platoanalyze@develop+cuda+amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk+cuda' '^openblas' '^netlib-lapack' '^cuda@11.6' '^trilinos+exodus+chaco+intrepid+shards~mumps+cuda+wrapper' gotype=int
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 164: spack: command not found
+ spack config add 'packages:all:variants:cuda_arch=86 build_type=RelWithDebInfo'
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 166: spack: command not found
+ spack compiler find
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 171: spack: command not found
+ spack compiler rm gcc@12.3.0
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 172: spack: command not found
+ spack compiler rm gcc@13.2.0
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 173: spack: command not found
+ spack compiler rm clang@15.0.7
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 174: spack: command not found
+ spack concretize -f -U
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 176: spack: command not found
+ spack install
/projects/Morphorm/engine/MorphormBuild/nightly_test_script.sh: line 178: spack: command not found
+ '[' 127 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"CUDA Build","message":"Failed","color":"red"}'
+ ENG_BUILD_DIR=/projects/NT_Morph/engine/build
+ echo ''

+ echo 'Test location is /projects/NT_Morph/engine/build'
Test location is /projects/NT_Morph/engine/build
+ echo ''

+ ctest --test-dir /projects/NT_Morph/engine/build
Internal ctest changing into directory: /projects/NT_Morph/engine/build
Failed to change working directory to "/projects/NT_Morph/engine/build" : No such file or directory
+ '[' 1 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"CUDA E Tests","message":"Failed","color":"red"}'
+ ANA_BUILD_DIR=/projects/NT_Morph/morphormtests/build
+ echo ''

+ echo 'Test location is /projects/NT_Morph/morphormtests/build'
Test location is /projects/NT_Morph/morphormtests/build
+ echo ''

+ ctest --test-dir /projects/NT_Morph/morphormtests/build
Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
+ '[' 1 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"CUDA M Tests","message":"Failed","color":"red"}'
+ cp /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/CUDAEngine_tests.md
cp: cannot stat '/projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log': No such file or directory
+ cp /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/CUDAMorphorm_tests.md
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
+ cp /projects/NT_Morph/nightly_test.log /projects/NT_Morph/nightly/engine.wiki/Details/nightly_test.md
