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
 -   fy47pk5  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   jnf7nnd      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   o3auhi2          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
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
 -   awl442d      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   3vr2h6g          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   lmklavm          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   p3w74wa          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   qqsq4cf              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   cmfvn6u              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oqjmiwt              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   lwx4p3p              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   5xwbn57                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   qxn5zdc                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ybsaybk                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   asi5tsv              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   gik47dw              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   f6y7wwd              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   kbxbk6n              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   hcerw2m      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   rrcs3br          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   kawncku          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   wi2qtne          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jqopxys              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tl7ewku          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   5diadtj          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   c2yvqbz              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   t7kjjrm              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rvu7aba          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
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
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.04s.  Total: 0.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
==> Installing gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n [3/91]
==> No binary for gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
  Stage: 0.63s.  Install: 17.90s.  Post-install: 0.07s.  Total: 18.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
==> Installing ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 [4/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
  Stage: 0.43s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
==> Installing boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i [5/91]
==> No binary for boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
  Stage: 43.24s.  Install: 1m 3.29s.  Post-install: 2.57s.  Total: 1m 49.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
==> Installing numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq [6/91]
==> No binary for numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 8.13s.  Build: 0.21s.  Install: 1.17s.  Post-install: 0.02s.  Total: 10.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
==> Installing pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk [7/91]
==> No binary for pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
  Stage: 1.27s.  Autoreconf: 0.00s.  Configure: 5.13s.  Build: 1.27s.  Install: 0.41s.  Post-install: 0.02s.  Total: 8.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
==> Installing libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 [8/91]
==> No binary for libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 7.69s.  Build: 0.86s.  Install: 0.23s.  Post-install: 0.02s.  Total: 9.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
==> Installing libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta [9/91]
==> No binary for libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 6.82s.  Build: 0.76s.  Install: 0.35s.  Post-install: 0.02s.  Total: 8.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
==> Installing berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj [10/91]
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
  Stage: 1.38s.  Autoreconf: 0.00s.  Configure: 22.70s.  Build: 5.62s.  Install: 0.82s.  Post-install: 0.03s.  Total: 30.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
==> Installing zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 [11/91]
==> No binary for zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
  Stage: 2.00s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.15s.  Post-install: 0.02s.  Total: 15.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
==> Installing zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i [12/91]
==> No binary for zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
  Stage: 2.13s.  Autoreconf: 0.00s.  Configure: 4.73s.  Build: 0.99s.  Install: 0.14s.  Post-install: 0.01s.  Total: 8.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
==> Installing zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6 [13/91]
==> No binary for zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6 found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
  Stage: 1.23s.  Edit: 0.70s.  Build: 0.52s.  Install: 0.14s.  Post-install: 0.01s.  Total: 2.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
==> Installing re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g [14/91]
==> No binary for re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
  Stage: 0.58s.  Configure: 8.36s.  Build: 6.74s.  Install: 0.17s.  Post-install: 0.04s.  Total: 15.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
==> Installing util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 [15/91]
==> No binary for util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
  Stage: 1.21s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
==> Installing pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn [16/91]
==> No binary for pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
  Stage: 2.02s.  Autoreconf: 0.00s.  Configure: 7.18s.  Build: 12.48s.  Install: 0.97s.  Post-install: 0.05s.  Total: 22.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
==> Installing libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz [17/91]
==> No binary for libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
  Stage: 1.76s.  Autoreconf: 0.00s.  Configure: 8.69s.  Build: 1.32s.  Install: 0.48s.  Post-install: 0.01s.  Total: 12.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
==> Installing lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py [18/91]
==> No binary for lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
  Stage: 0.39s.  Edit: 0.00s.  Build: 1.49s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
==> Installing xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f [19/91]
==> No binary for xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
  Stage: 7.72s.  Autoreconf: 0.00s.  Configure: 13.88s.  Build: 3.68s.  Install: 2.63s.  Post-install: 0.06s.  Total: 28.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
==> Installing findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour [20/91]
==> No binary for findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 1m 1.37s.  Build: 3.44s.  Install: 1.79s.  Post-install: 0.04s.  Total: 1m 7.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
==> Installing libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk [21/91]
==> No binary for libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 22.24s.  Build: 7.84s.  Install: 1.34s.  Post-install: 0.04s.  Total: 32.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
==> Installing util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb [22/91]
==> No binary for util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.1.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
  Stage: 7.15s.  Autoreconf: 0.00s.  Configure: 31.35s.  Build: 0.89s.  Install: 0.78s.  Post-install: 0.04s.  Total: 40.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
==> Installing ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 [23/91]
==> No binary for ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
  Stage: 2.52s.  Autoreconf: 0.00s.  Configure: 41.11s.  Build: 14.56s.  Install: 6.68s.  Post-install: 0.44s.  Total: 1m 5.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
==> Installing libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen [24/91]
==> No binary for libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
  Stage: 1.41s.  Autoreconf: 0.00s.  Configure: 12.12s.  Build: 1.73s.  Install: 0.56s.  Post-install: 0.05s.  Total: 15.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
==> Installing pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk [25/91]
==> No binary for pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
  Stage: 1.57s.  Edit: 0.00s.  Build: 1.21s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
==> Installing swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og [26/91]
==> No binary for swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 12.91s.  Build: 4.15s.  Install: 7.93s.  Post-install: 0.14s.  Total: 25.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
==> Installing diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy [27/91]
==> No binary for diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
  Stage: 2.73s.  Autoreconf: 0.00s.  Configure: 42.28s.  Build: 1.82s.  Install: 0.92s.  Post-install: 0.03s.  Total: 47.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
==> Installing libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw [28/91]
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
  Stage: 1.86s.  Autoreconf: 0.00s.  Configure: 9.49s.  Build: 5.20s.  Install: 0.53s.  Post-install: 0.05s.  Total: 17.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw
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
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 10.09s.  Build: 1.20s.  Install: 0.21s.  Post-install: 0.02s.  Total: 12.31s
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
  Stage: 4.82s.  Autoreconf: 0.00s.  Configure: 10.01s.  Build: 2.09s.  Install: 0.45s.  Post-install: 0.02s.  Total: 17.47s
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
  Stage: 1.86s.  Autoreconf: 0.00s.  Configure: 9.37s.  Build: 4.63s.  Install: 0.54s.  Post-install: 0.02s.  Total: 16.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
==> Installing bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj [32/91]
==> No binary for bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
  Stage: 0.41s.  Install: 1.89s.  Post-install: 0.01s.  Total: 2.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
==> Installing nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln [33/91]
==> No binary for nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
  Stage: 1.84s.  Autoreconf: 0.00s.  Configure: 16.20s.  Build: 2.70s.  Install: 0.47s.  Post-install: 0.02s.  Total: 21.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
==> Installing m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi [34/91]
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
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 52.46s.  Build: 3.49s.  Install: 1.00s.  Post-install: 0.03s.  Total: 57.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
==> Installing sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj [35/91]
==> No binary for sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 6.49s.  Build: 1m 0.44s.  Install: 0.26s.  Post-install: 0.04s.  Total: 1m 8.13s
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
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 8.70s.  Build: 2.28s.  Install: 1.07s.  Post-install: 0.03s.  Total: 12.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
==> Installing tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d [37/91]
==> No binary for tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 49.21s.  Build: 3.79s.  Install: 0.86s.  Post-install: 0.04s.  Total: 54.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d
==> Installing bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e [38/91]
==> No binary for bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
  Stage: 0.74s.  Autoreconf: 0.00s.  Configure: 41.39s.  Build: 1.94s.  Install: 1.69s.  Post-install: 0.07s.  Total: 45.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
==> Installing libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm [39/91]
==> No binary for libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 12.09s.  Build: 1.59s.  Install: 0.86s.  Post-install: 0.03s.  Total: 15.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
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
  Stage: 2.15s.  Configure: 1m 13.96s.  Build: 25.22s.  Install: 15.14s.  Post-install: 0.49s.  Total: 1m 57.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf
==> Installing gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk [41/91]
==> No binary for gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk
  Stage: 3.33s.  Autoreconf: 0.00s.  Configure: 2m 50.82s.  Build: 1m 43.15s.  Install: 27.96s.  Post-install: 0.37s.  Total: 5m 5.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk
==> Installing libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm [42/91]
==> No binary for libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 8.13s.  Build: 1.20s.  Install: 0.37s.  Post-install: 0.01s.  Total: 10.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
==> Installing autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif [43/91]
==> No binary for autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
  Stage: 2.52s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.27s.  Install: 0.22s.  Post-install: 0.03s.  Total: 4.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
==> Installing libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o [44/91]
==> No binary for libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 9.73s.  Build: 1.87s.  Install: 0.33s.  Post-install: 0.02s.  Total: 12.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
==> Installing openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k [45/91]
==> No binary for openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.0.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
  Stage: 2.57s.  Install: 35.47s.  Post-install: 0.06s.  Total: 38.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
==> Installing openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4 [46/91]
==> No binary for openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4
  Stage: 2.66s.  Edit: 0.00s.  Build: 3m 13.89s.  Install: 2.90s.  Post-install: 0.11s.  Total: 3m 19.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4
==> Installing hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h [47/91]
==> No binary for hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 23.77s.  Build: 6.03s.  Install: 1.45s.  Post-install: 0.11s.  Total: 32.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h
==> Installing automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn [48/91]
==> No binary for automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 3.49s.  Build: 0.45s.  Install: 0.28s.  Post-install: 0.04s.  Total: 5.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
==> Installing krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4 [49/91]
==> No binary for krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4 found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
  Stage: 2.77s.  Autoreconf: 0.00s.  Configure: 28.88s.  Build: 17.73s.  Install: 2.36s.  Post-install: 0.06s.  Total: 51.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
==> Installing curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5 [50/91]
==> No binary for curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
  Stage: 3.15s.  Autoreconf: 0.00s.  Configure: 36.26s.  Build: 7.74s.  Install: 1.83s.  Post-install: 0.09s.  Total: 49.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
==> Installing libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h [51/91]
==> No binary for libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 19.27s.  Build: 3.52s.  Install: 0.69s.  Post-install: 0.03s.  Total: 24.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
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
  Stage: 1.75s.  Configure: 1m 2.35s.  Build: 18.94s.  Install: 10.53s.  Post-install: 1.46s.  Total: 1m 35.17s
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
  Stage: 0.35s.  Autoreconf: 4.22s.  Configure: 4.77s.  Build: 1.50s.  Install: 0.53s.  Post-install: 0.02s.  Total: 11.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty
==> Installing openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua [54/91]
==> No binary for openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
  Stage: 1.67s.  Autoreconf: 0.00s.  Configure: 56.56s.  Build: 3.09s.  Install: 0.53s.  Post-install: 0.04s.  Total: 1m 1.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
==> Installing cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik [55/91]
==> No binary for cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.29.4/cmake-3.29.4.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik
  Stage: 2.41s.  Bootstrap: 1m 15.35s.  Build: 1m 54.08s.  Install: 2.88s.  Post-install: 1.95s.  Total: 3m 16.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik
==> Installing pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq [56/91]
==> No binary for pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq
  Stage: 1.13s.  Autoreconf: 0.00s.  Configure: 38.13s.  Build: 1m 5.16s.  Install: 6.62s.  Post-install: 0.10s.  Total: 1m 51.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq
==> Installing esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw [57/91]
==> No binary for esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
  Stage: 13.97s.  Install: 0.44s.  Post-install: 0.93s.  Total: 15.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
==> Installing python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5 [58/91]
==> No binary for python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5 found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5
  Stage: 0.00s.  Install: 0.07s.  Post-install: 0.02s.  Total: 0.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5
==> Installing ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu [59/91]
==> No binary for ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu
  Stage: 1.78s.  Configure: 18.30s.  Install: 0.01s.  Post-install: 0.04s.  Total: 20.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-skpgvcwylcchj63df7w6hv25wjjf3ppu
==> Installing googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3 [60/91]
==> No binary for googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3
  Stage: 0.43s.  Cmake: 1.32s.  Build: 12.32s.  Install: 0.17s.  Post-install: 0.03s.  Total: 14.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3
==> Installing metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e [61/91]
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
  Stage: 0.68s.  Cmake: 1.01s.  Build: 1.69s.  Install: 0.20s.  Post-install: 0.03s.  Total: 3.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e
==> Installing snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy [62/91]
==> No binary for snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy
  Stage: 0.41s.  Cmake: 4.02s.  Build: 1.21s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy
==> Installing libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst [63/91]
==> No binary for libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst
  Stage: 0.57s.  Cmake: 0.81s.  Build: 0.83s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst
==> Installing netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb [64/91]
==> No binary for netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb
  Stage: 0.94s.  Cmake: 5.59s.  Build: 35.01s.  Install: 1.06s.  Post-install: 0.05s.  Total: 42.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb
==> Installing jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd [65/91]
==> No binary for jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd
  Stage: 0.33s.  Cmake: 1.38s.  Build: 2.40s.  Install: 0.11s.  Post-install: 0.04s.  Total: 4.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd
==> Installing arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42 [66/91]
==> No binary for arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42
  Stage: 0.98s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42
==> Installing openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j [67/91]
==> No binary for openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j
  Stage: 5.85s.  Autoreconf: 0.00s.  Configure: 2m 29.19s.  Build: 2m 23.55s.  Install: 25.77s.  Post-install: 0.49s.  Total: 5m 25.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j
==> Installing py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q [68/91]
==> No binary for py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q
  Stage: 1.24s.  Install: 2.29s.  Post-install: 0.19s.  Total: 3.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-tfxfrujmwlhiiba2c4hrorf3s5gklh3q
==> Installing c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs [69/91]
==> No binary for c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs
  Stage: 0.47s.  Cmake: 0.57s.  Build: 0.95s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs
==> Installing Tpmumps-3.0.4-jqopxysqva5ene6imf5cwttrh7qjcdzk [70/91]
==> No binary for Tpmumps-3.0.4-jqopxysqva5ene6imf5cwttrh7qjcdzk found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-jqopxysqva5ene6imf5cwttrh7qjcdzk
  Stage: 1.38s.  Autoreconf: 0.89s.  Configure: 7.13s.  Build: 12.55s.  Install: 0.26s.  Post-install: 0.03s.  Total: 22.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-jqopxysqva5ene6imf5cwttrh7qjcdzk
==> Installing hdf5-1.12.2-jnf7nndndygsbuejdgv2ixvr36frzyfi [71/91]
==> No binary for hdf5-1.12.2-jnf7nndndygsbuejdgv2ixvr36frzyfi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-jnf7nndndygsbuejdgv2ixvr36frzyfi
  Stage: 0.84s.  Cmake: 29.50s.  Build: 25.00s.  Install: 0.85s.  Post-install: 0.38s.  Total: 56.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-jnf7nndndygsbuejdgv2ixvr36frzyfi
==> Installing parmetis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusbu4m5d [72/91]
==> No binary for parmetis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusbu4m5d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusbu4m5d
  Stage: 0.58s.  Cmake: 0.79s.  Build: 1.46s.  Install: 0.16s.  Post-install: 0.04s.  Total: 3.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusbu4m5d
==> Installing parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt [73/91]
==> No binary for parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 31.27s.  Build: 35.41s.  Install: 1.63s.  Post-install: 0.06s.  Total: 1m 8.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt
==> Installing py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko [74/91]
==> No binary for py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko
  Stage: 1.23s.  Install: 0.49s.  Post-install: 0.03s.  Total: 1.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-6lligsptu6z2y56c4gpkjgusv6okknko
==> Installing py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4 [75/91]
==> No binary for py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4
  Stage: 1.77s.  Install: 0.79s.  Post-install: 0.10s.  Total: 2.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-pble7is4ha373g4fromco7bjzhf52fk4
==> Installing ipopt-3.14.5-wi2qtnev2lh36jb3rte6eeznqios7uq3 [76/91]
==> No binary for ipopt-3.14.5-wi2qtnev2lh36jb3rte6eeznqios7uq3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-wi2qtnev2lh36jb3rte6eeznqios7uq3
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 14.39s.  Build: 1m 47.33s.  Install: 1.01s.  Post-install: 0.04s.  Total: 2m 3.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-wi2qtnev2lh36jb3rte6eeznqios7uq3
==> Installing cgns-4.4.0-qqsq4cf3zxjoevrj3ydsw2jyjmwp64w4 [77/91]
==> No binary for cgns-4.4.0-qqsq4cf3zxjoevrj3ydsw2jyjmwp64w4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-qqsq4cf3zxjoevrj3ydsw2jyjmwp64w4
  Stage: 0.53s.  Cmake: 2.54s.  Build: 26.69s.  Install: 0.32s.  Post-install: 0.04s.  Total: 30.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qqsq4cf3zxjoevrj3ydsw2jyjmwp64w4
==> Installing matio-1.5.26-cmfvn6ubjrhcfp3smv6kygi2zrbue6m4 [78/91]
==> No binary for matio-1.5.26-cmfvn6ubjrhcfp3smv6kygi2zrbue6m4 found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-cmfvn6ubjrhcfp3smv6kygi2zrbue6m4
  Stage: 1.93s.  Autoreconf: 0.00s.  Configure: 10.66s.  Build: 15.32s.  Install: 0.36s.  Post-install: 0.04s.  Total: 28.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-cmfvn6ubjrhcfp3smv6kygi2zrbue6m4
==> Installing netcdf-c-4.9.2-lwx4p3phtd4bbyw3lh3z5vrpznkbnkkt [79/91]
==> No binary for netcdf-c-4.9.2-lwx4p3phtd4bbyw3lh3z5vrpznkbnkkt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-lwx4p3phtd4bbyw3lh3z5vrpznkbnkkt
  Stage: 1.18s.  Autoreconf: 0.00s.  Configure: 29.55s.  Build: 15.18s.  Install: 1.99s.  Post-install: 0.05s.  Total: 48.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lwx4p3phtd4bbyw3lh3z5vrpznkbnkkt
==> Installing py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia [80/91]
==> No binary for py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia
  Stage: 0.29s.  Install: 0.65s.  Post-install: 0.05s.  Total: 1.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-3zfzstt5krjlqboowni52ovp3chdo7ia
==> Installing meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq [81/91]
==> No binary for meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq
  Stage: 2.23s.  Install: 1.60s.  Post-install: 0.11s.  Total: 4.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-oo6qnjwhg4zkagqeslcnff6ctpsmfrvq
==> Installing py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud [82/91]
==> No binary for py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud
  Stage: 3.42s.  Install: 2m 35.22s.  Post-install: 0.14s.  Total: 2m 38.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-kzdvgycq3n3oxvceofur6wq2aaailxud
==> Installing trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk [83/91]
==> No binary for trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk
  Stage: 29.94s.  Cmake: 18.26s.  Build: 12m 59.81s.  Install: 5.04s.  Post-install: 3.30s.  Total: 13m 57.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk
==> Installing py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae [84/91]
==> No binary for py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae
  Stage: 0.37s.  Install: 0.66s.  Post-install: 0.03s.  Total: 1.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-dvjfwbeiinr3vcmqxhhsvyrrwwazloae
==> Installing py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv [85/91]
==> No binary for py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv
  Stage: 0.37s.  Install: 0.78s.  Post-install: 0.03s.  Total: 1.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-nd56xnm4iurqegcgbbmdhdwutqwcrslv
==> Installing py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5 [86/91]
==> No binary for py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5
  Stage: 1.90s.  Install: 1.30s.  Post-install: 0.03s.  Total: 3.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-zrv2udwzzzbtp52oyhkvi564j66y5zs5
==> Installing py-numpy-1.26.4-rvu7abasb4xnur3423au3ipex63dmcbe [87/91]
==> No binary for py-numpy-1.26.4-rvu7abasb4xnur3423au3ipex63dmcbe found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-rvu7abasb4xnur3423au3ipex63dmcbe
  Stage: 1.56s.  Install: 48.91s.  Post-install: 0.29s.  Total: 50.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-rvu7abasb4xnur3423au3ipex63dmcbe
==> Installing nlopt-2.7.1-5diadtj3ruapxqq5nhjobbhe3v5esbdq [88/91]
==> No binary for nlopt-2.7.1-5diadtj3ruapxqq5nhjobbhe3v5esbdq found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-5diadtj3ruapxqq5nhjobbhe3v5esbdq
  Stage: 1.98s.  Cmake: 4.71s.  Build: 5.45s.  Install: 0.19s.  Post-install: 0.04s.  Total: 12.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-5diadtj3ruapxqq5nhjobbhe3v5esbdq
==> Installing platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2 [89/91]
==> No binary for platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2
  Stage: 0.00s.  Cmake: 3.97s.  Build: 2m 8.56s.  Install: 1.18s.  Post-install: 1.06s.  Total: 2m 15.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2
==> Installing platoanalyze-develop-awl442dojkd67loqhy65o5btbtf2nmhm [90/91]
==> No binary for platoanalyze-develop-awl442dojkd67loqhy65o5btbtf2nmhm found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

69 errors found in build log:
     1009    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
             3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link_sc
             ript CMakeFiles/AugLagStressCriterionUnitTests.dir/link.txt --verb
             ose=1
     1010    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j/bin/mpic+
             +   -march=skylake-avx512 -mtune=skylake-avx512    -O2 -g -DNDEBUG
              -rdynamic -DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylak
             e-avx512 CMakeFiles/AugLagStressCriterionUnitTests.dir/AugLagStres
             sCriterionTest.cpp.o CMakeFiles/AugLagStressCriterionUnitTests.dir
             /PlatoUnitTestMain.cpp.o -o AugLagStressCriterionUnitTests   -L/pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/lib  -Wl,-rpath
             ,/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/lib:/projec
             ts/NT_Morph/analyze/build/unit_tests/util:/projects/NT_Morph/analy
             ze/build/src:/projects/NT_Morph/analyze/build/unit_tests/BamG:/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib:/projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/cgns-4.4.0-qqsq4cf3zxjoevrj3ydsw2jyjmwp64w4/lib:/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcd
             f-c-4.9.2-lwx4p3phtd4bbyw3lh3z5vrpznkbnkkt/lib:/projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-
             netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt/lib:/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parme
             tis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusbu4m5d/lib:/projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1
             .0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib:/projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk
             6n6oiekalp5a4hdwh4ornzlnmx6/lib:/projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvb
             e7lno5n5awwaaszs4qi6odl4/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywio
             sz6rzyh6dtp5ebz76i/lib:/projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxmp
             klc5cgnog5h/lib:::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::: /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixq
             luyhdevh6d3ngza2/lib/libPlatoDataLayer.a /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-dev
             elop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoInterface.a /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/lib
             PlatoParser.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhde
             vh6d3ngza2/lib/libPlatoExceptions.a /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-
             hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoConsole.a /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/p
             latoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoGe
             ometryESP.a -locsm -legads -locsm util/libAnalyze_UnitTestUtils.so
              ../src/libanalyze.so BamG/libBamGlib.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-dev
             elop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoDataLayer.a /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/lib
             PlatoInterface.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluy
             hdevh6d3ngza2/lib/libPlatoParser.a /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-h
             cerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoExceptions.a /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlato
             Console.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d
             3ngza2/lib/libPlatoGeometryESP.a -locsm -legads -locsm -legads /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libmue
             lu-adapters.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tu
             hbqmvfglz5zk/lib/libmuelu.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libpercept.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_emend.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/l
             ibstk_balance_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l
             4ff6tuhbqmvfglz5zk/lib/libstk_tools_lib.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_transfer_utils
             _lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfg
             lz5zk/lib/libstk_io_util.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wa
             ugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_io.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_mesh_base.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib
             /libstk_transfer.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libstk_search.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_topology.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libs
             tk_expreval.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tu
             hbqmvfglz5zk/lib/libstk_math.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w
             74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_coupling.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util
             _command_line.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6
             tuhbqmvfglz5zk/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_registry.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib
             /libstk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libstk_util_parallel.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_util.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libintrepid.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libifpack2.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libanasazit
             petra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvf
             glz5zk/lib/libModeLaplace.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libanasaziepetra.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libanasazi.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/l
             ib/libmapvarlib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4f
             f6tuhbqmvfglz5zk/lib/libsuplib_cpp.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsuplib_c.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsuplib
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libsupes.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff
             6tuhbqmvfglz5zk/lib/libaprepro_lib.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libchaco.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libio_info_l
             ib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz
             5zk/lib/libIonit.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libIotr.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3
             w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIohb.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIogs.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIo
             tm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz
             5zk/lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4f
             f6tuhbqmvfglz5zk/lib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w
             74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIonull.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIocgns.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/li
             bIopg.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvf
             glz5zk/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyi
             a5l4ff6tuhbqmvfglz5zk/lib/libIoex.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIoss.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c
             gns-4.4.0-qqsq4cf3zxjoevrj3ydsw2jyjmwp64w4/lib/libcgns.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libnemesis.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk
             /lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyi
             a5l4ff6tuhbqmvfglz5zk/lib/libexodus_for.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libexodus.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/netcdf-c-4.9.2-lwx4p3phtd4bbyw3lh3z5vrpznkbnkkt/lib/libnetc
             df.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h
             2g7vt/lib/libpnetcdf.so /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4f
             f6tuhbqmvfglz5zk/lib/libamesos2.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtacho.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libbelosxpetra.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk
             /lib/libbelostpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia
             5l4ff6tuhbqmvfglz5zk/lib/libbelosepetra.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libbelos.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libml.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libifpack.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6
             tuhbqmvfglz5zk/lib/libzoltan2.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3
             w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libpamgen_extras.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libpamgen
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libamesos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4f
             f6tuhbqmvfglz5zk/lib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libgaleri-epetra.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/l
             ibaztecoo.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhb
             qmvfglz5zk/lib/libxpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w
             74waugyia5l4ff6tuhbqmvfglz5zk/lib/libxpetra.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtrilinosss.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/li
             b/libtpetraext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff
             6tuhbqmvfglz5zk/lib/libtpetrainout.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtpetra.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtpetracl
             assic.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvf
             glz5zk/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wa
             ugyia5l4ff6tuhbqmvfglz5zk/lib/libepetraext.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtriutils.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/l
             ibshards.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbq
             mvfglz5zk/lib/libzoltan.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-f6y7wwd2k
             3tgzh4l2udo2cvxusbu4m5d/lib/libparmetis.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-o
             qjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/libmetis.so -lm /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib
             -1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib/libz.so /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libepetra.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/li
             bminitensor.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tu
             hbqmvfglz5zk/lib/libsacado.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74
             waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkoskernels.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/libmetis.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuc
             hoskokkoscomm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6
             tuhbqmvfglz5zk/lib/libteuchoskokkoscompat.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosremainder
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsv
             be7lno5n5awwaaszs4qi6odl4/lib/libopenblas.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.
             3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/lib/libopenblas.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosco
             mm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz
             5zk/lib/libteuchosparameterlist.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosparser.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuc
             hoscore.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5e
             bz76i/lib/libboost_stacktrace_from_exception-mt.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_f
             rom_exception.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5
             ebz76i/lib/libboost_filesystem-mt.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3b
             rfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_filesystem.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bo
             ost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_graph-mt.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/lib
             boost_graph.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5eb
             z76i/lib/libboost_program_options.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3b
             rfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_program_options-mt.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_r
             egex.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/li
             b/libboost_regex-mt.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzy
             h6dtp5ebz76i/lib/libboost_wserialization.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0
             -rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_serialization.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost
             _serialization-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6
             dtp5ebz76i/lib/libboost_wserialization-mt.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.
             0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_basic.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libb
             oost_stacktrace_addr2line-mt.so /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqy
             wiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_basic-mt.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stack
             trace_noop.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz
             76i/lib/libboost_stacktrace_noop-mt.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs
             3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_backtrace-mt.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/lib
             boost_stacktrace_addr2line.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywi
             osz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_backtrace.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_system
             -mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib
             /libboost_system.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tu
             hbqmvfglz5zk/lib/libkokkossimd.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p
             3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkosalgorithms.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libko
             kkoscontainers.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff
             6tuhbqmvfglz5zk/lib/libkokkoscore.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-fd
             xjminm62slkebnhgxmpklc5cgnog5h/lib/libhwloc.so /usr/lib/x86_64-lin
             ux-gnu/libdl.a
     1011    [ 93%] Linking CXX executable AugLagStressUnitTests
     1012    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
             3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link_sc
             ript CMakeFiles/AugLagStressUnitTests.dir/link.txt --verbose=1
     1013    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j/bin/mpic+
             +   -march=skylake-avx512 -mtune=skylake-avx512    -O2 -g -DNDEBUG
              -rdynamic -DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylak
             e-avx512 CMakeFiles/AugLagStressUnitTests.dir/PlatoAugLagStressTes
             t.cpp.o CMakeFiles/AugLagStressUnitTests.dir/PlatoUnitTestMain.cpp
             .o -o AugLagStressUnitTests   -L/projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxcz
             aaj2mcq4wrwqqrwkxhw/lib  -Wl,-rpath,/projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtae
             yxczaaj2mcq4wrwqqrwkxhw/lib:/projects/NT_Morph/analyze/build/unit_
             tests/util:/projects/NT_Morph/analyze/build/src:/projects/NT_Morph
             /analyze/build/unit_tests/BamG:/projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waug
             yia5l4ff6tuhbqmvfglz5zk/lib:/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qqsq4cf3zxjoevrj3
             ydsw2jyjmwp64w4/lib:/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lwx4p3phtd4bbyw3lh3z5
             vrpznkbnkkt/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gik47dwadebn54fcq
             6xtculs23h2g7vt/lib:/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-f6y7wwd2k3tgzh4l2udo2
             cvxusbu4m5d/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqs
             lc2e/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib
             :/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/lib:/p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib:/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h/lib::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             :::::::::::::::::::::::::::::::::::::::::::::::::::::: /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/p
             latoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoDa
             taLayer.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d
             3ngza2/lib/libPlatoInterface.a /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw
             2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoParser.a /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoen
             gine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoExceptio
             ns.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza
             2/lib/libPlatoConsole.a /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2ql
             tixqluyhdevh6d3ngza2/lib/libPlatoGeometryESP.a -locsm -legads -loc
             sm util/libAnalyze_UnitTestUtils.so ../src/libanalyze.so BamG/libB
             amGlib.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d
             3ngza2/lib/libPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw
             2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoInterface.a /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/plat
             oengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoParse
             r.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2
             /lib/libPlatoExceptions.a /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2
             qltixqluyhdevh6d3ngza2/lib/libPlatoConsole.a /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine
             -develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoGeometryESP.
             a -locsm -legads -locsm -legads /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wau
             gyia5l4ff6tuhbqmvfglz5zk/lib/libmuelu-adapters.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libmuelu.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/
             libpercept.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w
             74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_balance_lib.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_t
             ools_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbq
             mvfglz5zk/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_io_util.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/l
             ibstk_io.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbq
             mvfglz5zk/lib/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p
             3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_transfer.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_se
             arch.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfg
             lz5zk/lib/libstk_topology.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libstk_expreval.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_math.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/l
             ib/libstk_coupling.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5
             l4ff6tuhbqmvfglz5zk/lib/libstk_util_command_line.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_
             diag.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfg
             lz5zk/lib/libstk_util_registry.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p
             3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_env.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_ut
             il_parallel.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tu
             hbqmvfglz5zk/lib/libstk_util_util.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libintrepid2.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libintrep
             id.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz
             5zk/lib/libifpack2.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5
             l4ff6tuhbqmvfglz5zk/lib/libanasazitpetra.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libModeLaplace.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/
             libanasaziepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libanasazi.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libmapvarlib.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsuplib_
             cpp.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfgl
             z5zk/lib/libsuplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyi
             a5l4ff6tuhbqmvfglz5zk/lib/libsuplib.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsupes.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libaprepro_
             lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfgl
             z5zk/lib/libchaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l
             4ff6tuhbqmvfglz5zk/lib/libio_info_lib.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIonit.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIotr.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libIohb.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tu
             hbqmvfglz5zk/lib/libIogs.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wa
             ugyia5l4ff6tuhbqmvfglz5zk/lib/libIotm.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIogn.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIovs.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/l
             ib/libIonull.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6t
             uhbqmvfglz5zk/lib/libIocgns.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w7
             4waugyia5l4ff6tuhbqmvfglz5zk/lib/libIopg.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIoexnl.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIo
             ex.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz
             5zk/lib/libIoss.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qqsq4cf3zxjoevrj3ydsw
             2jyjmwp64w4/lib/libcgns.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5
             l4ff6tuhbqmvfglz5zk/lib/libnemesis.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libexoIIv2for32.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libex
             odus_for.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbq
             mvfglz5zk/lib/libexodus.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lwx4p3pht
             d4bbyw3lh3z5vrpznkbnkkt/lib/libnetcdf.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf
             -1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt/lib/libpnetcdf.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libamesos2
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libtacho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff
             6tuhbqmvfglz5zk/lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libbelostpetra.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libbel
             osepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbq
             mvfglz5zk/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waug
             yia5l4ff6tuhbqmvfglz5zk/lib/libml.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libifpack.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libzoltan2.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libpamgen_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyi
             a5l4ff6tuhbqmvfglz5zk/lib/libpamgen.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libamesos.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libgaleri-
             xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmv
             fglz5zk/lib/libgaleri-epetra.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w
             74waugyia5l4ff6tuhbqmvfglz5zk/lib/libaztecoo.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libxpetra-sup.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/l
             ib/libxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6t
             uhbqmvfglz5zk/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtpetraext.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtpetrain
             out.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfgl
             z5zk/lib/libtpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5
             l4ff6tuhbqmvfglz5zk/lib/libtpetraclassic.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkostsqr.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/l
             ibepetraext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tu
             hbqmvfglz5zk/lib/libtriutils.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w
             74waugyia5l4ff6tuhbqmvfglz5zk/lib/libshards.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libzoltan.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/parmetis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusbu4m5d/lib/lib
             parmetis.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e
             /lib/libmetis.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4o
             rnzlnmx6/lib/libz.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6t
             uhbqmvfglz5zk/lib/libepetra.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w7
             4waugyia5l4ff6tuhbqmvfglz5zk/lib/libminitensor.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsacado.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib
             /libkokkoskernels.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimeh
             vzz5a3ecqslc2e/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waug
             yia5l4ff6tuhbqmvfglz5zk/lib/libteuchoskokkoscomm.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosko
             kkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libteuchosremainder.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosnumerics.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/lib/l
             ibopenblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4q
             i6odl4/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l
             4ff6tuhbqmvfglz5zk/lib/libteuchoscomm.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosparameterlist
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libteuchosparser.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waug
             yia5l4ff6tuhbqmvfglz5zk/lib/libteuchoscore.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_f
             rom_exception-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6d
             tp5ebz76i/lib/libboost_stacktrace_from_exception.so /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boos
             t-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_filesystem-
             mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/
             libboost_filesystem.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzy
             h6dtp5ebz76i/lib/libboost_graph-mt.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3
             brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_graph.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
             1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_program_optio
             ns.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/
             libboost_program_options-mt.so /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqyw
             iosz6rzyh6dtp5ebz76i/lib/libboost_regex.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-
             rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_regex-mt.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_wseri
             alization.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz7
             6i/lib/libboost_serialization.so /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhq
             ywiosz6rzyh6dtp5ebz76i/lib/libboost_serialization-mt.so /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_wserial
             ization-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz
             76i/lib/libboost_stacktrace_basic.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3b
             rfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_addr2line-mt.so
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libbo
             ost_stacktrace_basic-mt.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz
             6rzyh6dtp5ebz76i/lib/libboost_stacktrace_noop.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
             .85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_noo
             p-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/li
             b/libboost_stacktrace_backtrace-mt.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3
             brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_stacktrace_addr2line.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboos
             t_stacktrace_backtrace.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6
             rzyh6dtp5ebz76i/lib/libboost_system-mt.so /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r
             rcs3brfhqywiosz6rzyh6dtp5ebz76i/lib/libboost_system.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkossimd.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk
             /lib/libkokkosalgorithms.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wa
             ugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkoscontainers.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkosco
             re.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h/
             lib/libhwloc.so /usr/lib/x86_64-linux-gnu/libdl.a
     1014    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex8_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool&
             ) const':
  >> 1015    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:241:32
             : error: 'Hex8' in namespace 'Plato' does not name a type
     1016      241 |     using ElementType = Plato::Hex8;
     1017          |                                ^~~~
  >> 1018    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:242:31
             : error: 'ElementType' was not declared in this scope
     1019      242 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1020          |                               ^~~~~~~~~~~
  >> 1021    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:242:57
             : error: template argument 1 is invalid
     1022      242 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1023          |                                                         ^
  >> 1024    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:242:69
             : error: invalid user-defined conversion from 'std::shared_ptr<Pla
             to::EngineMesh>' to 'int' [-fpermissive]
     1025      242 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1026          |                                                           
                       ^~~~~
     1027    In file included from /usr/include/c++/11/bits/shared_ptr.h:53,
     1028                     from /usr/include/c++/11/memory:77,
     1029                     from /projects/NT_Morph/analyze/src/PlatoMesh.hpp
             :3,
     1030                     from /projects/NT_Morph/analyze/unit_tests/util/P
             latoTestHelpers.hpp:4,
     1031                     from /projects/NT_Morph/analyze/unit_tests/PlatoM
             eshMapTests.cpp:1:
     1032    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note: candidat
             e is: 'std::__shared_ptr<_Tp, _Lp>::operator bool() const [with _T
             p = Plato::EngineMesh; __gnu_cxx::_Lock_policy _Lp = __gnu_cxx::_S
             _atomic]' (near match)
     1033     1299 |       explicit operator bool() const noexcept
     1034          |                ^~~~~~~~
     1035    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note:   return
              type 'bool' of explicit conversion function cannot be converted t
             o 'int' with a qualification conversion
  >> 1036    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:245:53
             : error: 'ElementType' is not a class, namespace, or enumeration
     1037      245 |     Plato::ScalarMultiVector tBases("basis values", Elemen
             tType::mNumNodesPerCell, tNElems);
     1038          |                                                     ^~~~~~
             ~~~~~
     1039    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In la
             mbda function:
  >> 1040    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:254:66
             : error: template argument 1 is invalid
     1041      254 |         Plato::Array<ElementType::mNumNodesPerCell, Plato:
             :Scalar> tElemBases(0.0);
     1042          |                                                           
                    ^
  >> 1043    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:255:65
             : error: template argument 1 is invalid
     1044      255 |         Plato::Array<ElementType::mNumSpatialDims, Plato::
             Scalar> tInPoint(0.0);
     1045          |                                                           
                   ^
  >> 1046    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:258:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1047      258 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1048          |                                 ^~~~~~~~~~~
  >> 1049    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:260:55
             : error: 'ElementType' is not a class, namespace, or enumeration
     1050      260 |             auto iVertOrdinal = tCells2Nodes(aOrdinal*Elem
             entType::mNumNodesPerCell+iVert);
     1051          |                                                       ^~~~
             ~~~~~~~
  >> 1052    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:261:34
             : error: 'ElementType' is not a class, namespace, or enumeration
     1053      261 |             for(int iDim=0; iDim<ElementType::mNumSpatialD
             ims; iDim++)
     1054          |                                  ^~~~~~~~~~~
  >> 1055    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:263:25
             : error: 'tInPoint' cannot be used as a function
     1056      263 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1057          |                 ~~~~~~~~^~~~~~
  >> 1058    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:263:56
             : error: 'ElementType' is not a class, namespace, or enumeration
     1059      263 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1060          |                                                        ^~~
             ~~~~~~~~
  >> 1061    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:264:35
             : error: 'ElementType' is not a class, namespace, or enumeration
     1062      264 |                                 / ElementType::mNumNodesPe
             rCell;
     1063          |                                   ^~~~~~~~~~~
  >> 1064    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:268:51
             : error: 'ElementType' is not a class, namespace, or enumeration
     1065      268 |         auto iVertOrdinal = tCells2Nodes(aOrdinal*ElementT
             ype::mNumNodesPerCell+iVert);
     1066          |                                                   ^~~~~~~~
             ~~~
  >> 1067    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:269:30
             : error: 'ElementType' is not a class, namespace, or enumeration
     1068      269 |         for(int iDim=0; iDim<ElementType::mNumSpatialDims;
              iDim++)
     1069          |                              ^~~~~~~~~~~
  >> 1070    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:271:21
             : error: 'tInPoint' cannot be used as a function
     1071      271 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1072          |             ~~~~~~~~^~~~~~
  >> 1073    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:271:52
             : error: 'ElementType' is not a class, namespace, or enumeration
     1074      271 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1075          |                                                    ^~~~~~~
             ~~~~
  >> 1076    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:272:21
             : error: 'tInPoint' cannot be used as a function
     1077      272 |             tInPoint(iDim) /= 2;
     1078          |             ~~~~~~~~^~~~~~
  >> 1079    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:275:18
             : error: 'tGetBasis' cannot be used as a function
     1080      275 |         tGetBasis(aOrdinal, tInPoint, tElemBases);
     1081          |         ~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >> 1082    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:277:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1083      277 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1084          |                                 ^~~~~~~~~~~
  >> 1085    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:279:49
             : error: 'tElemBases' cannot be used as a function
     1086      279 |             tBases(iVert, aOrdinal) = tElemBases(iVert);
     1087          |                                       ~~~~~~~~~~^~~~~~~
     1088    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex8_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool&
             ) const':
  >> 1089    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:292:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1090      292 |         for(int iNode=0; iNode<(ElementType::mNumNodesPerC
             ell); iNode++)
     1091          |                                 ^~~~~~~~~~~
     1092    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Quad4_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1093    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:330:32
             : error: 'Quad4' in namespace 'Plato' does not name a type
     1094      330 |     using ElementType = Plato::Quad4;
     1095          |                                ^~~~~
  >> 1096    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:331:31
             : error: 'ElementType' was not declared in this scope
     1097      331 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1098          |                               ^~~~~~~~~~~
  >> 1099    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:331:57
             : error: template argument 1 is invalid
     1100      331 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1101          |                                                         ^
  >> 1102    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:331:69
             : error: invalid user-defined conversion from 'std::shared_ptr<Pla
             to::EngineMesh>' to 'int' [-fpermissive]
     1103      331 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1104          |                                                           
                       ^~~~~
     1105    In file included from /usr/include/c++/11/bits/shared_ptr.h:53,
     1106                     from /usr/include/c++/11/memory:77,
     1107                     from /projects/NT_Morph/analyze/src/PlatoMesh.hpp
             :3,
     1108                     from /projects/NT_Morph/analyze/unit_tests/util/P
             latoTestHelpers.hpp:4,
     1109                     from /projects/NT_Morph/analyze/unit_tests/PlatoM
             eshMapTests.cpp:1:
     1110    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note: candidat
             e is: 'std::__shared_ptr<_Tp, _Lp>::operator bool() const [with _T
             p = Plato::EngineMesh; __gnu_cxx::_Lock_policy _Lp = __gnu_cxx::_S
             _atomic]' (near match)
     1111     1299 |       explicit operator bool() const noexcept
     1112          |                ^~~~~~~~
     1113    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note:   return
              type 'bool' of explicit conversion function cannot be converted t
             o 'int' with a qualification conversion
  >> 1114    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:334:53
             : error: 'ElementType' is not a class, namespace, or enumeration
     1115      334 |     Plato::ScalarMultiVector tBases("basis values", Elemen
             tType::mNumNodesPerCell, tNElems);
     1116          |                                                     ^~~~~~
             ~~~~~
     1117    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In la
             mbda function:
  >> 1118    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:343:66
             : error: template argument 1 is invalid
     1119      343 |         Plato::Array<ElementType::mNumNodesPerCell, Plato:
             :Scalar> tElemBases(0.0);
     1120          |                                                           
                    ^
  >> 1121    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:344:65
             : error: template argument 1 is invalid
     1122      344 |         Plato::Array<ElementType::mNumSpatialDims, Plato::
             Scalar> tInPoint(0.0);
     1123          |                                                           
                   ^
  >> 1124    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:347:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1125      347 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1126          |                                 ^~~~~~~~~~~
  >> 1127    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:349:55
             : error: 'ElementType' is not a class, namespace, or enumeration
     1128      349 |             auto iVertOrdinal = tCells2Nodes(aOrdinal*Elem
             entType::mNumNodesPerCell+iVert);
     1129          |                                                       ^~~~
             ~~~~~~~
  >> 1130    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:350:34
             : error: 'ElementType' is not a class, namespace, or enumeration
     1131      350 |             for(int iDim=0; iDim<ElementType::mNumSpatialD
             ims; iDim++)
     1132          |                                  ^~~~~~~~~~~
  >> 1133    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:352:25
             : error: 'tInPoint' cannot be used as a function
     1134      352 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1135          |                 ~~~~~~~~^~~~~~
  >> 1136    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:352:56
             : error: 'ElementType' is not a class, namespace, or enumeration
     1137      352 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1138          |                                                        ^~~
             ~~~~~~~~
  >> 1139    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:353:35
             : error: 'ElementType' is not a class, namespace, or enumeration
     1140      353 |                                 / ElementType::mNumNodesPe
             rCell;
     1141          |                                   ^~~~~~~~~~~
  >> 1142    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:357:51
             : error: 'ElementType' is not a class, namespace, or enumeration
     1143      357 |         auto iVertOrdinal = tCells2Nodes(aOrdinal*ElementT
             ype::mNumNodesPerCell+iVert);
     1144          |                                                   ^~~~~~~~
             ~~~
  >> 1145    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:358:30
             : error: 'ElementType' is not a class, namespace, or enumeration
     1146      358 |         for(int iDim=0; iDim<ElementType::mNumSpatialDims;
              iDim++)
     1147          |                              ^~~~~~~~~~~
  >> 1148    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:360:21
             : error: 'tInPoint' cannot be used as a function
     1149      360 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1150          |             ~~~~~~~~^~~~~~
  >> 1151    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:360:52
             : error: 'ElementType' is not a class, namespace, or enumeration
     1152      360 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1153          |                                                    ^~~~~~~
             ~~~~
  >> 1154    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:361:21
             : error: 'tInPoint' cannot be used as a function
     1155      361 |             tInPoint(iDim) /= 2;
     1156          |             ~~~~~~~~^~~~~~
  >> 1157    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:364:18
             : error: 'tGetBasis' cannot be used as a function
     1158      364 |         tGetBasis(aOrdinal, tInPoint, tElemBases);
     1159          |         ~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >> 1160    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:366:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1161      366 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1162          |                                 ^~~~~~~~~~~
  >> 1163    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:368:49
             : error: 'tElemBases' cannot be used as a function
     1164      368 |             tBases(iVert, aOrdinal) = tElemBases(iVert);
     1165          |                                       ~~~~~~~~~~^~~~~~~
     1166    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Quad4_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1167    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:380:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1168      380 |         for(int iNode=0; iNode<(ElementType::mNumNodesPerC
             ell); iNode++)
     1169          |                                 ^~~~~~~~~~~
     1170    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex27_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1171    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:421:32
             : error: 'Hex27' in namespace 'Plato' does not name a type
     1172      421 |     using ElementType = Plato::Hex27;
     1173          |                                ^~~~~
  >> 1174    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:422:31
             : error: 'ElementType' was not declared in this scope
     1175      422 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1176          |                               ^~~~~~~~~~~
  >> 1177    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:422:57
             : error: template argument 1 is invalid
     1178      422 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1179          |                                                         ^
  >> 1180    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:422:69
             : error: invalid user-defined conversion from 'std::shared_ptr<Pla
             to::EngineMesh>' to 'int' [-fpermissive]
     1181      422 |     Plato::Geometry::GetBasis<ElementType, Plato::Scalar> 
             tGetBasis(tMesh);
     1182          |                                                           
                       ^~~~~
     1183    In file included from /usr/include/c++/11/bits/shared_ptr.h:53,
     1184                     from /usr/include/c++/11/memory:77,
     1185                     from /projects/NT_Morph/analyze/src/PlatoMesh.hpp
             :3,
     1186                     from /projects/NT_Morph/analyze/unit_tests/util/P
             latoTestHelpers.hpp:4,
     1187                     from /projects/NT_Morph/analyze/unit_tests/PlatoM
             eshMapTests.cpp:1:
     1188    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note: candidat
             e is: 'std::__shared_ptr<_Tp, _Lp>::operator bool() const [with _T
             p = Plato::EngineMesh; __gnu_cxx::_Lock_policy _Lp = __gnu_cxx::_S
             _atomic]' (near match)
     1189     1299 |       explicit operator bool() const noexcept
     1190          |                ^~~~~~~~
     1191    /usr/include/c++/11/bits/shared_ptr_base.h:1299:16: note:   return
              type 'bool' of explicit conversion function cannot be converted t
             o 'int' with a qualification conversion
  >> 1192    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:425:53
             : error: 'ElementType' is not a class, namespace, or enumeration
     1193      425 |     Plato::ScalarMultiVector tBases("basis values", Elemen
             tType::mNumNodesPerCell, tNElems);
     1194          |                                                     ^~~~~~
             ~~~~~
     1195    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In la
             mbda function:
  >> 1196    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:434:66
             : error: template argument 1 is invalid
     1197      434 |         Plato::Array<ElementType::mNumNodesPerCell, Plato:
             :Scalar> tElemBases(0.0);
     1198          |                                                           
                    ^
  >> 1199    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:435:65
             : error: template argument 1 is invalid
     1200      435 |         Plato::Array<ElementType::mNumSpatialDims, Plato::
             Scalar> tInPoint(0.0);
     1201          |                                                           
                   ^
  >> 1202    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:438:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1203      438 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1204          |                                 ^~~~~~~~~~~
  >> 1205    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:440:55
             : error: 'ElementType' is not a class, namespace, or enumeration
     1206      440 |             auto iVertOrdinal = tCells2Nodes(aOrdinal*Elem
             entType::mNumNodesPerCell+iVert);
     1207          |                                                       ^~~~
             ~~~~~~~
  >> 1208    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:441:34
             : error: 'ElementType' is not a class, namespace, or enumeration
     1209      441 |             for(int iDim=0; iDim<ElementType::mNumSpatialD
             ims; iDim++)
     1210          |                                  ^~~~~~~~~~~
  >> 1211    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:443:25
             : error: 'tInPoint' cannot be used as a function
     1212      443 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1213          |                 ~~~~~~~~^~~~~~
  >> 1214    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:443:56
             : error: 'ElementType' is not a class, namespace, or enumeration
     1215      443 |                 tInPoint(iDim) += tCoords(iVertOrdinal*Ele
             mentType::mNumSpatialDims+iDim)
     1216          |                                                        ^~~
             ~~~~~~~~
  >> 1217    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:444:35
             : error: 'ElementType' is not a class, namespace, or enumeration
     1218      444 |                                 / ElementType::mNumNodesPe
             rCell;
     1219          |                                   ^~~~~~~~~~~
  >> 1220    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:448:51
             : error: 'ElementType' is not a class, namespace, or enumeration
     1221      448 |         auto iVertOrdinal = tCells2Nodes(aOrdinal*ElementT
             ype::mNumNodesPerCell+iVert);
     1222          |                                                   ^~~~~~~~
             ~~~
  >> 1223    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:449:30
             : error: 'ElementType' is not a class, namespace, or enumeration
     1224      449 |         for(int iDim=0; iDim<ElementType::mNumSpatialDims;
              iDim++)
     1225          |                              ^~~~~~~~~~~
  >> 1226    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:451:21
             : error: 'tInPoint' cannot be used as a function
     1227      451 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1228          |             ~~~~~~~~^~~~~~
  >> 1229    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:451:52
             : error: 'ElementType' is not a class, namespace, or enumeration
     1230      451 |             tInPoint(iDim) += tCoords(iVertOrdinal*Element
             Type::mNumSpatialDims+iDim);
     1231          |                                                    ^~~~~~~
             ~~~~
  >> 1232    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:452:21
             : error: 'tInPoint' cannot be used as a function
     1233      452 |             tInPoint(iDim) /= 2;
     1234          |             ~~~~~~~~^~~~~~
  >> 1235    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:455:18
             : error: 'tGetBasis' cannot be used as a function
     1236      455 |         tGetBasis(aOrdinal, tInPoint, tElemBases);
     1237          |         ~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >> 1238    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:457:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1239      457 |         for(int iVert=0; iVert<(ElementType::mNumNodesPerC
             ell); iVert++)
     1240          |                                 ^~~~~~~~~~~
  >> 1241    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:459:49
             : error: 'tElemBases' cannot be used as a function
     1242      459 |             tBases(iVert, aOrdinal) = tElemBases(iVert);
     1243          |                                       ~~~~~~~~~~^~~~~~~
     1244    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp: In me
             mber function 'virtual void PlatoTestMeshMap::PlatoTestMeshMap_Get
             Basis_Hex27_UnitTest::runUnitTestImpl(Teuchos::FancyOStream&, bool
             &) const':
  >> 1245    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:479:33
             : error: 'ElementType' is not a class, namespace, or enumeration
     1246      479 |         for(int iNode=0; iNode<(ElementType::mNumNodesPerC
             ell); iNode++)
     1247          |                                 ^~~~~~~~~~~
     1248    [ 93%] Linking CXX executable SolverInterfaceUnitTests
     1249    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
             3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link_sc
             ript CMakeFiles/SolverInterfaceUnitTests.dir/link.txt --verbose=1
     1250    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j/bin/mpic+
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
             0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib:/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qqsq
             4cf3zxjoevrj3ydsw2jyjmwp64w4/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lwx4p3ph
             td4bbyw3lh3z5vrpznkbnkkt/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gik4
             7dwadebn54fcq6xtculs23h2g7vt/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-f6y7wwd2
             k3tgzh4l2udo2cvxusbu4m5d/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdaui
             mehvzz5a3ecqslc2e/lib:/projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4
             ornzlnmx6/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4q
             i6odl4/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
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
             /gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/l
             ib/libPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qlt
             ixqluyhdevh6d3ngza2/lib/libPlatoInterface.a /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-
             develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoParser.a /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/lib
             PlatoExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqlu
             yhdevh6d3ngza2/lib/libPlatoConsole.a /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop
             -hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoGeometryESP.a -locsm
              -legads -locsm util/libAnalyze_UnitTestUtils.so ../src/libanalyze
             .so BamG/libBamGlib.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qlt
             ixqluyhdevh6d3ngza2/lib/libPlatoDataLayer.a /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-
             develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoInterface.a /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/
             libPlatoParser.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluy
             hdevh6d3ngza2/lib/libPlatoExceptions.a /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-devel
             op-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoConsole.a /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlat
             oGeometryESP.a -locsm -legads -locsm -legads /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libmuelu-adapters.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/l
             ibmuelu.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqm
             vfglz5zk/lib/libpercept.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wau
             gyia5l4ff6tuhbqmvfglz5zk/lib/libstk_emend.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_balance_lib.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk
             /lib/libstk_tools_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugy
             ia5l4ff6tuhbqmvfglz5zk/lib/libstk_transfer_utils_lib.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_i
             o_util.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmv
             fglz5zk/lib/libstk_io.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugy
             ia5l4ff6tuhbqmvfglz5zk/lib/libstk_mesh_base.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_transfer.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libstk_search.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l
             4ff6tuhbqmvfglz5zk/lib/libstk_topology.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_expreval.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/l
             ibstk_math.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libstk_coupling.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_command_line.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib
             /libstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l
             4ff6tuhbqmvfglz5zk/lib/libstk_util_registry.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_env.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libstk_util_parallel.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wa
             ugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_util.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libintrepid2.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libintrepid.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4f
             f6tuhbqmvfglz5zk/lib/libifpack2.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libanasazitpetra.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libMode
             Laplace.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqm
             vfglz5zk/lib/libanasaziepetra.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3
             w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libanasazi.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libmapvarlib.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/l
             ib/libsuplib_cpp.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libsuplib_c.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsuplib.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsupes.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/li
             b/libaprepro_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libchaco.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p
             3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libio_info_lib.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIonit.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libIotr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tu
             hbqmvfglz5zk/lib/libIohb.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wa
             ugyia5l4ff6tuhbqmvfglz5zk/lib/libIogs.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIotm.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIogn.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/l
             ib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libIonull.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libIocgns.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIopg.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIoex
             nl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz
             5zk/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4f
             f6tuhbqmvfglz5zk/lib/libIoss.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qqsq4cf3
             zxjoevrj3ydsw2jyjmwp64w4/lib/libcgns.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libnemesis.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libexoIIv2for
             32.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz
             5zk/lib/libexodus_for.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugy
             ia5l4ff6tuhbqmvfglz5zk/lib/libexodus.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.
             9.2-lwx4p3phtd4bbyw3lh3z5vrpznkbnkkt/lib/libnetcdf.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pa
             rallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt/lib/libpnetc
             df.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/l
             ib/libamesos2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6
             tuhbqmvfglz5zk/lib/libtacho.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w7
             4waugyia5l4ff6tuhbqmvfglz5zk/lib/libbelosxpetra.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libbelostpetr
             a.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5
             zk/lib/libbelosepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugy
             ia5l4ff6tuhbqmvfglz5zk/lib/libbelos.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libml.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libifpack.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib
             /libzoltan2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tu
             hbqmvfglz5zk/lib/libpamgen_extras.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libpamgen.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libamesos.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/l
             ib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia
             5l4ff6tuhbqmvfglz5zk/lib/libgaleri-epetra.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libaztecoo.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/lib
             xpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libxpetra.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libtrilinosss.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtpetraext.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/li
             b/libtpetrainout.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libtpetra.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtpetraclassic.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokk
             ostsqr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmv
             fglz5zk/lib/libepetraext.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wa
             ugyia5l4ff6tuhbqmvfglz5zk/lib/libtriutils.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libshards.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libz
             oltan.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/parmetis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusb
             u4m5d/lib/libparmetis.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehv
             zz5a3ecqslc2e/lib/libmetis.so -lm /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oie
             kalp5a4hdwh4ornzlnmx6/lib/libz.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libepetra.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libminitensor.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/l
             ibsacado.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbq
             mvfglz5zk/lib/libkokkoskernels.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmi
             wtqm6hdauimehvzz5a3ecqslc2e/lib/libmetis.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchoskokkoscomm.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib
             /libteuchoskokkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wau
             gyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosremainder.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosnu
             merics.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4
             qi6odl4/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno
             5n5awwaaszs4qi6odl4/lib/libopenblas.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p
             3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchoscomm.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchos
             parameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6
             tuhbqmvfglz5zk/lib/libteuchosparser.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchoscore.so.15.0 /p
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
             /gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/l
             ibkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6t
             uhbqmvfglz5zk/lib/libkokkosalgorithms.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkoscontainers.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/li
             b/libkokkoscore.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxm
             pklc5cgnog5h/lib/libhwloc.so /usr/lib/x86_64-linux-gnu/libdl.a
     1251    [ 94%] Linking CXX executable MultipointConstraintUnitTests

     ...

     1285    [ 95%] Built target VolumeAverageCriterionUnitTests
     1286    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     1287    [ 95%] Built target CriterionStateResponseUnitTests
     1288    [ 95%] Linking CXX executable TachoSolverUnitTests
     1289    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
             3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_link_sc
             ript CMakeFiles/TachoSolverUnitTests.dir/link.txt --verbose=1
     1290    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j/bin/mpic+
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
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff
             6tuhbqmvfglz5zk/lib:/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qqsq4cf3zxjoevrj3ydsw2jyj
             mwp64w4/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/netcdf-c-4.9.2-lwx4p3phtd4bbyw3lh3z5vrpznkbn
             kkt/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs2
             3h2g7vt/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/parmetis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusbu4
             m5d/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib
             :/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib:/projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/lib:/projects/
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
             ne-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoDataLayer.
             a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/l
             ib/libPlatoInterface.a /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qlt
             ixqluyhdevh6d3ngza2/lib/libPlatoParser.a /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-dev
             elop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoExceptions.a /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/li
             bPlatoConsole.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyh
             devh6d3ngza2/lib/libPlatoGeometryESP.a -locsm -legads -locsm util/
             libAnalyze_UnitTestUtils.so ../src/libanalyze.so BamG/libBamGlib.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/l
             ib/libPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qlt
             ixqluyhdevh6d3ngza2/lib/libPlatoInterface.a /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-
             develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoParser.a /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/lib
             PlatoExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqlu
             yhdevh6d3ngza2/lib/libPlatoConsole.a /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop
             -hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoGeometryESP.a -locsm
              -legads -locsm -legads /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4f
             f6tuhbqmvfglz5zk/lib/libmuelu-adapters.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libmuelu.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libperce
             pt.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz
             5zk/lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyi
             a5l4ff6tuhbqmvfglz5zk/lib/libstk_balance_lib.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_tools_lib
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_io_util.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_io
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waug
             yia5l4ff6tuhbqmvfglz5zk/lib/libstk_transfer.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_search.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/li
             b/libstk_topology.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l
             4ff6tuhbqmvfglz5zk/lib/libstk_expreval.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_math.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libst
             k_coupling.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libstk_util_command_line.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_diag.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/li
             b/libstk_util_registry.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waug
             yia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_env.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_paral
             lel.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfgl
             z5zk/lib/libstk_util_util.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libintrepid2.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libintrepid.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/
             libifpack2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libanasazitpetra.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libModeLaplace.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libanasa
             ziepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbq
             mvfglz5zk/lib/libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wa
             ugyia5l4ff6tuhbqmvfglz5zk/lib/libmapvarlib.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsuplib_cpp.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib
             /libsuplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6t
             uhbqmvfglz5zk/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w7
             4waugyia5l4ff6tuhbqmvfglz5zk/lib/libsupes.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libaprepro_lib.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib
             /libchaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhb
             qmvfglz5zk/lib/libio_info_lib.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3
             w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIonit.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIotr.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libI
             ohb.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfgl
             z5zk/lib/libIogs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libIotm.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3
             w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIogn.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIovs.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIo
             null.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfg
             lz5zk/lib/libIocgns.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia
             5l4ff6tuhbqmvfglz5zk/lib/libIopg.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIoexnl.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIoex.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/
             libIoss.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/cgns-4.4.0-qqsq4cf3zxjoevrj3ydsw2jyjmwp6
             4w4/lib/libcgns.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libnemesis.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74
             waugyia5l4ff6tuhbqmvfglz5zk/lib/libexoIIv2for32.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libexodus_for
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libexodus.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lwx4p3phtd4bbyw3l
             h3z5vrpznkbnkkt/lib/libnetcdf.so /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-
             gik47dwadebn54fcq6xtculs23h2g7vt/lib/libpnetcdf.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libamesos2.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/li
             btacho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmv
             fglz5zk/lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74
             waugyia5l4ff6tuhbqmvfglz5zk/lib/libbelostpetra.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libbelosepetra
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff
             6tuhbqmvfglz5zk/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libifpack.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libzoltan2.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libp
             amgen_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6t
             uhbqmvfglz5zk/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w7
             4waugyia5l4ff6tuhbqmvfglz5zk/lib/libamesos.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libgaleri-xpetra.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libgaleri-epetra.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyi
             a5l4ff6tuhbqmvfglz5zk/lib/libaztecoo.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libxpetra-sup.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libxp
             etra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfg
             lz5zk/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wau
             gyia5l4ff6tuhbqmvfglz5zk/lib/libtpetraext.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtpetrainout.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib
             /libtpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkostsqr.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libepetra
             ext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfgl
             z5zk/lib/libtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyi
             a5l4ff6tuhbqmvfglz5zk/lib/libshards.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libzoltan.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/parmetis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusbu4m5d/lib/libparmetis
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/lib
             metis.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
             /lib/libz.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfg
             lz5zk/lib/libepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia
             5l4ff6tuhbqmvfglz5zk/lib/libminitensor.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsacado.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokk
             oskernels.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ec
             qslc2e/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff
             6tuhbqmvfglz5zk/lib/libteuchoskokkoscomm.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchoskokkoscomp
             at.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz
             5zk/lib/libteuchosremainder.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w7
             4waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosnumerics.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/lib/libopenbl
             as.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/l
             ib/libopenblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhb
             qmvfglz5zk/lib/libteuchoscomm.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3
             w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosparameterlist.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/li
             bteuchosparser.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff
             6tuhbqmvfglz5zk/lib/libteuchoscore.so.15.0 /projects/NT_Morph/spac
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
             15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkossimd.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/lib
             kokkosalgorithms.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libkokkoscontainers.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkoscore.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h/lib/libh
             wloc.so /usr/lib/x86_64-linux-gnu/libdl.a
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
             cc-11.4.0/openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j/bin/mpic+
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
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff
             6tuhbqmvfglz5zk/lib:/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qqsq4cf3zxjoevrj3ydsw2jyj
             mwp64w4/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/netcdf-c-4.9.2-lwx4p3phtd4bbyw3lh3z5vrpznkbn
             kkt/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs2
             3h2g7vt/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/parmetis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusbu4
             m5d/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib
             :/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib:/projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/lib:/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-
             2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h/lib /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-d
             evelop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoDataLayer.a /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/l
             ibPlatoInterface.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixql
             uyhdevh6d3ngza2/lib/libPlatoParser.a /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop
             -hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoExceptions.a /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPla
             toConsole.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh
             6d3ngza2/lib/libPlatoGeometryESP.a -locsm -legads -locsm util/libA
             nalyze_UnitTestUtils.so ../src/libanalyze.so BamG/libBamGlib.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/l
             ibPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixql
             uyhdevh6d3ngza2/lib/libPlatoInterface.a /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-deve
             lop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoParser.a /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/platoengine-develop-hcerw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlat
             oExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/platoengine-develop-hcerw2mzx2qltixqluyhde
             vh6d3ngza2/lib/libPlatoConsole.a /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hce
             rw2mzx2qltixqluyhdevh6d3ngza2/lib/libPlatoGeometryESP.a -locsm -le
             gads -locsm -legads /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tu
             hbqmvfglz5zk/lib/libmuelu-adapters.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libmuelu.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libpercept.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libstk_balance_lib.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_tools_lib.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/li
             b/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w7
             4waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_io_util.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_io.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/li
             b/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5
             l4ff6tuhbqmvfglz5zk/lib/libstk_transfer.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_search.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/li
             bstk_topology.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6
             tuhbqmvfglz5zk/lib/libstk_expreval.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_math.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_co
             upling.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmv
             fglz5zk/lib/libstk_util_command_line.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_diag.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/li
             bstk_util_registry.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5
             l4ff6tuhbqmvfglz5zk/lib/libstk_util_env.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libstk_util_parallel.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk
             /lib/libstk_util_util.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugy
             ia5l4ff6tuhbqmvfglz5zk/lib/libintrepid2.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libintrepid.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libi
             fpack2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmv
             fglz5zk/lib/libanasazitpetra.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w
             74waugyia5l4ff6tuhbqmvfglz5zk/lib/libModeLaplace.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libanasaziep
             etra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfg
             lz5zk/lib/libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyi
             a5l4ff6tuhbqmvfglz5zk/lib/libmapvarlib.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsuplib_cpp.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/lib
             suplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbq
             mvfglz5zk/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wau
             gyia5l4ff6tuhbqmvfglz5zk/lib/libsupes.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libaprepro_lib.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/lib
             chaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvf
             glz5zk/lib/libio_info_lib.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libIonit.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIotr.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIohb.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk
             /lib/libIogs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6t
             uhbqmvfglz5zk/lib/libIotm.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libIogn.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIovs.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIonull
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libIocgns.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4f
             f6tuhbqmvfglz5zk/lib/libIopg.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w
             74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIoexnl.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libIoex.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libI
             oss.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/cgns-4.4.0-qqsq4cf3zxjoevrj3ydsw2jyjmwp64w4/
             lib/libcgns.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmv
             fglz5zk/lib/libnemesis.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waug
             yia5l4ff6tuhbqmvfglz5zk/lib/libexoIIv2for32.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libexodus_for.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/li
             b/libexodus.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lwx4p3phtd4bbyw3lh3z5
             vrpznkbnkkt/lib/libnetcdf.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gik4
             7dwadebn54fcq6xtculs23h2g7vt/lib/libpnetcdf.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libamesos2.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtac
             ho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz
             5zk/lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waug
             yia5l4ff6tuhbqmvfglz5zk/lib/libbelostpetra.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libbelosepetra.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/li
             b/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugy
             ia5l4ff6tuhbqmvfglz5zk/lib/libifpack.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libzoltan2.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libpamge
             n_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbq
             mvfglz5zk/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wau
             gyia5l4ff6tuhbqmvfglz5zk/lib/libamesos.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libgaleri-xpetra.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/
             libgaleri-epetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libaztecoo.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libxpetra-sup.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libxpetra
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia
             5l4ff6tuhbqmvfglz5zk/lib/libtpetraext.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libtpetrainout.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/lib
             tpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmv
             fglz5zk/lib/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w
             74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkostsqr.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libepetraext.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk
             /lib/libtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4
             ff6tuhbqmvfglz5zk/lib/libshards.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libzoltan.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/p
             armetis-4.0.3-f6y7wwd2k3tgzh4l2udo2cvxusbu4m5d/lib/libparmetis.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/libmeti
             s.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib
             /libz.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5z
             k/lib/libepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4f
             f6tuhbqmvfglz5zk/lib/libminitensor.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libsacado.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkoske
             rnels.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc
             2e/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libteuchoskokkoscomm.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteuchoskokkoscompat.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/
             lib/libteuchosremainder.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74wau
             gyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosnumerics.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/lib/libopenblas.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/lib/l
             ibopenblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvf
             glz5zk/lib/libteuchoscomm.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74w
             augyia5l4ff6tuhbqmvfglz5zk/lib/libteuchosparameterlist.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libteu
             chosparser.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuh
             bqmvfglz5zk/lib/libteuchoscore.so.15.0 /projects/NT_Morph/spack/op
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
             .0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkossimd.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokk
             osalgorithms.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-p3w74waugyia5l4ff6t
             uhbqmvfglz5zk/lib/libkokkoscontainers.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-p3w74waugyia5l4ff6tuhbqmvfglz5zk/lib/libkokkoscore.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h/lib/libhwloc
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
  /tmp/hansen/spack-stage/spack-stage-platoanalyze-develop-awl442dojkd67loqhy65o5btbtf2nmhm/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-fy47pk5ddlfabxvxdjm7ednyycnkxjsz since platoanalyze-develop-awl442dojkd67loqhy65o5btbtf2nmhm failed
