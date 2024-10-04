Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  51% (125/243)Updating files:  52% (127/243)Updating files:  53% (129/243)Updating files:  54% (132/243)Updating files:  55% (134/243)Updating files:  56% (137/243)Updating files:  57% (139/243)Updating files:  58% (141/243)Updating files:  59% (144/243)Updating files:  60% (146/243)Updating files:  61% (149/243)Updating files:  62% (151/243)Updating files:  63% (154/243)Updating files:  64% (156/243)Updating files:  65% (158/243)Updating files:  66% (161/243)Updating files:  67% (163/243)Updating files:  68% (166/243)Updating files:  69% (168/243)Updating files:  70% (171/243)Updating files:  71% (173/243)Updating files:  72% (175/243)Updating files:  73% (178/243)Updating files:  74% (180/243)Updating files:  75% (183/243)Updating files:  76% (185/243)Updating files:  77% (188/243)Updating files:  78% (190/243)Updating files:  79% (192/243)Updating files:  80% (195/243)Updating files:  80% (196/243)Updating files:  81% (197/243)Updating files:  82% (200/243)Updating files:  83% (202/243)Updating files:  84% (205/243)Updating files:  85% (207/243)Updating files:  86% (209/243)Updating files:  87% (212/243)Updating files:  88% (214/243)Updating files:  89% (217/243)Updating files:  90% (219/243)Updating files:  91% (222/243)Updating files:  92% (224/243)Updating files:  93% (226/243)Updating files:  94% (229/243)Updating files:  95% (231/243)Updating files:  96% (234/243)Updating files:  97% (236/243)Updating files:  98% (239/243)Updating files:  99% (241/243)Updating files: 100% (243/243)Updating files: 100% (243/243), done.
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
error: branch 'working' not found
Switched to a new branch 'working'
/projects/NT_Morph
Building MORIS-Free Plato!
==> Concretized 1 spec:
 -   7vhqk5s  morphormtests@main%gcc@13.2.0+analyze_tests~cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   gljq66e      ^cmake@3.30.2%gcc@13.2.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo patches=dbc3892 arch=linux-ubuntu24.04-cascadelake
 -   qjgnbt2          ^curl@8.8.0%gcc@13.2.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   2a3uscd              ^nghttp2@1.63.0%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3p3dgfc                  ^diffutils@3.10%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wzwzl57              ^openssl@3.3.1%gcc@13.2.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   hhhe5vp                  ^ca-certificates-mozilla@2023-05-30%gcc@13.2.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   ybjyrnt          ^ncurses@6.5%gcc@13.2.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   cqxbyto          ^zlib-ng@2.2.1%gcc@13.2.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   k7ntvgv      ^esp@121Lin%gcc@13.2.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   xbdunel          ^python@3.11.7%gcc@13.2.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   r64m5g6              ^bzip2@1.0.8%gcc@13.2.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   vnrfski              ^expat@2.6.3%gcc@13.2.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fm5fgba                  ^libbsd@0.12.2%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ml2indq                      ^libmd@1.0.4%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ftrpare              ^gdbm@1.23%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lflvz6k              ^gettext@0.22.5%gcc@13.2.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6k6u3g5                  ^libiconv@1.17%gcc@13.2.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   yynelxl                  ^libxml2@2.10.3%gcc@13.2.0+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   eguxq2l                  ^tar@1.34%gcc@13.2.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   cz4i3rl                      ^pigz@2.8%gcc@13.2.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   4gwljys              ^libffi@3.4.6%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   4vmcmo2              ^libxcrypt@4.4.35%gcc@13.2.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   7ygovy5              ^readline@8.2%gcc@13.2.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu24.04-cascadelake
 -   zbfu6b7              ^sqlite@3.46.0%gcc@13.2.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qbj6hez              ^util-linux-uuid@2.40.2%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3ximrte              ^xz@5.4.6%gcc@13.2.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   42fh7we      ^gcc-runtime@13.2.0%gcc@13.2.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  grczu2f      ^glibc@2.39%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5vth7j5      ^gmake@4.4.1%gcc@13.2.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   y2wijst      ^hdf5@1.12.2%gcc@13.2.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   hz4ws4n          ^openmpi@5.0.5%gcc@13.2.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   tpd46nd              ^autoconf@2.72%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6ceasb3                  ^m4@1.4.19%gcc@13.2.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   dwon7s6                      ^libsigsegv@2.14%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ajkhkt2              ^automake@1.16.5%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kzrlcay              ^hwloc@2.11.1%gcc@13.2.0~cairo~cuda~gl~libudev+libxml2~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   mko5lsj                  ^libpciaccess@0.17%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vn4jo22                      ^util-macros@1.20.1%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hbgkza7              ^libevent@2.1.12%gcc@13.2.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   xv3fc27              ^libtool@2.4.7%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   gqko4op                  ^findutils@4.9.0%gcc@13.2.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   wrzlui2              ^numactl@2.0.18%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mcev3g4              ^openssh@9.8p1%gcc@13.2.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   al2oy2m                  ^krb5@1.21.2%gcc@13.2.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qhgjwov                      ^bison@3.8.2%gcc@13.2.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ot3pbzs                  ^libedit@3.1-20240808%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fzluufo              ^perl@5.40.0%gcc@13.2.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   um5fbuj                  ^berkeley-db@18.1.40%gcc@13.2.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   vhzep6j              ^pmix@5.0.3%gcc@13.2.0~munge~python~restful build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ikykmgk          ^pkgconf@2.2.0%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   se56aa3      ^numdiff@5.9.0%gcc@13.2.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   git4fio      ^platoanalyze@develop%gcc@13.2.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   zerxqli          ^arborx@v1.1%gcc@13.2.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   hdq3zvf          ^netlib-lapack@3.11.0%gcc@13.2.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   txrkzpj          ^trilinos@15.0.0%gcc@13.2.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   bc7nfhw              ^cgns@4.4.0%gcc@13.2.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   zc6anqf              ^matio@1.5.26%gcc@13.2.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   bgcfpdq              ^metis@5.1.0%gcc@13.2.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   dhw4oze              ^netcdf-c@4.9.2%gcc@13.2.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   t3lss3n                  ^c-blosc@1.21.5%gcc@13.2.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   n2p5yxh                      ^lz4@1.9.4%gcc@13.2.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   dlxxifi                      ^snappy@1.2.1%gcc@13.2.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   5r42lzq                  ^libaec@1.0.6%gcc@13.2.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   ivauux4                  ^zstd@1.5.6%gcc@13.2.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   kuhdgc7              ^openblas@0.3.28%gcc@13.2.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile patches=d0b9276 symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   7r4oakd              ^parallel-netcdf@1.12.3%gcc@13.2.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   uaes442              ^parmetis@4.0.3%gcc@13.2.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   toysvte              ^zlib@1.3.1%gcc@13.2.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   nbez673      ^platoengine@develop%gcc@13.2.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   flhf23h          ^boost@1.86.0%gcc@13.2.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   xc7rd5d          ^googletest@1.12.1%gcc@13.2.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu24.04-cascadelake
 -   byuyj65          ^ipopt@3.14.5%gcc@13.2.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mlwhzme              ^Tpmumps@3.0.4%gcc@13.2.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   r3wslke          ^jsoncpp@1.9.5%gcc@13.2.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   uy7omid          ^nlopt@2.7.1%gcc@13.2.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   uh2dt7v              ^python-venv@1.0%gcc@13.2.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   jxtggwf              ^swig@4.1.1%gcc@13.2.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zpz7bc2                  ^pcre2@10.44%gcc@13.2.0~jit+multibyte build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   p3tl3ub          ^py-numpy@2.1.1%gcc@13.2.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   sv3nv5y              ^py-cython@3.0.10%gcc@13.2.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   ih6dfrn                  ^py-setuptools@69.2.0%gcc@13.2.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   45stun4              ^py-meson-python@0.16.0%gcc@13.2.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   ymqrtyv                  ^meson@1.5.1%gcc@13.2.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   h34jnyl                      ^ninja@1.12.1%gcc@13.2.0+re2c build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   khyoawx                          ^re2c@3.0%gcc@13.2.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   vyzycr6                  ^py-packaging@23.1%gcc@13.2.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   bbyste5                      ^py-flit-core@3.9.0%gcc@13.2.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   p5smeyq                  ^py-pyproject-metadata@0.7.1%gcc@13.2.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   fz7hkkr              ^py-pip@23.1.2%gcc@13.2.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   iokngtm              ^py-wheel@0.41.2%gcc@13.2.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

[+] /usr (external glibc-2.39-grczu2fjxoik7ajr4gdwka5daacjllsf)
==> Installing gcc-runtime-13.2.0-42fh7wefthcg5f4tprdlgegxw26ia2zx [2/91]
==> No binary for gcc-runtime-13.2.0-42fh7wefthcg5f4tprdlgegxw26ia2zx found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-13.2.0-42fh7wefthcg5f4tprdlgegxw26ia2zx
  Stage: 0.00s.  Install: 0.07s.  Post-install: 0.05s.  Total: 0.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/gcc-runtime-13.2.0-42fh7wefthcg5f4tprdlgegxw26ia2zx
==> Installing boost-1.86.0-flhf23heow3opxzwd7lqheqvogm4rt7e [3/91]
==> No binary for boost-1.86.0-flhf23heow3opxzwd7lqheqvogm4rt7e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1b/1bed88e40401b2cb7a1f76d4bab499e352fa4d0c5f31c0dbae64e24d34d7513b.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.86.0-flhf23heow3opxzwd7lqheqvogm4rt7e
  Stage: 17.14s.  Install: 1m 12.62s.  Post-install: 2.26s.  Total: 1m 32.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/boost-1.86.0-flhf23heow3opxzwd7lqheqvogm4rt7e
==> Installing ca-certificates-mozilla-2023-05-30-hhhe5vp6saat7ozhd3cxoxfan6sms3u5 [4/91]
==> No binary for ca-certificates-mozilla-2023-05-30-hhhe5vp6saat7ozhd3cxoxfan6sms3u5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-hhhe5vp6saat7ozhd3cxoxfan6sms3u5
  Stage: 0.27s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/ca-certificates-mozilla-2023-05-30-hhhe5vp6saat7ozhd3cxoxfan6sms3u5
==> Installing gmake-4.4.1-5vth7j5hrnhzvgqcrla2chirfoj5rrkd [5/91]
==> No binary for gmake-4.4.1-5vth7j5hrnhzvgqcrla2chirfoj5rrkd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-5vth7j5hrnhzvgqcrla2chirfoj5rrkd
  Stage: 0.24s.  Install: 14.87s.  Post-install: 0.01s.  Total: 15.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/gmake-4.4.1-5vth7j5hrnhzvgqcrla2chirfoj5rrkd
==> Installing numdiff-5.9.0-se56aa3g5asltecufm3xvardq3cyqcmj [6/91]
==> No binary for numdiff-5.9.0-se56aa3g5asltecufm3xvardq3cyqcmj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-se56aa3g5asltecufm3xvardq3cyqcmj
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 5.40s.  Build: 0.19s.  Install: 0.96s.  Post-install: 0.02s.  Total: 7.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/numdiff-5.9.0-se56aa3g5asltecufm3xvardq3cyqcmj
==> Installing libiconv-1.17-6k6u3g56u666cvjwcjh73vf64dhcaml4 [7/91]
==> No binary for libiconv-1.17-6k6u3g56u666cvjwcjh73vf64dhcaml4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-6k6u3g56u666cvjwcjh73vf64dhcaml4
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 16.35s.  Build: 8.87s.  Install: 1.14s.  Post-install: 0.03s.  Total: 26.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libiconv-1.17-6k6u3g56u666cvjwcjh73vf64dhcaml4
==> Installing berkeley-db-18.1.40-um5fbujjfhsfqloosjgeriqobitpqpwu [8/91]
==> No binary for berkeley-db-18.1.40-um5fbujjfhsfqloosjgeriqobitpqpwu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-um5fbujjfhsfqloosjgeriqobitpqpwu
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 17.26s.  Build: 6.48s.  Install: 0.70s.  Post-install: 0.03s.  Total: 25.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/berkeley-db-18.1.40-um5fbujjfhsfqloosjgeriqobitpqpwu
==> Installing lz4-1.9.4-n2p5yxhxynezji3eidy4bvxwvshdmxfc [9/91]
==> No binary for lz4-1.9.4-n2p5yxhxynezji3eidy4bvxwvshdmxfc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-n2p5yxhxynezji3eidy4bvxwvshdmxfc
  Stage: 0.40s.  Edit: 0.00s.  Build: 1.42s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/lz4-1.9.4-n2p5yxhxynezji3eidy4bvxwvshdmxfc
==> Installing libffi-3.4.6-4gwljysvjoyz72wsuwx572n63snu5mtg [10/91]
==> No binary for libffi-3.4.6-4gwljysvjoyz72wsuwx572n63snu5mtg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-4gwljysvjoyz72wsuwx572n63snu5mtg
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 6.54s.  Build: 1.24s.  Install: 0.39s.  Post-install: 0.01s.  Total: 8.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libffi-3.4.6-4gwljysvjoyz72wsuwx572n63snu5mtg
==> Installing libmd-1.0.4-ml2indq474xhinvwckhn6lyrsnsriscc [11/91]
==> No binary for libmd-1.0.4-ml2indq474xhinvwckhn6lyrsnsriscc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-ml2indq474xhinvwckhn6lyrsnsriscc
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 4.88s.  Build: 0.67s.  Install: 0.28s.  Post-install: 0.02s.  Total: 6.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libmd-1.0.4-ml2indq474xhinvwckhn6lyrsnsriscc
==> Installing zstd-1.5.6-ivauux43xqk4z74d5xsrrqpzwonqflx4 [12/91]
==> No binary for zstd-1.5.6-ivauux43xqk4z74d5xsrrqpzwonqflx4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-ivauux43xqk4z74d5xsrrqpzwonqflx4
  Stage: 0.19s.  Edit: 0.00s.  Build: 0.00s.  Install: 16.94s.  Post-install: 0.01s.  Total: 17.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/zstd-1.5.6-ivauux43xqk4z74d5xsrrqpzwonqflx4
==> Installing libsigsegv-2.14-dwon7s6wviyqtlwii7ktj6w4vtzdzbbe [13/91]
==> No binary for libsigsegv-2.14-dwon7s6wviyqtlwii7ktj6w4vtzdzbbe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-dwon7s6wviyqtlwii7ktj6w4vtzdzbbe
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 5.95s.  Build: 0.65s.  Install: 0.18s.  Post-install: 0.01s.  Total: 7.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libsigsegv-2.14-dwon7s6wviyqtlwii7ktj6w4vtzdzbbe
==> Installing xz-5.4.6-3ximrtediyjcymhsg4eidqxigj4lnbyl [14/91]
==> No binary for xz-5.4.6-3ximrtediyjcymhsg4eidqxigj4lnbyl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-3ximrtediyjcymhsg4eidqxigj4lnbyl
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 10.06s.  Build: 3.45s.  Install: 2.18s.  Post-install: 0.05s.  Total: 16.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/xz-5.4.6-3ximrtediyjcymhsg4eidqxigj4lnbyl
==> Installing zlib-1.3.1-toysvtej65pkggjudhrwj2gbfxqb7qgk [15/91]
==> No binary for zlib-1.3.1-toysvtej65pkggjudhrwj2gbfxqb7qgk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-toysvtej65pkggjudhrwj2gbfxqb7qgk
  Stage: 0.43s.  Edit: 0.51s.  Build: 0.58s.  Install: 0.10s.  Post-install: 0.01s.  Total: 1.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/zlib-1.3.1-toysvtej65pkggjudhrwj2gbfxqb7qgk
==> Installing zlib-ng-2.2.1-cqxbytoya4nkkmqe7ayvtis4v337j3f5 [16/91]
==> No binary for zlib-ng-2.2.1-cqxbytoya4nkkmqe7ayvtis4v337j3f5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ec/ec6a76169d4214e2e8b737e0850ba4acb806c69eeace6240ed4481b9f5c57cdf.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.1-cqxbytoya4nkkmqe7ayvtis4v337j3f5
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 4.51s.  Build: 1.27s.  Install: 0.09s.  Post-install: 0.01s.  Total: 6.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/zlib-ng-2.2.1-cqxbytoya4nkkmqe7ayvtis4v337j3f5
==> Installing findutils-4.9.0-gqko4opt5mjqkte65ulmluz26qp5ggku [17/91]
==> No binary for findutils-4.9.0-gqko4opt5mjqkte65ulmluz26qp5ggku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-gqko4opt5mjqkte65ulmluz26qp5ggku
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 44.78s.  Build: 3.11s.  Install: 1.40s.  Post-install: 0.04s.  Total: 49.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/findutils-4.9.0-gqko4opt5mjqkte65ulmluz26qp5ggku
==> Installing pkgconf-2.2.0-ikykmgkcwgtl5kibbf3wq3qofnltxr4p [18/91]
==> No binary for pkgconf-2.2.0-ikykmgkcwgtl5kibbf3wq3qofnltxr4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b0/b06ff63a83536aa8c2f6422fa80ad45e4833f590266feb14eaddfe1d4c853c69.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-ikykmgkcwgtl5kibbf3wq3qofnltxr4p
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 3.97s.  Build: 1.12s.  Install: 0.34s.  Post-install: 0.02s.  Total: 5.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/pkgconf-2.2.0-ikykmgkcwgtl5kibbf3wq3qofnltxr4p
==> Installing openblas-0.3.28-kuhdgc7lnmwqrp5lnxibpfoxutpxgxac [19/91]
==> No binary for openblas-0.3.28-kuhdgc7lnmwqrp5lnxibpfoxutpxgxac found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.28/OpenBLAS-0.3.28.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openblas/openblas-0.3.28-thread-buffer.patch
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.28-kuhdgc7lnmwqrp5lnxibpfoxutpxgxac
  Stage: 1.78s.  Edit: 0.00s.  Build: 3m 38.36s.  Install: 3.04s.  Post-install: 0.10s.  Total: 3m 43.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/openblas-0.3.28-kuhdgc7lnmwqrp5lnxibpfoxutpxgxac
==> Installing util-macros-1.20.1-vn4jo227izc4kuuncu42e436pvefq7pm [20/91]
==> No binary for util-macros-1.20.1-vn4jo227izc4kuuncu42e436pvefq7pm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-vn4jo227izc4kuuncu42e436pvefq7pm
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 1.39s.  Build: 0.00s.  Install: 0.03s.  Post-install: 0.01s.  Total: 1.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/util-macros-1.20.1-vn4jo227izc4kuuncu42e436pvefq7pm
==> Installing re2c-3.0-khyoawx7qthxrc7e2omoi7dx3s6fwyhl [21/91]
==> No binary for re2c-3.0-khyoawx7qthxrc7e2omoi7dx3s6fwyhl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b3/b3babbbb1461e13fe22c630a40c43885efcfbbbb585830c6f4c0d791cf82ba0b.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.0-khyoawx7qthxrc7e2omoi7dx3s6fwyhl
  Stage: 0.53s.  Configure: 6.08s.  Build: 10.68s.  Install: 0.15s.  Post-install: 0.06s.  Total: 17.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/re2c-3.0-khyoawx7qthxrc7e2omoi7dx3s6fwyhl
==> Installing pcre2-10.44-zpz7bc26hwmut3crwkihkgpu4u2gwkip [22/91]
==> No binary for pcre2-10.44-zpz7bc26hwmut3crwkihkgpu4u2gwkip found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-zpz7bc26hwmut3crwkihkgpu4u2gwkip
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 5.22s.  Build: 10.15s.  Install: 0.73s.  Post-install: 0.05s.  Total: 16.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/pcre2-10.44-zpz7bc26hwmut3crwkihkgpu4u2gwkip
==> Installing diffutils-3.10-3p3dgfciqbmwi3qqbrago6fyluazxjir [23/91]
==> No binary for diffutils-3.10-3p3dgfciqbmwi3qqbrago6fyluazxjir found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-3p3dgfciqbmwi3qqbrago6fyluazxjir
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 30.82s.  Build: 1.74s.  Install: 0.80s.  Post-install: 0.03s.  Total: 33.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/diffutils-3.10-3p3dgfciqbmwi3qqbrago6fyluazxjir
==> Installing libbsd-0.12.2-fm5fgbangmorxdw2uhhjl4quj6nexvcz [24/91]
==> No binary for libbsd-0.12.2-fm5fgbangmorxdw2uhhjl4quj6nexvcz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-fm5fgbangmorxdw2uhhjl4quj6nexvcz
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 8.85s.  Build: 1.59s.  Install: 0.46s.  Post-install: 0.05s.  Total: 11.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libbsd-0.12.2-fm5fgbangmorxdw2uhhjl4quj6nexvcz
==> Installing pigz-2.8-cz4i3rl2ldi34g2bxmassusbbj7phwf7 [25/91]
==> No binary for pigz-2.8-cz4i3rl2ldi34g2bxmassusbbj7phwf7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-cz4i3rl2ldi34g2bxmassusbbj7phwf7
  Stage: 0.31s.  Edit: 0.00s.  Build: 1.41s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/pigz-2.8-cz4i3rl2ldi34g2bxmassusbbj7phwf7
==> Installing libxml2-2.10.3-yynelxlpak5bkmwsupmb4f7zabhl7txo [26/91]
==> No binary for libxml2-2.10.3-yynelxlpak5bkmwsupmb4f7zabhl7txo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-yynelxlpak5bkmwsupmb4f7zabhl7txo/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-yynelxlpak5bkmwsupmb4f7zabhl7txo/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-yynelxlpak5bkmwsupmb4f7zabhl7txo
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 7.00s.  Build: 6.18s.  Install: 0.42s.  Post-install: 0.04s.  Total: 14.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libxml2-2.10.3-yynelxlpak5bkmwsupmb4f7zabhl7txo
==> Installing util-linux-uuid-2.40.2-qbj6hezc7d227lmp7l7hv4pdafkirlo6 [27/91]
==> No binary for util-linux-uuid-2.40.2-qbj6hezc7d227lmp7l7hv4pdafkirlo6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-qbj6hezc7d227lmp7l7hv4pdafkirlo6
  Stage: 1.54s.  Autoreconf: 0.00s.  Configure: 21.01s.  Build: 0.77s.  Install: 0.61s.  Post-install: 0.04s.  Total: 24.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/util-linux-uuid-2.40.2-qbj6hezc7d227lmp7l7hv4pdafkirlo6
