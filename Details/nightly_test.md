Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  50% (125/249)Updating files:  51% (127/249)Updating files:  52% (130/249)Updating files:  53% (132/249)Updating files:  54% (135/249)Updating files:  55% (137/249)Updating files:  56% (140/249)Updating files:  57% (142/249)Updating files:  58% (145/249)Updating files:  59% (147/249)Updating files:  60% (150/249)Updating files:  61% (152/249)Updating files:  62% (155/249)Updating files:  63% (157/249)Updating files:  64% (160/249)Updating files:  65% (162/249)Updating files:  66% (165/249)Updating files:  67% (167/249)Updating files:  68% (170/249)Updating files:  69% (172/249)Updating files:  70% (175/249)Updating files:  71% (177/249)Updating files:  72% (180/249)Updating files:  73% (182/249)Updating files:  74% (185/249)Updating files:  75% (187/249)Updating files:  76% (190/249)Updating files:  77% (192/249)Updating files:  77% (194/249)Updating files:  78% (195/249)Updating files:  79% (197/249)Updating files:  80% (200/249)Updating files:  81% (202/249)Updating files:  82% (205/249)Updating files:  83% (207/249)Updating files:  84% (210/249)Updating files:  85% (212/249)Updating files:  86% (215/249)Updating files:  87% (217/249)Updating files:  88% (220/249)Updating files:  89% (222/249)Updating files:  90% (225/249)Updating files:  91% (227/249)Updating files:  92% (230/249)Updating files:  93% (232/249)Updating files:  94% (235/249)Updating files:  95% (237/249)Updating files:  96% (240/249)Updating files:  97% (242/249)Updating files:  98% (245/249)Updating files:  99% (247/249)Updating files: 100% (249/249)Updating files: 100% (249/249), done.
Cloning into 'moris'...
==> Created independent environment in: /projects/NT_Morph
==> Activate with: spack env activate /projects/NT_Morph
==> Removing cached information on repositories
==> Error: No compilers match spec gcc@12.3.0
==> Error: No compilers match spec clang@15.0.7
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
 -   k664mxv  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   3fwfvti      ^cmake@3.30.2%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo patches=dbc3892 arch=linux-ubuntu22.04-cascadelake
 -   u2gbvqv          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   2cy7mrb              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hjoq2ya                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7s7bswm              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   6j2qt3w                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2ytehbv              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   peh4lnw                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   dkslhxw          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   cokksjp          ^zlib-ng@2.2.1%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   eyq35ih      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   x677t3g          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   orqw5fw              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   7rvg4e3              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ik7ljqw                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kgwzv63                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bq52dnk              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cmuyuca              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jcxalmc                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   bqkhagw                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   plpa7ee                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   zkl4wao                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   slzpfsy              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zzavips              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   tuvycdq              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   fx24inf              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ijnmdj6              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nunwpq4              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   hmab2ao      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  3x52rrg      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ofxssie      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   vmbk2ti      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   e3bzh3j          ^openmpi@5.0.5%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   g5muoaf              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2klqbkr                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   tocgsdi                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nz66k2l              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jxzudax              ^hwloc@2.11.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   kqtgbg5                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fiuud7w                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2fsbnnn              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pyo4ram              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   slfm4jn                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   v2z4e7k              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   l7wgowl              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   th34kyw                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   g7bwqrh                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iex4sr6                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xnnf4j3              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4jxa2xg          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   i32uzec      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nl3usvd      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   4z7h3yf          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   eijdh4f          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   psqikw4          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   6fl7wmn              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   vhvvqfk              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uko5too              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   ww7qasl              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   ip4kyy2                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   gyoppgm                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2aaao5f                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   mfph4ov                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   hndtqyh                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   gzh2tvh              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   ytsyc4b              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q62acla              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   3qzbgqq              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   5hcqbse      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   w2r32mf          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   rzbbi2c          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   ykdegdh          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   odya6ap              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wzn4fc7          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   iu6hbqu          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   jmf3xpw              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   63xqgyt              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6prxs7y                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   txxityf          ^py-numpy@2.0.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   qpkssk7              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   abph553                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p2uhjmk              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ykce766                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   a7dd7wd                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   v7oab5u                          ^re2c@3.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   dvahsuu                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   rlwyoo7                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   t6euafg                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   pshwlf7              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   wx6st4y              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-3x52rrgfceacdipz6wppjxqgybxcwkg2)
==> Installing gcc-runtime-11.4.0-hmab2aogen3vyhctcq4j6ohkv72l22ed [2/91]
==> No binary for gcc-runtime-11.4.0-hmab2aogen3vyhctcq4j6ohkv72l22ed found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-hmab2aogen3vyhctcq4j6ohkv72l22ed
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.05s.  Total: 0.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-hmab2aogen3vyhctcq4j6ohkv72l22ed
==> Installing boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l [3/91]
==> No binary for boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l found: installing from source
==> Fetching https://archives.boost.io/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l
  Stage: 43.26s.  Install: 1m 3.30s.  Post-install: 2.61s.  Total: 1m 49.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l
==> Installing gmake-4.4.1-ofxssie2h5x7xegvhiupvqep5oq5ls7y [4/91]
==> No binary for gmake-4.4.1-ofxssie2h5x7xegvhiupvqep5oq5ls7y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-ofxssie2h5x7xegvhiupvqep5oq5ls7y
  Stage: 0.83s.  Install: 17.86s.  Post-install: 0.02s.  Total: 18.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ofxssie2h5x7xegvhiupvqep5oq5ls7y
==> Installing ca-certificates-mozilla-2023-05-30-6j2qt3wbzyjgc3l75iz35kxz6gcsl5rt [5/91]
==> No binary for ca-certificates-mozilla-2023-05-30-6j2qt3wbzyjgc3l75iz35kxz6gcsl5rt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-6j2qt3wbzyjgc3l75iz35kxz6gcsl5rt
  Stage: 0.19s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-6j2qt3wbzyjgc3l75iz35kxz6gcsl5rt
==> Installing util-macros-1.20.1-fiuud7wwyqavc5kwdncas6xchvjq4i5n [6/91]
==> No binary for util-macros-1.20.1-fiuud7wwyqavc5kwdncas6xchvjq4i5n found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-fiuud7wwyqavc5kwdncas6xchvjq4i5n
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 2.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-fiuud7wwyqavc5kwdncas6xchvjq4i5n
==> Installing zstd-1.5.6-hndtqyh2zyun5gnklhwmwcs7nactmuds [7/91]
==> No binary for zstd-1.5.6-hndtqyh2zyun5gnklhwmwcs7nactmuds found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-hndtqyh2zyun5gnklhwmwcs7nactmuds
  Stage: 1.40s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.99s.  Post-install: 0.02s.  Total: 14.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-hndtqyh2zyun5gnklhwmwcs7nactmuds
==> Installing lz4-1.9.4-gyoppgmn3t5jm6dr5d5bvvekd3lklckf [8/91]
==> No binary for lz4-1.9.4-gyoppgmn3t5jm6dr5d5bvvekd3lklckf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-gyoppgmn3t5jm6dr5d5bvvekd3lklckf
  Stage: 0.16s.  Edit: 0.00s.  Build: 1.48s.  Install: 0.14s.  Post-install: 0.02s.  Total: 1.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-gyoppgmn3t5jm6dr5d5bvvekd3lklckf
==> Installing pkgconf-2.2.0-4jxa2xg274fqubxwv7oddct3cwuigoo4 [9/91]
==> No binary for pkgconf-2.2.0-4jxa2xg274fqubxwv7oddct3cwuigoo4 found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-4jxa2xg274fqubxwv7oddct3cwuigoo4
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 5.19s.  Build: 1.26s.  Install: 0.42s.  Post-install: 0.02s.  Total: 7.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-4jxa2xg274fqubxwv7oddct3cwuigoo4
==> Installing zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2 [10/91]
==> No binary for zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2 found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2
  Stage: 0.80s.  Edit: 0.75s.  Build: 0.53s.  Install: 0.16s.  Post-install: 0.01s.  Total: 2.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2
==> Installing findutils-4.9.0-slfm4jnje57wm5k2ipucoigkgbflwgw3 [11/91]
==> No binary for findutils-4.9.0-slfm4jnje57wm5k2ipucoigkgbflwgw3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-slfm4jnje57wm5k2ipucoigkgbflwgw3
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 1m 1.34s.  Build: 3.35s.  Install: 1.74s.  Post-install: 0.04s.  Total: 1m 7.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-slfm4jnje57wm5k2ipucoigkgbflwgw3
==> Installing numdiff-5.9.0-i32uzec47xkwcwt55cmm7yqy42axsyuw [12/91]
==> No binary for numdiff-5.9.0-i32uzec47xkwcwt55cmm7yqy42axsyuw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-i32uzec47xkwcwt55cmm7yqy42axsyuw
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 8.21s.  Build: 0.18s.  Install: 1.16s.  Post-install: 0.02s.  Total: 9.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-i32uzec47xkwcwt55cmm7yqy42axsyuw
==> Installing zlib-ng-2.2.1-cokksjpolxadoi6x65dp4nye2kpixdre [13/91]
==> No binary for zlib-ng-2.2.1-cokksjpolxadoi6x65dp4nye2kpixdre found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.2.1.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.1-cokksjpolxadoi6x65dp4nye2kpixdre
  Stage: 1.14s.  Autoreconf: 0.00s.  Configure: 4.75s.  Build: 1.02s.  Install: 0.12s.  Post-install: 0.01s.  Total: 7.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.1-cokksjpolxadoi6x65dp4nye2kpixdre
==> Installing libiconv-1.17-jcxalmcmsxk2eszdrodin66um3oin4f5 [14/91]
==> No binary for libiconv-1.17-jcxalmcmsxk2eszdrodin66um3oin4f5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-jcxalmcmsxk2eszdrodin66um3oin4f5
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 22.27s.  Build: 7.83s.  Install: 1.33s.  Post-install: 0.04s.  Total: 31.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jcxalmcmsxk2eszdrodin66um3oin4f5
==> Installing berkeley-db-18.1.40-peh4lnw54qbilyk7u4v7ckcqnfrf5cr3 [15/91]
==> No binary for berkeley-db-18.1.40-peh4lnw54qbilyk7u4v7ckcqnfrf5cr3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-peh4lnw54qbilyk7u4v7ckcqnfrf5cr3
  Stage: 1.59s.  Autoreconf: 0.00s.  Configure: 22.57s.  Build: 5.60s.  Install: 0.88s.  Post-install: 0.04s.  Total: 30.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-peh4lnw54qbilyk7u4v7ckcqnfrf5cr3
==> Installing pcre2-10.43-6prxs7ywzbyjbuzn53kbtamc6qwxp72n [16/91]
==> No binary for pcre2-10.43-6prxs7ywzbyjbuzn53kbtamc6qwxp72n found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-6prxs7ywzbyjbuzn53kbtamc6qwxp72n
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 7.29s.  Build: 12.49s.  Install: 1.03s.  Post-install: 0.05s.  Total: 22.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-6prxs7ywzbyjbuzn53kbtamc6qwxp72n
==> Installing xz-5.4.6-nunwpq4vskysp2gxkmp4eolojs6cfqvd [17/91]
==> No binary for xz-5.4.6-nunwpq4vskysp2gxkmp4eolojs6cfqvd found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-nunwpq4vskysp2gxkmp4eolojs6cfqvd
  Stage: 3.68s.  Autoreconf: 0.00s.  Configure: 13.74s.  Build: 3.74s.  Install: 2.64s.  Post-install: 0.06s.  Total: 23.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-nunwpq4vskysp2gxkmp4eolojs6cfqvd
==> Installing libsigsegv-2.14-tocgsdiism7g5ifdql4ycqeoxfp64c3x [18/91]
==> No binary for libsigsegv-2.14-tocgsdiism7g5ifdql4ycqeoxfp64c3x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-tocgsdiism7g5ifdql4ycqeoxfp64c3x
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 7.77s.  Build: 0.84s.  Install: 0.21s.  Post-install: 0.01s.  Total: 9.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-tocgsdiism7g5ifdql4ycqeoxfp64c3x
==> Installing libffi-3.4.6-slzpfsyrjqjrpg4yonjzdnlxxfqzkts4 [19/91]
==> No binary for libffi-3.4.6-slzpfsyrjqjrpg4yonjzdnlxxfqzkts4 found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-slzpfsyrjqjrpg4yonjzdnlxxfqzkts4
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 8.81s.  Build: 1.33s.  Install: 0.48s.  Post-install: 0.02s.  Total: 11.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-slzpfsyrjqjrpg4yonjzdnlxxfqzkts4
==> Installing libmd-1.0.4-kgwzv63iyrpkval3pfoclhfi4aj75ysf [20/91]
==> No binary for libmd-1.0.4-kgwzv63iyrpkval3pfoclhfi4aj75ysf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-kgwzv63iyrpkval3pfoclhfi4aj75ysf
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 6.88s.  Build: 0.78s.  Install: 0.35s.  Post-install: 0.02s.  Total: 8.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-kgwzv63iyrpkval3pfoclhfi4aj75ysf
==> Installing re2c-3.0-v7oab5uztmh4j6wwztq3pdtychpymf3i [21/91]
==> No binary for re2c-3.0-v7oab5uztmh4j6wwztq3pdtychpymf3i found: installing from source
==> Fetching https://github.com/skvadrik/re2c/releases/download/3.0/re2c-3.0.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.0-v7oab5uztmh4j6wwztq3pdtychpymf3i
  Stage: 0.96s.  Configure: 8.08s.  Build: 9.66s.  Install: 0.20s.  Post-install: 0.06s.  Total: 19.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-3.0-v7oab5uztmh4j6wwztq3pdtychpymf3i