==> Error: morphormtests-main-fy47pk5ddlfabxvxdjm7ednyycnkxjsz: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.20 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.64 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.64 sec*proc (1 test)
small    =   1.42 sec*proc (4 tests)

Total Test time (real) =  15.07 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized 1 spec:
 -   lczgrhl  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   sz3cfmh      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   fjj2hdg          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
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
 -   nvq4ffj      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   ldhqn64          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  3vr2h6g          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  lmklavm          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   5jmj6lk          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   hqrjs5x              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   bkvficy              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mxqhcpk              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  oqjmiwt              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   dx3v4pr              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  5xwbn57                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  qxn5zdc                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ybsaybk                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  asi5tsv              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   oxgw35i              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5zuzt56              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  kbxbk6n              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   helvbu7      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  rrcs3br          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  kawncku          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  wi2qtne          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jqopxys              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tl7ewku          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  5diadtj          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  c2yvqbz              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  t7kjjrm              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rvu7aba          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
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
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-tl7ewkufp2tgtiva6cfrbnxjqvvdlwrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-kawnckumowop5iekfpimu2pczlhn3go3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-qxn5zdchspegtwjjdegcelw4khlqvqoy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-ybsaybkramfw4xnyytrby73yxhdd7gst
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-lmklavm2z76hufgds6gy3dk6ounebcxb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-5xwbn57p33mgp3di77eb2kv5v3swdujs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-jqopxysqva5ene6imf5cwttrh7qjcdzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf
==> Installing cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv [51/79]
==> No binary for cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv
  Stage: 49.16s.  Install: 1m 44.39s.  Post-install: 7.60s.  Total: 2m 41.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-wi2qtnev2lh36jb3rte6eeznqios7uq3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