==> Installing ncurses-6.5-ybjyrnt4qmvuzvvbpyweu2pbbcliqady [28/91]
==> No binary for ncurses-6.5-ybjyrnt4qmvuzvvbpyweu2pbbcliqady found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-ybjyrnt4qmvuzvvbpyweu2pbbcliqady
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 32.86s.  Build: 16.12s.  Install: 4.98s.  Post-install: 0.40s.  Total: 54.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/ncurses-6.5-ybjyrnt4qmvuzvvbpyweu2pbbcliqady
==> Installing libpciaccess-0.17-mko5lsj4rz6vlh6qzgy7tiuxcmebhyxc [29/91]
==> No binary for libpciaccess-0.17-mko5lsj4rz6vlh6qzgy7tiuxcmebhyxc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-mko5lsj4rz6vlh6qzgy7tiuxcmebhyxc
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 6.36s.  Build: 1.07s.  Install: 0.29s.  Post-install: 0.01s.  Total: 7.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libpciaccess-0.17-mko5lsj4rz6vlh6qzgy7tiuxcmebhyxc
==> Installing swig-4.1.1-jxtggwfgcxjnt4zulc55zatnbabilkgt [30/91]
==> No binary for swig-4.1.1-jxtggwfgcxjnt4zulc55zatnbabilkgt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-jxtggwfgcxjnt4zulc55zatnbabilkgt
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 7.62s.  Build: 3.95s.  Install: 6.17s.  Post-install: 0.12s.  Total: 18.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/swig-4.1.1-jxtggwfgcxjnt4zulc55zatnbabilkgt
==> Installing nghttp2-1.63.0-2a3uscdgib7xnprhsnqwtm3uyx27a6lb [31/91]
==> No binary for nghttp2-1.63.0-2a3uscdgib7xnprhsnqwtm3uyx27a6lb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/9318a2cc00238f5dd6546212109fb833f977661321a2087f03034e25444d3dbb.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.63.0-2a3uscdgib7xnprhsnqwtm3uyx27a6lb
  Stage: 0.20s.  Autoreconf: 0.00s.  Configure: 11.88s.  Build: 2.83s.  Install: 0.42s.  Post-install: 0.02s.  Total: 15.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/nghttp2-1.63.0-2a3uscdgib7xnprhsnqwtm3uyx27a6lb
==> Installing bzip2-1.0.8-r64m5g6y5cildn5xlzyl5tndzy4ag7mh [32/91]
==> No binary for bzip2-1.0.8-r64m5g6y5cildn5xlzyl5tndzy4ag7mh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-r64m5g6y5cildn5xlzyl5tndzy4ag7mh
  Stage: 0.43s.  Install: 2.06s.  Post-install: 0.01s.  Total: 2.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/bzip2-1.0.8-r64m5g6y5cildn5xlzyl5tndzy4ag7mh
==> Installing m4-1.4.19-6ceasb3grabp7bgwqgk4meob6ohmcjrx [33/91]
==> No binary for m4-1.4.19-6ceasb3grabp7bgwqgk4meob6ohmcjrx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-6ceasb3grabp7bgwqgk4meob6ohmcjrx
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 38.13s.  Build: 3.76s.  Install: 0.80s.  Post-install: 0.03s.  Total: 43.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/m4-1.4.19-6ceasb3grabp7bgwqgk4meob6ohmcjrx
==> Installing expat-2.6.3-vnrfskimonu7rog6crr7auvyzvivbn24 [34/91]
==> No binary for expat-2.6.3-vnrfskimonu7rog6crr7auvyzvivbn24 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b8baef92f328eebcf731f4d18103951c61fa8c8ec21d5ff4202fb6f2198aeb2d.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.3-vnrfskimonu7rog6crr7auvyzvivbn24
  Stage: 0.22s.  Autoreconf: 0.00s.  Configure: 6.85s.  Build: 4.38s.  Install: 0.44s.  Post-install: 0.02s.  Total: 11.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/expat-2.6.3-vnrfskimonu7rog6crr7auvyzvivbn24
==> Installing readline-8.2-7ygovy5cwjnmxlh5rzrxpvjlkfbwyhr6 [35/91]
==> No binary for readline-8.2-7ygovy5cwjnmxlh5rzrxpvjlkfbwyhr6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-7ygovy5cwjnmxlh5rzrxpvjlkfbwyhr6
  Stage: 0.21s.  Autoreconf: 0.00s.  Configure: 7.23s.  Build: 1.32s.  Install: 0.11s.  Post-install: 0.04s.  Total: 8.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/readline-8.2-7ygovy5cwjnmxlh5rzrxpvjlkfbwyhr6
==> Installing libedit-3.1-20240808-ot3pbzsqc65lhpyf4eo3ohklkc5hh2qd [36/91]
==> No binary for libedit-3.1-20240808-ot3pbzsqc65lhpyf4eo3ohklkc5hh2qd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-ot3pbzsqc65lhpyf4eo3ohklkc5hh2qd
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.30s.  Build: 2.04s.  Install: 0.33s.  Post-install: 0.02s.  Total: 9.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libedit-3.1-20240808-ot3pbzsqc65lhpyf4eo3ohklkc5hh2qd
==> Installing hwloc-2.11.1-kzrlcayg2k56auozbbzkoybpodhvz5kq [37/91]
==> No binary for hwloc-2.11.1-kzrlcayg2k56auozbbzkoybpodhvz5kq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-kzrlcayg2k56auozbbzkoybpodhvz5kq
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 16.44s.  Build: 6.62s.  Install: 1.26s.  Post-install: 0.12s.  Total: 24.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/hwloc-2.11.1-kzrlcayg2k56auozbbzkoybpodhvz5kq
==> Installing tar-1.34-eguxq2lruoxjx4wdrj4d5f3klnoc7psl [38/91]
==> No binary for tar-1.34-eguxq2lruoxjx4wdrj4d5f3klnoc7psl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-eguxq2lruoxjx4wdrj4d5f3klnoc7psl
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 37.05s.  Build: 4.15s.  Install: 0.81s.  Post-install: 0.03s.  Total: 42.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/tar-1.34-eguxq2lruoxjx4wdrj4d5f3klnoc7psl
==> Installing bison-3.8.2-qhgjwovcm75foyknjsaommcvlcjxwg5h [39/91]
==> No binary for bison-3.8.2-qhgjwovcm75foyknjsaommcvlcjxwg5h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-qhgjwovcm75foyknjsaommcvlcjxwg5h
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 31.04s.  Build: 1.92s.  Install: 1.35s.  Post-install: 0.05s.  Total: 34.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/bison-3.8.2-qhgjwovcm75foyknjsaommcvlcjxwg5h
==> Installing libtool-2.4.7-xv3fc27lilaedg4d25kx32l6brotix3p [40/91]
==> No binary for libtool-2.4.7-xv3fc27lilaedg4d25kx32l6brotix3p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-xv3fc27lilaedg4d25kx32l6brotix3p
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 9.32s.  Build: 1.46s.  Install: 0.73s.  Post-install: 0.02s.  Total: 11.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libtool-2.4.7-xv3fc27lilaedg4d25kx32l6brotix3p
==> Installing sqlite-3.46.0-zbfu6b736ujkipovpwck6mjzx352g75z [41/91]
==> No binary for sqlite-3.46.0-zbfu6b736ujkipovpwck6mjzx352g75z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-zbfu6b736ujkipovpwck6mjzx352g75z
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 5.06s.  Build: 1m 10.78s.  Install: 0.24s.  Post-install: 0.04s.  Total: 1m 16.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/sqlite-3.46.0-zbfu6b736ujkipovpwck6mjzx352g75z
==> Installing gdbm-1.23-ftrpareg7dq3xuottypzkw4g7uhktr73 [42/91]
==> No binary for gdbm-1.23-ftrpareg7dq3xuottypzkw4g7uhktr73 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-ftrpareg7dq3xuottypzkw4g7uhktr73
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 6.89s.  Build: 2.02s.  Install: 0.88s.  Post-install: 0.02s.  Total: 10.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/gdbm-1.23-ftrpareg7dq3xuottypzkw4g7uhktr73
==> Installing gettext-0.22.5-lflvz6ktnthauhsdp5hzoteq6ytfb6zh [43/91]
==> No binary for gettext-0.22.5-lflvz6ktnthauhsdp5hzoteq6ytfb6zh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/fe/fe10c37353213d78a5b83d48af231e005c4da84db5ce88037d88355938259640.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-lflvz6ktnthauhsdp5hzoteq6ytfb6zh
  Stage: 3.01s.  Autoreconf: 0.00s.  Configure: 2m 8.44s.  Build: 1m 31.58s.  Install: 24.63s.  Post-install: 0.36s.  Total: 4m 8.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/gettext-0.22.5-lflvz6ktnthauhsdp5hzoteq6ytfb6zh
==> Installing perl-5.40.0-fzluufoqq2pirzok5pqw2ye3d7wopmls [44/91]
==> No binary for perl-5.40.0-fzluufoqq2pirzok5pqw2ye3d7wopmls found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-fzluufoqq2pirzok5pqw2ye3d7wopmls/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-fzluufoqq2pirzok5pqw2ye3d7wopmls/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-fzluufoqq2pirzok5pqw2ye3d7wopmls
  Stage: 1.88s.  Configure: 1m 0.83s.  Build: 26.98s.  Install: 15.80s.  Post-install: 0.51s.  Total: 1m 46.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/perl-5.40.0-fzluufoqq2pirzok5pqw2ye3d7wopmls
==> Installing autoconf-2.72-tpd46nd2es6fearur4d26vsgfybhbgi4 [45/91]
==> No binary for autoconf-2.72-tpd46nd2es6fearur4d26vsgfybhbgi4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-tpd46nd2es6fearur4d26vsgfybhbgi4
  Stage: 0.23s.  Autoreconf: 0.00s.  Configure: 1.45s.  Build: 0.21s.  Install: 0.17s.  Post-install: 0.03s.  Total: 2.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/autoconf-2.72-tpd46nd2es6fearur4d26vsgfybhbgi4
==> Installing openssl-3.3.1-wzwzl5757hctkiohdfi4k7tu6pnvqslz [46/91]
==> No binary for openssl-3.3.1-wzwzl5757hctkiohdfi4k7tu6pnvqslz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/77/777cd596284c883375a2a7a11bf5d2786fc5413255efab20c50d6ffe6d020b7e.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.1-wzwzl5757hctkiohdfi4k7tu6pnvqslz
  Stage: 0.74s.  Install: 36.77s.  Post-install: 0.05s.  Total: 37.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/openssl-3.3.1-wzwzl5757hctkiohdfi4k7tu6pnvqslz
==> Installing libxcrypt-4.4.35-4vmcmo2zjodajzfc5uethiieigajrg3f [47/91]
==> No binary for libxcrypt-4.4.35-4vmcmo2zjodajzfc5uethiieigajrg3f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-4vmcmo2zjodajzfc5uethiieigajrg3f
  Stage: 0.23s.  Autoreconf: 0.00s.  Configure: 6.75s.  Build: 1.86s.  Install: 0.27s.  Post-install: 0.02s.  Total: 9.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libxcrypt-4.4.35-4vmcmo2zjodajzfc5uethiieigajrg3f
==> Installing automake-1.16.5-ajkhkt2wglan2xmaxv3jcoheve5vhdi6 [48/91]
==> No binary for automake-1.16.5-ajkhkt2wglan2xmaxv3jcoheve5vhdi6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-ajkhkt2wglan2xmaxv3jcoheve5vhdi6
  Stage: 0.23s.  Autoreconf: 0.00s.  Configure: 2.53s.  Build: 0.34s.  Install: 0.20s.  Post-install: 0.03s.  Total: 3.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/automake-1.16.5-ajkhkt2wglan2xmaxv3jcoheve5vhdi6
==> Installing libevent-2.1.12-hbgkza7pzovb7udmntsuza55ee57lrbl [49/91]
==> No binary for libevent-2.1.12-hbgkza7pzovb7udmntsuza55ee57lrbl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-hbgkza7pzovb7udmntsuza55ee57lrbl
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 13.65s.  Build: 3.62s.  Install: 0.56s.  Post-install: 0.03s.  Total: 18.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libevent-2.1.12-hbgkza7pzovb7udmntsuza55ee57lrbl
==> Installing curl-8.8.0-qjgnbt23zbsfsb563zvnec4jzlbf2q25 [50/91]
==> No binary for curl-8.8.0-qjgnbt23zbsfsb563zvnec4jzlbf2q25 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/40/40d3792d38cfa244d8f692974a567e9a5f3387c547579f1124e95ea2a1020d0d.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.8.0-qjgnbt23zbsfsb563zvnec4jzlbf2q25
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 24.09s.  Build: 5.86s.  Install: 1.38s.  Post-install: 0.10s.  Total: 32.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/curl-8.8.0-qjgnbt23zbsfsb563zvnec4jzlbf2q25
==> Installing krb5-1.21.2-al2oy2m5a7bjvuxlpysnklm6so2yvqm3 [51/91]
==> No binary for krb5-1.21.2-al2oy2m5a7bjvuxlpysnklm6so2yvqm3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/95/9560941a9d843c0243a71b17a7ac6fe31c7cebb5bce3983db79e52ae7e850491.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-al2oy2m5a7bjvuxlpysnklm6so2yvqm3
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 21.73s.  Build: 14.68s.  Install: 2.03s.  Post-install: 0.05s.  Total: 39.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/krb5-1.21.2-al2oy2m5a7bjvuxlpysnklm6so2yvqm3
==> Installing python-3.11.7-xbdunel2q5yjh26nlmeyfbddwlktmjyn [52/91]
==> No binary for python-3.11.7-xbdunel2q5yjh26nlmeyfbddwlktmjyn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-xbdunel2q5yjh26nlmeyfbddwlktmjyn
  Stage: 0.90s.  Configure: 47.14s.  Build: 21.17s.  Install: 6.89s.  Post-install: 1.26s.  Total: 1m 17.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/python-3.11.7-xbdunel2q5yjh26nlmeyfbddwlktmjyn
==> Installing numactl-2.0.18-wrzlui2osrix3upq625t3sn7gpl7ce33 [53/91]
==> No binary for numactl-2.0.18-wrzlui2osrix3upq625t3sn7gpl7ce33 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-wrzlui2osrix3upq625t3sn7gpl7ce33
  Stage: 0.36s.  Autoreconf: 3.82s.  Configure: 3.80s.  Build: 1.57s.  Install: 0.42s.  Post-install: 0.02s.  Total: 10.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/numactl-2.0.18-wrzlui2osrix3upq625t3sn7gpl7ce33
==> Installing pmix-5.0.3-vhzep6j3vcfyn4t6brtswafk3kpper54 [54/91]
==> No binary for pmix-5.0.3-vhzep6j3vcfyn4t6brtswafk3kpper54 found: installing from source
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3f779434ed59fc3d63e4f77f170605ac3a80cd40b1f324112214b0efbdc34f13.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.3-vhzep6j3vcfyn4t6brtswafk3kpper54
  Stage: 1.07s.  Autoreconf: 0.00s.  Configure: 27.82s.  Build: 1m 0.48s.  Install: 5.31s.  Post-install: 0.11s.  Total: 1m 34.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/pmix-5.0.3-vhzep6j3vcfyn4t6brtswafk3kpper54
==> Installing cmake-3.30.2-gljq66epth5kgrgg4ecipuq52mgwogti [55/91]
==> No binary for cmake-3.30.2-gljq66epth5kgrgg4ecipuq52mgwogti found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/46/46074c781eccebc433e98f0bbfa265ca3fd4381f245ca3b140e7711531d60db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/cmake/mr-9623.patch
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.30.2-gljq66epth5kgrgg4ecipuq52mgwogti
  Stage: 0.71s.  Bootstrap: 1m 3.14s.  Build: 1m 57.79s.  Install: 2.37s.  Post-install: 1.84s.  Total: 3m 5.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/cmake-3.30.2-gljq66epth5kgrgg4ecipuq52mgwogti
==> Installing openssh-9.8p1-mcev3g4md2jkmiurlj4xesa5xulf3mqk [56/91]
==> No binary for openssh-9.8p1-mcev3g4md2jkmiurlj4xesa5xulf3mqk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd8bd002a379b5d499dfb050dd1fa9af8029e80461f4bb6c523c49973f5a39f3.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.8p1-mcev3g4md2jkmiurlj4xesa5xulf3mqk
  Stage: 0.22s.  Autoreconf: 0.00s.  Configure: 42.94s.  Build: 3.50s.  Install: 0.33s.  Post-install: 0.03s.  Total: 47.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/openssh-9.8p1-mcev3g4md2jkmiurlj4xesa5xulf3mqk
==> Installing esp-121Lin-k7ntvgvcbe2n7fzhuebl4tk6xteteouz [57/91]
==> No binary for esp-121Lin-k7ntvgvcbe2n7fzhuebl4tk6xteteouz found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-k7ntvgvcbe2n7fzhuebl4tk6xteteouz
  Stage: 12.37s.  Install: 0.36s.  Post-install: 0.88s.  Total: 13.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/esp-121Lin-k7ntvgvcbe2n7fzhuebl4tk6xteteouz
==> Installing ninja-1.12.1-h34jnyl5h7xbektowqmevrmstne4fzml [58/91]
==> No binary for ninja-1.12.1-h34jnyl5h7xbektowqmevrmstne4fzml found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-h34jnyl5h7xbektowqmevrmstne4fzml
  Stage: 0.12s.  Configure: 20.98s.  Install: 0.01s.  Post-install: 0.03s.  Total: 21.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/ninja-1.12.1-h34jnyl5h7xbektowqmevrmstne4fzml
==> Installing python-venv-1.0-uh2dt7v2hsvgyvl6b7skwnejfmkf4gjl [59/91]
==> No binary for python-venv-1.0-uh2dt7v2hsvgyvl6b7skwnejfmkf4gjl found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-uh2dt7v2hsvgyvl6b7skwnejfmkf4gjl
  Stage: 0.00s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/python-venv-1.0-uh2dt7v2hsvgyvl6b7skwnejfmkf4gjl
==> Installing metis-5.1.0-bgcfpdqobkmm6rewa6whjffks3pqktzb [60/91]
==> No binary for metis-5.1.0-bgcfpdqobkmm6rewa6whjffks3pqktzb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-bgcfpdqobkmm6rewa6whjffks3pqktzb
  Stage: 0.56s.  Cmake: 0.88s.  Build: 1.84s.  Install: 0.12s.  Post-install: 0.02s.  Total: 3.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/metis-5.1.0-bgcfpdqobkmm6rewa6whjffks3pqktzb
==> Installing netlib-lapack-3.11.0-hdq3zvfkpkjg4rd42pli5wcjfjl2qkkq [61/91]
==> No binary for netlib-lapack-3.11.0-hdq3zvfkpkjg4rd42pli5wcjfjl2qkkq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-hdq3zvfkpkjg4rd42pli5wcjfjl2qkkq
  Stage: 0.70s.  Cmake: 3.83s.  Build: 36.94s.  Install: 0.80s.  Post-install: 0.05s.  Total: 42.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/netlib-lapack-3.11.0-hdq3zvfkpkjg4rd42pli5wcjfjl2qkkq
==> Installing libaec-1.0.6-5r42lzqtddmz7o3g7pimmc5ubdsmy4cg [62/91]
==> No binary for libaec-1.0.6-5r42lzqtddmz7o3g7pimmc5ubdsmy4cg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-5r42lzqtddmz7o3g7pimmc5ubdsmy4cg
  Stage: 0.51s.  Cmake: 0.63s.  Build: 0.73s.  Install: 0.09s.  Post-install: 0.02s.  Total: 2.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/libaec-1.0.6-5r42lzqtddmz7o3g7pimmc5ubdsmy4cg
==> Installing jsoncpp-1.9.5-r3wslkehljautmhcgfvzawo6jj6tml5s [63/91]
==> No binary for jsoncpp-1.9.5-r3wslkehljautmhcgfvzawo6jj6tml5s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-r3wslkehljautmhcgfvzawo6jj6tml5s
  Stage: 0.57s.  Cmake: 1.02s.  Build: 2.74s.  Install: 0.06s.  Post-install: 0.03s.  Total: 4.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/jsoncpp-1.9.5-r3wslkehljautmhcgfvzawo6jj6tml5s
==> Installing googletest-1.12.1-xc7rd5dj5a5hi75kazpjkpjotfog6irh [64/91]
==> No binary for googletest-1.12.1-xc7rd5dj5a5hi75kazpjkpjotfog6irh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-xc7rd5dj5a5hi75kazpjkpjotfog6irh
  Stage: 0.36s.  Cmake: 0.74s.  Build: 12.60s.  Install: 0.12s.  Post-install: 0.03s.  Total: 13.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/googletest-1.12.1-xc7rd5dj5a5hi75kazpjkpjotfog6irh
==> Installing arborx-v1.1-zerxqlilhlw56powcwqdtcdq4qd66dvu [65/91]
==> No binary for arborx-v1.1-zerxqlilhlw56powcwqdtcdq4qd66dvu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-zerxqlilhlw56powcwqdtcdq4qd66dvu
  Stage: 0.40s.  Cmake: 0.28s.  Build: 0.05s.  Install: 0.08s.  Post-install: 0.02s.  Total: 0.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/arborx-v1.1-zerxqlilhlw56powcwqdtcdq4qd66dvu
==> Installing snappy-1.2.1-dlxxifiz4k3e7pb56jjohqpxtmzqloz5 [66/91]
==> No binary for snappy-1.2.1-dlxxifiz4k3e7pb56jjohqpxtmzqloz5 found: installing from source
==> Fetching https://github.com/google/snappy/archive/1.2.1.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-dlxxifiz4k3e7pb56jjohqpxtmzqloz5
  Stage: 0.98s.  Cmake: 3.40s.  Build: 1.64s.  Install: 0.07s.  Post-install: 0.02s.  Total: 6.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/snappy-1.2.1-dlxxifiz4k3e7pb56jjohqpxtmzqloz5
==> Installing openmpi-5.0.5-hz4ws4npfhzskhq4n5kezwo4i3ql7k2a [67/91]
==> No binary for openmpi-5.0.5-hz4ws4npfhzskhq4n5kezwo4i3ql7k2a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/65/6588d57c0a4bd299a24103f4e196051b29e8b55fbda49e11d5b3d32030a32776.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.5-hz4ws4npfhzskhq4n5kezwo4i3ql7k2a
  Stage: 5.28s.  Autoreconf: 0.00s.  Configure: 1m 48.76s.  Build: 2m 7.15s.  Install: 19.00s.  Post-install: 0.44s.  Total: 4m 20.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/openmpi-5.0.5-hz4ws4npfhzskhq4n5kezwo4i3ql7k2a
