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
==> Concretized morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk
 -   ibjoh3t  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   l2r2vbh      ^cmake@3.29.2%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   dbqqynx          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   qqpf43o              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t4d266j                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u35z4sn              ^openssl@3.3.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   wcyqkpx              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   m4g3qrg                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   olbnf5d          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   taq6ejm          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xhq2bpu      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lb4yh4z          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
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
 -   ijjlbva      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   2hc6niw      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   it6xvfm          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   p63yera          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   2u5nffz          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   qzfldla              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   wc7gabu              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   z2dz7db              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   abcoq65              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   54uw5gv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ukpxzrt                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   kfiohf4                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   asi5tsv              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   gik47dw              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ueiorku              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   kbxbk6n              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   vnqt63p      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   rrcs3br          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   okjbtpe          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   ku62h5x          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bj3irqu              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7cuuyik          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   asjk5tl          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   dkbwhiv              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   t7kjjrm              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ckb54ih          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   2cx3vi6              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   jmnj4yl                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   njjj7fq              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   3lyy27d                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   6zs5ew2                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3owxawm                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   eaw7ncs                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   6evgdui                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   4kd5nun                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   zyighpt              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   7dh2qx6              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc [2/91]
==> No binary for gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.05s.  Total: 0.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
==> Installing boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i [3/91]
==> No binary for boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
  Stage: 40.36s.  Install: 1m 3.64s.  Post-install: 2.59s.  Total: 1m 46.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
