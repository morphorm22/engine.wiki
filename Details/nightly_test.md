Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  50% (108/215)Updating files:  51% (110/215)Updating files:  52% (112/215)Updating files:  53% (114/215)Updating files:  54% (117/215)Updating files:  55% (119/215)Updating files:  56% (121/215)Updating files:  57% (123/215)Updating files:  58% (125/215)Updating files:  59% (127/215)Updating files:  60% (129/215)Updating files:  61% (132/215)Updating files:  62% (134/215)Updating files:  63% (136/215)Updating files:  64% (138/215)Updating files:  65% (140/215)Updating files:  66% (142/215)Updating files:  67% (145/215)Updating files:  68% (147/215)Updating files:  69% (149/215)Updating files:  70% (151/215)Updating files:  71% (153/215)Updating files:  72% (155/215)Updating files:  73% (157/215)Updating files:  74% (160/215)Updating files:  75% (162/215)Updating files:  76% (164/215)Updating files:  77% (166/215)Updating files:  78% (168/215)Updating files:  79% (170/215)Updating files:  80% (172/215)Updating files:  81% (175/215)Updating files:  82% (177/215)Updating files:  82% (178/215)Updating files:  83% (179/215)Updating files:  84% (181/215)Updating files:  85% (183/215)Updating files:  86% (185/215)Updating files:  87% (188/215)Updating files:  88% (190/215)Updating files:  89% (192/215)Updating files:  90% (194/215)Updating files:  91% (196/215)Updating files:  92% (198/215)Updating files:  93% (200/215)Updating files:  94% (203/215)Updating files:  95% (205/215)Updating files:  96% (207/215)Updating files:  97% (209/215)Updating files:  98% (211/215)Updating files:  99% (213/215)Updating files: 100% (215/215)Updating files: 100% (215/215), done.
Cloning into 'moris'...
==> Created independent environment in: /projects/NT_Morph
==> Activate with: spack env activate /projects/NT_Morph
==> Removing cached information on repositories
==> gcc@12.3.0 has been removed
==> clang@15.0.7 has been removed
Building MORIS-Free Plato!
==> Added repo with namespace 'plato'.
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
/projects/NT_Morph/nightly/engine.wiki /projects/NT_Morph
Already on 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
Already up to date.
error: branch 'working' not found.
Switched to a new branch 'working'
/projects/NT_Morph
Building MORIS-Free Plato!
==> Concretized 1 spec:
 -   4jj7fjo  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   ghbnl2u      ^cmake@3.29.4%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   dbqqynx          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   qqpf43o              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t4d266j                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u35z4sn              ^openssl@3.3.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   wcyqkpx              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   m4g3qrg                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   olbnf5d          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   taq6ejm          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   g7m64xt      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   oo2tcq4          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   5fgx5as              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uooql2i              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fdlmb3p                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fjqjew5                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xderstg              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wtv74cb              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jepl5co                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   fxzko3x                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   osbd6h2                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   6otcnwg                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   crhe4ym              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ur2nmzk              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   vi344gp              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   mgnvyzd              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tl3w2w2              ^util-linux-uuid@2.40.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d577qhy              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   plre6gc      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wc4zgah      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cdrvxgj      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   kihyeh2          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   e3e4gbv              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wojnvlp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   f22w4z5                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   embn4xh              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fdxjmin              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2quunqn                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6djy5sl                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   umq6v5u              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ut2oh3h              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rnu35xu                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   gxx6u55              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   ambpox4              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aawbfmu                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4md2o4n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d5biljg                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bahb2xo              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7joqty5          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   73zbmxx      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kvcxoq5      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   3vr2h6g          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   lmklavm          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   h2kx27q          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   jyfhdvg              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   6gkcxcj              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oqjmiwt              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   4ierqcm              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   5xwbn57                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   qxn5zdc                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ybsaybk                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2k7ojss              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   645shg3              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   n4wi4yp              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   kbxbk6n              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   we32oh5      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   rrcs3br          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   kawncku          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   f36xdyk          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l2x7iju              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tl7ewku          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   wxublck          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   c2yvqbz              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   t7kjjrm              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t56ve2n          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   kzdvgyc              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   pble7is                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zrv2udw              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   oo6qnjw                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   skpgvcw                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3owxawm                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   nd56xnm                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   dvjfwbe                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   3zfzstt                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   tfxfruj              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6lligsp              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc [2/91]
==> No binary for gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
  Stage: 0.00s.  Install: 0.10s.  Post-install: 0.05s.  Total: 0.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