==> Installing util-linux-uuid-2.40.2-ijnmdj6fsmv2gesou4vt74r35nn7ckmx [22/91]
==> No binary for util-linux-uuid-2.40.2-ijnmdj6fsmv2gesou4vt74r35nn7ckmx found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.2.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-ijnmdj6fsmv2gesou4vt74r35nn7ckmx
  Stage: 7.47s.  Autoreconf: 0.00s.  Configure: 31.51s.  Build: 0.93s.  Install: 0.78s.  Post-install: 0.11s.  Total: 40.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-ijnmdj6fsmv2gesou4vt74r35nn7ckmx
==> Installing ncurses-6.5-dkslhxwacih4plwt3qzbleu4lxhy6jfm [23/91]
==> No binary for ncurses-6.5-dkslhxwacih4plwt3qzbleu4lxhy6jfm found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-dkslhxwacih4plwt3qzbleu4lxhy6jfm
  Stage: 2.43s.  Autoreconf: 0.00s.  Configure: 40.94s.  Build: 14.64s.  Install: 6.76s.  Post-install: 0.43s.  Total: 1m 5.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-dkslhxwacih4plwt3qzbleu4lxhy6jfm
==> Installing pigz-2.8-zkl4waovuh6vo5sjdw57kb7febsny6tr [24/91]
==> No binary for pigz-2.8-zkl4waovuh6vo5sjdw57kb7febsny6tr found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-zkl4waovuh6vo5sjdw57kb7febsny6tr
  Stage: 0.97s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.06s.  Post-install: 0.01s.  Total: 2.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-zkl4waovuh6vo5sjdw57kb7febsny6tr
==> Installing diffutils-3.10-hjoq2yac57xyf3ohxtv6ebxvz5t63gij [25/91]
==> No binary for diffutils-3.10-hjoq2yac57xyf3ohxtv6ebxvz5t63gij found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-hjoq2yac57xyf3ohxtv6ebxvz5t63gij
  Stage: 1.35s.  Autoreconf: 0.00s.  Configure: 42.32s.  Build: 1.84s.  Install: 0.93s.  Post-install: 0.03s.  Total: 46.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-hjoq2yac57xyf3ohxtv6ebxvz5t63gij
==> Installing swig-4.1.1-63xqgytzmhrvr5v4omlifp4p7pxvec6m [26/91]
==> No binary for swig-4.1.1-63xqgytzmhrvr5v4omlifp4p7pxvec6m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-63xqgytzmhrvr5v4omlifp4p7pxvec6m
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 12.95s.  Build: 4.15s.  Install: 7.97s.  Post-install: 0.13s.  Total: 25.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-63xqgytzmhrvr5v4omlifp4p7pxvec6m
==> Installing libxml2-2.10.3-bqkhagwlcwtzdx3el2vkiv4mdr6oqvm6 [27/91]
==> No binary for libxml2-2.10.3-bqkhagwlcwtzdx3el2vkiv4mdr6oqvm6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-bqkhagwlcwtzdx3el2vkiv4mdr6oqvm6/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-bqkhagwlcwtzdx3el2vkiv4mdr6oqvm6/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-bqkhagwlcwtzdx3el2vkiv4mdr6oqvm6
  Stage: 1.96s.  Autoreconf: 0.00s.  Configure: 9.55s.  Build: 5.15s.  Install: 0.54s.  Post-install: 0.05s.  Total: 17.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bqkhagwlcwtzdx3el2vkiv4mdr6oqvm6
==> Installing libbsd-0.12.2-ik7ljqww36athv5bzlyir7jjsnlk6442 [28/91]
==> No binary for libbsd-0.12.2-ik7ljqww36athv5bzlyir7jjsnlk6442 found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-ik7ljqww36athv5bzlyir7jjsnlk6442
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 12.16s.  Build: 1.83s.  Install: 0.55s.  Post-install: 0.07s.  Total: 15.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-ik7ljqww36athv5bzlyir7jjsnlk6442
==> Installing readline-8.2-tuvycdqpg5jftjkck2yy3z2aq6ohbx66 [29/91]
==> No binary for readline-8.2-tuvycdqpg5jftjkck2yy3z2aq6ohbx66 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-tuvycdqpg5jftjkck2yy3z2aq6ohbx66
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 10.11s.  Build: 1.16s.  Install: 0.21s.  Post-install: 0.02s.  Total: 12.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-tuvycdqpg5jftjkck2yy3z2aq6ohbx66
==> Installing libedit-3.1-20230828-iex4sr6dpmqbxhihv7ruw2o6nfmkcsww [30/91]
==> No binary for libedit-3.1-20230828-iex4sr6dpmqbxhihv7ruw2o6nfmkcsww found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-iex4sr6dpmqbxhihv7ruw2o6nfmkcsww
  Stage: 2.38s.  Autoreconf: 0.00s.  Configure: 9.94s.  Build: 2.10s.  Install: 0.46s.  Post-install: 0.02s.  Total: 14.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-iex4sr6dpmqbxhihv7ruw2o6nfmkcsww
==> Installing m4-1.4.19-2klqbkrlljemwt7e72slxwp56lqb6ig4 [31/91]
==> No binary for m4-1.4.19-2klqbkrlljemwt7e72slxwp56lqb6ig4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-2klqbkrlljemwt7e72slxwp56lqb6ig4
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 52.60s.  Build: 3.49s.  Install: 1.02s.  Post-install: 0.03s.  Total: 57.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-2klqbkrlljemwt7e72slxwp56lqb6ig4
==> Installing bzip2-1.0.8-orqw5fwmlvv42aawkagjhqwmeqvm7z3b [32/91]
==> No binary for bzip2-1.0.8-orqw5fwmlvv42aawkagjhqwmeqvm7z3b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-orqw5fwmlvv42aawkagjhqwmeqvm7z3b
  Stage: 0.25s.  Install: 1.91s.  Post-install: 0.01s.  Total: 2.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-orqw5fwmlvv42aawkagjhqwmeqvm7z3b
==> Installing nghttp2-1.62.0-2cy7mrbviduyiwy535xlw4w2b4lev5n7 [33/91]
==> No binary for nghttp2-1.62.0-2cy7mrbviduyiwy535xlw4w2b4lev5n7 found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-2cy7mrbviduyiwy535xlw4w2b4lev5n7
  Stage: 0.99s.  Autoreconf: 0.00s.  Configure: 16.10s.  Build: 2.66s.  Install: 0.49s.  Post-install: 0.02s.  Total: 20.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-2cy7mrbviduyiwy535xlw4w2b4lev5n7
==> Installing expat-2.6.2-7rvg4e36gzyhghukgxhioybpecwpjw36 [34/91]
==> No binary for expat-2.6.2-7rvg4e36gzyhghukgxhioybpecwpjw36 found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-7rvg4e36gzyhghukgxhioybpecwpjw36
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 9.40s.  Build: 4.62s.  Install: 0.54s.  Post-install: 0.02s.  Total: 15.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-7rvg4e36gzyhghukgxhioybpecwpjw36
==> Installing gdbm-1.23-bq52dnkqzohvezwwrsvdxbbjhs33bv7x [35/91]
==> No binary for gdbm-1.23-bq52dnkqzohvezwwrsvdxbbjhs33bv7x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-bq52dnkqzohvezwwrsvdxbbjhs33bv7x
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 8.72s.  Build: 2.23s.  Install: 1.12s.  Post-install: 0.04s.  Total: 12.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-bq52dnkqzohvezwwrsvdxbbjhs33bv7x
==> Installing sqlite-3.46.0-fx24infessljncsvdsdmp63pj3uvmxvf [36/91]
==> No binary for sqlite-3.46.0-fx24infessljncsvdsdmp63pj3uvmxvf found: installing from source
==> Fetching https://www.sqlite.org/2024/sqlite-autoconf-3460000.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-fx24infessljncsvdsdmp63pj3uvmxvf
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 6.52s.  Build: 1m 1.84s.  Install: 0.29s.  Post-install: 0.04s.  Total: 1m 9.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-fx24infessljncsvdsdmp63pj3uvmxvf
==> Installing libtool-2.4.7-pyo4ramhwoqd33r5mvvaxpsfemqv7acq [37/91]
==> No binary for libtool-2.4.7-pyo4ramhwoqd33r5mvvaxpsfemqv7acq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-pyo4ramhwoqd33r5mvvaxpsfemqv7acq
  Stage: 0.20s.  Autoreconf: 0.00s.  Configure: 12.06s.  Build: 1.58s.  Install: 0.84s.  Post-install: 0.03s.  Total: 14.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-pyo4ramhwoqd33r5mvvaxpsfemqv7acq
==> Installing bison-3.8.2-g7bwqrhohavvbhhjq5aohe7r3qawmtly [38/91]
==> No binary for bison-3.8.2-g7bwqrhohavvbhhjq5aohe7r3qawmtly found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-g7bwqrhohavvbhhjq5aohe7r3qawmtly
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 41.42s.  Build: 1.91s.  Install: 1.66s.  Post-install: 0.07s.  Total: 45.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-g7bwqrhohavvbhhjq5aohe7r3qawmtly
==> Installing tar-1.34-plpa7eecxfyyqplh272n6jv63it2d3gl [39/91]
==> No binary for tar-1.34-plpa7eecxfyyqplh272n6jv63it2d3gl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-plpa7eecxfyyqplh272n6jv63it2d3gl
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 49.24s.  Build: 3.78s.  Install: 0.88s.  Post-install: 0.04s.  Total: 54.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-plpa7eecxfyyqplh272n6jv63it2d3gl
==> Installing perl-5.40.0-2ytehbvjgrhl6rg4tqosrikw6vfdbkvf [40/91]
==> No binary for perl-5.40.0-2ytehbvjgrhl6rg4tqosrikw6vfdbkvf found: installing from source
==> Fetching http://www.cpan.org/src/5.0/perl-5.40.0.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-2ytehbvjgrhl6rg4tqosrikw6vfdbkvf/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-2ytehbvjgrhl6rg4tqosrikw6vfdbkvf/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-2ytehbvjgrhl6rg4tqosrikw6vfdbkvf
  Stage: 2.44s.  Configure: 1m 14.23s.  Build: 26.01s.  Install: 15.93s.  Post-install: 0.52s.  Total: 1m 59.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.40.0-2ytehbvjgrhl6rg4tqosrikw6vfdbkvf
==> Installing libpciaccess-0.17-kqtgbg5nrkhiaxbj5dpfhcwn5jbfzl27 [41/91]
==> No binary for libpciaccess-0.17-kqtgbg5nrkhiaxbj5dpfhcwn5jbfzl27 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-kqtgbg5nrkhiaxbj5dpfhcwn5jbfzl27
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 8.15s.  Build: 1.18s.  Install: 0.36s.  Post-install: 0.01s.  Total: 9.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-kqtgbg5nrkhiaxbj5dpfhcwn5jbfzl27
==> Installing gettext-0.22.5-cmuyucau3t4bvfg7xkxii5lukqw2ugw7 [42/91]
==> No binary for gettext-0.22.5-cmuyucau3t4bvfg7xkxii5lukqw2ugw7 found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-cmuyucau3t4bvfg7xkxii5lukqw2ugw7
  Stage: 2.08s.  Autoreconf: 0.00s.  Configure: 2m 50.90s.  Build: 1m 43.19s.  Install: 28.09s.  Post-install: 0.36s.  Total: 5m 4.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-cmuyucau3t4bvfg7xkxii5lukqw2ugw7
