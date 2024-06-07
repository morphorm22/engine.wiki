Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  51% (110/215)Updating files:  52% (112/215)Updating files:  53% (114/215)Updating files:  54% (117/215)Updating files:  55% (119/215)Updating files:  56% (121/215)Updating files:  57% (123/215)Updating files:  58% (125/215)Updating files:  59% (127/215)Updating files:  60% (129/215)Updating files:  61% (132/215)Updating files:  62% (134/215)Updating files:  63% (136/215)Updating files:  64% (138/215)Updating files:  65% (140/215)Updating files:  66% (142/215)Updating files:  67% (145/215)Updating files:  68% (147/215)Updating files:  69% (149/215)Updating files:  70% (151/215)Updating files:  71% (153/215)Updating files:  72% (155/215)Updating files:  73% (157/215)Updating files:  74% (160/215)Updating files:  75% (162/215)Updating files:  76% (164/215)Updating files:  77% (166/215)Updating files:  78% (168/215)Updating files:  79% (170/215)Updating files:  80% (172/215)Updating files:  81% (175/215)Updating files:  82% (177/215)Updating files:  83% (179/215)Updating files:  84% (181/215)Updating files:  85% (183/215)Updating files:  86% (185/215)Updating files:  87% (188/215)Updating files:  88% (190/215)Updating files:  89% (192/215)Updating files:  90% (194/215)Updating files:  91% (196/215)Updating files:  92% (198/215)Updating files:  93% (200/215)Updating files:  94% (203/215)Updating files:  95% (205/215)Updating files:  96% (207/215)Updating files:  97% (209/215)Updating files:  98% (211/215)Updating files:  99% (213/215)Updating files: 100% (215/215)Updating files: 100% (215/215), done.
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
 -   tg5l7il  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   jfbytmu      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   skkgiem          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   e3e4gbv              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wojnvlp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   f22w4z5                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   embn4xh              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   p3dftma              ^hwloc@2.9.3%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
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
 -   durtwkg              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7joqty5          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   73zbmxx      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   52syymo      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   3vr2h6g          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   lmklavm          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   5rbi2ug          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   yg3dmrl              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   kxnd3sh              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oqjmiwt              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   73auak2              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   5xwbn57                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   qxn5zdc                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ybsaybk                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2k7ojss              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   clqlxse              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qulxm4h              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   kbxbk6n              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   5gv3q6h      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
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
  Stage: 0.00s.  Install: 0.13s.  Post-install: 0.05s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
==> Installing gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n [3/91]
==> No binary for gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
  Stage: 0.54s.  Install: 17.77s.  Post-install: 0.06s.  Total: 18.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