==> Installing py-pip-23.1.2-fz7hkkrkt4uyc7pok6ecgmxzavxdvb7p [68/91]
==> No binary for py-pip-23.1.2-fz7hkkrkt4uyc7pok6ecgmxzavxdvb7p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-fz7hkkrkt4uyc7pok6ecgmxzavxdvb7p
  Stage: 0.46s.  Install: 2.15s.  Post-install: 0.17s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/py-pip-23.1.2-fz7hkkrkt4uyc7pok6ecgmxzavxdvb7p
==> Installing Tpmumps-3.0.4-mlwhzmek3jxw5vs6yfne23gmkcazolhq [69/91]
==> No binary for Tpmumps-3.0.4-mlwhzmek3jxw5vs6yfne23gmkcazolhq found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-mlwhzmek3jxw5vs6yfne23gmkcazolhq
  Stage: 0.89s.  Autoreconf: 0.71s.  Configure: 5.55s.  Build: 13.67s.  Install: 0.22s.  Post-install: 0.02s.  Total: 21.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/Tpmumps-3.0.4-mlwhzmek3jxw5vs6yfne23gmkcazolhq
==> Installing c-blosc-1.21.5-t3lss3n4ieqx3kjldxpzpqfh6mcwipxu [70/91]
==> No binary for c-blosc-1.21.5-t3lss3n4ieqx3kjldxpzpqfh6mcwipxu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-t3lss3n4ieqx3kjldxpzpqfh6mcwipxu
  Stage: 0.55s.  Cmake: 0.45s.  Build: 1.03s.  Install: 0.09s.  Post-install: 0.02s.  Total: 2.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/c-blosc-1.21.5-t3lss3n4ieqx3kjldxpzpqfh6mcwipxu
==> Installing parmetis-4.0.3-uaes442meun5kfq5556anym52vgglllw [71/91]
==> No binary for parmetis-4.0.3-uaes442meun5kfq5556anym52vgglllw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-uaes442meun5kfq5556anym52vgglllw
  Stage: 0.53s.  Cmake: 0.68s.  Build: 1.50s.  Install: 0.13s.  Post-install: 0.03s.  Total: 2.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/parmetis-4.0.3-uaes442meun5kfq5556anym52vgglllw
==> Installing parallel-netcdf-1.12.3-7r4oakdnpjh77lgohs6x2vfpk5itumgl [72/91]
==> No binary for parallel-netcdf-1.12.3-7r4oakdnpjh77lgohs6x2vfpk5itumgl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-7r4oakdnpjh77lgohs6x2vfpk5itumgl
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 24.36s.  Build: 37.35s.  Install: 1.42s.  Post-install: 0.05s.  Total: 1m 3.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/parallel-netcdf-1.12.3-7r4oakdnpjh77lgohs6x2vfpk5itumgl
==> Installing hdf5-1.12.2-y2wijstma434se4a6jey7673zk37yd5b [73/91]
==> No binary for hdf5-1.12.2-y2wijstma434se4a6jey7673zk37yd5b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-y2wijstma434se4a6jey7673zk37yd5b
  Stage: 0.91s.  Cmake: 20.21s.  Build: 28.99s.  Install: 0.60s.  Post-install: 0.38s.  Total: 51.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/hdf5-1.12.2-y2wijstma434se4a6jey7673zk37yd5b
==> Installing py-setuptools-69.2.0-ih6dfrnlqw3uywllaplq3bcc3fcb6cxl [74/91]
==> No binary for py-setuptools-69.2.0-ih6dfrnlqw3uywllaplq3bcc3fcb6cxl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c2/c21c49fb1042386df081cb5d86759792ab89efca84cf114889191cd09aacc80c.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-ih6dfrnlqw3uywllaplq3bcc3fcb6cxl
  Stage: 0.10s.  Install: 0.69s.  Post-install: 0.09s.  Total: 0.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/py-setuptools-69.2.0-ih6dfrnlqw3uywllaplq3bcc3fcb6cxl
==> Installing py-wheel-0.41.2-iokngtm6nicwwaoqeak44avyltawq4gp [75/91]
==> No binary for py-wheel-0.41.2-iokngtm6nicwwaoqeak44avyltawq4gp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-iokngtm6nicwwaoqeak44avyltawq4gp
  Stage: 0.08s.  Install: 0.37s.  Post-install: 0.03s.  Total: 0.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/py-wheel-0.41.2-iokngtm6nicwwaoqeak44avyltawq4gp
==> Installing ipopt-3.14.5-byuyj6527lbv7h4xkorjm7pfqel4mrx7 [76/91]
==> No binary for ipopt-3.14.5-byuyj6527lbv7h4xkorjm7pfqel4mrx7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-byuyj6527lbv7h4xkorjm7pfqel4mrx7
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 10.74s.  Build: 1m 51.67s.  Install: 0.78s.  Post-install: 0.03s.  Total: 2m 3.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/ipopt-3.14.5-byuyj6527lbv7h4xkorjm7pfqel4mrx7
==> Installing cgns-4.4.0-bc7nfhwcd4rtdyvt3dynk25kdgfpsomn [77/91]
==> No binary for cgns-4.4.0-bc7nfhwcd4rtdyvt3dynk25kdgfpsomn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-bc7nfhwcd4rtdyvt3dynk25kdgfpsomn
  Stage: 0.46s.  Cmake: 1.96s.  Build: 29.73s.  Install: 0.22s.  Post-install: 0.04s.  Total: 32.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/cgns-4.4.0-bc7nfhwcd4rtdyvt3dynk25kdgfpsomn
==> Installing matio-1.5.26-zc6anqftqtjkuz2foasoryoee4sa5g6a [78/91]
==> No binary for matio-1.5.26-zc6anqftqtjkuz2foasoryoee4sa5g6a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-zc6anqftqtjkuz2foasoryoee4sa5g6a
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 7.75s.  Build: 18.46s.  Install: 0.28s.  Post-install: 0.05s.  Total: 27.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/matio-1.5.26-zc6anqftqtjkuz2foasoryoee4sa5g6a
==> Installing netcdf-c-4.9.2-dhw4ozeckepqrj6dwrs64xtqqcrhfw7e [79/91]
==> No binary for netcdf-c-4.9.2-dhw4ozeckepqrj6dwrs64xtqqcrhfw7e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-dhw4ozeckepqrj6dwrs64xtqqcrhfw7e
  Stage: 1.20s.  Autoreconf: 0.00s.  Configure: 20.47s.  Build: 14.95s.  Install: 1.70s.  Post-install: 0.04s.  Total: 38.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/netcdf-c-4.9.2-dhw4ozeckepqrj6dwrs64xtqqcrhfw7e
==> Installing py-flit-core-3.9.0-bbyste5azxev6k7v6no5vam7em26lph3 [80/91]
==> No binary for py-flit-core-3.9.0-bbyste5azxev6k7v6no5vam7em26lph3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-bbyste5azxev6k7v6no5vam7em26lph3
  Stage: 0.24s.  Install: 0.59s.  Post-install: 0.04s.  Total: 0.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/py-flit-core-3.9.0-bbyste5azxev6k7v6no5vam7em26lph3
==> Installing py-cython-3.0.10-sv3nv5y3nc6seborucuso5mysn75mvn4 [81/91]
==> No binary for py-cython-3.0.10-sv3nv5y3nc6seborucuso5mysn75mvn4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dc/dcc96739331fb854dcf503f94607576cfe8488066c61ca50dfd55836f132de99.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-sv3nv5y3nc6seborucuso5mysn75mvn4
  Stage: 0.62s.  Install: 3m 0.54s.  Post-install: 0.13s.  Total: 3m 1.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/py-cython-3.0.10-sv3nv5y3nc6seborucuso5mysn75mvn4
==> Installing meson-1.5.1-ymqrtyv32b3ckdqyqs53xajl7tqaf3ad [82/91]
==> No binary for meson-1.5.1-ymqrtyv32b3ckdqyqs53xajl7tqaf3ad found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-ymqrtyv32b3ckdqyqs53xajl7tqaf3ad
  Stage: 0.63s.  Install: 1.50s.  Post-install: 0.09s.  Total: 2.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/meson-1.5.1-ymqrtyv32b3ckdqyqs53xajl7tqaf3ad
==> Installing trilinos-15.0.0-txrkzpjz7ryfoyskjsn2cmqmpmbwcgtf [83/91]
==> No binary for trilinos-15.0.0-txrkzpjz7ryfoyskjsn2cmqmpmbwcgtf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-txrkzpjz7ryfoyskjsn2cmqmpmbwcgtf
  Stage: 8.89s.  Cmake: 14.65s.  Build: 14m 30.66s.  Install: 3.73s.  Post-install: 3.09s.  Total: 15m 1.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/trilinos-15.0.0-txrkzpjz7ryfoyskjsn2cmqmpmbwcgtf
==> Installing py-packaging-23.1-vyzycr6kwkygctosv3czf4hsvmro2d6y [84/91]
==> No binary for py-packaging-23.1-vyzycr6kwkygctosv3czf4hsvmro2d6y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-vyzycr6kwkygctosv3czf4hsvmro2d6y
  Stage: 0.37s.  Install: 0.57s.  Post-install: 0.02s.  Total: 1.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/py-packaging-23.1-vyzycr6kwkygctosv3czf4hsvmro2d6y
==> Installing py-pyproject-metadata-0.7.1-p5smeyqavlt65mhuwwrhte6mx42pcirx [85/91]
==> No binary for py-pyproject-metadata-0.7.1-p5smeyqavlt65mhuwwrhte6mx42pcirx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-p5smeyqavlt65mhuwwrhte6mx42pcirx
  Stage: 0.27s.  Install: 0.69s.  Post-install: 0.02s.  Total: 1.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/py-pyproject-metadata-0.7.1-p5smeyqavlt65mhuwwrhte6mx42pcirx
==> Installing py-meson-python-0.16.0-45stun4udbrfj6cinhydslwzci4v53so [86/91]
==> No binary for py-meson-python-0.16.0-45stun4udbrfj6cinhydslwzci4v53so found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-45stun4udbrfj6cinhydslwzci4v53so
  Stage: 0.36s.  Install: 1.21s.  Post-install: 0.03s.  Total: 1.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/py-meson-python-0.16.0-45stun4udbrfj6cinhydslwzci4v53so
==> Installing py-numpy-2.1.1-p3tl3ubwbepytrvis4jmxu5wu4jkfcnb [87/91]
==> No binary for py-numpy-2.1.1-p3tl3ubwbepytrvis4jmxu5wu4jkfcnb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d0/d0cf7d55b1051387807405b3898efafa862997b4cba8aa5dbe657be794afeafd.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.1.1-p3tl3ubwbepytrvis4jmxu5wu4jkfcnb
  Stage: 1.12s.  Install: 59.58s.  Post-install: 0.26s.  Total: 1m 1.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/py-numpy-2.1.1-p3tl3ubwbepytrvis4jmxu5wu4jkfcnb
==> Installing nlopt-2.7.1-uy7omids4zs2tjnbkaapqry7rhlgpv4w [88/91]
==> No binary for nlopt-2.7.1-uy7omids4zs2tjnbkaapqry7rhlgpv4w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/db/db88232fa5cef0ff6e39943fc63ab6074208831dc0031cf1545f6ecd31ae2a1a.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-uy7omids4zs2tjnbkaapqry7rhlgpv4w
  Stage: 0.47s.  Cmake: 3.55s.  Build: 6.17s.  Install: 0.15s.  Post-install: 0.04s.  Total: 10.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/nlopt-2.7.1-uy7omids4zs2tjnbkaapqry7rhlgpv4w
==> Installing platoengine-develop-nbez6734m7csfdrausk2v6mdy525tyem [89/91]
==> No binary for platoengine-develop-nbez6734m7csfdrausk2v6mdy525tyem found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/platoengine-develop-nbez6734m7csfdrausk2v6mdy525tyem/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-nbez6734m7csfdrausk2v6mdy525tyem
  Stage: 0.00s.  Cmake: 2.98s.  Build: 2m 29.07s.  Install: 0.86s.  Post-install: 1.03s.  Total: 2m 34.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/platoengine-develop-nbez6734m7csfdrausk2v6mdy525tyem
==> Installing platoanalyze-develop-git4fiov5box6lihnrejl75gcsj7d6y2 [90/91]
==> No binary for platoanalyze-develop-git4fiov5box6lihnrejl75gcsj7d6y2 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/platoanalyze-develop-git4fiov5box6lihnrejl75gcsj7d6y2/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-git4fiov5box6lihnrejl75gcsj7d6y2
  Stage: 0.00s.  Cmake: 2.50s.  Build: 8m 37.40s.  Install: 1.60s.  Post-install: 2.05s.  Total: 8m 43.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/platoanalyze-develop-git4fiov5box6lihnrejl75gcsj7d6y2
==> Installing morphormtests-main-7vhqk5sza6xbfhc3qgflkooi2nwjzyp3 [91/91]
==> No binary for morphormtests-main-7vhqk5sza6xbfhc3qgflkooi2nwjzyp3 found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/morphormtests-main-7vhqk5sza6xbfhc3qgflkooi2nwjzyp3/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-7vhqk5sza6xbfhc3qgflkooi2nwjzyp3
  Stage: 0.00s.  Cmake: 0.90s.  Build: 0.03s.  Install: 0.06s.  Post-install: 0.06s.  Total: 1.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.2.0/morphormtests-main-7vhqk5sza6xbfhc3qgflkooi2nwjzyp3
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.05 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.96 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.09 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   12.42 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  12.42 sec*proc (1 test)
small    =   1.11 sec*proc (4 tests)

Total Test time (real) =  13.54 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/76 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    0.93 sec
      Start  2: runPlatoMainUnitTester
 2/76 Test  #2: runPlatoMainUnitTester ................................   Passed   12.93 sec
      Start  3: runPlatoOperationsUnitTester
 3/76 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.09 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/76 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.01 sec
      Start  5: runPlatoToolsUnitTester
 5/76 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.05 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/76 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    6.77 sec
      Start  7: Analyze_MassProp3D_MMA
 7/76 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  120.30 sec
      Start  8: Analyze_CompMin2D_OC
 8/76 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.33 sec
      Start  9: Analyze_PruneRefine_2D
 9/76 Test  #9: Analyze_PruneRefine_2D ................................   Passed    7.00 sec
      Start 10: Analyze_PruneRefine_3D
10/76 Test #10: Analyze_PruneRefine_3D ................................   Passed   67.91 sec
      Start 11: Analyze_LocalConstraint_3D
11/76 Test #11: Analyze_LocalConstraint_3D ............................   Passed   12.52 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/76 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   32.27 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/76 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.17 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/76 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   42.96 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/76 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  189.98 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/76 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.65 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/76 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  481.86 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/76 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   99.01 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/76 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   99.43 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/76 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   17.96 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/76 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  289.20 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/76 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  151.88 sec
      Start 23: Analyze_NLMech2D_MMA
23/76 Test #23: Analyze_NLMech2D_MMA ..................................   Passed  105.34 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/76 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   35.81 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/76 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  107.72 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/76 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    6.54 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/76 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   79.33 sec
      Start 28: Analyze_MultiScenario
28/76 Test #28: Analyze_MultiScenario .................................   Passed  132.98 sec
      Start 29: Analyze_ParallelESP_MMA
29/76 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    0.36 sec
      Start 30: Elastic_Tet4_timing
30/76 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/76 Test #31: Elastic_Tet4_regression ...............................   Passed    8.17 sec
      Start 32: Elastic_Tri3_timing
32/76 Test #32: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 33: Elastic_Tri3_regression
33/76 Test #33: Elastic_Tri3_regression ...............................   Passed    0.16 sec
      Start 34: JouleHeating_Tet4_timing
34/76 Test #34: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 35: JouleHeating_Tet4_regression
35/76 Test #35: JouleHeating_Tet4_regression ..........................   Passed    0.25 sec
      Start 36: Electrostatics_Tet4_timing
36/76 Test #36: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 37: Electrostatics_Tet4_regression
37/76 Test #37: Electrostatics_Tet4_regression ........................   Passed    0.20 sec
      Start 38: Thermoelastic_Tet4_timing
38/76 Test #38: Thermoelastic_Tet4_timing .............................   Passed    0.01 sec
      Start 39: Thermoelastic_Tet4_regression
39/76 Test #39: Thermoelastic_Tet4_regression .........................   Passed   21.25 sec
      Start 40: Thermoelastic_Tet4_Expr_timing
40/76 Test #40: Thermoelastic_Tet4_Expr_timing ........................   Passed    0.01 sec
      Start 41: Thermoelastic_Tet4_Expr_regression
41/76 Test #41: Thermoelastic_Tet4_Expr_regression ....................   Passed   21.12 sec
      Start 42: runRealArrayUnitTests
42/76 Test #42: runRealArrayUnitTests .................................   Passed    0.04 sec
      Start 43: runExpressionParserUnitTests
43/76 Test #43: runExpressionParserUnitTests ..........................   Passed    0.06 sec
      Start 44: runBLASUnitTests
44/76 Test #44: runBLASUnitTests ......................................   Passed    0.15 sec
      Start 45: runPlatoMathHelpersUnitTests
45/76 Test #45: runPlatoMathHelpersUnitTests ..........................   Passed    0.17 sec
      Start 46: runCrsMatrixUtilsUnitTests
46/76 Test #46: runCrsMatrixUtilsUnitTests ............................   Passed    0.12 sec
      Start 47: runElementUnitTests
47/76 Test #47: runElementUnitTests ...................................   Passed    0.15 sec
      Start 48: runLinearMaterialModelUnitTests
48/76 Test #48: runLinearMaterialModelUnitTests .......................   Passed    0.12 sec
      Start 49: runMaterialBasisUnitTests
49/76 Test #49: runMaterialBasisUnitTests .............................   Passed    0.05 sec
      Start 50: runMeshMapUnitTests
50/76 Test #50: runMeshMapUnitTests ...................................   Passed    7.37 sec
      Start 51: runPlatoMaterialModelUnitTests
51/76 Test #51: runPlatoMaterialModelUnitTests ........................   Passed    0.12 sec
      Start 52: runPlatoMathTypesUnitTests
52/76 Test #52: runPlatoMathTypesUnitTests ............................   Passed    0.05 sec
      Start 53: runPlatoSpatialModelUnitTests
53/76 Test #53: runPlatoSpatialModelUnitTests .........................   Passed    0.14 sec
      Start 54: runReadDataUnitTests
54/76 Test #54: runReadDataUnitTests ..................................   Passed    0.13 sec
      Start 55: runTensorNormUnitTests
55/76 Test #55: runTensorNormUnitTests ................................   Passed    0.06 sec
      Start 56: runReadWriteUtilitiesUnitTests
56/76 Test #56: runReadWriteUtilitiesUnitTests ........................   Passed    0.13 sec
      Start 57: runManufacturingCriteriaUnitTests
57/76 Test #57: runManufacturingCriteriaUnitTests .....................   Passed    0.21 sec
      Start 58: runAugmentedLagrangianCriterionUnitTests
58/76 Test #58: runAugmentedLagrangianCriterionUnitTests ..............   Passed    0.61 sec
      Start 59: runAugLagStressUnitTests
59/76 Test #59: runAugLagStressUnitTests ..............................   Passed    0.18 sec
      Start 60: runCriterionStateResponseUnitTests
60/76 Test #60: runCriterionStateResponseUnitTests ....................   Passed    0.16 sec
      Start 61: runEllipticNitscheUnitTests
61/76 Test #61: runEllipticNitscheUnitTests ...........................   Passed    0.16 sec
      Start 62: runElastic_Tet10UnitTests
62/76 Test #62: runElastic_Tet10UnitTests .............................   Passed    0.17 sec
      Start 63: runElastostaticTotalLagrangianUnitTests
63/76 Test #63: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.14 sec
      Start 64: runElastostaticUnitTests
64/76 Test #64: runElastostaticUnitTests ..............................   Passed    0.19 sec
      Start 65: runElectroelasticUnitTests
65/76 Test #65: runElectroelasticUnitTests ............................   Passed    0.11 sec
      Start 66: runElectrostaticsUnitTests
66/76 Test #66: runElectrostaticsUnitTests ............................   Passed    0.14 sec
      Start 67: runElectroThermalUnitTests
67/76 Test #67: runElectroThermalUnitTests ............................   Passed    0.14 sec
      Start 68: runMultipointConstraintUnitTests
68/76 Test #68: runMultipointConstraintUnitTests ......................   Passed    0.13 sec
      Start 69: runSolutionFunctionUnitTests
69/76 Test #69: runSolutionFunctionUnitTests ..........................   Passed    0.13 sec
      Start 70: runSolverInterfaceUnitTests
70/76 Test #70: runSolverInterfaceUnitTests ...........................   Passed    0.19 sec
      Start 71: runThermoelasticUnitTests
71/76 Test #71: runThermoelasticUnitTests .............................   Passed    0.15 sec
      Start 72: runThermoelastostaticTotalLagrangianUnitTests
72/76 Test #72: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.14 sec
      Start 73: runThermostaticUnitTests
73/76 Test #73: runThermostaticUnitTests ..............................   Passed    0.14 sec
      Start 74: runVolumeAverageCriterionUnitTests
74/76 Test #74: runVolumeAverageCriterionUnitTests ....................   Passed    0.18 sec
      Start 75: runTachoSolverUnitTests
75/76 Test #75: runTachoSolverUnitTests ...............................   Passed    0.12 sec
      Start 76: runHelmholtzFilterUnitTests
76/76 Test #76: runHelmholtzFilterUnitTests ...........................   Passed    0.15 sec

99% tests passed, 1 tests failed out of 76

Label Time Summary:
large     = 524.83 sec*proc (2 tests)
medium    = 902.33 sec*proc (11 tests)
small     =  19.36 sec*proc (3 tests)