==> Installing libxcrypt-4.4.35-zzavips4vd4m6tgf2wqk2datlaxytfyk [43/91]
==> No binary for libxcrypt-4.4.35-zzavips4vd4m6tgf2wqk2datlaxytfyk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-zzavips4vd4m6tgf2wqk2datlaxytfyk
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 9.81s.  Build: 1.82s.  Install: 0.36s.  Post-install: 0.02s.  Total: 12.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-zzavips4vd4m6tgf2wqk2datlaxytfyk
==> Installing openblas-0.3.27-gzh2tvhi7i4fnsjh32objz7loxlgdq2b [44/91]
==> No binary for openblas-0.3.27-gzh2tvhi7i4fnsjh32objz7loxlgdq2b found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.27/OpenBLAS-0.3.27.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.27-gzh2tvhi7i4fnsjh32objz7loxlgdq2b
  Stage: 2.09s.  Edit: 0.00s.  Build: 3m 30.59s.  Install: 3.32s.  Post-install: 0.11s.  Total: 3m 36.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-gzh2tvhi7i4fnsjh32objz7loxlgdq2b
==> Installing openssl-3.3.1-7s7bswmbvtciwc7z3elhijfwj3lnysrf [45/91]
==> No binary for openssl-3.3.1-7s7bswmbvtciwc7z3elhijfwj3lnysrf found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.1-7s7bswmbvtciwc7z3elhijfwj3lnysrf
  Stage: 1.59s.  Install: 35.42s.  Post-install: 0.06s.  Total: 37.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-7s7bswmbvtciwc7z3elhijfwj3lnysrf
==> Installing autoconf-2.72-g5muoafklvc2rpkpuzelunftn7ytl5bn [46/91]
==> No binary for autoconf-2.72-g5muoafklvc2rpkpuzelunftn7ytl5bn found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-g5muoafklvc2rpkpuzelunftn7ytl5bn
  Stage: 1.24s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.26s.  Install: 0.22s.  Post-install: 0.03s.  Total: 3.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-g5muoafklvc2rpkpuzelunftn7ytl5bn
==> Installing hwloc-2.11.1-jxzudaxbkqjz7cwqrd7wvi34uzyu6d52 [47/91]
==> No binary for hwloc-2.11.1-jxzudaxbkqjz7cwqrd7wvi34uzyu6d52 found: installing from source
==> Fetching https://download.open-mpi.org/release/hwloc/v2.11/hwloc-2.11.1.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-jxzudaxbkqjz7cwqrd7wvi34uzyu6d52
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 23.10s.  Build: 6.41s.  Install: 1.50s.  Post-install: 0.11s.  Total: 32.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-jxzudaxbkqjz7cwqrd7wvi34uzyu6d52
==> Installing krb5-1.21.2-th34kywdugnhi2z4ojvfuwt7j3vjlkwz [48/91]
==> No binary for krb5-1.21.2-th34kywdugnhi2z4ojvfuwt7j3vjlkwz found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-th34kywdugnhi2z4ojvfuwt7j3vjlkwz
  Stage: 1.93s.  Autoreconf: 0.00s.  Configure: 29.13s.  Build: 17.53s.  Install: 2.35s.  Post-install: 0.06s.  Total: 51.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-th34kywdugnhi2z4ojvfuwt7j3vjlkwz
==> Installing libevent-2.1.12-2fsbnnnvt2ntikwpqsygtulxaymhqvey [49/91]
==> No binary for libevent-2.1.12-2fsbnnnvt2ntikwpqsygtulxaymhqvey found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-2fsbnnnvt2ntikwpqsygtulxaymhqvey
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 19.41s.  Build: 3.47s.  Install: 0.81s.  Post-install: 0.03s.  Total: 24.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2fsbnnnvt2ntikwpqsygtulxaymhqvey
==> Installing curl-8.7.1-u2gbvqv7j5tjcfquzvtevyxd4qdk6ayl [50/91]
==> No binary for curl-8.7.1-u2gbvqv7j5tjcfquzvtevyxd4qdk6ayl found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-u2gbvqv7j5tjcfquzvtevyxd4qdk6ayl
  Stage: 3.00s.  Autoreconf: 0.01s.  Configure: 36.33s.  Build: 7.80s.  Install: 1.88s.  Post-install: 0.09s.  Total: 49.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-u2gbvqv7j5tjcfquzvtevyxd4qdk6ayl
==> Installing python-3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr [51/91]
==> No binary for python-3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr
  Stage: 1.44s.  Configure: 1m 2.32s.  Build: 18.97s.  Install: 10.73s.  Post-install: 1.43s.  Total: 1m 35.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr
==> Installing automake-1.16.5-nz66k2l2z2gdpljfuyvbdamttbnn26iv [52/91]
==> No binary for automake-1.16.5-nz66k2l2z2gdpljfuyvbdamttbnn26iv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-nz66k2l2z2gdpljfuyvbdamttbnn26iv
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 3.44s.  Build: 0.42s.  Install: 0.28s.  Post-install: 0.04s.  Total: 4.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-nz66k2l2z2gdpljfuyvbdamttbnn26iv
==> Installing openssh-9.7p1-l7wgowl3pzamathzfyiwtfj727uojw3l [53/91]
==> No binary for openssh-9.7p1-l7wgowl3pzamathzfyiwtfj727uojw3l found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-l7wgowl3pzamathzfyiwtfj727uojw3l
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 56.65s.  Build: 3.10s.  Install: 0.54s.  Post-install: 0.04s.  Total: 1m 1.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-l7wgowl3pzamathzfyiwtfj727uojw3l
==> Installing pmix-5.0.2-xnnf4j3gqvz6cnr7o4vhlnsj3mik6mwx [54/91]
==> No binary for pmix-5.0.2-xnnf4j3gqvz6cnr7o4vhlnsj3mik6mwx found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.2/pmix-5.0.2.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-xnnf4j3gqvz6cnr7o4vhlnsj3mik6mwx
  Stage: 1.65s.  Autoreconf: 0.00s.  Configure: 38.11s.  Build: 1m 6.23s.  Install: 6.67s.  Post-install: 0.10s.  Total: 1m 52.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-xnnf4j3gqvz6cnr7o4vhlnsj3mik6mwx
==> Installing cmake-3.30.2-3fwfvtiko6nrvvnc76szmdw3r2h4x6wy [55/91]
==> No binary for cmake-3.30.2-3fwfvtiko6nrvvnc76szmdw3r2h4x6wy found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.30.2/cmake-3.30.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/cmake/mr-9623.patch
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.30.2-3fwfvtiko6nrvvnc76szmdw3r2h4x6wy
  Stage: 1.53s.  Bootstrap: 1m 17.07s.  Build: 1m 53.31s.  Install: 2.83s.  Post-install: 1.97s.  Total: 3m 16.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.30.2-3fwfvtiko6nrvvnc76szmdw3r2h4x6wy
==> Installing ninja-1.12.0-a7dd7wdzowtgug75wzw5j2mampggbtrr [56/91]
==> No binary for ninja-1.12.0-a7dd7wdzowtgug75wzw5j2mampggbtrr found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-a7dd7wdzowtgug75wzw5j2mampggbtrr
  Stage: 0.99s.  Configure: 18.45s.  Install: 0.02s.  Post-install: 0.03s.  Total: 19.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-a7dd7wdzowtgug75wzw5j2mampggbtrr
==> Installing esp-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs [57/91]
==> No binary for esp-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs
  Stage: 12.99s.  Install: 0.41s.  Post-install: 0.92s.  Total: 14.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs
==> Installing python-venv-1.0-jmf3xpwgp36llmityvwpzym6vyjfkxdb [58/91]
==> No binary for python-venv-1.0-jmf3xpwgp36llmityvwpzym6vyjfkxdb found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-jmf3xpwgp36llmityvwpzym6vyjfkxdb
  Stage: 0.00s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-jmf3xpwgp36llmityvwpzym6vyjfkxdb
==> Installing numactl-2.0.14-v2z4e7kx3h6pkbp5eukrimyxlg3agdoe [59/91]
==> No binary for numactl-2.0.14-v2z4e7kx3h6pkbp5eukrimyxlg3agdoe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-v2z4e7kx3h6pkbp5eukrimyxlg3agdoe
  Stage: 0.30s.  Autoreconf: 4.16s.  Configure: 4.84s.  Build: 1.50s.  Install: 0.55s.  Post-install: 0.02s.  Total: 11.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-v2z4e7kx3h6pkbp5eukrimyxlg3agdoe
==> Installing googletest-1.12.1-rzbbi2ckpe2qq5b5ciy2vh6l7q4aqekk [60/91]
==> No binary for googletest-1.12.1-rzbbi2ckpe2qq5b5ciy2vh6l7q4aqekk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-rzbbi2ckpe2qq5b5ciy2vh6l7q4aqekk
  Stage: 0.14s.  Cmake: 1.45s.  Build: 12.73s.  Install: 0.17s.  Post-install: 0.03s.  Total: 14.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-rzbbi2ckpe2qq5b5ciy2vh6l7q4aqekk
==> Installing netlib-lapack-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho [61/91]
==> No binary for netlib-lapack-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho
  Stage: 0.61s.  Cmake: 5.57s.  Build: 34.97s.  Install: 1.02s.  Post-install: 0.05s.  Total: 42.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho
==> Installing libaec-1.0.6-mfph4ov354umkeurzxvqi3ekzurbhbdt [62/91]
==> No binary for libaec-1.0.6-mfph4ov354umkeurzxvqi3ekzurbhbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-mfph4ov354umkeurzxvqi3ekzurbhbdt
  Stage: 0.58s.  Cmake: 0.78s.  Build: 0.82s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-mfph4ov354umkeurzxvqi3ekzurbhbdt
==> Installing metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer [63/91]
==> No binary for metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer
  Stage: 0.60s.  Cmake: 1.07s.  Build: 1.73s.  Install: 0.21s.  Post-install: 0.03s.  Total: 3.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer
==> Installing jsoncpp-1.9.5-wzn4fc7x42qe56mbycergczjq3o6xjsb [64/91]
==> No binary for jsoncpp-1.9.5-wzn4fc7x42qe56mbycergczjq3o6xjsb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-wzn4fc7x42qe56mbycergczjq3o6xjsb
  Stage: 0.12s.  Cmake: 1.48s.  Build: 2.39s.  Install: 0.11s.  Post-install: 0.04s.  Total: 4.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-wzn4fc7x42qe56mbycergczjq3o6xjsb
==> Installing snappy-1.1.10-2aaao5fzsjhyebjpo2q5fmztepzllp3t [65/91]
==> No binary for snappy-1.1.10-2aaao5fzsjhyebjpo2q5fmztepzllp3t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-2aaao5fzsjhyebjpo2q5fmztepzllp3t
  Stage: 0.22s.  Cmake: 4.10s.  Build: 1.19s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-2aaao5fzsjhyebjpo2q5fmztepzllp3t
==> Installing arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6 [66/91]
==> No binary for arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6
  Stage: 0.21s.  Cmake: 0.37s.  Build: 0.07s.  Install: 0.09s.  Post-install: 0.02s.  Total: 0.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6
==> Installing py-pip-23.1.2-pshwlf7os6o7i3plnxxab3iz5cefrom7 [67/91]
==> No binary for py-pip-23.1.2-pshwlf7os6o7i3plnxxab3iz5cefrom7 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-pshwlf7os6o7i3plnxxab3iz5cefrom7
  Stage: 0.42s.  Install: 2.27s.  Post-install: 0.19s.  Total: 2.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-pshwlf7os6o7i3plnxxab3iz5cefrom7
==> Installing openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsfcdysskfkllwi [68/91]
==> No binary for openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsfcdysskfkllwi found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.5.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsfcdysskfkllwi
  Stage: 6.61s.  Autoreconf: 0.00s.  Configure: 2m 30.26s.  Build: 2m 23.62s.  Install: 25.83s.  Post-install: 0.49s.  Total: 5m 27.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsfcdysskfkllwi
==> Installing Tpmumps-3.0.4-odya6apssbk4pihpwoa5srggfbavteyh [69/91]
==> No binary for Tpmumps-3.0.4-odya6apssbk4pihpwoa5srggfbavteyh found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-odya6apssbk4pihpwoa5srggfbavteyh
  Stage: 1.01s.  Autoreconf: 0.58s.  Configure: 7.18s.  Build: 12.49s.  Install: 0.26s.  Post-install: 0.03s.  Total: 21.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-odya6apssbk4pihpwoa5srggfbavteyh
==> Installing c-blosc-1.21.5-ip4kyy2onqqwcgmwlzf3n32pbuu75yv2 [70/91]
==> No binary for c-blosc-1.21.5-ip4kyy2onqqwcgmwlzf3n32pbuu75yv2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-ip4kyy2onqqwcgmwlzf3n32pbuu75yv2
  Stage: 0.29s.  Cmake: 0.55s.  Build: 0.91s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-ip4kyy2onqqwcgmwlzf3n32pbuu75yv2