==> Installing ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 [4/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
  Stage: 0.49s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
==> Installing boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i [5/91]
==> No binary for boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
  Stage: 36.48s.  Install: 1m 2.96s.  Post-install: 2.60s.  Total: 1m 42.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
==> Installing util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 [6/91]
==> No binary for util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
  Stage: 2.51s.  Autoreconf: 0.00s.  Configure: 1.49s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.02s.  Total: 4.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
==> Installing libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 [7/91]
==> No binary for libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 7.58s.  Build: 0.87s.  Install: 0.22s.  Post-install: 0.01s.  Total: 9.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
==> Installing libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz [8/91]
==> No binary for libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
  Stage: 1.77s.  Autoreconf: 0.00s.  Configure: 8.44s.  Build: 1.26s.  Install: 0.50s.  Post-install: 0.02s.  Total: 12.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
==> Installing pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk [9/91]
==> No binary for pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
  Stage: 1.34s.  Autoreconf: 0.00s.  Configure: 5.03s.  Build: 1.28s.  Install: 0.41s.  Post-install: 0.02s.  Total: 8.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
==> Installing libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta [10/91]
==> No binary for libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
  Stage: 1.54s.  Autoreconf: 0.00s.  Configure: 6.68s.  Build: 0.72s.  Install: 0.32s.  Post-install: 0.02s.  Total: 9.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
==> Installing lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py [11/91]
==> No binary for lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
  Stage: 0.40s.  Edit: 0.00s.  Build: 1.46s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
==> Installing re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g [12/91]
==> No binary for re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
  Stage: 0.61s.  Configure: 8.11s.  Build: 6.68s.  Install: 0.17s.  Post-install: 0.04s.  Total: 15.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
==> Installing zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 [13/91]
==> No binary for zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
  Stage: 2.08s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.51s.  Post-install: 0.02s.  Total: 15.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
==> Installing xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f [14/91]
==> No binary for xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
  Stage: 7.51s.  Autoreconf: 0.00s.  Configure: 13.27s.  Build: 3.65s.  Install: 2.54s.  Post-install: 0.09s.  Total: 27.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
==> Installing libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk [15/91]
==> No binary for libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 21.71s.  Build: 7.67s.  Install: 1.28s.  Post-install: 0.04s.  Total: 31.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
==> Installing pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn [16/91]
==> No binary for pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
  Stage: 2.02s.  Autoreconf: 0.00s.  Configure: 7.12s.  Build: 12.47s.  Install: 0.98s.  Post-install: 0.05s.  Total: 22.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
==> Installing zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6 [17/91]
==> No binary for zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6 found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
  Stage: 1.52s.  Edit: 0.67s.  Build: 0.56s.  Install: 1.19s.  Post-install: 0.01s.  Total: 4.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
==> Installing zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i [18/91]
==> No binary for zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
  Stage: 1.85s.  Autoreconf: 0.00s.  Configure: 4.63s.  Build: 0.99s.  Install: 0.12s.  Post-install: 0.02s.  Total: 7.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
==> Installing berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj [19/91]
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
  Stage: 1.74s.  Autoreconf: 0.00s.  Configure: 22.22s.  Build: 5.63s.  Install: 0.83s.  Post-install: 0.03s.  Total: 30.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
==> Installing numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq [20/91]
==> No binary for numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
  Stage: 1.13s.  Autoreconf: 0.00s.  Configure: 7.98s.  Build: 0.20s.  Install: 1.11s.  Post-install: 0.02s.  Total: 10.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
==> Installing findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour [21/91]
==> No binary for findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
  Stage: 2.30s.  Autoreconf: 0.00s.  Configure: 1m 0.17s.  Build: 3.38s.  Install: 1.69s.  Post-install: 0.03s.  Total: 1m 7.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
==> Installing ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 [22/91]
==> No binary for ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
  Stage: 3.74s.  Autoreconf: 0.00s.  Configure: 39.82s.  Build: 14.26s.  Install: 6.41s.  Post-install: 0.45s.  Total: 1m 4.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
==> Installing util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb [23/91]
==> No binary for util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.1.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
  Stage: 4.14s.  Autoreconf: 0.00s.  Configure: 30.61s.  Build: 0.85s.  Install: 0.75s.  Post-install: 0.04s.  Total: 36.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
==> Installing libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen [24/91]
==> No binary for libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
  Stage: 1.42s.  Autoreconf: 0.00s.  Configure: 11.81s.  Build: 1.80s.  Install: 0.56s.  Post-install: 0.05s.  Total: 15.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
==> Installing diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy [25/91]
==> No binary for diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
  Stage: 3.39s.  Autoreconf: 0.00s.  Configure: 41.18s.  Build: 1.88s.  Install: 0.94s.  Post-install: 0.03s.  Total: 47.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
==> Installing swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og [26/91]
==> No binary for swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
  Stage: 1.34s.  Autoreconf: 0.00s.  Configure: 12.54s.  Build: 4.09s.  Install: 7.63s.  Post-install: 0.13s.  Total: 25.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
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
  Stage: 1.54s.  Autoreconf: 0.00s.  Configure: 9.21s.  Build: 5.09s.  Install: 0.50s.  Post-install: 0.05s.  Total: 16.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw
==> Installing pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk [28/91]
==> No binary for pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
  Stage: 1.68s.  Edit: 0.00s.  Build: 1.19s.  Install: 0.00s.  Post-install: 0.01s.  Total: 2.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
==> Installing readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow [29/91]
==> No binary for readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 9.79s.  Build: 1.13s.  Install: 0.20s.  Post-install: 0.02s.  Total: 12.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
==> Installing libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e [30/91]
==> No binary for libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
  Stage: 4.00s.  Autoreconf: 0.00s.  Configure: 9.77s.  Build: 2.12s.  Install: 0.42s.  Post-install: 0.02s.  Total: 16.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
==> Installing expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk [31/91]
==> No binary for expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
  Stage: 1.74s.  Autoreconf: 0.00s.  Configure: 9.06s.  Build: 4.50s.  Install: 0.53s.  Post-install: 0.02s.  Total: 15.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
==> Installing m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi [32/91]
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
  Stage: 2.40s.  Autoreconf: 0.00s.  Configure: 51.39s.  Build: 3.49s.  Install: 0.88s.  Post-install: 0.03s.  Total: 58.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
==> Installing bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj [33/91]
==> No binary for bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
  Stage: 1.86s.  Install: 1.90s.  Post-install: 0.01s.  Total: 3.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
==> Installing nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln [34/91]
==> No binary for nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
  Stage: 3.16s.  Autoreconf: 0.00s.  Configure: 15.65s.  Build: 2.68s.  Install: 0.47s.  Post-install: 0.02s.  Total: 22.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
==> Installing sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj [35/91]
==> No binary for sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 6.28s.  Build: 59.69s.  Install: 0.27s.  Post-install: 0.05s.  Total: 1m 6.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj
==> Installing gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd [36/91]
==> No binary for gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 8.47s.  Build: 2.24s.  Install: 1.06s.  Post-install: 0.03s.  Total: 12.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
==> Installing libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm [37/91]
==> No binary for libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 11.63s.  Build: 1.54s.  Install: 0.81s.  Post-install: 0.03s.  Total: 14.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
==> Installing bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e [38/91]
==> No binary for bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 40.80s.  Build: 1.89s.  Install: 1.66s.  Post-install: 0.07s.  Total: 45.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
==> Installing tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d [39/91]
==> No binary for tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 48.01s.  Build: 3.77s.  Install: 0.89s.  Post-install: 0.04s.  Total: 53.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d
==> Installing perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf [40/91]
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
  Stage: 1.88s.  Configure: 1m 12.72s.  Build: 25.05s.  Install: 15.14s.  Post-install: 0.48s.  Total: 1m 55.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf
==> Installing libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm [41/91]
==> No binary for libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
  Stage: 1.90s.  Autoreconf: 0.00s.  Configure: 7.91s.  Build: 1.17s.  Install: 0.34s.  Post-install: 0.01s.  Total: 11.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
==> Installing gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk [42/91]
==> No binary for gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk
  Stage: 14.02s.  Autoreconf: 0.00s.  Configure: 2m 46.94s.  Build: 1m 40.90s.  Install: 27.11s.  Post-install: 0.37s.  Total: 5m 9.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk
==> Installing openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan [43/91]
==> No binary for openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.27/OpenBLAS-0.3.27.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan
  Stage: 2.68s.  Edit: 0.00s.  Build: 3m 27.63s.  Install: 3.24s.  Post-install: 0.11s.  Total: 3m 33.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan
==> Installing autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif [44/91]
==> No binary for autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
  Stage: 2.19s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.29s.  Install: 0.21s.  Post-install: 0.03s.  Total: 4.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
==> Installing openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k [45/91]
==> No binary for openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.0.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
  Stage: 3.26s.  Install: 34.95s.  Post-install: 0.06s.  Total: 38.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
==> Installing libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o [46/91]
==> No binary for libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 9.57s.  Build: 1.84s.  Install: 0.31s.  Post-install: 0.02s.  Total: 12.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
==> Installing hwloc-2.9.3-p3dftmanjdgtag7vmg4dkll4y4bsnk35 [47/91]
==> No binary for hwloc-2.9.3-p3dftmanjdgtag7vmg4dkll4y4bsnk35 found: installing from source
==> Fetching https://download.open-mpi.org/release/hwloc/v2.9/hwloc-2.9.3.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-p3dftmanjdgtag7vmg4dkll4y4bsnk35
  Stage: 1.62s.  Autoreconf: 0.00s.  Configure: 23.12s.  Build: 5.99s.  Install: 1.40s.  Post-install: 0.11s.  Total: 32.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-p3dftmanjdgtag7vmg4dkll4y4bsnk35
==> Installing automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn [48/91]
==> No binary for automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 3.38s.  Build: 0.41s.  Install: 0.27s.  Post-install: 0.04s.  Total: 4.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
==> Installing curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5 [49/91]
==> No binary for curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
  Stage: 3.33s.  Autoreconf: 0.00s.  Configure: 35.40s.  Build: 7.55s.  Install: 1.85s.  Post-install: 0.09s.  Total: 48.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
==> Installing libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h [50/91]
==> No binary for libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
  Stage: 0.74s.  Autoreconf: 0.00s.  Configure: 18.97s.  Build: 3.47s.  Install: 0.69s.  Post-install: 0.03s.  Total: 23.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
==> Installing krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4 [51/91]
==> No binary for krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4 found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
  Stage: 2.50s.  Autoreconf: 0.00s.  Configure: 27.91s.  Build: 17.54s.  Install: 2.27s.  Post-install: 0.06s.  Total: 50.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
==> Installing python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw [52/91]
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
  Stage: 1.85s.  Configure: 1m 1.38s.  Build: 18.85s.  Install: 10.25s.  Post-install: 1.43s.  Total: 1m 33.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw
==> Installing numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty [53/91]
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
  Stage: 1.40s.  Autoreconf: 4.19s.  Configure: 4.65s.  Build: 1.53s.  Install: 0.51s.  Post-install: 0.02s.  Total: 12.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty
==> Installing cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik [54/91]
==> No binary for cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.29.4/cmake-3.29.4.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik
  Stage: 2.70s.  Bootstrap: 1m 14.47s.  Build: 1m 52.49s.  Install: 2.77s.  Post-install: 1.94s.  Total: 3m 14.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik
==> Installing pmix-5.0.1-durtwkgzezgoxjtmo2klunwjaoz3li32 [55/91]
==> No binary for pmix-5.0.1-durtwkgzezgoxjtmo2klunwjaoz3li32 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-durtwkgzezgoxjtmo2klunwjaoz3li32
  Stage: 1.28s.  Autoreconf: 0.00s.  Configure: 37.57s.  Build: 1m 4.41s.  Install: 6.48s.  Post-install: 0.10s.  Total: 1m 49.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-durtwkgzezgoxjtmo2klunwjaoz3li32
==> Installing openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua [56/91]
==> No binary for openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
  Stage: 1.35s.  Autoreconf: 0.00s.  Configure: 55.45s.  Build: 3.08s.  Install: 0.56s.  Post-install: 0.04s.  Total: 1m 0.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
==> Installing esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw [57/91]
==> No binary for esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
  Stage: 13.91s.  Install: 0.40s.  Post-install: 0.92s.  Total: 15.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
==> Installing ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu [58/91]
==> No binary for ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu
  Stage: 2.05s.  Configure: 18.37s.  Install: 0.01s.  Post-install: 0.04s.  Total: 20.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu
==> Installing python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5 [59/91]
==> No binary for python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5 found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5
  Stage: 0.00s.  Install: 0.07s.  Post-install: 0.02s.  Total: 0.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5
==> Installing libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst [60/91]
==> No binary for libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst
  Stage: 0.46s.  Cmake: 0.78s.  Build: 0.78s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst
==> Installing snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy [61/91]
==> No binary for snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy
  Stage: 0.52s.  Cmake: 4.08s.  Build: 1.21s.  Install: 0.09s.  Post-install: 0.02s.  Total: 6.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy
==> Installing arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42 [62/91]
==> No binary for arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42
  Stage: 0.72s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42
==> Installing netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb [63/91]
==> No binary for netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb
  Stage: 0.79s.  Cmake: 5.52s.  Build: 34.57s.  Install: 1.08s.  Post-install: 0.06s.  Total: 42.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb
==> Installing metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e [64/91]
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
  Stage: 0.55s.  Cmake: 1.03s.  Build: 1.67s.  Install: 0.20s.  Post-install: 0.03s.  Total: 3.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e
==> Installing jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd [65/91]
==> No binary for jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd
  Stage: 0.41s.  Cmake: 1.41s.  Build: 2.36s.  Install: 0.11s.  Post-install: 0.04s.  Total: 4.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd
==> Installing googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3 [66/91]
==> No binary for googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3
  Stage: 0.54s.  Cmake: 1.34s.  Build: 12.16s.  Install: 0.18s.  Post-install: 0.04s.  Total: 14.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3
==> Installing openmpi-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd [67/91]
==> No binary for openmpi-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd
  Stage: 5.87s.  Autoreconf: 0.00s.  Configure: 2m 26.20s.  Build: 2m 22.33s.  Install: 25.33s.  Post-install: 0.52s.  Total: 5m 20.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd
==> Installing py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q [68/91]
==> No binary for py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q
  Stage: 0.80s.  Install: 2.24s.  Post-install: 0.19s.  Total: 3.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q
==> Installing c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs [69/91]
==> No binary for c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs
  Stage: 0.60s.  Cmake: 0.53s.  Build: 0.93s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs
==> Installing Tpmumps-3.0.4-l2x7iju3h5ycww6zyc4ucqgk7glrh3hn [70/91]
==> No binary for Tpmumps-3.0.4-l2x7iju3h5ycww6zyc4ucqgk7glrh3hn found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-l2x7iju3h5ycww6zyc4ucqgk7glrh3hn
  Stage: 1.55s.  Autoreconf: 1.02s.  Configure: 7.02s.  Build: 12.36s.  Install: 0.27s.  Post-install: 0.03s.  Total: 22.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-l2x7iju3h5ycww6zyc4ucqgk7glrh3hn
==> Installing parallel-netcdf-1.12.3-clqlxsez6bjqxbpj6zu2mzro4nkwwtq3 [71/91]
==> No binary for parallel-netcdf-1.12.3-clqlxsez6bjqxbpj6zu2mzro4nkwwtq3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-clqlxsez6bjqxbpj6zu2mzro4nkwwtq3
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 30.53s.  Build: 34.60s.  Install: 1.59s.  Post-install: 0.06s.  Total: 1m 7.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-clqlxsez6bjqxbpj6zu2mzro4nkwwtq3
==> Installing parmetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yngort42 [72/91]
==> No binary for parmetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yngort42 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yngort42
  Stage: 0.55s.  Cmake: 0.77s.  Build: 1.45s.  Install: 0.15s.  Post-install: 0.04s.  Total: 3.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yngort42
==> Installing hdf5-1.12.2-jfbytmu7xhw7knn5boxt7fjshmmwlej7 [73/91]
==> No binary for hdf5-1.12.2-jfbytmu7xhw7knn5boxt7fjshmmwlej7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-jfbytmu7xhw7knn5boxt7fjshmmwlej7
  Stage: 3.86s.  Cmake: 28.81s.  Build: 24.74s.  Install: 0.82s.  Post-install: 0.37s.  Total: 58.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-jfbytmu7xhw7knn5boxt7fjshmmwlej7
==> Installing py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4 [74/91]
==> No binary for py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4
  Stage: 1.21s.  Install: 0.79s.  Post-install: 0.11s.  Total: 2.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4
==> Installing py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko [75/91]
==> No binary for py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko
  Stage: 2.63s.  Install: 0.43s.  Post-install: 0.03s.  Total: 3.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko
==> Installing ipopt-3.14.5-f36xdykbjbfgi2ixlxtqop4ertl45xko [76/91]
==> No binary for ipopt-3.14.5-f36xdykbjbfgi2ixlxtqop4ertl45xko found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-f36xdykbjbfgi2ixlxtqop4ertl45xko
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 13.99s.  Build: 1m 46.39s.  Install: 1.01s.  Post-install: 0.04s.  Total: 2m 2.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-f36xdykbjbfgi2ixlxtqop4ertl45xko
==> Installing netcdf-c-4.9.2-73auak2mspjtq2xrmxaxvrconlzvk3il [77/91]
==> No binary for netcdf-c-4.9.2-73auak2mspjtq2xrmxaxvrconlzvk3il found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-73auak2mspjtq2xrmxaxvrconlzvk3il
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 29.11s.  Build: 15.01s.  Install: 1.96s.  Post-install: 0.05s.  Total: 47.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-73auak2mspjtq2xrmxaxvrconlzvk3il
==> Installing matio-1.5.26-kxnd3shiwep3jvl3kkvoaxl32s72aw7m [78/91]
==> No binary for matio-1.5.26-kxnd3shiwep3jvl3kkvoaxl32s72aw7m found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-kxnd3shiwep3jvl3kkvoaxl32s72aw7m
  Stage: 2.19s.  Autoreconf: 0.00s.  Configure: 10.45s.  Build: 15.30s.  Install: 0.34s.  Post-install: 0.04s.  Total: 28.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-kxnd3shiwep3jvl3kkvoaxl32s72aw7m
==> Installing cgns-4.4.0-yg3dmrllkxu7i2ndqtguuvycbfh6dkoa [79/91]
==> No binary for cgns-4.4.0-yg3dmrllkxu7i2ndqtguuvycbfh6dkoa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-yg3dmrllkxu7i2ndqtguuvycbfh6dkoa
  Stage: 0.46s.  Cmake: 2.45s.  Build: 26.31s.  Install: 0.32s.  Post-install: 0.04s.  Total: 29.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yg3dmrllkxu7i2ndqtguuvycbfh6dkoa
==> Installing meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq [80/91]
==> No binary for meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq
  Stage: 2.47s.  Install: 1.54s.  Post-install: 0.11s.  Total: 4.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq
==> Installing py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud [81/91]
==> No binary for py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud
  Stage: 1.32s.  Install: 2m 34.04s.  Post-install: 0.14s.  Total: 2m 35.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud
==> Installing py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia [82/91]
==> No binary for py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia
  Stage: 0.44s.  Install: 0.65s.  Post-install: 0.05s.  Total: 1.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia
==> Installing trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso [83/91]
==> No binary for trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso
  Stage: 33.62s.  Cmake: 17.91s.  Build: 12m 52.96s.  Install: 4.85s.  Post-install: 3.29s.  Total: 13m 53.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso
==> Installing py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae [84/91]
==> No binary for py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae
  Stage: 0.35s.  Install: 0.66s.  Post-install: 0.03s.  Total: 1.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae
==> Installing py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv [85/91]
==> No binary for py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv
  Stage: 0.45s.  Install: 0.80s.  Post-install: 0.03s.  Total: 1.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv
==> Installing py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5 [86/91]
==> No binary for py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5
  Stage: 1.11s.  Install: 1.37s.  Post-install: 0.03s.  Total: 2.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5
==> Installing py-numpy-1.26.4-t56ve2n6ax777atul5q4iljqg2o7o4gv [87/91]
==> No binary for py-numpy-1.26.4-t56ve2n6ax777atul5q4iljqg2o7o4gv found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-t56ve2n6ax777atul5q4iljqg2o7o4gv
  Stage: 1.45s.  Install: 48.18s.  Post-install: 0.29s.  Total: 50.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-t56ve2n6ax777atul5q4iljqg2o7o4gv
==> Installing nlopt-2.7.1-wxublckbznglkcramj2c2qkzhrpz545l [88/91]
==> No binary for nlopt-2.7.1-wxublckbznglkcramj2c2qkzhrpz545l found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-wxublckbznglkcramj2c2qkzhrpz545l
  Stage: 1.93s.  Cmake: 4.60s.  Build: 5.34s.  Install: 0.19s.  Post-install: 0.04s.  Total: 12.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-wxublckbznglkcramj2c2qkzhrpz545l
==> Installing platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv [89/91]
==> No binary for platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv
  Stage: 0.00s.  Cmake: 3.74s.  Build: 2m 8.34s.  Install: 1.16s.  Post-install: 1.05s.  Total: 2m 14.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv
==> Installing platoanalyze-develop-52syymokarbaypviothcvy3s63orltcj [90/91]
==> No binary for platoanalyze-develop-52syymokarbaypviothcvy3s63orltcj found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

69 errors found in build log:
     1004    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmp
             i-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd/bin/mpic++ -DBOOST_NO_AUT
             O_PTR=1 -DKOKKOS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIAT
             ION -DPLATO_ELLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ 
             -DPLATO_HYPERBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICR
             OMORPHIC -DPLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -I/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/include -I/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw/include/python3.11 
             -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/i
             nclude -I/projects/NT_Morph/analyze/src -I/projects/NT_Morph/analy
             ze/unit_tests/BamG -I/projects/NT_Morph/analyze/build/src -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcq
             vwb42/include/details -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-p3dftmanjdgta
             g7vmg4dkll4y4bsnk35/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3b
             rfhqywiosz6rzyh6dtp5ebz76i/include -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3
             .27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/me
             tis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/parmetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yngort42/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/include -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/netcdf-c-4.9.2-73auak2mspjtq2xrmxaxvrconlzvk3il/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-clqlxsez6bjqxbpj
             6zu2mzro4nkwwtq3/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yg3dmrllkxu
             7i2ndqtguuvycbfh6dkoa/include -march=skylake-avx512 -mtune=skylake
             -avx512    -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=skylake-av
             x512 -MD -MT unit_tests/CMakeFiles/MeshMapUnitTests.dir/PlatoUnitT
             estMain.cpp.o -MF CMakeFiles/MeshMapUnitTests.dir/PlatoUnitTestMai
             n.cpp.o.d -o CMakeFiles/MeshMapUnitTests.dir/PlatoUnitTestMain.cpp
             .o -c /projects/NT_Morph/analyze/unit_tests/PlatoUnitTestMain.cpp
     1005    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1006    [ 93%] Built target ThermostaticUnitTests
     1007    [ 93%] Building CXX object unit_tests/CMakeFiles/EngineMeshIntxTes
             ts.dir/PlatoUnitTestMain.cpp.o
     1008    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmp
             i-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd/bin/mpic++ -DKOKKOS_DEPEN
             DENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_ELLIPTIC -
             DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DP
             LATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -DPLATO_PARAB
             OLIC -DPLATO_TACHO -DPLATO_TPETRA -I/projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtae
             yxczaaj2mcq4wrwqqrwkxhw/include -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42
             cgrwknpvtabkybr4g3oudupw/include/python3.11 -I/projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengin
             e-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/include -I/projects/NT_
             Morph/analyze/src -I/projects/NT_Morph/analyze/unit_tests/BamG -I/
             projects/NT_Morph/analyze/build/src -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-5rbi2ugropzeamy77lezxxp467nblfso/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/a
             rborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include/details 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/hwloc-2.9.3-p3dftmanjdgtag7vmg4dkll4y4bsnk35/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5eb
             z76i/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4zt
             iucjem6u2d7zan/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hd
             auimehvzz5a3ecqslc2e/include -isystem /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-qul
             xm4hd6yrpd5bocrffz6d2yngort42/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.
             1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/include -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netc
             df-c-4.9.2-73auak2mspjtq2xrmxaxvrconlzvk3il/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/parallel-netcdf-1.12.3-clqlxsez6bjqxbpj6zu2mzro4nkwwtq3/inclu
             de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/cgns-4.4.0-yg3dmrllkxu7i2ndqtguuvycbfh6dkoa/
             include -march=skylake-avx512 -mtune=skylake-avx512    -O2 -g -DND
             EBUG -march=skylake-avx512 -mtune=skylake-avx512 -MD -MT unit_test
             s/CMakeFiles/EngineMeshIntxTests.dir/PlatoUnitTestMain.cpp.o -MF C
             MakeFiles/EngineMeshIntxTests.dir/PlatoUnitTestMain.cpp.o.d -o CMa
             keFiles/EngineMeshIntxTests.dir/PlatoUnitTestMain.cpp.o -c /projec
             ts/NT_Morph/analyze/unit_tests/PlatoUnitTestMain.cpp
     1009    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex8_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool&
             ) const':
  >> 1010    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:241:32
             : error: 'Hex8' in namespace 'Plato' does not name a type
     1011      241 |     using ElementType = Plato::Hex8;
     1012          |                                ^~~~
  >> 1013    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:242:31
             : error: 'ElementType' was not declared in this scope
     1014      242 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1015          |                               ^~~~~~~~~~~
  >> 1016    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:242:57
             : error: template argument 1 is invalid
     1017      242 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1018          |                                                         ^
  >> 1019    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:242:69
             : error: invalid user-defined conversion from 'std::shared_ptr<Pla
             to::EngineMesh>' to 'int' [-fpermissive]
     1020      242 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1021          |                                                           
                       ^~~~~
     1022    In file included from /usr/include/c++/11/bits/shared_ptr.h:53,
     1023                     from /usr/include/c++/11/memory:77,
     1024                     from /projects/NT_Morph/analyze/src/PlatoMesh.hpp
             :3,
     1025                     from /projects/NT_Morph/analyze/unit_tests/util/P
             latoTestHelpers.hpp:4,
     1026                     from /projects/NT_Morph/analyze/unit_tests/PlatoM
             eshMapTests.cpp:1:
     1027    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note: candidat
             e is: 'std::__shared_ptr<_Tp, _Lp>::operator bool() const [with _T
             p = Plato::EngineMesh; __gnu_cxx::_Lock_policy _Lp = __gnu_cxx::_S
             _atomic]' (near match)
     1028     1299 |       explicit operator bool() const noexcept
     1029          |                ^~~~~~~~
     1030    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note:   return
              type 'bool' of explicit conversion function cannot be converted t
             o 'int' with a qualification conversion
  >> 1031    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:245:53
             : error: 'ElementType' is not a class, namespace, or enumeration
     1032      245 |     Plato::ScalarMultiVector tBases("basis values", Elemen
             tType::mNumNodesPerCell, tNElems);
     1033          |                                                     ^~~~~~
             ~~~~~
     1034    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In la
             mbda function:
  >> 1035    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:254:66
             : error: template argument 1 is invalid
     1036      254 |         Plato::Array<ElementType::mNumNodesPerCell, Plato:
             :Scalar> tElemBases(0.0);
     1037          |                                                           
                    ^
  >> 1038    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:255:65
             : error: template argument 1 is invalid
     1039      255 |         Plato::Array<ElementType::mNumSpatialDims, Plato::
             Scalar> tInPoint(0.0);
     1040          |                                                           
                   ^
  >> 1041    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:258:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1042      258 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1043          |                                 ^~~~~~~~~~~
  >> 1044    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:260:55
             : error: 'ElementType' is not a class, namespace, or enumeration
     1045      260 |             auto iVertOrdinal = tCells2Nodes(aOrdinal*Elem
             entType::mNumNodesPerCell+iVert);
     1046          |                                                       ^~~~
             ~~~~~~~
  >> 1047    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:261:34
             : error: 'ElementType' is not a class, namespace, or enumeration
     1048      261 |             for(int iDim=0; iDim<ElementType::mNumSpatialD
             ims; iDim++)
     1049          |                                  ^~~~~~~~~~~
  >> 1050    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:263:25
             : error: 'tInPoint' cannot be used as a function
     1051      263 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1052          |                 ~~~~~~~~^~~~~~
  >> 1053    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:263:56
             : error: 'ElementType' is not a class, namespace, or enumeration
     1054      263 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1055          |                                                        ^~~
             ~~~~~~~~
  >> 1056    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:264:35
             : error: 'ElementType' is not a class, namespace, or enumeration
     1057      264 |                                 / ElementType::mNumNodesPe
             rCell;
     1058          |                                   ^~~~~~~~~~~
  >> 1059    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:268:51
             : error: 'ElementType' is not a class, namespace, or enumeration
     1060      268 |         auto iVertOrdinal = tCells2Nodes(aOrdinal*ElementT
             ype::mNumNodesPerCell+iVert);
     1061          |                                                   ^~~~~~~~
             ~~~
  >> 1062    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:269:30
             : error: 'ElementType' is not a class, namespace, or enumeration
     1063      269 |         for(int iDim=0; iDim<ElementType::mNumSpatialDims;
              iDim++)
     1064          |                              ^~~~~~~~~~~
  >> 1065    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:271:21
             : error: 'tInPoint' cannot be used as a function
     1066      271 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1067          |             ~~~~~~~~^~~~~~
  >> 1068    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:271:52
             : error: 'ElementType' is not a class, namespace, or enumeration
     1069      271 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1070          |                                                    ^~~~~~~
             ~~~~
  >> 1071    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:272:21
             : error: 'tInPoint' cannot be used as a function
     1072      272 |             tInPoint(iDim) /= 2;
     1073          |             ~~~~~~~~^~~~~~
  >> 1074    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:275:18
             : error: 'tGetBasis' cannot be used as a function
     1075      275 |         tGetBasis(aOrdinal, tInPoint, tElemBases);
     1076          |         ~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >> 1077    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:277:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1078      277 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1079          |                                 ^~~~~~~~~~~
  >> 1080    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:279:49
             : error: 'tElemBases' cannot be used as a function
     1081      279 |             tBases(iVert, aOrdinal) = tElemBases(iVert);
     1082          |                                       ~~~~~~~~~~^~~~~~~
     1083    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex8_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool&
             ) const':
  >> 1084    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:292:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1085      292 |         for(int iNode=0; iNode<(ElementType::mNumNodesPerC
             ell); iNode++)
     1086          |                                 ^~~~~~~~~~~
     1087    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Quad4_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1088    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:330:32
             : error: 'Quad4' in namespace 'Plato' does not name a type
     1089      330 |     using ElementType = Plato::Quad4;
     1090          |                                ^~~~~
  >> 1091    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:331:31
             : error: 'ElementType' was not declared in this scope
     1092      331 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1093          |                               ^~~~~~~~~~~
  >> 1094    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:331:57
             : error: template argument 1 is invalid
     1095      331 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1096          |                                                         ^
  >> 1097    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:331:69
             : error: invalid user-defined conversion from 'std::shared_ptr<Pla
             to::EngineMesh>' to 'int' [-fpermissive]
     1098      331 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1099          |                                                           
                       ^~~~~
     1100    In file included from /usr/include/c++/11/bits/shared_ptr.h:53,
     1101                     from /usr/include/c++/11/memory:77,
     1102                     from /projects/NT_Morph/analyze/src/PlatoMesh.hpp
             :3,
     1103                     from /projects/NT_Morph/analyze/unit_tests/util/P
             latoTestHelpers.hpp:4,
     1104                     from /projects/NT_Morph/analyze/unit_tests/PlatoM
             eshMapTests.cpp:1:
     1105    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note: candidat
             e is: 'std::__shared_ptr<_Tp, _Lp>::operator bool() const [with _T
             p = Plato::EngineMesh; __gnu_cxx::_Lock_policy _Lp = __gnu_cxx::_S
             _atomic]' (near match)
     1106     1299 |       explicit operator bool() const noexcept
     1107          |                ^~~~~~~~
     1108    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note:   return
              type 'bool' of explicit conversion function cannot be converted t
             o 'int' with a qualification conversion
  >> 1109    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:334:53
             : error: 'ElementType' is not a class, namespace, or enumeration
     1110      334 |     Plato::ScalarMultiVector tBases("basis values", Elemen
             tType::mNumNodesPerCell, tNElems);
     1111          |                                                     ^~~~~~
             ~~~~~
     1112    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In la
             mbda function:
  >> 1113    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:343:66
             : error: template argument 1 is invalid
     1114      343 |         Plato::Array<ElementType::mNumNodesPerCell, Plato:
             :Scalar> tElemBases(0.0);
     1115          |                                                           
                    ^
  >> 1116    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:344:65
             : error: template argument 1 is invalid
     1117      344 |         Plato::Array<ElementType::mNumSpatialDims, Plato::
             Scalar> tInPoint(0.0);
     1118          |                                                           
                   ^
  >> 1119    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:347:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1120      347 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1121          |                                 ^~~~~~~~~~~
  >> 1122    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:349:55
             : error: 'ElementType' is not a class, namespace, or enumeration
     1123      349 |             auto iVertOrdinal = tCells2Nodes(aOrdinal*Elem
             entType::mNumNodesPerCell+iVert);
     1124          |                                                       ^~~~
             ~~~~~~~
  >> 1125    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:350:34
             : error: 'ElementType' is not a class, namespace, or enumeration
     1126      350 |             for(int iDim=0; iDim<ElementType::mNumSpatialD
             ims; iDim++)
     1127          |                                  ^~~~~~~~~~~
  >> 1128    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:352:25
             : error: 'tInPoint' cannot be used as a function
     1129      352 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1130          |                 ~~~~~~~~^~~~~~
  >> 1131    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:352:56
             : error: 'ElementType' is not a class, namespace, or enumeration
     1132      352 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1133          |                                                        ^~~
             ~~~~~~~~
  >> 1134    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:353:35
             : error: 'ElementType' is not a class, namespace, or enumeration
     1135      353 |                                 / ElementType::mNumNodesPe
             rCell;
     1136          |                                   ^~~~~~~~~~~
  >> 1137    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:357:51
             : error: 'ElementType' is not a class, namespace, or enumeration
     1138      357 |         auto iVertOrdinal = tCells2Nodes(aOrdinal*ElementT
             ype::mNumNodesPerCell+iVert);
     1139          |                                                   ^~~~~~~~
             ~~~
  >> 1140    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:358:30
             : error: 'ElementType' is not a class, namespace, or enumeration
     1141      358 |         for(int iDim=0; iDim<ElementType::mNumSpatialDims;
              iDim++)
     1142          |                              ^~~~~~~~~~~
  >> 1143    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:360:21
             : error: 'tInPoint' cannot be used as a function
     1144      360 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1145          |             ~~~~~~~~^~~~~~
  >> 1146    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:360:52
             : error: 'ElementType' is not a class, namespace, or enumeration
     1147      360 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1148          |                                                    ^~~~~~~
             ~~~~
  >> 1149    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:361:21
             : error: 'tInPoint' cannot be used as a function
     1150      361 |             tInPoint(iDim) /= 2;
     1151          |             ~~~~~~~~^~~~~~
  >> 1152    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:364:18
             : error: 'tGetBasis' cannot be used as a function
     1153      364 |         tGetBasis(aOrdinal, tInPoint, tElemBases);
     1154          |         ~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >> 1155    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:366:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1156      366 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1157          |                                 ^~~~~~~~~~~
  >> 1158    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:368:49
             : error: 'tElemBases' cannot be used as a function
     1159      368 |             tBases(iVert, aOrdinal) = tElemBases(iVert);
     1160          |                                       ~~~~~~~~~~^~~~~~~
     1161    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Quad4_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1162    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:380:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1163      380 |         for(int iNode=0; iNode<(ElementType::mNumNodesPerC
             ell); iNode++)
     1164          |                                 ^~~~~~~~~~~
     1165    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex27_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1166    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:421:32
             : error: 'Hex27' in namespace 'Plato' does not name a type
     1167      421 |     using ElementType = Plato::Hex27;
     1168          |                                ^~~~~
  >> 1169    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:422:31
             : error: 'ElementType' was not declared in this scope
     1170      422 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1171          |                               ^~~~~~~~~~~
  >> 1172    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:422:57
             : error: template argument 1 is invalid
     1173      422 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1174          |                                                         ^
  >> 1175    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:422:69
             : error: invalid user-defined conversion from 'std::shared_ptr<Pla
             to::EngineMesh>' to 'int' [-fpermissive]
     1176      422 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1177          |                                                           
                       ^~~~~
     1178    In file included from /usr/include/c++/11/bits/shared_ptr.h:53,
     1179                     from /usr/include/c++/11/memory:77,
     1180                     from /projects/NT_Morph/analyze/src/PlatoMesh.hpp
             :3,
     1181                     from /projects/NT_Morph/analyze/unit_tests/util/P
             latoTestHelpers.hpp:4,
     1182                     from /projects/NT_Morph/analyze/unit_tests/PlatoM
             eshMapTests.cpp:1:
     1183    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note: candidat
             e is: 'std::__shared_ptr<_Tp, _Lp>::operator bool() const [with _T
             p = Plato::EngineMesh; __gnu_cxx::_Lock_policy _Lp = __gnu_cxx::_S
             _atomic]' (near match)
     1184     1299 |       explicit operator bool() const noexcept
     1185          |                ^~~~~~~~
     1186    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note:   return
              type 'bool' of explicit conversion function cannot be converted t
             o 'int' with a qualification conversion
  >> 1187    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:425:53
             : error: 'ElementType' is not a class, namespace, or enumeration
     1188      425 |     Plato::ScalarMultiVector tBases("basis values", Elemen
             tType::mNumNodesPerCell, tNElems);
     1189          |                                                     ^~~~~~
             ~~~~~
     1190    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In la
             mbda function:
  >> 1191    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:434:66
             : error: template argument 1 is invalid
     1192      434 |         Plato::Array<ElementType::mNumNodesPerCell, Plato:
             :Scalar> tElemBases(0.0);
     1193          |                                                           
                    ^
  >> 1194    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:435:65
             : error: template argument 1 is invalid
     1195      435 |         Plato::Array<ElementType::mNumSpatialDims, Plato::
             Scalar> tInPoint(0.0);
     1196          |                                                           
                   ^
  >> 1197    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:438:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1198      438 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1199          |                                 ^~~~~~~~~~~
  >> 1200    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:440:55
             : error: 'ElementType' is not a class, namespace, or enumeration
     1201      440 |             auto iVertOrdinal = tCells2Nodes(aOrdinal*Elem
             entType::mNumNodesPerCell+iVert);
     1202          |                                                       ^~~~
             ~~~~~~~
  >> 1203    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:441:34
             : error: 'ElementType' is not a class, namespace, or enumeration
     1204      441 |             for(int iDim=0; iDim<ElementType::mNumSpatialD
             ims; iDim++)
     1205          |                                  ^~~~~~~~~~~
  >> 1206    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:443:25
             : error: 'tInPoint' cannot be used as a function
     1207      443 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1208          |                 ~~~~~~~~^~~~~~
  >> 1209    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:443:56
             : error: 'ElementType' is not a class, namespace, or enumeration
     1210      443 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1211          |                                                        ^~~
             ~~~~~~~~
  >> 1212    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:444:35
             : error: 'ElementType' is not a class, namespace, or enumeration
     1213      444 |                                 / ElementType::mNumNodesPe
             rCell;
     1214          |                                   ^~~~~~~~~~~
  >> 1215    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:448:51
             : error: 'ElementType' is not a class, namespace, or enumeration
     1216      448 |         auto iVertOrdinal = tCells2Nodes(aOrdinal*ElementT
             ype::mNumNodesPerCell+iVert);
     1217          |                                                   ^~~~~~~~
             ~~~
  >> 1218    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:449:30
             : error: 'ElementType' is not a class, namespace, or enumeration
     1219      449 |         for(int iDim=0; iDim<ElementType::mNumSpatialDims;
              iDim++)
     1220          |                              ^~~~~~~~~~~
  >> 1221    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:451:21
             : error: 'tInPoint' cannot be used as a function
     1222      451 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1223          |             ~~~~~~~~^~~~~~
  >> 1224    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:451:52
             : error: 'ElementType' is not a class, namespace, or enumeration
     1225      451 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1226          |                                                    ^~~~~~~
             ~~~~
  >> 1227    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:452:21
             : error: 'tInPoint' cannot be used as a function
     1228      452 |             tInPoint(iDim) /= 2;
     1229          |             ~~~~~~~~^~~~~~
  >> 1230    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:455:18
             : error: 'tGetBasis' cannot be used as a function
     1231      455 |         tGetBasis(aOrdinal, tInPoint, tElemBases);
     1232          |         ~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >> 1233    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:457:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1234      457 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1235          |                                 ^~~~~~~~~~~
  >> 1236    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:459:49
             : error: 'tElemBases' cannot be used as a function
     1237      459 |             tBases(iVert, aOrdinal) = tElemBases(iVert);
     1238          |                                       ~~~~~~~~~~^~~~~~~
     1239    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex27_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1240    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:479:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1241      479 |         for(int iNode=0; iNode<(ElementType::mNumNodesPerC
             ell); iNode++)
     1242          |                                 ^~~~~~~~~~~
     1243    [ 93%] Linking CXX executable SolverInterfaceUnitTests
     1244    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
             3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link_sc
             ript CMakeFiles/SolverInterfaceUnitTests.dir/link.txt --verbose=1
     1245    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd/bin/mpic+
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
             0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib:/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yg3d
             mrllkxu7i2ndqtguuvycbfh6dkoa/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-73auak2m
             spjtq2xrmxaxvrconlzvk3il/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-clql
             xsez6bjqxbpj6zu2mzro4nkwwtq3/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-qulxm4hd
             6yrpd5bocrffz6d2yngort42/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdaui
             mehvzz5a3ecqslc2e/lib:/projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4
             ornzlnmx6/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u
             2d7zan/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
             /lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/hwloc-2.9.3-p3dftmanjdgtag7vmg4dkll4y4bsnk35/lib:::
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
             /gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/l
             ib/libPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wso
             eu4wmj3out24o2cphpv/lib/libPlatoInterface.a /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-
             develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPlatoParser.a /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/lib
             PlatoExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wm
             j3out24o2cphpv/lib/libPlatoConsole.a /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop
             -5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPlatoGeometryESP.a -locsm
              -legads -locsm util/libAnalyze_UnitTestUtils.so ../src/libanalyze
             .so BamG/libBamGlib.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wso
             eu4wmj3out24o2cphpv/lib/libPlatoDataLayer.a /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-
             develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPlatoInterface.a /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/
             libPlatoParser.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj
             3out24o2cphpv/lib/libPlatoExceptions.a /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-devel
             op-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPlatoConsole.a /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPlat
             oGeometryESP.a -locsm -legads -locsm -legads /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libmuelu-adapters.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/l
             ibmuelu.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp4
             67nblfso/lib/libpercept.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugr
             opzeamy77lezxxp467nblfso/lib/libstk_emend.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_balance_lib.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso
             /lib/libstk_tools_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugrop
             zeamy77lezxxp467nblfso/lib/libstk_transfer_utils_lib.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_i
             o_util.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp46
             7nblfso/lib/libstk_io.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugrop
             zeamy77lezxxp467nblfso/lib/libstk_mesh_base.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_transfer.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/
             lib/libstk_search.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeam
             y77lezxxp467nblfso/lib/libstk_topology.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_expreval.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/l
             ibstk_math.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezx
             xp467nblfso/lib/libstk_coupling.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_util_command_line.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib
             /libstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeam
             y77lezxxp467nblfso/lib/libstk_util_registry.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_util_env.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/
             lib/libstk_util_parallel.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ug
             ropzeamy77lezxxp467nblfso/lib/libstk_util_util.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libintrepid2.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/
             lib/libintrepid.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy7
             7lezxxp467nblfso/lib/libifpack2.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             5rbi2ugropzeamy77lezxxp467nblfso/lib/libanasazitpetra.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libMode
             Laplace.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp4
             67nblfso/lib/libanasaziepetra.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5r
             bi2ugropzeamy77lezxxp467nblfso/lib/libanasazi.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libmapvarlib.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/l
             ib/libsuplib_cpp.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy
             77lezxxp467nblfso/lib/libsuplib_c.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libsuplib.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libsupes.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/li
             b/libaprepro_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy
             77lezxxp467nblfso/lib/libchaco.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5
             rbi2ugropzeamy77lezxxp467nblfso/lib/libio_info_lib.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libIonit.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/
             lib/libIotr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lez
             xxp467nblfso/lib/libIohb.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ug
             ropzeamy77lezxxp467nblfso/lib/libIogs.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libIotm.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libIogn.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/l
             ib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezx
             xp467nblfso/lib/libIonull.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2u
             gropzeamy77lezxxp467nblfso/lib/libIocgns.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libIopg.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libIoex
             nl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nbl
             fso/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy7
             7lezxxp467nblfso/lib/libIoss.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yg3dmrll
             kxu7i2ndqtguuvycbfh6dkoa/lib/libcgns.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             5rbi2ugropzeamy77lezxxp467nblfso/lib/libnemesis.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libexoIIv2for
             32.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nbl
             fso/lib/libexodus_for.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugrop
             zeamy77lezxxp467nblfso/lib/libexodus.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.
             9.2-73auak2mspjtq2xrmxaxvrconlzvk3il/lib/libnetcdf.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pa
             rallel-netcdf-1.12.3-clqlxsez6bjqxbpj6zu2mzro4nkwwtq3/lib/libpnetc
             df.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/l
             ib/libamesos2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77l
             ezxxp467nblfso/lib/libtacho.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi
             2ugropzeamy77lezxxp467nblfso/lib/libbelosxpetra.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libbelostpetr
             a.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblf
             so/lib/libbelosepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugrop
             zeamy77lezxxp467nblfso/lib/libbelos.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libml.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libifpack.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib
             /libzoltan2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lez
             xxp467nblfso/lib/libpamgen_extras.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libpamgen.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libamesos.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/l
             ib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropze
             amy77lezxxp467nblfso/lib/libgaleri-epetra.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libaztecoo.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/lib
             xpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezx
             xp467nblfso/lib/libxpetra.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2u
             gropzeamy77lezxxp467nblfso/lib/libtrilinosss.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libtpetraext.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/li
             b/libtpetrainout.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy
             77lezxxp467nblfso/lib/libtpetra.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             5rbi2ugropzeamy77lezxxp467nblfso/lib/libtpetraclassic.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libkokk
             ostsqr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp46
             7nblfso/lib/libepetraext.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ug
             ropzeamy77lezxxp467nblfso/lib/libtriutils.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libshards.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libz
             oltan.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/parmetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yng
             ort42/lib/libparmetis.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehv
             zz5a3ecqslc2e/lib/libmetis.so -lm /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oie
             kalp5a4hdwh4ornzlnmx6/lib/libz.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2u
             gropzeamy77lezxxp467nblfso/lib/libepetra.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libminitensor.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/l
             ibsacado.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp
             467nblfso/lib/libkokkoskernels.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmi
             wtqm6hdauimehvzz5a3ecqslc2e/lib/libmetis.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libteuchoskokkoscomm.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib
             /libteuchoskokkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugr
             opzeamy77lezxxp467nblfso/lib/libteuchosremainder.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libteuchosnu
             merics.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6
             u2d7zan/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsr
             tc4ztiucjem6u2d7zan/lib/libopenblas.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5
             rbi2ugropzeamy77lezxxp467nblfso/lib/libteuchoscomm.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libteuchos
             parameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77l
             ezxxp467nblfso/lib/libteuchosparser.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libteuchoscore.so.15.0 /p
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
             /gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/l
             ibkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77le
             zxxp467nblfso/lib/libkokkosalgorithms.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libkokkoscontainers.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/li
             b/libkokkoscore.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-p3dftmanjdgtag7vmg4d
             kll4y4bsnk35/lib/libhwloc.so /usr/lib/x86_64-linux-gnu/libdl.a
     1246    [ 93%] Building CXX object unit_tests/CMakeFiles/HelmholtzFilterUn
             itTests.dir/PlatoUnitTestMain.cpp.o

     ...

     1285    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmp
             i-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd/bin/mpic++ -DBOOST_NO_AUT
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
             gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/in
             clude -I/projects/NT_Morph/analyze/src -I/projects/NT_Morph/analyz
             e/unit_tests/BamG -I/projects/NT_Morph/analyze/build/src -isystem 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/hdf5-1.12.2-jfbytmu7xhw7knn5boxt7fjshmmwlej7/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5e
             bz76i/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduu
             g24xcqvwb42/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrc
             nuwduug24xcqvwb42/include/details -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-p
             3dftmanjdgtag7vmg4dkll4y4bsnk35/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openbla
             s-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/parmetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yngort42/include -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/netcdf-c-4.9.2-73auak2mspjtq2xrmxaxvrconlzv
             k3il/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-clqlxsez6bj
             qxbpj6zu2mzro4nkwwtq3/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yg3dmr
             llkxu7i2ndqtguuvycbfh6dkoa/include -march=skylake-avx512 -mtune=sk
             ylake-avx512    -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=skyla
             ke-avx512 -MD -MT unit_tests/CMakeFiles/AnalyzeAppIntxTests.dir/An
             alyzeAppIntxTests.cpp.o -MF CMakeFiles/AnalyzeAppIntxTests.dir/Ana
             lyzeAppIntxTests.cpp.o.d -o CMakeFiles/AnalyzeAppIntxTests.dir/Ana
             lyzeAppIntxTests.cpp.o -c /projects/NT_Morph/analyze/unit_tests/An
             alyzeAppIntxTests.cpp
     1286    [ 95%] Building CXX object CMakeFiles/analyze_MPMD.dir/src/Analyze
             _MPMD.cpp.o
     1287    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd/bin/mpic+
             + -DBOOST_NO_AUTO_PTR=1 -DH5_BUILT_AS_DYNAMIC_LIB -DKOKKOS_DEPENDE
             NCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_ELLIPTIC -DP
             LATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DPLA
             TO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -DPLATO_PARABOL
             IC -DPLATO_TACHO -DPLATO_TPETRA -DPlatoPython_EXPORTS -D_FILE_OFFS
             ET_BITS=64 -D_GNU_SOURCE -D_LARGEFILE64_SOURCE -D_LARGEFILE_SOURCE
              -D_POSIX_C_SOURCE=200809L -I/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj
             2mcq4wrwqqrwkxhw/include -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42cgrwknp
             vtabkybr4g3oudupw/include/python3.11 -I/projects/NT_Morph/analyze/
             src -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cph
             pv/include -I/projects/NT_Morph/analyze/build/src -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hdf5-1.12.2-jfbytmu7xhw7knn5boxt7fjshmmwlej7/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqv
             wb42/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug
             24xcqvwb42/include/details -isystem /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-p3dftman
             jdgtag7vmg4dkll4y4bsnk35/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.2
             7-2k7ojssh27fsrtc4ztiucjem6u2d7zan/include -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meti
             s-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include -isystem /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/parmetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yngort42/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/netcdf-c-4.9.2-73auak2mspjtq2xrmxaxvrconlzvk3il/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-clqlxsez6bjqxbpj6z
             u2mzro4nkwwtq3/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yg3dmrllkxu7i
             2ndqtguuvycbfh6dkoa/include -march=skylake-avx512 -mtune=skylake-a
             vx512    -O2 -g -DNDEBUG -fPIC -lmpi -march=skylake-avx512 -mtune=
             skylake-avx512 -MD -MT CMakeFiles/PlatoPython.dir/src/PlatoPythonM
             odule.cpp.o -MF CMakeFiles/PlatoPython.dir/src/PlatoPythonModule.c
             pp.o.d -o CMakeFiles/PlatoPython.dir/src/PlatoPythonModule.cpp.o -
             c /projects/NT_Morph/analyze/src/PlatoPythonModule.cpp
     1288    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd/bin/mpic+
             + -DBOOST_NO_AUTO_PTR=1 -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SER
             IALIZATION_NO_LIB -DH5_BUILT_AS_DYNAMIC_LIB -DKOKKOS_DEPENDENCE -D
             PLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_ELLIPTIC -DPLATO_E
             PETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DPLATO_MEC
             HANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -DPLATO_PARABOLIC -DP
             LATO_TACHO -DPLATO_TPETRA -D_FILE_OFFSET_BITS=64 -D_GNU_SOURCE -D_
             LARGEFILE64_SOURCE -D_LARGEFILE_SOURCE -D_POSIX_C_SOURCE=200809L -
             I/projects/NT_Morph/analyze/src -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5g
             v3q6hnz3wsoeu4wmj3out24o2cphpv/include -I/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m6
             4xtaeyxczaaj2mcq4wrwqqrwkxhw/include -I/projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-oo2
             tcq42cgrwknpvtabkybr4g3oudupw/include/python3.11 -I/projects/NT_Mo
             rph/analyze/build/src -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugro
             pzeamy77lezxxp467nblfso/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-jfb
             ytmu7xhw7knn5boxt7fjshmmwlej7/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
             5.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ar
             borx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include/details -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/hwloc-2.9.3-p3dftmanjdgtag7vmg4dkll4y4bsnk35/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u
             2d7zan/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvz
             z5a3ecqslc2e/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-qulxm4hd6yr
             pd5bocrffz6d2yngort42/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6
             n6oiekalp5a4hdwh4ornzlnmx6/include -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9
             .2-73auak2mspjtq2xrmxaxvrconlzvk3il/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/par
             allel-netcdf-1.12.3-clqlxsez6bjqxbpj6zu2mzro4nkwwtq3/include -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/cgns-4.4.0-yg3dmrllkxu7i2ndqtguuvycbfh6dkoa/include 
             -march=skylake-avx512 -mtune=skylake-avx512    -O2 -g -DNDEBUG -ma
             rch=skylake-avx512 -mtune=skylake-avx512 -MD -MT CMakeFiles/analyz
             e_MPMD.dir/src/Analyze_MPMD.cpp.o -MF CMakeFiles/analyze_MPMD.dir/
             src/Analyze_MPMD.cpp.o.d -o CMakeFiles/analyze_MPMD.dir/src/Analyz
             e_MPMD.cpp.o -c /projects/NT_Morph/analyze/src/Analyze_MPMD.cpp
     1289    [ 95%] Building CXX object unit_tests/CMakeFiles/AnalyzeAppIntxTes
             ts.dir/PlatoUnitTestMain.cpp.o
     1290    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmp
             i-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd/bin/mpic++ -DBOOST_NO_AUT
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
             gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/in
             clude -I/projects/NT_Morph/analyze/src -I/projects/NT_Morph/analyz
             e/unit_tests/BamG -I/projects/NT_Morph/analyze/build/src -isystem 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/hdf5-1.12.2-jfbytmu7xhw7knn5boxt7fjshmmwlej7/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5e
             bz76i/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduu
             g24xcqvwb42/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrc
             nuwduug24xcqvwb42/include/details -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-p
             3dftmanjdgtag7vmg4dkll4y4bsnk35/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openbla
             s-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/parmetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yngort42/include -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/netcdf-c-4.9.2-73auak2mspjtq2xrmxaxvrconlzv
             k3il/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-clqlxsez6bj
             qxbpj6zu2mzro4nkwwtq3/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yg3dmr
             llkxu7i2ndqtguuvycbfh6dkoa/include -march=skylake-avx512 -mtune=sk
             ylake-avx512    -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=skyla
             ke-avx512 -MD -MT unit_tests/CMakeFiles/AnalyzeAppIntxTests.dir/Pl
             atoUnitTestMain.cpp.o -MF CMakeFiles/AnalyzeAppIntxTests.dir/Plato
             UnitTestMain.cpp.o.d -o CMakeFiles/AnalyzeAppIntxTests.dir/PlatoUn
             itTestMain.cpp.o -c /projects/NT_Morph/analyze/unit_tests/PlatoUni
             tTestMain.cpp
  >> 1291    make[2]: *** [unit_tests/CMakeFiles/MeshMapUnitTests.dir/build.mak
             e:79: unit_tests/CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTests
             .cpp.o] Error 1
     1292    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 1293    make[1]: *** [CMakeFiles/Makefile2:2078: unit_tests/CMakeFiles/Mes
             hMapUnitTests.dir/all] Error 2
     1294    make[1]: *** Waiting for unfinished jobs....
     1295    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1296    [ 95%] Built target AugLagStressCriterionUnitTests
     1297    [ 96%] Linking CXX executable EngineMeshIntxTests
     1298    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
             3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link_sc
             ript CMakeFiles/EngineMeshIntxTests.dir/link.txt --verbose=1
     1299    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-skkgiemyebd7d4qtf6uussrwt4edtzdd/bin/mpic+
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
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77
             lezxxp467nblfso/lib:/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yg3dmrllkxu7i2ndqtguuvycb
             fh6dkoa/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/netcdf-c-4.9.2-73auak2mspjtq2xrmxaxvrconlzvk
             3il/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/parallel-netcdf-1.12.3-clqlxsez6bjqxbpj6zu2mzro4
             nkwwtq3/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/parmetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yngor
             t42/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib
             :/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib:/projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib:/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-
             2.9.3-p3dftmanjdgtag7vmg4dkll4y4bsnk35/lib /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-d
             evelop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPlatoDataLayer.a /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/l
             ibPlatoInterface.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4w
             mj3out24o2cphpv/lib/libPlatoParser.a /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop
             -5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPlatoExceptions.a /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPla
             toConsole.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out2
             4o2cphpv/lib/libPlatoGeometryESP.a -locsm -legads -locsm util/libA
             nalyze_UnitTestUtils.so ../src/libanalyze.so BamG/libBamGlib.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/l
             ibPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4w
             mj3out24o2cphpv/lib/libPlatoInterface.a /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-deve
             lop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPlatoParser.a /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPlat
             oExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/platoengine-develop-5gv3q6hnz3wsoeu4wmj3ou
             t24o2cphpv/lib/libPlatoConsole.a /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5gv
             3q6hnz3wsoeu4wmj3out24o2cphpv/lib/libPlatoGeometryESP.a -locsm -le
             gads -locsm -legads /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lez
             xxp467nblfso/lib/libmuelu-adapters.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libmuelu.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libpercept.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/
             lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy
             77lezxxp467nblfso/lib/libstk_balance_lib.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_tools_lib.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/li
             b/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi
             2ugropzeamy77lezxxp467nblfso/lib/libstk_io_util.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_io.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/li
             b/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzea
             my77lezxxp467nblfso/lib/libstk_transfer.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_search.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/li
             bstk_topology.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77l
             ezxxp467nblfso/lib/libstk_expreval.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_math.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_co
             upling.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp46
             7nblfso/lib/libstk_util_command_line.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_util_diag.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/li
             bstk_util_registry.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzea
             my77lezxxp467nblfso/lib/libstk_util_env.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libstk_util_parallel.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso
             /lib/libstk_util_util.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugrop
             zeamy77lezxxp467nblfso/lib/libintrepid2.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libintrepid.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libi
             fpack2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp46
             7nblfso/lib/libanasazitpetra.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rb
             i2ugropzeamy77lezxxp467nblfso/lib/libModeLaplace.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libanasaziep
             etra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467n
             blfso/lib/libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropz
             eamy77lezxxp467nblfso/lib/libmapvarlib.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libsuplib_cpp.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/lib
             suplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp
             467nblfso/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugr
             opzeamy77lezxxp467nblfso/lib/libsupes.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libaprepro_lib.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/lib
             chaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467
             nblfso/lib/libio_info_lib.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2u
             gropzeamy77lezxxp467nblfso/lib/libIonit.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libIotr.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libIohb.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso
             /lib/libIogs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77le
             zxxp467nblfso/lib/libIotm.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2u
             gropzeamy77lezxxp467nblfso/lib/libIogn.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libIovs.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libIonull
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfs
             o/lib/libIocgns.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy7
             7lezxxp467nblfso/lib/libIopg.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rb
             i2ugropzeamy77lezxxp467nblfso/lib/libIoexnl.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libIoex.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libI
             oss.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/cgns-4.4.0-yg3dmrllkxu7i2ndqtguuvycbfh6dkoa/
             lib/libcgns.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp46
             7nblfso/lib/libnemesis.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugro
             pzeamy77lezxxp467nblfso/lib/libexoIIv2for32.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libexodus_for.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/li
             b/libexodus.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-73auak2mspjtq2xrmxaxv
             rconlzvk3il/lib/libnetcdf.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-clql
             xsez6bjqxbpj6zu2mzro4nkwwtq3/lib/libpnetcdf.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libamesos2.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libtac
             ho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nbl
             fso/lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugro
             pzeamy77lezxxp467nblfso/lib/libbelostpetra.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libbelosepetra.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/li
             b/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezx
             xp467nblfso/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugrop
             zeamy77lezxxp467nblfso/lib/libifpack.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libzoltan2.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libpamge
             n_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp
             467nblfso/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugr
             opzeamy77lezxxp467nblfso/lib/libamesos.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libgaleri-xpetra.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/
             libgaleri-epetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy
             77lezxxp467nblfso/lib/libaztecoo.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -5rbi2ugropzeamy77lezxxp467nblfso/lib/libxpetra-sup.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libxpetra
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfs
             o/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropze
             amy77lezxxp467nblfso/lib/libtpetraext.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libtpetrainout.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/lib
             tpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp46
             7nblfso/lib/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rb
             i2ugropzeamy77lezxxp467nblfso/lib/libkokkostsqr.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libepetraext.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso
             /lib/libtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy
             77lezxxp467nblfso/lib/libshards.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             5rbi2ugropzeamy77lezxxp467nblfso/lib/libzoltan.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/p
             armetis-4.0.3-qulxm4hd6yrpd5bocrffz6d2yngort42/lib/libparmetis.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/libmeti
             s.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib
             /libz.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfs
             o/lib/libepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy7
             7lezxxp467nblfso/lib/libminitensor.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libsacado.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libkokkoske
             rnels.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc
             2e/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezx
             xp467nblfso/lib/libteuchoskokkoscomm.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libteuchoskokkoscompat.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/
             lib/libteuchosremainder.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugr
             opzeamy77lezxxp467nblfso/lib/libteuchosnumerics.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib/libopenblas.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib/l
             ibopenblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467
             nblfso/lib/libteuchoscomm.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2u
             gropzeamy77lezxxp467nblfso/lib/libteuchosparameterlist.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libteu
             chosparser.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezx
             xp467nblfso/lib/libteuchoscore.so.15.0 /projects/NT_Morph/spack/op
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
             .0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libkokkossimd.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libkokk
             osalgorithms.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5rbi2ugropzeamy77le
             zxxp467nblfso/lib/libkokkoscontainers.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-5rbi2ugropzeamy77lezxxp467nblfso/lib/libkokkoscore.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/hwloc-2.9.3-p3dftmanjdgtag7vmg4dkll4y4bsnk35/lib/libhwloc
             .so /usr/lib/x86_64-linux-gnu/libdl.a

     ...

     1335    [ 99%] Built target AnalyzeAppIntxTests
     1336    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1337    [ 99%] Built target PlatoPython
     1338    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1339    [ 99%] Built target ThermoelastostaticTotalLagrangianUnitTests
     1340    make[1]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 1341    make: *** [Makefile:149: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoanalyze-develop-52syymokarbaypviothcvy3s63orltcj/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-tg5l7ild74fve5e5isz4of5zqmai4jux since platoanalyze-develop-52syymokarbaypviothcvy3s63orltcj failed
==> Error: morphormtests-main-tg5l7ild74fve5e5isz4of5zqmai4jux: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.18 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.11 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.64 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.64 sec*proc (1 test)
small    =   1.39 sec*proc (4 tests)

Total Test time (real) =  15.04 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized 1 spec:
 -   dwnl6w5  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   csdugob      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   klcp3oh          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  e3e4gbv              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wojnvlp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  f22w4z5                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  embn4xh              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   a7wky4u              ^hwloc@2.9.3%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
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
 -   xp2xr4p              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7joqty5          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  73zbmxx      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xpmpcon      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   vrtev7y          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  3vr2h6g          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  lmklavm          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   5lgaexg          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   ci3b5sf              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   bkvficy              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   jwv5n7t              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  oqjmiwt              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   rgk4yde              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  5xwbn57                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  qxn5zdc                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ybsaybk                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2k7ojss              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   qcfdmyh              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   icfbqnl              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  kbxbk6n              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   b3v6zbx      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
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
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-l2x7iju3h5ycww6zyc4ucqgk7glrh3hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-f36xdykbjbfgi2ixlxtqop4ertl45xko
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk
==> Installing cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv [54/79]
==> No binary for cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv
  Stage: 52.88s.  Install: 1m 42.17s.  Post-install: 7.53s.  Total: 2m 42.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw
==> Installing kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn [57/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn
  Stage: 2.01s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn
==> Installing hwloc-2.9.3-a7wky4udk7l4ryu2mkkalicy6a43am6t [58/79]
==> No binary for hwloc-2.9.3-a7wky4udk7l4ryu2mkkalicy6a43am6t found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/59/5985db3a30bbe51234c2cd26ebe4ae9b4c3352ab788b1a464c40c0483bf4de59.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-a7wky4udk7l4ryu2mkkalicy6a43am6t
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 24.41s.  Build: 6.15s.  Install: 1.44s.  Post-install: 0.12s.  Total: 32.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-a7wky4udk7l4ryu2mkkalicy6a43am6t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
==> Installing pmix-5.0.1-xp2xr4p43yh3q22ubegi6r5qpjlpwseq [64/79]
==> No binary for pmix-5.0.1-xp2xr4p43yh3q22ubegi6r5qpjlpwseq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-xp2xr4p43yh3q22ubegi6r5qpjlpwseq
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 37.84s.  Build: 1m 4.48s.  Install: 6.50s.  Post-install: 0.11s.  Total: 1m 49.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-xp2xr4p43yh3q22ubegi6r5qpjlpwseq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-t56ve2n6ax777atul5q4iljqg2o7o4gv
==> Installing openmpi-5.0.3-klcp3ohxgzovtsrm2nul2rsxwqlems7h [67/79]
==> No binary for openmpi-5.0.3-klcp3ohxgzovtsrm2nul2rsxwqlems7h found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-klcp3ohxgzovtsrm2nul2rsxwqlems7h
  Stage: 4.14s.  Autoreconf: 0.00s.  Configure: 2m 27.05s.  Build: 2m 22.14s.  Install: 25.24s.  Post-install: 0.50s.  Total: 5m 19.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-klcp3ohxgzovtsrm2nul2rsxwqlems7h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-wxublckbznglkcramj2c2qkzhrpz545l
==> Installing amgx-2.3.0-vrtev7yfpegrakfm6afvxalws4tvdd5l [69/79]
==> No binary for amgx-2.3.0-vrtev7yfpegrakfm6afvxalws4tvdd5l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-vrtev7yfpegrakfm6afvxalws4tvdd5l
  Stage: 0.98s.  Cmake: 4.66s.  Build: 5m 21.79s.  Install: 3.91s.  Post-install: 4.46s.  Total: 5m 35.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-vrtev7yfpegrakfm6afvxalws4tvdd5l
==> Installing parallel-netcdf-1.12.3-qcfdmyh7xrmls4w4exxq23jhwevnxmo5 [70/79]
==> No binary for parallel-netcdf-1.12.3-qcfdmyh7xrmls4w4exxq23jhwevnxmo5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-qcfdmyh7xrmls4w4exxq23jhwevnxmo5
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 31.26s.  Build: 34.98s.  Install: 1.57s.  Post-install: 0.07s.  Total: 1m 8.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qcfdmyh7xrmls4w4exxq23jhwevnxmo5
==> Installing hdf5-1.12.2-csdugobeouja7mhf6bkvg52jltux4uxk [71/79]
==> No binary for hdf5-1.12.2-csdugobeouja7mhf6bkvg52jltux4uxk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-csdugobeouja7mhf6bkvg52jltux4uxk
  Stage: 0.31s.  Cmake: 29.20s.  Build: 24.69s.  Install: 0.84s.  Post-install: 0.39s.  Total: 55.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-csdugobeouja7mhf6bkvg52jltux4uxk
==> Installing parmetis-4.0.3-icfbqnldcjude2zyairiceltbiwv54nv [72/79]
==> No binary for parmetis-4.0.3-icfbqnldcjude2zyairiceltbiwv54nv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-icfbqnldcjude2zyairiceltbiwv54nv
  Stage: 0.12s.  Cmake: 0.76s.  Build: 1.47s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-icfbqnldcjude2zyairiceltbiwv54nv
==> Installing netcdf-c-4.9.2-rgk4yde6kj3vo3qjjel6qkltlhfrix64 [73/79]
==> No binary for netcdf-c-4.9.2-rgk4yde6kj3vo3qjjel6qkltlhfrix64 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-rgk4yde6kj3vo3qjjel6qkltlhfrix64
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 29.68s.  Build: 15.06s.  Install: 2.00s.  Post-install: 0.06s.  Total: 47.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rgk4yde6kj3vo3qjjel6qkltlhfrix64
==> Installing matio-1.5.26-jwv5n7tgnxavhu2sufeuic5usbi5nbzk [74/79]
==> No binary for matio-1.5.26-jwv5n7tgnxavhu2sufeuic5usbi5nbzk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-jwv5n7tgnxavhu2sufeuic5usbi5nbzk
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 10.56s.  Build: 15.22s.  Install: 0.35s.  Post-install: 0.05s.  Total: 26.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-jwv5n7tgnxavhu2sufeuic5usbi5nbzk
==> Installing cgns-4.4.0-ci3b5sfktbw6orsdyz3ozoznywxjh4xg [75/79]
==> No binary for cgns-4.4.0-ci3b5sfktbw6orsdyz3ozoznywxjh4xg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-ci3b5sfktbw6orsdyz3ozoznywxjh4xg
  Stage: 0.07s.  Cmake: 2.53s.  Build: 26.47s.  Install: 0.32s.  Post-install: 0.05s.  Total: 29.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ci3b5sfktbw6orsdyz3ozoznywxjh4xg
==> Installing trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd [76/79]
==> No binary for trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd
  Stage: 2.74s.  Cmake: 44.12s.  Build: 31m 58.03s.  Install: 6.49s.  Post-install: 4.43s.  Total: 32m 56.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd
==> Installing platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu [77/79]
==> No binary for platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu
  Stage: 0.00s.  Cmake: 10.32s.  Build: 4m 50.42s.  Install: 1.27s.  Post-install: 1.11s.  Total: 5m 3.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu
==> Installing platoanalyze-develop-xpmpcontkglbnzms4f43puwrrrcj3wsp [78/79]
==> No binary for platoanalyze-develop-xpmpcontkglbnzms4f43puwrrrcj3wsp found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

93 errors found in build log:
     31720    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/open
              mpi-5.0.3-klcp3ohxgzovtsrm2nul2rsxwqlems7h/bin/mpic++ -DBOOST_NO_
              AUTO_PTR=1 -DHAVE_AMGX -DKOKKOS_DEPENDENCE -DPLATOANALYZE_USE_EXP
              LICIT_INSTANTIATION -DPLATO_ELLIPTIC -DPLATO_EPETRA -DPLATO_ESP -
              DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DPLATO_MECHANICAL -DPLATO_ME
              SHMAP -DPLATO_MICROMORPHIC -DPLATO_PARABOLIC -DPLATO_TACHO -DPLAT
              O_TPETRA -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
              /include -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oud
              upw/include/python3.11 -I/projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-b3v6zbxfa
              w2ehkwgov6y3x4pkc6esmvu/include -I/projects/NT_Morph/analyze/src 
              -I/projects/NT_Morph/analyze/unit_tests/BamG -I/projects/NT_Morph
              /analyze/build/src -I/projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-vrtev7yfpegrakfm6afvxa
              lws4tvdd5l/include -isystem /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6j
              dnca3pppj2gu3vlsh277qd/include -isystem /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3v
              r2h6g3djulwrcnuwduug24xcqvwb42/include -isystem /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx
              -v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include/details -isystem /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/targets/x8
              6_64-linux/include -isystem /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-a7wky4udk7l4ry
              u2mkkalicy6a43am6t/include -isystem /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3
              brfhqywiosz6rzyh6dtp5ebz76i/include -isystem /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-
              0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/include -isystem /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include -isystem 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/parmetis-4.0.3-icfbqnldcjude2zyairiceltbiwv54nv/includ
              e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
              /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rgk4yde6kj3vo3qjjel6q
              kltlhfrix64/include -isystem /projects/NT_Morph/spack/opt/spack/l
              inux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qc
              fdmyh7xrmls4w4exxq23jhwevnxmo5/include -isystem /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4
              .4.0-ci3b5sfktbw6orsdyz3ozoznywxjh4xg/include -march=skylake-avx5
              12 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures-
              this -arch=sm_86    -Xcudafe --diag_suppress=esa_on_defaulted_fun
              ction_ignored -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=skylak
              e-avx512 -extended-lambda -Wext-lambda-captures-this -arch=sm_86 
              -MD -MT unit_tests/CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTe
              sts.cpp.o -MF CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTests.c
              pp.o.d -o CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTests.cpp.o
               -c /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp
     31721    [ 92%] Linking CXX executable VolumeAverageCriterionUnitTests
     31722    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmak
              e-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link
              _script CMakeFiles/VolumeAverageCriterionUnitTests.dir/link.txt -
              -verbose=1
     31723    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/openmpi-5.0.3-klcp3ohxgzovtsrm2nul2rsxwqlems7h/bin/mpi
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
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-vrtev7yfpegrakf
              m6afvxalws4tvdd5l/lib:/projects/NT_Morph/analyze/build/unit_tests
              /BamG:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd
              /lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
              lake/gcc-11.4.0/cgns-4.4.0-ci3b5sfktbw6orsdyz3ozoznywxjh4xg/lib:/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/netcdf-c-4.9.2-rgk4yde6kj3vo3qjjel6qkltlhfrix64/lib:/pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/parallel-netcdf-1.12.3-qcfdmyh7xrmls4w4exxq23jhwevnxmo5/l
              ib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/lib64:
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/parmetis-4.0.3-icfbqnldcjude2zyairiceltbiwv54nv/lib:/p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib:/projec
              ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
              4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib:/projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/op
              enblas-0.3.27-2k7ojssh27fsrtc4ztiucjem6u2d7zan/lib:/projects/NT_M
              orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
              st-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib:/projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2
              .9.3-a7wky4udk7l4ryu2mkkalicy6a43am6t/lib::::::::::::::::::::::::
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
              -11.4.0/platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu/lib/
              libPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/platoengine-develop-b3v6zbxfaw2ehk
              wgov6y3x4pkc6esmvu/lib/libPlatoInterface.a /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine
              -develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu/lib/libPlatoParser.a /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu/lib
              /libPlatoExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-b3v6zbxfaw2e
              hkwgov6y3x4pkc6esmvu/lib/libPlatoConsole.a /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine
              -develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu/lib/libPlatoGeometryESP
              .a -locsm -legads -locsm util/libAnalyze_UnitTestUtils.so ../src/
              libanalyze.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/amgx-2.3.0-vrtev7yfpegrakfm6afvxalws4tvd
              d5l/lib/libamgxsh.so BamG/libBamGlib.so /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-de
              velop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu/lib/libPlatoDataLayer.a /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu/lib
              /libPlatoInterface.a /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-b3v6zbxfaw2eh
              kwgov6y3x4pkc6esmvu/lib/libPlatoParser.a /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-d
              evelop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu/lib/libPlatoExceptions.a 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu/l
              ib/libPlatoConsole.a /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-b3v6zbxfaw2eh
              kwgov6y3x4pkc6esmvu/lib/libPlatoGeometryESP.a -locsm -legads -loc
              sm -legads /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh
              277qd/lib/libmuelu-adapters.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5l
              gaexgb6jdnca3pppj2gu3vlsh277qd/lib/libmuelu.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
              ilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libpercept.so.
              15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
              lake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/
              lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnc
              a3pppj2gu3vlsh277qd/lib/libstk_balance_lib.so.15.0 /projects/NT_M
              orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
              linos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libstk_tools_li
              b.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh2
              77qd/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
              .0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libstk_io_util.so.15.0 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/l
              ibstk_io.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2g
              u3vlsh277qd/lib/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
              .0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libstk_transfer.so.15.0 /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/li
              bstk_search.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3ppp
              j2gu3vlsh277qd/lib/libstk_topology.so.15.0 /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
              .0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libstk_expreval.so.15.0
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/
              libstk_math.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3ppp
              j2gu3vlsh277qd/lib/libstk_coupling.so.15.0 /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
              .0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libstk_util_command_lin
              e.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh2
              77qd/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/sp
              ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lga
              exgb6jdnca3pppj2gu3vlsh277qd/lib/libstk_util_registry.so.15.0 /pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libs
              tk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3ppp
              j2gu3vlsh277qd/lib/libstk_util_parallel.so.15.0 /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
              os-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libstk_util_util.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277q
              d/lib/libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
              ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jd
              nca3pppj2gu3vlsh277qd/lib/libintrepid.so.15.0 /projects/NT_Morph/
              spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
              -15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libifpack2.so.15.0 /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/li
              banasazitpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3
              pppj2gu3vlsh277qd/lib/libModeLaplace.so.15.0 /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
              15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libanasaziepetra.so.1
              5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/l
              ib/libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3p
              ppj2gu3vlsh277qd/lib/libmapvarlib.so.15.0 /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
              0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libsuplib_cpp.so.15.0 /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/lib
              suplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2g
              u3vlsh277qd/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/sp
              ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lga
              exgb6jdnca3pppj2gu3vlsh277qd/lib/libsupes.so.15.0 /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
              inos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libaprepro_lib.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277q
              d/lib/libchaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3
              pppj2gu3vlsh277qd/lib/libio_info_lib.so.15.0 /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
              15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libIonit.so.15.0 /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libIo
              tr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh
              277qd/lib/libIohb.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdn
              ca3pppj2gu3vlsh277qd/lib/libIogs.so.15.0 /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
              .0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libIotm.so.15.0 /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libIogn.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd
              /lib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pp
              pj2gu3vlsh277qd/lib/libIonull.so.15.0 /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
              5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libIocgns.so.15.0 /projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libIopg.so.
              15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
              lake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/
              lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3p
              ppj2gu3vlsh277qd/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt
              /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5
              lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libIoss.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cg
              ns-4.4.0-ci3b5sfktbw6orsdyz3ozoznywxjh4xg/lib/libcgns.so /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libnemesi
              s.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh2
              77qd/lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgae
              xgb6jdnca3pppj2gu3vlsh277qd/lib/libexodus_for.so.15.0 /projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libexodus.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/netcdf-c-4.9.2-rgk4yde6kj3vo3qjjel6qkltlhfrix64/
              lib/libnetcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qcfdmyh7xrmls4
              w4exxq23jhwevnxmo5/lib/libpnetcdf.so /projects/NT_Morph/spack/opt
              /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5
              lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libamesos2.so.15.0 /projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libtacho.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd
              /lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6j
              dnca3pppj2gu3vlsh277qd/lib/libbelostpetra.so.15.0 /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
              inos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libbelosepetra.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277q
              d/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3
              pppj2gu3vlsh277qd/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5l
              gaexgb6jdnca3pppj2gu3vlsh277qd/lib/libifpack.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
              rilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libzoltan2.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd
              /lib/libpamgen_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb
              6jdnca3pppj2gu3vlsh277qd/lib/libpamgen.so.15.0 /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
              s-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libamesos.so.15.0 /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/li
              bgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3
              pppj2gu3vlsh277qd/lib/libgaleri-epetra.so.15.0 /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
              s-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libaztecoo.so.15.0 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/l
              ibxpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pp
              pj2gu3vlsh277qd/lib/libxpetra.so.15.0 /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
              5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libtrilinosss.so.15.0 /proje
              cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
              .4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libtpet
              raext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3v
              lsh277qd/lib/libtpetrainout.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5l
              gaexgb6jdnca3pppj2gu3vlsh277qd/lib/libtpetra.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
              rilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libtpetraclas
              sic.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vls
              h277qd/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlc
              m4msq4xx3gyxp3vxhqjqnmv/lib64/libcusolver.so /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
              15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libepetraext.so.15.0 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/l
              ibtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj
              2gu3vlsh277qd/lib/libshards.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5l
              gaexgb6jdnca3pppj2gu3vlsh277qd/lib/libzoltan.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/p
              armetis-4.0.3-icfbqnldcjude2zyairiceltbiwv54nv/lib/libparmetis.so
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/libm
              etis.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx
              6/lib/libz.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3v
              lsh277qd/lib/libepetra.so.15.0 /projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexg
              b6jdnca3pppj2gu3vlsh277qd/lib/libminitensor.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
              ilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libsacado.so.1
              5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/l
              ib/libkokkoskernels.so.15.0 /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdau
              imehvzz5a3ecqslc2e/lib/libmetis.so /projects/NT_Morph/spack/opt/s
              pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lg
              aexgb6jdnca3pppj2gu3vlsh277qd/lib/libteuchoskokkoscomm.so.15.0 /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/lib
              teuchoskokkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6j
              dnca3pppj2gu3vlsh277qd/lib/libteuchosremainder.so.15.0 /projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libteuchosn
              umerics.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
              .04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4ztiucj
              em6u2d7zan/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh
              27fsrtc4ztiucjem6u2d7zan/lib/libopenblas.so /projects/NT_Morph/sp
              ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
              5.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libteuchoscomm.so.15.0
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/
              libteuchosparameterlist.so.15.0 /projects/NT_Morph/spack/opt/spac
              k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaex
              gb6jdnca3pppj2gu3vlsh277qd/lib/libteuchosparser.so.15.0 /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libteuchos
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
              adelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277
              qd/lib/libkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/l
              inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6
              jdnca3pppj2gu3vlsh277qd/lib/libkokkosalgorithms.so.15.0 /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/lib/libkokkosc
              ontainers.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2
              gu3vlsh277qd/lib/libkokkoscore.so.15.0 /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-a7w
              ky4udk7l4ryu2mkkalicy6a43am6t/lib/libhwloc.so /projects/NT_Morph/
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
     31724    [ 92%] Building CXX object unit_tests/CMakeFiles/EngineMeshIntxTe
              sts.dir/PlatoUnitTestMain.cpp.o
     31725    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/open
              mpi-5.0.3-klcp3ohxgzovtsrm2nul2rsxwqlems7h/bin/mpic++ -DHAVE_AMGX
               -DKOKKOS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -D
              PLATO_ELLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLA
              TO_HYPERBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMOR
              PHIC -DPLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -I/projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/include -I/projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw/include/python3.11
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmv
              u/include -I/projects/NT_Morph/analyze/src -I/projects/NT_Morph/a
              nalyze/unit_tests/BamG -I/projects/NT_Morph/analyze/build/src -I/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/amgx-2.3.0-vrtev7yfpegrakfm6afvxalws4tvdd5l/include -is
              ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd
              /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24
              xcqvwb42/include -isystem /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcn
              uwduug24xcqvwb42/include/details -isystem /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-
              g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/targets/x86_64-linux/include -is
              ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/hwloc-2.9.3-a7wky4udk7l4ryu2mkkalicy6a43am6t/inc
              lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5e
              bz76i/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc
              4ztiucjem6u2d7zan/include -isystem /projects/NT_Morph/spack/opt/s
              pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwt
              qm6hdauimehvzz5a3ecqslc2e/include -isystem /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.
              0.3-icfbqnldcjude2zyairiceltbiwv54nv/include -isystem /projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/include -isystem /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/netcdf-c-4.9.2-rgk4yde6kj3vo3qjjel6qkltlhfrix64/include -i
              system /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/parallel-netcdf-1.12.3-qcfdmyh7xrmls4w4exxq23jh
              wevnxmo5/include -isystem /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ci3b5sfktbw6orsdy
              z3ozoznywxjh4xg/include -march=skylake-avx512 -mtune=skylake-avx5
              12  -extended-lambda -Wext-lambda-captures-this -arch=sm_86    -X
              cudafe --diag_suppress=esa_on_defaulted_function_ignored -O2 -g -
              DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-lam
              bda -Wext-lambda-captures-this -arch=sm_86 -MD -MT unit_tests/CMa
              keFiles/EngineMeshIntxTests.dir/PlatoUnitTestMain.cpp.o -MF CMake
              Files/EngineMeshIntxTests.dir/PlatoUnitTestMain.cpp.o.d -o CMakeF
              iles/EngineMeshIntxTests.dir/PlatoUnitTestMain.cpp.o -c /projects
              /NT_Morph/analyze/unit_tests/PlatoUnitTestMain.cpp
  >> 31726    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(241):
               error: namespace "Plato" has no member "Hex8"
     31727    
  >> 31728    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(164): error
              : name followed by "::" must be a class or namespace name
     31729              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31730    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31731    
  >> 31732    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(164): error
              : name followed by "::" must be a class or namespace name
     31733              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31734    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31735    
  >> 31736    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(166): error
              : name followed by "::" must be a class or namespace name
     31737              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31738    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31739    
  >> 31740    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(188): error
              : name followed by "::" must be a class or namespace name
     31741              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31742    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31743    
  >> 31744    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(189): error
              : name followed by "::" must be a class or namespace name
     31745              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31746    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31747    
  >> 31748    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(190): error
              : name followed by "::" must be a class or namespace name
     31749              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31750    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31751    
  >> 31752    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(310): error
              : name followed by "::" must be a class or namespace name
     31753              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31754    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31755    
  >> 31756    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(311): error
              : name followed by "::" must be a class or namespace name
     31757              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31758    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31759    
  >> 31760    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(245):
               error: name followed by "::" must be a class or namespace name
     31761    
  >> 31762    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(254):
               error: name followed by "::" must be a class or namespace name
     31763    
  >> 31764    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(255):
               error: name followed by "::" must be a class or namespace name
     31765    
  >> 31766    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(258):
               error: name followed by "::" must be a class or namespace name
     31767    
  >> 31768    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(260):
               error: name followed by "::" must be a class or namespace name
     31769    
  >> 31770    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(260):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31771                argument types are: (<error-type>)
     31772                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31773    
  >> 31774    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(261):
               error: name followed by "::" must be a class or namespace name
     31775    
  >> 31776    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(263):
               error: name followed by "::" must be a class or namespace name
     31777    
  >> 31778    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(263):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31779                argument types are: (<error-type>)
     31780                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31781    
  >> 31782    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(264):
               error: name followed by "::" must be a class or namespace name
     31783    
  >> 31784    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(268):
               error: name followed by "::" must be a class or namespace name
     31785    
  >> 31786    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(268):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31787                argument types are: (<error-type>)
     31788                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31789    
  >> 31790    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(269):
               error: name followed by "::" must be a class or namespace name
     31791    
  >> 31792    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(271):
               error: name followed by "::" must be a class or namespace name
     31793    
  >> 31794    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(271):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31795                argument types are: (<error-type>)
     31796                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31797    
  >> 31798    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(277):
               error: name followed by "::" must be a class or namespace name
     31799    
  >> 31800    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(292):
               error: name followed by "::" must be a class or namespace name
     31801    
  >> 31802    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(330):
               error: namespace "Plato" has no member "Quad4"
     31803    
  >> 31804    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(334):
               error: name followed by "::" must be a class or namespace name
     31805    
  >> 31806    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(343):
               error: name followed by "::" must be a class or namespace name
     31807    
  >> 31808    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(344):
               error: name followed by "::" must be a class or namespace name
     31809    
  >> 31810    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(347):
               error: name followed by "::" must be a class or namespace name
     31811    
  >> 31812    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(349):
               error: name followed by "::" must be a class or namespace name
     31813    
  >> 31814    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(349):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31815                argument types are: (<error-type>)
     31816                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31817    
  >> 31818    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(350):
               error: name followed by "::" must be a class or namespace name
     31819    
  >> 31820    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(352):
               error: name followed by "::" must be a class or namespace name
     31821    
  >> 31822    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(352):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31823                argument types are: (<error-type>)
     31824                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31825    
  >> 31826    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(353):
               error: name followed by "::" must be a class or namespace name
     31827    
  >> 31828    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(357):
               error: name followed by "::" must be a class or namespace name
     31829    
  >> 31830    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(357):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31831                argument types are: (<error-type>)
     31832                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31833    
  >> 31834    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(358):
               error: name followed by "::" must be a class or namespace name
     31835    
  >> 31836    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(360):
               error: name followed by "::" must be a class or namespace name
     31837    
  >> 31838    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(360):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31839                argument types are: (<error-type>)
     31840                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31841    
  >> 31842    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(366):
               error: name followed by "::" must be a class or namespace name
     31843    
  >> 31844    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(380):
               error: name followed by "::" must be a class or namespace name
     31845    
  >> 31846    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(421):
               error: namespace "Plato" has no member "Hex27"
     31847    
  >> 31848    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(425):
               error: name followed by "::" must be a class or namespace name
     31849    
  >> 31850    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(434):
               error: name followed by "::" must be a class or namespace name
     31851    
  >> 31852    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(435):
               error: name followed by "::" must be a class or namespace name
     31853    
  >> 31854    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(438):
               error: name followed by "::" must be a class or namespace name
     31855    
  >> 31856    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(440):
               error: name followed by "::" must be a class or namespace name
     31857    
  >> 31858    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(440):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31859                argument types are: (<error-type>)
     31860                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31861    
  >> 31862    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(441):
               error: name followed by "::" must be a class or namespace name
     31863    
  >> 31864    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(443):
               error: name followed by "::" must be a class or namespace name
     31865    
  >> 31866    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(443):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31867                argument types are: (<error-type>)
     31868                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31869    
  >> 31870    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(444):
               error: name followed by "::" must be a class or namespace name
     31871    
  >> 31872    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(448):
               error: name followed by "::" must be a class or namespace name
     31873    
  >> 31874    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(448):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31875                argument types are: (<error-type>)
     31876                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31877    
  >> 31878    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(449):
               error: name followed by "::" must be a class or namespace name
     31879    
  >> 31880    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(451):
               error: name followed by "::" must be a class or namespace name
     31881    
  >> 31882    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(451):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31883                argument types are: (<error-type>)
     31884                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31885    
  >> 31886    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(457):
               error: name followed by "::" must be a class or namespace name
     31887    
  >> 31888    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(479):
               error: name followed by "::" must be a class or namespace name
     31889    
  >> 31890    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(315): error
              : name followed by "::" must be a class or namespace name
     31891              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31892    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31893    
  >> 31894    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(316): error
              : name followed by "::" must be a class or namespace name
     31895              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31896    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31897    
  >> 31898    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(318): error
              : name followed by "::" must be a class or namespace name
     31899              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31900    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31901    
  >> 31902    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(318): error
              : no instance of overloaded function "Kokkos::View<DataType, Prop
              erties...>::operator() [with DataType=const Plato::OrdinalType *,
               Properties=<Plato::MemSpace>]" matches the argument list
     31903                argument types are: (<error-type>)
     31904                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31905              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31906    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31907    
  >> 31908    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(193): error
              : name followed by "::" must be a class or namespace name
     31909              detected during:
     31910                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31911    (321): here
     31912                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31913    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31914    
  >> 31915    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(195): error
              : name followed by "::" must be a class or namespace name
     31916              detected during:
     31917                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31918    (321): here
     31919                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31920    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31921    
  >> 31922    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(195): error
              : name followed by "::" must be a class or namespace name
     31923              detected during:
     31924                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31925    (321): here
     31926                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31927    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31928    
  >> 31929    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(169): error
              : name followed by "::" must be a class or namespace name
     31930              detected during:
     31931                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31932    (196): here
     31933                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31934    (321): here
     31935                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31936    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31937    
  >> 31938    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(169): error
              : name followed by "::" must be a class or namespace name
     31939              detected during:
     31940                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31941    (196): here
     31942                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31943    (321): here
     31944                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31945    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31946    
  >> 31947    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(170): error
              : name followed by "::" must be a class or namespace name
     31948              detected during:
     31949                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31950    (196): here
     31951                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31952    (321): here
     31953                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31954    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31955    
  >> 31956    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(172): error
              : name followed by "::" must be a class or namespace name
     31957              detected during:
     31958                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31959    (196): here
     31960                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31961    (321): here
     31962                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31963    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31964    
  >> 31965    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(174): error
              : name followed by "::" must be a class or namespace name
     31966              detected during:
     31967                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31968    (196): here
     31969                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31970    (321): here
     31971                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31972    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31973    
  >> 31974    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(174): error
              : no instance of overloaded function "Kokkos::View<DataType, Prop
              erties...>::operator() [with DataType=const Plato::Scalar *, Prop
              erties=<Plato::MemSpace>]" matches the argument list
     31975                argument types are: (<error-type>)
     31976                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31977              detected during:
     31978                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31979    (196): here
     31980                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31981    (321): here
     31982                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31983    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31984    
  >> 31985    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(198): error
              : name followed by "::" must be a class or namespace name
     31986              detected during:
     31987                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31988    (321): here
     31989                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31990    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31991    
  >> 31992    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(201): error
              : name followed by "::" must be a class or namespace name
     31993              detected during:
     31994                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31995    (321): here
     31996                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31997    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31998    
  >> 31999    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(202): error
              : name followed by "::" must be a class or namespace name
     32000              detected during:
     32001                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32002    (321): here
     32003                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32004    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32005    
  >> 32006    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(205): error
              : name followed by "::" must be a class or namespace name
     32007              detected during:
     32008                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32009    (321): here
     32010                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32011    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32012    
  >> 32013    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(213): error
              : name followed by "::" must be a class or namespace name
     32014              detected during:
     32015                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32016    (321): here
     32017                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32018    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32019    
  >> 32020    /projects/NT_Morph/analyze/src/ElementBase.hpp(17): error: name f
              ollowed by "::" must be a class or namespace name
     32021              detected during:
     32022                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32023    (21): here
     32024                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32025    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(221): here
     32026                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32027    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(321): here
     32028                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32029    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32030    
  >> 32031    /projects/NT_Morph/analyze/src/ElementBase.hpp(18): error: name f
              ollowed by "::" must be a class or namespace name
     32032              detected during:
     32033                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32034    (47): here
     32035                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32036    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(221): here
     32037                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32038    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(321): here
     32039                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32040    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32041    
  >> 32042    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(222): error
              : no instance of overloaded function "Plato::invert" matches the 
              argument list
     32043                argument types are: (<error-type>)
     32044              detected during:
     32045                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32046    (321): here
     32047                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32048    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32049    
  >> 32050    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(225): error
              : name followed by "::" must be a class or namespace name
     32051              detected during:
     32052                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32053    (321): here
     32054                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32055    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32056    
  >> 32057    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(227): error
              : name followed by "::" must be a class or namespace name
     32058              detected during:
     32059                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32060    (321): here
     32061                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32062    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32063    
  >> 32064    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(233): error
              : name followed by "::" must be a class or namespace name
     32065              detected during:
     32066                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32067    (321): here
     32068                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32069    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32070    
  >> 32071    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(236): error
              : name followed by "::" must be a class or namespace name
     32072              detected during:
     32073                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32074    (321): here
     32075                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32076    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32077    
  >> 32078    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(237): error
              : name followed by "::" must be a class or namespace name
     32079              detected during:
     32080                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32081    (321): here
     32082                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32083    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32084    
  >> 32085    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(240): error
              : name followed by "::" must be a class or namespace name
     32086              detected during:
     32087                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32088    (321): here
     32089                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32090    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32091    
  >> 32092    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(248): error
              : name followed by "::" must be a class or namespace name
     32093              detected during:
     32094                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32095    (321): here
     32096                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32097    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32098    

     ...

     32104    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32105    make  -f CMakeFiles/analyze_MPMD.dir/build.make CMakeFiles/analyz
              e_MPMD.dir/build
     32106    make[2]: Entering directory '/projects/NT_Morph/analyze/build'
     32107    [ 94%] Building CXX object CMakeFiles/analyze_MPMD.dir/src/Analyz
              e_MPMD.cpp.o
     32108    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/openmpi-5.0.3-klcp3ohxgzovtsrm2nul2rsxwqlems7h/bin/mpi
              c++ -DBOOST_NO_AUTO_PTR=1 -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_
              SERIALIZATION_NO_LIB -DH5_BUILT_AS_DYNAMIC_LIB -DHAVE_AMGX -DKOKK
              OS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_E
              LLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPE
              RBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -D
              PLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -D_FILE_OFFSET_BITS=
              64 -D_GNU_SOURCE -D_LARGEFILE64_SOURCE -D_LARGEFILE_SOURCE -D_POS
              IX_C_SOURCE=200809L -I/projects/NT_Morph/analyze/src -I/projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /platoengine-develop-b3v6zbxfaw2ehkwgov6y3x4pkc6esmvu/include -I/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/include -I/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw/include/
              python3.11 -I/projects/NT_Morph/analyze/build/src -I/projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/am
              gx-2.3.0-vrtev7yfpegrakfm6afvxalws4tvdd5l/include -isystem /proje
              cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
              .4.0/trilinos-15.0.0-5lgaexgb6jdnca3pppj2gu3vlsh277qd/include -is
              ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/hdf5-1.12.2-csdugobeouja7mhf6bkvg52jltux4uxk/inc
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
              ascadelake/gcc-11.4.0/hwloc-2.9.3-a7wky4udk7l4ryu2mkkalicy6a43am6
              t/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2k7ojssh27fsrtc4zti
              ucjem6u2d7zan/include -isystem /projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6h
              dauimehvzz5a3ecqslc2e/include -isystem /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
              icfbqnldcjude2zyairiceltbiwv54nv/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib
              -1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/include -isystem /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/netcdf-c-4.9.2-rgk4yde6kj3vo3qjjel6qkltlhfrix64/include -isyst
              em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/parallel-netcdf-1.12.3-qcfdmyh7xrmls4w4exxq23jhwevn
              xmo5/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ci3b5sfktbw6orsdyz3oz
              oznywxjh4xg/include -march=skylake-avx512 -mtune=skylake-avx512  
              -extended-lambda -Wext-lambda-captures-this -arch=sm_86    -Xcuda
              fe --diag_suppress=esa_on_defaulted_function_ignored -O2 -g -DNDE
              BUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda 
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT CMakeFiles/analyze
              _MPMD.dir/src/Analyze_MPMD.cpp.o -MF CMakeFiles/analyze_MPMD.dir/
              src/Analyze_MPMD.cpp.o.d -o CMakeFiles/analyze_MPMD.dir/src/Analy
              ze_MPMD.cpp.o -c /projects/NT_Morph/analyze/src/Analyze_MPMD.cpp
     32109    90 errors detected in the compilation of "/projects/NT_Morph/anal
              yze/unit_tests/PlatoMeshMapTests.cpp".
  >> 32110    make[2]: *** [unit_tests/CMakeFiles/MeshMapUnitTests.dir/build.ma
              ke:79: unit_tests/CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTes
              ts.cpp.o] Error 1
     32111    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 32112    make[1]: *** [CMakeFiles/Makefile2:2078: unit_tests/CMakeFiles/Me
              shMapUnitTests.dir/all] Error 2
     32113    make[1]: *** Waiting for unfinished jobs....
     32114    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32115    [ 94%] Built target AugLagStressUnitTests
     32116    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32117    [ 94%] Built target AugLagStressCriterionUnitTests
     32118    [ 94%] Linking CXX executable SolverInterfaceUnitTests

     ...

     32162    [ 98%] Built target ThermoelastostaticTotalLagrangianUnitTests
     32163    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32164    [ 98%] Built target TachoSolverUnitTests
     32165    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32166    [ 98%] Built target HelmholtzFilterUnitTests
     32167    make[1]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 32168    make: *** [Makefile:149: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoanalyze-develop-xpmpcontkglbnzms4f43puwrrrcj3wsp/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-dwnl6w5jmurvmc3f6v3vxeaxscrfdjvg since platoanalyze-develop-xpmpcontkglbnzms4f43puwrrrcj3wsp failed
==> Error: morphormtests-main-dwnl6w5jmurvmc3f6v3vxeaxscrfdjvg: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.22 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.17 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.28 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.63 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.63 sec*proc (1 test)
small    =   1.68 sec*proc (4 tests)

Total Test time (real) =  15.32 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
