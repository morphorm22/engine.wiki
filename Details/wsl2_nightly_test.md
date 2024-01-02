Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Updating files:  80% (8941/11134)Updating files:  81% (9019/11134)Updating files:  82% (9130/11134)Updating files:  83% (9242/11134)Updating files:  84% (9353/11134)Updating files:  85% (9464/11134)Updating files:  86% (9576/11134)Updating files:  87% (9687/11134)Updating files:  88% (9798/11134)Updating files:  89% (9910/11134)Updating files:  90% (10021/11134)Updating files:  91% (10132/11134)Updating files:  92% (10244/11134)Updating files:  93% (10355/11134)Updating files:  94% (10466/11134)Updating files:  95% (10578/11134)Updating files:  96% (10689/11134)Updating files:  97% (10800/11134)Updating files:  98% (10912/11134)Updating files:  99% (11023/11134)Updating files: 100% (11134/11134)Updating files: 100% (11134/11134), done.
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  91% (743/812)Updating files:  92% (748/812)Updating files:  93% (756/812)Updating files:  94% (764/812)Updating files:  95% (772/812)Updating files:  96% (780/812)Updating files:  97% (788/812)Updating files:  97% (792/812)Updating files:  98% (796/812)Updating files:  99% (804/812)Updating files: 100% (812/812)Updating files: 100% (812/812), done.
Cloning into 'moris'...
==> Created environment in /home/hansen/Codes/Morphorm
==> You can activate this environment with:
==>   spack env activate /home/hansen/Codes/Morphorm
==> Added repo with namespace 'plato'.
~/Codes/Morphorm/nightly/engine.wiki ~/Codes/Morphorm
Already on 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
   8baa0f8..e2068d6  master     -> origin/master
Updating 8baa0f8..e2068d6
Fast-forward
 Details/nightly_test.md | 1804 ++++++++++++++++++++++-------------------------
 build.md                |    2 +-
 builddate.md            |    2 +-
 cudamorphormtests.md    |    2 +-
 enginebuild.md          |    2 +-
 mfbuild.md              |    2 +-
 6 files changed, 843 insertions(+), 971 deletions(-)
error: branch 'working' not found.
Switched to a new branch 'working'
~/Codes/Morphorm
==> Adding morphormtests@main ^lapack ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /home/hansen/Codes/Morphorm
==> Error: trying to set variant "regression" in package "platoengine", but the package has no such variant [happened when validating 'morphormtests@main ^lapack ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk']
==> Error: trying to set variant "regression" in package "platoengine", but the package has no such variant [happened when validating 'morphormtests@main ^lapack ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk']

Test location is /home/hansen/Codes/Morphorm/morphormtests/spack-build-fimqxx3

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-fimqxx3
Failed to change working directory to "/home/hansen/Codes/Morphorm/morphormtests/spack-build-fimqxx3" : No such file or directory
cp: cannot stat '/home/hansen/Codes/Morphorm/morphormtests/spack-build-fimqxx3/Testing/Temporary/LastTest.log': No such file or directory
/home/hansen/Codes/Morphorm
On branch working
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   Details/wsl2_nightly_test.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	Details/WSL2_Mophorm_tests.md

no changes added to commit (use "git add" and/or "git commit -a")
fatal: pathspec 'Details/WSL2_Morphorm_tests.md' did not match any files
origin	git@github.com:morphorm22/engine.wiki.git (fetch)
origin	git@github.com:morphorm22/engine.wiki.git (push)
[working a949176] Tue Jan  2 02:03:03 MST 2024
 1 file changed, 40 insertions(+), 47 deletions(-)
 rewrite Details/wsl2_nightly_test.md (75%)
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
Already up to date.
Switched to branch 'working'
Current branch working is up to date.
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
                                                                                Successfully rebased and updated refs/heads/master.
To github.com:morphorm22/engine.wiki.git
   e2068d6..a949176  master -> master
Deleted branch working (was a949176).