==> Installing py-wheel-0.41.2-wx6st4yooc3pde766zyfvlo6aeld2qd3 [71/91]
==> No binary for py-wheel-0.41.2-wx6st4yooc3pde766zyfvlo6aeld2qd3 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-wx6st4yooc3pde766zyfvlo6aeld2qd3
  Stage: 0.49s.  Install: 0.51s.  Post-install: 0.03s.  Total: 1.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-wx6st4yooc3pde766zyfvlo6aeld2qd3
==> Installing py-setuptools-69.2.0-abph553dzypgzq3wbjz7c2iuz556oamw [72/91]
==> No binary for py-setuptools-69.2.0-abph553dzypgzq3wbjz7c2iuz556oamw found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-abph553dzypgzq3wbjz7c2iuz556oamw
  Stage: 0.35s.  Install: 0.79s.  Post-install: 0.10s.  Total: 1.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-abph553dzypgzq3wbjz7c2iuz556oamw
==> Installing parmetis-4.0.3-q62acla2aejjzqusgmo2nxzu7jo5gttv [73/91]
==> No binary for parmetis-4.0.3-q62acla2aejjzqusgmo2nxzu7jo5gttv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-q62acla2aejjzqusgmo2nxzu7jo5gttv
  Stage: 0.55s.  Cmake: 0.79s.  Build: 1.48s.  Install: 0.16s.  Post-install: 0.03s.  Total: 3.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-q62acla2aejjzqusgmo2nxzu7jo5gttv
==> Installing parallel-netcdf-1.12.3-ytsyc4btk6gsje42gdkdkb3slyvnu6ai [74/91]
==> No binary for parallel-netcdf-1.12.3-ytsyc4btk6gsje42gdkdkb3slyvnu6ai found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-ytsyc4btk6gsje42gdkdkb3slyvnu6ai
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 31.65s.  Build: 35.11s.  Install: 1.65s.  Post-install: 0.06s.  Total: 1m 8.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ytsyc4btk6gsje42gdkdkb3slyvnu6ai
==> Installing hdf5-1.12.2-vmbk2tiqqmfrfc34pyz3glcta7i5phbm [75/91]
==> No binary for hdf5-1.12.2-vmbk2tiqqmfrfc34pyz3glcta7i5phbm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-vmbk2tiqqmfrfc34pyz3glcta7i5phbm
  Stage: 0.59s.  Cmake: 29.58s.  Build: 24.69s.  Install: 0.79s.  Post-install: 0.38s.  Total: 56.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-vmbk2tiqqmfrfc34pyz3glcta7i5phbm
==> Installing ipopt-3.14.5-ykdegdh7jwamwr6ktd3yew36osj7d2jn [76/91]
==> No binary for ipopt-3.14.5-ykdegdh7jwamwr6ktd3yew36osj7d2jn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-ykdegdh7jwamwr6ktd3yew36osj7d2jn
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 14.43s.  Build: 1m 47.04s.  Install: 1.03s.  Post-install: 0.04s.  Total: 2m 2.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-ykdegdh7jwamwr6ktd3yew36osj7d2jn
==> Installing py-flit-core-3.9.0-rlwyoo74boheulupbecw7lbx2tsm5ed6 [77/91]
==> No binary for py-flit-core-3.9.0-rlwyoo74boheulupbecw7lbx2tsm5ed6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-rlwyoo74boheulupbecw7lbx2tsm5ed6
  Stage: 0.20s.  Install: 0.69s.  Post-install: 0.05s.  Total: 1.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-rlwyoo74boheulupbecw7lbx2tsm5ed6
==> Installing py-cython-3.0.10-qpkssk77scqp2tfmstrwvacvls4parg2 [78/91]
==> No binary for py-cython-3.0.10-qpkssk77scqp2tfmstrwvacvls4parg2 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-qpkssk77scqp2tfmstrwvacvls4parg2
  Stage: 0.44s.  Install: 2m 34.79s.  Post-install: 0.14s.  Total: 2m 35.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-qpkssk77scqp2tfmstrwvacvls4parg2
==> Installing meson-1.5.1-ykce766i2hes6ragezrnau2gcgfl6jfq [79/91]
==> No binary for meson-1.5.1-ykce766i2hes6ragezrnau2gcgfl6jfq found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.5.1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-ykce766i2hes6ragezrnau2gcgfl6jfq
  Stage: 1.48s.  Install: 1.60s.  Post-install: 0.11s.  Total: 3.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.5.1-ykce766i2hes6ragezrnau2gcgfl6jfq
==> Installing netcdf-c-4.9.2-ww7qaslnn4bcnxlhj6mkggpmwaow3pgd [80/91]
==> No binary for netcdf-c-4.9.2-ww7qaslnn4bcnxlhj6mkggpmwaow3pgd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-ww7qaslnn4bcnxlhj6mkggpmwaow3pgd
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 30.05s.  Build: 15.23s.  Install: 2.03s.  Post-install: 0.05s.  Total: 48.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ww7qaslnn4bcnxlhj6mkggpmwaow3pgd
==> Installing matio-1.5.26-vhvvqfkwtmsn6btozgbtclawb4axgzzl [81/91]
==> No binary for matio-1.5.26-vhvvqfkwtmsn6btozgbtclawb4axgzzl found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-vhvvqfkwtmsn6btozgbtclawb4axgzzl
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 10.63s.  Build: 15.37s.  Install: 0.37s.  Post-install: 0.04s.  Total: 27.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-vhvvqfkwtmsn6btozgbtclawb4axgzzl
==> Installing cgns-4.4.0-6fl7wmnorlt2pwddyhb2vn6xrkeo6hqi [82/91]
==> No binary for cgns-4.4.0-6fl7wmnorlt2pwddyhb2vn6xrkeo6hqi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-6fl7wmnorlt2pwddyhb2vn6xrkeo6hqi
  Stage: 0.43s.  Cmake: 2.51s.  Build: 26.58s.  Install: 0.32s.  Post-install: 0.04s.  Total: 30.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-6fl7wmnorlt2pwddyhb2vn6xrkeo6hqi
==> Installing py-packaging-23.1-dvahsuunc6ml73baz7uj32cpiye2pn6i [83/91]
==> No binary for py-packaging-23.1-dvahsuunc6ml73baz7uj32cpiye2pn6i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-dvahsuunc6ml73baz7uj32cpiye2pn6i
  Stage: 0.31s.  Install: 0.69s.  Post-install: 0.03s.  Total: 1.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-dvahsuunc6ml73baz7uj32cpiye2pn6i
==> Installing trilinos-15.0.0-psqikw4xkf653j5m7qsntjtlt4j463nr [84/91]
==> No binary for trilinos-15.0.0-psqikw4xkf653j5m7qsntjtlt4j463nr found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-psqikw4xkf653j5m7qsntjtlt4j463nr
  Stage: 29.44s.  Cmake: 18.08s.  Build: 12m 57.06s.  Install: 4.84s.  Post-install: 3.29s.  Total: 13m 53.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-psqikw4xkf653j5m7qsntjtlt4j463nr
==> Installing py-pyproject-metadata-0.7.1-t6euafgghuwdsvn5lutjpctga2durq2r [85/91]
==> No binary for py-pyproject-metadata-0.7.1-t6euafgghuwdsvn5lutjpctga2durq2r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-t6euafgghuwdsvn5lutjpctga2durq2r
  Stage: 0.25s.  Install: 0.76s.  Post-install: 0.03s.  Total: 1.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-t6euafgghuwdsvn5lutjpctga2durq2r
==> Installing py-meson-python-0.16.0-p2uhjmkjxu6xunbsrrprvx32pbgq3hxm [86/91]
==> No binary for py-meson-python-0.16.0-p2uhjmkjxu6xunbsrrprvx32pbgq3hxm found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.16.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-p2uhjmkjxu6xunbsrrprvx32pbgq3hxm
  Stage: 0.49s.  Install: 1.27s.  Post-install: 0.03s.  Total: 1.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-p2uhjmkjxu6xunbsrrprvx32pbgq3hxm
==> Installing py-numpy-2.0.1-txxityf3a3enxdg7kyfpltm4wzsah2us [87/91]
==> No binary for py-numpy-2.0.1-txxityf3a3enxdg7kyfpltm4wzsah2us found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-2.0.1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.0.1-txxityf3a3enxdg7kyfpltm4wzsah2us
  Stage: 2.00s.  Install: 56.45s.  Post-install: 0.29s.  Total: 58.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-2.0.1-txxityf3a3enxdg7kyfpltm4wzsah2us
==> Installing nlopt-2.7.1-iu6hbqu2mqf3l7ovq62ceepoivvthmge [88/91]
==> No binary for nlopt-2.7.1-iu6hbqu2mqf3l7ovq62ceepoivvthmge found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-iu6hbqu2mqf3l7ovq62ceepoivvthmge
  Stage: 1.23s.  Cmake: 4.91s.  Build: 5.43s.  Install: 0.20s.  Post-install: 0.04s.  Total: 11.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-iu6hbqu2mqf3l7ovq62ceepoivvthmge
==> Installing platoengine-develop-5hcqbseq2ywkwssagswe2u64f2rjefbo [89/91]
==> No binary for platoengine-develop-5hcqbseq2ywkwssagswe2u64f2rjefbo found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5hcqbseq2ywkwssagswe2u64f2rjefbo/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-5hcqbseq2ywkwssagswe2u64f2rjefbo
  Stage: 0.00s.  Cmake: 4.23s.  Build: 2m 14.61s.  Install: 1.20s.  Post-install: 1.06s.  Total: 2m 21.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5hcqbseq2ywkwssagswe2u64f2rjefbo
==> Installing platoanalyze-develop-nl3usvdr77ftfwlgelj723zihlkdkizv [90/91]
==> No binary for platoanalyze-develop-nl3usvdr77ftfwlgelj723zihlkdkizv found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-nl3usvdr77ftfwlgelj723zihlkdkizv/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-nl3usvdr77ftfwlgelj723zihlkdkizv
  Stage: 0.00s.  Cmake: 3.17s.  Build: 8m 16.25s.  Install: 2.22s.  Post-install: 2.24s.  Total: 8m 24.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-nl3usvdr77ftfwlgelj723zihlkdkizv