==> Installing ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 [3/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
  Stage: 0.35s.  Install: 0.00s.  Post-install: 0.06s.  Total: 0.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
==> Installing gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n [4/91]
==> No binary for gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
  Stage: 0.53s.  Install: 17.81s.  Post-install: 0.06s.  Total: 18.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
==> Installing boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i [5/91]
==> No binary for boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
  Stage: 25.04s.  Install: 1m 3.16s.  Post-install: 2.57s.  Total: 1m 30.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
==> Installing zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i [6/91]
==> No binary for zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
  Stage: 2.17s.  Autoreconf: 0.00s.  Configure: 4.73s.  Build: 0.98s.  Install: 0.12s.  Post-install: 0.02s.  Total: 8.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
==> Installing xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f [7/91]
==> No binary for xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
  Stage: 7.78s.  Autoreconf: 0.00s.  Configure: 13.76s.  Build: 3.64s.  Install: 2.67s.  Post-install: 0.06s.  Total: 27.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
==> Installing libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk [8/91]
==> No binary for libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 22.20s.  Build: 7.92s.  Install: 1.33s.  Post-install: 0.04s.  Total: 32.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
==> Installing pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn [9/91]
==> No binary for pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
  Stage: 1.93s.  Autoreconf: 0.00s.  Configure: 7.27s.  Build: 12.53s.  Install: 0.98s.  Post-install: 0.05s.  Total: 22.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
==> Installing libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz [10/91]
==> No binary for libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
  Stage: 1.97s.  Autoreconf: 0.00s.  Configure: 8.71s.  Build: 1.30s.  Install: 0.47s.  Post-install: 0.02s.  Total: 12.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
==> Installing findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour [11/91]
==> No binary for findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 1m 1.01s.  Build: 3.40s.  Install: 1.84s.  Post-install: 0.03s.  Total: 1m 7.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
==> Installing zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 [12/91]
==> No binary for zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
  Stage: 2.01s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.56s.  Post-install: 0.03s.  Total: 15.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
==> Installing libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 [13/91]
==> No binary for libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 7.74s.  Build: 0.91s.  Install: 0.22s.  Post-install: 0.01s.  Total: 9.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
==> Installing libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta [14/91]
==> No binary for libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 6.84s.  Build: 0.76s.  Install: 0.33s.  Post-install: 0.02s.  Total: 8.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
==> Installing zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6 [15/91]
==> No binary for zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6 found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
  Stage: 1.49s.  Edit: 0.71s.  Build: 0.51s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
==> Installing lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py [16/91]
==> No binary for lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
  Stage: 0.38s.  Edit: 0.00s.  Build: 1.40s.  Install: 0.14s.  Post-install: 0.02s.  Total: 1.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
==> Installing berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj [17/91]
==> No binary for berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
  Stage: 1.43s.  Autoreconf: 0.00s.  Configure: 22.58s.  Build: 5.66s.  Install: 0.84s.  Post-install: 0.03s.  Total: 30.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
==> Installing pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk [18/91]
==> No binary for pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
  Stage: 1.24s.  Autoreconf: 0.00s.  Configure: 5.17s.  Build: 1.28s.  Install: 0.43s.  Post-install: 0.02s.  Total: 8.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
==> Installing re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g [19/91]
==> No binary for re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
  Stage: 0.63s.  Configure: 8.36s.  Build: 6.83s.  Install: 0.17s.  Post-install: 0.05s.  Total: 16.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
==> Installing numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq [20/91]
==> No binary for numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 8.06s.  Build: 0.20s.  Install: 1.16s.  Post-install: 0.02s.  Total: 9.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
==> Installing util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 [21/91]
==> No binary for util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 2.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
==> Installing pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk [22/91]
==> No binary for pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
  Stage: 1.87s.  Edit: 0.00s.  Build: 1.20s.  Install: 0.00s.  Post-install: 0.01s.  Total: 3.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
==> Installing diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy [23/91]
==> No binary for diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
  Stage: 2.51s.  Autoreconf: 0.00s.  Configure: 42.23s.  Build: 1.87s.  Install: 0.96s.  Post-install: 0.04s.  Total: 47.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
==> Installing libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen [24/91]
==> No binary for libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
  Stage: 1.43s.  Autoreconf: 0.00s.  Configure: 11.99s.  Build: 1.80s.  Install: 0.57s.  Post-install: 0.07s.  Total: 15.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
==> Installing swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og [25/91]
==> No binary for swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 12.81s.  Build: 4.16s.  Install: 7.93s.  Post-install: 0.13s.  Total: 25.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
==> Installing ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 [26/91]
==> No binary for ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
  Stage: 2.42s.  Autoreconf: 0.00s.  Configure: 41.08s.  Build: 14.56s.  Install: 6.67s.  Post-install: 0.45s.  Total: 1m 5.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
==> Installing libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw [27/91]
==> No binary for libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-fxzko3xjcqtr4rylffeqzasbkqu44vuw/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw
  Stage: 1.46s.  Autoreconf: 0.00s.  Configure: 9.56s.  Build: 5.14s.  Install: 0.52s.  Post-install: 0.05s.  Total: 16.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw
==> Installing util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb [28/91]
==> No binary for util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.1.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
  Stage: 9.36s.  Autoreconf: 0.00s.  Configure: 31.43s.  Build: 0.92s.  Install: 0.75s.  Post-install: 0.06s.  Total: 42.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
==> Installing bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj [29/91]
==> No binary for bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
  Stage: 0.43s.  Install: 1.91s.  Post-install: 0.01s.  Total: 2.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
==> Installing nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln [30/91]
==> No binary for nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
  Stage: 1.83s.  Autoreconf: 0.00s.  Configure: 16.20s.  Build: 2.70s.  Install: 0.50s.  Post-install: 0.02s.  Total: 21.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
==> Installing m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi [31/91]
==> No binary for m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
  Stage: 3.92s.  Autoreconf: 0.00s.  Configure: 52.72s.  Build: 3.47s.  Install: 0.92s.  Post-install: 0.03s.  Total: 1m 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
==> Installing expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk [32/91]
==> No binary for expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
  Stage: 1.77s.  Autoreconf: 0.00s.  Configure: 9.34s.  Build: 4.61s.  Install: 0.52s.  Post-install: 0.02s.  Total: 16.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
==> Installing readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow [33/91]
==> No binary for readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 10.09s.  Build: 1.10s.  Install: 0.19s.  Post-install: 0.02s.  Total: 12.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
==> Installing libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e [34/91]
==> No binary for libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
  Stage: 3.75s.  Autoreconf: 0.00s.  Configure: 10.04s.  Build: 2.13s.  Install: 0.41s.  Post-install: 0.02s.  Total: 16.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
==> Installing tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d [35/91]
==> No binary for tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 48.76s.  Build: 3.78s.  Install: 0.91s.  Post-install: 0.04s.  Total: 54.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d
==> Installing bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e [36/91]
==> No binary for bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 41.47s.  Build: 1.91s.  Install: 1.63s.  Post-install: 0.07s.  Total: 45.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
==> Installing libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm [37/91]
==> No binary for libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 12.09s.  Build: 1.56s.  Install: 0.85s.  Post-install: 0.03s.  Total: 15.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
==> Installing sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj [38/91]
==> No binary for sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 6.44s.  Build: 1m 0.48s.  Install: 0.33s.  Post-install: 0.04s.  Total: 1m 8.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj
==> Installing gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd [39/91]
==> No binary for gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 8.71s.  Build: 2.25s.  Install: 1.05s.  Post-install: 0.03s.  Total: 12.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
==> Installing gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk [40/91]
==> No binary for gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk
  Stage: 7.03s.  Autoreconf: 0.00s.  Configure: 2m 51.10s.  Build: 1m 42.96s.  Install: 27.82s.  Post-install: 0.37s.  Total: 5m 9.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk
==> Installing libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm [41/91]
==> No binary for libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 8.16s.  Build: 1.20s.  Install: 0.35s.  Post-install: 0.01s.  Total: 10.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
==> Installing perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf [42/91]
==> No binary for perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf found: installing from source
==> Fetching http://www.cpan.org/src/5.0/perl-5.38.2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf
  Stage: 6.88s.  Configure: 1m 14.22s.  Build: 26.41s.  Install: 15.24s.  Post-install: 0.51s.  Total: 2m 3.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf
==> Installing hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h [43/91]
==> No binary for hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 23.65s.  Build: 6.01s.  Install: 1.48s.  Post-install: 0.11s.  Total: 32.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h
==> Installing libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o [44/91]
==> No binary for libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 9.63s.  Build: 1.89s.  Install: 0.37s.  Post-install: 0.02s.  Total: 12.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
==> Installing openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan [45/91]
==> No binary for openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.27/OpenBLAS-0.3.27.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan
  Stage: 2.67s.  Edit: 0.00s.  Build: 3m 31.45s.  Install: 3.37s.  Post-install: 0.11s.  Total: 3m 37.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan
==> Installing openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k [46/91]
==> No binary for openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.0.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
  Stage: 3.13s.  Install: 35.40s.  Post-install: 0.06s.  Total: 38.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
==> Installing autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif [47/91]
==> No binary for autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
  Stage: 2.12s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.27s.  Install: 0.22s.  Post-install: 0.03s.  Total: 4.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
==> Installing python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw [48/91]
==> No binary for python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw
  Stage: 5.27s.  Configure: 1m 2.68s.  Build: 19.04s.  Install: 10.79s.  Post-install: 1.43s.  Total: 1m 39.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw
==> Installing krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4 [49/91]
==> No binary for krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4 found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
  Stage: 2.55s.  Autoreconf: 0.00s.  Configure: 28.74s.  Build: 17.41s.  Install: 2.37s.  Post-install: 0.06s.  Total: 51.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
==> Installing libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h [50/91]
==> No binary for libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 19.35s.  Build: 3.53s.  Install: 0.75s.  Post-install: 0.03s.  Total: 24.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
==> Installing curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5 [51/91]
==> No binary for curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
  Stage: 3.34s.  Autoreconf: 0.00s.  Configure: 36.13s.  Build: 8.90s.  Install: 1.81s.  Post-install: 0.09s.  Total: 50.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
==> Installing automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn [52/91]
==> No binary for automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 3.42s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.04s.  Total: 4.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
==> Installing python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5 [53/91]
==> No binary for python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5 found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5
  Stage: 0.00s.  Install: 0.06s.  Post-install: 0.03s.  Total: 0.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5
==> Installing ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu [54/91]
==> No binary for ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu
  Stage: 1.82s.  Configure: 18.27s.  Install: 0.01s.  Post-install: 0.04s.  Total: 20.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu
==> Installing esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw [55/91]
==> No binary for esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
  Stage: 13.96s.  Install: 0.43s.  Post-install: 0.93s.  Total: 15.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
==> Installing openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua [56/91]
==> No binary for openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
  Stage: 1.31s.  Autoreconf: 0.00s.  Configure: 56.57s.  Build: 3.08s.  Install: 0.35s.  Post-install: 0.04s.  Total: 1m 1.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
==> Installing pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq [57/91]
==> No binary for pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 38.21s.  Build: 1m 5.51s.  Install: 6.61s.  Post-install: 0.10s.  Total: 1m 51.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq
==> Installing cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik [58/91]
==> No binary for cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.29.4/cmake-3.29.4.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik
  Stage: 2.49s.  Bootstrap: 1m 15.77s.  Build: 1m 53.82s.  Install: 2.79s.  Post-install: 1.95s.  Total: 3m 16.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik
==> Installing numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty [59/91]
==> No binary for numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty
  Stage: 0.37s.  Autoreconf: 4.26s.  Configure: 4.74s.  Build: 1.53s.  Install: 0.53s.  Post-install: 0.02s.  Total: 11.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty
==> Installing py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q [60/91]
==> No binary for py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q
  Stage: 1.65s.  Install: 2.27s.  Post-install: 0.19s.  Total: 4.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q
==> Installing googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3 [61/91]
==> No binary for googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3
  Stage: 0.49s.  Cmake: 1.41s.  Build: 12.30s.  Install: 0.17s.  Post-install: 0.04s.  Total: 14.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3
==> Installing netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb [62/91]
==> No binary for netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb
  Stage: 1.01s.  Cmake: 5.56s.  Build: 35.14s.  Install: 1.08s.  Post-install: 0.05s.  Total: 42.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb
==> Installing libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst [63/91]
==> No binary for libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst
  Stage: 0.49s.  Cmake: 0.81s.  Build: 0.86s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst
==> Installing jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd [64/91]
==> No binary for jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd
  Stage: 0.38s.  Cmake: 1.47s.  Build: 2.39s.  Install: 0.11s.  Post-install: 0.04s.  Total: 4.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd
==> Installing snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy [65/91]
==> No binary for snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy
  Stage: 0.41s.  Cmake: 4.07s.  Build: 1.22s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy
==> Installing arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42 [66/91]
==> No binary for arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42
  Stage: 0.59s.  Cmake: 0.34s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42
==> Installing metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e [67/91]
==> No binary for metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e
  Stage: 0.65s.  Cmake: 1.04s.  Build: 1.69s.  Install: 0.19s.  Post-install: 0.03s.  Total: 3.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e
==> Installing openmpi-5.0.3-kihyeh2bsa5py6y7l3xti2sgvkyyqcax [68/91]
==> No binary for openmpi-5.0.3-kihyeh2bsa5py6y7l3xti2sgvkyyqcax found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-kihyeh2bsa5py6y7l3xti2sgvkyyqcax
  Stage: 5.58s.  Autoreconf: 0.00s.  Configure: 2m 29.67s.  Build: 2m 23.92s.  Install: 25.46s.  Post-install: 0.49s.  Total: 5m 25.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-kihyeh2bsa5py6y7l3xti2sgvkyyqcax
==> Installing py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4 [69/91]
==> No binary for py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4
  Stage: 0.84s.  Install: 0.77s.  Post-install: 0.10s.  Total: 1.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4
==> Installing py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko [70/91]
==> No binary for py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko
  Stage: 1.74s.  Install: 0.48s.  Post-install: 0.03s.  Total: 2.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko
==> Installing c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs [71/91]
==> No binary for c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs
  Stage: 0.56s.  Cmake: 0.54s.  Build: 0.91s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs
==> Installing Tpmumps-3.0.4-l2x7iju3h5ycww6zyc4ucqgk7glrh3hn [72/91]
==> No binary for Tpmumps-3.0.4-l2x7iju3h5ycww6zyc4ucqgk7glrh3hn found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-l2x7iju3h5ycww6zyc4ucqgk7glrh3hn
  Stage: 1.36s.  Autoreconf: 0.74s.  Configure: 7.10s.  Build: 12.46s.  Install: 0.29s.  Post-install: 0.03s.  Total: 22.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-l2x7iju3h5ycww6zyc4ucqgk7glrh3hn
==> Installing parmetis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vxcxi5j [73/91]
==> No binary for parmetis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vxcxi5j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vxcxi5j
  Stage: 0.52s.  Cmake: 0.78s.  Build: 1.47s.  Install: 0.18s.  Post-install: 0.04s.  Total: 3.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vxcxi5j
==> Installing hdf5-1.12.2-cdrvxgjfe5qh5re2qqbe5acbvvquqgqf [74/91]
==> No binary for hdf5-1.12.2-cdrvxgjfe5qh5re2qqbe5acbvvquqgqf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-cdrvxgjfe5qh5re2qqbe5acbvvquqgqf
  Stage: 0.83s.  Cmake: 29.37s.  Build: 24.78s.  Install: 0.88s.  Post-install: 0.38s.  Total: 56.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-cdrvxgjfe5qh5re2qqbe5acbvvquqgqf
==> Installing parallel-netcdf-1.12.3-645shg3txbwv3mh7hifka4ztj7rauz3i [75/91]
==> No binary for parallel-netcdf-1.12.3-645shg3txbwv3mh7hifka4ztj7rauz3i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-645shg3txbwv3mh7hifka4ztj7rauz3i
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 31.13s.  Build: 35.06s.  Install: 1.62s.  Post-install: 0.06s.  Total: 1m 8.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-645shg3txbwv3mh7hifka4ztj7rauz3i
==> Installing py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia [76/91]
==> No binary for py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia
  Stage: 0.33s.  Install: 0.66s.  Post-install: 0.05s.  Total: 1.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia
==> Installing meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq [77/91]
==> No binary for meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq
  Stage: 2.18s.  Install: 1.63s.  Post-install: 0.10s.  Total: 4.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq
==> Installing py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud [78/91]
==> No binary for py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud
  Stage: 1.14s.  Install: 2m 35.15s.  Post-install: 0.14s.  Total: 2m 36.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud
==> Installing ipopt-3.14.5-f36xdykbjbfgi2ixlxtqop4ertl45xko [79/91]
==> No binary for ipopt-3.14.5-f36xdykbjbfgi2ixlxtqop4ertl45xko found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-f36xdykbjbfgi2ixlxtqop4ertl45xko
  Stage: 1.07s.  Autoreconf: 0.00s.  Configure: 14.33s.  Build: 1m 47.87s.  Install: 1.03s.  Post-install: 0.04s.  Total: 2m 4.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-f36xdykbjbfgi2ixlxtqop4ertl45xko
==> Installing matio-1.5.26-6gkcxcjmnrkv2uehdzdetef6f3gl3sm7 [80/91]
==> No binary for matio-1.5.26-6gkcxcjmnrkv2uehdzdetef6f3gl3sm7 found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-6gkcxcjmnrkv2uehdzdetef6f3gl3sm7
  Stage: 1.96s.  Autoreconf: 0.00s.  Configure: 10.67s.  Build: 15.49s.  Install: 0.35s.  Post-install: 0.04s.  Total: 28.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-6gkcxcjmnrkv2uehdzdetef6f3gl3sm7
==> Installing cgns-4.4.0-jyfhdvgk46fo5nxx7t7svaip2xs46cuw [81/91]
==> No binary for cgns-4.4.0-jyfhdvgk46fo5nxx7t7svaip2xs46cuw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-jyfhdvgk46fo5nxx7t7svaip2xs46cuw
  Stage: 0.56s.  Cmake: 2.53s.  Build: 26.63s.  Install: 0.33s.  Post-install: 0.05s.  Total: 30.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jyfhdvgk46fo5nxx7t7svaip2xs46cuw
==> Installing netcdf-c-4.9.2-4ierqcmsj7iyfd6rtjko6fqtbzedamgp [82/91]
==> No binary for netcdf-c-4.9.2-4ierqcmsj7iyfd6rtjko6fqtbzedamgp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-4ierqcmsj7iyfd6rtjko6fqtbzedamgp
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 29.84s.  Build: 15.38s.  Install: 1.99s.  Post-install: 0.05s.  Total: 48.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-4ierqcmsj7iyfd6rtjko6fqtbzedamgp
==> Installing py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae [83/91]
==> No binary for py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae
  Stage: 0.31s.  Install: 0.65s.  Post-install: 0.03s.  Total: 1.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae
==> Installing trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7 [84/91]
==> No binary for trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7 found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7
  Stage: 30.12s.  Cmake: 18.27s.  Build: 12m 58.71s.  Install: 4.99s.  Post-install: 3.30s.  Total: 13m 56.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7
==> Installing py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv [85/91]
==> No binary for py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv
  Stage: 0.30s.  Install: 0.78s.  Post-install: 0.03s.  Total: 1.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv
==> Installing py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5 [86/91]
==> No binary for py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5
  Stage: 1.14s.  Install: 1.20s.  Post-install: 0.03s.  Total: 2.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5
==> Installing py-numpy-1.26.4-t56ve2n6ax777atul5q4iljqg2o7o4gv [87/91]
==> No binary for py-numpy-1.26.4-t56ve2n6ax777atul5q4iljqg2o7o4gv found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-t56ve2n6ax777atul5q4iljqg2o7o4gv
  Stage: 1.71s.  Install: 49.16s.  Post-install: 0.29s.  Total: 51.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-t56ve2n6ax777atul5q4iljqg2o7o4gv
==> Installing nlopt-2.7.1-wxublckbznglkcramj2c2qkzhrpz545l [88/91]
==> No binary for nlopt-2.7.1-wxublckbznglkcramj2c2qkzhrpz545l found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-wxublckbznglkcramj2c2qkzhrpz545l
  Stage: 2.03s.  Cmake: 4.71s.  Build: 5.43s.  Install: 0.20s.  Post-install: 0.04s.  Total: 12.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-wxublckbznglkcramj2c2qkzhrpz545l
==> Installing platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2 [89/91]
==> No binary for platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2
  Stage: 0.00s.  Cmake: 3.63s.  Build: 2m 10.51s.  Install: 1.18s.  Post-install: 1.06s.  Total: 2m 16.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2
==> Installing platoanalyze-develop-kvcxoq5i7qnn43532sjmdptzfyg2cdup [90/91]
==> No binary for platoanalyze-develop-kvcxoq5i7qnn43532sjmdptzfyg2cdup found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

69 errors found in build log:
     1015    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
             3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link_sc
             ript CMakeFiles/MultipointConstraintUnitTests.dir/link.txt --verbo
             se=1
     1016    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-kihyeh2bsa5py6y7l3xti2sgvkyyqcax/bin/mpic+
             +   -march=skylake-avx512 -mtune=skylake-avx512    -O2 -g -DNDEBUG
              -rdynamic -DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylak
             e-avx512 CMakeFiles/MultipointConstraintUnitTests.dir/PlatoMultipo
             intConstraintTests.cpp.o CMakeFiles/MultipointConstraintUnitTests.
             dir/PlatoUnitTestMain.cpp.o -o MultipointConstraintUnitTests   -L/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/lib  -Wl,-rpa
             th,/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/lib:/proj
             ects/NT_Morph/analyze/build/unit_tests/util:/projects/NT_Morph/ana
             lyze/build/src:/projects/NT_Morph/analyze/build/unit_tests/BamG:/p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib:/proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/cgns-4.4.0-jyfhdvgk46fo5nxx7t7svaip2xs46cuw/lib:/projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/net
             cdf-c-4.9.2-4ierqcmsj7iyfd6rtjko6fqtbzedamgp/lib:/projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/paralle
             l-netcdf-1.12.3-645shg3txbwv3mh7hifka4ztj7rauz3i/lib:/projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/par
             metis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vxcxi5j/lib:/projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5
             .1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib:/projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbx
             bk6n6oiekalp5a4hdwh4ornzlnmx6/lib:/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojs
             sh27fsrtc4ztiucjem6u2d7zan/lib:/projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqyw
             iosz6rzyh6dtp5ebz76i/lib:/projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgx
             mpklc5cgnog5h/lib:::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::: /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp2
             75cnndaox6erbneaq2/lib/libPlatoDataLayer.a /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-d
             evelop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoInterface.a /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/l
             ibPlatoParser.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnnd
             aox6erbneaq2/lib/libPlatoExceptions.a /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develo
             p-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoConsole.a /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlato
             GeometryESP.a -locsm -legads -locsm util/libAnalyze_UnitTestUtils.
             so ../src/libanalyze.so BamG/libBamGlib.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-d
             evelop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoDataLayer.a /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/l
             ibPlatoInterface.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275c
             nndaox6erbneaq2/lib/libPlatoParser.a /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop
             -we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoExceptions.a /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPla
             toConsole.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6
             erbneaq2/lib/libPlatoGeometryESP.a -locsm -legads -locsm -legads /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libm
             uelu-adapters.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3g
             i6hztugd657ew7/lib/libmuelu.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx
             27qroo5qzbqj3gi6hztugd657ew7/lib/libpercept.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_emend.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib
             /libstk_balance_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5q
             zbqj3gi6hztugd657ew7/lib/libstk_tools_lib.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_transfer_uti
             ls_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztug
             d657ew7/lib/libstk_io_util.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx2
             7qroo5qzbqj3gi6hztugd657ew7/lib/libstk_io.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_mesh_base.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/l
             ib/libstk_transfer.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qz
             bqj3gi6hztugd657ew7/lib/libstk_search.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_topology.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/li
             bstk_expreval.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3g
             i6hztugd657ew7/lib/libstk_math.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h
             2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_coupling.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_ut
             il_command_line.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj
             3gi6hztugd657ew7/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_util_registry.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/l
             ib/libstk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qz
             bqj3gi6hztugd657ew7/lib/libstk_util_parallel.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_util_util
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew
             7/lib/libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qz
             bqj3gi6hztugd657ew7/lib/libintrepid.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libifpack2.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libanasaz
             itpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztu
             gd657ew7/lib/libModeLaplace.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx
             27qroo5qzbqj3gi6hztugd657ew7/lib/libanasaziepetra.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libanasazi.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7
             /lib/libmapvarlib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzb
             qj3gi6hztugd657ew7/lib/libsuplib_cpp.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libsuplib_c.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libsupl
             ib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657
             ew7/lib/libsupes.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libaprepro_lib.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libchaco.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libio_info
             _lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd6
             57ew7/lib/libIonit.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qz
             bqj3gi6hztugd657ew7/lib/libIotr.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIohb.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIogs.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/lib
             Iotm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd6
             57ew7/lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzb
             qj3gi6hztugd657ew7/lib/libIovs.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h
             2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIonull.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIocgns.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/
             libIopg.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztu
             gd657ew7/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qro
             o5qzbqj3gi6hztugd657ew7/lib/libIoex.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIoss.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /cgns-4.4.0-jyfhdvgk46fo5nxx7t7svaip2xs46cuw/lib/libcgns.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libnemesi
             s.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657e
             w7/lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qro
             o5qzbqj3gi6hztugd657ew7/lib/libexodus_for.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libexodus.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/netcdf-c-4.9.2-4ierqcmsj7iyfd6rtjko6fqtbzedamgp/lib/libne
             tcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/parallel-netcdf-1.12.3-645shg3txbwv3mh7hifka4ztj
             7rauz3i/lib/libpnetcdf.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzb
             qj3gi6hztugd657ew7/lib/libamesos2.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libtacho.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libbelosxpetr
             a.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657e
             w7/lib/libbelostpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo
             5qzbqj3gi6hztugd657ew7/lib/libbelosepetra.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libbelos.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libml
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew
             7/lib/libifpack.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj
             3gi6hztugd657ew7/lib/libzoltan2.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libpamgen_extras.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libpamg
             en.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657
             ew7/lib/libamesos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzb
             qj3gi6hztugd657ew7/lib/libgaleri-xpetra.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libgaleri-epetra.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib
             /libaztecoo.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6
             hztugd657ew7/lib/libxpetra-sup.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h
             2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libxpetra.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libtrilinosss.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/
             lib/libtpetraext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libtpetrainout.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libtpetra.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libtpetra
             classic.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztu
             gd657ew7/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx2
             7qroo5qzbqj3gi6hztugd657ew7/lib/libepetraext.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libtriutils.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib
             /libshards.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libzoltan.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-n4wi4yp
             p3mryzezj7yo2liks3vxcxi5j/lib/libparmetis.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0
             -oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/libmetis.so -lm /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zl
             ib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib/libz.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libepetra.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/
             libminitensor.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3g
             i6hztugd657ew7/lib/libsacado.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2k
             x27qroo5qzbqj3gi6hztugd657ew7/lib/libkokkoskernels.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/libmetis.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libte
             uchoskokkoscomm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj
             3gi6hztugd657ew7/lib/libteuchoskokkoscompat.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchosremaind
             er.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657
             ew7/lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7oj
             ssh27fsrtc4ztiucjem6u2d7zan/lib/libopenblas.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-
             0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib/libopenblas.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchos
             comm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd6
             57ew7/lib/libteuchosparameterlist.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchosparser.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libte
             uchoscore.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp
             5ebz76i/lib/libboost_stacktrace_from_exception-mt.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
             st-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace
             _from_exception.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dt
             p5ebz76i/lib/libboost_filesystem-mt.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs
             3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_filesystem.so /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_graph-m
             t.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/l
             ibboost_graph.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5
             ebz76i/lib/libboost_program_options.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs
             3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_program_options-mt.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost
             _regex.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/
             lib/libboost_regex-mt.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6r
             zyh6dtp5ebz76i/lib/libboost_wserialization.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85
             .0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_serialization.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboo
             st_serialization-mt.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzy
             h6dtp5ebz76i/lib/libboost_wserialization-mt.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
             5.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_basic
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/li
             bboost_stacktrace_addr2line-mt.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfh
             qywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_basic-mt.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_sta
             cktrace_noop.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5e
             bz76i/lib/libboost_stacktrace_noop-mt.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rr
             cs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_backtrace-m
             t.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/l
             ibboost_stacktrace_addr2line.so /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqy
             wiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_backtrace.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_syst
             em-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/l
             ib/libboost_system.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3g
             i6hztugd657ew7/lib/libkokkossimd.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokkosalgorithms.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/lib
             kokkoscontainers.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libkokkoscore.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-
             fdxjminm62slkebnhgxmpklc5cgnog5h/lib/libhwloc.so /usr/lib/x86_64-l
             inux-gnu/libdl.a
     1017    [ 94%] Linking CXX executable SolverInterfaceUnitTests
     1018    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
             3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link_sc
             ript CMakeFiles/SolverInterfaceUnitTests.dir/link.txt --verbose=1
     1019    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-kihyeh2bsa5py6y7l3xti2sgvkyyqcax/bin/mpic+
             +   -march=skylake-avx512 -mtune=skylake-avx512    -O2 -g -DNDEBUG
              -rdynamic -DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylak
             e-avx512 CMakeFiles/SolverInterfaceUnitTests.dir/PlatoSolverInterf
             aceTests.cpp.o CMakeFiles/SolverInterfaceUnitTests.dir/PlatoUnitTe
             stMain.cpp.o -o SolverInterfaceUnitTests   -L/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-
             g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/lib  -Wl,-rpath,/projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121
             Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/lib:/projects/NT_Morph/analyz
             e/build/unit_tests/util:/projects/NT_Morph/analyze/build/src:/proj
             ects/NT_Morph/analyze/build/unit_tests/BamG:/projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib:/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jyfh
             dvgk46fo5nxx7t7svaip2xs46cuw/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-4ierqcms
             j7iyfd6rtjko6fqtbzedamgp/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-645s
             hg3txbwv3mh7hifka4ztj7rauz3i/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-n4wi4ypp
             3mryzezj7yo2liks3vxcxi5j/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdaui
             mehvzz5a3ecqslc2e/lib:/projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4
             ornzlnmx6/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u
             2d7zan/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
             /lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h/lib:::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             : /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/l
             ib/libPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp
             275cnndaox6erbneaq2/lib/libPlatoInterface.a /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-
             develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoParser.a /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/lib
             PlatoExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cn
             ndaox6erbneaq2/lib/libPlatoConsole.a /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop
             -we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoGeometryESP.a -locsm
              -legads -locsm util/libAnalyze_UnitTestUtils.so ../src/libanalyze
             .so BamG/libBamGlib.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp
             275cnndaox6erbneaq2/lib/libPlatoDataLayer.a /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-
             develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoInterface.a /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/
             libPlatoParser.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnn
             daox6erbneaq2/lib/libPlatoExceptions.a /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-devel
             op-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoConsole.a /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlat
             oGeometryESP.a -locsm -legads -locsm -legads /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libmuelu-adapters.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/l
             ibmuelu.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztu
             gd657ew7/lib/libpercept.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qr
             oo5qzbqj3gi6hztugd657ew7/lib/libstk_emend.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_balance_lib.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7
             /lib/libstk_tools_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo
             5qzbqj3gi6hztugd657ew7/lib/libstk_transfer_utils_lib.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_i
             o_util.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztug
             d657ew7/lib/libstk_io.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo
             5qzbqj3gi6hztugd657ew7/lib/libstk_mesh_base.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_transfer.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/
             lib/libstk_search.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzb
             qj3gi6hztugd657ew7/lib/libstk_topology.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_expreval.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/l
             ibstk_math.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libstk_coupling.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_util_command_line.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib
             /libstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzb
             qj3gi6hztugd657ew7/lib/libstk_util_registry.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_util_env.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/
             lib/libstk_util_parallel.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27q
             roo5qzbqj3gi6hztugd657ew7/lib/libstk_util_util.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libintrepid2.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/
             lib/libintrepid.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj
             3gi6hztugd657ew7/lib/libifpack2.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libanasazitpetra.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libMode
             Laplace.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztu
             gd657ew7/lib/libanasaziepetra.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2
             kx27qroo5qzbqj3gi6hztugd657ew7/lib/libanasazi.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libmapvarlib.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/l
             ib/libsuplib_cpp.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libsuplib_c.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libsuplib.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libsupes.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/li
             b/libaprepro_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libchaco.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h
             2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libio_info_lib.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIonit.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/
             lib/libIotr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6
             hztugd657ew7/lib/libIohb.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27q
             roo5qzbqj3gi6hztugd657ew7/lib/libIogs.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIotm.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIogn.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/l
             ib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libIonull.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27
             qroo5qzbqj3gi6hztugd657ew7/lib/libIocgns.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIopg.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIoex
             nl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657
             ew7/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj
             3gi6hztugd657ew7/lib/libIoss.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jyfhdvgk
             46fo5nxx7t7svaip2xs46cuw/lib/libcgns.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libnemesis.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libexoIIv2for
             32.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657
             ew7/lib/libexodus_for.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo
             5qzbqj3gi6hztugd657ew7/lib/libexodus.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.
             9.2-4ierqcmsj7iyfd6rtjko6fqtbzedamgp/lib/libnetcdf.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pa
             rallel-netcdf-1.12.3-645shg3txbwv3mh7hifka4ztj7rauz3i/lib/libpnetc
             df.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/l
             ib/libamesos2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3g
             i6hztugd657ew7/lib/libtacho.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx
             27qroo5qzbqj3gi6hztugd657ew7/lib/libbelosxpetra.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libbelostpetr
             a.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657e
             w7/lib/libbelosepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo
             5qzbqj3gi6hztugd657ew7/lib/libbelos.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libml.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libifpack.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib
             /libzoltan2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6
             hztugd657ew7/lib/libpamgen_extras.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libpamgen.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libamesos.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/l
             ib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5q
             zbqj3gi6hztugd657ew7/lib/libgaleri-epetra.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libaztecoo.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/lib
             xpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libxpetra.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27
             qroo5qzbqj3gi6hztugd657ew7/lib/libtrilinosss.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libtpetraext.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/li
             b/libtpetrainout.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libtpetra.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libtpetraclassic.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokk
             ostsqr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztug
             d657ew7/lib/libepetraext.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27q
             roo5qzbqj3gi6hztugd657ew7/lib/libtriutils.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libshards.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libz
             oltan.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/parmetis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vx
             cxi5j/lib/libparmetis.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehv
             zz5a3ecqslc2e/lib/libmetis.so -lm /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oie
             kalp5a4hdwh4ornzlnmx6/lib/libz.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27
             qroo5qzbqj3gi6hztugd657ew7/lib/libepetra.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libminitensor.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/l
             ibsacado.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hzt
             ugd657ew7/lib/libkokkoskernels.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmi
             wtqm6hdauimehvzz5a3ecqslc2e/lib/libmetis.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchoskokkoscomm.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib
             /libteuchoskokkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qr
             oo5qzbqj3gi6hztugd657ew7/lib/libteuchosremainder.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchosnu
             merics.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6
             u2d7zan/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsr
             tc4ztiucjem6u2d7zan/lib/libopenblas.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h
             2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchoscomm.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchos
             parameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3g
             i6hztugd657ew7/lib/libteuchosparser.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchoscore.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost
             _stacktrace_from_exception-mt.so /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhq
             ywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_from_exception.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboos
             t_filesystem-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dt
             p5ebz76i/lib/libboost_filesystem.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3br
             fhqywiosz6rzyh6dtp5ebz76i/lib/libboost_graph-mt.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_graph.so /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_
             program_options.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dt
             p5ebz76i/lib/libboost_program_options-mt.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0
             -rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_regex.so /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_regex-m
             t.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/l
             ibboost_wserialization.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6
             rzyh6dtp5ebz76i/lib/libboost_serialization.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85
             .0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_serialization-mt.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/lib
             boost_wserialization-mt.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz
             6rzyh6dtp5ebz76i/lib/libboost_stacktrace_basic.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
             1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_ad
             dr2line-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz
             76i/lib/libboost_stacktrace_basic-mt.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrc
             s3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_noop.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_s
             tacktrace_noop-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6
             dtp5ebz76i/lib/libboost_stacktrace_backtrace-mt.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_a
             ddr2line.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76
             i/lib/libboost_stacktrace_backtrace.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs
             3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_system-mt.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/b
             oost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_system.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/l
             ibkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi
             6hztugd657ew7/lib/libkokkosalgorithms.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokkoscontainers.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/li
             b/libkokkoscore.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxm
             pklc5cgnog5h/lib/libhwloc.so /usr/lib/x86_64-linux-gnu/libdl.a
     1020    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex8_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool&
             ) const':
  >> 1021    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:241:32
             : error: 'Hex8' in namespace 'Plato' does not name a type
     1022      241 |     using ElementType = Plato::Hex8;
     1023          |                                ^~~~
  >> 1024    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:242:31
             : error: 'ElementType' was not declared in this scope
     1025      242 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1026          |                               ^~~~~~~~~~~
  >> 1027    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:242:57
             : error: template argument 1 is invalid
     1028      242 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1029          |                                                         ^
  >> 1030    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:242:69
             : error: invalid user-defined conversion from 'std::shared_ptr<Pla
             to::EngineMesh>' to 'int' [-fpermissive]
     1031      242 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1032          |                                                           
                       ^~~~~
     1033    In file included from /usr/include/c++/11/bits/shared_ptr.h:53,
     1034                     from /usr/include/c++/11/memory:77,
     1035                     from /projects/NT_Morph/analyze/src/PlatoMesh.hpp
             :3,
     1036                     from /projects/NT_Morph/analyze/unit_tests/util/P
             latoTestHelpers.hpp:4,
     1037                     from /projects/NT_Morph/analyze/unit_tests/PlatoM
             eshMapTests.cpp:1:
     1038    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note: candidat
             e is: 'std::__shared_ptr<_Tp, _Lp>::operator bool() const [with _T
             p = Plato::EngineMesh; __gnu_cxx::_Lock_policy _Lp = __gnu_cxx::_S
             _atomic]' (near match)
     1039     1299 |       explicit operator bool() const noexcept
     1040          |                ^~~~~~~~
     1041    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note:   return
              type 'bool' of explicit conversion function cannot be converted t
             o 'int' with a qualification conversion
  >> 1042    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:245:53
             : error: 'ElementType' is not a class, namespace, or enumeration
     1043      245 |     Plato::ScalarMultiVector tBases("basis values", Elemen
             tType::mNumNodesPerCell, tNElems);
     1044          |                                                     ^~~~~~
             ~~~~~
     1045    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In la
             mbda function:
  >> 1046    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:254:66
             : error: template argument 1 is invalid
     1047      254 |         Plato::Array<ElementType::mNumNodesPerCell, Plato:
             :Scalar> tElemBases(0.0);
     1048          |                                                           
                    ^
  >> 1049    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:255:65
             : error: template argument 1 is invalid
     1050      255 |         Plato::Array<ElementType::mNumSpatialDims, Plato::
             Scalar> tInPoint(0.0);
     1051          |                                                           
                   ^
  >> 1052    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:258:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1053      258 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1054          |                                 ^~~~~~~~~~~
  >> 1055    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:260:55
             : error: 'ElementType' is not a class, namespace, or enumeration
     1056      260 |             auto iVertOrdinal = tCells2Nodes(aOrdinal*Elem
             entType::mNumNodesPerCell+iVert);
     1057          |                                                       ^~~~
             ~~~~~~~
  >> 1058    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:261:34
             : error: 'ElementType' is not a class, namespace, or enumeration
     1059      261 |             for(int iDim=0; iDim<ElementType::mNumSpatialD
             ims; iDim++)
     1060          |                                  ^~~~~~~~~~~
  >> 1061    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:263:25
             : error: 'tInPoint' cannot be used as a function
     1062      263 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1063          |                 ~~~~~~~~^~~~~~
  >> 1064    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:263:56
             : error: 'ElementType' is not a class, namespace, or enumeration
     1065      263 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1066          |                                                        ^~~
             ~~~~~~~~
  >> 1067    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:264:35
             : error: 'ElementType' is not a class, namespace, or enumeration
     1068      264 |                                 / ElementType::mNumNodesPe
             rCell;
     1069          |                                   ^~~~~~~~~~~
  >> 1070    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:268:51
             : error: 'ElementType' is not a class, namespace, or enumeration
     1071      268 |         auto iVertOrdinal = tCells2Nodes(aOrdinal*ElementT
             ype::mNumNodesPerCell+iVert);
     1072          |                                                   ^~~~~~~~
             ~~~
  >> 1073    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:269:30
             : error: 'ElementType' is not a class, namespace, or enumeration
     1074      269 |         for(int iDim=0; iDim<ElementType::mNumSpatialDims;
              iDim++)
     1075          |                              ^~~~~~~~~~~
  >> 1076    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:271:21
             : error: 'tInPoint' cannot be used as a function
     1077      271 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1078          |             ~~~~~~~~^~~~~~
  >> 1079    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:271:52
             : error: 'ElementType' is not a class, namespace, or enumeration
     1080      271 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1081          |                                                    ^~~~~~~
             ~~~~
  >> 1082    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:272:21
             : error: 'tInPoint' cannot be used as a function
     1083      272 |             tInPoint(iDim) /= 2;
     1084          |             ~~~~~~~~^~~~~~
  >> 1085    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:275:18
             : error: 'tGetBasis' cannot be used as a function
     1086      275 |         tGetBasis(aOrdinal, tInPoint, tElemBases);
     1087          |         ~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >> 1088    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:277:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1089      277 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1090          |                                 ^~~~~~~~~~~
  >> 1091    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:279:49
             : error: 'tElemBases' cannot be used as a function
     1092      279 |             tBases(iVert, aOrdinal) = tElemBases(iVert);
     1093          |                                       ~~~~~~~~~~^~~~~~~
     1094    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex8_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool&
             ) const':
  >> 1095    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:292:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1096      292 |         for(int iNode=0; iNode<(ElementType::mNumNodesPerC
             ell); iNode++)
     1097          |                                 ^~~~~~~~~~~
     1098    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Quad4_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1099    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:330:32
             : error: 'Quad4' in namespace 'Plato' does not name a type
     1100      330 |     using ElementType = Plato::Quad4;
     1101          |                                ^~~~~
  >> 1102    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:331:31
             : error: 'ElementType' was not declared in this scope
     1103      331 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1104          |                               ^~~~~~~~~~~
  >> 1105    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:331:57
             : error: template argument 1 is invalid
     1106      331 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1107          |                                                         ^
  >> 1108    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:331:69
             : error: invalid user-defined conversion from 'std::shared_ptr<Pla
             to::EngineMesh>' to 'int' [-fpermissive]
     1109      331 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1110          |                                                           
                       ^~~~~
     1111    In file included from /usr/include/c++/11/bits/shared_ptr.h:53,
     1112                     from /usr/include/c++/11/memory:77,
     1113                     from /projects/NT_Morph/analyze/src/PlatoMesh.hpp
             :3,
     1114                     from /projects/NT_Morph/analyze/unit_tests/util/P
             latoTestHelpers.hpp:4,
     1115                     from /projects/NT_Morph/analyze/unit_tests/PlatoM
             eshMapTests.cpp:1:
     1116    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note: candidat
             e is: 'std::__shared_ptr<_Tp, _Lp>::operator bool() const [with _T
             p = Plato::EngineMesh; __gnu_cxx::_Lock_policy _Lp = __gnu_cxx::_S
             _atomic]' (near match)
     1117     1299 |       explicit operator bool() const noexcept
     1118          |                ^~~~~~~~
     1119    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note:   return
              type 'bool' of explicit conversion function cannot be converted t
             o 'int' with a qualification conversion
  >> 1120    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:334:53
             : error: 'ElementType' is not a class, namespace, or enumeration
     1121      334 |     Plato::ScalarMultiVector tBases("basis values", Elemen
             tType::mNumNodesPerCell, tNElems);
     1122          |                                                     ^~~~~~
             ~~~~~
     1123    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In la
             mbda function:
  >> 1124    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:343:66
             : error: template argument 1 is invalid
     1125      343 |         Plato::Array<ElementType::mNumNodesPerCell, Plato:
             :Scalar> tElemBases(0.0);
     1126          |                                                           
                    ^
  >> 1127    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:344:65
             : error: template argument 1 is invalid
     1128      344 |         Plato::Array<ElementType::mNumSpatialDims, Plato::
             Scalar> tInPoint(0.0);
     1129          |                                                           
                   ^
  >> 1130    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:347:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1131      347 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1132          |                                 ^~~~~~~~~~~
  >> 1133    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:349:55
             : error: 'ElementType' is not a class, namespace, or enumeration
     1134      349 |             auto iVertOrdinal = tCells2Nodes(aOrdinal*Elem
             entType::mNumNodesPerCell+iVert);
     1135          |                                                       ^~~~
             ~~~~~~~
  >> 1136    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:350:34
             : error: 'ElementType' is not a class, namespace, or enumeration
     1137      350 |             for(int iDim=0; iDim<ElementType::mNumSpatialD
             ims; iDim++)
     1138          |                                  ^~~~~~~~~~~
  >> 1139    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:352:25
             : error: 'tInPoint' cannot be used as a function
     1140      352 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1141          |                 ~~~~~~~~^~~~~~
  >> 1142    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:352:56
             : error: 'ElementType' is not a class, namespace, or enumeration
     1143      352 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1144          |                                                        ^~~
             ~~~~~~~~
  >> 1145    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:353:35
             : error: 'ElementType' is not a class, namespace, or enumeration
     1146      353 |                                 / ElementType::mNumNodesPe
             rCell;
     1147          |                                   ^~~~~~~~~~~
  >> 1148    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:357:51
             : error: 'ElementType' is not a class, namespace, or enumeration
     1149      357 |         auto iVertOrdinal = tCells2Nodes(aOrdinal*ElementT
             ype::mNumNodesPerCell+iVert);
     1150          |                                                   ^~~~~~~~
             ~~~
  >> 1151    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:358:30
             : error: 'ElementType' is not a class, namespace, or enumeration
     1152      358 |         for(int iDim=0; iDim<ElementType::mNumSpatialDims;
              iDim++)
     1153          |                              ^~~~~~~~~~~
  >> 1154    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:360:21
             : error: 'tInPoint' cannot be used as a function
     1155      360 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1156          |             ~~~~~~~~^~~~~~
  >> 1157    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:360:52
             : error: 'ElementType' is not a class, namespace, or enumeration
     1158      360 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1159          |                                                    ^~~~~~~
             ~~~~
  >> 1160    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:361:21
             : error: 'tInPoint' cannot be used as a function
     1161      361 |             tInPoint(iDim) /= 2;
     1162          |             ~~~~~~~~^~~~~~
  >> 1163    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:364:18
             : error: 'tGetBasis' cannot be used as a function
     1164      364 |         tGetBasis(aOrdinal, tInPoint, tElemBases);
     1165          |         ~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >> 1166    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:366:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1167      366 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1168          |                                 ^~~~~~~~~~~
  >> 1169    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:368:49
             : error: 'tElemBases' cannot be used as a function
     1170      368 |             tBases(iVert, aOrdinal) = tElemBases(iVert);
     1171          |                                       ~~~~~~~~~~^~~~~~~
     1172    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Quad4_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1173    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:380:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1174      380 |         for(int iNode=0; iNode<(ElementType::mNumNodesPerC
             ell); iNode++)
     1175          |                                 ^~~~~~~~~~~
     1176    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex27_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1177    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:421:32
             : error: 'Hex27' in namespace 'Plato' does not name a type
     1178      421 |     using ElementType = Plato::Hex27;
     1179          |                                ^~~~~
     1180    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1181    [ 94%] Built target VolumeAverageCriterionUnitTests
  >> 1182    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:422:31
             : error: 'ElementType' was not declared in this scope
     1183      422 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1184          |                               ^~~~~~~~~~~
  >> 1185    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:422:57
             : error: template argument 1 is invalid
     1186      422 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1187          |                                                         ^
  >> 1188    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:422:69
             : error: invalid user-defined conversion from 'std::shared_ptr<Pla
             to::EngineMesh>' to 'int' [-fpermissive]
     1189      422 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1190          |                                                           
                       ^~~~~
     1191    In file included from /usr/include/c++/11/bits/shared_ptr.h:53,
     1192                     from /usr/include/c++/11/memory:77,
     1193                     from /projects/NT_Morph/analyze/src/PlatoMesh.hpp
             :3,
     1194                     from /projects/NT_Morph/analyze/unit_tests/util/P
             latoTestHelpers.hpp:4,
     1195                     from /projects/NT_Morph/analyze/unit_tests/PlatoM
             eshMapTests.cpp:1:
     1196    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note: candidat
             e is: 'std::__shared_ptr<_Tp, _Lp>::operator bool() const [with _T
             p = Plato::EngineMesh; __gnu_cxx::_Lock_policy _Lp = __gnu_cxx::_S
             _atomic]' (near match)
     1197     1299 |       explicit operator bool() const noexcept
     1198          |                ^~~~~~~~
     1199    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note:   return
              type 'bool' of explicit conversion function cannot be converted t
             o 'int' with a qualification conversion
  >> 1200    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:425:53
             : error: 'ElementType' is not a class, namespace, or enumeration
     1201      425 |     Plato::ScalarMultiVector tBases("basis values", Elemen
             tType::mNumNodesPerCell, tNElems);
     1202          |                                                     ^~~~~~
             ~~~~~
     1203    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In la
             mbda function:
  >> 1204    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:434:66
             : error: template argument 1 is invalid
     1205      434 |         Plato::Array<ElementType::mNumNodesPerCell, Plato:
             :Scalar> tElemBases(0.0);
     1206          |                                                           
                    ^
  >> 1207    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:435:65
             : error: template argument 1 is invalid
     1208      435 |         Plato::Array<ElementType::mNumSpatialDims, Plato::
             Scalar> tInPoint(0.0);
     1209          |                                                           
                   ^
  >> 1210    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:438:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1211      438 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1212          |                                 ^~~~~~~~~~~
  >> 1213    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:440:55
             : error: 'ElementType' is not a class, namespace, or enumeration
     1214      440 |             auto iVertOrdinal = tCells2Nodes(aOrdinal*Elem
             entType::mNumNodesPerCell+iVert);
     1215          |                                                       ^~~~
             ~~~~~~~
  >> 1216    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:441:34
             : error: 'ElementType' is not a class, namespace, or enumeration
     1217      441 |             for(int iDim=0; iDim<ElementType::mNumSpatialD
             ims; iDim++)
     1218          |                                  ^~~~~~~~~~~
  >> 1219    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:443:25
             : error: 'tInPoint' cannot be used as a function
     1220      443 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1221          |                 ~~~~~~~~^~~~~~
  >> 1222    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:443:56
             : error: 'ElementType' is not a class, namespace, or enumeration
     1223      443 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1224          |                                                        ^~~
             ~~~~~~~~
  >> 1225    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:444:35
             : error: 'ElementType' is not a class, namespace, or enumeration
     1226      444 |                                 / ElementType::mNumNodesPe
             rCell;
     1227          |                                   ^~~~~~~~~~~
  >> 1228    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:448:51
             : error: 'ElementType' is not a class, namespace, or enumeration
     1229      448 |         auto iVertOrdinal = tCells2Nodes(aOrdinal*ElementT
             ype::mNumNodesPerCell+iVert);
     1230          |                                                   ^~~~~~~~
             ~~~
  >> 1231    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:449:30
             : error: 'ElementType' is not a class, namespace, or enumeration
     1232      449 |         for(int iDim=0; iDim<ElementType::mNumSpatialDims;
              iDim++)
     1233          |                              ^~~~~~~~~~~
  >> 1234    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:451:21
             : error: 'tInPoint' cannot be used as a function
     1235      451 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1236          |             ~~~~~~~~^~~~~~
  >> 1237    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:451:52
             : error: 'ElementType' is not a class, namespace, or enumeration
     1238      451 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1239          |                                                    ^~~~~~~
             ~~~~
  >> 1240    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:452:21
             : error: 'tInPoint' cannot be used as a function
     1241      452 |             tInPoint(iDim) /= 2;
     1242          |             ~~~~~~~~^~~~~~
  >> 1243    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:455:18
             : error: 'tGetBasis' cannot be used as a function
     1244      455 |         tGetBasis(aOrdinal, tInPoint, tElemBases);
     1245          |         ~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >> 1246    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:457:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1247      457 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1248          |                                 ^~~~~~~~~~~
  >> 1249    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:459:49
             : error: 'tElemBases' cannot be used as a function
     1250      459 |             tBases(iVert, aOrdinal) = tElemBases(iVert);
     1251          |                                       ~~~~~~~~~~^~~~~~~
     1252    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex27_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1253    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:479:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1254      479 |         for(int iNode=0; iNode<(ElementType::mNumNodesPerC
             ell); iNode++)
     1255          |                                 ^~~~~~~~~~~
     1256    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1257    [ 94%] Built target ElastostaticUnitTests
     1258    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1259    [ 94%] Built target CriterionStateResponseUnitTests

     ...

     1287    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmp
             i-5.0.3-kihyeh2bsa5py6y7l3xti2sgvkyyqcax/bin/mpic++ -DBOOST_NO_AUT
             O_PTR=1 -DH5_BUILT_AS_DYNAMIC_LIB -DKOKKOS_DEPENDENCE -DPLATOANALY
             ZE_USE_EXPLICIT_INSTANTIATION -DPLATO_ELLIPTIC -DPLATO_EPETRA -DPL
             ATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DPLATO_MECHANICAL -D
             PLATO_MESHMAP -DPLATO_MICROMORPHIC -DPLATO_PARABOLIC -DPLATO_TACHO
              -DPLATO_TPETRA -D_FILE_OFFSET_BITS=64 -D_GNU_SOURCE -D_LARGEFILE6
             4_SOURCE -D_LARGEFILE_SOURCE -D_POSIX_C_SOURCE=200809L -I/projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/include -I/projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/p
             ython-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw/include/python3.11 -
             I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/in
             clude -I/projects/NT_Morph/analyze/src -I/projects/NT_Morph/analyz
             e/unit_tests/BamG -I/projects/NT_Morph/analyze/build/src -isystem 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/hdf5-1.12.2-cdrvxgjfe5qh5re2qqbe5acbvvquqgqf/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5e
             bz76i/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduu
             g24xcqvwb42/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrc
             nuwduug24xcqvwb42/include/details -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-f
             dxjminm62slkebnhgxmpklc5cgnog5h/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openbla
             s-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/parmetis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vxcxi5j/include -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/netcdf-c-4.9.2-4ierqcmsj7iyfd6rtjko6fqtbzed
             amgp/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-645shg3txbw
             v3mh7hifka4ztj7rauz3i/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jyfhdv
             gk46fo5nxx7t7svaip2xs46cuw/include -march=skylake-avx512 -mtune=sk
             ylake-avx512    -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=skyla
             ke-avx512 -MD -MT unit_tests/CMakeFiles/AnalyzeAppIntxTests.dir/Pl
             atoUnitTestMain.cpp.o -MF CMakeFiles/AnalyzeAppIntxTests.dir/Plato
             UnitTestMain.cpp.o.d -o CMakeFiles/AnalyzeAppIntxTests.dir/PlatoUn
             itTestMain.cpp.o -c /projects/NT_Morph/analyze/unit_tests/PlatoUni
             tTestMain.cpp
     1288    [ 95%] Linking CXX executable TachoSolverUnitTests
     1289    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
             3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link_sc
             ript CMakeFiles/TachoSolverUnitTests.dir/link.txt --verbose=1
     1290    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-kihyeh2bsa5py6y7l3xti2sgvkyyqcax/bin/mpic+
             +   -march=skylake-avx512 -mtune=skylake-avx512    -O2 -g -DNDEBUG
              -rdynamic -DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylak
             e-avx512 CMakeFiles/TachoSolverUnitTests.dir/TachoSolverTests.cpp.
             o CMakeFiles/TachoSolverUnitTests.dir/PlatoUnitTestMain.cpp.o -o T
             achoSolverUnitTests   -L/projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4
             wrwqqrwkxhw/lib  -Wl,-rpath,/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2
             mcq4wrwqqrwkxhw/lib:/projects/NT_Morph/analyze/build/unit_tests/ut
             il:/projects/NT_Morph/analyze/build/src:/projects/NT_Morph/analyze
             /build/unit_tests/BamG:/projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3
             gi6hztugd657ew7/lib:/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jyfhdvgk46fo5nxx7t7svaip2
             xs46cuw/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/netcdf-c-4.9.2-4ierqcmsj7iyfd6rtjko6fqtbzeda
             mgp/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/parallel-netcdf-1.12.3-645shg3txbwv3mh7hifka4ztj
             7rauz3i/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/parmetis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vxcx
             i5j/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib
             :/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib:/projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib:/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-
             2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h/lib::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             :::::::::::::::::::::::::::::::::::::::::::::: /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengi
             ne-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoDataLayer.
             a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/l
             ib/libPlatoInterface.a /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp
             275cnndaox6erbneaq2/lib/libPlatoParser.a /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-dev
             elop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoExceptions.a /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/li
             bPlatoConsole.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnnd
             aox6erbneaq2/lib/libPlatoGeometryESP.a -locsm -legads -locsm util/
             libAnalyze_UnitTestUtils.so ../src/libanalyze.so BamG/libBamGlib.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/l
             ib/libPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp
             275cnndaox6erbneaq2/lib/libPlatoInterface.a /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-
             develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoParser.a /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/lib
             PlatoExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cn
             ndaox6erbneaq2/lib/libPlatoConsole.a /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop
             -we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoGeometryESP.a -locsm
              -legads -locsm -legads /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj
             3gi6hztugd657ew7/lib/libmuelu-adapters.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libmuelu.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libperce
             pt.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657
             ew7/lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5
             qzbqj3gi6hztugd657ew7/lib/libstk_balance_lib.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_tools_lib
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew
             7/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_io_util.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_io
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew
             7/lib/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qro
             o5qzbqj3gi6hztugd657ew7/lib/libstk_transfer.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_search.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/li
             b/libstk_topology.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzb
             qj3gi6hztugd657ew7/lib/libstk_expreval.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_math.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libst
             k_coupling.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libstk_util_command_line.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_util_diag.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/li
             b/libstk_util_registry.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qro
             o5qzbqj3gi6hztugd657ew7/lib/libstk_util_env.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_util_paral
             lel.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd65
             7ew7/lib/libstk_util_util.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27
             qroo5qzbqj3gi6hztugd657ew7/lib/libintrepid2.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libintrepid.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/
             libifpack2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libanasazitpetra.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libModeLaplace.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libanasa
             ziepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hzt
             ugd657ew7/lib/libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27q
             roo5qzbqj3gi6hztugd657ew7/lib/libmapvarlib.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libsuplib_cpp.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib
             /libsuplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi
             6hztugd657ew7/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx
             27qroo5qzbqj3gi6hztugd657ew7/lib/libsupes.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libaprepro_lib.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib
             /libchaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hz
             tugd657ew7/lib/libio_info_lib.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2
             kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIonit.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIotr.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libI
             ohb.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd65
             7ew7/lib/libIogs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libIotm.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2
             kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIogn.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIovs.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIo
             null.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd6
             57ew7/lib/libIocgns.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5q
             zbqj3gi6hztugd657ew7/lib/libIopg.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIoexnl.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIoex.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/
             libIoss.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/cgns-4.4.0-jyfhdvgk46fo5nxx7t7svaip2xs46
             cuw/lib/libcgns.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libnemesis.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx2
             7qroo5qzbqj3gi6hztugd657ew7/lib/libexoIIv2for32.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libexodus_for
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew
             7/lib/libexodus.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-4ierqcmsj7iyfd6rt
             jko6fqtbzedamgp/lib/libnetcdf.so /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-
             645shg3txbwv3mh7hifka4ztj7rauz3i/lib/libpnetcdf.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libamesos2.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/li
             btacho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztug
             d657ew7/lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx2
             7qroo5qzbqj3gi6hztugd657ew7/lib/libbelostpetra.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libbelosepetra
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew
             7/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3
             gi6hztugd657ew7/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27
             qroo5qzbqj3gi6hztugd657ew7/lib/libifpack.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libzoltan2.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libp
             amgen_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi
             6hztugd657ew7/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx
             27qroo5qzbqj3gi6hztugd657ew7/lib/libamesos.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libgaleri-xpetra.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/
             lib/libgaleri-epetra.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5
             qzbqj3gi6hztugd657ew7/lib/libaztecoo.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libxpetra-sup.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libxp
             etra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd6
             57ew7/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qr
             oo5qzbqj3gi6hztugd657ew7/lib/libtpetraext.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libtpetrainout.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib
             /libtpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokkostsqr.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libepetra
             ext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd65
             7ew7/lib/libtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5
             qzbqj3gi6hztugd657ew7/lib/libshards.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libzoltan.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/parmetis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vxcxi5j/lib/libparmetis
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/lib
             metis.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
             /lib/libz.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd6
             57ew7/lib/libepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5q
             zbqj3gi6hztugd657ew7/lib/libminitensor.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libsacado.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokk
             oskernels.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ec
             qslc2e/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3
             gi6hztugd657ew7/lib/libteuchoskokkoscomm.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchoskokkoscomp
             at.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657
             ew7/lib/libteuchosremainder.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx
             27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchosnumerics.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib/libopenbl
             as.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/l
             ib/libopenblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hz
             tugd657ew7/lib/libteuchoscomm.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2
             kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchosparameterlist.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/li
             bteuchosparser.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3
             gi6hztugd657ew7/lib/libteuchoscore.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-
             rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_from_exce
             ption-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76
             i/lib/libboost_stacktrace_from_exception.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0
             -rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_filesystem-mt.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost
             _filesystem.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5eb
             z76i/lib/libboost_graph-mt.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywi
             osz6rzyh6dtp5ebz76i/lib/libboost_graph.so /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r
             rcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_program_options.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost
             _program_options-mt.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzy
             h6dtp5ebz76i/lib/libboost_regex.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brf
             hqywiosz6rzyh6dtp5ebz76i/lib/libboost_regex-mt.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
             1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_wserializatio
             n.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/l
             ibboost_serialization.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6r
             zyh6dtp5ebz76i/lib/libboost_serialization-mt.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_wserialization-
             mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/
             libboost_stacktrace_basic.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywio
             sz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_addr2line-mt.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stac
             ktrace_basic-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dt
             p5ebz76i/lib/libboost_stacktrace_noop.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rr
             cs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_noop-mt.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboo
             st_stacktrace_backtrace-mt.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywi
             osz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_addr2line.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stackt
             race_backtrace.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp
             5ebz76i/lib/libboost_system-mt.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfh
             qywiosz6rzyh6dtp5ebz76i/lib/libboost_system.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokkossimd.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/lib
             kokkosalgorithms.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libkokkoscontainers.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokkoscore.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h/lib/libh
             wloc.so /usr/lib/x86_64-linux-gnu/libdl.a
     1291    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1292    [ 95%] Built target AugLagStressCriterionUnitTests
  >> 1293    make[2]: *** [unit_tests/CMakeFiles/MeshMapUnitTests.dir/build.mak
             e:79: unit_tests/CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTests
             .cpp.o] Error 1
     1294    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 1295    make[1]: *** [CMakeFiles/Makefile2:2078: unit_tests/CMakeFiles/Mes
             hMapUnitTests.dir/all] Error 2
     1296    make[1]: *** Waiting for unfinished jobs....
     1297    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1298    [ 95%] Built target AugLagStressUnitTests
     1299    [ 96%] Linking CXX executable EngineMeshIntxTests
     1300    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
             3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link_sc
             ript CMakeFiles/EngineMeshIntxTests.dir/link.txt --verbose=1
     1301    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-kihyeh2bsa5py6y7l3xti2sgvkyyqcax/bin/mpic+
             +   -march=skylake-avx512 -mtune=skylake-avx512    -O2 -g -DNDEBUG
              -rdynamic -DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylak
             e-avx512 CMakeFiles/EngineMeshIntxTests.dir/EngineMeshIntxTests.cp
             p.o CMakeFiles/EngineMeshIntxTests.dir/PlatoUnitTestMain.cpp.o -o 
             EngineMeshIntxTests   -L/projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4
             wrwqqrwkxhw/lib  -Wl,-rpath,/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2
             mcq4wrwqqrwkxhw/lib:/projects/NT_Morph/analyze/build/unit_tests/ut
             il:/projects/NT_Morph/analyze/build/src:/projects/NT_Morph/analyze
             /build/unit_tests/BamG:/projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3
             gi6hztugd657ew7/lib:/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jyfhdvgk46fo5nxx7t7svaip2
             xs46cuw/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/netcdf-c-4.9.2-4ierqcmsj7iyfd6rtjko6fqtbzeda
             mgp/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/parallel-netcdf-1.12.3-645shg3txbwv3mh7hifka4ztj
             7rauz3i/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/parmetis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vxcx
             i5j/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib
             :/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib:/projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib:/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-
             2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h/lib /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-d
             evelop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoDataLayer.a /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/l
             ibPlatoInterface.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275c
             nndaox6erbneaq2/lib/libPlatoParser.a /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop
             -we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoExceptions.a /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPla
             toConsole.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6
             erbneaq2/lib/libPlatoGeometryESP.a -locsm -legads -locsm util/libA
             nalyze_UnitTestUtils.so ../src/libanalyze.so BamG/libBamGlib.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/l
             ibPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275c
             nndaox6erbneaq2/lib/libPlatoInterface.a /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-deve
             lop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoParser.a /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/platoengine-develop-we32oh5qmyphp275cnndaox6erbneaq2/lib/libPlat
             oExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/platoengine-develop-we32oh5qmyphp275cnndao
             x6erbneaq2/lib/libPlatoConsole.a /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-we3
             2oh5qmyphp275cnndaox6erbneaq2/lib/libPlatoGeometryESP.a -locsm -le
             gads -locsm -legads /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6
             hztugd657ew7/lib/libmuelu-adapters.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libmuelu.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libpercept.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/
             lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libstk_balance_lib.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_tools_lib.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/li
             b/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx
             27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_io_util.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_io.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/li
             b/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qz
             bqj3gi6hztugd657ew7/lib/libstk_transfer.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_search.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/li
             bstk_topology.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3g
             i6hztugd657ew7/lib/libstk_expreval.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_math.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_co
             upling.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztug
             d657ew7/lib/libstk_util_command_line.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_util_diag.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/li
             bstk_util_registry.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qz
             bqj3gi6hztugd657ew7/lib/libstk_util_env.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libstk_util_parallel.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7
             /lib/libstk_util_util.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo
             5qzbqj3gi6hztugd657ew7/lib/libintrepid2.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libintrepid.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libi
             fpack2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztug
             d657ew7/lib/libanasazitpetra.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2k
             x27qroo5qzbqj3gi6hztugd657ew7/lib/libModeLaplace.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libanasaziep
             etra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd6
             57ew7/lib/libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5
             qzbqj3gi6hztugd657ew7/lib/libmapvarlib.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libsuplib_cpp.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/lib
             suplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hzt
             ugd657ew7/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qr
             oo5qzbqj3gi6hztugd657ew7/lib/libsupes.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libaprepro_lib.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/lib
             chaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd
             657ew7/lib/libio_info_lib.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27
             qroo5qzbqj3gi6hztugd657ew7/lib/libIonit.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIotr.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIohb.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7
             /lib/libIogs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi
             6hztugd657ew7/lib/libIotm.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27
             qroo5qzbqj3gi6hztugd657ew7/lib/libIogn.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIovs.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIonull
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew
             7/lib/libIocgns.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj
             3gi6hztugd657ew7/lib/libIopg.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2k
             x27qroo5qzbqj3gi6hztugd657ew7/lib/libIoexnl.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libIoex.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libI
             oss.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/cgns-4.4.0-jyfhdvgk46fo5nxx7t7svaip2xs46cuw/
             lib/libcgns.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztug
             d657ew7/lib/libnemesis.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qro
             o5qzbqj3gi6hztugd657ew7/lib/libexoIIv2for32.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libexodus_for.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/li
             b/libexodus.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-4ierqcmsj7iyfd6rtjko6
             fqtbzedamgp/lib/libnetcdf.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-645s
             hg3txbwv3mh7hifka4ztj7rauz3i/lib/libpnetcdf.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libamesos2.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libtac
             ho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657
             ew7/lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qro
             o5qzbqj3gi6hztugd657ew7/lib/libbelostpetra.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libbelosepetra.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/li
             b/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo
             5qzbqj3gi6hztugd657ew7/lib/libifpack.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libzoltan2.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libpamge
             n_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hzt
             ugd657ew7/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qr
             oo5qzbqj3gi6hztugd657ew7/lib/libamesos.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libgaleri-xpetra.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/
             libgaleri-epetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libaztecoo.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libxpetra-sup.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libxpetra
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew
             7/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5q
             zbqj3gi6hztugd657ew7/lib/libtpetraext.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libtpetrainout.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/lib
             tpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztug
             d657ew7/lib/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2k
             x27qroo5qzbqj3gi6hztugd657ew7/lib/libkokkostsqr.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libepetraext.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7
             /lib/libtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbq
             j3gi6hztugd657ew7/lib/libshards.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libzoltan.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/p
             armetis-4.0.3-n4wi4ypp3mryzezj7yo2liks3vxcxi5j/lib/libparmetis.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/libmeti
             s.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib
             /libz.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew
             7/lib/libepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj
             3gi6hztugd657ew7/lib/libminitensor.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libsacado.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokkoske
             rnels.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc
             2e/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libteuchoskokkoscomm.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteuchoskokkoscompat.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/
             lib/libteuchosremainder.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qr
             oo5qzbqj3gi6hztugd657ew7/lib/libteuchosnumerics.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib/libopenblas.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib/l
             ibopenblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd
             657ew7/lib/libteuchoscomm.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27
             qroo5qzbqj3gi6hztugd657ew7/lib/libteuchosparameterlist.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libteu
             chosparser.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6h
             ztugd657ew7/lib/libteuchoscore.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs
             3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_from_exceptio
             n-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/li
             b/libboost_stacktrace_from_exception.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrc
             s3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_filesystem-mt.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_fil
             esystem.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
             /lib/libboost_graph-mt.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6
             rzyh6dtp5ebz76i/lib/libboost_graph.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3
             brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_program_options.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_pro
             gram_options-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dt
             p5ebz76i/lib/libboost_regex.so /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqyw
             iosz6rzyh6dtp5ebz76i/lib/libboost_regex-mt.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85
             .0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_wserialization.so
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libbo
             ost_serialization.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6
             dtp5ebz76i/lib/libboost_serialization-mt.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0
             -rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_wserialization-mt.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libb
             oost_stacktrace_basic.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6r
             zyh6dtp5ebz76i/lib/libboost_stacktrace_addr2line-mt.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/b
             oost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktra
             ce_basic-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5eb
             z76i/lib/libboost_stacktrace_noop.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3b
             rfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_noop-mt.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_s
             tacktrace_backtrace-mt.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6
             rzyh6dtp5ebz76i/lib/libboost_stacktrace_addr2line.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
             st-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace
             _backtrace.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz
             76i/lib/libboost_system-mt.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywi
             osz6rzyh6dtp5ebz76i/lib/libboost_system.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokkossimd.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokk
             osalgorithms.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-h2kx27qroo5qzbqj3gi
             6hztugd657ew7/lib/libkokkoscontainers.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-h2kx27qroo5qzbqj3gi6hztugd657ew7/lib/libkokkoscore.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h/lib/libhwloc
             .so /usr/lib/x86_64-linux-gnu/libdl.a

     ...

     1335    [ 99%] Built target PlatoPython
     1336    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1337    [ 99%] Built target AnalyzeAppIntxTests
     1338    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1339    [ 99%] Built target ThermoelastostaticTotalLagrangianUnitTests
     1340    make[1]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 1341    make: *** [Makefile:149: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoanalyze-develop-kvcxoq5i7qnn43532sjmdptzfyg2cdup/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-4jj7fjotdru6edgnxgsneaffzsuqqcfo since platoanalyze-develop-kvcxoq5i7qnn43532sjmdptzfyg2cdup failed
==> Error: morphormtests-main-4jj7fjotdru6edgnxgsneaffzsuqqcfo: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.08 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.68 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.68 sec*proc (1 test)
small    =   1.30 sec*proc (4 tests)

Total Test time (real) =  14.99 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized 1 spec:
 -   ckogvzn  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ghbnl2u      ^cmake@3.29.4%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
[+]  dbqqynx          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  qqpf43o              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t4d266j                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  u35z4sn              ^openssl@3.3.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  wcyqkpx              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  m4g3qrg                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
[+]  olbnf5d          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  taq6ejm          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   g5hvgbn      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  fxzko3x          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jepl5co              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  d577qhy              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  g7m64xt      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  oo2tcq4          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  5fgx5as              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  uooql2i              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fdlmb3p                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fjqjew5                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xderstg              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wtv74cb              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  osbd6h2                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  6otcnwg                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  crhe4ym              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ur2nmzk              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  vi344gp              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  mgnvyzd              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tl3w2w2              ^util-linux-uuid@2.40.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  plre6gc      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wc4zgah      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   prvzbl6      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   b6l6xqo          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  e3e4gbv              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wojnvlp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  f22w4z5                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  embn4xh              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3zf72da              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2quunqn                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6djy5sl                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  umq6v5u              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ut2oh3h              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rnu35xu                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  gxx6u55              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  ambpox4              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  aawbfmu                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4md2o4n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  d5biljg                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   575llgj              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7joqty5          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  73zbmxx      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6cbhxin      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   hkugdy5          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  3vr2h6g          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  lmklavm          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   o2ehkfz          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   omydrtg              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   bkvficy              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   pkbw2ko              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  oqjmiwt              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   7frk6gi              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  5xwbn57                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  qxn5zdc                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ybsaybk                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2k7ojss              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   um7x2iy              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tlmqz7y              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  kbxbk6n              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   pag7thd      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  rrcs3br          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  kawncku          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  f36xdyk          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  l2x7iju              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tl7ewku          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  wxublck          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  c2yvqbz              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  t7kjjrm              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t56ve2n          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  kzdvgyc              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  pble7is                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  zrv2udw              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  oo6qnjw                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  skpgvcw                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3owxawm                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  nd56xnm                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  dvjfwbe                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  3zfzstt                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  tfxfruj              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  6lligsp              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-l2x7iju3h5ycww6zyc4ucqgk7glrh3hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-f36xdykbjbfgi2ixlxtqop4ertl45xko
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik
==> Installing cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv [54/79]
==> No binary for cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv
  Stage: 57.05s.  Install: 1m 41.44s.  Post-install: 7.58s.  Total: 2m 46.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
==> Installing hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd [57/79]
==> No binary for hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 24.63s.  Build: 6.19s.  Install: 1.46s.  Post-install: 0.12s.  Total: 32.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd
==> Installing kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn [58/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn
  Stage: 2.10s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
==> Installing pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty [62/79]
==> No binary for pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 38.53s.  Build: 1m 5.29s.  Install: 6.60s.  Post-install: 0.11s.  Total: 1m 51.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-t56ve2n6ax777atul5q4iljqg2o7o4gv
==> Installing openmpi-5.0.3-b6l6xqoqgrt7lmbzkzmqrhfxxu3crqqi [67/79]
==> No binary for openmpi-5.0.3-b6l6xqoqgrt7lmbzkzmqrhfxxu3crqqi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-b6l6xqoqgrt7lmbzkzmqrhfxxu3crqqi
  Stage: 4.14s.  Autoreconf: 0.00s.  Configure: 2m 30.06s.  Build: 2m 23.62s.  Install: 25.86s.  Post-install: 0.52s.  Total: 5m 24.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-b6l6xqoqgrt7lmbzkzmqrhfxxu3crqqi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-wxublckbznglkcramj2c2qkzhrpz545l
==> Installing amgx-2.3.0-hkugdy5pax3gvtr46kkj3ibnu4fiw3tz [69/79]
==> No binary for amgx-2.3.0-hkugdy5pax3gvtr46kkj3ibnu4fiw3tz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-hkugdy5pax3gvtr46kkj3ibnu4fiw3tz
  Stage: 0.85s.  Cmake: 4.59s.  Build: 5m 19.64s.  Install: 3.99s.  Post-install: 4.51s.  Total: 5m 33.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-hkugdy5pax3gvtr46kkj3ibnu4fiw3tz
==> Installing hdf5-1.12.2-prvzbl6qagiqttmyn5rdfh5axpmv7k3s [70/79]
==> No binary for hdf5-1.12.2-prvzbl6qagiqttmyn5rdfh5axpmv7k3s found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-prvzbl6qagiqttmyn5rdfh5axpmv7k3s
  Stage: 0.32s.  Cmake: 41.58s.  Build: 25.33s.  Install: 0.84s.  Post-install: 0.39s.  Total: 1m 8.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-prvzbl6qagiqttmyn5rdfh5axpmv7k3s
==> Installing parmetis-4.0.3-tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi [71/79]
==> No binary for parmetis-4.0.3-tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi
  Stage: 0.11s.  Cmake: 0.76s.  Build: 1.47s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi
==> Installing parallel-netcdf-1.12.3-um7x2iyg76foka7wtxrnqk34tzu6t5h2 [72/79]
==> No binary for parallel-netcdf-1.12.3-um7x2iyg76foka7wtxrnqk34tzu6t5h2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-um7x2iyg76foka7wtxrnqk34tzu6t5h2
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.84s.  Build: 35.32s.  Install: 1.62s.  Post-install: 0.07s.  Total: 1m 9.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-um7x2iyg76foka7wtxrnqk34tzu6t5h2
==> Installing matio-1.5.26-pkbw2kofdlzgc6kkt4f4qzgui3etlubb [73/79]
==> No binary for matio-1.5.26-pkbw2kofdlzgc6kkt4f4qzgui3etlubb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-pkbw2kofdlzgc6kkt4f4qzgui3etlubb
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 10.74s.  Build: 15.35s.  Install: 0.36s.  Post-install: 0.05s.  Total: 26.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-pkbw2kofdlzgc6kkt4f4qzgui3etlubb
==> Installing cgns-4.4.0-omydrtg2zhsehbx7g4dvqx5gm237tcjl [74/79]
==> No binary for cgns-4.4.0-omydrtg2zhsehbx7g4dvqx5gm237tcjl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-omydrtg2zhsehbx7g4dvqx5gm237tcjl
  Stage: 0.06s.  Cmake: 2.56s.  Build: 26.65s.  Install: 0.33s.  Post-install: 0.05s.  Total: 29.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-omydrtg2zhsehbx7g4dvqx5gm237tcjl
==> Installing netcdf-c-4.9.2-7frk6gigfe2esd5nmit3kx74cili7any [75/79]
==> No binary for netcdf-c-4.9.2-7frk6gigfe2esd5nmit3kx74cili7any found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-7frk6gigfe2esd5nmit3kx74cili7any
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 30.20s.  Build: 15.14s.  Install: 2.04s.  Post-install: 0.06s.  Total: 47.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-7frk6gigfe2esd5nmit3kx74cili7any
==> Installing trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug [76/79]
==> No binary for trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug
  Stage: 2.90s.  Cmake: 44.82s.  Build: 33m 9.15s.  Install: 6.66s.  Post-install: 4.47s.  Total: 34m 8.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug
==> Installing platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef [77/79]
==> No binary for platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef
  Stage: 0.00s.  Cmake: 10.65s.  Build: 4m 53.35s.  Install: 1.29s.  Post-install: 1.10s.  Total: 5m 6.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef
==> Installing platoanalyze-develop-6cbhxinkmblmfly2hgyurvw6cbm6ulks [78/79]
==> No binary for platoanalyze-develop-6cbhxinkmblmfly2hgyurvw6cbm6ulks found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

93 errors found in build log:
     31717    cd /projects/NT_Morph/analyze/build && /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-gh
              bnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_depends "Unix M
              akefiles" /projects/NT_Morph/analyze /projects/NT_Morph/analyze/u
              nit_tests /projects/NT_Morph/analyze/build /projects/NT_Morph/ana
              lyze/build/unit_tests /projects/NT_Morph/analyze/build/unit_tests
              /CMakeFiles/MeshMapUnitTests.dir/DependInfo.cmake "--color="
     31718    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     31719    make  -f unit_tests/CMakeFiles/MeshMapUnitTests.dir/build.make un
              it_tests/CMakeFiles/MeshMapUnitTests.dir/build
     31720    make[2]: Entering directory '/projects/NT_Morph/analyze/build'
     31721    [ 93%] Building CXX object unit_tests/CMakeFiles/MeshMapUnitTests
              .dir/PlatoMeshMapTests.cpp.o
     31722    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/open
              mpi-5.0.3-b6l6xqoqgrt7lmbzkzmqrhfxxu3crqqi/bin/mpic++ -DBOOST_NO_
              AUTO_PTR=1 -DHAVE_AMGX -DKOKKOS_DEPENDENCE -DPLATOANALYZE_USE_EXP
              LICIT_INSTANTIATION -DPLATO_ELLIPTIC -DPLATO_EPETRA -DPLATO_ESP -
              DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DPLATO_MECHANICAL -DPLATO_ME
              SHMAP -DPLATO_MICROMORPHIC -DPLATO_PARABOLIC -DPLATO_TACHO -DPLAT
              O_TPETRA -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
              /include -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oud
              upw/include/python3.11 -I/projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-pag7thdxt
              u6vi2fhwmfu7nrnfj2eatef/include -I/projects/NT_Morph/analyze/src 
              -I/projects/NT_Morph/analyze/unit_tests/BamG -I/projects/NT_Morph
              /analyze/build/src -I/projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-hkugdy5pax3gvtr46kkj3i
              bnu4fiw3tz/include -isystem /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bh
              seluxp6huekhjncyj5xjug/include -isystem /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3v
              r2h6g3djulwrcnuwduug24xcqvwb42/include -isystem /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx
              -v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include/details -isystem /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/targets/x8
              6_64-linux/include -isystem /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-3zf72dakobytaz
              zhc53s54z637rcqlcd/include -isystem /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3
              brfhqywiosz6rzyh6dtp5ebz76i/include -isystem /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-
              0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/include -isystem /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include -isystem 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/parmetis-4.0.3-tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi/includ
              e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
              /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-7frk6gigfe2esd5nmit3k
              x74cili7any/include -isystem /projects/NT_Morph/spack/opt/spack/l
              inux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-um
              7x2iyg76foka7wtxrnqk34tzu6t5h2/include -isystem /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4
              .4.0-omydrtg2zhsehbx7g4dvqx5gm237tcjl/include -march=skylake-avx5
              12 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures-
              this -arch=sm_86    -Xcudafe --diag_suppress=esa_on_defaulted_fun
              ction_ignored -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=skylak
              e-avx512 -extended-lambda -Wext-lambda-captures-this -arch=sm_86 
              -MD -MT unit_tests/CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTe
              sts.cpp.o -MF CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTests.c
              pp.o.d -o CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTests.cpp.o
               -c /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp
  >> 31723    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(241):
               error: namespace "Plato" has no member "Hex8"
     31724    
  >> 31725    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(164): error
              : name followed by "::" must be a class or namespace name
     31726              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31727    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31728    
  >> 31729    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(164): error
              : name followed by "::" must be a class or namespace name
     31730              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31731    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31732    
  >> 31733    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(166): error
              : name followed by "::" must be a class or namespace name
     31734              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31735    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31736    
  >> 31737    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(188): error
              : name followed by "::" must be a class or namespace name
     31738              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31739    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31740    
  >> 31741    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(189): error
              : name followed by "::" must be a class or namespace name
     31742              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31743    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31744    
  >> 31745    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(190): error
              : name followed by "::" must be a class or namespace name
     31746              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31747    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31748    
  >> 31749    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(310): error
              : name followed by "::" must be a class or namespace name
     31750              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31751    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31752    
  >> 31753    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(311): error
              : name followed by "::" must be a class or namespace name
     31754              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31755    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31756    
  >> 31757    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(245):
               error: name followed by "::" must be a class or namespace name
     31758    
  >> 31759    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(254):
               error: name followed by "::" must be a class or namespace name
     31760    
  >> 31761    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(255):
               error: name followed by "::" must be a class or namespace name
     31762    
  >> 31763    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(258):
               error: name followed by "::" must be a class or namespace name
     31764    
  >> 31765    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(260):
               error: name followed by "::" must be a class or namespace name
     31766    
  >> 31767    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(260):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31768                argument types are: (<error-type>)
     31769                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31770    
  >> 31771    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(261):
               error: name followed by "::" must be a class or namespace name
     31772    
  >> 31773    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(263):
               error: name followed by "::" must be a class or namespace name
     31774    
  >> 31775    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(263):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31776                argument types are: (<error-type>)
     31777                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31778    
  >> 31779    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(264):
               error: name followed by "::" must be a class or namespace name
     31780    
  >> 31781    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(268):
               error: name followed by "::" must be a class or namespace name
     31782    
  >> 31783    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(268):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31784                argument types are: (<error-type>)
     31785                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31786    
  >> 31787    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(269):
               error: name followed by "::" must be a class or namespace name
     31788    
  >> 31789    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(271):
               error: name followed by "::" must be a class or namespace name
     31790    
  >> 31791    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(271):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31792                argument types are: (<error-type>)
     31793                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31794    
  >> 31795    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(277):
               error: name followed by "::" must be a class or namespace name
     31796    
  >> 31797    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(292):
               error: name followed by "::" must be a class or namespace name
     31798    
  >> 31799    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(330):
               error: namespace "Plato" has no member "Quad4"
     31800    
  >> 31801    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(334):
               error: name followed by "::" must be a class or namespace name
     31802    
  >> 31803    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(343):
               error: name followed by "::" must be a class or namespace name
     31804    
  >> 31805    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(344):
               error: name followed by "::" must be a class or namespace name
     31806    
  >> 31807    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(347):
               error: name followed by "::" must be a class or namespace name
     31808    
  >> 31809    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(349):
               error: name followed by "::" must be a class or namespace name
     31810    
  >> 31811    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(349):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31812                argument types are: (<error-type>)
     31813                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31814    
  >> 31815    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(350):
               error: name followed by "::" must be a class or namespace name
     31816    
  >> 31817    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(352):
               error: name followed by "::" must be a class or namespace name
     31818    
  >> 31819    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(352):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31820                argument types are: (<error-type>)
     31821                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31822    
  >> 31823    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(353):
               error: name followed by "::" must be a class or namespace name
     31824    
  >> 31825    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(357):
               error: name followed by "::" must be a class or namespace name
     31826    
  >> 31827    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(357):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31828                argument types are: (<error-type>)
     31829                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31830    
  >> 31831    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(358):
               error: name followed by "::" must be a class or namespace name
     31832    
  >> 31833    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(360):
               error: name followed by "::" must be a class or namespace name
     31834    
  >> 31835    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(360):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31836                argument types are: (<error-type>)
     31837                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31838    
  >> 31839    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(366):
               error: name followed by "::" must be a class or namespace name
     31840    
  >> 31841    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(380):
               error: name followed by "::" must be a class or namespace name
     31842    
  >> 31843    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(421):
               error: namespace "Plato" has no member "Hex27"
     31844    
  >> 31845    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(425):
               error: name followed by "::" must be a class or namespace name
     31846    
  >> 31847    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(434):
               error: name followed by "::" must be a class or namespace name
     31848    
  >> 31849    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(435):
               error: name followed by "::" must be a class or namespace name
     31850    
  >> 31851    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(438):
               error: name followed by "::" must be a class or namespace name
     31852    
  >> 31853    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(440):
               error: name followed by "::" must be a class or namespace name
     31854    
  >> 31855    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(440):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31856                argument types are: (<error-type>)
     31857                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31858    
  >> 31859    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(441):
               error: name followed by "::" must be a class or namespace name
     31860    
  >> 31861    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(443):
               error: name followed by "::" must be a class or namespace name
     31862    
  >> 31863    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(443):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31864                argument types are: (<error-type>)
     31865                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31866    
  >> 31867    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(444):
               error: name followed by "::" must be a class or namespace name
     31868    
  >> 31869    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(448):
               error: name followed by "::" must be a class or namespace name
     31870    
  >> 31871    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(448):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31872                argument types are: (<error-type>)
     31873                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31874    
  >> 31875    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(449):
               error: name followed by "::" must be a class or namespace name
     31876    
  >> 31877    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(451):
               error: name followed by "::" must be a class or namespace name
     31878    
  >> 31879    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(451):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31880                argument types are: (<error-type>)
     31881                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31882    
  >> 31883    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(457):
               error: name followed by "::" must be a class or namespace name
     31884    
  >> 31885    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(479):
               error: name followed by "::" must be a class or namespace name
     31886    
     31887    make  -f CMakeFiles/analyze_MPMD.dir/build.make CMakeFiles/analyz
              e_MPMD.dir/depend
     31888    make[2]: Entering directory '/projects/NT_Morph/analyze/build'
     31889    cd /projects/NT_Morph/analyze/build && /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-gh
              bnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_depends "Unix M
              akefiles" /projects/NT_Morph/analyze /projects/NT_Morph/analyze /
              projects/NT_Morph/analyze/build /projects/NT_Morph/analyze/build 
              /projects/NT_Morph/analyze/build/CMakeFiles/analyze_MPMD.dir/Depe
              ndInfo.cmake "--color="
     31890    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     31891    make  -f CMakeFiles/analyze_MPMD.dir/build.make CMakeFiles/analyz
              e_MPMD.dir/build
     31892    make[2]: Entering directory '/projects/NT_Morph/analyze/build'
     31893    [ 94%] Building CXX object CMakeFiles/analyze_MPMD.dir/src/Analyz
              e_MPMD.cpp.o
     31894    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/openmpi-5.0.3-b6l6xqoqgrt7lmbzkzmqrhfxxu3crqqi/bin/mpi
              c++ -DBOOST_NO_AUTO_PTR=1 -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_
              SERIALIZATION_NO_LIB -DH5_BUILT_AS_DYNAMIC_LIB -DHAVE_AMGX -DKOKK
              OS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_E
              LLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPE
              RBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -D
              PLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -D_FILE_OFFSET_BITS=
              64 -D_GNU_SOURCE -D_LARGEFILE64_SOURCE -D_LARGEFILE_SOURCE -D_POS
              IX_C_SOURCE=200809L -I/projects/NT_Morph/analyze/src -I/projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef/include -I/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/include -I/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw/include/
              python3.11 -I/projects/NT_Morph/analyze/build/src -I/projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/am
              gx-2.3.0-hkugdy5pax3gvtr46kkj3ibnu4fiw3tz/include -isystem /proje
              cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
              .4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/include -is
              ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/hdf5-1.12.2-prvzbl6qagiqttmyn5rdfh5axpmv7k3s/inc
              lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5e
              bz76i/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwd
              uug24xcqvwb42/include -isystem /projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3dju
              lwrcnuwduug24xcqvwb42/include/details -isystem /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11
              .8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/targets/x86_64-linux/includ
              e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlc
              d/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4zti
              ucjem6u2d7zan/include -isystem /projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6h
              dauimehvzz5a3ecqslc2e/include -isystem /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
              tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib
              -1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/include -isystem /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/netcdf-c-4.9.2-7frk6gigfe2esd5nmit3kx74cili7any/include -isyst
              em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/parallel-netcdf-1.12.3-um7x2iyg76foka7wtxrnqk34tzu6
              t5h2/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-omydrtg2zhsehbx7g4dvq
              x5gm237tcjl/include -march=skylake-avx512 -mtune=skylake-avx512  
              -extended-lambda -Wext-lambda-captures-this -arch=sm_86    -Xcuda
              fe --diag_suppress=esa_on_defaulted_function_ignored -O2 -g -DNDE
              BUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda 
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT CMakeFiles/analyze
              _MPMD.dir/src/Analyze_MPMD.cpp.o -MF CMakeFiles/analyze_MPMD.dir/
              src/Analyze_MPMD.cpp.o.d -o CMakeFiles/analyze_MPMD.dir/src/Analy
              ze_MPMD.cpp.o -c /projects/NT_Morph/analyze/src/Analyze_MPMD.cpp
  >> 31895    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(315): error
              : name followed by "::" must be a class or namespace name
     31896              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31897    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31898    
  >> 31899    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(316): error
              : name followed by "::" must be a class or namespace name
     31900              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31901    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31902    
  >> 31903    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(318): error
              : name followed by "::" must be a class or namespace name
     31904              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31905    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31906    
  >> 31907    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(318): error
              : no instance of overloaded function "Kokkos::View<DataType, Prop
              erties...>::operator() [with DataType=const Plato::OrdinalType *,
               Properties=<Plato::MemSpace>]" matches the argument list
     31908                argument types are: (<error-type>)
     31909                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31910              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31911    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31912    
  >> 31913    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(193): error
              : name followed by "::" must be a class or namespace name
     31914              detected during:
     31915                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31916    (321): here
     31917                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31918    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31919    
  >> 31920    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(195): error
              : name followed by "::" must be a class or namespace name
     31921              detected during:
     31922                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31923    (321): here
     31924                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31925    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31926    
  >> 31927    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(195): error
              : name followed by "::" must be a class or namespace name
     31928              detected during:
     31929                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31930    (321): here
     31931                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31932    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31933    
  >> 31934    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(169): error
              : name followed by "::" must be a class or namespace name
     31935              detected during:
     31936                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31937    (196): here
     31938                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31939    (321): here
     31940                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31941    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31942    
  >> 31943    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(169): error
              : name followed by "::" must be a class or namespace name
     31944              detected during:
     31945                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31946    (196): here
     31947                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31948    (321): here
     31949                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31950    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31951    
  >> 31952    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(170): error
              : name followed by "::" must be a class or namespace name
     31953              detected during:
     31954                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31955    (196): here
     31956                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31957    (321): here
     31958                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31959    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31960    
  >> 31961    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(172): error
              : name followed by "::" must be a class or namespace name
     31962              detected during:
     31963                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31964    (196): here
     31965                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31966    (321): here
     31967                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31968    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31969    
  >> 31970    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(174): error
              : name followed by "::" must be a class or namespace name
     31971              detected during:
     31972                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31973    (196): here
     31974                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31975    (321): here
     31976                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31977    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31978    
  >> 31979    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(174): error
              : no instance of overloaded function "Kokkos::View<DataType, Prop
              erties...>::operator() [with DataType=const Plato::Scalar *, Prop
              erties=<Plato::MemSpace>]" matches the argument list
     31980                argument types are: (<error-type>)
     31981                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31982              detected during:
     31983                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31984    (196): here
     31985                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31986    (321): here
     31987                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31988    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31989    
  >> 31990    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(198): error
              : name followed by "::" must be a class or namespace name
     31991              detected during:
     31992                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31993    (321): here
     31994                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31995    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31996    
  >> 31997    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(201): error
              : name followed by "::" must be a class or namespace name
     31998              detected during:
     31999                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32000    (321): here
     32001                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32002    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32003    
  >> 32004    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(202): error
              : name followed by "::" must be a class or namespace name
     32005              detected during:
     32006                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32007    (321): here
     32008                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32009    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32010    
  >> 32011    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(205): error
              : name followed by "::" must be a class or namespace name
     32012              detected during:
     32013                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32014    (321): here
     32015                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32016    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32017    
  >> 32018    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(213): error
              : name followed by "::" must be a class or namespace name
     32019              detected during:
     32020                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32021    (321): here
     32022                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32023    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32024    
  >> 32025    /projects/NT_Morph/analyze/src/ElementBase.hpp(17): error: name f
              ollowed by "::" must be a class or namespace name
     32026              detected during:
     32027                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32028    (21): here
     32029                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32030    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(221): here
     32031                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32032    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(321): here
     32033                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32034    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32035    
  >> 32036    /projects/NT_Morph/analyze/src/ElementBase.hpp(18): error: name f
              ollowed by "::" must be a class or namespace name
     32037              detected during:
     32038                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32039    (47): here
     32040                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32041    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(221): here
     32042                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32043    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(321): here
     32044                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32045    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32046    
  >> 32047    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(222): error
              : no instance of overloaded function "Plato::invert" matches the 
              argument list
     32048                argument types are: (<error-type>)
     32049              detected during:
     32050                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32051    (321): here
     32052                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32053    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32054    
  >> 32055    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(225): error
              : name followed by "::" must be a class or namespace name
     32056              detected during:
     32057                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32058    (321): here
     32059                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32060    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32061    
  >> 32062    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(227): error
              : name followed by "::" must be a class or namespace name
     32063              detected during:
     32064                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32065    (321): here
     32066                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32067    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32068    
  >> 32069    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(233): error
              : name followed by "::" must be a class or namespace name
     32070              detected during:
     32071                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32072    (321): here
     32073                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32074    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32075    
  >> 32076    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(236): error
              : name followed by "::" must be a class or namespace name
     32077              detected during:
     32078                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32079    (321): here
     32080                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32081    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32082    
  >> 32083    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(237): error
              : name followed by "::" must be a class or namespace name
     32084              detected during:
     32085                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32086    (321): here
     32087                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32088    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32089    
  >> 32090    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(240): error
              : name followed by "::" must be a class or namespace name
     32091              detected during:
     32092                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32093    (321): here
     32094                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32095    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32096    
  >> 32097    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(248): error
              : name followed by "::" must be a class or namespace name
     32098              detected during:
     32099                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32100    (321): here
     32101                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32102    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32103    
     32104    [ 94%] Building CXX object unit_tests/CMakeFiles/MeshMapUnitTests
              .dir/PlatoUnitTestMain.cpp.o
     32105    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/open
              mpi-5.0.3-b6l6xqoqgrt7lmbzkzmqrhfxxu3crqqi/bin/mpic++ -DBOOST_NO_
              AUTO_PTR=1 -DHAVE_AMGX -DKOKKOS_DEPENDENCE -DPLATOANALYZE_USE_EXP
              LICIT_INSTANTIATION -DPLATO_ELLIPTIC -DPLATO_EPETRA -DPLATO_ESP -
              DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DPLATO_MECHANICAL -DPLATO_ME
              SHMAP -DPLATO_MICROMORPHIC -DPLATO_PARABOLIC -DPLATO_TACHO -DPLAT
              O_TPETRA -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
              /include -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oud
              upw/include/python3.11 -I/projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-pag7thdxt
              u6vi2fhwmfu7nrnfj2eatef/include -I/projects/NT_Morph/analyze/src 
              -I/projects/NT_Morph/analyze/unit_tests/BamG -I/projects/NT_Morph
              /analyze/build/src -I/projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-hkugdy5pax3gvtr46kkj3i
              bnu4fiw3tz/include -isystem /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bh
              seluxp6huekhjncyj5xjug/include -isystem /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3v
              r2h6g3djulwrcnuwduug24xcqvwb42/include -isystem /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx
              -v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include/details -isystem /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/targets/x8
              6_64-linux/include -isystem /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-3zf72dakobytaz
              zhc53s54z637rcqlcd/include -isystem /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3
              brfhqywiosz6rzyh6dtp5ebz76i/include -isystem /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-
              0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/include -isystem /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include -isystem 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/parmetis-4.0.3-tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi/includ
              e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
              /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-7frk6gigfe2esd5nmit3k
              x74cili7any/include -isystem /projects/NT_Morph/spack/opt/spack/l
              inux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-um
              7x2iyg76foka7wtxrnqk34tzu6t5h2/include -isystem /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4
              .4.0-omydrtg2zhsehbx7g4dvqx5gm237tcjl/include -march=skylake-avx5
              12 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures-
              this -arch=sm_86    -Xcudafe --diag_suppress=esa_on_defaulted_fun
              ction_ignored -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=skylak
              e-avx512 -extended-lambda -Wext-lambda-captures-this -arch=sm_86 
              -MD -MT unit_tests/CMakeFiles/MeshMapUnitTests.dir/PlatoUnitTestM
              ain.cpp.o -MF CMakeFiles/MeshMapUnitTests.dir/PlatoUnitTestMain.c
              pp.o.d -o CMakeFiles/MeshMapUnitTests.dir/PlatoUnitTestMain.cpp.o
               -c /projects/NT_Morph/analyze/unit_tests/PlatoUnitTestMain.cpp
     32106    [ 94%] Linking CXX executable VolumeAverageCriterionUnitTests
     32107    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmak
              e-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link
              _script CMakeFiles/VolumeAverageCriterionUnitTests.dir/link.txt -
              -verbose=1
     32108    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/openmpi-5.0.3-b6l6xqoqgrt7lmbzkzmqrhfxxu3crqqi/bin/mpi
              c++   -march=skylake-avx512 -mtune=skylake-avx512  -extended-lamb
              da -Wext-lambda-captures-this -arch=sm_86    -Xcudafe --diag_supp
              ress=esa_on_defaulted_function_ignored -O2 -g -DNDEBUG -rdynamic 
              -DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 -
              arch=sm_86 CMakeFiles/VolumeAverageCriterionUnitTests.dir/VolumeA
              verageCriterionTests.cpp.o CMakeFiles/VolumeAverageCriterionUnitT
              ests.dir/PlatoUnitTestMain.cpp.o -o VolumeAverageCriterionUnitTes
              ts   -L/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/lib
                -Wl,-rpath,/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkx
              hw/lib:/projects/NT_Morph/analyze/build/unit_tests/util:/projects
              /NT_Morph/analyze/build/src:/projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-hkugdy5pax3gvtr
              46kkj3ibnu4fiw3tz/lib:/projects/NT_Morph/analyze/build/unit_tests
              /BamG:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug
              /lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
              lake/gcc-11.4.0/cgns-4.4.0-omydrtg2zhsehbx7g4dvqx5gm237tcjl/lib:/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/netcdf-c-4.9.2-7frk6gigfe2esd5nmit3kx74cili7any/lib:/pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/parallel-netcdf-1.12.3-um7x2iyg76foka7wtxrnqk34tzu6t5h2/l
              ib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/lib64:
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/parmetis-4.0.3-tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi/lib:/p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib:/projec
              ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
              4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib:/projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/op
              enblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib:/projects/NT_M
              orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
              st-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib:/projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2
              .9.1-3zf72dakobytazzhc53s54z637rcqlcd/lib::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: /pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef/lib/
              libPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/platoengine-develop-pag7thdxtu6vi2
              fhwmfu7nrnfj2eatef/lib/libPlatoInterface.a /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine
              -develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef/lib/libPlatoParser.a /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef/lib
              /libPlatoExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-pag7thdxtu6v
              i2fhwmfu7nrnfj2eatef/lib/libPlatoConsole.a /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine
              -develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef/lib/libPlatoGeometryESP
              .a -locsm -legads -locsm util/libAnalyze_UnitTestUtils.so ../src/
              libanalyze.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/amgx-2.3.0-hkugdy5pax3gvtr46kkj3ibnu4fiw
              3tz/lib/libamgxsh.so BamG/libBamGlib.so /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-de
              velop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef/lib/libPlatoDataLayer.a /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef/lib
              /libPlatoInterface.a /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-pag7thdxtu6vi
              2fhwmfu7nrnfj2eatef/lib/libPlatoParser.a /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-d
              evelop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef/lib/libPlatoExceptions.a 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eatef/l
              ib/libPlatoConsole.a /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-pag7thdxtu6vi
              2fhwmfu7nrnfj2eatef/lib/libPlatoGeometryESP.a -locsm -legads -loc
              sm -legads /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj
              5xjug/lib/libmuelu-adapters.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2
              ehkfz2bhseluxp6huekhjncyj5xjug/lib/libmuelu.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
              ilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libpercept.so.
              15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
              lake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/
              lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhsel
              uxp6huekhjncyj5xjug/lib/libstk_balance_lib.so.15.0 /projects/NT_M
              orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
              linos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libstk_tools_li
              b.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5
              xjug/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
              .0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libstk_io_util.so.15.0 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/l
              ibstk_io.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huek
              hjncyj5xjug/lib/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
              .0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libstk_transfer.so.15.0 /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/li
              bstk_search.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6h
              uekhjncyj5xjug/lib/libstk_topology.so.15.0 /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
              .0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libstk_expreval.so.15.0
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/
              libstk_math.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6h
              uekhjncyj5xjug/lib/libstk_coupling.so.15.0 /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
              .0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libstk_util_command_lin
              e.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5
              xjug/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/sp
              ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2eh
              kfz2bhseluxp6huekhjncyj5xjug/lib/libstk_util_registry.so.15.0 /pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libs
              tk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6h
              uekhjncyj5xjug/lib/libstk_util_parallel.so.15.0 /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
              os-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libstk_util_util.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xju
              g/lib/libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
              ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhs
              eluxp6huekhjncyj5xjug/lib/libintrepid.so.15.0 /projects/NT_Morph/
              spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
              -15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libifpack2.so.15.0 /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/li
              banasazitpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhselux
              p6huekhjncyj5xjug/lib/libModeLaplace.so.15.0 /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
              15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libanasaziepetra.so.1
              5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/l
              ib/libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp
              6huekhjncyj5xjug/lib/libmapvarlib.so.15.0 /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
              0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libsuplib_cpp.so.15.0 /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/lib
              suplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huek
              hjncyj5xjug/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/sp
              ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2eh
              kfz2bhseluxp6huekhjncyj5xjug/lib/libsupes.so.15.0 /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
              inos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libaprepro_lib.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xju
              g/lib/libchaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhselux
              p6huekhjncyj5xjug/lib/libio_info_lib.so.15.0 /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
              15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libIonit.so.15.0 /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libIo
              tr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj
              5xjug/lib/libIohb.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhse
              luxp6huekhjncyj5xjug/lib/libIogs.so.15.0 /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
              .0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libIotm.so.15.0 /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libIogn.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug
              /lib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6
              huekhjncyj5xjug/lib/libIonull.so.15.0 /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
              o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libIocgns.so.15.0 /projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libIopg.so.
              15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
              lake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/
              lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp
              6huekhjncyj5xjug/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt
              /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o
              2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libIoss.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cg
              ns-4.4.0-omydrtg2zhsehbx7g4dvqx5gm237tcjl/lib/libcgns.so /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libnemesi
              s.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5
              xjug/lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehk
              fz2bhseluxp6huekhjncyj5xjug/lib/libexodus_for.so.15.0 /projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libexodus.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/netcdf-c-4.9.2-7frk6gigfe2esd5nmit3kx74cili7any/
              lib/libnetcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-um7x2iyg76foka
              7wtxrnqk34tzu6t5h2/lib/libpnetcdf.so /projects/NT_Morph/spack/opt
              /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o
              2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libamesos2.so.15.0 /projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libtacho.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug
              /lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bh
              seluxp6huekhjncyj5xjug/lib/libbelostpetra.so.15.0 /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
              inos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libbelosepetra.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xju
              g/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhselux
              p6huekhjncyj5xjug/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2
              ehkfz2bhseluxp6huekhjncyj5xjug/lib/libifpack.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
              rilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libzoltan2.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug
              /lib/libpamgen_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2
              bhseluxp6huekhjncyj5xjug/lib/libpamgen.so.15.0 /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
              s-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libamesos.so.15.0 /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/li
              bgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhselux
              p6huekhjncyj5xjug/lib/libgaleri-epetra.so.15.0 /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
              s-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libaztecoo.so.15.0 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/l
              ibxpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6
              huekhjncyj5xjug/lib/libxpetra.so.15.0 /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
              o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libtrilinosss.so.15.0 /proje
              cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
              .4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libtpet
              raext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjn
              cyj5xjug/lib/libtpetrainout.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2
              ehkfz2bhseluxp6huekhjncyj5xjug/lib/libtpetra.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
              rilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libtpetraclas
              sic.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncy
              j5xjug/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlc
              m4msq4xx3gyxp3vxhqjqnmv/lib64/libcusolver.so /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
              15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libepetraext.so.15.0 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/l
              ibtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6hu
              ekhjncyj5xjug/lib/libshards.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2
              ehkfz2bhseluxp6huekhjncyj5xjug/lib/libzoltan.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/p
              armetis-4.0.3-tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi/lib/libparmetis.so
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/libm
              etis.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx
              6/lib/libz.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjn
              cyj5xjug/lib/libepetra.so.15.0 /projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz
              2bhseluxp6huekhjncyj5xjug/lib/libminitensor.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
              ilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libsacado.so.1
              5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/l
              ib/libkokkoskernels.so.15.0 /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdau
              imehvzz5a3ecqslc2e/lib/libmetis.so /projects/NT_Morph/spack/opt/s
              pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2e
              hkfz2bhseluxp6huekhjncyj5xjug/lib/libteuchoskokkoscomm.so.15.0 /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/lib
              teuchoskokkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bh
              seluxp6huekhjncyj5xjug/lib/libteuchosremainder.so.15.0 /projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libteuchosn
              umerics.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
              .04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucj
              em6u2d7zan/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh
              27fsrtc4ztiucjem6u2d7zan/lib/libopenblas.so /projects/NT_Morph/sp
              ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
              5.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libteuchoscomm.so.15.0
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/
              libteuchosparameterlist.so.15.0 /projects/NT_Morph/spack/opt/spac
              k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkf
              z2bhseluxp6huekhjncyj5xjug/lib/libteuchosparser.so.15.0 /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libteuchos
              core.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5eb
              z76i/lib/libboost_stacktrace_from_exception-mt.so /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boos
              t-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace
              _from_exception.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6
              dtp5ebz76i/lib/libboost_filesystem-mt.so /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-
              rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_filesystem.so /proj
              ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
              1.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_
              graph-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz
              76i/lib/libboost_graph.so /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywios
              z6rzyh6dtp5ebz76i/lib/libboost_program_options.so /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boos
              t-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_program_op
              tions-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz
              76i/lib/libboost_regex.so /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywios
              z6rzyh6dtp5ebz76i/lib/libboost_regex-mt.so /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.
              0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_wserialization.so
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/lib
              boost_serialization.so /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6r
              zyh6dtp5ebz76i/lib/libboost_serialization-mt.so /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
              1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_wserializati
              on-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
              cadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
              /lib/libboost_stacktrace_basic.so /projects/NT_Morph/spack/opt/sp
              ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3br
              fhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_addr2line-mt.so
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/lib
              boost_stacktrace_basic-mt.so /projects/NT_Morph/spack/opt/spack/l
              inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqyw
              iosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_noop.so /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/b
              oost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktr
              ace_noop-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
              04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5
              ebz76i/lib/libboost_stacktrace_backtrace-mt.so /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
              .85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_ad
              dr2line.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz7
              6i/lib/libboost_stacktrace_backtrace.so /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r
              rcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_system-mt.so /projec
              ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
              4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_sy
              stem.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
              adelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xj
              ug/lib/libkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/l
              inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2b
              hseluxp6huekhjncyj5xjug/lib/libkokkosalgorithms.so.15.0 /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug/lib/libkokkosc
              ontainers.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6hue
              khjncyj5xjug/lib/libkokkoscore.so.15.0 /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-3zf
              72dakobytazzhc53s54z637rcqlcd/lib/libhwloc.so /projects/NT_Morph/
              spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.
              8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/lib64/libcublas.so /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/lib64/libcublasLt.
              so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/lib64/
              libculibos.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjq
              nmv/lib64/libcufft.so /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gy
              xp3vxhqjqnmv/lib64/libcudart.so -ldl -Wl,-Bstatic -lrt /usr/lib/x
              86_64-linux-gnu/libdl.a -Wl,-Bdynamic
     32109    90 errors detected in the compilation of "/projects/NT_Morph/anal
              yze/unit_tests/PlatoMeshMapTests.cpp".
  >> 32110    make[2]: *** [unit_tests/CMakeFiles/MeshMapUnitTests.dir/build.ma
              ke:79: unit_tests/CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTes
              ts.cpp.o] Error 1
     32111    make[2]: *** Waiting for unfinished jobs....
     32112    make  -f CMakeFiles/PlatoPython.dir/build.make CMakeFiles/PlatoPy
              thon.dir/depend
     32113    make[2]: Entering directory '/projects/NT_Morph/analyze/build'
     32114    cd /projects/NT_Morph/analyze/build && /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-gh
              bnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_depends "Unix M
              akefiles" /projects/NT_Morph/analyze /projects/NT_Morph/analyze /
              projects/NT_Morph/analyze/build /projects/NT_Morph/analyze/build 
              /projects/NT_Morph/analyze/build/CMakeFiles/PlatoPython.dir/Depen
              dInfo.cmake "--color="
     32115    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32116    make  -f CMakeFiles/PlatoPython.dir/build.make CMakeFiles/PlatoPy
              thon.dir/build

     ...

     32119    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/openmpi-5.0.3-b6l6xqoqgrt7lmbzkzmqrhfxxu3crqqi/bin/mpi
              c++ -DBOOST_NO_AUTO_PTR=1 -DH5_BUILT_AS_DYNAMIC_LIB -DHAVE_AMGX -
              DKOKKOS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPL
              ATO_ELLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO
              _HYPERBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPH
              IC -DPLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -DPlatoPython_E
              XPORTS -D_FILE_OFFSET_BITS=64 -D_GNU_SOURCE -D_LARGEFILE64_SOURCE
               -D_LARGEFILE_SOURCE -D_POSIX_C_SOURCE=200809L -I/projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-1
              21Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/include -I/projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pytho
              n-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw/include/python3.11 -I/p
              rojects/NT_Morph/analyze/src -I/projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-pag
              7thdxtu6vi2fhwmfu7nrnfj2eatef/include -I/projects/NT_Morph/analyz
              e/build/src -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/amgx-2.3.0-hkugdy5pax3gvtr46kkj3ibnu4fiw
              3tz/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6
              huekhjncyj5xjug/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-prvzbl6qa
              giqttmyn5rdfh5axpmv7k3s/include -isystem /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-
              rrcs3brfhqywiosz6rzyh6dtp5ebz76i/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arbo
              rx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include -isystem /projec
              ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
              4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include/details 
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
              cadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/
              targets/x86_64-linux/include -isystem /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-3zf7
              2dakobytazzhc53s54z637rcqlcd/include -isystem /projects/NT_Morph/
              spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas
              -0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/include -isystem /projec
              ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
              4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include -isystem
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/parmetis-4.0.3-tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi/inclu
              de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx
              6/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-7frk6gigfe2esd5nmit3
              kx74cili7any/include -isystem /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-u
              m7x2iyg76foka7wtxrnqk34tzu6t5h2/include -isystem /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-
              4.4.0-omydrtg2zhsehbx7g4dvqx5gm237tcjl/include -march=skylake-avx
              512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures
              -this -arch=sm_86    -Xcudafe --diag_suppress=esa_on_defaulted_fu
              nction_ignored -O2 -g -DNDEBUG -fPIC -lmpi -march=skylake-avx512 
              -mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this
               -arch=sm_86 -MD -MT CMakeFiles/PlatoPython.dir/src/PlatoPythonMo
              dule.cpp.o -MF CMakeFiles/PlatoPython.dir/src/PlatoPythonModule.c
              pp.o.d -o CMakeFiles/PlatoPython.dir/src/PlatoPythonModule.cpp.o 
              -c /projects/NT_Morph/analyze/src/PlatoPythonModule.cpp
     32120    [ 94%] Building CXX object unit_tests/CMakeFiles/EngineMeshIntxTe
              sts.dir/PlatoUnitTestMain.cpp.o
     32121    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/open
              mpi-5.0.3-b6l6xqoqgrt7lmbzkzmqrhfxxu3crqqi/bin/mpic++ -DHAVE_AMGX
               -DKOKKOS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -D
              PLATO_ELLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLA
              TO_HYPERBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMOR
              PHIC -DPLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -I/projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/include -I/projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw/include/python3.11
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/platoengine-develop-pag7thdxtu6vi2fhwmfu7nrnfj2eate
              f/include -I/projects/NT_Morph/analyze/src -I/projects/NT_Morph/a
              nalyze/unit_tests/BamG -I/projects/NT_Morph/analyze/build/src -I/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/amgx-2.3.0-hkugdy5pax3gvtr46kkj3ibnu4fiw3tz/include -is
              ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-o2ehkfz2bhseluxp6huekhjncyj5xjug
              /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24
              xcqvwb42/include -isystem /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcn
              uwduug24xcqvwb42/include/details -isystem /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-
              g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/targets/x86_64-linux/include -is
              ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd/inc
              lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5e
              bz76i/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc
              4ztiucjem6u2d7zan/include -isystem /projects/NT_Morph/spack/opt/s
              pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwt
              qm6hdauimehvzz5a3ecqslc2e/include -isystem /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.
              0.3-tlmqz7ykta6tmrs2lf3hq3gs7n2wvjsi/include -isystem /projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/include -isystem /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/netcdf-c-4.9.2-7frk6gigfe2esd5nmit3kx74cili7any/include -i
              system /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/parallel-netcdf-1.12.3-um7x2iyg76foka7wtxrnqk34
              tzu6t5h2/include -isystem /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-omydrtg2zhsehbx7g
              4dvqx5gm237tcjl/include -march=skylake-avx512 -mtune=skylake-avx5
              12  -extended-lambda -Wext-lambda-captures-this -arch=sm_86    -X
              cudafe --diag_suppress=esa_on_defaulted_function_ignored -O2 -g -
              DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-lam
              bda -Wext-lambda-captures-this -arch=sm_86 -MD -MT unit_tests/CMa
              keFiles/EngineMeshIntxTests.dir/PlatoUnitTestMain.cpp.o -MF CMake
              Files/EngineMeshIntxTests.dir/PlatoUnitTestMain.cpp.o.d -o CMakeF
              iles/EngineMeshIntxTests.dir/PlatoUnitTestMain.cpp.o -c /projects
              /NT_Morph/analyze/unit_tests/PlatoUnitTestMain.cpp
     32122    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32123    [ 94%] Built target CriterionStateResponseUnitTests
     32124    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 32125    make[1]: *** [CMakeFiles/Makefile2:2078: unit_tests/CMakeFiles/Me
              shMapUnitTests.dir/all] Error 2
     32126    make[1]: *** Waiting for unfinished jobs....
     32127    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32128    [ 94%] Built target AugLagStressUnitTests
     32129    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32130    [ 94%] Built target AugLagStressCriterionUnitTests
     32131    [ 95%] Linking CXX executable EngineMeshIntxTests

     ...

     32178    [ 99%] Built target ThermoelastostaticTotalLagrangianUnitTests
     32179    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32180    [ 99%] Built target TachoSolverUnitTests
     32181    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32182    [ 99%] Built target HelmholtzFilterUnitTests
     32183    make[1]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 32184    make: *** [Makefile:149: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoanalyze-develop-6cbhxinkmblmfly2hgyurvw6cbm6ulks/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-ckogvznmiucjpgpkgnx7avqm3dck7eqv since platoanalyze-develop-6cbhxinkmblmfly2hgyurvw6cbm6ulks failed
==> Error: morphormtests-main-ckogvznmiucjpgpkgnx7avqm3dck7eqv: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.22 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.08 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.27 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.06 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.06 sec*proc (1 test)
small    =   1.58 sec*proc (4 tests)

Total Test time (real) =  15.65 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