Total Test time (real) = 2181.92 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized 1 spec:
 -   gr5zbjd  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   d2ixjjt      ^cmake@3.30.2%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo patches=dbc3892 arch=linux-ubuntu24.04-cascadelake
 -   wrufgsd          ^curl@8.8.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   krgvjg5              ^nghttp2@1.63.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   xeh6e35                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   dxeyj6y              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   xr44kgr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   rnsnj36          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   fsafqre          ^zlib-ng@2.2.1%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   h3xw6ko      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   cqg7ydw          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ujfot65              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   i3l4jwr              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   dpdyb3r      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   binllmh          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   vwfryrb              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   4bdvyfq              ^expat@2.6.3%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   dp77gmc                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7v3wrgm                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   35kbrcg              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5flprvw              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   h2ztmpk                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   55hne5r                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   jrgwv46              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lajqent              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   edkvojm              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu24.04-cascadelake
 -   uuenn3f              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yjbpz27              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ksfwqxz      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  tjzktbr      ^glibc@2.39%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   siidu4m      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   gtbr6aa      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   vnk5nwz          ^openmpi@5.0.5%gcc@11.4.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   tuwbrvy              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   65n3ffb                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   yavqsep                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   krsf5xf              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2cqmjcy              ^hwloc@2.11.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   7zqhkoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ghhwczh                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ygeivyu              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   h53rw55              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3eyz2n3                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   lhc4rug              ^numactl@2.0.18%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   b5u34bb              ^openssh@9.8p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tdi53na                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mypwvvm                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zwny2sf                  ^libedit@3.1-20240808%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ngcsmlu              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   5qnjxhw                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   546z75c              ^pmix@5.0.3%gcc@11.4.0~munge~python~restful build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lw2bixz          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   uld5mf2      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7k5nl2d      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   gcds2ik          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu24.04-cascadelake
 -   snmuzsa          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   xjo4ugt          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   quuihfl          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   jxsturo              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   5l7hggl              ^kokkos-nvcc-wrapper@4.4.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   nkku3j5              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   dyirtov              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   mtmghjs              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   jovuulh                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   n6pvzxy                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   jsxbemu                      ^snappy@1.2.1%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   7lhnc55                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   kx2vebj                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   345nmtj              ^openblas@0.3.28%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile patches=d0b9276 symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   6w2orbf              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ms752yj              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   ljuhpnl              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   qha27bh      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   23exgqp          ^boost@1.86.0%gcc@11.4.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   gwzytf5          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu24.04-cascadelake
 -   idfq7jj          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   oc4uqsv              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   r5v3mtp          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   qd62a27          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   skpdwlf              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   oueb57l              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   me3itg7                  ^pcre2@10.44%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   pdro2vy          ^py-numpy@2.1.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   3kuzsx7              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   4jloygr                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   2ikx552              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   vtcehp7                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   udwprwk                      ^ninja@1.12.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   pxs5hjs                          ^re2c@3.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   rzjfx2m                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   w4kxxkp                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   mpnams5                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   igsfqvk              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   hm67ffk              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

[+] /usr (external glibc-2.39-tjzktbrv7ifygiroajpzl2scvhjzg3iz)
==> Installing gcc-runtime-11.4.0-ksfwqxzc3lfpijnjngaknxorkbg2uikn [2/94]
==> No binary for gcc-runtime-11.4.0-ksfwqxzc3lfpijnjngaknxorkbg2uikn found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-ksfwqxzc3lfpijnjngaknxorkbg2uikn
  Stage: 0.00s.  Install: 0.07s.  Post-install: 0.04s.  Total: 0.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-ksfwqxzc3lfpijnjngaknxorkbg2uikn
==> Installing gmake-4.4.1-siidu4mogdknw6tfkygfvuysmwgirlgp [3/94]
==> No binary for gmake-4.4.1-siidu4mogdknw6tfkygfvuysmwgirlgp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-siidu4mogdknw6tfkygfvuysmwgirlgp
  Stage: 0.06s.  Install: 13.86s.  Post-install: 0.01s.  Total: 13.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-siidu4mogdknw6tfkygfvuysmwgirlgp
==> Installing ca-certificates-mozilla-2023-05-30-xr44kgr7rflchubamyflwowpcsz42fn2 [4/94]
==> No binary for ca-certificates-mozilla-2023-05-30-xr44kgr7rflchubamyflwowpcsz42fn2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-xr44kgr7rflchubamyflwowpcsz42fn2
  Stage: 0.00s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-xr44kgr7rflchubamyflwowpcsz42fn2
==> Installing boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk [5/94]
==> No binary for boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1b/1bed88e40401b2cb7a1f76d4bab499e352fa4d0c5f31c0dbae64e24d34d7513b.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk
  Stage: 15.50s.  Install: 1m 4.12s.  Post-install: 2.42s.  Total: 1m 22.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk
==> Installing zstd-1.5.6-kx2vebjefkb6hmnbbb36v5wd57lyo6da [6/94]
==> No binary for zstd-1.5.6-kx2vebjefkb6hmnbbb36v5wd57lyo6da found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-kx2vebjefkb6hmnbbb36v5wd57lyo6da
  Stage: 0.07s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.86s.  Post-install: 0.01s.  Total: 12.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zstd-1.5.6-kx2vebjefkb6hmnbbb36v5wd57lyo6da
==> Installing openblas-0.3.28-345nmtjupmynerkjgx4dr2i22dosrrff [7/94]
==> No binary for openblas-0.3.28-345nmtjupmynerkjgx4dr2i22dosrrff found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f1/f1003466ad074e9b0c8d421a204121100b0751c96fc6fcf3d1456bd12f8a00a1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openblas/openblas-0.3.28-thread-buffer.patch
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.28-345nmtjupmynerkjgx4dr2i22dosrrff
  Stage: 0.77s.  Edit: 0.00s.  Build: 3m 15.78s.  Install: 2.56s.  Post-install: 0.10s.  Total: 3m 19.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-345nmtjupmynerkjgx4dr2i22dosrrff
==> Installing pkgconf-2.2.0-lw2bixz7t5y5hbzvgcwrdzii76sy4p6t [8/94]
==> No binary for pkgconf-2.2.0-lw2bixz7t5y5hbzvgcwrdzii76sy4p6t found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b0/b06ff63a83536aa8c2f6422fa80ad45e4833f590266feb14eaddfe1d4c853c69.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-lw2bixz7t5y5hbzvgcwrdzii76sy4p6t
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 3.88s.  Build: 1.03s.  Install: 0.36s.  Post-install: 0.01s.  Total: 5.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-lw2bixz7t5y5hbzvgcwrdzii76sy4p6t
==> Installing zlib-ng-2.2.1-fsafqreabt3gzofzfhfpaznepqthksbq [9/94]
==> No binary for zlib-ng-2.2.1-fsafqreabt3gzofzfhfpaznepqthksbq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ec/ec6a76169d4214e2e8b737e0850ba4acb806c69eeace6240ed4481b9f5c57cdf.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.1-fsafqreabt3gzofzfhfpaznepqthksbq
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 3.91s.  Build: 0.95s.  Install: 0.12s.  Post-install: 0.01s.  Total: 5.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.1-fsafqreabt3gzofzfhfpaznepqthksbq
==> Installing numdiff-5.9.0-uld5mf2sly3q7hfnt657fucfnowl4nwe [10/94]
==> No binary for numdiff-5.9.0-uld5mf2sly3q7hfnt657fucfnowl4nwe found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-uld5mf2sly3q7hfnt657fucfnowl4nwe
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 5.12s.  Build: 0.16s.  Install: 0.95s.  Post-install: 0.02s.  Total: 6.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-uld5mf2sly3q7hfnt657fucfnowl4nwe
==> Installing libiconv-1.17-ujfot65uwo3v7y5vbwdmk77nzabfzk45 [11/94]
==> No binary for libiconv-1.17-ujfot65uwo3v7y5vbwdmk77nzabfzk45 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-ujfot65uwo3v7y5vbwdmk77nzabfzk45
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 16.07s.  Build: 7.18s.  Install: 1.11s.  Post-install: 0.04s.  Total: 24.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libiconv-1.17-ujfot65uwo3v7y5vbwdmk77nzabfzk45
==> Installing libmd-1.0.4-7v3wrgm5e36e7shmowpyct3zhhs4qi6s [12/94]
==> No binary for libmd-1.0.4-7v3wrgm5e36e7shmowpyct3zhhs4qi6s found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-7v3wrgm5e36e7shmowpyct3zhhs4qi6s
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 4.86s.  Build: 0.58s.  Install: 0.24s.  Post-install: 0.02s.  Total: 5.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libmd-1.0.4-7v3wrgm5e36e7shmowpyct3zhhs4qi6s
==> Installing berkeley-db-18.1.40-5qnjxhwhxjuuxbqe2n36qrgc2pjy37zt [13/94]
==> No binary for berkeley-db-18.1.40-5qnjxhwhxjuuxbqe2n36qrgc2pjy37zt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-5qnjxhwhxjuuxbqe2n36qrgc2pjy37zt
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 16.98s.  Build: 5.36s.  Install: 0.68s.  Post-install: 0.03s.  Total: 23.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-5qnjxhwhxjuuxbqe2n36qrgc2pjy37zt
==> Installing libsigsegv-2.14-yavqseppsitughrgb7lu23yj3qjzmjgx [14/94]
==> No binary for libsigsegv-2.14-yavqseppsitughrgb7lu23yj3qjzmjgx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-yavqseppsitughrgb7lu23yj3qjzmjgx
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 5.62s.  Build: 0.60s.  Install: 0.17s.  Post-install: 0.01s.  Total: 6.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-yavqseppsitughrgb7lu23yj3qjzmjgx
==> Installing libffi-3.4.6-jrgwv46wcsqsbuw5sfelvfmh25tsy2y6 [15/94]
==> No binary for libffi-3.4.6-jrgwv46wcsqsbuw5sfelvfmh25tsy2y6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-jrgwv46wcsqsbuw5sfelvfmh25tsy2y6
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 6.25s.  Build: 1.08s.  Install: 0.40s.  Post-install: 0.01s.  Total: 7.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libffi-3.4.6-jrgwv46wcsqsbuw5sfelvfmh25tsy2y6
==> Installing findutils-4.9.0-3eyz2n37dljfghjunc4fwrpiiv3jyw6i [16/94]
==> No binary for findutils-4.9.0-3eyz2n37dljfghjunc4fwrpiiv3jyw6i found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-3eyz2n37dljfghjunc4fwrpiiv3jyw6i
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 43.15s.  Build: 2.80s.  Install: 1.38s.  Post-install: 0.03s.  Total: 47.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/findutils-4.9.0-3eyz2n37dljfghjunc4fwrpiiv3jyw6i
==> Installing pcre2-10.44-me3itg7qsriib22v6g55ypdd42dtvcvd [17/94]
==> No binary for pcre2-10.44-me3itg7qsriib22v6g55ypdd42dtvcvd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-me3itg7qsriib22v6g55ypdd42dtvcvd
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 5.14s.  Build: 11.73s.  Install: 0.78s.  Post-install: 0.05s.  Total: 18.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pcre2-10.44-me3itg7qsriib22v6g55ypdd42dtvcvd
==> Installing zlib-1.3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f [18/94]
==> No binary for zlib-1.3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f
  Stage: 0.04s.  Edit: 0.48s.  Build: 0.47s.  Install: 0.12s.  Post-install: 0.01s.  Total: 1.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f
==> Installing lz4-1.9.4-n6pvzxybgwjka6mu736i3v6kzc2fb233 [19/94]
==> No binary for lz4-1.9.4-n6pvzxybgwjka6mu736i3v6kzc2fb233 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-n6pvzxybgwjka6mu736i3v6kzc2fb233
  Stage: 0.02s.  Edit: 0.00s.  Build: 1.24s.  Install: 0.09s.  Post-install: 0.01s.  Total: 1.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/lz4-1.9.4-n6pvzxybgwjka6mu736i3v6kzc2fb233
==> Installing re2c-3.0-pxs5hjsp2xvivbiwf5uq6lqk5wpy3nzi [20/94]
==> No binary for re2c-3.0-pxs5hjsp2xvivbiwf5uq6lqk5wpy3nzi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b3/b3babbbb1461e13fe22c630a40c43885efcfbbbb585830c6f4c0d791cf82ba0b.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.0-pxs5hjsp2xvivbiwf5uq6lqk5wpy3nzi
  Stage: 0.16s.  Configure: 6.00s.  Build: 9.25s.  Install: 0.15s.  Post-install: 0.06s.  Total: 15.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/re2c-3.0-pxs5hjsp2xvivbiwf5uq6lqk5wpy3nzi
==> Installing xz-5.4.6-i3l4jwrpyb4x7eymnny4btak2jnunvrj [21/94]
==> No binary for xz-5.4.6-i3l4jwrpyb4x7eymnny4btak2jnunvrj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-i3l4jwrpyb4x7eymnny4btak2jnunvrj
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 9.37s.  Build: 3.02s.  Install: 2.26s.  Post-install: 0.05s.  Total: 14.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/xz-5.4.6-i3l4jwrpyb4x7eymnny4btak2jnunvrj
==> Installing util-macros-1.20.1-ghhwczhvbga2p57cz52kvbnhmhm6466y [22/94]
==> No binary for util-macros-1.20.1-ghhwczhvbga2p57cz52kvbnhmhm6466y found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-ghhwczhvbga2p57cz52kvbnhmhm6466y
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 1.43s.  Build: 0.00s.  Install: 0.03s.  Post-install: 0.01s.  Total: 1.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-ghhwczhvbga2p57cz52kvbnhmhm6466y
==> Installing util-linux-uuid-2.40.2-yjbpz27qz65stkuycihwdqkoe5tiylpt [23/94]
==> No binary for util-linux-uuid-2.40.2-yjbpz27qz65stkuycihwdqkoe5tiylpt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-yjbpz27qz65stkuycihwdqkoe5tiylpt
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 20.76s.  Build: 0.63s.  Install: 0.53s.  Post-install: 0.07s.  Total: 22.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-yjbpz27qz65stkuycihwdqkoe5tiylpt
==> Installing ncurses-6.5-rnsnj36hyyzx5faozkrklu3zvisq635w [24/94]
==> No binary for ncurses-6.5-rnsnj36hyyzx5faozkrklu3zvisq635w found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-rnsnj36hyyzx5faozkrklu3zvisq635w
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 31.94s.  Build: 13.65s.  Install: 4.82s.  Post-install: 0.40s.  Total: 50.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ncurses-6.5-rnsnj36hyyzx5faozkrklu3zvisq635w
==> Installing pigz-2.8-55hne5rof7d2jilscmp5azl3nl6edio7 [25/94]
==> No binary for pigz-2.8-55hne5rof7d2jilscmp5azl3nl6edio7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-55hne5rof7d2jilscmp5azl3nl6edio7
  Stage: 0.01s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pigz-2.8-55hne5rof7d2jilscmp5azl3nl6edio7
==> Installing diffutils-3.10-xeh6e356mn5zdjvoxq6dnh7k7ysag5f6 [26/94]
==> No binary for diffutils-3.10-xeh6e356mn5zdjvoxq6dnh7k7ysag5f6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-xeh6e356mn5zdjvoxq6dnh7k7ysag5f6
  Stage: 0.12s.  Autoreconf: 0.00s.  Configure: 30.09s.  Build: 1.56s.  Install: 0.80s.  Post-install: 0.03s.  Total: 32.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/diffutils-3.10-xeh6e356mn5zdjvoxq6dnh7k7ysag5f6
==> Installing libbsd-0.12.2-dp77gmcv52qkndglefsci2nxy5umjsoj [27/94]
==> No binary for libbsd-0.12.2-dp77gmcv52qkndglefsci2nxy5umjsoj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-dp77gmcv52qkndglefsci2nxy5umjsoj
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 8.68s.  Build: 1.53s.  Install: 0.46s.  Post-install: 0.05s.  Total: 10.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-dp77gmcv52qkndglefsci2nxy5umjsoj
==> Installing swig-4.1.1-oueb57liskrtcf7mrvp4st47cndwr3w5 [28/94]
==> No binary for swig-4.1.1-oueb57liskrtcf7mrvp4st47cndwr3w5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-oueb57liskrtcf7mrvp4st47cndwr3w5
  Stage: 0.21s.  Autoreconf: 0.00s.  Configure: 7.49s.  Build: 4.04s.  Install: 6.13s.  Post-install: 0.12s.  Total: 18.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/swig-4.1.1-oueb57liskrtcf7mrvp4st47cndwr3w5
==> Installing libxml2-2.10.3-cqg7ydwkteguj4twzgbrpatx6q56vrrf [29/94]
==> No binary for libxml2-2.10.3-cqg7ydwkteguj4twzgbrpatx6q56vrrf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-cqg7ydwkteguj4twzgbrpatx6q56vrrf/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-cqg7ydwkteguj4twzgbrpatx6q56vrrf/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-cqg7ydwkteguj4twzgbrpatx6q56vrrf
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 6.75s.  Build: 4.88s.  Install: 0.42s.  Post-install: 0.04s.  Total: 12.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-cqg7ydwkteguj4twzgbrpatx6q56vrrf
==> Installing libpciaccess-0.17-7zqhkoqw2hfd2qpffsiqpuzj5crga7ix [30/94]
==> No binary for libpciaccess-0.17-7zqhkoqw2hfd2qpffsiqpuzj5crga7ix found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-7zqhkoqw2hfd2qpffsiqpuzj5crga7ix
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 6.13s.  Build: 0.90s.  Install: 0.30s.  Post-install: 0.01s.  Total: 7.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-7zqhkoqw2hfd2qpffsiqpuzj5crga7ix
==> Installing libedit-3.1-20240808-zwny2sfwhtv7yjg6q2huin6ujmqmzphw [31/94]
==> No binary for libedit-3.1-20240808-zwny2sfwhtv7yjg6q2huin6ujmqmzphw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-zwny2sfwhtv7yjg6q2huin6ujmqmzphw
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 7.12s.  Build: 1.79s.  Install: 0.34s.  Post-install: 0.02s.  Total: 9.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libedit-3.1-20240808-zwny2sfwhtv7yjg6q2huin6ujmqmzphw
==> Installing readline-8.2-edkvojm4aly5zq7nrbpb6a6kouvmjkgg [32/94]
==> No binary for readline-8.2-edkvojm4aly5zq7nrbpb6a6kouvmjkgg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-edkvojm4aly5zq7nrbpb6a6kouvmjkgg
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 6.92s.  Build: 1.11s.  Install: 0.12s.  Post-install: 0.02s.  Total: 8.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/readline-8.2-edkvojm4aly5zq7nrbpb6a6kouvmjkgg
==> Installing bzip2-1.0.8-vwfryrbh6btpvvm7zmilgkkibev4xzqw [33/94]
==> No binary for bzip2-1.0.8-vwfryrbh6btpvvm7zmilgkkibev4xzqw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-vwfryrbh6btpvvm7zmilgkkibev4xzqw
  Stage: 0.05s.  Install: 1.71s.  Post-install: 0.01s.  Total: 1.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-vwfryrbh6btpvvm7zmilgkkibev4xzqw
==> Installing nghttp2-1.63.0-krgvjg56dsevf6jcqeue4dwn3rsuxykl [34/94]
==> No binary for nghttp2-1.63.0-krgvjg56dsevf6jcqeue4dwn3rsuxykl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/93/9318a2cc00238f5dd6546212109fb833f977661321a2087f03034e25444d3dbb.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.63.0-krgvjg56dsevf6jcqeue4dwn3rsuxykl
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 11.47s.  Build: 2.55s.  Install: 0.42s.  Post-install: 0.02s.  Total: 14.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nghttp2-1.63.0-krgvjg56dsevf6jcqeue4dwn3rsuxykl
==> Installing m4-1.4.19-65n3ffbwh3e6cuuzucaji5r5f7suycye [35/94]
==> No binary for m4-1.4.19-65n3ffbwh3e6cuuzucaji5r5f7suycye found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-65n3ffbwh3e6cuuzucaji5r5f7suycye
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 37.41s.  Build: 3.22s.  Install: 0.83s.  Post-install: 0.03s.  Total: 41.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/m4-1.4.19-65n3ffbwh3e6cuuzucaji5r5f7suycye
==> Installing expat-2.6.3-4bdvyfq3x2noall7iorhx5wqdlisscuf [36/94]
==> No binary for expat-2.6.3-4bdvyfq3x2noall7iorhx5wqdlisscuf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b8baef92f328eebcf731f4d18103951c61fa8c8ec21d5ff4202fb6f2198aeb2d.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.3-4bdvyfq3x2noall7iorhx5wqdlisscuf
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 6.61s.  Build: 4.06s.  Install: 0.43s.  Post-install: 0.02s.  Total: 11.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/expat-2.6.3-4bdvyfq3x2noall7iorhx5wqdlisscuf
==> Installing cuda-11.8.0-h3xw6koeibdn5xrxdqsmfcdaeyrc366d [37/94]
==> No binary for cuda-11.8.0-h3xw6koeibdn5xrxdqsmfcdaeyrc366d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-h3xw6koeibdn5xrxdqsmfcdaeyrc366d
  Stage: 2m 17.39s.  Install: 2m 17.61s.  Post-install: 7.31s.  Total: 4m 42.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.8.0-h3xw6koeibdn5xrxdqsmfcdaeyrc366d
==> Installing gdbm-1.23-35kbrcggjddda37l2vetqawdno5ptqgk [38/94]
==> No binary for gdbm-1.23-35kbrcggjddda37l2vetqawdno5ptqgk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-35kbrcggjddda37l2vetqawdno5ptqgk
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 6.58s.  Build: 1.82s.  Install: 0.90s.  Post-install: 0.02s.  Total: 9.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gdbm-1.23-35kbrcggjddda37l2vetqawdno5ptqgk
==> Installing sqlite-3.46.0-uuenn3fcsnhbcleuhbl6l5ngkyxc2vnn [39/94]
==> No binary for sqlite-3.46.0-uuenn3fcsnhbcleuhbl6l5ngkyxc2vnn found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-uuenn3fcsnhbcleuhbl6l5ngkyxc2vnn
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 4.84s.  Build: 1m 1.65s.  Install: 0.21s.  Post-install: 0.04s.  Total: 1m 6.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-uuenn3fcsnhbcleuhbl6l5ngkyxc2vnn
==> Installing tar-1.34-h2ztmpkjuovjbpgpxtg3ui35gy2cxd3d [40/94]
==> No binary for tar-1.34-h2ztmpkjuovjbpgpxtg3ui35gy2cxd3d found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-h2ztmpkjuovjbpgpxtg3ui35gy2cxd3d
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 36.00s.  Build: 3.54s.  Install: 0.75s.  Post-install: 0.03s.  Total: 40.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tar-1.34-h2ztmpkjuovjbpgpxtg3ui35gy2cxd3d
==> Installing bison-3.8.2-mypwvvmlkdf6f6hg75vi4sq3e63nvl5w [41/94]
==> No binary for bison-3.8.2-mypwvvmlkdf6f6hg75vi4sq3e63nvl5w found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-mypwvvmlkdf6f6hg75vi4sq3e63nvl5w
  Stage: 0.21s.  Autoreconf: 0.00s.  Configure: 29.18s.  Build: 1.65s.  Install: 1.30s.  Post-install: 0.06s.  Total: 32.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bison-3.8.2-mypwvvmlkdf6f6hg75vi4sq3e63nvl5w