==> Installing morphormtests-main-k664mxvkbokwgo45znzor2mvzdxcrxie [91/91]
==> No binary for morphormtests-main-k664mxvkbokwgo45znzor2mvzdxcrxie found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> Error: ProcessError: Command exited with status 1:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.30.2-3fwfvtiko6nrvvnc76szmdw3r2h4x6wy/bin/cmake' '-G' 'Unix Makefiles' '-DCMAKE_INSTALL_PREFIX:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-k664mxvkbokwgo45znzor2mvzdxcrxie' '-DCMAKE_BUILD_TYPE:STRING=RelWithDebInfo' '-DCMAKE_VERBOSE_MAKEFILE:BOOL=ON' '-DCMAKE_INTERPROCEDURAL_OPTIMIZATION:BOOL=OFF' '-DCMAKE_POLICY_DEFAULT_CMP0090:STRING=NEW' '-DCMAKE_FIND_USE_PACKAGE_REGISTRY:BOOL=OFF' '-DCMAKE_EXPORT_COMPILE_COMMANDS:BOOL=ON' '-DCMAKE_INSTALL_RPATH_USE_LINK_PATH:BOOL=ON' '-DCMAKE_INSTALL_RPATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-k664mxvkbokwgo45znzor2mvzdxcrxie/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-k664mxvkbokwgo45znzor2mvzdxcrxie/lib64;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-hmab2aogen3vyhctcq4j6ohkv72l22ed/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-vmbk2tiqqmfrfc34pyz3glcta7i5phbm/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsfcdysskfkllwi/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-jxzudaxbkqjz7cwqrd7wvi34uzyu6d52/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-kqtgbg5nrkhiaxbj5dpfhcwn5jbfzl27/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bqkhagwlcwtzdx3el2vkiv4mdr6oqvm6/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jcxalmcmsxk2eszdrodin66um3oin4f5/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-nunwpq4vskysp2gxkmp4eolojs6cfqvd/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.1-cokksjpolxadoi6x65dp4nye2kpixdre/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-dkslhxwacih4plwt3qzbleu4lxhy6jfm/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2fsbnnnvt2ntikwpqsygtulxaymhqvey/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-v2z4e7kx3h6pkbp5eukrimyxlg3agdoe/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-xnnf4j3gqvz6cnr7o4vhlnsj3mik6mwx/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-nl3usvdr77ftfwlgelj723zihlkdkizv/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5hcqbseq2ywkwssagswe2u64f2rjefbo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-rzbbi2ckpe2qq5b5ciy2vh6l7q4aqekk/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-ykdegdh7jwamwr6ktd3yew36osj7d2jn/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-odya6apssbk4pihpwoa5srggfbavteyh/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-gzh2tvhi7i4fnsjh32objz7loxlgdq2b/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-wzn4fc7x42qe56mbycergczjq3o6xjsb/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-iu6hbqu2mqf3l7ovq62ceepoivvthmge/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-6prxs7ywzbyjbuzn53kbtamc6qwxp72n/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-2.0.1-txxityf3a3enxdg7kyfpltm4wzsah2us/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-orqw5fwmlvv42aawkagjhqwmeqvm7z3b/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-7rvg4e36gzyhghukgxhioybpecwpjw36/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-ik7ljqww36athv5bzlyir7jjsnlk6442/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-kgwzv63iyrpkval3pfoclhfi4aj75ysf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-bq52dnkqzohvezwwrsvdxbbjhs33bv7x/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-tuvycdqpg5jftjkck2yy3z2aq6ohbx66/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-cmuyucau3t4bvfg7xkxii5lukqw2ugw7/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-slzpfsyrjqjrpg4yonjzdnlxxfqzkts4/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-zzavips4vd4m6tgf2wqk2datlaxytfyk/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-fx24infessljncsvdsdmp63pj3uvmxvf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-ijnmdj6fsmv2gesou4vt74r35nn7ckmx/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-psqikw4xkf653j5m7qsntjtlt4j463nr/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-6fl7wmnorlt2pwddyhb2vn6xrkeo6hqi/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-vhvvqfkwtmsn6btozgbtclawb4axgzzl/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ww7qaslnn4bcnxlhj6mkggpmwaow3pgd/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-ip4kyy2onqqwcgmwlzf3n32pbuu75yv2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-gyoppgmn3t5jm6dr5d5bvvekd3lklckf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-2aaao5fzsjhyebjpo2q5fmztepzllp3t/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-hndtqyh2zyun5gnklhwmwcs7nactmuds/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-mfph4ov354umkeurzxvqi3ekzurbhbdt/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ytsyc4btk6gsje42gdkdkb3slyvnu6ai/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-q62acla2aejjzqusgmo2nxzu7jo5gttv/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-7s7bswmbvtciwc7z3elhijfwj3lnysrf/lib64' '-DCMAKE_PREFIX_PATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-nl3usvdr77ftfwlgelj723zihlkdkizv;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5hcqbseq2ywkwssagswe2u64f2rjefbo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-psqikw4xkf653j5m7qsntjtlt4j463nr;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-q62acla2aejjzqusgmo2nxzu7jo5gttv;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ww7qaslnn4bcnxlhj6mkggpmwaow3pgd;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ytsyc4btk6gsje42gdkdkb3slyvnu6ai;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-mfph4ov354umkeurzxvqi3ekzurbhbdt;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-ip4kyy2onqqwcgmwlzf3n32pbuu75yv2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-2aaao5fzsjhyebjpo2q5fmztepzllp3t;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-gyoppgmn3t5jm6dr5d5bvvekd3lklckf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-vhvvqfkwtmsn6btozgbtclawb4axgzzl;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-6fl7wmnorlt2pwddyhb2vn6xrkeo6hqi;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-iu6hbqu2mqf3l7ovq62ceepoivvthmge;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-63xqgytzmhrvr5v4omlifp4p7pxvec6m;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-6prxs7ywzbyjbuzn53kbtamc6qwxp72n;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-2.0.1-txxityf3a3enxdg7kyfpltm4wzsah2us;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-wzn4fc7x42qe56mbycergczjq3o6xjsb;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-ykdegdh7jwamwr6ktd3yew36osj7d2jn;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-odya6apssbk4pihpwoa5srggfbavteyh;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-gzh2tvhi7i4fnsjh32objz7loxlgdq2b;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-rzbbi2ckpe2qq5b5ciy2vh6l7q4aqekk;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-i32uzec47xkwcwt55cmm7yqy42axsyuw;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-vmbk2tiqqmfrfc34pyz3glcta7i5phbm;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsfcdysskfkllwi;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-xnnf4j3gqvz6cnr7o4vhlnsj3mik6mwx;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-v2z4e7kx3h6pkbp5eukrimyxlg3agdoe;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2fsbnnnvt2ntikwpqsygtulxaymhqvey;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-jxzudaxbkqjz7cwqrd7wvi34uzyu6d52;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-kqtgbg5nrkhiaxbj5dpfhcwn5jbfzl27;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-ijnmdj6fsmv2gesou4vt74r35nn7ckmx;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-fx24infessljncsvdsdmp63pj3uvmxvf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-zzavips4vd4m6tgf2wqk2datlaxytfyk;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-slzpfsyrjqjrpg4yonjzdnlxxfqzkts4;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-cmuyucau3t4bvfg7xkxii5lukqw2ugw7;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-hndtqyh2zyun5gnklhwmwcs7nactmuds;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bqkhagwlcwtzdx3el2vkiv4mdr6oqvm6;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-nunwpq4vskysp2gxkmp4eolojs6cfqvd;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-7rvg4e36gzyhghukgxhioybpecwpjw36;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-ik7ljqww36athv5bzlyir7jjsnlk6442;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-kgwzv63iyrpkval3pfoclhfi4aj75ysf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.30.2-3fwfvtiko6nrvvnc76szmdw3r2h4x6wy;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-7s7bswmbvtciwc7z3elhijfwj3lnysrf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.1-cokksjpolxadoi6x65dp4nye2kpixdre;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-bq52dnkqzohvezwwrsvdxbbjhs33bv7x;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-tuvycdqpg5jftjkck2yy3z2aq6ohbx66;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-dkslhxwacih4plwt3qzbleu4lxhy6jfm;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-orqw5fwmlvv42aawkagjhqwmeqvm7z3b;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jcxalmcmsxk2eszdrodin66um3oin4f5;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ofxssie2h5x7xegvhiupvqep5oq5ls7y;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-hmab2aogen3vyhctcq4j6ohkv72l22ed' '-DPLATO_DIR:FILEPATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5hcqbseq2ywkwssagswe2u64f2rjefbo' '-DANALYZE=ON' '-DANALYZE_MPMD_BINARY=analyze_MPMD' '-DANALYZE_BINARY_DIR:FILEPATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-nl3usvdr77ftfwlgelj723zihlkdkizv' '-DSTK_ENABLED=ON' '-DESP_ENABLED=ON' '-DESP_LIB_DIR:PATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs/lib' '-DESP_INC_DIR:PATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs/include' '-DENABLE_PRUNE=ON' '-DCMAKE_C_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsfcdysskfkllwi/bin/mpicc' '-DCMAKE_CXX_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsfcdysskfkllwi/bin/mpic++' '-DCMAKE_Fortran_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsfcdysskfkllwi/bin/mpif90' '-DMPI_BASE_DIR:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsfcdysskfkllwi' '/projects/NT_Morph/morphormtests'

1 error found in build log:
     31    Trilinos_CXX_COMPILER     /projects/NT_Morph/spack/opt/spack/linux-u
           buntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsf
           cdysskfkllwi/bin/mpic++
     32    Trilinos_C_COMPILER       /projects/NT_Morph/spack/opt/spack/linux-u
           buntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsf
           cdysskfkllwi/bin/mpicc
     33    Trilinos_Fortran_COMPILER /projects/NT_Morph/spack/opt/spack/linux-u
           buntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3ybsf
           cdysskfkllwi/bin/mpif90
     34    -- Found PLATOANALYZE_MPIEXEC=/projects/NT_Morph/spack/opt/spack/lin
           ux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-e3bzh3jlhfzoc2e3
           ybsfcdysskfkllwi/bin/mpirun
     35    -- ANALYZE_MPMD_BINARY variable already set
     36    -- Using analyze_MPMD
  >> 37    CMake Error at analyzetests/unittests/CMakeLists.txt:48 (file):
     38      file COPY cannot find
     39      "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
           gcc-11.4.0/platoanalyze-develop-nl3usvdr77ftfwlgelj723zihlkdkizv/bin
           /AugLagStressCriterionUnitTests":
     40      No such file or directory.
     41    
     42    
     43    -- Configuring incomplete, errors occurred!

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-morphormtests-main-k664mxvkbokwgo45znzor2mvzdxcrxie/spack-build-out.txt

==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.05 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.19 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.08 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   12.45 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  12.45 sec*proc (1 test)
small    =   1.35 sec*proc (4 tests)

Total Test time (real) =  13.80 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
No tests were found!!!
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized 1 spec:
 -   2hhgwdd  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  3fwfvti      ^cmake@3.30.2%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo patches=dbc3892 arch=linux-ubuntu22.04-cascadelake
