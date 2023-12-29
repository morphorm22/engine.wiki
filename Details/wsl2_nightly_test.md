Building Plato Nightly Test Suite!
Not cleaning build directory!
Already up to date.
Already up to date.
From github.com:spack/spack
   af49cb9724..d52fda6015  develop                    -> origin/develop
 + 7e8a421f7c...e2d84cc3b5 fix/py-torch-openblas-home -> origin/fix/py-torch-openblas-home  (forced update)
 + 796e86adf0...53b1561b91 packages/hepmc3-3.2.7      -> origin/packages/hepmc3-3.2.7  (forced update)
 + 85aaad2f64...3a80aeeb97 packages/onnx-1.15.0       -> origin/packages/onnx-1.15.0  (forced update)
 * [new branch]            papi-patch-only-for-7.1.0  -> origin/papi-patch-only-for-7.1.0
Updating af49cb9724..d52fda6015
Fast-forward
 .github/workflows/style/requirements.txt                                            |  2 +-
 lib/spack/docs/requirements.txt                                                     |  2 +-
 lib/spack/llnl/util/tty/color.py                                                    | 18 +++++++---
 lib/spack/spack/environment/shell.py                                                | 34 ++++++++++++------
 share/spack/gitlab/cloud_pipelines/configs/ci.yaml                                  |  2 +-
 share/spack/gitlab/cloud_pipelines/scripts/common/aggregate_package_logs.spack.py   | 12 +++++--
 var/spack/repos/builtin/packages/perl-json-maybexs/package.py                       | 29 ++++++++++++++++
 var/spack/repos/builtin/packages/perl-template-toolkit/package.py                   | 27 +++++++++++++++
 var/spack/repos/builtin/packages/rocm-tensile/package.py                            | 10 +++++-
 var/spack/repos/builtin/packages/unifyfs/include-sys-sysmacros.h.patch              | 43 -----------------------
 var/spack/repos/builtin/packages/unifyfs/package.py                                 | 27 ++++-----------
 var/spack/repos/builtin/packages/unifyfs/unifyfs-sysio.c.patch                      | 11 ------
 .../packages/visit/0001-fix-missing-header-includes-for-QSurfaceFormat.patch        | 76 +++++++++++++++++++++++++++++++++++++++++
 var/spack/repos/builtin/packages/visit/package.py                                   |  8 ++++-
 var/spack/repos/builtin/packages/wrf/aocc_config.inc                                | 58 +++++++++++++++++++++++++++++++
 var/spack/repos/builtin/packages/wrf/package.py                                     | 25 ++++++++++++--
 var/spack/repos/builtin/packages/xcdf/package.py                                    |  9 ++++-
 17 files changed, 293 insertions(+), 100 deletions(-)
 create mode 100644 var/spack/repos/builtin/packages/perl-json-maybexs/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-template-toolkit/package.py
 delete mode 100644 var/spack/repos/builtin/packages/unifyfs/include-sys-sysmacros.h.patch
 delete mode 100644 var/spack/repos/builtin/packages/unifyfs/unifyfs-sysio.c.patch
 create mode 100644 var/spack/repos/builtin/packages/visit/0001-fix-missing-header-includes-for-QSurfaceFormat.patch
 create mode 100644 var/spack/repos/builtin/packages/wrf/aocc_config.inc
Already up to date.
~/Codes/Morphorm/nightly/engine.wiki ~/Codes/Morphorm
Already up to date.
Switched to a new branch 'working'
~/Codes/Morphorm
==> Error: no such package: morphormtests
==> /home/hansen/Codes/Morphorm environment has no specs to install
==> Error: Package 'spack.pkg.plato.morphormtests' not found.
Use 'spack create' to create a new package.

Did you mean one of the following packages?
  r-pbkrtest
  r-mrpresso

Test location is 

CMake Error: '--test-dir' requires an argument
cp: cannot stat '/Testing/Temporary/LastTest.log': No such file or directory