==> Installing ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 [4/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
  Stage: 0.33s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
==> Installing gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n [5/91]
==> No binary for gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
  Stage: 0.53s.  Install: 18.04s.  Post-install: 0.01s.  Total: 18.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
==> Installing berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj [6/91]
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
  Stage: 1.41s.  Autoreconf: 0.00s.  Configure: 22.56s.  Build: 5.64s.  Install: 0.83s.  Post-install: 0.03s.  Total: 30.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
==> Installing xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f [7/91]
==> No binary for xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
  Stage: 8.00s.  Autoreconf: 0.00s.  Configure: 13.86s.  Build: 3.70s.  Install: 2.62s.  Post-install: 0.06s.  Total: 28.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
==> Installing zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i [8/91]
==> No binary for zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
  Stage: 1.99s.  Autoreconf: 0.00s.  Configure: 4.84s.  Build: 1.00s.  Install: 0.12s.  Post-install: 0.01s.  Total: 8.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
==> Installing numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq [9/91]
==> No binary for numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 8.10s.  Build: 0.18s.  Install: 1.16s.  Post-install: 0.03s.  Total: 10.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
==> Installing pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk [10/91]
==> No binary for pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
  Stage: 1.24s.  Autoreconf: 0.00s.  Configure: 5.23s.  Build: 1.30s.  Install: 0.42s.  Post-install: 0.02s.  Total: 8.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
==> Installing util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 [11/91]
==> No binary for util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 2.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
==> Installing libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz [12/91]
==> No binary for libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
  Stage: 1.69s.  Autoreconf: 0.00s.  Configure: 8.70s.  Build: 1.28s.  Install: 0.49s.  Post-install: 0.01s.  Total: 12.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
==> Installing zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6 [13/91]
==> No binary for zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6 found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
  Stage: 1.24s.  Edit: 0.74s.  Build: 0.53s.  Install: 0.15s.  Post-install: 0.01s.  Total: 2.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
==> Installing lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py [14/91]
==> No binary for lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
  Stage: 0.59s.  Edit: 0.00s.  Build: 1.47s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
==> Installing zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 [15/91]
==> No binary for zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
  Stage: 1.89s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.21s.  Post-install: 0.02s.  Total: 15.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
==> Installing pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn [16/91]
==> No binary for pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
  Stage: 1.94s.  Autoreconf: 0.00s.  Configure: 7.29s.  Build: 12.63s.  Install: 0.99s.  Post-install: 0.05s.  Total: 22.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
==> Installing libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 [17/91]
==> No binary for libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 7.66s.  Build: 0.85s.  Install: 0.23s.  Post-install: 0.01s.  Total: 9.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
==> Installing libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk [18/91]
==> No binary for libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 22.29s.  Build: 7.91s.  Install: 1.35s.  Post-install: 0.04s.  Total: 32.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
==> Installing re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g [19/91]
==> No binary for re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
  Stage: 0.64s.  Configure: 8.35s.  Build: 6.79s.  Install: 0.18s.  Post-install: 0.04s.  Total: 16.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
==> Installing libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta [20/91]
==> No binary for libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 6.83s.  Build: 0.79s.  Install: 0.35s.  Post-install: 0.02s.  Total: 8.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
==> Installing findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour [21/91]
==> No binary for findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 1m 1.40s.  Build: 3.54s.  Install: 1.76s.  Post-install: 0.03s.  Total: 1m 7.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
==> Installing pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk [22/91]
==> No binary for pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
  Stage: 1.73s.  Edit: 0.00s.  Build: 1.23s.  Install: 0.00s.  Post-install: 0.01s.  Total: 3.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
==> Installing util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb [23/91]
==> No binary for util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.1.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
  Stage: 6.68s.  Autoreconf: 0.00s.  Configure: 31.45s.  Build: 0.89s.  Install: 0.74s.  Post-install: 0.05s.  Total: 39.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
==> Installing ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 [24/91]
==> No binary for ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
  Stage: 2.18s.  Autoreconf: 0.00s.  Configure: 40.95s.  Build: 14.61s.  Install: 6.76s.  Post-install: 0.45s.  Total: 1m 5.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
==> Installing swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og [25/91]
==> No binary for swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
  Stage: 1.83s.  Autoreconf: 0.00s.  Configure: 12.78s.  Build: 4.16s.  Install: 7.93s.  Post-install: 0.15s.  Total: 26.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
==> Installing libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw [26/91]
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
  Stage: 1.86s.  Autoreconf: 0.00s.  Configure: 9.52s.  Build: 5.21s.  Install: 0.54s.  Post-install: 0.05s.  Total: 17.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw
==> Installing diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy [27/91]
==> No binary for diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
  Stage: 2.32s.  Autoreconf: 0.00s.  Configure: 42.48s.  Build: 1.81s.  Install: 0.95s.  Post-install: 0.03s.  Total: 47.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
==> Installing libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen [28/91]
==> No binary for libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
  Stage: 1.28s.  Autoreconf: 0.00s.  Configure: 12.06s.  Build: 1.77s.  Install: 0.55s.  Post-install: 0.05s.  Total: 15.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
==> Installing libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e [29/91]
==> No binary for libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
  Stage: 3.88s.  Autoreconf: 0.00s.  Configure: 10.05s.  Build: 2.12s.  Install: 0.45s.  Post-install: 0.02s.  Total: 16.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
==> Installing readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow [30/91]
==> No binary for readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 10.13s.  Build: 1.15s.  Install: 0.20s.  Post-install: 0.02s.  Total: 12.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
==> Installing bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj [31/91]
==> No binary for bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
  Stage: 0.39s.  Install: 1.88s.  Post-install: 0.01s.  Total: 2.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
==> Installing nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln [32/91]
==> No binary for nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
  Stage: 1.76s.  Autoreconf: 0.00s.  Configure: 16.04s.  Build: 2.81s.  Install: 0.47s.  Post-install: 0.02s.  Total: 21.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
==> Installing m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi [33/91]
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
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 52.70s.  Build: 3.52s.  Install: 0.97s.  Post-install: 0.03s.  Total: 57.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
==> Installing expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk [34/91]
==> No binary for expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
  Stage: 1.80s.  Autoreconf: 0.00s.  Configure: 9.42s.  Build: 4.65s.  Install: 0.55s.  Post-install: 0.02s.  Total: 16.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
==> Installing sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj [35/91]
==> No binary for sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 6.41s.  Build: 1m 1.00s.  Install: 0.28s.  Post-install: 0.06s.  Total: 1m 8.32s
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
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 8.73s.  Build: 2.21s.  Install: 1.11s.  Post-install: 0.03s.  Total: 12.60s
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
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 49.20s.  Build: 3.90s.  Install: 0.91s.  Post-install: 0.04s.  Total: 54.81s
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
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 41.41s.  Build: 1.89s.  Install: 1.65s.  Post-install: 0.07s.  Total: 45.76s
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
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 12.07s.  Build: 1.56s.  Install: 0.85s.  Post-install: 0.03s.  Total: 15.09s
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
  Stage: 2.92s.  Configure: 1m 14.54s.  Build: 25.39s.  Install: 15.41s.  Post-install: 0.49s.  Total: 1m 58.83s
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
  Stage: 3.91s.  Autoreconf: 0.00s.  Configure: 2m 50.99s.  Build: 1m 43.54s.  Install: 28.08s.  Post-install: 0.37s.  Total: 5m 6.99s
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
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 8.14s.  Build: 1.17s.  Install: 0.35s.  Post-install: 0.01s.  Total: 10.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
==> Installing openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4 [43/91]
==> No binary for openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4
  Stage: 2.74s.  Edit: 0.00s.  Build: 3m 14.21s.  Install: 2.96s.  Post-install: 0.11s.  Total: 3m 20.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4
==> Installing libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o [44/91]
==> No binary for libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 9.71s.  Build: 1.87s.  Install: 0.33s.  Post-install: 0.02s.  Total: 12.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
==> Installing autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif [45/91]
==> No binary for autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
  Stage: 2.55s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.27s.  Install: 0.21s.  Post-install: 0.03s.  Total: 4.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
==> Installing openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k [46/91]
==> No binary for openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.0.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
  Stage: 2.17s.  Install: 35.69s.  Post-install: 0.06s.  Total: 38.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
==> Installing hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h [47/91]
==> No binary for hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-fdxjminm62slkebnhgxmpklc5cgnog5h
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 23.75s.  Build: 6.08s.  Install: 1.44s.  Post-install: 0.11s.  Total: 32.10s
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
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 3.39s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.04s.  Total: 4.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
==> Installing python-3.11.7-lb4yh4zcqi5k3bv5kobywhf7afacogsy [49/91]
==> No binary for python-3.11.7-lb4yh4zcqi5k3bv5kobywhf7afacogsy found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-lb4yh4zcqi5k3bv5kobywhf7afacogsy
  Stage: 30.42s.  Configure: 1m 2.06s.  Build: 19.10s.  Install: 10.64s.  Post-install: 1.49s.  Total: 2m 3.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-lb4yh4zcqi5k3bv5kobywhf7afacogsy
==> Installing krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4 [50/91]
==> No binary for krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4 found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
  Stage: 2.58s.  Autoreconf: 0.00s.  Configure: 28.78s.  Build: 17.75s.  Install: 2.37s.  Post-install: 0.06s.  Total: 51.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
==> Installing curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5 [51/91]
==> No binary for curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
  Stage: 3.03s.  Autoreconf: 0.00s.  Configure: 36.22s.  Build: 7.75s.  Install: 1.81s.  Post-install: 0.09s.  Total: 49.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
==> Installing libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h [52/91]
==> No binary for libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 19.26s.  Build: 3.50s.  Install: 0.75s.  Post-install: 0.03s.  Total: 24.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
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
  Stage: 0.49s.  Autoreconf: 4.24s.  Configure: 4.79s.  Build: 1.55s.  Install: 0.54s.  Post-install: 0.02s.  Total: 11.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty
==> Installing ninja-1.12.0-6zs5ew2ytfk6a7iafnprnxctcbdvytxd [54/91]
==> No binary for ninja-1.12.0-6zs5ew2ytfk6a7iafnprnxctcbdvytxd found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-6zs5ew2ytfk6a7iafnprnxctcbdvytxd
  Stage: 2.02s.  Configure: 18.52s.  Install: 0.01s.  Post-install: 0.06s.  Total: 20.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-6zs5ew2ytfk6a7iafnprnxctcbdvytxd
==> Installing esp-121Lin-xhq2bpuycg57gs7oqbujrrefb2uvsu4m [55/91]
==> No binary for esp-121Lin-xhq2bpuycg57gs7oqbujrrefb2uvsu4m found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-xhq2bpuycg57gs7oqbujrrefb2uvsu4m
  Stage: 35.68s.  Install: 0.44s.  Post-install: 0.93s.  Total: 37.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-xhq2bpuycg57gs7oqbujrrefb2uvsu4m
==> Installing python-venv-1.0-dkbwhivi257hax5n3oxmhw7i7wsbmugj [56/91]
==> No binary for python-venv-1.0-dkbwhivi257hax5n3oxmhw7i7wsbmugj found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-dkbwhivi257hax5n3oxmhw7i7wsbmugj
  Stage: 0.00s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-dkbwhivi257hax5n3oxmhw7i7wsbmugj
==> Installing openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua [57/91]
==> No binary for openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 57.38s.  Build: 3.12s.  Install: 0.56s.  Post-install: 0.04s.  Total: 1m 2.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
==> Installing cmake-3.29.2-l2r2vbhly5lutrtp24yr2tesplb3xoz7 [58/91]
==> No binary for cmake-3.29.2-l2r2vbhly5lutrtp24yr2tesplb3xoz7 found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.29.2/cmake-3.29.2.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.29.2-l2r2vbhly5lutrtp24yr2tesplb3xoz7
  Stage: 2.42s.  Bootstrap: 1m 15.14s.  Build: 1m 54.08s.  Install: 2.87s.  Post-install: 1.97s.  Total: 3m 16.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.2-l2r2vbhly5lutrtp24yr2tesplb3xoz7
==> Installing pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq [59/91]
==> No binary for pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 38.15s.  Build: 1m 5.35s.  Install: 6.61s.  Post-install: 0.10s.  Total: 1m 51.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-bahb2xocqhowa2h5xmxnwhchplcksvpq
==> Installing py-pip-23.1.2-zyighpts3tmjyjwcq2k4yhoaneuylsfz [60/91]
==> No binary for py-pip-23.1.2-zyighpts3tmjyjwcq2k4yhoaneuylsfz found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-zyighpts3tmjyjwcq2k4yhoaneuylsfz
  Stage: 1.18s.  Install: 2.25s.  Post-install: 0.22s.  Total: 3.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-zyighpts3tmjyjwcq2k4yhoaneuylsfz
==> Installing googletest-1.12.1-okjbtpeq6aam7odvwrpwjtfv6q5vd4hm [61/91]
==> No binary for googletest-1.12.1-okjbtpeq6aam7odvwrpwjtfv6q5vd4hm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-okjbtpeq6aam7odvwrpwjtfv6q5vd4hm
  Stage: 0.66s.  Cmake: 1.38s.  Build: 12.48s.  Install: 0.18s.  Post-install: 0.04s.  Total: 14.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-okjbtpeq6aam7odvwrpwjtfv6q5vd4hm
==> Installing metis-5.1.0-z2dz7dbf4lpl5di3tuhxihsyrq3o57zx [62/91]
==> No binary for metis-5.1.0-z2dz7dbf4lpl5di3tuhxihsyrq3o57zx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-z2dz7dbf4lpl5di3tuhxihsyrq3o57zx
  Stage: 0.63s.  Cmake: 1.07s.  Build: 1.67s.  Install: 0.20s.  Post-install: 0.03s.  Total: 3.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-z2dz7dbf4lpl5di3tuhxihsyrq3o57zx
==> Installing arborx-v1.1-it6xvfmwzngd4az53dxxrl7khtvjfdic [63/91]
==> No binary for arborx-v1.1-it6xvfmwzngd4az53dxxrl7khtvjfdic found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-it6xvfmwzngd4az53dxxrl7khtvjfdic
  Stage: 0.58s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-it6xvfmwzngd4az53dxxrl7khtvjfdic
==> Installing libaec-1.0.6-kfiohf4xpaeuvqndi5254kvqxjlkymxm [64/91]
==> No binary for libaec-1.0.6-kfiohf4xpaeuvqndi5254kvqxjlkymxm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-kfiohf4xpaeuvqndi5254kvqxjlkymxm
  Stage: 0.48s.  Cmake: 0.78s.  Build: 0.80s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-kfiohf4xpaeuvqndi5254kvqxjlkymxm
==> Installing snappy-1.1.10-ukpxzrtezkthnhisgomfg2wl7bcyzxxu [65/91]
==> No binary for snappy-1.1.10-ukpxzrtezkthnhisgomfg2wl7bcyzxxu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-ukpxzrtezkthnhisgomfg2wl7bcyzxxu
  Stage: 0.43s.  Cmake: 4.08s.  Build: 1.22s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-ukpxzrtezkthnhisgomfg2wl7bcyzxxu
==> Installing jsoncpp-1.9.5-7cuuyik5tzb3qqomjuxlo5gy4s2n3ynl [66/91]
==> No binary for jsoncpp-1.9.5-7cuuyik5tzb3qqomjuxlo5gy4s2n3ynl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-7cuuyik5tzb3qqomjuxlo5gy4s2n3ynl
  Stage: 0.37s.  Cmake: 1.47s.  Build: 2.39s.  Install: 0.11s.  Post-install: 0.04s.  Total: 4.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-7cuuyik5tzb3qqomjuxlo5gy4s2n3ynl
==> Installing netlib-lapack-3.11.0-p63yeranuvcli2ahm5wpc2jxoj44ufnz [67/91]
==> No binary for netlib-lapack-3.11.0-p63yeranuvcli2ahm5wpc2jxoj44ufnz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-p63yeranuvcli2ahm5wpc2jxoj44ufnz
  Stage: 0.76s.  Cmake: 5.65s.  Build: 35.07s.  Install: 1.04s.  Post-install: 0.05s.  Total: 42.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-p63yeranuvcli2ahm5wpc2jxoj44ufnz
==> Installing openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j [68/91]
==> No binary for openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j
  Stage: 5.55s.  Autoreconf: 0.00s.  Configure: 2m 29.70s.  Build: 2m 24.42s.  Install: 25.68s.  Post-install: 0.50s.  Total: 5m 26.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-o3auhi2owxbyvq3asxtluvr3t32myg5j
==> Installing py-wheel-0.41.2-7dh2qx6is5igclbk567xodyab6jzvdtk [69/91]
==> No binary for py-wheel-0.41.2-7dh2qx6is5igclbk567xodyab6jzvdtk found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-7dh2qx6is5igclbk567xodyab6jzvdtk
  Stage: 0.82s.  Install: 0.49s.  Post-install: 0.03s.  Total: 1.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-7dh2qx6is5igclbk567xodyab6jzvdtk
==> Installing py-setuptools-69.2.0-jmnj4ylkjd6fucu6glljzmcdytbdjdtf [70/91]
==> No binary for py-setuptools-69.2.0-jmnj4ylkjd6fucu6glljzmcdytbdjdtf found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-jmnj4ylkjd6fucu6glljzmcdytbdjdtf
  Stage: 0.81s.  Install: 0.82s.  Post-install: 0.11s.  Total: 1.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-jmnj4ylkjd6fucu6glljzmcdytbdjdtf
==> Installing c-blosc-1.21.5-54uw5gvtzn55qu7flwjhkclxbzztm7h5 [71/91]
==> No binary for c-blosc-1.21.5-54uw5gvtzn55qu7flwjhkclxbzztm7h5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-54uw5gvtzn55qu7flwjhkclxbzztm7h5
  Stage: 0.46s.  Cmake: 0.55s.  Build: 0.88s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-54uw5gvtzn55qu7flwjhkclxbzztm7h5
==> Installing Tpmumps-3.0.4-bj3irqubojn72f6ww4x44alhj7knxomr [72/91]
==> No binary for Tpmumps-3.0.4-bj3irqubojn72f6ww4x44alhj7knxomr found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-bj3irqubojn72f6ww4x44alhj7knxomr
  Stage: 1.39s.  Autoreconf: 0.50s.  Configure: 7.13s.  Build: 12.63s.  Install: 0.27s.  Post-install: 0.03s.  Total: 22.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-bj3irqubojn72f6ww4x44alhj7knxomr
==> Installing hdf5-1.12.2-ijjlbva2bazvod6b3d222eeslqscvam5 [73/91]
==> No binary for hdf5-1.12.2-ijjlbva2bazvod6b3d222eeslqscvam5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ijjlbva2bazvod6b3d222eeslqscvam5
  Stage: 0.82s.  Cmake: 29.17s.  Build: 24.78s.  Install: 0.89s.  Post-install: 0.38s.  Total: 56.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ijjlbva2bazvod6b3d222eeslqscvam5
==> Installing parmetis-4.0.3-ueiorku72t56tduqsl4pg6fdh72c3hal [74/91]
==> No binary for parmetis-4.0.3-ueiorku72t56tduqsl4pg6fdh72c3hal found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-ueiorku72t56tduqsl4pg6fdh72c3hal
  Stage: 0.60s.  Cmake: 0.80s.  Build: 1.47s.  Install: 0.18s.  Post-install: 0.04s.  Total: 3.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-ueiorku72t56tduqsl4pg6fdh72c3hal
==> Installing parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt [75/91]
==> No binary for parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 31.23s.  Build: 35.43s.  Install: 1.64s.  Post-install: 0.06s.  Total: 1m 8.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gik47dwadebn54fcq6xtculs23h2g7vt
==> Installing py-flit-core-3.9.0-4kd5nunv2lz6vpofzsnamj3sihyij7i7 [76/91]
==> No binary for py-flit-core-3.9.0-4kd5nunv2lz6vpofzsnamj3sihyij7i7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-4kd5nunv2lz6vpofzsnamj3sihyij7i7
  Stage: 0.27s.  Install: 0.73s.  Post-install: 0.05s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-4kd5nunv2lz6vpofzsnamj3sihyij7i7
==> Installing meson-1.3.2-3lyy27d2kwncsbbhbfluqhq43jlua7dp [77/91]
==> No binary for meson-1.3.2-3lyy27d2kwncsbbhbfluqhq43jlua7dp found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-3lyy27d2kwncsbbhbfluqhq43jlua7dp
  Stage: 2.25s.  Install: 1.64s.  Post-install: 0.11s.  Total: 4.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-3lyy27d2kwncsbbhbfluqhq43jlua7dp
==> Installing py-cython-3.0.10-2cx3vi6ntwwtt32unhkrzyjgyxcui2rt [78/91]
==> No binary for py-cython-3.0.10-2cx3vi6ntwwtt32unhkrzyjgyxcui2rt found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-2cx3vi6ntwwtt32unhkrzyjgyxcui2rt
  Stage: 1.04s.  Install: 2m 39.03s.  Post-install: 0.14s.  Total: 2m 40.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-2cx3vi6ntwwtt32unhkrzyjgyxcui2rt
==> Installing ipopt-3.14.5-ku62h5xrvppttsd5absq2cdngr55cofa [79/91]
==> No binary for ipopt-3.14.5-ku62h5xrvppttsd5absq2cdngr55cofa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-ku62h5xrvppttsd5absq2cdngr55cofa
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 14.29s.  Build: 1m 47.98s.  Install: 1.06s.  Post-install: 0.04s.  Total: 2m 4.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-ku62h5xrvppttsd5absq2cdngr55cofa
==> Installing cgns-4.4.0-qzfldlamywnbcdfqsyqfpm3oxk5mcmg3 [80/91]
==> No binary for cgns-4.4.0-qzfldlamywnbcdfqsyqfpm3oxk5mcmg3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-qzfldlamywnbcdfqsyqfpm3oxk5mcmg3
  Stage: 0.45s.  Cmake: 2.51s.  Build: 26.94s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qzfldlamywnbcdfqsyqfpm3oxk5mcmg3
==> Installing matio-1.5.26-wc7gabuu5z6zibx743l6mvuiihuvln37 [81/91]
==> No binary for matio-1.5.26-wc7gabuu5z6zibx743l6mvuiihuvln37 found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-wc7gabuu5z6zibx743l6mvuiihuvln37
  Stage: 1.88s.  Autoreconf: 0.00s.  Configure: 10.61s.  Build: 15.50s.  Install: 0.35s.  Post-install: 0.05s.  Total: 28.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-wc7gabuu5z6zibx743l6mvuiihuvln37
==> Installing netcdf-c-4.9.2-abcoq65v2v53m7vakjyxzx7tr7hndake [82/91]
==> No binary for netcdf-c-4.9.2-abcoq65v2v53m7vakjyxzx7tr7hndake found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-abcoq65v2v53m7vakjyxzx7tr7hndake
  Stage: 1.10s.  Autoreconf: 0.00s.  Configure: 29.90s.  Build: 15.30s.  Install: 2.04s.  Post-install: 0.05s.  Total: 48.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-abcoq65v2v53m7vakjyxzx7tr7hndake
==> Installing py-packaging-23.1-6evgdui4lxo64eheoj3prxx7huyzzin7 [83/91]
==> No binary for py-packaging-23.1-6evgdui4lxo64eheoj3prxx7huyzzin7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-6evgdui4lxo64eheoj3prxx7huyzzin7
  Stage: 0.32s.  Install: 0.70s.  Post-install: 0.03s.  Total: 1.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-6evgdui4lxo64eheoj3prxx7huyzzin7
==> Installing trilinos-15.0.0-2u5nffz6dhjxik6cuouu6qpl6xprxbtm [84/91]
==> No binary for trilinos-15.0.0-2u5nffz6dhjxik6cuouu6qpl6xprxbtm found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-2u5nffz6dhjxik6cuouu6qpl6xprxbtm
  Stage: 35.48s.  Cmake: 18.26s.  Build: 13m 8.85s.  Install: 4.85s.  Post-install: 3.33s.  Total: 14m 11.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-2u5nffz6dhjxik6cuouu6qpl6xprxbtm
==> Installing py-pyproject-metadata-0.7.1-eaw7ncsmfic2s2ewfvwah3mo4gi3hkx6 [85/91]
==> No binary for py-pyproject-metadata-0.7.1-eaw7ncsmfic2s2ewfvwah3mo4gi3hkx6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-eaw7ncsmfic2s2ewfvwah3mo4gi3hkx6
  Stage: 0.43s.  Install: 0.82s.  Post-install: 0.03s.  Total: 1.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-eaw7ncsmfic2s2ewfvwah3mo4gi3hkx6
==> Installing py-meson-python-0.15.0-njjj7fqvuoxqaq7njg34jz4aca46mqid [86/91]
==> No binary for py-meson-python-0.15.0-njjj7fqvuoxqaq7njg34jz4aca46mqid found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-njjj7fqvuoxqaq7njg34jz4aca46mqid
  Stage: 1.01s.  Install: 1.25s.  Post-install: 0.03s.  Total: 2.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-njjj7fqvuoxqaq7njg34jz4aca46mqid
==> Installing py-numpy-1.26.4-ckb54ihuacqn7wdux55s6zp5gtlkxfsn [87/91]
==> No binary for py-numpy-1.26.4-ckb54ihuacqn7wdux55s6zp5gtlkxfsn found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-ckb54ihuacqn7wdux55s6zp5gtlkxfsn
  Stage: 1.51s.  Install: 48.82s.  Post-install: 0.30s.  Total: 50.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-ckb54ihuacqn7wdux55s6zp5gtlkxfsn
==> Installing nlopt-2.7.1-asjk5tl6dcnnbsnstbo2kllrafqvnhxd [88/91]
==> No binary for nlopt-2.7.1-asjk5tl6dcnnbsnstbo2kllrafqvnhxd found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-asjk5tl6dcnnbsnstbo2kllrafqvnhxd
  Stage: 1.91s.  Cmake: 4.69s.  Build: 5.49s.  Install: 0.19s.  Post-install: 0.04s.  Total: 12.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-asjk5tl6dcnnbsnstbo2kllrafqvnhxd
==> Installing platoengine-develop-vnqt63p5yofpbhaq25jrjzyugerpe3lx [89/91]
==> No binary for platoengine-develop-vnqt63p5yofpbhaq25jrjzyugerpe3lx found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-vnqt63p5yofpbhaq25jrjzyugerpe3lx/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-vnqt63p5yofpbhaq25jrjzyugerpe3lx
  Stage: 0.00s.  Cmake: 3.72s.  Build: 2m 6.56s.  Install: 1.18s.  Post-install: 1.06s.  Total: 2m 12.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-vnqt63p5yofpbhaq25jrjzyugerpe3lx
==> Installing platoanalyze-develop-2hc6niwpdd4jujxdd5i6izbkdgpii2fz [90/91]
==> No binary for platoanalyze-develop-2hc6niwpdd4jujxdd5i6izbkdgpii2fz found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-2hc6niwpdd4jujxdd5i6izbkdgpii2fz/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-2hc6niwpdd4jujxdd5i6izbkdgpii2fz
  Stage: 0.00s.  Cmake: 3.21s.  Build: 7m 48.81s.  Install: 2.12s.  Post-install: 2.13s.  Total: 7m 56.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-2hc6niwpdd4jujxdd5i6izbkdgpii2fz
==> Installing morphormtests-main-ibjoh3t75gwclywlkwadyt5zlpy57pky [91/91]
==> No binary for morphormtests-main-ibjoh3t75gwclywlkwadyt5zlpy57pky found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-ibjoh3t75gwclywlkwadyt5zlpy57pky/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-ibjoh3t75gwclywlkwadyt5zlpy57pky
  Stage: 0.00s.  Cmake: 1.10s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.06s.  Total: 1.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-ibjoh3t75gwclywlkwadyt5zlpy57pky
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.05 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.74 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.74 sec*proc (1 test)
small    =   1.27 sec*proc (4 tests)

Total Test time (real) =  15.02 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/69 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.10 sec
      Start  2: runPlatoMainUnitTester
 2/69 Test  #2: runPlatoMainUnitTester ................................   Passed   14.26 sec
      Start  3: runPlatoOperationsUnitTester
 3/69 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.12 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/69 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/69 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/69 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    6.78 sec
      Start  7: Analyze_MassProp3D_MMA
 7/69 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  122.05 sec
      Start  8: Analyze_CompMin2D_OC
 8/69 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.33 sec
      Start  9: Analyze_PruneRefine_2D
 9/69 Test  #9: Analyze_PruneRefine_2D ................................   Passed    7.09 sec
      Start 10: Analyze_PruneRefine_3D
10/69 Test #10: Analyze_PruneRefine_3D ................................   Passed   70.48 sec
      Start 11: Analyze_LocalConstraint_3D
11/69 Test #11: Analyze_LocalConstraint_3D ............................   Passed   12.58 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/69 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   32.67 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/69 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.36 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/69 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   44.44 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/69 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  193.14 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/69 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.64 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/69 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  468.20 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/69 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  102.40 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/69 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  102.64 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/69 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   17.65 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/69 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  290.43 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/69 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  152.87 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/69 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   37.04 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/69 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  528.56 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/69 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  320.78 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/69 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    7.22 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/69 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   84.14 sec
      Start 28: Analyze_MultiScenario
28/69 Test #28: Analyze_MultiScenario .................................   Passed  136.38 sec
      Start 29: Analyze_ParallelESP_MMA
29/69 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    0.39 sec
      Start 30: Elastic_Tet4_timing
30/69 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/69 Test #31: Elastic_Tet4_regression ...............................   Passed    8.27 sec
      Start 32: Elastic_Tri3_timing
32/69 Test #32: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 33: Elastic_Tri3_regression
33/69 Test #33: Elastic_Tri3_regression ...............................   Passed    0.20 sec
      Start 34: JouleHeating_Tet4_timing
34/69 Test #34: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 35: JouleHeating_Tet4_regression
35/69 Test #35: JouleHeating_Tet4_regression ..........................***Failed    0.29 sec
      Start 36: Electrostatics_Tet4_timing
36/69 Test #36: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 37: Electrostatics_Tet4_regression
37/69 Test #37: Electrostatics_Tet4_regression ........................***Failed    0.28 sec
      Start 38: runBLASUnitTests
38/69 Test #38: runBLASUnitTests ......................................   Passed    0.19 sec
      Start 39: runPlatoMathHelpersUnitTests
39/69 Test #39: runPlatoMathHelpersUnitTests ..........................   Passed    0.24 sec
      Start 40: runCrsMatrixUtilsUnitTests
40/69 Test #40: runCrsMatrixUtilsUnitTests ............................   Passed    0.14 sec
      Start 41: runElementUnitTests
41/69 Test #41: runElementUnitTests ...................................   Passed    0.19 sec
      Start 42: runLinearMaterialModelUnitTests
42/69 Test #42: runLinearMaterialModelUnitTests .......................   Passed    0.14 sec
      Start 43: runMaterialBasisUnitTests
43/69 Test #43: runMaterialBasisUnitTests .............................   Passed    0.08 sec
      Start 44: runMeshMapUnitTests
44/69 Test #44: runMeshMapUnitTests ...................................   Passed    8.69 sec
      Start 45: runPlatoMaterialModelUnitTests
45/69 Test #45: runPlatoMaterialModelUnitTests ........................   Passed    0.14 sec
      Start 46: runPlatoMathTypesUnitTests
46/69 Test #46: runPlatoMathTypesUnitTests ............................   Passed    0.07 sec
      Start 47: runPlatoSpatialModelUnitTests
47/69 Test #47: runPlatoSpatialModelUnitTests .........................   Passed    0.23 sec
      Start 48: runReadDataUnitTests
48/69 Test #48: runReadDataUnitTests ..................................   Passed    0.19 sec
      Start 49: runTensorNormUnitTests
49/69 Test #49: runTensorNormUnitTests ................................   Passed    0.09 sec
      Start 50: runReadWriteUtilitiesUnitTests
50/69 Test #50: runReadWriteUtilitiesUnitTests ........................   Passed    0.18 sec
      Start 51: runAugLagStressCriterionUnitTests
51/69 Test #51: runAugLagStressCriterionUnitTests .....................   Passed    0.34 sec
      Start 52: runAugLagStressUnitTests
52/69 Test #52: runAugLagStressUnitTests ..............................   Passed    0.23 sec
      Start 53: runCriterionStateResponseUnitTests
53/69 Test #53: runCriterionStateResponseUnitTests ....................   Passed    0.22 sec
      Start 54: runEllipticNitscheUnitTests
54/69 Test #54: runEllipticNitscheUnitTests ...........................   Passed    0.23 sec
      Start 55: runElastic_Tet10UnitTests
55/69 Test #55: runElastic_Tet10UnitTests .............................   Passed    0.20 sec
      Start 56: runElastostaticTotalLagrangianUnitTests
56/69 Test #56: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.20 sec
      Start 57: runElastostaticUnitTests
57/69 Test #57: runElastostaticUnitTests ..............................   Passed    0.21 sec
      Start 58: runElectroelasticUnitTests
58/69 Test #58: runElectroelasticUnitTests ............................   Passed    0.15 sec
      Start 59: runElectrostaticsUnitTests
59/69 Test #59: runElectrostaticsUnitTests ............................   Passed    0.18 sec
      Start 60: runElectroThermalUnitTests
60/69 Test #60: runElectroThermalUnitTests ............................   Passed    0.17 sec
      Start 61: runMultipointConstraintUnitTests
61/69 Test #61: runMultipointConstraintUnitTests ......................   Passed    0.19 sec
      Start 62: runSolutionFunctionUnitTests
62/69 Test #62: runSolutionFunctionUnitTests ..........................   Passed    0.20 sec
      Start 63: runSolverInterfaceUnitTests
63/69 Test #63: runSolverInterfaceUnitTests ...........................   Passed    0.26 sec
      Start 64: runThermoelasticUnitTests
64/69 Test #64: runThermoelasticUnitTests .............................   Passed    0.19 sec
      Start 65: runThermoelastostaticTotalLagrangianUnitTests
65/69 Test #65: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.21 sec
      Start 66: runThermostaticUnitTests
66/69 Test #66: runThermostaticUnitTests ..............................   Passed    0.21 sec
      Start 67: runVolumeAverageCriterionUnitTests
67/69 Test #67: runVolumeAverageCriterionUnitTests ....................   Passed    0.24 sec
      Start 68: runTachoSolverUnitTests
68/69 Test #68: runTachoSolverUnitTests ...............................   Passed    0.17 sec
      Start 69: runHelmholtzFilterUnitTests
69/69 Test #69: runHelmholtzFilterUnitTests ...........................   Passed    0.21 sec

96% tests passed, 3 tests failed out of 69

Label Time Summary:
large     = 833.43 sec*proc (3 tests)
medium    = 813.78 sec*proc (10 tests)
small     =  20.22 sec*proc (3 tests)

Total Test time (real) = 2794.52 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
	 35 - JouleHeating_Tet4_regression (Failed)
	 37 - Electrostatics_Tet4_regression (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   hr7uyxs  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  l2r2vbh      ^cmake@3.29.2%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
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
[+]  xhq2bpu      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lb4yh4z          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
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
 -   bj4hhnm      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   eaaufpx      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   gjrv3oo          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  it6xvfm          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  p63yera          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   hm5cjcr          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   5rsadq5              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   bkvficy              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   5jpcbv2              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  z2dz7db              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   jwug7cw              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  54uw5gv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  ukpxzrt                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  kfiohf4                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  asi5tsv              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   oxgw35i              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vw6o7oi              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  kbxbk6n              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   opqc5jj      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  rrcs3br          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  okjbtpe          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ku62h5x          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bj3irqu              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7cuuyik          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  asjk5tl          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  dkbwhiv              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  t7kjjrm              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ckb54ih          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  2cx3vi6              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  jmnj4yl                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  njjj7fq              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  3lyy27d                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  6zs5ew2                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3owxawm                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  eaw7ncs                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  6evgdui                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  4kd5nun                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  zyighpt              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  7dh2qx6              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-ukpxzrtezkthnhisgomfg2wl7bcyzxxu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-asi5tsvbe7lno5n5awwaaszs4qi6odl4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-okjbtpeq6aam7odvwrpwjtfv6q5vd4hm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-z2dz7dbf4lpl5di3tuhxihsyrq3o57zx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-taq6ejmdmzk5rhrxebqnpp5kykbbig5i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-7cuuyik5tzb3qqomjuxlo5gy4s2n3ynl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-rrcs3brfhqywiosz6rzyh6dtp5ebz76i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-u35z4sn2u3uqz6xiuzasmzrximhy7h2k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-6otcnwg4toc7iuxiutufavk6q6ddr3xk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ur2nmzk73p4sytqoo5qzqirklxy72v6o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-kfiohf4xpaeuvqndi5254kvqxjlkymxm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-kbxbk6n6oiekalp5a4hdwh4ornzlnmx6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-p63yeranuvcli2ahm5wpc2jxoj44ufnz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-it6xvfmwzngd4az53dxxrl7khtvjfdic
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-gxx6u5574kvnsyjhmpcfadrhyexhtmty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-dbqqynxgyc2tjojaig65743bduqacvm5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-umq6v5u47uanbfyho7voust5xcu2mw7h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-54uw5gvtzn55qu7flwjhkclxbzztm7h5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-osbd6h2mchpndjw3di2prjb5vxrrts3d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-fxzko3xjcqtr4rylffeqzasbkqu44vuw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-t7kjjrmkttryyrajczrcl5jir3roz7og
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-bj3irqubojn72f6ww4x44alhj7knxomr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.2-l2r2vbhly5lutrtp24yr2tesplb3xoz7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-mgnvyzd76yhmzt3fhp7brfvinvidmxmj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-wtv74cbog3v55k5cj4j7qiww3avtlsbk
==> Installing cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv [53/79]
==> No binary for cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv
  Stage: 49.37s.  Install: 1m 47.01s.  Post-install: 7.63s.  Total: 2m 44.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-g5hvgbnlcm4msq4xx3gyxp3vxhqjqnmv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-ku62h5xrvppttsd5absq2cdngr55cofa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-wcyqkpxh5mf7zwm6xgjtx7yksybfpztf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-lb4yh4zcqi5k3bv5kobywhf7afacogsy
==> Installing hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd [57/79]
==> No binary for hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 24.58s.  Build: 6.25s.  Install: 1.46s.  Post-install: 0.12s.  Total: 32.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-3zf72dakobytazzhc53s54z637rcqlcd
==> Installing kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn [58/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn
  Stage: 2.08s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-bkvficycgt4bhvbraszqo47pnuvufezn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-embn4xhpug6ajtc2q7hxrrpiljecf3nn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-aawbfmuujv3oh2hdsmwcgelhmic4duq4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-e3e4gbvwfnjkhonfi4gh2npnuf6atsif
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-xhq2bpuycg57gs7oqbujrrefb2uvsu4m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-dkbwhivi257hax5n3oxmhw7i7wsbmugj
==> Installing pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty [64/79]
==> No binary for pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 38.54s.  Build: 1m 5.53s.  Install: 6.55s.  Post-install: 0.11s.  Total: 1m 51.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-575llgjhpk3ibealdepxg7hbgrsojyty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ambpox4prerjqq3tvpgjv5xlbva4hfua
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-ckb54ihuacqn7wdux55s6zp5gtlkxfsn
==> Installing openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw [67/79]
==> No binary for openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw
  Stage: 4.18s.  Autoreconf: 0.00s.  Configure: 2m 30.33s.  Build: 2m 24.19s.  Install: 25.67s.  Post-install: 0.51s.  Total: 5m 25.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-fjj2hdg3jnfzgm34jnrzexr2mwmswdgw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-asjk5tl6dcnnbsnstbo2kllrafqvnhxd
==> Installing parmetis-4.0.3-vw6o7oifa364dcvqlqphnv6qkupf2piq [69/79]
==> No binary for parmetis-4.0.3-vw6o7oifa364dcvqlqphnv6qkupf2piq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-vw6o7oifa364dcvqlqphnv6qkupf2piq
  Stage: 0.12s.  Cmake: 0.80s.  Build: 1.51s.  Install: 0.17s.  Post-install: 0.07s.  Total: 2.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-vw6o7oifa364dcvqlqphnv6qkupf2piq
==> Installing amgx-2.3.0-gjrv3ooyqpeijiu2hqdnnuszq3a62h4c [70/79]
==> No binary for amgx-2.3.0-gjrv3ooyqpeijiu2hqdnnuszq3a62h4c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-gjrv3ooyqpeijiu2hqdnnuszq3a62h4c
  Stage: 0.50s.  Cmake: 4.74s.  Build: 5m 21.29s.  Install: 3.91s.  Post-install: 4.55s.  Total: 5m 35.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-gjrv3ooyqpeijiu2hqdnnuszq3a62h4c
==> Installing parallel-netcdf-1.12.3-oxgw35id25wu2wlcagbgq56judx3xrjj [71/79]
==> No binary for parallel-netcdf-1.12.3-oxgw35id25wu2wlcagbgq56judx3xrjj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-oxgw35id25wu2wlcagbgq56judx3xrjj
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 31.69s.  Build: 35.41s.  Install: 1.66s.  Post-install: 0.07s.  Total: 1m 9.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-oxgw35id25wu2wlcagbgq56judx3xrjj
==> Installing hdf5-1.12.2-bj4hhnmlh3ruh2cjazdwfgiw4htpiwrp [72/79]
==> No binary for hdf5-1.12.2-bj4hhnmlh3ruh2cjazdwfgiw4htpiwrp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-bj4hhnmlh3ruh2cjazdwfgiw4htpiwrp
  Stage: 0.35s.  Cmake: 29.61s.  Build: 25.08s.  Install: 0.82s.  Post-install: 0.41s.  Total: 56.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-bj4hhnmlh3ruh2cjazdwfgiw4htpiwrp
==> Installing matio-1.5.26-5jpcbv2h3ydn6cgku6d26jwea54ctxzi [73/79]
==> No binary for matio-1.5.26-5jpcbv2h3ydn6cgku6d26jwea54ctxzi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-5jpcbv2h3ydn6cgku6d26jwea54ctxzi
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 10.83s.  Build: 15.53s.  Install: 0.35s.  Post-install: 0.05s.  Total: 27.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-5jpcbv2h3ydn6cgku6d26jwea54ctxzi
==> Installing cgns-4.4.0-5rsadq5aiiianmh4hsspent73jfjjvmm [74/79]
==> No binary for cgns-4.4.0-5rsadq5aiiianmh4hsspent73jfjjvmm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-5rsadq5aiiianmh4hsspent73jfjjvmm
  Stage: 0.07s.  Cmake: 10.75s.  Build: 27.02s.  Install: 0.33s.  Post-install: 0.06s.  Total: 38.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-5rsadq5aiiianmh4hsspent73jfjjvmm
==> Installing netcdf-c-4.9.2-jwug7cwawgq4aswpu3a7kp4gckwppf2a [75/79]
==> No binary for netcdf-c-4.9.2-jwug7cwawgq4aswpu3a7kp4gckwppf2a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-jwug7cwawgq4aswpu3a7kp4gckwppf2a
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 30.44s.  Build: 15.41s.  Install: 2.06s.  Post-install: 0.06s.  Total: 48.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-jwug7cwawgq4aswpu3a7kp4gckwppf2a
==> Installing trilinos-15.0.0-hm5cjcr5cu32ystbosmml2lo2pt2fzqt [76/79]
==> No binary for trilinos-15.0.0-hm5cjcr5cu32ystbosmml2lo2pt2fzqt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-hm5cjcr5cu32ystbosmml2lo2pt2fzqt
  Stage: 2.96s.  Cmake: 46.35s.  Build: 32m 38.21s.  Install: 6.50s.  Post-install: 4.49s.  Total: 33m 39.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-hm5cjcr5cu32ystbosmml2lo2pt2fzqt
==> Installing platoengine-develop-opqc5jjx5showub6n5n2n6crziw2ggx2 [77/79]
==> No binary for platoengine-develop-opqc5jjx5showub6n5n2n6crziw2ggx2 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-opqc5jjx5showub6n5n2n6crziw2ggx2/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-opqc5jjx5showub6n5n2n6crziw2ggx2
  Stage: 0.00s.  Cmake: 10.81s.  Build: 4m 54.20s.  Install: 1.28s.  Post-install: 1.11s.  Total: 5m 7.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-opqc5jjx5showub6n5n2n6crziw2ggx2
==> Installing platoanalyze-develop-eaaufpx2s3577c4ooesiavpjnu6p43fs [78/79]
==> No binary for platoanalyze-develop-eaaufpx2s3577c4ooesiavpjnu6p43fs found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-eaaufpx2s3577c4ooesiavpjnu6p43fs/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-eaaufpx2s3577c4ooesiavpjnu6p43fs
  Stage: 0.00s.  Cmake: 3.75s.  Build: 20m 52.44s.  Install: 2.96s.  Post-install: 3.12s.  Total: 21m 2.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-eaaufpx2s3577c4ooesiavpjnu6p43fs
==> Installing morphormtests-main-hr7uyxsbt5wmau5owkgkdqsuenpipjob [79/79]
==> No binary for morphormtests-main-hr7uyxsbt5wmau5owkgkdqsuenpipjob found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-hr7uyxsbt5wmau5owkgkdqsuenpipjob/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-hr7uyxsbt5wmau5owkgkdqsuenpipjob
  Stage: 0.00s.  Cmake: 4.32s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-hr7uyxsbt5wmau5owkgkdqsuenpipjob
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.19 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.12 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.26 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.99 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.99 sec*proc (1 test)
small    =   1.59 sec*proc (4 tests)

Total Test time (real) =  15.58 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/69 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.13 sec
      Start  2: runPlatoMainUnitTester
 2/69 Test  #2: runPlatoMainUnitTester ................................   Passed   14.01 sec
      Start  3: runPlatoOperationsUnitTester
 3/69 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.24 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/69 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.01 sec
      Start  5: runPlatoToolsUnitTester
 5/69 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.18 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/69 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    4.17 sec
      Start  7: Analyze_MassProp3D_MMA
 7/69 Test  #7: Analyze_MassProp3D_MMA ................................   Passed   43.97 sec
      Start  8: Analyze_CompMin2D_OC
 8/69 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.01 sec
      Start  9: Analyze_PruneRefine_2D
 9/69 Test  #9: Analyze_PruneRefine_2D ................................   Passed    5.97 sec
      Start 10: Analyze_PruneRefine_3D
10/69 Test #10: Analyze_PruneRefine_3D ................................   Passed   25.91 sec
      Start 11: Analyze_LocalConstraint_3D
11/69 Test #11: Analyze_LocalConstraint_3D ............................   Passed    8.07 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/69 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   19.04 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/69 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    3.96 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/69 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   14.37 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/69 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed   55.92 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/69 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    4.05 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/69 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  332.36 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/69 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   37.95 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/69 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   38.19 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/69 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed    7.76 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/69 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed   99.67 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/69 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed   40.18 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/69 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   21.07 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/69 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  194.65 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/69 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  116.77 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/69 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    4.69 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/69 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   28.08 sec
      Start 28: Analyze_MultiScenario
28/69 Test #28: Analyze_MultiScenario .................................   Passed   44.58 sec
      Start 29: Analyze_ParallelESP_MMA
29/69 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    1.51 sec
      Start 30: Elastic_Tet4_timing
30/69 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/69 Test #31: Elastic_Tet4_regression ...............................   Passed    4.97 sec
      Start 32: Elastic_Tri3_timing
32/69 Test #32: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 33: Elastic_Tri3_regression
33/69 Test #33: Elastic_Tri3_regression ...............................   Passed    1.86 sec
      Start 34: JouleHeating_Tet4_timing
34/69 Test #34: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 35: JouleHeating_Tet4_regression
35/69 Test #35: JouleHeating_Tet4_regression ..........................***Failed    1.97 sec
      Start 36: Electrostatics_Tet4_timing
36/69 Test #36: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 37: Electrostatics_Tet4_regression
37/69 Test #37: Electrostatics_Tet4_regression ........................***Failed    1.96 sec
      Start 38: runBLASUnitTests
38/69 Test #38: runBLASUnitTests ......................................   Passed    1.87 sec
      Start 39: runPlatoMathHelpersUnitTests
39/69 Test #39: runPlatoMathHelpersUnitTests ..........................   Passed    1.14 sec
      Start 40: runCrsMatrixUtilsUnitTests
40/69 Test #40: runCrsMatrixUtilsUnitTests ............................   Passed    1.12 sec
      Start 41: runElementUnitTests
41/69 Test #41: runElementUnitTests ...................................   Passed    1.10 sec
      Start 42: runLinearMaterialModelUnitTests
42/69 Test #42: runLinearMaterialModelUnitTests .......................   Passed    1.11 sec
      Start 43: runMaterialBasisUnitTests
43/69 Test #43: runMaterialBasisUnitTests .............................   Passed    0.20 sec
      Start 44: runMeshMapUnitTests
44/69 Test #44: runMeshMapUnitTests ...................................   Passed    9.65 sec
      Start 45: runPlatoMaterialModelUnitTests
45/69 Test #45: runPlatoMaterialModelUnitTests ........................   Passed    1.09 sec
      Start 46: runPlatoMathTypesUnitTests
46/69 Test #46: runPlatoMathTypesUnitTests ............................   Passed    0.18 sec
      Start 47: runPlatoSpatialModelUnitTests
47/69 Test #47: runPlatoSpatialModelUnitTests .........................   Passed    1.18 sec
      Start 48: runReadDataUnitTests
48/69 Test #48: runReadDataUnitTests ..................................   Passed    1.11 sec
      Start 49: runTensorNormUnitTests
49/69 Test #49: runTensorNormUnitTests ................................   Passed    0.17 sec
      Start 50: runReadWriteUtilitiesUnitTests
50/69 Test #50: runReadWriteUtilitiesUnitTests ........................   Passed    1.80 sec
      Start 51: runAugLagStressCriterionUnitTests
51/69 Test #51: runAugLagStressCriterionUnitTests .....................   Passed    1.84 sec
      Start 52: runAugLagStressUnitTests
52/69 Test #52: runAugLagStressUnitTests ..............................   Passed    2.04 sec
      Start 53: runCriterionStateResponseUnitTests
53/69 Test #53: runCriterionStateResponseUnitTests ....................   Passed    1.89 sec
      Start 54: runEllipticNitscheUnitTests
54/69 Test #54: runEllipticNitscheUnitTests ...........................   Passed    1.20 sec
      Start 55: runElastic_Tet10UnitTests
55/69 Test #55: runElastic_Tet10UnitTests .............................   Passed    1.96 sec
      Start 56: runElastostaticTotalLagrangianUnitTests
56/69 Test #56: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.16 sec
      Start 57: runElastostaticUnitTests
57/69 Test #57: runElastostaticUnitTests ..............................   Passed    1.18 sec
      Start 58: runElectroelasticUnitTests
58/69 Test #58: runElectroelasticUnitTests ............................   Passed    1.09 sec
      Start 59: runElectrostaticsUnitTests
59/69 Test #59: runElectrostaticsUnitTests ............................   Passed    1.14 sec
      Start 60: runElectroThermalUnitTests
60/69 Test #60: runElectroThermalUnitTests ............................   Passed    1.17 sec
      Start 61: runMultipointConstraintUnitTests
61/69 Test #61: runMultipointConstraintUnitTests ......................   Passed    1.82 sec
      Start 62: runSolutionFunctionUnitTests
62/69 Test #62: runSolutionFunctionUnitTests ..........................   Passed    1.10 sec
      Start 63: runSolverInterfaceUnitTests
63/69 Test #63: runSolverInterfaceUnitTests ...........................   Passed    2.44 sec
      Start 64: runThermoelasticUnitTests
64/69 Test #64: runThermoelasticUnitTests .............................   Passed    1.80 sec
      Start 65: runThermoelastostaticTotalLagrangianUnitTests
65/69 Test #65: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.15 sec
      Start 66: runThermostaticUnitTests
66/69 Test #66: runThermostaticUnitTests ..............................   Passed    1.17 sec
      Start 67: runVolumeAverageCriterionUnitTests
67/69 Test #67: runVolumeAverageCriterionUnitTests ....................   Passed    2.48 sec
      Start 68: runTachoSolverUnitTests
68/69 Test #68: runTachoSolverUnitTests ...............................   Passed    1.09 sec
      Start 69: runHelmholtzFilterUnitTests
69/69 Test #69: runHelmholtzFilterUnitTests ...........................   Passed    1.85 sec

96% tests passed, 3 tests failed out of 69

Label Time Summary:
large     = 463.50 sec*proc (3 tests)
medium    = 299.57 sec*proc (10 tests)
small     =  12.70 sec*proc (3 tests)

Total Test time (real) = 1234.60 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
	 35 - JouleHeating_Tet4_regression (Failed)
	 37 - Electrostatics_Tet4_regression (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