[+]  u2gbvqv          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  2cy7mrb              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hjoq2ya                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7s7bswm              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  6j2qt3w                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  2ytehbv              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  peh4lnw                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
[+]  dkslhxw          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  cokksjp          ^zlib-ng@2.2.1%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2fwg7pz      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  bqkhagw          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jcxalmc              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  nunwpq4              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  eyq35ih      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  x677t3g          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  orqw5fw              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  7rvg4e3              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ik7ljqw                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  kgwzv63                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bq52dnk              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cmuyuca              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  plpa7ee                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  zkl4wao                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  slzpfsy              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zzavips              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  tuvycdq              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  fx24inf              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ijnmdj6              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hmab2ao      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  3x52rrg      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ofxssie      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ipnt2rp      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   jxehbse          ^openmpi@5.0.5%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  g5muoaf              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2klqbkr                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  tocgsdi                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  nz66k2l              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lfbu5u2              ^hwloc@2.11.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  kqtgbg5                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fiuud7w                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2fsbnnn              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pyo4ram              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  slfm4jn                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  v2z4e7k              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  l7wgowl              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  th34kyw                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  g7bwqrh                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  iex4sr6                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t3mx6wx              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4jxa2xg          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  i32uzec      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e3fe4zx      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   zg5nznm          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  4z7h3yf          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  eijdh4f          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   4mzauyz          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   hzqpm7o              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   pjewnun              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   5qfttjg              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uko5too              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   6fm7iij              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  ip4kyy2                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  gyoppgm                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2aaao5f                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mfph4ov                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  hndtqyh                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  gzh2tvh              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   6y42f4i              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nrltely              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  3qzbgqq              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   gvftf4i      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  w2r32mf          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  rzbbi2c          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ykdegdh          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  odya6ap              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wzn4fc7          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  iu6hbqu          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  jmf3xpw              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  63xqgyt              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6prxs7y                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  txxityf          ^py-numpy@2.0.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  qpkssk7              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  abph553                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p2uhjmk              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  ykce766                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  a7dd7wd                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  v7oab5u                          ^re2c@3.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  dvahsuu                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  rlwyoo7                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  t6euafg                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  pshwlf7              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  wx6st4y              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-3x52rrgfceacdipz6wppjxqgybxcwkg2)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-hmab2aogen3vyhctcq4j6ohkv72l22ed
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-hndtqyh2zyun5gnklhwmwcs7nactmuds
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-slfm4jnje57wm5k2ipucoigkgbflwgw3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-6prxs7ywzbyjbuzn53kbtamc6qwxp72n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-zzavips4vd4m6tgf2wqk2datlaxytfyk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-i32uzec47xkwcwt55cmm7yqy42axsyuw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-wzn4fc7x42qe56mbycergczjq3o6xjsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-2cy7mrbviduyiwy535xlw4w2b4lev5n7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-slzpfsyrjqjrpg4yonjzdnlxxfqzkts4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-kgwzv63iyrpkval3pfoclhfi4aj75ysf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-tocgsdiism7g5ifdql4ycqeoxfp64c3x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-nunwpq4vskysp2gxkmp4eolojs6cfqvd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.1-cokksjpolxadoi6x65dp4nye2kpixdre
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-ijnmdj6fsmv2gesou4vt74r35nn7ckmx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jcxalmcmsxk2eszdrodin66um3oin4f5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ofxssie2h5x7xegvhiupvqep5oq5ls7y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-zkl4waovuh6vo5sjdw57kb7febsny6tr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-2klqbkrlljemwt7e72slxwp56lqb6ig4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-ik7ljqww36athv5bzlyir7jjsnlk6442
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bqkhagwlcwtzdx3el2vkiv4mdr6oqvm6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-7s7bswmbvtciwc7z3elhijfwj3lnysrf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-2aaao5fzsjhyebjpo2q5fmztepzllp3t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-peh4lnw54qbilyk7u4v7ckcqnfrf5cr3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-dkslhxwacih4plwt3qzbleu4lxhy6jfm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-4jxa2xg274fqubxwv7oddct3cwuigoo4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-gzh2tvhi7i4fnsjh32objz7loxlgdq2b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-mfph4ov354umkeurzxvqi3ekzurbhbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-rzbbi2ckpe2qq5b5ciy2vh6l7q4aqekk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-orqw5fwmlvv42aawkagjhqwmeqvm7z3b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-gyoppgmn3t5jm6dr5d5bvvekd3lklckf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-pyo4ramhwoqd33r5mvvaxpsfemqv7acq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-7rvg4e36gzyhghukgxhioybpecwpjw36
==> Installing cuda-11.8.0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42 [39/79]
==> No binary for cuda-11.8.0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42
  Stage: 1m 6.37s.  Install: 1m 42.37s.  Post-install: 7.54s.  Total: 2m 56.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2fsbnnnvt2ntikwpqsygtulxaymhqvey
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-tuvycdqpg5jftjkck2yy3z2aq6ohbx66
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-iex4sr6dpmqbxhihv7ruw2o6nfmkcsww
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-u2gbvqv7j5tjcfquzvtevyxd4qdk6ayl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-63xqgytzmhrvr5v4omlifp4p7pxvec6m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-odya6apssbk4pihpwoa5srggfbavteyh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-plpa7eecxfyyqplh272n6jv63it2d3gl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-ip4kyy2onqqwcgmwlzf3n32pbuu75yv2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-v2z4e7kx3h6pkbp5eukrimyxlg3agdoe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-kqtgbg5nrkhiaxbj5dpfhcwn5jbfzl27
==> Installing kokkos-nvcc-wrapper-4.3.01-pjewnunh4natvp6htoirv5mnscy6v6vv [50/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-pjewnunh4natvp6htoirv5mnscy6v6vv found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-pjewnunh4natvp6htoirv5mnscy6v6vv
  Stage: 1.72s.  Install: 0.00s.  Post-install: 0.02s.  Total: 1.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-pjewnunh4natvp6htoirv5mnscy6v6vv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-bq52dnkqzohvezwwrsvdxbbjhs33bv7x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-fx24infessljncsvdsdmp63pj3uvmxvf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.30.2-3fwfvtiko6nrvvnc76szmdw3r2h4x6wy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-ykdegdh7jwamwr6ktd3yew36osj7d2jn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-cmuyucau3t4bvfg7xkxii5lukqw2ugw7
==> Installing hwloc-2.11.1-lfbu5u2oic5i5hufvnsy6ovh4mx3netv [56/79]
==> No binary for hwloc-2.11.1-lfbu5u2oic5i5hufvnsy6ovh4mx3netv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-lfbu5u2oic5i5hufvnsy6ovh4mx3netv
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 24.28s.  Build: 6.60s.  Install: 1.50s.  Post-install: 0.11s.  Total: 32.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-lfbu5u2oic5i5hufvnsy6ovh4mx3netv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.40.0-2ytehbvjgrhl6rg4tqosrikw6vfdbkvf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr
==> Installing pmix-5.0.2-t3mx6wxcbwppekfo5hdsghuergrjjk4x [59/79]
==> No binary for pmix-5.0.2-t3mx6wxcbwppekfo5hdsghuergrjjk4x found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/28/28227ff2ba925da2c3fece44502f23a91446017de0f5a58f5cea9370c514b83c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-t3mx6wxcbwppekfo5hdsghuergrjjk4x
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 38.47s.  Build: 1m 6.51s.  Install: 6.81s.  Post-install: 0.11s.  Total: 1m 52.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-t3mx6wxcbwppekfo5hdsghuergrjjk4x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-g5muoafklvc2rpkpuzelunftn7ytl5bn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-th34kywdugnhi2z4ojvfuwt7j3vjlkwz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-jmf3xpwgp36llmityvwpzym6vyjfkxdb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-nz66k2l2z2gdpljfuyvbdamttbnn26iv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-l7wgowl3pzamathzfyiwtfj727uojw3l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-2.0.1-txxityf3a3enxdg7kyfpltm4wzsah2us
==> Installing openmpi-5.0.5-jxehbseqdxzugj2zkizthxjjnql5anii [67/79]
==> No binary for openmpi-5.0.5-jxehbseqdxzugj2zkizthxjjnql5anii found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/65/6588d57c0a4bd299a24103f4e196051b29e8b55fbda49e11d5b3d32030a32776.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.5-jxehbseqdxzugj2zkizthxjjnql5anii
  Stage: 4.21s.  Autoreconf: 0.00s.  Configure: 2m 31.06s.  Build: 2m 24.05s.  Install: 25.72s.  Post-install: 0.50s.  Total: 5m 25.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-jxehbseqdxzugj2zkizthxjjnql5anii
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-iu6hbqu2mqf3l7ovq62ceepoivvthmge
==> Installing parmetis-4.0.3-nrltelyz7tf45zl3pb5bpl5dxurokmgr [69/79]
==> No binary for parmetis-4.0.3-nrltelyz7tf45zl3pb5bpl5dxurokmgr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-nrltelyz7tf45zl3pb5bpl5dxurokmgr
  Stage: 0.12s.  Cmake: 0.82s.  Build: 1.48s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-nrltelyz7tf45zl3pb5bpl5dxurokmgr
==> Installing hdf5-1.12.2-ipnt2rp2rv7vhmmqy3unqpcriuy4cgy5 [70/79]
==> No binary for hdf5-1.12.2-ipnt2rp2rv7vhmmqy3unqpcriuy4cgy5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ipnt2rp2rv7vhmmqy3unqpcriuy4cgy5
  Stage: 0.31s.  Cmake: 29.67s.  Build: 24.88s.  Install: 0.86s.  Post-install: 0.39s.  Total: 56.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ipnt2rp2rv7vhmmqy3unqpcriuy4cgy5
==> Installing amgx-2.3.0-zg5nznmcvq5o72zpnkyhcqgzxead5pia [71/79]
==> No binary for amgx-2.3.0-zg5nznmcvq5o72zpnkyhcqgzxead5pia found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-zg5nznmcvq5o72zpnkyhcqgzxead5pia
  Stage: 0.48s.  Cmake: 4.74s.  Build: 5m 19.41s.  Install: 3.82s.  Post-install: 4.50s.  Total: 5m 33.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-zg5nznmcvq5o72zpnkyhcqgzxead5pia
==> Installing parallel-netcdf-1.12.3-6y42f4igpauerkzn6icy5qd2qmyiwflg [72/79]
==> No binary for parallel-netcdf-1.12.3-6y42f4igpauerkzn6icy5qd2qmyiwflg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-6y42f4igpauerkzn6icy5qd2qmyiwflg
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 31.80s.  Build: 35.19s.  Install: 1.61s.  Post-install: 0.06s.  Total: 1m 8.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6y42f4igpauerkzn6icy5qd2qmyiwflg
==> Installing cgns-4.4.0-hzqpm7obzylecwgx22jvmqhpss75noqv [73/79]
==> No binary for cgns-4.4.0-hzqpm7obzylecwgx22jvmqhpss75noqv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-hzqpm7obzylecwgx22jvmqhpss75noqv
  Stage: 0.07s.  Cmake: 2.58s.  Build: 26.75s.  Install: 0.33s.  Post-install: 0.05s.  Total: 29.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-hzqpm7obzylecwgx22jvmqhpss75noqv
==> Installing matio-1.5.26-5qfttjgzzlujkuroswd27iyjstt4uded [74/79]
==> No binary for matio-1.5.26-5qfttjgzzlujkuroswd27iyjstt4uded found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-5qfttjgzzlujkuroswd27iyjstt4uded
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 10.85s.  Build: 15.47s.  Install: 0.34s.  Post-install: 0.05s.  Total: 27.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-5qfttjgzzlujkuroswd27iyjstt4uded
==> Installing netcdf-c-4.9.2-6fm7iijok6apiyn347w2yj37r72yduzq [75/79]
==> No binary for netcdf-c-4.9.2-6fm7iijok6apiyn347w2yj37r72yduzq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-6fm7iijok6apiyn347w2yj37r72yduzq
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 30.35s.  Build: 15.34s.  Install: 2.04s.  Post-install: 0.06s.  Total: 48.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-6fm7iijok6apiyn347w2yj37r72yduzq
==> Installing trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd [76/79]
==> No binary for trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd
  Stage: 3.08s.  Cmake: 44.71s.  Build: 32m 19.11s.  Install: 6.55s.  Post-install: 4.46s.  Total: 33m 18.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd
==> Installing platoengine-develop-gvftf4i2xo2ej42w7bluve427zrsm4f3 [77/79]
==> No binary for platoengine-develop-gvftf4i2xo2ej42w7bluve427zrsm4f3 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-gvftf4i2xo2ej42w7bluve427zrsm4f3/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-gvftf4i2xo2ej42w7bluve427zrsm4f3
  Stage: 0.00s.  Cmake: 10.96s.  Build: 5m 1.00s.  Install: 1.31s.  Post-install: 1.11s.  Total: 5m 14.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-gvftf4i2xo2ej42w7bluve427zrsm4f3
==> Installing platoanalyze-develop-e3fe4zxlcgecubbkqsykgdhaf6m3t72y [78/79]
==> No binary for platoanalyze-develop-e3fe4zxlcgecubbkqsykgdhaf6m3t72y found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

16 errors found in build log:
     257    /projects/NT_Morph/analyze/src/utilities/InverseMetadata.cpp(69): w
            arning #68-D: integer conversion resulted in a change of sign
     258    
     259    /projects/NT_Morph/analyze/src/utilities/InverseMetadata.cpp(89): w
            arning #68-D: integer conversion resulted in a change of sign
     260    
     261    /projects/NT_Morph/analyze/src/manufacturing/CriterionOverhangAngle
            _def.hpp(96): warning #20178-D: Implicit capture of 'this' in exten
            ded lambda expression
     262    
  >> 263    /projects/NT_Morph/analyze/src/manufacturing/CriterionOverhangAngle
            _def.hpp(105): error: An extended __host__ __device__ lambda cannot
             be defined inside an extended __host__ __device__  lambda expressi
            on("operator()").
     264    
     265    /projects/NT_Morph/analyze/src/manufacturing/CriterionOverhangAngle
            _def.hpp(68): warning #177-D: variable "tCosineTargetOverhangAngle"
             was declared but never referenced
     266    
     267    /projects/NT_Morph/analyze/src/manufacturing/CriterionOverhangAngle
            _def.hpp(69): warning #177-D: variable "tHeavisideProjectionSharpne
            ss" was declared but never referenced
     268    
  >> 269    /projects/NT_Morph/analyze/src/manufacturing/LocalMeasureOverhangAn
            gle_def.hpp(91): error: The enclosing parent function ("computeLoca
            lMeasure") for an extended __host__ __device__ lambda cannot have p
            rivate or protected access within its class
     270    
     271    [ 11%] Linking CXX executable BamG_UnitTester
     272    cd /projects/NT_Morph/analyze/build/unit_tests/BamG/unittest && /pr
            ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
            1.4.0/cmake-3.30.2-3fwfvtiko6nrvvnc76szmdw3r2h4x6wy/bin/cmake -E cm
            ake_link_script CMakeFiles/BamG_UnitTester.dir/link.txt --verbose=1
     273    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/openmpi-5.0.5-jxehbseqdxzugj2zkizthxjjnql5anii/bin/mpic++ 
              -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -We
            xt-lambda-captures-this -arch=sm_86    -Xcudafe --diag_suppress=esa
            _on_defaulted_function_ignored -O2 -g -DNDEBUG -rdynamic -DKOKKOS_D
            EPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 -arch=sm_86 C
            MakeFiles/BamG_UnitTester.dir/UnitMain.cpp.o CMakeFiles/BamG_UnitTe
            ster.dir/Plato_Test_BamG.cpp.o -o BamG_UnitTester  -Wl,-rpath,/proj
            ects/NT_Morph/analyze/build/unit_tests/BamG:/projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib:/projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-3qzbgqqe
            dfkikqq7tvj3zijmml65d4a2/lib:/projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-hzqpm7obzylecwgx22
            jvmqhpss75noqv/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu2
            2.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-nrltelyz7tf45zl3pb5bpl5d
            xurokmgr/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer/
            lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/parallel-netcdf-1.12.3-6y42f4igpauerkzn6icy5qd2qmyiwfl
            g/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/netcdf-c-4.9.2-6fm7iijok6apiyn347w2yj37r72yduzq/lib:
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cuda-11.8.0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42/lib64:/projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/netlib-lapack-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho/lib:/projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/openblas-0.3.27-gzh2tvhi7i4fnsjh32objz7loxlgdq2b/lib:/projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwl
            oc-2.11.1-lfbu5u2oic5i5hufvnsy6ovh4mx3netv/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.
            0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib:::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::: ../libBamGlib.so /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libmuelu-adapters.so.15.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libmuel
            u.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
            adelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd
            /lib/libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
            ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy
            7f4sqpsei23dq3qd/lib/libifpack2.so.15.0 /projects/NT_Morph/spack/op
            t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4m
            zauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libamesos2.so.15.0 /projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
            inos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libml.so.15.0 /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libgaleri
            -xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei2
            3dq3qd/lib/libgaleri-epetra.so.15.0 /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauy
            zqymnz7jiy7f4sqpsei23dq3qd/lib/libifpack.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
            15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libamesos.so.15.0 /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libtrilino
            sss.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3
            qd/lib/libpercept.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
            ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy
            7f4sqpsei23dq3qd/lib/libintrepid.so.15.0 /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4
            mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libstk_expreval.so.15.0 /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libstk_emend
            .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/
            lib/libstk_balance_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymn
            z7jiy7f4sqpsei23dq3qd/lib/libstk_tools_lib.so.15.0 /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
            s-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libstk_transfer_utils
            _lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq
            3qd/lib/libstk_transfer.so.15.0 /projects/NT_Morph/spack/opt/spack/
            linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqym
            nz7jiy7f4sqpsei23dq3qd/lib/libstk_io_util.so.15.0 /projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
            -15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libstk_io.so.15.0 /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libstk_me
            sh_base.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei2
            3dq3qd/lib/libshards.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7
            jiy7f4sqpsei23dq3qd/lib/libstk_search.so.15.0 /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libstk_math.so.15.0 /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libstk_topo
            logy.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq
            3qd/lib/libzoltan2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7ji
            y7f4sqpsei23dq3qd/lib/libstk_coupling.so.15.0 /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libstk_util_command_line.s
            o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
            lake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/li
            b/libstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7ji
            y7f4sqpsei23dq3qd/lib/libstk_util_registry.so.15.0 /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
            s-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libstk_util_env.so.15
            .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/li
            bstk_util_parallel.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7ji
            y7f4sqpsei23dq3qd/lib/libstk_util_util.so.15.0 /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
            .0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libanasazitpetra.so.15.0 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libMo
            deLaplace.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpse
            i23dq3qd/lib/libanasaziepetra.so.15.0 /projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mza
            uyzqymnz7jiy7f4sqpsei23dq3qd/lib/libanasazi.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
            os-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libbelosxpetra.so.15
            .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/li
            bbelostpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sq
            psei23dq3qd/lib/libbelosepetra.so.15.0 /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mz
            auyzqymnz7jiy7f4sqpsei23dq3qd/lib/libbelos.so.15.0 /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
            s-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libaztecoo.so.15.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libxpet
            ra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23
            dq3qd/lib/libxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7j
            iy7f4sqpsei23dq3qd/lib/libepetraext.so.15.0 /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libtriutils.so.15.0 /project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libnemesis.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib
            /libio_info_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
            untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f
            4sqpsei23dq3qd/lib/libIonit.so.15.0 /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauy
            zqymnz7jiy7f4sqpsei23dq3qd/lib/libIotr.so.15.0 /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
            .0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libIohb.so.15.0 /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libIogs.so.15.
            0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/lib
            Iotm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq
            3qd/lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
            untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f
            4sqpsei23dq3qd/lib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spa
            ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyz
            qymnz7jiy7f4sqpsei23dq3qd/lib/libIonull.so.15.0 /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
            5.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libIocgns.so.15.0 /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libIopg.so.
            15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/
            libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpse
            i23dq3qd/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7
            jiy7f4sqpsei23dq3qd/lib/libIoss.so.15.0 /projects/NT_Morph/spack/op
            t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4m
            zauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libpamgen_extras.so.15.0 /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libpamgen.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib
            /libzoltan.so.15.0 -lm /projects/NT_Morph/spack/opt/spack/linux-ubu
            ntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijm
            ml65d4a2/lib/libz.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-hzqpm7obzylecwgx22jvmqhpss
            75noqv/lib/libcgns.so /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-nrltelyz7tf45zl3pb5bp
            l5dxurokmgr/lib/libparmetis.so /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-uko5too2kalhjri
            mnrmksqdn7ksjhwer/lib/libmetis.so /projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzq
            ymnz7jiy7f4sqpsei23dq3qd/lib/libaprepro_lib.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
            os-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libmapvarlib.so.15.0
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libs
            uplib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
            cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23d
            q3qd/lib/libsupes.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
            ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy
            7f4sqpsei23dq3qd/lib/libexodus_for.so.15.0 /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
            -4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libsuplib_cpp.so.15.0 /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libsuplib_c.
            so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/l
            ib/libchaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
            22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqp
            sei23dq3qd/lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mz
            auyzqymnz7jiy7f4sqpsei23dq3qd/lib/libexodus.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parall
            el-netcdf-1.12.3-6y42f4igpauerkzn6icy5qd2qmyiwflg/lib/libpnetcdf.so
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/netcdf-c-4.9.2-6fm7iijok6apiyn347w2yj37r72yduzq/lib/libne
            tcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/l
            ib/libtacho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
            22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqp
            sei23dq3qd/lib/libtpetraext.so.15.0 /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauy
            zqymnz7jiy7f4sqpsei23dq3qd/lib/libtpetrainout.so.15.0 /projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
            inos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libtpetra.so.15.0 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libtp
            etraclassic.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
            22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqp
            sei23dq3qd/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/s
            pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-2fwg7pzxy
            zvxpvhfq7qc7uwbt44nqe42/lib64/libcusolver.so /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
            .0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libepetra.so.15.0 /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libminitensor.
            so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/l
            ib/libsacado.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sq
            psei23dq3qd/lib/libteuchoskokkoscomm.so.15.0 /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
            .0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libteuchoskokkoscompat.so.1
            5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/l
            ibteuchosnumerics.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
            ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy
            7f4sqpsei23dq3qd/lib/libteuchoscomm.so.15.0 /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libteuchosparameterlist.so.1
            5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/l
            ibteuchosparser.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
            untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f
            4sqpsei23dq3qd/lib/libkokkoskernels.so.15.0 /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-
            3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho/lib/liblapack.so /projects/
            NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/o
            penblas-0.3.27-gzh2tvhi7i4fnsjh32objz7loxlgdq2b/lib/libopenblas.so 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer/lib/libmetis.
            so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/li
            bteuchosremainder.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
            ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy
            7f4sqpsei23dq3qd/lib/libteuchoscore.so.15.0 /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libkokkossimd.so.15.0 /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libkokkosal
            gorithms.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
            04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4mzauyzqymnz7jiy7f4sqpsei
            23dq3qd/lib/libkokkoscontainers.so.15.0 /projects/NT_Morph/spack/op
            t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4m
            zauyzqymnz7jiy7f4sqpsei23dq3qd/lib/libkokkoscore.so.15.0 /usr/lib/x
            86_64-linux-gnu/libdl.a /projects/NT_Morph/spack/opt/spack/linux-ub
            untu22.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-lfbu5u2oic5i5hufvnsy6
            ovh4mx3netv/lib/libhwloc.so /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-2fwg7pzxyzvxpvhfq7
            qc7uwbt44nqe42/lib64/libcublas.so /projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-2fwg7pzxyzvx
            pvhfq7qc7uwbt44nqe42/lib64/libcublasLt.so /projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-2fwg
            7pzxyzvxpvhfq7qc7uwbt44nqe42/lib64/libculibos.a /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.
            0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42/lib64/libcufft.so /projects/NT_M
            orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-
            11.8.0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42/lib64/libcudart.so -ldl -Wl
            ,-Bstatic -lrt -Wl,-Bdynamic /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwcta
            unhgxobcwldbdu5l/lib/libboost_stacktrace_from_exception-mt.so /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libboost_stac
            ktrace_from_exception.so /projects/NT_Morph/spack/opt/spack/linux-u
            buntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhg
            xobcwldbdu5l/lib/libboost_filesystem-mt.so /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2
            r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libboost_filesystem.so /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libboost_graph-mt
            .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libb
            oost_graph.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
            cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5
            l/lib/libboost_program_options.so /projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7
            rwctaunhgxobcwldbdu5l/lib/libboost_program_options-mt.so /projects/
            NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/b
            oost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libboost_regex.so 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libboost
            _regex-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l
            /lib/libboost_wserialization.so /projects/NT_Morph/spack/opt/spack/
            linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rw
            ctaunhgxobcwldbdu5l/lib/libboost_serialization.so /projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
            85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libboost_serialization-mt
            .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libb
            oost_wserialization-mt.so /projects/NT_Morph/spack/opt/spack/linux-
            ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunh
            gxobcwldbdu5l/lib/libboost_stacktrace_basic.so /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.
            0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libboost_stacktrace_addr2lin
            e-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/
            libboost_stacktrace_basic-mt.so /projects/NT_Morph/spack/opt/spack/
            linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rw
            ctaunhgxobcwldbdu5l/lib/libboost_stacktrace_noop.so /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
            1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libboost_stacktrace_noo
            p-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/
            libboost_stacktrace_backtrace-mt.so /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4n
            t7rwctaunhgxobcwldbdu5l/lib/libboost_stacktrace_addr2line.so /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwldbdu5l/lib/libboost_stack
            trace_backtrace.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
            2.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7rwctaunhgxobcwl
            dbdu5l/lib/libboost_system-mt.so /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7r
            wctaunhgxobcwldbdu5l/lib/libboost_system.so
  >> 274    /projects/NT_Morph/analyze/src/manufacturing/LocalMeasureOverhangAn
            gle_def.hpp(153): error: The enclosing parent function ("computeOut
            putMeasure") for an extended __host__ __device__ lambda cannot have
             private or protected access within its class
     275    
  >> 276    /projects/NT_Morph/analyze/src/manufacturing/LocalMeasureOverhangAn
            gle_def.hpp(187): error: The enclosing parent function ("computeOut
            putMeasure") for an extended __host__ __device__ lambda cannot have
             private or protected access within its class
     277    
     278    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     279    [ 11%] Built target BamG_UnitTester
     280    [ 11%] Building CXX object src/CMakeFiles/analyzelib.dir/elliptic/m
            echanical/linear/LocalMeasureVonMises.cpp.o
     281    cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-j
            xehbseqdxzugj2zkizthxjjnql5anii/bin/mpic++ -DHAVE_AMGX -DKOKKOS_DEP
            ENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_ELLIPTIC 
            -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DP
            LATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -DPLATO_PARABO
            LIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS -I/projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/es
            p-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs/include -I/projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python
            -3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr/include/python3.11 -I/proj
            ects/NT_Morph/analyze/src -I/projects/NT_Morph/analyze/src/mesh -I/
            projects/NT_Morph/analyze/build/src -I/projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-
            gvftf4i2xo2ej42w7bluve427zrsm4f3/include -I/projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-zg5n
            znmcvq5o72zpnkyhcqgzxead5pia/include -isystem /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/include -isystem /projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arbo
            rx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6/include -isystem /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6/include/details -isyst
            em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/cuda-11.8.0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42/targets/x8
            6_64-linux/include -isystem /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-lfbu5u2oic5i5hufv
            nsy6ovh4mx3netv/include -isystem /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7r
            wctaunhgxobcwldbdu5l/include -isystem /projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-gzh2
            tvhi7i4fnsjh32objz7loxlgdq2b/include -isystem /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapac
            k-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho/include -isystem /project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer/include -isystem /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/parmetis-4.0.3-nrltelyz7tf45zl3pb5bpl5dxurokmgr/include -isyst
            em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2/include -is
            ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/netcdf-c-4.9.2-6fm7iijok6apiyn347w2yj37r72yduzq/incl
            ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6y42f4igpauerkzn6icy5q
            d2qmyiwflg/include -isystem /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-hzqpm7obzylecwgx22j
            vmqhpss75noqv/include -march=skylake-avx512 -mtune=skylake-avx512  
            -extended-lambda -Wext-lambda-captures-this -arch=sm_86    -Xcudafe
             --diag_suppress=esa_on_defaulted_function_ignored -O2 -g -DNDEBUG 
            -fPIC -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda 
            -Wext-lambda-captures-this -arch=sm_86 -MD -MT src/CMakeFiles/analy
            zelib.dir/elliptic/mechanical/linear/LocalMeasureVonMises.cpp.o -MF
             CMakeFiles/analyzelib.dir/elliptic/mechanical/linear/LocalMeasureV
            onMises.cpp.o.d -o CMakeFiles/analyzelib.dir/elliptic/mechanical/li
            near/LocalMeasureVonMises.cpp.o -c /projects/NT_Morph/analyze/src/e
            lliptic/mechanical/linear/LocalMeasureVonMises.cpp
     282    [ 12%] Building CXX object src/CMakeFiles/analyzelib.dir/elliptic/m
            echanical/linear/LocalMeasureTensileEnergyDensity.cpp.o
     283    cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-j
            xehbseqdxzugj2zkizthxjjnql5anii/bin/mpic++ -DHAVE_AMGX -DKOKKOS_DEP
            ENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_ELLIPTIC 
            -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DP
            LATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -DPLATO_PARABO
            LIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS -I/projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/es
            p-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs/include -I/projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python
            -3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr/include/python3.11 -I/proj
            ects/NT_Morph/analyze/src -I/projects/NT_Morph/analyze/src/mesh -I/
            projects/NT_Morph/analyze/build/src -I/projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-
            gvftf4i2xo2ej42w7bluve427zrsm4f3/include -I/projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-zg5n
            znmcvq5o72zpnkyhcqgzxead5pia/include -isystem /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/include -isystem /projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arbo
            rx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6/include -isystem /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6/include/details -isyst
            em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/cuda-11.8.0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42/targets/x8
            6_64-linux/include -isystem /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-lfbu5u2oic5i5hufv
            nsy6ovh4mx3netv/include -isystem /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7r
            wctaunhgxobcwldbdu5l/include -isystem /projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-gzh2
            tvhi7i4fnsjh32objz7loxlgdq2b/include -isystem /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapac
            k-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho/include -isystem /project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer/include -isystem /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/parmetis-4.0.3-nrltelyz7tf45zl3pb5bpl5dxurokmgr/include -isyst
            em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2/include -is
            ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/netcdf-c-4.9.2-6fm7iijok6apiyn347w2yj37r72yduzq/incl
            ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6y42f4igpauerkzn6icy5q
            d2qmyiwflg/include -isystem /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-hzqpm7obzylecwgx22j
            vmqhpss75noqv/include -march=skylake-avx512 -mtune=skylake-avx512  
            -extended-lambda -Wext-lambda-captures-this -arch=sm_86    -Xcudafe
             --diag_suppress=esa_on_defaulted_function_ignored -O2 -g -DNDEBUG 
            -fPIC -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda 
            -Wext-lambda-captures-this -arch=sm_86 -MD -MT src/CMakeFiles/analy
            zelib.dir/elliptic/mechanical/linear/LocalMeasureTensileEnergyDensi
            ty.cpp.o -MF CMakeFiles/analyzelib.dir/elliptic/mechanical/linear/L
            ocalMeasureTensileEnergyDensity.cpp.o.d -o CMakeFiles/analyzelib.di
            r/elliptic/mechanical/linear/LocalMeasureTensileEnergyDensity.cpp.o
             -c /projects/NT_Morph/analyze/src/elliptic/mechanical/linear/Local
            MeasureTensileEnergyDensity.cpp
     284    [ 12%] Building CXX object src/CMakeFiles/analyzelib.dir/elliptic/m
            echanical/linear/Plato_AugLagStressCriterionQuadratic.cpp.o
     285    cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-j
            xehbseqdxzugj2zkizthxjjnql5anii/bin/mpic++ -DHAVE_AMGX -DKOKKOS_DEP
            ENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_ELLIPTIC 
            -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DP
            LATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -DPLATO_PARABO
            LIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS -I/projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/es
            p-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs/include -I/projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python
            -3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr/include/python3.11 -I/proj
            ects/NT_Morph/analyze/src -I/projects/NT_Morph/analyze/src/mesh -I/
            projects/NT_Morph/analyze/build/src -I/projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-
            gvftf4i2xo2ej42w7bluve427zrsm4f3/include -I/projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-zg5n
            znmcvq5o72zpnkyhcqgzxead5pia/include -isystem /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/include -isystem /projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arbo
            rx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6/include -isystem /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6/include/details -isyst
            em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/cuda-11.8.0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42/targets/x8
            6_64-linux/include -isystem /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-lfbu5u2oic5i5hufv
            nsy6ovh4mx3netv/include -isystem /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7r
            wctaunhgxobcwldbdu5l/include -isystem /projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-gzh2
            tvhi7i4fnsjh32objz7loxlgdq2b/include -isystem /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapac
            k-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho/include -isystem /project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer/include -isystem /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/parmetis-4.0.3-nrltelyz7tf45zl3pb5bpl5dxurokmgr/include -isyst
            em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2/include -is
            ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/netcdf-c-4.9.2-6fm7iijok6apiyn347w2yj37r72yduzq/incl
            ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6y42f4igpauerkzn6icy5q
            d2qmyiwflg/include -isystem /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-hzqpm7obzylecwgx22j
            vmqhpss75noqv/include -march=skylake-avx512 -mtune=skylake-avx512  
            -extended-lambda -Wext-lambda-captures-this -arch=sm_86    -Xcudafe
             --diag_suppress=esa_on_defaulted_function_ignored -O2 -g -DNDEBUG 
            -fPIC -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda 
            -Wext-lambda-captures-this -arch=sm_86 -MD -MT src/CMakeFiles/analy
            zelib.dir/elliptic/mechanical/linear/Plato_AugLagStressCriterionQua
            dratic.cpp.o -MF CMakeFiles/analyzelib.dir/elliptic/mechanical/line
            ar/Plato_AugLagStressCriterionQuadratic.cpp.o.d -o CMakeFiles/analy
            zelib.dir/elliptic/mechanical/linear/Plato_AugLagStressCriterionQua
            dratic.cpp.o -c /projects/NT_Morph/analyze/src/elliptic/mechanical/
            linear/Plato_AugLagStressCriterionQuadratic.cpp
     286    1 error detected in the compilation of "/projects/NT_Morph/analyze/
            src/manufacturing/CriterionOverhangAngle.cpp".
     287    [ 12%] Building CXX object src/CMakeFiles/analyzelib.dir/elliptic/m
            echanical/linear/Plato_AugLagStressCriterionGeneral.cpp.o
     288    cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-j
            xehbseqdxzugj2zkizthxjjnql5anii/bin/mpic++ -DHAVE_AMGX -DKOKKOS_DEP
            ENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_ELLIPTIC 
            -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPERBOLIC -DP
            LATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -DPLATO_PARABO
            LIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS -I/projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/es
            p-121Lin-eyq35ihe34zrjguwgqq3f544msr7xdvs/include -I/projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python
            -3.11.7-x677t3g2vgahmc4snpt7j2pf5r3l62vr/include/python3.11 -I/proj
            ects/NT_Morph/analyze/src -I/projects/NT_Morph/analyze/src/mesh -I/
            projects/NT_Morph/analyze/build/src -I/projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-
            gvftf4i2xo2ej42w7bluve427zrsm4f3/include -I/projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-zg5n
            znmcvq5o72zpnkyhcqgzxead5pia/include -isystem /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-4mzauyzqymnz7jiy7f4sqpsei23dq3qd/include -isystem /projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arbo
            rx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6/include -isystem /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            arborx-v1.1-4z7h3yfactl2d4z2oleo5v76jsrfcqy6/include/details -isyst
            em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/cuda-11.8.0-2fwg7pzxyzvxpvhfq7qc7uwbt44nqe42/targets/x8
            6_64-linux/include -isystem /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-lfbu5u2oic5i5hufv
            nsy6ovh4mx3netv/include -isystem /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-w2r32mf4nt7r
            wctaunhgxobcwldbdu5l/include -isystem /projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-gzh2
            tvhi7i4fnsjh32objz7loxlgdq2b/include -isystem /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapac
            k-3.11.0-eijdh4fxlruccojzrv7u5vvtec2huwho/include -isystem /project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /metis-5.1.0-uko5too2kalhjrimnrmksqdn7ksjhwer/include -isystem /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/parmetis-4.0.3-nrltelyz7tf45zl3pb5bpl5dxurokmgr/include -isyst
            em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/zlib-1.3.1-3qzbgqqedfkikqq7tvj3zijmml65d4a2/include -is
            ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/netcdf-c-4.9.2-6fm7iijok6apiyn347w2yj37r72yduzq/incl
            ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6y42f4igpauerkzn6icy5q
            d2qmyiwflg/include -isystem /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-hzqpm7obzylecwgx22j
            vmqhpss75noqv/include -march=skylake-avx512 -mtune=skylake-avx512  
            -extended-lambda -Wext-lambda-captures-this -arch=sm_86    -Xcudafe
             --diag_suppress=esa_on_defaulted_function_ignored -O2 -g -DNDEBUG 
            -fPIC -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda 
            -Wext-lambda-captures-this -arch=sm_86 -MD -MT src/CMakeFiles/analy
            zelib.dir/elliptic/mechanical/linear/Plato_AugLagStressCriterionGen
            eral.cpp.o -MF CMakeFiles/analyzelib.dir/elliptic/mechanical/linear
            /Plato_AugLagStressCriterionGeneral.cpp.o.d -o CMakeFiles/analyzeli
            b.dir/elliptic/mechanical/linear/Plato_AugLagStressCriterionGeneral
            .cpp.o -c /projects/NT_Morph/analyze/src/elliptic/mechanical/linear
            /Plato_AugLagStressCriterionGeneral.cpp
  >> 289    make[2]: *** [src/CMakeFiles/analyzelib.dir/build.make:429: src/CMa
            keFiles/analyzelib.dir/manufacturing/CriterionOverhangAngle.cpp.o] 
            Error 1
     290    make[2]: *** Waiting for unfinished jobs....
  >> 291    /projects/NT_Morph/analyze/src/elliptic/mechanical/linear/LocalMeas
            ureVonMises_def.hpp(117): error: The enclosing parent function ("co
            mputeLocalMeasure") for an extended __host__ __device__ lambda cann
            ot have private or protected access within its class
     292    
  >> 293    /projects/NT_Morph/analyze/src/elliptic/mechanical/linear/LocalMeas
            ureVonMises_def.hpp(181): error: The enclosing parent function ("co
            mputeStressOutput") for an extended __host__ __device__ lambda cann
            ot have private or protected access within its class
     294    
  >> 295    /projects/NT_Morph/analyze/src/elliptic/mechanical/linear/LocalMeas
            ureVonMises_def.hpp(218): error: The enclosing parent function ("co
            mputeStressOutput") for an extended __host__ __device__ lambda cann
            ot have private or protected access within its class
     296    
  >> 297    /projects/NT_Morph/analyze/src/elliptic/mechanical/linear/LocalMeas
            ureTensileEnergyDensity_def.hpp(148): error: The enclosing parent f
            unction ("computeLocalMeasure") for an extended __host__ __device__
             lambda cannot have private or protected access within its class
     298    
  >> 299    /projects/NT_Morph/analyze/src/elliptic/mechanical/linear/LocalMeas
            ureTensileEnergyDensity_def.hpp(200): error: The enclosing parent f
            unction ("computeOutputMeasure") for an extended __host__ __device_
            _ lambda cannot have private or protected access within its class
     300    
  >> 301    /projects/NT_Morph/analyze/src/elliptic/mechanical/linear/LocalMeas
            ureTensileEnergyDensity_def.hpp(230): error: The enclosing parent f
            unction ("computeOutputMeasure") for an extended __host__ __device_
            _ lambda cannot have private or protected access within its class
     302    
     303    3 errors detected in the compilation of "/projects/NT_Morph/analyze
            /src/elliptic/mechanical/linear/LocalMeasureVonMises.cpp".
  >> 304    make[2]: *** [src/CMakeFiles/analyzelib.dir/build.make:471: src/CMa
            keFiles/analyzelib.dir/elliptic/mechanical/linear/LocalMeasureVonMi
            ses.cpp.o] Error 1
     305    3 errors detected in the compilation of "/projects/NT_Morph/analyze
            /src/elliptic/mechanical/linear/LocalMeasureTensileEnergyDensity.cp
            p".
  >> 306    make[2]: *** [src/CMakeFiles/analyzelib.dir/build.make:485: src/CMa
            keFiles/analyzelib.dir/elliptic/mechanical/linear/LocalMeasureTensi
            leEnergyDensity.cpp.o] Error 1
     307    3 errors detected in the compilation of "/projects/NT_Morph/analyze
            /src/manufacturing/LocalMeasureOverhangAngle.cpp".
  >> 308    make[2]: *** [src/CMakeFiles/analyzelib.dir/build.make:443: src/CMa
            keFiles/analyzelib.dir/manufacturing/LocalMeasureOverhangAngle.cpp.
            o] Error 1
     309    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 310    make[1]: *** [CMakeFiles/Makefile2:1133: src/CMakeFiles/analyzelib.
            dir/all] Error 2
     311    make[1]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 312    make: *** [Makefile:149: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoanalyze-develop-e3fe4zxlcgecubbkqsykgdhaf6m3t72y/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-2hhgwddlsd5amc4ggeimfxkkciu2zxb6 since platoanalyze-develop-e3fe4zxlcgecubbkqsykgdhaf6m3t72y failed
==> Error: morphormtests-main-2hhgwddlsd5amc4ggeimfxkkciu2zxb6: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.17 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.17 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.26 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   12.54 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  12.54 sec*proc (1 test)
small    =   1.62 sec*proc (4 tests)

Total Test time (real) =  14.17 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