==> Installing libtool-2.4.7-h53rw55wvfi7yiz7bmmdxegsgj3syqrm [42/94]
==> No binary for libtool-2.4.7-h53rw55wvfi7yiz7bmmdxegsgj3syqrm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-h53rw55wvfi7yiz7bmmdxegsgj3syqrm
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 9.28s.  Build: 1.33s.  Install: 0.73s.  Post-install: 0.02s.  Total: 11.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libtool-2.4.7-h53rw55wvfi7yiz7bmmdxegsgj3syqrm
==> Installing kokkos-nvcc-wrapper-4.4.01-5l7hggl3dlurwkflydsaughc3movwrhc [43/94]
==> No binary for kokkos-nvcc-wrapper-4.4.01-5l7hggl3dlurwkflydsaughc3movwrhc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3f7096d17eaaa4004c7497ac082bf1ae3ff47b5104149e54af021a89414c3682.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.4.01-5l7hggl3dlurwkflydsaughc3movwrhc
  Stage: 0.62s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.4.01-5l7hggl3dlurwkflydsaughc3movwrhc
==> Installing hwloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc [44/94]
==> No binary for hwloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 16.78s.  Build: 6.00s.  Install: 1.28s.  Post-install: 0.09s.  Total: 24.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc
==> Installing perl-5.40.0-ngcsmlu7ed2fnbbblfu5fewicj2jiszl [45/94]
==> No binary for perl-5.40.0-ngcsmlu7ed2fnbbblfu5fewicj2jiszl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-ngcsmlu7ed2fnbbblfu5fewicj2jiszl/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-ngcsmlu7ed2fnbbblfu5fewicj2jiszl/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-ngcsmlu7ed2fnbbblfu5fewicj2jiszl
  Stage: 0.57s.  Configure: 56.74s.  Build: 25.42s.  Install: 15.72s.  Post-install: 0.48s.  Total: 1m 38.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/perl-5.40.0-ngcsmlu7ed2fnbbblfu5fewicj2jiszl
==> Installing gettext-0.22.5-5flprvwzz6aqvmme4lsvllt53qkh3kqk [46/94]
==> No binary for gettext-0.22.5-5flprvwzz6aqvmme4lsvllt53qkh3kqk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/fe/fe10c37353213d78a5b83d48af231e005c4da84db5ce88037d88355938259640.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-5flprvwzz6aqvmme4lsvllt53qkh3kqk
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 2m 4.02s.  Build: 1m 21.28s.  Install: 24.41s.  Post-install: 0.33s.  Total: 3m 50.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gettext-0.22.5-5flprvwzz6aqvmme4lsvllt53qkh3kqk
==> Installing openssl-3.3.1-dxeyj6yhhhuq233uwrftavymocgoolxu [47/94]
==> No binary for openssl-3.3.1-dxeyj6yhhhuq233uwrftavymocgoolxu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/77/777cd596284c883375a2a7a11bf5d2786fc5413255efab20c50d6ffe6d020b7e.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.1-dxeyj6yhhhuq233uwrftavymocgoolxu
  Stage: 0.42s.  Install: 32.93s.  Post-install: 0.06s.  Total: 33.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssl-3.3.1-dxeyj6yhhhuq233uwrftavymocgoolxu
==> Installing autoconf-2.72-tuwbrvyvaroqku6kggnlghbrowhyev5s [48/94]
==> No binary for autoconf-2.72-tuwbrvyvaroqku6kggnlghbrowhyev5s found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-tuwbrvyvaroqku6kggnlghbrowhyev5s
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 1.43s.  Build: 0.20s.  Install: 0.15s.  Post-install: 0.03s.  Total: 1.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/autoconf-2.72-tuwbrvyvaroqku6kggnlghbrowhyev5s
==> Installing libxcrypt-4.4.35-lajqenttg5jxcz2aaur6je35hwbcs4qc [49/94]
==> No binary for libxcrypt-4.4.35-lajqenttg5jxcz2aaur6je35hwbcs4qc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-lajqenttg5jxcz2aaur6je35hwbcs4qc
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 6.61s.  Build: 1.70s.  Install: 0.27s.  Post-install: 0.02s.  Total: 8.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-lajqenttg5jxcz2aaur6je35hwbcs4qc
==> Installing libevent-2.1.12-ygeivyu6nisuij6hdovjhf2v5n5y7u44 [50/94]
==> No binary for libevent-2.1.12-ygeivyu6nisuij6hdovjhf2v5n5y7u44 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-ygeivyu6nisuij6hdovjhf2v5n5y7u44
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 13.08s.  Build: 3.27s.  Install: 0.54s.  Post-install: 0.03s.  Total: 17.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ygeivyu6nisuij6hdovjhf2v5n5y7u44
==> Installing krb5-1.21.2-tdi53natl73jafotlop3mpalvqblrpeu [51/94]
==> No binary for krb5-1.21.2-tdi53natl73jafotlop3mpalvqblrpeu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/95/9560941a9d843c0243a71b17a7ac6fe31c7cebb5bce3983db79e52ae7e850491.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-tdi53natl73jafotlop3mpalvqblrpeu
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 21.21s.  Build: 13.28s.  Install: 2.01s.  Post-install: 0.05s.  Total: 36.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/krb5-1.21.2-tdi53natl73jafotlop3mpalvqblrpeu
==> Installing curl-8.8.0-wrufgsdhn6sn375cyxvi7u6hnyyq52ul [52/94]
==> No binary for curl-8.8.0-wrufgsdhn6sn375cyxvi7u6hnyyq52ul found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/40/40d3792d38cfa244d8f692974a567e9a5f3387c547579f1124e95ea2a1020d0d.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.8.0-wrufgsdhn6sn375cyxvi7u6hnyyq52ul
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 23.21s.  Build: 5.16s.  Install: 1.40s.  Post-install: 0.08s.  Total: 30.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/curl-8.8.0-wrufgsdhn6sn375cyxvi7u6hnyyq52ul
==> Installing automake-1.16.5-krsf5xfwrx5gmikleg7g3erjqgzjbnzf [53/94]
==> No binary for automake-1.16.5-krsf5xfwrx5gmikleg7g3erjqgzjbnzf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-krsf5xfwrx5gmikleg7g3erjqgzjbnzf
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 2.50s.  Build: 0.29s.  Install: 0.22s.  Post-install: 0.03s.  Total: 3.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/automake-1.16.5-krsf5xfwrx5gmikleg7g3erjqgzjbnzf
==> Installing python-3.11.7-binllmhsobkf3dokjh7rjn4aqhqgppe3 [54/94]
==> No binary for python-3.11.7-binllmhsobkf3dokjh7rjn4aqhqgppe3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-binllmhsobkf3dokjh7rjn4aqhqgppe3
  Stage: 0.53s.  Configure: 45.56s.  Build: 18.39s.  Install: 6.92s.  Post-install: 1.33s.  Total: 1m 12.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-3.11.7-binllmhsobkf3dokjh7rjn4aqhqgppe3
==> Installing pmix-5.0.3-546z75czemsn3aot5jvodhoe5hhxfegd [55/94]
==> No binary for pmix-5.0.3-546z75czemsn3aot5jvodhoe5hhxfegd found: installing from source
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.creationtime'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.lastuseddate#PS'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemTextContentLanguage'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseVersion'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseLabels'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.metadata:kMDItemKeyphraseConfidences'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
/usr/bin/tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3f/3f779434ed59fc3d63e4f77f170605ac3a80cd40b1f324112214b0efbdc34f13.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.3-546z75czemsn3aot5jvodhoe5hhxfegd
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 28.08s.  Build: 55.12s.  Install: 5.43s.  Post-install: 0.12s.  Total: 1m 29.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pmix-5.0.3-546z75czemsn3aot5jvodhoe5hhxfegd
==> Installing openssh-9.8p1-b5u34bbejkg2ceq73qoz4rwxdvy4imz2 [56/94]
==> No binary for openssh-9.8p1-b5u34bbejkg2ceq73qoz4rwxdvy4imz2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dd/dd8bd002a379b5d499dfb050dd1fa9af8029e80461f4bb6c523c49973f5a39f3.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.8p1-b5u34bbejkg2ceq73qoz4rwxdvy4imz2
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 42.55s.  Build: 3.00s.  Install: 0.33s.  Post-install: 0.04s.  Total: 46.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssh-9.8p1-b5u34bbejkg2ceq73qoz4rwxdvy4imz2
==> Installing cmake-3.30.2-d2ixjjtm5pdguyycqmbpvagjza7eyt2e [57/94]
==> No binary for cmake-3.30.2-d2ixjjtm5pdguyycqmbpvagjza7eyt2e found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/46/46074c781eccebc433e98f0bbfa265ca3fd4381f245ca3b140e7711531d60db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/cmake/mr-9623.patch
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.30.2-d2ixjjtm5pdguyycqmbpvagjza7eyt2e
  Stage: 0.50s.  Bootstrap: 1m 1.71s.  Build: 1m 47.51s.  Install: 2.42s.  Post-install: 1.92s.  Total: 2m 54.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cmake-3.30.2-d2ixjjtm5pdguyycqmbpvagjza7eyt2e
==> Installing numactl-2.0.18-lhc4rug5ao6gw5f6a2gzphmxdmqohvss [58/94]
==> No binary for numactl-2.0.18-lhc4rug5ao6gw5f6a2gzphmxdmqohvss found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-lhc4rug5ao6gw5f6a2gzphmxdmqohvss
  Stage: 0.01s.  Autoreconf: 3.79s.  Configure: 3.60s.  Build: 1.40s.  Install: 0.44s.  Post-install: 0.02s.  Total: 9.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numactl-2.0.18-lhc4rug5ao6gw5f6a2gzphmxdmqohvss
==> Installing ninja-1.12.1-udwprwkyaa4tzhy5kxtsaiizcavvzgrt [59/94]
==> No binary for ninja-1.12.1-udwprwkyaa4tzhy5kxtsaiizcavvzgrt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-udwprwkyaa4tzhy5kxtsaiizcavvzgrt
  Stage: 0.01s.  Configure: 17.41s.  Install: 0.02s.  Post-install: 0.03s.  Total: 17.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ninja-1.12.1-udwprwkyaa4tzhy5kxtsaiizcavvzgrt
==> Installing python-venv-1.0-skpdwlfpioydrp6si77talltvaf5qwzd [60/94]
==> No binary for python-venv-1.0-skpdwlfpioydrp6si77talltvaf5qwzd found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-skpdwlfpioydrp6si77talltvaf5qwzd
  Stage: 0.00s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-venv-1.0-skpdwlfpioydrp6si77talltvaf5qwzd
==> Installing esp-121Lin-dpdyb3ro7gmucu3hgwtvwnwptjthmeax [61/94]
==> No binary for esp-121Lin-dpdyb3ro7gmucu3hgwtvwnwptjthmeax found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-dpdyb3ro7gmucu3hgwtvwnwptjthmeax
  Stage: 6.97s.  Install: 0.36s.  Post-install: 0.95s.  Total: 8.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-dpdyb3ro7gmucu3hgwtvwnwptjthmeax
==> Installing jsoncpp-1.9.5-r5v3mtpaplbycd4py6vucxcco7kozrz3 [62/94]
==> No binary for jsoncpp-1.9.5-r5v3mtpaplbycd4py6vucxcco7kozrz3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-r5v3mtpaplbycd4py6vucxcco7kozrz3
  Stage: 0.02s.  Cmake: 1.10s.  Build: 2.35s.  Install: 0.07s.  Post-install: 0.03s.  Total: 3.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-r5v3mtpaplbycd4py6vucxcco7kozrz3
==> Installing arborx-v1.1-snmuzsa2fyoxqkohmph2kv6jfziw6ajm [63/94]
==> No binary for arborx-v1.1-snmuzsa2fyoxqkohmph2kv6jfziw6ajm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-snmuzsa2fyoxqkohmph2kv6jfziw6ajm
  Stage: 0.02s.  Cmake: 0.26s.  Build: 0.05s.  Install: 0.08s.  Post-install: 0.02s.  Total: 0.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/arborx-v1.1-snmuzsa2fyoxqkohmph2kv6jfziw6ajm
==> Installing libaec-1.0.6-7lhnc55zuzhi3s7qh6hbjjujbswusjq5 [64/94]
==> No binary for libaec-1.0.6-7lhnc55zuzhi3s7qh6hbjjujbswusjq5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-7lhnc55zuzhi3s7qh6hbjjujbswusjq5
  Stage: 0.05s.  Cmake: 0.61s.  Build: 0.62s.  Install: 0.08s.  Post-install: 0.02s.  Total: 1.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7lhnc55zuzhi3s7qh6hbjjujbswusjq5
==> Installing netlib-lapack-3.11.0-xjo4ugt5off7whtjbngob36cel2srver [65/94]
==> No binary for netlib-lapack-3.11.0-xjo4ugt5off7whtjbngob36cel2srver found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-xjo4ugt5off7whtjbngob36cel2srver
  Stage: 0.27s.  Cmake: 3.53s.  Build: 32.87s.  Install: 0.83s.  Post-install: 0.05s.  Total: 37.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-xjo4ugt5off7whtjbngob36cel2srver
==> Installing googletest-1.12.1-gwzytf54ofunudqenjwv2d3rt4ywu3vf [66/94]
==> No binary for googletest-1.12.1-gwzytf54ofunudqenjwv2d3rt4ywu3vf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-gwzytf54ofunudqenjwv2d3rt4ywu3vf
  Stage: 0.03s.  Cmake: 0.78s.  Build: 12.52s.  Install: 0.13s.  Post-install: 0.03s.  Total: 13.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.12.1-gwzytf54ofunudqenjwv2d3rt4ywu3vf
==> Installing snappy-1.2.1-jsxbemunpkt5n5x5gfguo64a52x4cwce [67/94]
==> No binary for snappy-1.2.1-jsxbemunpkt5n5x5gfguo64a52x4cwce found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-jsxbemunpkt5n5x5gfguo64a52x4cwce
  Stage: 0.03s.  Cmake: 3.30s.  Build: 1.28s.  Install: 0.05s.  Post-install: 0.02s.  Total: 4.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/snappy-1.2.1-jsxbemunpkt5n5x5gfguo64a52x4cwce
==> Installing metis-5.1.0-dyirtovmw3hy5ywvl7g5724tsbqrxjch [68/94]
==> No binary for metis-5.1.0-dyirtovmw3hy5ywvl7g5724tsbqrxjch found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-dyirtovmw3hy5ywvl7g5724tsbqrxjch
  Stage: 0.11s.  Cmake: 0.83s.  Build: 1.55s.  Install: 0.10s.  Post-install: 0.02s.  Total: 2.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dyirtovmw3hy5ywvl7g5724tsbqrxjch
==> Installing openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyyialf [69/94]
==> No binary for openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyyialf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/65/6588d57c0a4bd299a24103f4e196051b29e8b55fbda49e11d5b3d32030a32776.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyyialf
  Stage: 4.11s.  Autoreconf: 0.00s.  Configure: 1m 45.24s.  Build: 1m 56.78s.  Install: 18.83s.  Post-install: 0.45s.  Total: 4m 5.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyyialf
==> Installing py-pip-23.1.2-igsfqvkto7z55uy5rrnalcw5fbuk4mmr [70/94]
==> No binary for py-pip-23.1.2-igsfqvkto7z55uy5rrnalcw5fbuk4mmr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-igsfqvkto7z55uy5rrnalcw5fbuk4mmr
  Stage: 0.02s.  Install: 2.12s.  Post-install: 0.18s.  Total: 2.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-igsfqvkto7z55uy5rrnalcw5fbuk4mmr
==> Installing c-blosc-1.21.5-jovuulhjh2utq6wyipbnt53i24lptq6q [71/94]
==> No binary for c-blosc-1.21.5-jovuulhjh2utq6wyipbnt53i24lptq6q found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-jovuulhjh2utq6wyipbnt53i24lptq6q
  Stage: 0.06s.  Cmake: 0.47s.  Build: 0.76s.  Install: 0.07s.  Post-install: 0.02s.  Total: 1.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-jovuulhjh2utq6wyipbnt53i24lptq6q
==> Installing Tpmumps-3.0.4-oc4uqsvtl446ctkll4yygkpnkvll6up6 [72/94]
==> No binary for Tpmumps-3.0.4-oc4uqsvtl446ctkll4yygkpnkvll6up6 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-oc4uqsvtl446ctkll4yygkpnkvll6up6
  Stage: 0.89s.  Autoreconf: 0.29s.  Configure: 5.32s.  Build: 12.02s.  Install: 0.21s.  Post-install: 0.02s.  Total: 18.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-oc4uqsvtl446ctkll4yygkpnkvll6up6
==> Installing amgx-2.3.0-gcds2ikazaq3ufrjlb4wolv6hcnqhbc4 [73/94]
==> No binary for amgx-2.3.0-gcds2ikazaq3ufrjlb4wolv6hcnqhbc4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-gcds2ikazaq3ufrjlb4wolv6hcnqhbc4
  Stage: 0.49s.  Cmake: 3.81s.  Build: 5m 21.52s.  Install: 2.96s.  Post-install: 4.51s.  Total: 5m 33.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/amgx-2.3.0-gcds2ikazaq3ufrjlb4wolv6hcnqhbc4
==> Installing parmetis-4.0.3-ms752yjj5frvfaxsenro2cf77jmz7r25 [74/94]
==> No binary for parmetis-4.0.3-ms752yjj5frvfaxsenro2cf77jmz7r25 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-ms752yjj5frvfaxsenro2cf77jmz7r25
  Stage: 0.10s.  Cmake: 0.64s.  Build: 1.33s.  Install: 0.12s.  Post-install: 0.03s.  Total: 2.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-ms752yjj5frvfaxsenro2cf77jmz7r25
==> Installing parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3ieeyhl3tuv [75/94]
==> No binary for parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3ieeyhl3tuv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3ieeyhl3tuv
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 25.02s.  Build: 34.11s.  Install: 1.37s.  Post-install: 0.05s.  Total: 1m 0.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3ieeyhl3tuv
==> Installing hdf5-1.12.2-gtbr6aaskdjdrszbljauk5mtj74s5jie [76/94]
==> No binary for hdf5-1.12.2-gtbr6aaskdjdrszbljauk5mtj74s5jie found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-gtbr6aaskdjdrszbljauk5mtj74s5jie
  Stage: 0.38s.  Cmake: 20.10s.  Build: 24.15s.  Install: 0.59s.  Post-install: 0.39s.  Total: 45.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-gtbr6aaskdjdrszbljauk5mtj74s5jie
==> Installing py-setuptools-69.2.0-4jloygr7asvbxfzvgziqn4xgohevsybk [77/94]
==> No binary for py-setuptools-69.2.0-4jloygr7asvbxfzvgziqn4xgohevsybk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c2/c21c49fb1042386df081cb5d86759792ab89efca84cf114889191cd09aacc80c.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-4jloygr7asvbxfzvgziqn4xgohevsybk
  Stage: 0.01s.  Install: 0.72s.  Post-install: 0.09s.  Total: 0.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-4jloygr7asvbxfzvgziqn4xgohevsybk
==> Installing py-wheel-0.41.2-hm67ffkwmvmp4xwitenprfyfvf3d45xd [78/94]
==> No binary for py-wheel-0.41.2-hm67ffkwmvmp4xwitenprfyfvf3d45xd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-hm67ffkwmvmp4xwitenprfyfvf3d45xd
  Stage: 0.01s.  Install: 0.37s.  Post-install: 0.03s.  Total: 0.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-hm67ffkwmvmp4xwitenprfyfvf3d45xd
==> Installing ipopt-3.14.5-idfq7jjfehx6fobypsnxvevtnrhtmrlk [79/94]
==> No binary for ipopt-3.14.5-idfq7jjfehx6fobypsnxvevtnrhtmrlk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-idfq7jjfehx6fobypsnxvevtnrhtmrlk
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 10.68s.  Build: 1m 39.52s.  Install: 0.81s.  Post-install: 0.04s.  Total: 1m 51.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-idfq7jjfehx6fobypsnxvevtnrhtmrlk
==> Installing matio-1.5.26-nkku3j5g23oloxrebdcvzfdvu6gaumzg [80/94]
==> No binary for matio-1.5.26-nkku3j5g23oloxrebdcvzfdvu6gaumzg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-nkku3j5g23oloxrebdcvzfdvu6gaumzg
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 7.75s.  Build: 14.89s.  Install: 0.30s.  Post-install: 0.04s.  Total: 23.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/matio-1.5.26-nkku3j5g23oloxrebdcvzfdvu6gaumzg
==> Installing cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f [81/94]
==> No binary for cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f
  Stage: 0.05s.  Cmake: 1.92s.  Build: 25.26s.  Install: 0.23s.  Post-install: 0.04s.  Total: 27.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f
==> Installing netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6 [82/94]
==> No binary for netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 20.10s.  Build: 13.07s.  Install: 1.71s.  Post-install: 0.04s.  Total: 35.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6
==> Installing py-flit-core-3.9.0-w4kxxkphzhfptymmpqtr2giwukmoszw2 [83/94]
==> No binary for py-flit-core-3.9.0-w4kxxkphzhfptymmpqtr2giwukmoszw2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-w4kxxkphzhfptymmpqtr2giwukmoszw2
  Stage: 0.01s.  Install: 0.60s.  Post-install: 0.05s.  Total: 0.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-w4kxxkphzhfptymmpqtr2giwukmoszw2
==> Installing meson-1.5.1-vtcehp7vqnxkf22hehj5r7vi7mp3fs3u [84/94]
==> No binary for meson-1.5.1-vtcehp7vqnxkf22hehj5r7vi7mp3fs3u found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-vtcehp7vqnxkf22hehj5r7vi7mp3fs3u
  Stage: 0.16s.  Install: 1.54s.  Post-install: 0.12s.  Total: 1.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/meson-1.5.1-vtcehp7vqnxkf22hehj5r7vi7mp3fs3u
==> Installing py-cython-3.0.10-3kuzsx72q7ctpcw3zojp6ahz6dpfn2di [85/94]
==> No binary for py-cython-3.0.10-3kuzsx72q7ctpcw3zojp6ahz6dpfn2di found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dc/dcc96739331fb854dcf503f94607576cfe8488066c61ca50dfd55836f132de99.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-3kuzsx72q7ctpcw3zojp6ahz6dpfn2di
  Stage: 0.10s.  Install: 2m 34.97s.  Post-install: 0.13s.  Total: 2m 35.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-3kuzsx72q7ctpcw3zojp6ahz6dpfn2di
