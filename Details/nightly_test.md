Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  91% (743/812)Updating files:  92% (748/812)Updating files:  93% (756/812)Updating files:  94% (764/812)Updating files:  95% (772/812)Updating files:  96% (780/812)Updating files:  97% (788/812)Updating files:  98% (796/812)Updating files:  99% (804/812)Updating files: 100% (812/812)Updating files: 100% (812/812), done.
Cloning into 'moris'...
==> Created environment in /projects/NT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/NT_Morph
==> Removing cached information on repositories
==> gcc@12.3.0 has been removed
==> clang@15.0.7 has been removed
==> Added repo with namespace 'plato'.
/projects/NT_Morph/nightly/engine.wiki /projects/NT_Morph
Already on 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
Already up to date.
error: branch 'working' not found.
Switched to a new branch 'working'
/projects/NT_Morph
==> Adding morphormtests@main ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /projects/NT_Morph
==> Error: trying to set variant "regression" in package "platoengine", but the package has no such variant [happened when validating 'morphormtests@main ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk']
==> Error: trying to set variant "regression" in package "platoengine", but the package has no such variant [happened when validating 'morphormtests@main ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk']
Building MORIS version of Plato!
==> Error: trying to set variant "regression" in package "platoengine", but the package has no such variant [happened when validating 'morphormtests@main ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk']
==> Error: trying to set variant "regression" in package "platoengine", but the package has no such variant [happened when validating 'morphormtests@main ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk']

Test location is /projects/NT_Morph/morphormtests/spack-build-cxmcgne

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-cxmcgne
Failed to change working directory to "/projects/NT_Morph/morphormtests/spack-build-cxmcgne" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/spack-build-cxmcgne/Testing/Temporary/LastTest.log': No such file or directory
Building MORIS-Free Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Error: trying to set variant "regression" in package "platoengine", but the package has no such variant [happened when validating 'morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk']
==> Error: trying to set variant "regression" in package "platoengine", but the package has no such variant [happened when validating 'morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk']

Test location is /projects/NT_Morph/morphormtests/spack-build-cxmcgne

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-cxmcgne
Failed to change working directory to "/projects/NT_Morph/morphormtests/spack-build-cxmcgne" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/spack-build-cxmcgne/Testing/Temporary/LastTest.log': No such file or directory
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Error: trying to set variant "regression" in package "platoengine", but the package has no such variant [happened when validating 'morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int']
==> Error: trying to set variant "regression" in package "platoengine", but the package has no such variant [happened when validating 'morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int']

Test location is /projects/NT_Morph/morphormtests/spack-build-cxmcgne

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-cxmcgne
Failed to change working directory to "/projects/NT_Morph/morphormtests/spack-build-cxmcgne" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/spack-build-cxmcgne/Testing/Temporary/LastTest.log': No such file or directory
/projects/NT_Morph
On branch working
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   Details/nightly_test.md
	modified:   builddate.md
	modified:   morisbuild.md

no changes added to commit (use "git add" and/or "git commit -a")
origin	git@github.com:morphorm22/engine.wiki.git (fetch)
origin	git@github.com:morphorm22/engine.wiki.git (push)
[working 710375b] Tue Jan  2 02:04:26 AM MST 2024
 3 files changed, 60 insertions(+), 1967 deletions(-)
 rewrite Details/nightly_test.md (98%)
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
   e2068d6..a949176  master     -> origin/master
Updating e2068d6..a949176
Fast-forward
 Details/wsl2_nightly_test.md | 53 +++++++++++++++++++-------------------------
 1 file changed, 23 insertions(+), 30 deletions(-)
Switched to branch 'working'
Rebasing (1/1)                                                                                Successfully rebased and updated refs/heads/working.
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
                                                                                Successfully rebased and updated refs/heads/master.
To github.com:morphorm22/engine.wiki.git
   a949176..cb237f5  master -> master
Deleted branch working (was cb237f5).