==> Installing hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd [56/79]
==> No binary for hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 24.86s.  Build: 6.19s.  Install: 1.43s.  Post-install: 0.12s.  Total: 32.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd
==> Installing kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn [57/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn
  Stage: 2.04s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-ghbnl2u4b2jb6vu2tpziunhivt7p5eik
==> Installing pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty [62/79]
==> No binary for pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 38.50s.  Build: 1m 7.40s.  Install: 6.60s.  Post-install: 0.11s.  Total: 1m 53.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-c2yvqbzp7s726umwzyeias2jhearrur5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-rvu7abasb4xnur3423au3ipex63dmcbe
==> Installing openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw [67/79]
==> No binary for openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw
  Stage: 4.18s.  Autoreconf: 0.00s.  Configure: 2m 30.07s.  Build: 2m 24.57s.  Install: 25.71s.  Post-install: 0.51s.  Total: 5m 25.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-5diadtj3ruapxqq5nhjobbhe3v5esbdq
==> Installing amgx-2.3.0-ldhqn64pwye52m2bopabxryjh5rjpdb7 [69/79]
==> No binary for amgx-2.3.0-ldhqn64pwye52m2bopabxryjh5rjpdb7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-ldhqn64pwye52m2bopabxryjh5rjpdb7
  Stage: 1.15s.  Cmake: 4.76s.  Build: 5m 20.19s.  Install: 3.96s.  Post-install: 4.51s.  Total: 5m 34.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-ldhqn64pwye52m2bopabxryjh5rjpdb7
==> Installing parallel-netcdf-1.12.3-oxgw35id25wu2wlcagbgq56judx3xrjj [70/79]
==> No binary for parallel-netcdf-1.12.3-oxgw35id25wu2wlcagbgq56judx3xrjj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-oxgw35id25wu2wlcagbgq56judx3xrjj
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.55s.  Build: 35.11s.  Install: 1.61s.  Post-install: 0.07s.  Total: 1m 8.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-oxgw35id25wu2wlcagbgq56judx3xrjj
==> Installing hdf5-1.12.2-sz3cfmh36hfuhkrazjuvyyjy4ytxmkjm [71/79]
==> No binary for hdf5-1.12.2-sz3cfmh36hfuhkrazjuvyyjy4ytxmkjm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-sz3cfmh36hfuhkrazjuvyyjy4ytxmkjm
  Stage: 0.28s.  Cmake: 29.55s.  Build: 24.88s.  Install: 0.83s.  Post-install: 0.39s.  Total: 56.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-sz3cfmh36hfuhkrazjuvyyjy4ytxmkjm
==> Installing parmetis-4.0.3-5zuzt567kx57rymrgplfg2hz2qlctj6z [72/79]
==> No binary for parmetis-4.0.3-5zuzt567kx57rymrgplfg2hz2qlctj6z found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-5zuzt567kx57rymrgplfg2hz2qlctj6z
  Stage: 0.12s.  Cmake: 0.77s.  Build: 1.46s.  Install: 0.16s.  Post-install: 0.05s.  Total: 2.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-5zuzt567kx57rymrgplfg2hz2qlctj6z
==> Installing matio-1.5.26-mxqhcpkqzgmpghd6ab5csphltktctygc [73/79]
==> No binary for matio-1.5.26-mxqhcpkqzgmpghd6ab5csphltktctygc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-mxqhcpkqzgmpghd6ab5csphltktctygc
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 10.70s.  Build: 15.43s.  Install: 0.35s.  Post-install: 0.05s.  Total: 26.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-mxqhcpkqzgmpghd6ab5csphltktctygc
==> Installing netcdf-c-4.9.2-dx3v4pr5ro44kfqoy37c5om472fefitw [74/79]
==> No binary for netcdf-c-4.9.2-dx3v4pr5ro44kfqoy37c5om472fefitw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-dx3v4pr5ro44kfqoy37c5om472fefitw
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 30.16s.  Build: 15.21s.  Install: 1.99s.  Post-install: 0.06s.  Total: 47.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dx3v4pr5ro44kfqoy37c5om472fefitw
==> Installing cgns-4.4.0-hqrjs5xofwh6l3mf2gxajtpdol5vt5iq [75/79]
==> No binary for cgns-4.4.0-hqrjs5xofwh6l3mf2gxajtpdol5vt5iq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-hqrjs5xofwh6l3mf2gxajtpdol5vt5iq
  Stage: 0.07s.  Cmake: 2.51s.  Build: 26.80s.  Install: 0.33s.  Post-install: 0.06s.  Total: 29.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-hqrjs5xofwh6l3mf2gxajtpdol5vt5iq
==> Installing trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k [76/79]
==> No binary for trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k
  Stage: 2.75s.  Cmake: 44.84s.  Build: 33m 3.15s.  Install: 6.59s.  Post-install: 4.48s.  Total: 34m 2.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k
==> Installing platoengine-develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup [77/79]
==> No binary for platoengine-develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup
  Stage: 0.00s.  Cmake: 10.53s.  Build: 4m 58.40s.  Install: 1.30s.  Post-install: 1.10s.  Total: 5m 11.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup
==> Installing platoanalyze-develop-nvq4ffjmivgezvo7mp5dkq53sjqtnms3 [78/79]
==> No binary for platoanalyze-develop-nvq4ffjmivgezvo7mp5dkq53sjqtnms3 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

93 errors found in build log:
     31725    cd /projects/NT_Morph/analyze/build && /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-gh
              bnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_depends "Unix M
              akefiles" /projects/NT_Morph/analyze /projects/NT_Morph/analyze /
              projects/NT_Morph/analyze/build /projects/NT_Morph/analyze/build 
              /projects/NT_Morph/analyze/build/CMakeFiles/analyze_MPMD.dir/Depe
              ndInfo.cmake "--color="
     31726    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     31727    make  -f CMakeFiles/analyze_MPMD.dir/build.make CMakeFiles/analyz
              e_MPMD.dir/build
     31728    make[2]: Entering directory '/projects/NT_Morph/analyze/build'
     31729    [ 94%] Building CXX object CMakeFiles/analyze_MPMD.dir/src/Analyz
              e_MPMD.cpp.o
     31730    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw/bin/mpi
              c++ -DBOOST_NO_AUTO_PTR=1 -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_
              SERIALIZATION_NO_LIB -DH5_BUILT_AS_DYNAMIC_LIB -DHAVE_AMGX -DKOKK
              OS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_E
              LLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPE
              RBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -D
              PLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -D_FILE_OFFSET_BITS=
              64 -D_GNU_SOURCE -D_LARGEFILE64_SOURCE -D_LARGEFILE_SOURCE -D_POS
              IX_C_SOURCE=200809L -I/projects/NT_Morph/analyze/src -I/projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /platoengine-develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup/include -I/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxhw/include -I/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3oudupw/include/
              python3.11 -I/projects/NT_Morph/analyze/build/src -I/projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/am
              gx-2.3.0-ldhqn64pwye52m2bopabxryjh5rjpdb7/include -isystem /proje
              cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
              .4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/include -is
              ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/hdf5-1.12.2-sz3cfmh36hfuhkrazjuvyyjy4ytxmkjm/inc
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
              u22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5aww
              aaszs4qi6odl4/include -isystem /projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6h
              dauimehvzz5a3ecqslc2e/include -isystem /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
              5zuzt567kx57rymrgplfg2hz2qlctj6z/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib
              -1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/include -isystem /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/netcdf-c-4.9.2-dx3v4pr5ro44kfqoy37c5om472fefitw/include -isyst
              em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/parallel-netcdf-1.12.3-oxgw35id25wu2wlcagbgq56judx3
              xrjj/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-hqrjs5xofwh6l3mf2gxaj
              tpdol5vt5iq/include -march=skylake-avx512 -mtune=skylake-avx512  
              -extended-lambda -Wext-lambda-captures-this -arch=sm_86    -Xcuda
              fe --diag_suppress=esa_on_defaulted_function_ignored -O2 -g -DNDE
              BUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda 
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT CMakeFiles/analyze
              _MPMD.dir/src/Analyze_MPMD.cpp.o -MF CMakeFiles/analyze_MPMD.dir/
              src/Analyze_MPMD.cpp.o.d -o CMakeFiles/analyze_MPMD.dir/src/Analy
              ze_MPMD.cpp.o -c /projects/NT_Morph/analyze/src/Analyze_MPMD.cpp
  >> 31731    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(241):
               error: namespace "Plato" has no member "Hex8"
     31732    
  >> 31733    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(164): error
              : name followed by "::" must be a class or namespace name
     31734              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31735    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31736    
  >> 31737    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(164): error
              : name followed by "::" must be a class or namespace name
     31738              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31739    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31740    
  >> 31741    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(166): error
              : name followed by "::" must be a class or namespace name
     31742              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31743    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31744    
  >> 31745    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(188): error
              : name followed by "::" must be a class or namespace name
     31746              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31747    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31748    
  >> 31749    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(189): error
              : name followed by "::" must be a class or namespace name
     31750              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31751    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31752    
  >> 31753    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(190): error
              : name followed by "::" must be a class or namespace name
     31754              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31755    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31756    
  >> 31757    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(310): error
              : name followed by "::" must be a class or namespace name
     31758              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31759    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31760    
  >> 31761    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(311): error
              : name followed by "::" must be a class or namespace name
     31762              detected during instantiation of class "Plato::Geometry
              ::GetBasis<ElementT, ScalarT> [with ElementT=<error-type>, Scalar
              T=Plato::Scalar]"
     31763    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(242):
               here
     31764    
  >> 31765    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(245):
               error: name followed by "::" must be a class or namespace name
     31766    
  >> 31767    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(254):
               error: name followed by "::" must be a class or namespace name
     31768    
  >> 31769    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(255):
               error: name followed by "::" must be a class or namespace name
     31770    
  >> 31771    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(258):
               error: name followed by "::" must be a class or namespace name
     31772    
  >> 31773    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(260):
               error: name followed by "::" must be a class or namespace name
     31774    
  >> 31775    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(260):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31776                argument types are: (<error-type>)
     31777                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31778    
  >> 31779    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(261):
               error: name followed by "::" must be a class or namespace name
     31780    
  >> 31781    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(263):
               error: name followed by "::" must be a class or namespace name
     31782    
  >> 31783    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(263):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31784                argument types are: (<error-type>)
     31785                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31786    
  >> 31787    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(264):
               error: name followed by "::" must be a class or namespace name
     31788    
  >> 31789    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(268):
               error: name followed by "::" must be a class or namespace name
     31790    
  >> 31791    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(268):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31792                argument types are: (<error-type>)
     31793                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31794    
  >> 31795    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(269):
               error: name followed by "::" must be a class or namespace name
     31796    
  >> 31797    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(271):
               error: name followed by "::" must be a class or namespace name
     31798    
  >> 31799    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(271):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31800                argument types are: (<error-type>)
     31801                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31802    
  >> 31803    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(277):
               error: name followed by "::" must be a class or namespace name
     31804    
  >> 31805    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(292):
               error: name followed by "::" must be a class or namespace name
     31806    
  >> 31807    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(330):
               error: namespace "Plato" has no member "Quad4"
     31808    
  >> 31809    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(334):
               error: name followed by "::" must be a class or namespace name
     31810    
  >> 31811    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(343):
               error: name followed by "::" must be a class or namespace name
     31812    
  >> 31813    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(344):
               error: name followed by "::" must be a class or namespace name
     31814    
  >> 31815    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(347):
               error: name followed by "::" must be a class or namespace name
     31816    
  >> 31817    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(349):
               error: name followed by "::" must be a class or namespace name
     31818    
  >> 31819    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(349):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31820                argument types are: (<error-type>)
     31821                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31822    
  >> 31823    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(350):
               error: name followed by "::" must be a class or namespace name
     31824    
  >> 31825    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(352):
               error: name followed by "::" must be a class or namespace name
     31826    
  >> 31827    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(352):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31828                argument types are: (<error-type>)
     31829                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31830    
  >> 31831    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(353):
               error: name followed by "::" must be a class or namespace name
     31832    
  >> 31833    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(357):
               error: name followed by "::" must be a class or namespace name
     31834    
  >> 31835    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(357):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31836                argument types are: (<error-type>)
     31837                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31838    
  >> 31839    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(358):
               error: name followed by "::" must be a class or namespace name
     31840    
  >> 31841    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(360):
               error: name followed by "::" must be a class or namespace name
     31842    
  >> 31843    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(360):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31844                argument types are: (<error-type>)
     31845                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31846    
  >> 31847    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(366):
               error: name followed by "::" must be a class or namespace name
     31848    
  >> 31849    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(380):
               error: name followed by "::" must be a class or namespace name
     31850    
  >> 31851    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(421):
               error: namespace "Plato" has no member "Hex27"
     31852    
  >> 31853    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(425):
               error: name followed by "::" must be a class or namespace name
     31854    
  >> 31855    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(434):
               error: name followed by "::" must be a class or namespace name
     31856    
  >> 31857    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(435):
               error: name followed by "::" must be a class or namespace name
     31858    
  >> 31859    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(438):
               error: name followed by "::" must be a class or namespace name
     31860    
  >> 31861    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(440):
               error: name followed by "::" must be a class or namespace name
     31862    
  >> 31863    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(440):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31864                argument types are: (<error-type>)
     31865                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31866    
  >> 31867    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(441):
               error: name followed by "::" must be a class or namespace name
     31868    
  >> 31869    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(443):
               error: name followed by "::" must be a class or namespace name
     31870    
  >> 31871    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(443):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31872                argument types are: (<error-type>)
     31873                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31874    
  >> 31875    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(444):
               error: name followed by "::" must be a class or namespace name
     31876    
  >> 31877    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(448):
               error: name followed by "::" must be a class or namespace name
     31878    
  >> 31879    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(448):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::OrdinalT
              ype *, Properties=<Plato::MemSpace>]" matches the argument list
     31880                argument types are: (<error-type>)
     31881                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31882    
  >> 31883    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(449):
               error: name followed by "::" must be a class or namespace name
     31884    
  >> 31885    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(451):
               error: name followed by "::" must be a class or namespace name
     31886    
  >> 31887    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(451):
               error: no instance of overloaded function "Kokkos::View<DataType
              , Properties...>::operator() [with DataType=const Plato::Scalar *
              , Properties=<Plato::MemSpace>]" matches the argument list
     31888                argument types are: (<error-type>)
     31889                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31890    
  >> 31891    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(457):
               error: name followed by "::" must be a class or namespace name
     31892    
  >> 31893    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(479):
               error: name followed by "::" must be a class or namespace name
     31894    
     31895    make  -f CMakeFiles/PlatoPython.dir/build.make CMakeFiles/PlatoPy
              thon.dir/depend
     31896    make[2]: Entering directory '/projects/NT_Morph/analyze/build'
     31897    cd /projects/NT_Morph/analyze/build && /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.4-gh
              bnl2u4b2jb6vu2tpziunhivt7p5eik/bin/cmake -E cmake_depends "Unix M
              akefiles" /projects/NT_Morph/analyze /projects/NT_Morph/analyze /
              projects/NT_Morph/analyze/build /projects/NT_Morph/analyze/build 
              /projects/NT_Morph/analyze/build/CMakeFiles/PlatoPython.dir/Depen
              dInfo.cmake "--color="
  >> 31898    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(315): error
              : name followed by "::" must be a class or namespace name
     31899              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31900    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31901    
  >> 31902    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(316): error
              : name followed by "::" must be a class or namespace name
     31903              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31904    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31905    
  >> 31906    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(318): error
              : name followed by "::" must be a class or namespace name
     31907              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31908    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31909    
  >> 31910    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(318): error
              : no instance of overloaded function "Kokkos::View<DataType, Prop
              erties...>::operator() [with DataType=const Plato::OrdinalType *,
               Properties=<Plato::MemSpace>]" matches the argument list
     31911                argument types are: (<error-type>)
     31912                object type is: const Kokkos::View<const Plato::Ordin
              alType *, Plato::MemSpace>
     31913              detected during instantiation of "void Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::operator()(Plato::OrdinalType, Plat
              o::Array<ElementT::mNumSpatialDims, ScalarT>, Plato::Array<Elemen
              tT::mNumNodesPerCell, ScalarT> &) const [with ElementT=<error-typ
              e>, ScalarT=Plato::Scalar]"
     31914    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31915    
  >> 31916    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(193): error
              : name followed by "::" must be a class or namespace name
     31917              detected during:
     31918                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31919    (321): here
     31920                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31921    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31922    
  >> 31923    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(195): error
              : name followed by "::" must be a class or namespace name
     31924              detected during:
     31925                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31926    (321): here
     31927                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31928    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31929    
  >> 31930    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(195): error
              : name followed by "::" must be a class or namespace name
     31931              detected during:
     31932                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31933    (321): here
     31934                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31935    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31936    
  >> 31937    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(169): error
              : name followed by "::" must be a class or namespace name
     31938              detected during:
     31939                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31940    (196): here
     31941                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31942    (321): here
     31943                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31944    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31945    
  >> 31946    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(169): error
              : name followed by "::" must be a class or namespace name
     31947              detected during:
     31948                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31949    (196): here
     31950                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31951    (321): here
     31952                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31953    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31954    
  >> 31955    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(170): error
              : name followed by "::" must be a class or namespace name
     31956              detected during:
     31957                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31958    (196): here
     31959                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31960    (321): here
     31961                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31962    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31963    
  >> 31964    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(172): error
              : name followed by "::" must be a class or namespace name
     31965              detected during:
     31966                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31967    (196): here
     31968                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31969    (321): here
     31970                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31971    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31972    
  >> 31973    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(174): error
              : name followed by "::" must be a class or namespace name
     31974              detected during:
     31975                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31976    (196): here
     31977                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31978    (321): here
     31979                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31980    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31981    
  >> 31982    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(174): error
              : no instance of overloaded function "Kokkos::View<DataType, Prop
              erties...>::operator() [with DataType=const Plato::Scalar *, Prop
              erties=<Plato::MemSpace>]" matches the argument list
     31983                argument types are: (<error-type>)
     31984                object type is: const Kokkos::View<const Plato::Scala
              r *, Plato::MemSpace>
     31985              detected during:
     31986                instantiation of "Plato::Matrix<ElementT::mNumNodesPe
              rCell, ElementT::mNumSpatialDims, Plato::Scalar> Plato::Geometry:
              :GetBasis<ElementT, ScalarT>::getNodeLocations(const Plato::Array
              <ElementT::mNumNodesPerCell, Plato::OrdinalType> &) const [with E
              lementT=<error-type>, ScalarT=Plato::Scalar]"
     31987    (196): here
     31988                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31989    (321): here
     31990                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31991    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31992    
  >> 31993    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(198): error
              : name followed by "::" must be a class or namespace name
     31994              detected during:
     31995                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     31996    (321): here
     31997                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     31998    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     31999    
  >> 32000    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(201): error
              : name followed by "::" must be a class or namespace name
     32001              detected during:
     32002                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32003    (321): here
     32004                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32005    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32006    
     32007    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32008    make  -f CMakeFiles/PlatoPython.dir/build.make CMakeFiles/PlatoPy
              thon.dir/build
  >> 32009    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(202): error
              : name followed by "::" must be a class or namespace name
     32010              detected during:
     32011                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32012    (321): here
     32013                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32014    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32015    
  >> 32016    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(205): error
              : name followed by "::" must be a class or namespace name
     32017              detected during:
     32018                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32019    (321): here
     32020                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32021    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32022    
  >> 32023    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(213): error
              : name followed by "::" must be a class or namespace name
     32024              detected during:
     32025                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32026    (321): here
     32027                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32028    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32029    
     32030    make[2]: Entering directory '/projects/NT_Morph/analyze/build'
  >> 32031    /projects/NT_Morph/analyze/src/ElementBase.hpp(17): error: name f
              ollowed by "::" must be a class or namespace name
     32032              detected during:
     32033                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32034    (21): here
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
  >> 32042    /projects/NT_Morph/analyze/src/ElementBase.hpp(18): error: name f
              ollowed by "::" must be a class or namespace name
     32043              detected during:
     32044                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32045    (47): here
     32046                instantiation of class "Plato::ElementBase<ElementTyp
              e> [with ElementType=<error-type>]"
     32047    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(221): here
     32048                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32049    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(321): here
     32050                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32051    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32052    
  >> 32053    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(222): error
              : no instance of overloaded function "Plato::invert" matches the 
              argument list
     32054                argument types are: (<error-type>)
     32055              detected during:
     32056                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32057    (321): here
     32058                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32059    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32060    
  >> 32061    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(225): error
              : name followed by "::" must be a class or namespace name
     32062              detected during:
     32063                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32064    (321): here
     32065                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32066    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32067    
     32068    [ 94%] Building CXX object CMakeFiles/PlatoPython.dir/src/PlatoPy
              thonModule.cpp.o
  >> 32069    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(227): error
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
  >> 32076    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(233): error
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
     32083    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw/bin/mpi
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
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hel
              vbu72cd5tzmgjv5ybcg6nlrwzfkup/include -I/projects/NT_Morph/analyz
              e/build/src -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/amgx-2.3.0-ldhqn64pwye52m2bopabxryjh5rjp
              db7/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrc
              n4tygats6lm2b3k/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-sz3cfmh36
              hfuhkrazjuvyyjy4ytxmkjm/include -isystem /projects/NT_Morph/spack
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
              -0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/include -isystem /projec
              ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
              4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include -isystem
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/parmetis-4.0.3-5zuzt567kx57rymrgplfg2hz2qlctj6z/inclu
              de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx
              6/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dx3v4pr5ro44kfqoy37c
              5om472fefitw/include -isystem /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-o
              xgw35id25wu2wlcagbgq56judx3xrjj/include -isystem /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-
              4.4.0-hqrjs5xofwh6l3mf2gxajtpdol5vt5iq/include -march=skylake-avx
              512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures
              -this -arch=sm_86    -Xcudafe --diag_suppress=esa_on_defaulted_fu
              nction_ignored -O2 -g -DNDEBUG -fPIC -lmpi -march=skylake-avx512 
              -mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this
               -arch=sm_86 -MD -MT CMakeFiles/PlatoPython.dir/src/PlatoPythonMo
              dule.cpp.o -MF CMakeFiles/PlatoPython.dir/src/PlatoPythonModule.c
              pp.o.d -o CMakeFiles/PlatoPython.dir/src/PlatoPythonModule.cpp.o 
              -c /projects/NT_Morph/analyze/src/PlatoPythonModule.cpp
  >> 32084    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(236): error
              : name followed by "::" must be a class or namespace name
     32085              detected during:
     32086                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32087    (321): here
     32088                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32089    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32090    
  >> 32091    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(237): error
              : name followed by "::" must be a class or namespace name
     32092              detected during:
     32093                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32094    (321): here
     32095                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32096    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32097    
  >> 32098    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(240): error
              : name followed by "::" must be a class or namespace name
     32099              detected during:
     32100                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32101    (321): here
     32102                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32103    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32104    
  >> 32105    /projects/NT_Morph/analyze/src/Plato_MeshMapUtils.hpp(248): error
              : name followed by "::" must be a class or namespace name
     32106              detected during:
     32107                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::basis(const Plato::Array<ElementT::mNumSpatialDim
              s, ScalarT> &, const Plato::Array<ElementT::mNumNodesPerCell, Pla
              to::OrdinalType> &, Plato::Array<ElementT::mNumNodesPerCell, Scal
              arT> &) const [with ElementT=<error-type>, ScalarT=Plato::Scalar]
              "
     32108    (321): here
     32109                instantiation of "void Plato::Geometry::GetBasis<Elem
              entT, ScalarT>::operator()(Plato::OrdinalType, Plato::Array<Eleme
              ntT::mNumSpatialDims, ScalarT>, Plato::Array<ElementT::mNumNodesP
              erCell, ScalarT> &) const [with ElementT=<error-type>, ScalarT=Pl
              ato::Scalar]"
     32110    /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp(275):
               here
     32111    

     ...

     32114    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw/bin/mpi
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
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-ldhqn64pwye52m2
              bopabxryjh5rjpdb7/lib:/projects/NT_Morph/analyze/build/unit_tests
              /BamG:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k
              /lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
              lake/gcc-11.4.0/cgns-4.4.0-hqrjs5xofwh6l3mf2gxajtpdol5vt5iq/lib:/
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/netcdf-c-4.9.2-dx3v4pr5ro44kfqoy37c5om472fefitw/lib:/pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/parallel-netcdf-1.12.3-oxgw35id25wu2wlcagbgq56judx3xrjj/l
              ib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv/lib64:
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/parmetis-4.0.3-5zuzt567kx57rymrgplfg2hz2qlctj6z/lib:/p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib:/projec
              ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
              4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6/lib:/projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/op
              enblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/lib:/projects/NT_M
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
              -11.4.0/platoengine-develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup/lib/
              libPlatoDataLayer.a /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/platoengine-develop-helvbu72cd5tzm
              gjv5ybcg6nlrwzfkup/lib/libPlatoInterface.a /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine
              -develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup/lib/libPlatoParser.a /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/platoengine-develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup/lib
              /libPlatoExceptions.a /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/platoengine-develop-helvbu72cd5t
              zmgjv5ybcg6nlrwzfkup/lib/libPlatoConsole.a /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine
              -develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup/lib/libPlatoGeometryESP
              .a -locsm -legads -locsm util/libAnalyze_UnitTestUtils.so ../src/
              libanalyze.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/amgx-2.3.0-ldhqn64pwye52m2bopabxryjh5rjp
              db7/lib/libamgxsh.so BamG/libBamGlib.so /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-de
              velop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup/lib/libPlatoDataLayer.a /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/platoengine-develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup/lib
              /libPlatoInterface.a /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-helvbu72cd5tz
              mgjv5ybcg6nlrwzfkup/lib/libPlatoParser.a /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-d
              evelop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup/lib/libPlatoExceptions.a 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/platoengine-develop-helvbu72cd5tzmgjv5ybcg6nlrwzfkup/l
              ib/libPlatoConsole.a /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-helvbu72cd5tz
              mgjv5ybcg6nlrwzfkup/lib/libPlatoGeometryESP.a -locsm -legads -loc
              sm -legads /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6l
              m2b3k/lib/libmuelu-adapters.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5j
              mj6lkvkea65psrcn4tygats6lm2b3k/lib/libmuelu.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
              ilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libpercept.so.
              15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
              lake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/
              lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65
              psrcn4tygats6lm2b3k/lib/libstk_balance_lib.so.15.0 /projects/NT_M
              orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
              linos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libstk_tools_li
              b.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm
              2b3k/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
              .0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libstk_io_util.so.15.0 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/l
              ibstk_io.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4ty
              gats6lm2b3k/lib/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
              .0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libstk_transfer.so.15.0 /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/li
              bstk_search.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn
              4tygats6lm2b3k/lib/libstk_topology.so.15.0 /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
              .0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libstk_expreval.so.15.0
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/
              libstk_math.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn
              4tygats6lm2b3k/lib/libstk_coupling.so.15.0 /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
              .0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libstk_util_command_lin
              e.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm
              2b3k/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/sp
              ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj
              6lkvkea65psrcn4tygats6lm2b3k/lib/libstk_util_registry.so.15.0 /pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libs
              tk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn
              4tygats6lm2b3k/lib/libstk_util_parallel.so.15.0 /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
              os-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libstk_util_util.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3
              k/lib/libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
              ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea
              65psrcn4tygats6lm2b3k/lib/libintrepid.so.15.0 /projects/NT_Morph/
              spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
              -15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libifpack2.so.15.0 /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/li
              banasazitpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65ps
              rcn4tygats6lm2b3k/lib/libModeLaplace.so.15.0 /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
              15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libanasaziepetra.so.1
              5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/l
              ib/libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psr
              cn4tygats6lm2b3k/lib/libmapvarlib.so.15.0 /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
              0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libsuplib_cpp.so.15.0 /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/lib
              suplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4ty
              gats6lm2b3k/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/sp
              ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj
              6lkvkea65psrcn4tygats6lm2b3k/lib/libsupes.so.15.0 /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
              inos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libaprepro_lib.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3
              k/lib/libchaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65ps
              rcn4tygats6lm2b3k/lib/libio_info_lib.so.15.0 /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
              15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libIonit.so.15.0 /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libIo
              tr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6l
              m2b3k/lib/libIohb.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea6
              5psrcn4tygats6lm2b3k/lib/libIogs.so.15.0 /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
              .0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libIotm.so.15.0 /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libIogn.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k
              /lib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrc
              n4tygats6lm2b3k/lib/libIonull.so.15.0 /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
              5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libIocgns.so.15.0 /projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libIopg.so.
              15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
              lake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/
              lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psr
              cn4tygats6lm2b3k/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt
              /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5
              jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libIoss.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cg
              ns-4.4.0-hqrjs5xofwh6l3mf2gxajtpdol5vt5iq/lib/libcgns.so /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libnemesi
              s.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm
              2b3k/lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6
              lkvkea65psrcn4tygats6lm2b3k/lib/libexodus_for.so.15.0 /projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libexodus.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/netcdf-c-4.9.2-dx3v4pr5ro44kfqoy37c5om472fefitw/
              lib/libnetcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-oxgw35id25wu2w
              lcagbgq56judx3xrjj/lib/libpnetcdf.so /projects/NT_Morph/spack/opt
              /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5
              jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libamesos2.so.15.0 /projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libtacho.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k
              /lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvke
              a65psrcn4tygats6lm2b3k/lib/libbelostpetra.so.15.0 /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
              inos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libbelosepetra.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3
              k/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65ps
              rcn4tygats6lm2b3k/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5j
              mj6lkvkea65psrcn4tygats6lm2b3k/lib/libifpack.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
              rilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libzoltan2.so
              .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k
              /lib/libpamgen_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkv
              kea65psrcn4tygats6lm2b3k/lib/libpamgen.so.15.0 /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
              s-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libamesos.so.15.0 /
              projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
              cc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/li
              bgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65ps
              rcn4tygats6lm2b3k/lib/libgaleri-epetra.so.15.0 /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
              s-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libaztecoo.so.15.0 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/l
              ibxpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrc
              n4tygats6lm2b3k/lib/libxpetra.so.15.0 /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
              5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libtrilinosss.so.15.0 /proje
              cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
              .4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libtpet
              raext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygat
              s6lm2b3k/lib/libtpetrainout.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5j
              mj6lkvkea65psrcn4tygats6lm2b3k/lib/libtpetra.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
              rilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libtpetraclas
              sic.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6
              lm2b3k/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlc
              m4msq4xx3gyxp3vxhqjqnmv/lib64/libcusolver.so /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
              15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libepetraext.so.15.0 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/l
              ibtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4
              tygats6lm2b3k/lib/libshards.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5j
              mj6lkvkea65psrcn4tygats6lm2b3k/lib/libzoltan.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/p
              armetis-4.0.3-5zuzt567kx57rymrgplfg2hz2qlctj6z/lib/libparmetis.so
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/lib/libm
              etis.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx
              6/lib/libz.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygat
              s6lm2b3k/lib/libepetra.so.15.0 /projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lk
              vkea65psrcn4tygats6lm2b3k/lib/libminitensor.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
              ilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libsacado.so.1
              5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/l
              ib/libkokkoskernels.so.15.0 /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdau
              imehvzz5a3ecqslc2e/lib/libmetis.so /projects/NT_Morph/spack/opt/s
              pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jm
              j6lkvkea65psrcn4tygats6lm2b3k/lib/libteuchoskokkoscomm.so.15.0 /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/lib
              teuchoskokkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvke
              a65psrcn4tygats6lm2b3k/lib/libteuchosremainder.so.15.0 /projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libteuchosn
              umerics.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
              .04-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaas
              zs4qi6odl4/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvb
              e7lno5n5awwaaszs4qi6odl4/lib/libopenblas.so /projects/NT_Morph/sp
              ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
              5.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libteuchoscomm.so.15.0
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/
              libteuchosparameterlist.so.15.0 /projects/NT_Morph/spack/opt/spac
              k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6l
              kvkea65psrcn4tygats6lm2b3k/lib/libteuchosparser.so.15.0 /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libteuchos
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
              adelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b
              3k/lib/libkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/l
              inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvk
              ea65psrcn4tygats6lm2b3k/lib/libkokkosalgorithms.so.15.0 /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/trilinos-15.0.0-5jmj6lkvkea65psrcn4tygats6lm2b3k/lib/libkokkosc
              ontainers.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvkea65psrcn4t
              ygats6lm2b3k/lib/libkokkoscore.so.15.0 /projects/NT_Morph/spack/o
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
     32115    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32116    [ 94%] Built target CriterionStateResponseUnitTests
     32117    [ 94%] Building CXX object unit_tests/CMakeFiles/AnalyzeAppIntxTe
              sts.dir/PlatoUnitTestMain.cpp.o
     32118    cd /projects/NT_Morph/analyze/build/unit_tests && /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/open
              mpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw/bin/mpic++ -DBOOST_NO_
              AUTO_PTR=1 -DH5_BUILT_AS_DYNAMIC_LIB -DHAVE_AMGX -DKOKKOS_DEPENDE
              NCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_ELLIPTIC -D
              PLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DP
              LATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -DPLATO_PARA
              BOLIC -DPLATO_TACHO -DPLATO_TPETRA -D_FILE_OFFSET_BITS=64 -D_GNU_
              SOURCE -D_LARGEFILE64_SOURCE -D_LARGEFILE_SOURCE -D_POSIX_C_SOURC
              E=200809L -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/esp-121Lin-g7m64xtaeyxczaaj2mcq4wrwqqrwkxh
              w/include -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/python-3.11.7-oo2tcq42cgrwknpvtabkybr4g3ou
              dupw/include/python3.11 -I/projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-helvbu72
              cd5tzmgjv5ybcg6nlrwzfkup/include -I/projects/NT_Morph/analyze/src
               -I/projects/NT_Morph/analyze/unit_tests/BamG -I/projects/NT_Morp
              h/analyze/build/src -I/projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-ldhqn64pwye52m2bopabx
              ryjh5rjpdb7/include -isystem /projects/NT_Morph/spack/opt/spack/l
              inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5jmj6lkvk
              ea65psrcn4tygats6lm2b3k/include -isystem /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-s
              z3cfmh36hfuhkrazjuvyyjy4ytxmkjm/include -isystem /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
              -1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i/include -isystem /projec
              ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
              4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include -isystem
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/arborx-v1.1-3vr2h6g3djulwrcnuwduug24xcqvwb42/include/
              details -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vx
              hqjqnmv/targets/x86_64-linux/include -isystem /projects/NT_Morph/
              spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.
              9.1-3zf72dakobytazzhc53s54z637rcqlcd/include -isystem /projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4/include -isystem
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/metis-5.1.0-oqjmiwtqm6hdauimehvzz5a3ecqslc2e/include 
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
              cadelake/gcc-11.4.0/parmetis-4.0.3-5zuzt567kx57rymrgplfg2hz2qlctj
              6z/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4
              ornzlnmx6/include -isystem /projects/NT_Morph/spack/opt/spack/lin
              ux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dx3v4pr5ro44
              kfqoy37c5om472fefitw/include -isystem /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-
              1.12.3-oxgw35id25wu2wlcagbgq56judx3xrjj/include -isystem /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/cgns-4.4.0-hqrjs5xofwh6l3mf2gxajtpdol5vt5iq/include -march=sky
              lake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-
              captures-this -arch=sm_86    -Xcudafe --diag_suppress=esa_on_defa
              ulted_function_ignored -O2 -g -DNDEBUG -march=skylake-avx512 -mtu
              ne=skylake-avx512 -extended-lambda -Wext-lambda-captures-this -ar
              ch=sm_86 -MD -MT unit_tests/CMakeFiles/AnalyzeAppIntxTests.dir/Pl
              atoUnitTestMain.cpp.o -MF CMakeFiles/AnalyzeAppIntxTests.dir/Plat
              oUnitTestMain.cpp.o.d -o CMakeFiles/AnalyzeAppIntxTests.dir/Plato
              UnitTestMain.cpp.o -c /projects/NT_Morph/analyze/unit_tests/Plato
              UnitTestMain.cpp
     32119    90 errors detected in the compilation of "/projects/NT_Morph/anal
              yze/unit_tests/PlatoMeshMapTests.cpp".
  >> 32120    make[2]: *** [unit_tests/CMakeFiles/MeshMapUnitTests.dir/build.ma
              ke:79: unit_tests/CMakeFiles/MeshMapUnitTests.dir/PlatoMeshMapTes
              ts.cpp.o] Error 1
     32121    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 32122    make[1]: *** [CMakeFiles/Makefile2:2078: unit_tests/CMakeFiles/Me
              shMapUnitTests.dir/all] Error 2
     32123    make[1]: *** Waiting for unfinished jobs....
     32124    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32125    [ 94%] Built target AugLagStressCriterionUnitTests
     32126    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32127    [ 94%] Built target AugLagStressUnitTests
     32128    [ 94%] Linking CXX executable SolverInterfaceUnitTests

     ...

     32175    [ 99%] Built target ThermoelastostaticTotalLagrangianUnitTests
     32176    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32177    [ 99%] Built target TachoSolverUnitTests
     32178    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     32179    [ 99%] Built target HelmholtzFilterUnitTests
     32180    make[1]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 32181    make: *** [Makefile:149: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoanalyze-develop-nvq4ffjmivgezvo7mp5dkq53sjqtnms3/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-lczgrhljzoj5cb5olcrq73j7dst7l6mw since platoanalyze-develop-nvq4ffjmivgezvo7mp5dkq53sjqtnms3 failed
==> Error: morphormtests-main-lczgrhljzoj5cb5olcrq73j7dst7l6mw: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.22 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.15 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.25 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.15 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.15 sec*proc (1 test)
small    =   1.63 sec*proc (4 tests)

Total Test time (real) =  15.80 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