==> Installing trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y [86/94]
==> No binary for trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

20 errors found in build log:
     5604    [ 48%] Building CXX object packages/kokkos-kernels/CMakeFiles/kokk
             oskernels.dir/batched/eti/generated_specializations_cpp/Gemm/Batch
             ed_Gemm_t_nt_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPACE_CUDA_MEMSPACE_CUD
             ASPACE.cpp.o
     5605    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos-kernels 
             && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyyialf/bin/mp
             ic++ -DKOKKOS_DEPENDENCE -Dkokkoskernels_EXPORTS -I/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc5
             33y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/p
             ackages/kokkos-kernels/blas -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/package
             s/kokkos-kernels/blas -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/pac
             kages/kokkos-kernels/graph -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /kokkos-kernels/graph -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokk
             os-kernels/ode -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/k
             okkos-kernels -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos-kerne
             ls/common/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos-kerne
             ls/common/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos-kern
             els/common/unit_test -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokko
             s-kernels/batched -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             5.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/package
             s/kokkos-kernels/batched/eti -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packag
             es/kokkos-kernels/batched/dense/src -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src
             /packages/kokkos-kernels/batched/dense/impl -I/tmp/hansen/spack-st
             age/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/s
             pack-src/packages/kokkos-kernels/batched/dense/unit_test -I/tmp/ha
             nsen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pu
             tewu4jc533y/spack-src/packages/kokkos-kernels/batched/sparse/src -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfk
             zj57a2putewu4jc533y/spack-src/packages/kokkos-kernels/batched/spar
             se/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quui
             hfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos-kernels/bat
             ched/sparse/unit_test -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokk
             os-kernels/blas/src -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos
             -kernels/blas/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos-
             kernels/blas/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages
             /kokkos-kernels/blas/eti -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/k
             okkos-kernels/blas/tpls -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/ko
             kkos-kernels/graph/src -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kok
             kos-kernels/graph/impl -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kok
             kos-kernels/graph/eti -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/pac
             kages/kokkos-kernels/graph/eti -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pack
             ages/kokkos-kernels/sparse/src -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pack
             ages/kokkos-kernels/sparse/impl -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pac
             kages/kokkos-kernels/sparse/eti -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-q
             uuihfl/packages/kokkos-kernels/sparse/eti -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spa
             ck-src/packages/kokkos-kernels/sparse/tpls -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/kokkos-kernels/ode/src -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack
             -src/packages/kokkos-kernels/ode/impl -I/tmp/hansen/spack-stage/sp
             ack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-s
             rc/packages/kokkos-kernels/ode/unit_test -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spac
             k-build-quuihfl/packages/kokkos/core/src -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spac
             k-src/packages/kokkos/core/src -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-qu
             uihfl/packages/kokkos -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokk
             os/core/src/../../tpls/desul/include -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-bu
             ild-quuihfl/packages/kokkos/containers/src -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/kokkos/containers/src -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/kokkos/algorithms/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/kokkos/algorithms/src -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spac
             k-build-quuihfl/packages/kokkos/simd/src -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spac
             k-src/packages/kokkos/simd/src -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-2cq
             mjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-
             0.3.28-345nmtjupmynerkjgx4dr2i22dosrrff/include -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0
             /netlib-lapack-3.11.0-xjo4ugt5off7whtjbngob36cel2srver/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/metis-5.1.0-dyirtovmw3hy5ywvl7g5724tsbqrxjch/inclu
             de -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 
             -fPIC -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT packages/kokkos-ke
             rnels/CMakeFiles/kokkoskernels.dir/batched/eti/generated_specializ
             ations_cpp/Gemm/Batched_Gemm_t_nt_blr_eti_DOUBLE_LAYOUTLEFT_EXECSP
             ACE_CUDA_MEMSPACE_CUDASPACE.cpp.o -MF CMakeFiles/kokkoskernels.dir
             /batched/eti/generated_specializations_cpp/Gemm/Batched_Gemm_t_nt_
             blr_eti_DOUBLE_LAYOUTLEFT_EXECSPACE_CUDA_MEMSPACE_CUDASPACE.cpp.o.
             d -o CMakeFiles/kokkoskernels.dir/batched/eti/generated_specializa
             tions_cpp/Gemm/Batched_Gemm_t_nt_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPA
             CE_CUDA_MEMSPACE_CUDASPACE.cpp.o -c /tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build
             -quuihfl/packages/kokkos-kernels/batched/eti/generated_specializat
             ions_cpp/Gemm/Batched_Gemm_t_nt_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPAC
             E_CUDA_MEMSPACE_CUDASPACE.cpp
     5606    [ 48%] Building CXX object packages/kokkos-kernels/CMakeFiles/kokk
             oskernels.dir/batched/eti/generated_specializations_cpp/Gemm/Batch
             ed_Gemm_t_nt_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPACE_SERIAL_MEMSPACE_H
             OSTSPACE.cpp.o
     5607    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos-kernels 
             && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyyialf/bin/mp
             ic++ -DKOKKOS_DEPENDENCE -Dkokkoskernels_EXPORTS -I/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc5
             33y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/p
             ackages/kokkos-kernels/blas -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/package
             s/kokkos-kernels/blas -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/pac
             kages/kokkos-kernels/graph -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /kokkos-kernels/graph -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokk
             os-kernels/ode -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/k
             okkos-kernels -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos-kerne
             ls/common/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos-kerne
             ls/common/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos-kern
             els/common/unit_test -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokko
             s-kernels/batched -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             5.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/package
             s/kokkos-kernels/batched/eti -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packag
             es/kokkos-kernels/batched/dense/src -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src
             /packages/kokkos-kernels/batched/dense/impl -I/tmp/hansen/spack-st
             age/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/s
             pack-src/packages/kokkos-kernels/batched/dense/unit_test -I/tmp/ha
             nsen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pu
             tewu4jc533y/spack-src/packages/kokkos-kernels/batched/sparse/src -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfk
             zj57a2putewu4jc533y/spack-src/packages/kokkos-kernels/batched/spar
             se/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quui
             hfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos-kernels/bat
             ched/sparse/unit_test -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokk
             os-kernels/blas/src -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos
             -kernels/blas/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos-
             kernels/blas/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages
             /kokkos-kernels/blas/eti -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/k
             okkos-kernels/blas/tpls -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/ko
             kkos-kernels/graph/src -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kok
             kos-kernels/graph/impl -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kok
             kos-kernels/graph/eti -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/pac
             kages/kokkos-kernels/graph/eti -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pack
             ages/kokkos-kernels/sparse/src -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pack
             ages/kokkos-kernels/sparse/impl -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pac
             kages/kokkos-kernels/sparse/eti -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-q
             uuihfl/packages/kokkos-kernels/sparse/eti -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spa
             ck-src/packages/kokkos-kernels/sparse/tpls -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/kokkos-kernels/ode/src -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack
             -src/packages/kokkos-kernels/ode/impl -I/tmp/hansen/spack-stage/sp
             ack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-s
             rc/packages/kokkos-kernels/ode/unit_test -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spac
             k-build-quuihfl/packages/kokkos/core/src -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spac
             k-src/packages/kokkos/core/src -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-qu
             uihfl/packages/kokkos -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokk
             os/core/src/../../tpls/desul/include -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-bu
             ild-quuihfl/packages/kokkos/containers/src -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/kokkos/containers/src -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/kokkos/algorithms/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/kokkos/algorithms/src -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spac
             k-build-quuihfl/packages/kokkos/simd/src -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spac
             k-src/packages/kokkos/simd/src -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-2cq
             mjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-
             0.3.28-345nmtjupmynerkjgx4dr2i22dosrrff/include -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0
             /netlib-lapack-3.11.0-xjo4ugt5off7whtjbngob36cel2srver/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/metis-5.1.0-dyirtovmw3hy5ywvl7g5724tsbqrxjch/inclu
             de -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 
             -fPIC -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT packages/kokkos-ke
             rnels/CMakeFiles/kokkoskernels.dir/batched/eti/generated_specializ
             ations_cpp/Gemm/Batched_Gemm_t_nt_blr_eti_DOUBLE_LAYOUTLEFT_EXECSP
             ACE_SERIAL_MEMSPACE_HOSTSPACE.cpp.o -MF CMakeFiles/kokkoskernels.d
             ir/batched/eti/generated_specializations_cpp/Gemm/Batched_Gemm_t_n
             t_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPACE_SERIAL_MEMSPACE_HOSTSPACE.cp
             p.o.d -o CMakeFiles/kokkoskernels.dir/batched/eti/generated_specia
             lizations_cpp/Gemm/Batched_Gemm_t_nt_blr_eti_DOUBLE_LAYOUTLEFT_EXE
             CSPACE_SERIAL_MEMSPACE_HOSTSPACE.cpp.o -c /tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack
             -build-quuihfl/packages/kokkos-kernels/batched/eti/generated_speci
             alizations_cpp/Gemm/Batched_Gemm_t_nt_blr_eti_DOUBLE_LAYOUTLEFT_EX
             ECSPACE_SERIAL_MEMSPACE_HOSTSPACE.cpp
     5608    [ 48%] Building CXX object packages/teuchos/core/src/CMakeFiles/te
             uchoscore.dir/Teuchos_GlobalMPISession.cpp.o
     5609    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/teuchos/core/sr
             c && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyyialf/bin/
             mpic++ -DKOKKOS_DEPENDENCE -DTEUCHOSCORE_LIB_EXPORTS_MODE -Dteucho
             score_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-build-quuihfl/packages/teuchos/core/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/teuchos/core/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-build-quuihfl/packages/kokkos/core/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/kokkos/core/src -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-bu
             ild-quuihfl/packages/kokkos -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/package
             s/kokkos/core/src/../../tpls/desul/include -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-build-quuihfl/packages/kokkos/containers/src -I/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc5
             33y/spack-src/packages/kokkos/containers/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-build-quuihfl/packages/kokkos/algorithms/src -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-src/packages/kokkos/algorithms/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-build-quuihfl/packages/kokkos/simd/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/kokkos/simd/src -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11
             .1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boo
             st-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/include -march=skylake-
             avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captur
             es-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -march=skyla
             ke-avx512 -mtune=skylake-avx512 -extended-lambda -Wext-lambda-capt
             ures-this -arch=sm_86 -MD -MT packages/teuchos/core/src/CMakeFiles
             /teuchoscore.dir/Teuchos_GlobalMPISession.cpp.o -MF CMakeFiles/teu
             choscore.dir/Teuchos_GlobalMPISession.cpp.o.d -o CMakeFiles/teucho
             score.dir/Teuchos_GlobalMPISession.cpp.o -c /tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spa
             ck-src/packages/teuchos/core/src/Teuchos_GlobalMPISession.cpp
  >> 5610    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(42): erro
             r: identifier "__builtin_ia32_ldtilecfg" is undefined
     5611    
  >> 5612    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(49): erro
             r: identifier "__builtin_ia32_sttilecfg" is undefined
     5613    
     5614    2 errors detected in the compilation of "/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/kokkos-kernels/batched/eti/generated_specia
             lizations_cpp/Gemm/Batched_Gemm_nt_nt_blr_eti_DOUBLE_LAYOUTLEFT_EX
             ECSPACE_SERIAL_MEMSPACE_HOSTSPACE.cpp".
  >> 5615    make[2]: *** [packages/kokkos-kernels/CMakeFiles/kokkoskernels.dir
             /build.make:107: packages/kokkos-kernels/CMakeFiles/kokkoskernels.
             dir/batched/eti/generated_specializations_cpp/Gemm/Batched_Gemm_nt
             _nt_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPACE_SERIAL_MEMSPACE_HOSTSPACE.
             cpp.o] Error 2
     5616    make[2]: *** Waiting for unfinished jobs....
     5617    [ 48%] Building CXX object packages/teuchos/core/src/CMakeFiles/te
             uchoscore.dir/Teuchos_HashUtils.cpp.o
     5618    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/teuchos/core/sr
             c && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyyialf/bin/
             mpic++ -DKOKKOS_DEPENDENCE -DTEUCHOSCORE_LIB_EXPORTS_MODE -Dteucho
             score_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-build-quuihfl/packages/teuchos/core/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/teuchos/core/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-build-quuihfl/packages/kokkos/core/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/kokkos/core/src -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-bu
             ild-quuihfl/packages/kokkos -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/package
             s/kokkos/core/src/../../tpls/desul/include -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-build-quuihfl/packages/kokkos/containers/src -I/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc5
             33y/spack-src/packages/kokkos/containers/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-build-quuihfl/packages/kokkos/algorithms/src -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-src/packages/kokkos/algorithms/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-build-quuihfl/packages/kokkos/simd/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/kokkos/simd/src -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11
             .1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boo
             st-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/include -march=skylake-
             avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captur
             es-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -march=skyla
             ke-avx512 -mtune=skylake-avx512 -extended-lambda -Wext-lambda-capt
             ures-this -arch=sm_86 -MD -MT packages/teuchos/core/src/CMakeFiles
             /teuchoscore.dir/Teuchos_HashUtils.cpp.o -MF CMakeFiles/teuchoscor
             e.dir/Teuchos_HashUtils.cpp.o.d -o CMakeFiles/teuchoscore.dir/Teuc
             hos_HashUtils.cpp.o -c /tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/teuch
             os/core/src/Teuchos_HashUtils.cpp
     5619    [ 48%] Building CXX object packages/seacas/libraries/ioss/src/CMak
             eFiles/Ioss.dir/Ioss_Blob.C.o
     5620    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librarie
             s/ioss/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyy
             ialf/bin/mpic++ -DIoss_EXPORTS -DKOKKOS_DEPENDENCE -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src/elements -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-buil
             d-quuihfl/packages/seacas/libraries/ioss/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/seacas/libraries/ioss/src/private_copy_fmt -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj5
             7a2putewu4jc533y/spack-src/packages/seacas/libraries/exodus/includ
             e -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledz
             pfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librari
             es/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/pamgen
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/pamgen/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/pamgen/mesh_spec_lt -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/pamgen/extra_functions -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/pamgen/rtcompiler -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/zoltan/src -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/p
             ackages/zoltan/src/include -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /zoltan/src/all -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src
             /coloring -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/graph
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/ha -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-src/packages/zoltan/src/hier -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/zoltan/src/hsfc -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/
             packages/zoltan/src/lb -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zol
             tan/src/matrix -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             order -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/par -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-src/packages/zoltan/src/params -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu
             4jc533y/spack-src/packages/zoltan/src/tpls -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/zoltan/src/phg -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pac
             kages/zoltan/src/rcb -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zolta
             n/src/reftree -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/s
             imple -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/timer -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj
             57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities/Communic
             ation -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities
             /DDirectory -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-
             quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Uti
             lities/Timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Ut
             ilities/shared -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             zz -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/core/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2
             putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/kokkos/core/src/../../tpls/desul/include -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfk
             zj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/containers
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/containers/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/algorith
             ms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algorithms/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/simd/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3
             ieeyhl3tuv/include -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece43
             6gkwsj5xijjbnarvk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dyirtovmw
             3hy5ywvl7g5724tsbqrxjch/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
             ms752yjj5frvfaxsenro2cf77jmz7r25/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1
             .3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/h
             wloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -fvis
             ibility=hidden -fvisibility-inlines-hidden -march=skylake-avx512 -
             mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this -
             arch=sm_86 -MD -MT packages/seacas/libraries/ioss/src/CMakeFiles/I
             oss.dir/Ioss_Blob.C.o -MF CMakeFiles/Ioss.dir/Ioss_Blob.C.o.d -o C
             MakeFiles/Ioss.dir/Ioss_Blob.C.o -c /tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/p
             ackages/seacas/libraries/ioss/src/Ioss_Blob.C
  >> 5621    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(42): erro
             r: identifier "__builtin_ia32_ldtilecfg" is undefined
     5622    
  >> 5623    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(49): erro
             r: identifier "__builtin_ia32_sttilecfg" is undefined
     5624    
     5625    [ 48%] Building CXX object packages/seacas/libraries/ioss/src/CMak
             eFiles/Ioss.dir/Ioss_ChainGenerator.C.o
     5626    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librarie
             s/ioss/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyy
             ialf/bin/mpic++ -DIoss_EXPORTS -DKOKKOS_DEPENDENCE -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src/elements -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-buil
             d-quuihfl/packages/seacas/libraries/ioss/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/seacas/libraries/ioss/src/private_copy_fmt -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj5
             7a2putewu4jc533y/spack-src/packages/seacas/libraries/exodus/includ
             e -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledz
             pfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librari
             es/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/pamgen
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/pamgen/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/pamgen/mesh_spec_lt -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/pamgen/extra_functions -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/pamgen/rtcompiler -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/zoltan/src -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/p
             ackages/zoltan/src/include -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /zoltan/src/all -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src
             /coloring -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/graph
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/ha -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-src/packages/zoltan/src/hier -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/zoltan/src/hsfc -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/
             packages/zoltan/src/lb -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zol
             tan/src/matrix -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             order -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/par -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-src/packages/zoltan/src/params -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu
             4jc533y/spack-src/packages/zoltan/src/tpls -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/zoltan/src/phg -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pac
             kages/zoltan/src/rcb -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zolta
             n/src/reftree -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/s
             imple -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/timer -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj
             57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities/Communic
             ation -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities
             /DDirectory -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-
             quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Uti
             lities/Timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Ut
             ilities/shared -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             zz -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/core/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2
             putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/kokkos/core/src/../../tpls/desul/include -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfk
             zj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/containers
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/containers/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/algorith
             ms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algorithms/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/simd/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3
             ieeyhl3tuv/include -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece43
             6gkwsj5xijjbnarvk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dyirtovmw
             3hy5ywvl7g5724tsbqrxjch/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
             ms752yjj5frvfaxsenro2cf77jmz7r25/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1
             .3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/h
             wloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -fvis
             ibility=hidden -fvisibility-inlines-hidden -march=skylake-avx512 -
             mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this -
             arch=sm_86 -MD -MT packages/seacas/libraries/ioss/src/CMakeFiles/I
             oss.dir/Ioss_ChainGenerator.C.o -MF CMakeFiles/Ioss.dir/Ioss_Chain
             Generator.C.o.d -o CMakeFiles/Ioss.dir/Ioss_ChainGenerator.C.o -c 
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkz
             j57a2putewu4jc533y/spack-src/packages/seacas/libraries/ioss/src/Io
             ss_ChainGenerator.C
     5627    2 errors detected in the compilation of "/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/kokkos-kernels/batched/eti/generated_specia
             lizations_cpp/Gemm/Batched_Gemm_nt_nt_blr_eti_DOUBLE_LAYOUTLEFT_EX
             ECSPACE_CUDA_MEMSPACE_CUDASPACE.cpp".
  >> 5628    make[2]: *** [packages/kokkos-kernels/CMakeFiles/kokkoskernels.dir
             /build.make:93: packages/kokkos-kernels/CMakeFiles/kokkoskernels.d
             ir/batched/eti/generated_specializations_cpp/Gemm/Batched_Gemm_nt_
             nt_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPACE_CUDA_MEMSPACE_CUDASPACE.cpp
             .o] Error 2
     5629    [ 48%] Building CXX object packages/seacas/libraries/ioss/src/CMak
             eFiles/Ioss.dir/Ioss_CommSet.C.o
     5630    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librarie
             s/ioss/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyy
             ialf/bin/mpic++ -DIoss_EXPORTS -DKOKKOS_DEPENDENCE -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src/elements -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-buil
             d-quuihfl/packages/seacas/libraries/ioss/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/seacas/libraries/ioss/src/private_copy_fmt -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj5
             7a2putewu4jc533y/spack-src/packages/seacas/libraries/exodus/includ
             e -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledz
             pfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librari
             es/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/pamgen
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/pamgen/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/pamgen/mesh_spec_lt -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/pamgen/extra_functions -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/pamgen/rtcompiler -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/zoltan/src -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/p
             ackages/zoltan/src/include -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /zoltan/src/all -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src
             /coloring -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/graph
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/ha -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-src/packages/zoltan/src/hier -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/zoltan/src/hsfc -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/
             packages/zoltan/src/lb -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zol
             tan/src/matrix -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             order -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/par -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-src/packages/zoltan/src/params -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu
             4jc533y/spack-src/packages/zoltan/src/tpls -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/zoltan/src/phg -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pac
             kages/zoltan/src/rcb -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zolta
             n/src/reftree -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/s
             imple -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/timer -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj
             57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities/Communic
             ation -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities
             /DDirectory -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-
             quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Uti
             lities/Timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Ut
             ilities/shared -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             zz -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/core/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2
             putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/kokkos/core/src/../../tpls/desul/include -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfk
             zj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/containers
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/containers/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/algorith
             ms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algorithms/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/simd/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3
             ieeyhl3tuv/include -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece43
             6gkwsj5xijjbnarvk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dyirtovmw
             3hy5ywvl7g5724tsbqrxjch/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
             ms752yjj5frvfaxsenro2cf77jmz7r25/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1
             .3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/h
             wloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -fvis
             ibility=hidden -fvisibility-inlines-hidden -march=skylake-avx512 -
             mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this -
             arch=sm_86 -MD -MT packages/seacas/libraries/ioss/src/CMakeFiles/I
             oss.dir/Ioss_CommSet.C.o -MF CMakeFiles/Ioss.dir/Ioss_CommSet.C.o.
             d -o CMakeFiles/Ioss.dir/Ioss_CommSet.C.o -c /tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/seacas/libraries/ioss/src/Ioss_CommSet.C
     5631    [ 48%] Building CXX object packages/stk/stk_util/stk_util/util/CMa
             keFiles/stk_util_util.dir/GraphCycleDetector.cpp.o
     5632    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/stk/stk_util/st
             k_util/util && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4ky
             yialf/bin/mpic++ -DKOKKOS_DEPENDENCE -Dstk_util_util_EXPORTS -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-bui
             ld-quuihfl/packages/stk -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/st
             k/stk_util -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokko
             s/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2p
             utewu4jc533y/spack-src/packages/kokkos/core/src/../../tpls/desul/i
             nclude -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/co
             ntainers/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/contai
             ners/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quu
             ihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/
             algorithms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algo
             rithms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokko
             s/simd/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/seacas/libraries/aprepro_
             lib -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfle
             dzpfkzj57a2putewu4jc533y/spack-src/packages/seacas/libraries/exodu
             s/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas
             /libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-2cqmjcybfjt4aj7p
             sn7d4s7jpzuj5dbc/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mtmghjs
             r7kxmxnop7tk3lz33hq2np5r6/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netc
             df-1.12.3-6w2orbfwwzpw6tzwrs7nz3ieeyhl3tuv/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -marc
             h=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext-lamb
             da-captures-this -arch=sm_86 -MD -MT packages/stk/stk_util/stk_uti
             l/util/CMakeFiles/stk_util_util.dir/GraphCycleDetector.cpp.o -MF C
             MakeFiles/stk_util_util.dir/GraphCycleDetector.cpp.o.d -o CMakeFil
             es/stk_util_util.dir/GraphCycleDetector.cpp.o -c /tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/stk/stk_util/stk_util/util/GraphCycleDetector
             .cpp
  >> 5633    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(42): erro
             r: identifier "__builtin_ia32_ldtilecfg" is undefined
     5634    
  >> 5635    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(49): erro
             r: identifier "__builtin_ia32_sttilecfg" is undefined
     5636    
     5637    2 errors detected in the compilation of "/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/kokkos-kernels/batched/eti/generated_specia
             lizations_cpp/Gemm/Batched_Gemm_nt_t_blr_eti_DOUBLE_LAYOUTLEFT_EXE
             CSPACE_SERIAL_MEMSPACE_HOSTSPACE.cpp".
  >> 5638    make[2]: *** [packages/kokkos-kernels/CMakeFiles/kokkoskernels.dir
             /build.make:135: packages/kokkos-kernels/CMakeFiles/kokkoskernels.
             dir/batched/eti/generated_specializations_cpp/Gemm/Batched_Gemm_nt
             _t_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPACE_SERIAL_MEMSPACE_HOSTSPACE.c
             pp.o] Error 2
     5639    [ 48%] Building CXX object packages/seacas/libraries/ioss/src/CMak
             eFiles/Ioss.dir/Ioss_Compare.C.o
     5640    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librarie
             s/ioss/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyy
             ialf/bin/mpic++ -DIoss_EXPORTS -DKOKKOS_DEPENDENCE -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src/elements -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-buil
             d-quuihfl/packages/seacas/libraries/ioss/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/seacas/libraries/ioss/src/private_copy_fmt -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj5
             7a2putewu4jc533y/spack-src/packages/seacas/libraries/exodus/includ
             e -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledz
             pfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librari
             es/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/pamgen
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/pamgen/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/pamgen/mesh_spec_lt -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/pamgen/extra_functions -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/pamgen/rtcompiler -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/zoltan/src -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/p
             ackages/zoltan/src/include -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /zoltan/src/all -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src
             /coloring -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/graph
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/ha -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-src/packages/zoltan/src/hier -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/zoltan/src/hsfc -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/
             packages/zoltan/src/lb -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zol
             tan/src/matrix -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             order -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/par -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-src/packages/zoltan/src/params -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu
             4jc533y/spack-src/packages/zoltan/src/tpls -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/zoltan/src/phg -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pac
             kages/zoltan/src/rcb -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zolta
             n/src/reftree -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/s
             imple -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/timer -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj
             57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities/Communic
             ation -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities
             /DDirectory -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-
             quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Uti
             lities/Timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Ut
             ilities/shared -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             zz -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/core/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2
             putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/kokkos/core/src/../../tpls/desul/include -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfk
             zj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/containers
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/containers/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/algorith
             ms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algorithms/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/simd/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3
             ieeyhl3tuv/include -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece43
             6gkwsj5xijjbnarvk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dyirtovmw
             3hy5ywvl7g5724tsbqrxjch/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
             ms752yjj5frvfaxsenro2cf77jmz7r25/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1
             .3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/h
             wloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -fvis
             ibility=hidden -fvisibility-inlines-hidden -march=skylake-avx512 -
             mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this -
             arch=sm_86 -MD -MT packages/seacas/libraries/ioss/src/CMakeFiles/I
             oss.dir/Ioss_Compare.C.o -MF CMakeFiles/Ioss.dir/Ioss_Compare.C.o.
             d -o CMakeFiles/Ioss.dir/Ioss_Compare.C.o -c /tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/seacas/libraries/ioss/src/Ioss_Compare.C
     5641    [ 48%] Building CXX object packages/seacas/libraries/ioss/src/CMak
             eFiles/Ioss.dir/Ioss_CompositeVariableType.C.o
     5642    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librarie
             s/ioss/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyy
             ialf/bin/mpic++ -DIoss_EXPORTS -DKOKKOS_DEPENDENCE -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src/elements -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-buil
             d-quuihfl/packages/seacas/libraries/ioss/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/seacas/libraries/ioss/src/private_copy_fmt -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj5
             7a2putewu4jc533y/spack-src/packages/seacas/libraries/exodus/includ
             e -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledz
             pfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librari
             es/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/pamgen
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/pamgen/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/pamgen/mesh_spec_lt -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/pamgen/extra_functions -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/pamgen/rtcompiler -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/zoltan/src -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/p
             ackages/zoltan/src/include -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /zoltan/src/all -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src
             /coloring -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/graph
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/ha -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-src/packages/zoltan/src/hier -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/zoltan/src/hsfc -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/
             packages/zoltan/src/lb -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zol
             tan/src/matrix -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             order -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/par -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-src/packages/zoltan/src/params -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu
             4jc533y/spack-src/packages/zoltan/src/tpls -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/zoltan/src/phg -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pac
             kages/zoltan/src/rcb -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zolta
             n/src/reftree -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/s
             imple -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/timer -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj
             57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities/Communic
             ation -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities
             /DDirectory -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-
             quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Uti
             lities/Timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Ut
             ilities/shared -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             zz -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/core/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2
             putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/kokkos/core/src/../../tpls/desul/include -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfk
             zj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/containers
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/containers/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/algorith
             ms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algorithms/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/simd/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3
             ieeyhl3tuv/include -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece43
             6gkwsj5xijjbnarvk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dyirtovmw
             3hy5ywvl7g5724tsbqrxjch/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
             ms752yjj5frvfaxsenro2cf77jmz7r25/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1
             .3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/h
             wloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -fvis
             ibility=hidden -fvisibility-inlines-hidden -march=skylake-avx512 -
             mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this -
             arch=sm_86 -MD -MT packages/seacas/libraries/ioss/src/CMakeFiles/I
             oss.dir/Ioss_CompositeVariableType.C.o -MF CMakeFiles/Ioss.dir/Ios
             s_CompositeVariableType.C.o.d -o CMakeFiles/Ioss.dir/Ioss_Composit
             eVariableType.C.o -c /tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/seacas/
             libraries/ioss/src/Ioss_CompositeVariableType.C
     5643    [ 48%] Building CXX object packages/seacas/libraries/ioss/src/CMak
             eFiles/Ioss.dir/Ioss_ConcreteVariableType.C.o
     5644    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librarie
             s/ioss/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyy
             ialf/bin/mpic++ -DIoss_EXPORTS -DKOKKOS_DEPENDENCE -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src/elements -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-buil
             d-quuihfl/packages/seacas/libraries/ioss/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/seacas/libraries/ioss/src/private_copy_fmt -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj5
             7a2putewu4jc533y/spack-src/packages/seacas/libraries/exodus/includ
             e -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledz
             pfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librari
             es/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/pamgen
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/pamgen/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/pamgen/mesh_spec_lt -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/pamgen/extra_functions -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/pamgen/rtcompiler -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/zoltan/src -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/p
             ackages/zoltan/src/include -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /zoltan/src/all -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src
             /coloring -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/graph
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/ha -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-src/packages/zoltan/src/hier -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/zoltan/src/hsfc -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/
             packages/zoltan/src/lb -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zol
             tan/src/matrix -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             order -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/par -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-src/packages/zoltan/src/params -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu
             4jc533y/spack-src/packages/zoltan/src/tpls -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/zoltan/src/phg -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pac
             kages/zoltan/src/rcb -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zolta
             n/src/reftree -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/s
             imple -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/timer -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj
             57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities/Communic
             ation -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities
             /DDirectory -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-
             quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Uti
             lities/Timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Ut
             ilities/shared -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             zz -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/core/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2
             putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/kokkos/core/src/../../tpls/desul/include -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfk
             zj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/containers
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/containers/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/algorith
             ms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algorithms/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/simd/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3
             ieeyhl3tuv/include -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece43
             6gkwsj5xijjbnarvk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dyirtovmw
             3hy5ywvl7g5724tsbqrxjch/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
             ms752yjj5frvfaxsenro2cf77jmz7r25/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1
             .3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/h
             wloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -fvis
             ibility=hidden -fvisibility-inlines-hidden -march=skylake-avx512 -
             mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this -
             arch=sm_86 -MD -MT packages/seacas/libraries/ioss/src/CMakeFiles/I
             oss.dir/Ioss_ConcreteVariableType.C.o -MF CMakeFiles/Ioss.dir/Ioss
             _ConcreteVariableType.C.o.d -o CMakeFiles/Ioss.dir/Ioss_ConcreteVa
             riableType.C.o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/seacas/lib
             raries/ioss/src/Ioss_ConcreteVariableType.C
  >> 5645    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(42): erro
             r: identifier "__builtin_ia32_ldtilecfg" is undefined
     5646    
  >> 5647    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(49): erro
             r: identifier "__builtin_ia32_sttilecfg" is undefined
     5648    
     5649    2 errors detected in the compilation of "/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/kokkos-kernels/batched/eti/generated_specia
             lizations_cpp/Gemm/Batched_Gemm_nt_t_blr_eti_DOUBLE_LAYOUTLEFT_EXE
             CSPACE_CUDA_MEMSPACE_CUDASPACE.cpp".
     5650    [ 48%] Building CXX object packages/shylu/shylu_node/tacho/src/CMa
             keFiles/tacho.dir/impl/Tacho_Lapack_External.cpp.o
     5651    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/shylu/shylu_nod
             e/tacho/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4ky
             yialf/bin/mpic++ -DKOKKOS_DEPENDENCE -Dtacho_EXPORTS -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu
             4jc533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuih
             fl/packages/shylu/shylu_node/tacho/src -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             src/packages/shylu/shylu_node/tacho/src -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack
             -src/packages/shylu/shylu_node/tacho/src/impl -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y
             /spack-build-quuihfl/packages/kokkos/core/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y
             /spack-src/packages/kokkos/core/src -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-bui
             ld-quuihfl/packages/kokkos -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /kokkos/core/src/../../tpls/desul/include -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spa
             ck-build-quuihfl/packages/kokkos/containers/src -I/tmp/hansen/spac
             k-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc53
             3y/spack-src/packages/kokkos/containers/src -I/tmp/hansen/spack-st
             age/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/s
             pack-build-quuihfl/packages/kokkos/algorithms/src -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/kokkos/algorithms/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y
             /spack-build-quuihfl/packages/kokkos/simd/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y
             /spack-src/packages/kokkos/simd/src -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.
             1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/meti
             s-5.1.0-dyirtovmw3hy5ywvl7g5724tsbqrxjch/include -isystem /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.
             0/netlib-lapack-3.11.0-xjo4ugt5off7whtjbngob36cel2srver/include -i
             system /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascad
             elake/gcc-11.4.0/openblas-0.3.28-345nmtjupmynerkjgx4dr2i22dosrrff/
             include -march=skylake-avx512 -mtune=skylake-avx512  -extended-lam
             bda -Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c
             ++17 -fPIC -march=skylake-avx512 -mtune=skylake-avx512 -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT packages/shyl
             u/shylu_node/tacho/src/CMakeFiles/tacho.dir/impl/Tacho_Lapack_Exte
             rnal.cpp.o -MF CMakeFiles/tacho.dir/impl/Tacho_Lapack_External.cpp
             .o.d -o CMakeFiles/tacho.dir/impl/Tacho_Lapack_External.cpp.o -c /
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj
             57a2putewu4jc533y/spack-src/packages/shylu/shylu_node/tacho/src/im
             pl/Tacho_Lapack_External.cpp
  >> 5652    make[2]: *** [packages/kokkos-kernels/CMakeFiles/kokkoskernels.dir
             /build.make:121: packages/kokkos-kernels/CMakeFiles/kokkoskernels.
             dir/batched/eti/generated_specializations_cpp/Gemm/Batched_Gemm_nt
             _t_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPACE_CUDA_MEMSPACE_CUDASPACE.cpp
             .o] Error 2
     5653    [ 48%] Building CXX object packages/teuchos/core/src/CMakeFiles/te
             uchoscore.dir/Teuchos_LabeledObject.cpp.o
     5654    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/teuchos/core/sr
             c && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyyialf/bin/
             mpic++ -DKOKKOS_DEPENDENCE -DTEUCHOSCORE_LIB_EXPORTS_MODE -Dteucho
             score_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-build-quuihfl/packages/teuchos/core/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/teuchos/core/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-build-quuihfl/packages/kokkos/core/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/kokkos/core/src -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-bu
             ild-quuihfl/packages/kokkos -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/package
             s/kokkos/core/src/../../tpls/desul/include -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-build-quuihfl/packages/kokkos/containers/src -I/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc5
             33y/spack-src/packages/kokkos/containers/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-build-quuihfl/packages/kokkos/algorithms/src -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-src/packages/kokkos/algorithms/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-build-quuihfl/packages/kokkos/simd/src -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/kokkos/simd/src -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11
             .1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boo
             st-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/include -march=skylake-
             avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captur
             es-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -march=skyla
             ke-avx512 -mtune=skylake-avx512 -extended-lambda -Wext-lambda-capt
             ures-this -arch=sm_86 -MD -MT packages/teuchos/core/src/CMakeFiles
             /teuchoscore.dir/Teuchos_LabeledObject.cpp.o -MF CMakeFiles/teucho
             score.dir/Teuchos_LabeledObject.cpp.o.d -o CMakeFiles/teuchoscore.
             dir/Teuchos_LabeledObject.cpp.o -c /tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pa
             ckages/teuchos/core/src/Teuchos_LabeledObject.cpp
     5655    [ 48%] Building CXX object packages/stk/stk_util/stk_util/util/CMa
             keFiles/stk_util_util.dir/Marshal.cpp.o
     5656    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/stk/stk_util/st
             k_util/util && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4ky
             yialf/bin/mpic++ -DKOKKOS_DEPENDENCE -Dstk_util_util_EXPORTS -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-bui
             ld-quuihfl/packages/stk -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/st
             k/stk_util -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokko
             s/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2p
             utewu4jc533y/spack-src/packages/kokkos/core/src/../../tpls/desul/i
             nclude -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/co
             ntainers/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/contai
             ners/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quu
             ihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/
             algorithms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algo
             rithms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokko
             s/simd/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/seacas/libraries/aprepro_
             lib -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfle
             dzpfkzj57a2putewu4jc533y/spack-src/packages/seacas/libraries/exodu
             s/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas
             /libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-2cqmjcybfjt4aj7p
             sn7d4s7jpzuj5dbc/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mtmghjs
             r7kxmxnop7tk3lz33hq2np5r6/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netc
             df-1.12.3-6w2orbfwwzpw6tzwrs7nz3ieeyhl3tuv/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -marc
             h=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext-lamb
             da-captures-this -arch=sm_86 -MD -MT packages/stk/stk_util/stk_uti
             l/util/CMakeFiles/stk_util_util.dir/Marshal.cpp.o -MF CMakeFiles/s
             tk_util_util.dir/Marshal.cpp.o.d -o CMakeFiles/stk_util_util.dir/M
             arshal.cpp.o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/stk/stk_util
             /stk_util/util/Marshal.cpp
  >> 5657    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(42): erro
             r: identifier "__builtin_ia32_ldtilecfg" is undefined
     5658    
  >> 5659    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(49): erro
             r: identifier "__builtin_ia32_sttilecfg" is undefined
     5660    
     5661    2 errors detected in the compilation of "/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/kokkos-kernels/batched/eti/generated_specia
             lizations_cpp/Gemm/Batched_Gemm_t_nt_blr_eti_DOUBLE_LAYOUTLEFT_EXE
             CSPACE_SERIAL_MEMSPACE_HOSTSPACE.cpp".
  >> 5662    make[2]: *** [packages/kokkos-kernels/CMakeFiles/kokkoskernels.dir
             /build.make:163: packages/kokkos-kernels/CMakeFiles/kokkoskernels.
             dir/batched/eti/generated_specializations_cpp/Gemm/Batched_Gemm_t_
             nt_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPACE_SERIAL_MEMSPACE_HOSTSPACE.c
             pp.o] Error 2
     5663    [ 48%] Building CXX object packages/stk/stk_util/stk_util/util/CMa
             keFiles/stk_util_util.dir/MemoryTracking.cpp.o
     5664    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/stk/stk_util/st
             k_util/util && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4ky
             yialf/bin/mpic++ -DKOKKOS_DEPENDENCE -Dstk_util_util_EXPORTS -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-bui
             ld-quuihfl/packages/stk -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/st
             k/stk_util -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokko
             s/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2p
             utewu4jc533y/spack-src/packages/kokkos/core/src/../../tpls/desul/i
             nclude -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/co
             ntainers/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/contai
             ners/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quu
             ihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/
             algorithms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algo
             rithms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokko
             s/simd/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-q
             uuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/seacas/libraries/aprepro_
             lib -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfle
             dzpfkzj57a2putewu4jc533y/spack-src/packages/seacas/libraries/exodu
             s/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas
             /libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-2cqmjcybfjt4aj7p
             sn7d4s7jpzuj5dbc/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mtmghjs
             r7kxmxnop7tk3lz33hq2np5r6/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netc
             df-1.12.3-6w2orbfwwzpw6tzwrs7nz3ieeyhl3tuv/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -marc
             h=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext-lamb
             da-captures-this -arch=sm_86 -MD -MT packages/stk/stk_util/stk_uti
             l/util/CMakeFiles/stk_util_util.dir/MemoryTracking.cpp.o -MF CMake
             Files/stk_util_util.dir/MemoryTracking.cpp.o.d -o CMakeFiles/stk_u
             til_util.dir/MemoryTracking.cpp.o -c /tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/
             packages/stk/stk_util/stk_util/util/MemoryTracking.cpp
  >> 5665    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(42): erro
             r: identifier "__builtin_ia32_ldtilecfg" is undefined
     5666    
  >> 5667    /usr/lib/gcc/x86_64-linux-gnu/11/include/amxtileintrin.h(49): erro
             r: identifier "__builtin_ia32_sttilecfg" is undefined
     5668    
     5669    2 errors detected in the compilation of "/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/kokkos-kernels/batched/eti/generated_specia
             lizations_cpp/Gemm/Batched_Gemm_t_nt_blr_eti_DOUBLE_LAYOUTLEFT_EXE
             CSPACE_CUDA_MEMSPACE_CUDASPACE.cpp".
  >> 5670    make[2]: *** [packages/kokkos-kernels/CMakeFiles/kokkoskernels.dir
             /build.make:149: packages/kokkos-kernels/CMakeFiles/kokkoskernels.
             dir/batched/eti/generated_specializations_cpp/Gemm/Batched_Gemm_t_
             nt_blr_eti_DOUBLE_LAYOUTLEFT_EXECSPACE_CUDA_MEMSPACE_CUDASPACE.cpp
             .o] Error 2
     5671    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl
             '
  >> 5672    make[1]: *** [CMakeFiles/Makefile2:5678: packages/kokkos-kernels/C
             MakeFiles/kokkoskernels.dir/all] Error 2
     5673    make[1]: *** Waiting for unfinished jobs....
     5674    [ 48%] Building CXX object packages/seacas/libraries/ioss/src/CMak
             eFiles/Ioss.dir/Ioss_ConstructedVariableType.C.o
     5675    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librarie
             s/ioss/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyy
             ialf/bin/mpic++ -DIoss_EXPORTS -DKOKKOS_DEPENDENCE -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src/elements -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-buil
             d-quuihfl/packages/seacas/libraries/ioss/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/seacas/libraries/ioss/src/private_copy_fmt -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj5
             7a2putewu4jc533y/spack-src/packages/seacas/libraries/exodus/includ
             e -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledz
             pfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librari
             es/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/pamgen
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/pamgen/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/pamgen/mesh_spec_lt -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/pamgen/extra_functions -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/pamgen/rtcompiler -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/zoltan/src -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/p
             ackages/zoltan/src/include -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /zoltan/src/all -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src
             /coloring -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/graph
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/ha -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-src/packages/zoltan/src/hier -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/zoltan/src/hsfc -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/
             packages/zoltan/src/lb -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zol
             tan/src/matrix -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             order -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/par -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-src/packages/zoltan/src/params -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu
             4jc533y/spack-src/packages/zoltan/src/tpls -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/zoltan/src/phg -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pac
             kages/zoltan/src/rcb -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zolta
             n/src/reftree -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/s
             imple -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/timer -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj
             57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities/Communic
             ation -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities
             /DDirectory -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-
             quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Uti
             lities/Timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Ut
             ilities/shared -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             zz -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/core/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2
             putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/kokkos/core/src/../../tpls/desul/include -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfk
             zj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/containers
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/containers/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/algorith
             ms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algorithms/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/simd/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3
             ieeyhl3tuv/include -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece43
             6gkwsj5xijjbnarvk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dyirtovmw
             3hy5ywvl7g5724tsbqrxjch/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
             ms752yjj5frvfaxsenro2cf77jmz7r25/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1
             .3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/h
             wloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -fvis
             ibility=hidden -fvisibility-inlines-hidden -march=skylake-avx512 -
             mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this -
             arch=sm_86 -MD -MT packages/seacas/libraries/ioss/src/CMakeFiles/I
             oss.dir/Ioss_ConstructedVariableType.C.o -MF CMakeFiles/Ioss.dir/I
             oss_ConstructedVariableType.C.o.d -o CMakeFiles/Ioss.dir/Ioss_Cons
             tructedVariableType.C.o -c /tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/s
             eacas/libraries/ioss/src/Ioss_ConstructedVariableType.C
     5676    [ 48%] Building CXX object packages/seacas/libraries/ioss/src/CMak
             eFiles/Ioss.dir/Ioss_CoordinateFrame.C.o
     5677    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librarie
             s/ioss/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyy
             ialf/bin/mpic++ -DIoss_EXPORTS -DKOKKOS_DEPENDENCE -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4j
             c533y/spack-build-quuihfl -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/
             seacas/libraries/ioss/src/elements -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-buil
             d-quuihfl/packages/seacas/libraries/ioss/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/seacas/libraries/ioss/src/private_copy_fmt -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj5
             7a2putewu4jc533y/spack-src/packages/seacas/libraries/exodus/includ
             e -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledz
             pfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librari
             es/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/pamgen
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/pamgen/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2put
             ewu4jc533y/spack-src/packages/pamgen/mesh_spec_lt -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/pamgen/extra_functions -I/tmp/hansen/spack
             -stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533
             y/spack-src/packages/pamgen/rtcompiler -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-
             build-quuihfl/packages/zoltan/src -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/p
             ackages/zoltan/src/include -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages
             /zoltan/src/all -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src
             /coloring -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-qu
             uihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/graph
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/ha -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2pute
             wu4jc533y/spack-src/packages/zoltan/src/hier -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/
             spack-src/packages/zoltan/src/hsfc -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/
             packages/zoltan/src/lb -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zol
             tan/src/matrix -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             order -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/par -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-src/packages/zoltan/src/params -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu
             4jc533y/spack-src/packages/zoltan/src/tpls -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/sp
             ack-src/packages/zoltan/src/phg -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/pac
             kages/zoltan/src/rcb -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zolta
             n/src/reftree -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/s
             imple -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/timer -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj
             57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities/Communic
             ation -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihf
             ledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Utilities
             /DDirectory -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-
             quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Uti
             lities/Timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/Ut
             ilities/shared -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-quuihfledzpfkzj57a2putewu4jc533y/spack-src/packages/zoltan/src/
             zz -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/core/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/core/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2
             putewu4jc533y/spack-build-quuihfl/packages/kokkos -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc
             533y/spack-src/packages/kokkos/core/src/../../tpls/desul/include -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfk
             zj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/containers
             /src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfl
             edzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/containers/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/algorith
             ms/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuih
             fledzpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/algorithms/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-build-quuihfl/packages/kokkos/simd/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfled
             zpfkzj57a2putewu4jc533y/spack-src/packages/kokkos/simd/src -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3
             ieeyhl3tuv/include -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece43
             6gkwsj5xijjbnarvk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dyirtovmw
             3hy5ywvl7g5724tsbqrxjch/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
             ms752yjj5frvfaxsenro2cf77jmz7r25/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1
             .3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/h
             wloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f/include -march=s
             kylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda
             -captures-this -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -fPIC -fvis
             ibility=hidden -fvisibility-inlines-hidden -march=skylake-avx512 -
             mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this -
             arch=sm_86 -MD -MT packages/seacas/libraries/ioss/src/CMakeFiles/I
             oss.dir/Ioss_CoordinateFrame.C.o -MF CMakeFiles/Ioss.dir/Ioss_Coor
             dinateFrame.C.o.d -o CMakeFiles/Ioss.dir/Ioss_CoordinateFrame.C.o 
             -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-src/packages/seacas/libraries/ioss/src
             /Ioss_CoordinateFrame.C
     5678    [ 48%] Building CXX object packages/seacas/libraries/ioss/src/CMak
             eFiles/Ioss.dir/Ioss_CopyDatabase.C.o

     ...

     6046    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librarie
             s/ioss/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/cmake-3.30.2-d2ixjjtm5pdguyycqmbpvagjza7ey
             t2e/bin/cmake -E cmake_link_script CMakeFiles/Ioss.dir/link.txt --
             verbose=1
     6047    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.5-vnk5nwzl5mv4q4ggtud3jahh4kyyialf/bin/mpic+
             + -fPIC  -march=skylake-avx512 -mtune=skylake-avx512  -extended-la
             mbda -Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -DKOK
             KOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 -arch=s
             m_86 -shared -Wl,-soname,libIoss.so.15 -o libIoss.so.15.0 CMakeFil
             es/Ioss.dir/Ioss_Assembly.C.o CMakeFiles/Ioss.dir/Ioss_Blob.C.o CM
             akeFiles/Ioss.dir/Ioss_ChainGenerator.C.o CMakeFiles/Ioss.dir/Ioss
             _CommSet.C.o CMakeFiles/Ioss.dir/Ioss_Compare.C.o CMakeFiles/Ioss.
             dir/Ioss_CompositeVariableType.C.o CMakeFiles/Ioss.dir/Ioss_Concre
             teVariableType.C.o CMakeFiles/Ioss.dir/Ioss_ConstructedVariableTyp
             e.C.o CMakeFiles/Ioss.dir/Ioss_CoordinateFrame.C.o CMakeFiles/Ioss
             .dir/Ioss_CopyDatabase.C.o CMakeFiles/Ioss.dir/Ioss_DatabaseIO.C.o
              CMakeFiles/Ioss.dir/Ioss_Decomposition.C.o CMakeFiles/Ioss.dir/Io
             ss_EdgeBlock.C.o CMakeFiles/Ioss.dir/Ioss_EdgeSet.C.o CMakeFiles/I
             oss.dir/Ioss_ElementBlock.C.o CMakeFiles/Ioss.dir/Ioss_ElementPerm
             utation.C.o CMakeFiles/Ioss.dir/Ioss_ElementSet.C.o CMakeFiles/Ios
             s.dir/Ioss_ElementTopology.C.o CMakeFiles/Ioss.dir/Ioss_EntityBloc
             k.C.o CMakeFiles/Ioss.dir/Ioss_EntitySet.C.o CMakeFiles/Ioss.dir/I
             oss_FaceBlock.C.o CMakeFiles/Ioss.dir/Ioss_FaceGenerator.C.o CMake
             Files/Ioss.dir/Ioss_FaceSet.C.o CMakeFiles/Ioss.dir/Ioss_Field.C.o
              CMakeFiles/Ioss.dir/Ioss_FieldManager.C.o CMakeFiles/Ioss.dir/Ios
             s_FileInfo.C.o CMakeFiles/Ioss.dir/Ioss_GetLongOpt.C.o CMakeFiles/
             Ioss.dir/Ioss_Getline.C.o CMakeFiles/Ioss.dir/Ioss_Glob.C.o CMakeF
             iles/Ioss.dir/Ioss_GroupingEntity.C.o CMakeFiles/Ioss.dir/Ioss_IOF
             actory.C.o CMakeFiles/Ioss.dir/Ioss_Initializer.C.o CMakeFiles/Ios
             s.dir/Ioss_Map.C.o CMakeFiles/Ioss.dir/Ioss_MemoryUtils.C.o CMakeF
             iles/Ioss.dir/Ioss_NodeBlock.C.o CMakeFiles/Ioss.dir/Ioss_NodeSet.
             C.o CMakeFiles/Ioss.dir/Ioss_NullEntity.C.o CMakeFiles/Ioss.dir/Io
             ss_ParallelUtils.C.o CMakeFiles/Ioss.dir/Ioss_Property.C.o CMakeFi
             les/Ioss.dir/Ioss_PropertyManager.C.o CMakeFiles/Ioss.dir/Ioss_Reg
             ion.C.o CMakeFiles/Ioss.dir/Ioss_SerializeIO.C.o CMakeFiles/Ioss.d
             ir/Ioss_SideBlock.C.o CMakeFiles/Ioss.dir/Ioss_SideSet.C.o CMakeFi
             les/Ioss.dir/Ioss_SmartAssert.C.o CMakeFiles/Ioss.dir/Ioss_Structu
             redBlock.C.o CMakeFiles/Ioss.dir/Ioss_Tracer.C.o CMakeFiles/Ioss.d
             ir/Ioss_Transform.C.o CMakeFiles/Ioss.dir/Ioss_Utils.C.o CMakeFile
             s/Ioss.dir/Ioss_VariableType.C.o CMakeFiles/Ioss.dir/Ioss_ZoneConn
             ectivity.C.o CMakeFiles/Ioss.dir/tokenize.C.o CMakeFiles/Ioss.dir/
             elements/Ioss_Beam2.C.o CMakeFiles/Ioss.dir/elements/Ioss_Beam3.C.
             o CMakeFiles/Ioss.dir/elements/Ioss_Beam4.C.o CMakeFiles/Ioss.dir/
             elements/Ioss_Edge2.C.o CMakeFiles/Ioss.dir/elements/Ioss_Edge2D2.
             C.o CMakeFiles/Ioss.dir/elements/Ioss_Edge2D3.C.o CMakeFiles/Ioss.
             dir/elements/Ioss_Edge3.C.o CMakeFiles/Ioss.dir/elements/Ioss_Edge
             4.C.o CMakeFiles/Ioss.dir/elements/Ioss_Hex16.C.o CMakeFiles/Ioss.
             dir/elements/Ioss_Hex20.C.o CMakeFiles/Ioss.dir/elements/Ioss_Hex2
             7.C.o CMakeFiles/Ioss.dir/elements/Ioss_Hex32.C.o CMakeFiles/Ioss.
             dir/elements/Ioss_Hex64.C.o CMakeFiles/Ioss.dir/elements/Ioss_Hex8
             .C.o CMakeFiles/Ioss.dir/elements/Ioss_Hex9.C.o CMakeFiles/Ioss.di
             r/elements/Ioss_Node.C.o CMakeFiles/Ioss.dir/elements/Ioss_Pyramid
             13.C.o CMakeFiles/Ioss.dir/elements/Ioss_Pyramid14.C.o CMakeFiles/
             Ioss.dir/elements/Ioss_Pyramid18.C.o CMakeFiles/Ioss.dir/elements/
             Ioss_Pyramid19.C.o CMakeFiles/Ioss.dir/elements/Ioss_Pyramid5.C.o 
             CMakeFiles/Ioss.dir/elements/Ioss_Quad12.C.o CMakeFiles/Ioss.dir/e
             lements/Ioss_Quad16.C.o CMakeFiles/Ioss.dir/elements/Ioss_Quad4.C.
             o CMakeFiles/Ioss.dir/elements/Ioss_Quad6.C.o CMakeFiles/Ioss.dir/
             elements/Ioss_Quad8.C.o CMakeFiles/Ioss.dir/elements/Ioss_Quad9.C.
             o CMakeFiles/Ioss.dir/elements/Ioss_Shell4.C.o CMakeFiles/Ioss.dir
             /elements/Ioss_Shell8.C.o CMakeFiles/Ioss.dir/elements/Ioss_Shell9
             .C.o CMakeFiles/Ioss.dir/elements/Ioss_ShellLine2D2.C.o CMakeFiles
             /Ioss.dir/elements/Ioss_ShellLine2D3.C.o CMakeFiles/Ioss.dir/eleme
             nts/Ioss_Sphere.C.o CMakeFiles/Ioss.dir/elements/Ioss_Spring2.C.o 
             CMakeFiles/Ioss.dir/elements/Ioss_Spring3.C.o CMakeFiles/Ioss.dir/
             elements/Ioss_Super.C.o CMakeFiles/Ioss.dir/elements/Ioss_Tet10.C.
             o CMakeFiles/Ioss.dir/elements/Ioss_Tet11.C.o CMakeFiles/Ioss.dir/
             elements/Ioss_Tet14.C.o CMakeFiles/Ioss.dir/elements/Ioss_Tet15.C.
             o CMakeFiles/Ioss.dir/elements/Ioss_Tet16.C.o CMakeFiles/Ioss.dir/
             elements/Ioss_Tet4.C.o CMakeFiles/Ioss.dir/elements/Ioss_Tet40.C.o
              CMakeFiles/Ioss.dir/elements/Ioss_Tet7.C.o CMakeFiles/Ioss.dir/el
             ements/Ioss_Tet8.C.o CMakeFiles/Ioss.dir/elements/Ioss_Tri13.C.o C
             MakeFiles/Ioss.dir/elements/Ioss_Tri3.C.o CMakeFiles/Ioss.dir/elem
             ents/Ioss_Tri4.C.o CMakeFiles/Ioss.dir/elements/Ioss_Tri4a.C.o CMa
             keFiles/Ioss.dir/elements/Ioss_Tri6.C.o CMakeFiles/Ioss.dir/elemen
             ts/Ioss_Tri7.C.o CMakeFiles/Ioss.dir/elements/Ioss_Tri9.C.o CMakeF
             iles/Ioss.dir/elements/Ioss_TriShell3.C.o CMakeFiles/Ioss.dir/elem
             ents/Ioss_TriShell4.C.o CMakeFiles/Ioss.dir/elements/Ioss_TriShell
             6.C.o CMakeFiles/Ioss.dir/elements/Ioss_TriShell7.C.o CMakeFiles/I
             oss.dir/elements/Ioss_Unknown.C.o CMakeFiles/Ioss.dir/elements/Ios
             s_Wedge12.C.o CMakeFiles/Ioss.dir/elements/Ioss_Wedge15.C.o CMakeF
             iles/Ioss.dir/elements/Ioss_Wedge16.C.o CMakeFiles/Ioss.dir/elemen
             ts/Ioss_Wedge18.C.o CMakeFiles/Ioss.dir/elements/Ioss_Wedge20.C.o 
             CMakeFiles/Ioss.dir/elements/Ioss_Wedge21.C.o CMakeFiles/Ioss.dir/
             elements/Ioss_Wedge24.C.o CMakeFiles/Ioss.dir/elements/Ioss_Wedge5
             2.C.o CMakeFiles/Ioss.dir/elements/Ioss_Wedge6.C.o  -Wl,-rpath,/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57
             a2putewu4jc533y/spack-build-quuihfl/packages/seacas/libraries/exod
             us:/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6/lib:/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz3ieeyhl3tuv/l
             ib:/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/pamgen/src:/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/lib:/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putew
             u4jc533y/spack-build-quuihfl/packages/zoltan/src:/projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmeti
             s-4.0.3-ms752yjj5frvfaxsenro2cf77jmz7r25/lib:/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0
             -dyirtovmw3hy5ywvl7g5724tsbqrxjch/lib:/projects/NT_Morph/spack/opt
             /spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1-ljuhpnl
             fkxms6wyb4a5pdqzifg4vmt4f/lib:/tmp/hansen/spack-stage/spack-stage-
             trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuih
             fl/packages/kokkos/simd/src:/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl
             /packages/kokkos/algorithms/src:/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quu
             ihfl/packages/kokkos/containers/src:/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build
             -quuihfl/packages/kokkos/core/src:/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-2cqmjcybf
             jt4aj7psn7d4s7jpzuj5dbc/lib:/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jxsturobsekm44g5e
             2c2lf65qfvkcs3f/lib:::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::: ../../exodus/libexodus.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-11.4.0/netcdf-c-4.9.2-mtmghjsr7kxmxnop7tk3lz33hq2np5r6/lib/l
             ibnetcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-6w2orbfwwzpw6tzwrs7nz
             3ieeyhl3tuv/lib/libpnetcdf.so ../../../../pamgen/src/libpamgen_ext
             ras.so.15.0 ../../../../pamgen/src/libpamgen.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boo
             st-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/lib/libboost_stacktrace
             _from_exception-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece436gkwsj
             5xijjbnarvk/lib/libboost_stacktrace_from_exception.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bo
             ost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/lib/libboost_filesyste
             m-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/li
             b/libboost_filesystem.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece436gk
             wsj5xijjbnarvk/lib/libboost_graph-mt.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23e
             xgqpgqqece436gkwsj5xijjbnarvk/lib/libboost_graph.so /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boos
             t-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/lib/libboost_program_opt
             ions.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/li
             b/libboost_program_options-mt.so /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqq
             ece436gkwsj5xijjbnarvk/lib/libboost_regex.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.
             0-23exgqpgqqece436gkwsj5xijjbnarvk/lib/libboost_regex-mt.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/lib/libboost_wse
             rialization.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbn
             arvk/lib/libboost_serialization.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpg
             qqece436gkwsj5xijjbnarvk/lib/libboost_serialization-mt.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.
             0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/lib/libboost_wseri
             alization-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjb
             narvk/lib/libboost_stacktrace_basic.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23ex
             gqpgqqece436gkwsj5xijjbnarvk/lib/libboost_stacktrace_addr2line-mt.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-11.4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/lib/lib
             boost_stacktrace_basic-mt.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece4
             36gkwsj5xijjbnarvk/lib/libboost_stacktrace_noop.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost
             -1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/lib/libboost_stacktrace_n
             oop-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/
             lib/libboost_stacktrace_backtrace-mt.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23e
             xgqpgqqece436gkwsj5xijjbnarvk/lib/libboost_stacktrace_addr2line.so
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/
             gcc-11.4.0/boost-1.86.0-23exgqpgqqece436gkwsj5xijjbnarvk/lib/libbo
             ost_stacktrace_backtrace.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-23exgqpgqqece43
             6gkwsj5xijjbnarvk/lib/libboost_system-mt.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0
             -23exgqpgqqece436gkwsj5xijjbnarvk/lib/libboost_system.so ../../../
             ../zoltan/src/libzoltan.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-ms752yjj5
             frvfaxsenro2cf77jmz7r25/lib/libparmetis.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-d
             yirtovmw3hy5ywvl7g5724tsbqrxjch/lib/libmetis.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.
             1.0-dyirtovmw3hy5ywvl7g5724tsbqrxjch/lib/libmetis.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zli
             b-1.3.1-ljuhpnlfkxms6wyb4a5pdqzifg4vmt4f/lib/libz.so -lm ../../../
             ../kokkos/simd/src/libkokkossimd.so.15.0 ../../../../kokkos/algori
             thms/src/libkokkosalgorithms.so.15.0 ../../../../kokkos/containers
             /src/libkokkoscontainers.so.15.0 ../../../../kokkos/core/src/libko
             kkoscore.so.15.0 /usr/lib/x86_64-linux-gnu/libdl.a /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-
             11.8.0-h3xw6koeibdn5xrxdqsmfcdaeyrc366d/lib64/libcufft.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.
             0/cuda-11.8.0-h3xw6koeibdn5xrxdqsmfcdaeyrc366d/lib64/libcublas.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/cuda-11.8.0-h3xw6koeibdn5xrxdqsmfcdaeyrc366d/lib64/libcu
             blasLt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-11.4.0/cuda-11.8.0-h3xw6koeibdn5xrxdqsmfcdaeyrc366d/l
             ib64/libculibos.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             4.04-cascadelake/gcc-11.4.0/cuda-11.8.0-h3xw6koeibdn5xrxdqsmfcdaey
             rc366d/lib64/libcudart.so -ldl /usr/lib/x86_64-linux-gnu/librt.a /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/hwloc-2.11.1-2cqmjcybfjt4aj7psn7d4s7jpzuj5dbc/lib/libhwlo
             c.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/cgns-4.4.0-jxsturobsekm44g5e2c2lf65qfvkcs3f/lib/lib
             cgns.so
     6048    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzp
             fkzj57a2putewu4jc533y/spack-build-quuihfl/packages/seacas/librarie
             s/ioss/src && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/cmake-3.30.2-d2ixjjtm5pdguyycqmbpvagjza7ey
             t2e/bin/cmake -E cmake_symlink_library libIoss.so.15.0 libIoss.so.
             15 libIoss.so
     6049    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl
             '
     6050    [ 51%] Built target Ioss
     6051    make[1]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-quuihfl
             '
  >> 6052    make: *** [Makefile:169: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y/spack-build-out.txt

==> Warning: Skipping build of platoengine-develop-qha27bhdzkzhnzidfxyofi677giht3bv since trilinos-15.0.0-quuihfledzpfkzj57a2putewu4jc533y failed
==> Warning: Skipping build of morphormtests-main-gr5zbjd4znxztmcdlsrvyttcxsh2sht6 since platoengine-develop-qha27bhdzkzhnzidfxyofi677giht3bv failed
==> Warning: Skipping build of platoanalyze-develop-7k5nl2di3anbu6egtolobrnxvzkdqbu7 since platoengine-develop-qha27bhdzkzhnzidfxyofi677giht3bv failed
==> Installing py-packaging-23.1-rzjfx2mx7lczuhvgknz23qpk3trik3z7 [87/94]
==> No binary for py-packaging-23.1-rzjfx2mx7lczuhvgknz23qpk3trik3z7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-rzjfx2mx7lczuhvgknz23qpk3trik3z7
  Stage: 0.01s.  Install: 0.57s.  Post-install: 0.03s.  Total: 0.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-packaging-23.1-rzjfx2mx7lczuhvgknz23qpk3trik3z7
==> Installing py-pyproject-metadata-0.7.1-mpnams5xupkjqfsy2xcrakt4ren7w2ou [88/94]
==> No binary for py-pyproject-metadata-0.7.1-mpnams5xupkjqfsy2xcrakt4ren7w2ou found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-mpnams5xupkjqfsy2xcrakt4ren7w2ou
  Stage: 0.01s.  Install: 0.68s.  Post-install: 0.02s.  Total: 0.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-mpnams5xupkjqfsy2xcrakt4ren7w2ou
==> Installing py-meson-python-0.16.0-2ikx552s5apfg3rnfv735sr5vsqefirm [89/94]
==> No binary for py-meson-python-0.16.0-2ikx552s5apfg3rnfv735sr5vsqefirm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-2ikx552s5apfg3rnfv735sr5vsqefirm
  Stage: 0.02s.  Install: 1.24s.  Post-install: 0.03s.  Total: 1.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-2ikx552s5apfg3rnfv735sr5vsqefirm
==> Installing py-numpy-2.1.1-pdro2vy4rw3d75cepdlgxqxvqv3e3bej [90/94]
==> No binary for py-numpy-2.1.1-pdro2vy4rw3d75cepdlgxqxvqv3e3bej found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d0/d0cf7d55b1051387807405b3898efafa862997b4cba8aa5dbe657be794afeafd.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.1.1-pdro2vy4rw3d75cepdlgxqxvqv3e3bej
  Stage: 0.43s.  Install: 50.94s.  Post-install: 0.28s.  Total: 51.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-numpy-2.1.1-pdro2vy4rw3d75cepdlgxqxvqv3e3bej
==> Installing nlopt-2.7.1-qd62a27fksvcr7q7formypo57h4wtgme [91/94]
==> No binary for nlopt-2.7.1-qd62a27fksvcr7q7formypo57h4wtgme found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/db/db88232fa5cef0ff6e39943fc63ab6074208831dc0031cf1545f6ecd31ae2a1a.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-qd62a27fksvcr7q7formypo57h4wtgme
  Stage: 0.06s.  Cmake: 3.38s.  Build: 5.28s.  Install: 0.14s.  Post-install: 0.05s.  Total: 9.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-qd62a27fksvcr7q7formypo57h4wtgme
==> Error: morphormtests-main-gr5zbjd4znxztmcdlsrvyttcxsh2sht6: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Failed to change working directory to "/projects/NT_Morph/engine/build" : No such file or directory

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
