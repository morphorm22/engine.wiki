Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  59% (110/184)Updating files:  60% (111/184)Updating files:  61% (113/184)Updating files:  62% (115/184)Updating files:  63% (116/184)Updating files:  64% (118/184)Updating files:  65% (120/184)Updating files:  66% (122/184)Updating files:  67% (124/184)Updating files:  68% (126/184)Updating files:  69% (127/184)Updating files:  70% (129/184)Updating files:  71% (131/184)Updating files:  72% (133/184)Updating files:  73% (135/184)Updating files:  74% (137/184)Updating files:  75% (138/184)Updating files:  76% (140/184)Updating files:  77% (142/184)Updating files:  78% (144/184)Updating files:  79% (146/184)Updating files:  80% (148/184)Updating files:  81% (150/184)Updating files:  82% (151/184)Updating files:  83% (153/184)Updating files:  84% (155/184)Updating files:  85% (157/184)Updating files:  86% (159/184)Updating files:  87% (161/184)Updating files:  88% (162/184)Updating files:  89% (164/184)Updating files:  90% (166/184)Updating files:  91% (168/184)Updating files:  92% (170/184)Updating files:  93% (172/184)Updating files:  94% (173/184)Updating files:  95% (175/184)Updating files:  96% (177/184)Updating files:  97% (179/184)Updating files:  98% (181/184)Updating files:  99% (183/184)Updating files: 100% (184/184)Updating files: 100% (184/184), done.
Cloning into 'moris'...
==> Created environment in /projects/NT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/NT_Morph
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
 -   guhzzsh  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   y2emafd      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   mj2b3ya          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   mf5e2d7              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jergwif              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qvlf4as                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4wzkcyd          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   e57jn6t          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zn6kllm      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   vhqsjmv          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   zgp32eb              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   65iaifh                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hiruemc              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vt2hrqq                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ve6lk5x                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   olti27p              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   brdvfsj              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3fmz24d                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   tdi42mn                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   327bdwi                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   er24gpt                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   i4oaaz2              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   v777a3a              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   w6c2rrq              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   jljqmin              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pyrz6ff              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kidw4w2              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   t5oe4m3      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   u67r4rx      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ftcjwo2      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   pzqevvr          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   6b2npdf              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2gpssve                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   n6aayu5                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aj3vb3b              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aujxcy3              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   zdz4h2p                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3dhe7b4                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   i7ziw3s              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iehkouo              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2mu6oms                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   tbkzb3g              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   4jo434b              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qd7oo4g                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vued72y                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gmbee6u                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xal3jkn              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   jvfucpv                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   pg3kuak              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   64akrv6          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ril5wur      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   minlmyw      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   hxbgssz          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   6fpjdqu          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   k3agylv          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   qip37w2              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   6x4pa5a              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qlmtriw              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   sj74bd3              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   2ujmihm                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   d5yohsf                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   o7glt6b                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   fl4c3wv                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   xwc6kxg                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   lwq4og4              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   ghm76ga              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   z3bv7t3              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   z45rhry              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   xosxrj7      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   byeba4o          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   fottu4w          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   jp4dioo          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qk23iry              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gpef2pj          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   2honryz          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   yezha3b              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qx45iu                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   27ydvq3          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   qba44df              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   hsmco7y                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   xecy2s3              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   xfqnxaw                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   eayp7ef                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2ywcj35                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   v422bo5                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   q5yuyiy                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   dl7tp4i                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   hneax7o              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   m46yuwj              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi [1/89]
==> No binary for gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi
  Stage: 0.00s.  Install: 0.08s.  Post-install: 0.05s.  Total: 0.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi
==> Installing boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda [2/89]
==> No binary for boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
  Stage: 19.83s.  Install: 56.44s.  Post-install: 2.55s.  Total: 1m 18.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
==> Installing ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl [3/89]
==> No binary for ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl
  Stage: 0.29s.  Install: 0.00s.  Post-install: 0.02s.  Total: 0.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl
==> Installing gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4 [4/89]
==> No binary for gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4
  Stage: 0.45s.  Install: 17.78s.  Post-install: 0.03s.  Total: 18.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4
==> Installing re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7 [5/89]
==> No binary for re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7
  Stage: 0.66s.  Configure: 8.20s.  Build: 6.78s.  Install: 0.17s.  Post-install: 0.06s.  Total: 15.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7
==> Installing berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks [6/89]
==> No binary for berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks
  Stage: 1.40s.  Autoreconf: 0.00s.  Configure: 22.43s.  Build: 5.65s.  Install: 0.86s.  Post-install: 0.04s.  Total: 30.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks
==> Installing xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb [7/89]
==> No binary for xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb
  Stage: 7.43s.  Autoreconf: 0.00s.  Configure: 13.65s.  Build: 3.68s.  Install: 2.65s.  Post-install: 0.07s.  Total: 27.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb
==> Installing libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm [8/89]
==> No binary for libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 22.01s.  Build: 7.88s.  Install: 1.30s.  Post-install: 0.05s.  Total: 31.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm
==> Installing util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov [9/89]
==> No binary for util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.03s.  Total: 1.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov
==> Installing numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw [10/89]
==> No binary for numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 8.00s.  Build: 0.17s.  Install: 1.13s.  Post-install: 0.03s.  Total: 10.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw
==> Installing zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg [11/89]
==> No binary for zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg
  Stage: 0.42s.  Edit: 0.72s.  Build: 0.51s.  Install: 0.15s.  Post-install: 0.02s.  Total: 1.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg
==> Installing libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb [12/89]
==> No binary for libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb
  Stage: 1.81s.  Autoreconf: 0.00s.  Configure: 8.66s.  Build: 1.27s.  Install: 0.50s.  Post-install: 0.03s.  Total: 12.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb
==> Installing libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja [13/89]
==> No binary for libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 6.79s.  Build: 0.74s.  Install: 0.34s.  Post-install: 0.03s.  Total: 8.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja
==> Installing libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk [14/89]
==> No binary for libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 7.59s.  Build: 0.85s.  Install: 0.23s.  Post-install: 0.03s.  Total: 9.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk
==> Installing findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4 [15/89]
==> No binary for findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 1m 0.78s.  Build: 3.47s.  Install: 1.83s.  Post-install: 0.04s.  Total: 1m 6.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4
==> Installing zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer [16/89]
==> No binary for zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer
  Stage: 1.83s.  Autoreconf: 0.00s.  Configure: 4.76s.  Build: 1.00s.  Install: 0.13s.  Post-install: 0.02s.  Total: 7.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer
==> Installing lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm [17/89]
==> No binary for lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm
  Stage: 0.25s.  Edit: 0.00s.  Build: 1.46s.  Install: 0.14s.  Post-install: 0.03s.  Total: 1.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm
==> Installing pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm [18/89]
==> No binary for pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 7.05s.  Build: 12.63s.  Install: 0.98s.  Post-install: 0.06s.  Total: 21.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm
==> Installing zstd-1.5.5-xwc6kxgp2bmaghm3syq2yhw576flrjaq [19/89]
==> No binary for zstd-1.5.5-xwc6kxgp2bmaghm3syq2yhw576flrjaq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-xwc6kxgp2bmaghm3syq2yhw576flrjaq
  Stage: 0.35s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.29s.  Post-install: 0.03s.  Total: 13.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-xwc6kxgp2bmaghm3syq2yhw576flrjaq
==> Installing pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o [20/89]
==> No binary for pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 5.13s.  Build: 1.23s.  Install: 0.44s.  Post-install: 0.03s.  Total: 7.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o
==> Installing diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh [21/89]
==> No binary for diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh
  Stage: 2.37s.  Autoreconf: 0.00s.  Configure: 41.95s.  Build: 1.85s.  Install: 0.95s.  Post-install: 0.04s.  Total: 47.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh
==> Installing libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w [22/89]
==> No binary for libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w
  Stage: 1.10s.  Autoreconf: 0.00s.  Configure: 11.62s.  Build: 1.81s.  Install: 0.55s.  Post-install: 0.06s.  Total: 15.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w
==> Installing pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w [23/89]
==> No binary for pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w
  Stage: 1.50s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w
==> Installing nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y [24/89]
==> No binary for nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 15.60s.  Build: 3.03s.  Install: 0.59s.  Post-install: 0.03s.  Total: 19.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y
==> Installing util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko [25/89]
==> No binary for util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 27.83s.  Build: 0.93s.  Install: 0.70s.  Post-install: 0.05s.  Total: 30.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko
==> Installing libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm [26/89]
==> No binary for libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-tdi42mnzufawkatospwhunvuuazj2dkm/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm
  Stage: 1.57s.  Autoreconf: 0.00s.  Configure: 9.36s.  Build: 5.22s.  Install: 0.53s.  Post-install: 0.06s.  Total: 16.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm
==> Installing swig-4.1.1-yezha3b2u36abavecmps35iw5rylqt6i [27/89]
==> No binary for swig-4.1.1-yezha3b2u36abavecmps35iw5rylqt6i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-yezha3b2u36abavecmps35iw5rylqt6i
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 12.90s.  Build: 4.14s.  Install: 7.79s.  Post-install: 0.15s.  Total: 25.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-yezha3b2u36abavecmps35iw5rylqt6i
==> Installing ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey [28/89]
==> No binary for ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 39.49s.  Build: 14.60s.  Install: 6.67s.  Post-install: 0.45s.  Total: 1m 1.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey
==> Installing m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx [29/89]
==> No binary for m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 52.34s.  Build: 3.49s.  Install: 0.92s.  Post-install: 0.04s.  Total: 57.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx
==> Installing bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya [30/89]
==> No binary for bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya
  Stage: 0.40s.  Install: 1.93s.  Post-install: 0.02s.  Total: 2.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya
==> Installing expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek [31/89]
==> No binary for expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek
  Stage: 1.74s.  Autoreconf: 0.00s.  Configure: 9.34s.  Build: 4.64s.  Install: 0.54s.  Post-install: 0.03s.  Total: 16.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek
==> Installing libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb [32/89]
==> No binary for libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb
  Stage: 4.56s.  Autoreconf: 0.00s.  Configure: 9.92s.  Build: 2.19s.  Install: 0.41s.  Post-install: 0.05s.  Total: 17.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb
==> Installing readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp [33/89]
==> No binary for readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 10.06s.  Build: 1.20s.  Install: 0.20s.  Post-install: 0.03s.  Total: 12.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp
==> Installing bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm [34/89]
==> No binary for bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 41.17s.  Build: 1.94s.  Install: 1.63s.  Post-install: 0.07s.  Total: 45.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm
==> Installing libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr [35/89]
==> No binary for libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 11.92s.  Build: 1.58s.  Install: 0.84s.  Post-install: 0.04s.  Total: 14.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr
==> Installing tar-1.34-327bdwia5bcspvnwzta73vxn6spw4vzx [36/89]
==> No binary for tar-1.34-327bdwia5bcspvnwzta73vxn6spw4vzx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-327bdwia5bcspvnwzta73vxn6spw4vzx
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 48.88s.  Build: 3.84s.  Install: 0.96s.  Post-install: 0.05s.  Total: 54.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-327bdwia5bcspvnwzta73vxn6spw4vzx
==> Installing gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv [37/89]
==> No binary for gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 8.60s.  Build: 2.26s.  Install: 1.09s.  Post-install: 0.04s.  Total: 12.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv
==> Installing sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o [38/89]
==> No binary for sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 6.51s.  Build: 1m 0.43s.  Install: 0.31s.  Post-install: 0.05s.  Total: 1m 7.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o
==> Installing libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v [39/89]
==> No binary for libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 8.18s.  Build: 1.17s.  Install: 0.36s.  Post-install: 0.02s.  Total: 10.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v
==> Installing gettext-0.22.4-brdvfsjszvurrpltyq4tivmcko7sjglx [40/89]
==> No binary for gettext-0.22.4-brdvfsjszvurrpltyq4tivmcko7sjglx found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-brdvfsjszvurrpltyq4tivmcko7sjglx
  Stage: 4.45s.  Autoreconf: 0.00s.  Configure: 2m 48.01s.  Build: 1m 57.00s.  Install: 27.96s.  Post-install: 0.37s.  Total: 5m 17.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-brdvfsjszvurrpltyq4tivmcko7sjglx
==> Installing perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr [41/89]
==> No binary for perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-xal3jkn7cmtng2gf736g4nrvf2wkausr/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr
  Stage: 1.30s.  Configure: 1m 13.71s.  Build: 25.12s.  Install: 15.15s.  Post-install: 0.51s.  Total: 1m 55.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr
==> Installing hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh [42/89]
==> No binary for hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 23.28s.  Build: 6.13s.  Install: 1.42s.  Post-install: 0.12s.  Total: 31.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh
==> Installing openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij [43/89]
==> No binary for openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij
  Stage: 1.47s.  Install: 34.39s.  Post-install: 0.07s.  Total: 36.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij
==> Installing openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra [44/89]
==> No binary for openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra
  Stage: 2.63s.  Edit: 0.00s.  Build: 3m 12.25s.  Install: 2.93s.  Post-install: 0.12s.  Total: 3m 18.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra
==> Installing libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj [45/89]
==> No binary for libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 9.60s.  Build: 1.91s.  Install: 0.33s.  Post-install: 0.03s.  Total: 12.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj
==> Installing autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4 [46/89]
==> No binary for autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4 found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4
  Stage: 2.40s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.27s.  Install: 0.22s.  Post-install: 0.04s.  Total: 4.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4
==> Installing krb5-1.20.1-qd7oo4ggfxsxuqirfj6ltbjbsd627tnj [47/89]
==> No binary for krb5-1.20.1-qd7oo4ggfxsxuqirfj6ltbjbsd627tnj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-qd7oo4ggfxsxuqirfj6ltbjbsd627tnj
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 28.53s.  Build: 17.36s.  Install: 2.30s.  Post-install: 0.07s.  Total: 49.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-qd7oo4ggfxsxuqirfj6ltbjbsd627tnj
==> Installing libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7 [48/89]
==> No binary for libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 19.03s.  Build: 3.52s.  Install: 0.74s.  Post-install: 0.04s.  Total: 23.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7
==> Installing curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl [49/89]
==> No binary for curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl
  Stage: 2.03s.  Autoreconf: 0.00s.  Configure: 35.86s.  Build: 7.98s.  Install: 1.52s.  Post-install: 0.10s.  Total: 47.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl
==> Installing python-3.11.7-vhqsjmvz5gg2hv5uwor5svteu5mihgyo [50/89]
==> No binary for python-3.11.7-vhqsjmvz5gg2hv5uwor5svteu5mihgyo found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-vhqsjmvz5gg2hv5uwor5svteu5mihgyo
  Stage: 1.50s.  Configure: 1m 2.08s.  Build: 19.09s.  Install: 10.44s.  Post-install: 1.48s.  Total: 1m 34.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-vhqsjmvz5gg2hv5uwor5svteu5mihgyo
==> Installing automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih [51/89]
==> No binary for automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 3.44s.  Build: 0.43s.  Install: 0.29s.  Post-install: 0.05s.  Total: 4.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih
==> Installing openssh-9.7p1-4jo434bvvo4go25wkuzxn2e2rmi5m75l [52/89]
==> No binary for openssh-9.7p1-4jo434bvvo4go25wkuzxn2e2rmi5m75l found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-4jo434bvvo4go25wkuzxn2e2rmi5m75l
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 56.13s.  Build: 3.14s.  Install: 0.42s.  Post-install: 0.05s.  Total: 1m 1.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-4jo434bvvo4go25wkuzxn2e2rmi5m75l
==> Installing pmix-5.0.1-pg3kuakcl6kxlgqkuibeblm73rkkk6t4 [53/89]
==> No binary for pmix-5.0.1-pg3kuakcl6kxlgqkuibeblm73rkkk6t4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-pg3kuakcl6kxlgqkuibeblm73rkkk6t4
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 37.95s.  Build: 1m 5.54s.  Install: 6.61s.  Post-install: 0.11s.  Total: 1m 51.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-pg3kuakcl6kxlgqkuibeblm73rkkk6t4
==> Installing cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii [54/89]
==> No binary for cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii
  Stage: 2.14s.  Bootstrap: 1m 11.78s.  Build: 1m 10.24s.  Install: 1.63s.  Post-install: 0.56s.  Total: 2m 26.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii
==> Installing ninja-1.11.1-eayp7efhuaptw7t5f7ceqitjcmxebks6 [55/89]
==> No binary for ninja-1.11.1-eayp7efhuaptw7t5f7ceqitjcmxebks6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-eayp7efhuaptw7t5f7ceqitjcmxebks6
  Stage: 0.24s.  Configure: 20.12s.  Install: 0.01s.  Post-install: 0.04s.  Total: 20.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-eayp7efhuaptw7t5f7ceqitjcmxebks6
==> Installing py-pip-23.1.2-hneax7o6wfihn4du4ymn5no5axr2xade [56/89]
==> No binary for py-pip-23.1.2-hneax7o6wfihn4du4ymn5no5axr2xade found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-hneax7o6wfihn4du4ymn5no5axr2xade
  Stage: 1.13s.  Install: 2.24s.  Post-install: 0.20s.  Total: 3.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-hneax7o6wfihn4du4ymn5no5axr2xade
==> Installing esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3 [57/89]
==> No binary for esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3
  Stage: 18.30s.  Install: 0.43s.  Post-install: 0.94s.  Total: 19.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3
==> Installing numactl-2.0.14-tbkzb3ggaorlw4l7vznjwunel5u5oqyv [58/89]
==> No binary for numactl-2.0.14-tbkzb3ggaorlw4l7vznjwunel5u5oqyv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-tbkzb3ggaorlw4l7vznjwunel5u5oqyv
  Stage: 0.24s.  Autoreconf: 4.34s.  Configure: 4.80s.  Build: 1.54s.  Install: 0.54s.  Post-install: 0.03s.  Total: 11.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-tbkzb3ggaorlw4l7vznjwunel5u5oqyv
==> Installing metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t [59/89]
==> No binary for metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t
  Stage: 0.44s.  Cmake: 1.07s.  Build: 1.57s.  Install: 0.17s.  Post-install: 0.03s.  Total: 3.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t
==> Installing googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6 [60/89]
==> No binary for googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6
  Stage: 0.30s.  Cmake: 1.35s.  Build: 8.71s.  Install: 0.17s.  Post-install: 0.04s.  Total: 10.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6
==> Installing jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk [61/89]
==> No binary for jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
  Stage: 0.25s.  Cmake: 1.50s.  Build: 1.91s.  Install: 0.10s.  Post-install: 0.03s.  Total: 3.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
==> Installing snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di [62/89]
==> No binary for snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di
  Stage: 0.29s.  Cmake: 4.08s.  Build: 1.21s.  Install: 0.09s.  Post-install: 0.03s.  Total: 5.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di
==> Installing netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz [63/89]
==> No binary for netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz
  Stage: 0.66s.  Cmake: 5.52s.  Build: 32.46s.  Install: 1.02s.  Post-install: 0.05s.  Total: 39.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz
==> Installing libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7 [64/89]
==> No binary for libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7
  Stage: 0.35s.  Cmake: 0.80s.  Build: 0.87s.  Install: 0.14s.  Post-install: 0.03s.  Total: 2.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7
==> Installing arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx [65/89]
==> No binary for arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx
  Stage: 0.37s.  Cmake: 0.38s.  Build: 0.06s.  Install: 0.10s.  Post-install: 0.03s.  Total: 1.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx
==> Installing py-setuptools-69.2.0-hsmco7ybuou3jhomfqvhl77g5bc3fado [66/89]
==> No binary for py-setuptools-69.2.0-hsmco7ybuou3jhomfqvhl77g5bc3fado found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-hsmco7ybuou3jhomfqvhl77g5bc3fado
  Stage: 0.73s.  Install: 0.80s.  Post-install: 0.11s.  Total: 1.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-hsmco7ybuou3jhomfqvhl77g5bc3fado
==> Installing py-wheel-0.41.2-m46yuwjwmlgdrhbfm73baamltlx5cte4 [67/89]
==> No binary for py-wheel-0.41.2-m46yuwjwmlgdrhbfm73baamltlx5cte4 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-m46yuwjwmlgdrhbfm73baamltlx5cte4
  Stage: 0.66s.  Install: 0.48s.  Post-install: 0.04s.  Total: 1.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-m46yuwjwmlgdrhbfm73baamltlx5cte4
==> Installing openmpi-5.0.2-pzqevvr6srfbdfkimjcan543sj54k3w2 [68/89]
==> No binary for openmpi-5.0.2-pzqevvr6srfbdfkimjcan543sj54k3w2 found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.2.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-pzqevvr6srfbdfkimjcan543sj54k3w2
  Stage: 5.33s.  Autoreconf: 0.00s.  Configure: 2m 28.84s.  Build: 2m 24.73s.  Install: 25.45s.  Post-install: 0.49s.  Total: 5m 25.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-pzqevvr6srfbdfkimjcan543sj54k3w2
==> Installing c-blosc-1.21.5-2ujmihmetsfcagdz3ol5hwd3sztuhcno [69/89]
==> No binary for c-blosc-1.21.5-2ujmihmetsfcagdz3ol5hwd3sztuhcno found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-2ujmihmetsfcagdz3ol5hwd3sztuhcno
  Stage: 0.40s.  Cmake: 0.56s.  Build: 0.88s.  Install: 0.13s.  Post-install: 0.03s.  Total: 2.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-2ujmihmetsfcagdz3ol5hwd3sztuhcno
==> Installing Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh [70/89]
==> No binary for Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh
  Stage: 1.15s.  Autoreconf: 0.74s.  Configure: 7.09s.  Build: 13.90s.  Install: 0.29s.  Post-install: 0.04s.  Total: 23.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh
==> Installing py-flit-core-3.9.0-dl7tp4ikn2fp2sye7fgsppivy7irzzaq [71/89]
==> No binary for py-flit-core-3.9.0-dl7tp4ikn2fp2sye7fgsppivy7irzzaq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-dl7tp4ikn2fp2sye7fgsppivy7irzzaq
  Stage: 0.22s.  Install: 0.64s.  Post-install: 0.06s.  Total: 1.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-dl7tp4ikn2fp2sye7fgsppivy7irzzaq
==> Installing py-cython-3.0.8-qba44dfxfwktxua4t5uejwuh6eqoayrd [72/89]
==> No binary for py-cython-3.0.8-qba44dfxfwktxua4t5uejwuh6eqoayrd found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-qba44dfxfwktxua4t5uejwuh6eqoayrd
  Stage: 0.93s.  Install: 2m 34.86s.  Post-install: 0.15s.  Total: 2m 36.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-qba44dfxfwktxua4t5uejwuh6eqoayrd
==> Installing meson-1.3.2-xfqnxawtgwtw34oy5sbrxhnmdfzv7xre [73/89]
==> No binary for meson-1.3.2-xfqnxawtgwtw34oy5sbrxhnmdfzv7xre found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-xfqnxawtgwtw34oy5sbrxhnmdfzv7xre
  Stage: 2.05s.  Install: 1.62s.  Post-install: 0.11s.  Total: 3.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-xfqnxawtgwtw34oy5sbrxhnmdfzv7xre
==> Installing hdf5-1.12.2-ftcjwo2utfuv4hdlhx3uw7bi2vwlay7z [74/89]
==> No binary for hdf5-1.12.2-ftcjwo2utfuv4hdlhx3uw7bi2vwlay7z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ftcjwo2utfuv4hdlhx3uw7bi2vwlay7z
  Stage: 0.94s.  Cmake: 28.73s.  Build: 22.16s.  Install: 0.74s.  Post-install: 0.17s.  Total: 52.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ftcjwo2utfuv4hdlhx3uw7bi2vwlay7z
==> Installing parallel-netcdf-1.12.3-ghm76gaopjaenedlr443fyxll34c757g [75/89]
==> No binary for parallel-netcdf-1.12.3-ghm76gaopjaenedlr443fyxll34c757g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-ghm76gaopjaenedlr443fyxll34c757g
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 31.06s.  Build: 35.33s.  Install: 1.62s.  Post-install: 0.07s.  Total: 1m 8.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ghm76gaopjaenedlr443fyxll34c757g
==> Installing parmetis-4.0.3-z3bv7t3eshsddtxdqk7ptecqbj6l6bcr [76/89]
==> No binary for parmetis-4.0.3-z3bv7t3eshsddtxdqk7ptecqbj6l6bcr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-z3bv7t3eshsddtxdqk7ptecqbj6l6bcr
  Stage: 0.52s.  Cmake: 0.86s.  Build: 1.52s.  Install: 0.16s.  Post-install: 0.04s.  Total: 3.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-z3bv7t3eshsddtxdqk7ptecqbj6l6bcr
==> Installing ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby [77/89]
==> No binary for ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 14.26s.  Build: 1m 47.50s.  Install: 1.01s.  Post-install: 0.05s.  Total: 2m 3.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby
==> Installing py-packaging-23.1-q5yuyiy47xjzu4a2vwn4fkphajie4fpb [78/89]
==> No binary for py-packaging-23.1-q5yuyiy47xjzu4a2vwn4fkphajie4fpb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-q5yuyiy47xjzu4a2vwn4fkphajie4fpb
  Stage: 0.24s.  Install: 0.65s.  Post-install: 0.04s.  Total: 1.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-q5yuyiy47xjzu4a2vwn4fkphajie4fpb
==> Installing cgns-4.4.0-qip37w2kam6od2s3chk7frspgycusy5p [79/89]
==> No binary for cgns-4.4.0-qip37w2kam6od2s3chk7frspgycusy5p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-qip37w2kam6od2s3chk7frspgycusy5p
  Stage: 0.37s.  Cmake: 2.51s.  Build: 26.54s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qip37w2kam6od2s3chk7frspgycusy5p
==> Installing matio-1.5.26-6x4pa5a3pvcmoyi7r6crhwkwdoxmplok [80/89]
==> No binary for matio-1.5.26-6x4pa5a3pvcmoyi7r6crhwkwdoxmplok found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-6x4pa5a3pvcmoyi7r6crhwkwdoxmplok
  Stage: 1.89s.  Autoreconf: 0.00s.  Configure: 10.59s.  Build: 15.49s.  Install: 0.34s.  Post-install: 0.10s.  Total: 28.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-6x4pa5a3pvcmoyi7r6crhwkwdoxmplok
==> Installing netcdf-c-4.9.2-sj74bd3gcabdeyrssarhlcgopxgcwhw6 [81/89]
==> No binary for netcdf-c-4.9.2-sj74bd3gcabdeyrssarhlcgopxgcwhw6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-sj74bd3gcabdeyrssarhlcgopxgcwhw6
  Stage: 1.17s.  Autoreconf: 0.00s.  Configure: 29.49s.  Build: 15.31s.  Install: 2.04s.  Post-install: 0.06s.  Total: 48.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-sj74bd3gcabdeyrssarhlcgopxgcwhw6
==> Installing py-pyproject-metadata-0.7.1-v422bo5vwsltvxumxtnimf5op26yseoi [82/89]
==> No binary for py-pyproject-metadata-0.7.1-v422bo5vwsltvxumxtnimf5op26yseoi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-v422bo5vwsltvxumxtnimf5op26yseoi
  Stage: 0.32s.  Install: 0.77s.  Post-install: 0.03s.  Total: 1.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-v422bo5vwsltvxumxtnimf5op26yseoi
==> Installing trilinos-15.0.0-k3agylvos2mp7ccani6rlbdqurtlljxk [83/89]
==> No binary for trilinos-15.0.0-k3agylvos2mp7ccani6rlbdqurtlljxk found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-k3agylvos2mp7ccani6rlbdqurtlljxk
  Stage: 31.86s.  Cmake: 18.23s.  Build: 11m 6.32s.  Install: 3.68s.  Post-install: 1.41s.  Total: 12m 2.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-k3agylvos2mp7ccani6rlbdqurtlljxk
==> Installing py-meson-python-0.15.0-xecy2s36lt5wcdifw3rkff4ajtkhau5f [84/89]
==> No binary for py-meson-python-0.15.0-xecy2s36lt5wcdifw3rkff4ajtkhau5f found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-xecy2s36lt5wcdifw3rkff4ajtkhau5f
  Stage: 0.86s.  Install: 1.18s.  Post-install: 0.04s.  Total: 2.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-xecy2s36lt5wcdifw3rkff4ajtkhau5f
==> Installing py-numpy-1.26.4-27ydvq3a2m4ipsxntr4dio352ausjip4 [85/89]
==> No binary for py-numpy-1.26.4-27ydvq3a2m4ipsxntr4dio352ausjip4 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-27ydvq3a2m4ipsxntr4dio352ausjip4
  Stage: 1.66s.  Install: 50.29s.  Post-install: 0.30s.  Total: 52.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-27ydvq3a2m4ipsxntr4dio352ausjip4
==> Installing nlopt-2.7.1-2honryzbxyp362tsubqyyqoudr5xmfof [86/89]
==> No binary for nlopt-2.7.1-2honryzbxyp362tsubqyyqoudr5xmfof found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-2honryzbxyp362tsubqyyqoudr5xmfof
  Stage: 1.92s.  Cmake: 4.64s.  Build: 7.79s.  Install: 0.19s.  Post-install: 0.05s.  Total: 14.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-2honryzbxyp362tsubqyyqoudr5xmfof
==> Installing platoengine-develop-xosxrj76g2ctrdgyb2lxqjrphunpgdal [87/89]
==> No binary for platoengine-develop-xosxrj76g2ctrdgyb2lxqjrphunpgdal found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-xosxrj76g2ctrdgyb2lxqjrphunpgdal/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-xosxrj76g2ctrdgyb2lxqjrphunpgdal
  Stage: 0.00s.  Cmake: 3.97s.  Build: 1m 44.57s.  Install: 0.64s.  Post-install: 0.23s.  Total: 1m 49.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-xosxrj76g2ctrdgyb2lxqjrphunpgdal
==> Installing platoanalyze-develop-minlmywrchku4ygd6d4wfs5iyhqxbyqg [88/89]
==> No binary for platoanalyze-develop-minlmywrchku4ygd6d4wfs5iyhqxbyqg found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-minlmywrchku4ygd6d4wfs5iyhqxbyqg/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-minlmywrchku4ygd6d4wfs5iyhqxbyqg
  Stage: 0.00s.  Cmake: 3.20s.  Build: 7m 9.68s.  Install: 0.92s.  Post-install: 0.29s.  Total: 7m 14.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-minlmywrchku4ygd6d4wfs5iyhqxbyqg
==> Installing morphormtests-main-guhzzshqolj7yhsd4bo2awzqija5jfdj [89/89]
==> No binary for morphormtests-main-guhzzshqolj7yhsd4bo2awzqija5jfdj found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-guhzzshqolj7yhsd4bo2awzqija5jfdj/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-guhzzshqolj7yhsd4bo2awzqija5jfdj
  Stage: 0.00s.  Cmake: 0.87s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 1.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-guhzzshqolj7yhsd4bo2awzqija5jfdj
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.00 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.09 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.50 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.50 sec*proc (1 test)
small    =   1.20 sec*proc (4 tests)

Total Test time (real) =  15.70 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/62 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.00 sec
      Start  2: runPlatoMainUnitTester
 2/62 Test  #2: runPlatoMainUnitTester ................................   Passed   14.31 sec
      Start  3: runPlatoOperationsUnitTester
 3/62 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.09 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/62 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/62 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/62 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.88 sec
      Start  7: Analyze_MassProp3D_MMA
 7/62 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  140.07 sec
      Start  8: Analyze_CompMin2D_OC
 8/62 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.89 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/62 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   38.47 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/62 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.63 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/62 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.52 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/62 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................***Failed   35.83 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/62 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.87 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/62 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  507.76 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/62 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  127.78 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/62 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  127.76 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/62 Test #17: Analyze_Helmholtz3D_Projection_OC .....................   Passed   16.54 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/62 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  276.18 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/62 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  158.27 sec
      Start 20: Analyze_Uncertain_Load_OC
20/62 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    0.38 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/62 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   34.50 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/62 Test #22: Analyze_Tmech_Opt_MMA .................................   Passed  853.42 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/62 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed    0.10 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/62 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    6.22 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/62 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   79.52 sec
      Start 26: Analyze_MultiScenario
26/62 Test #26: Analyze_MultiScenario .................................   Passed  159.12 sec
      Start 27: Analyze_ParallelESP_MMA
27/62 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.42 sec
      Start 28: Elastic_Tet4_timing
28/62 Test #28: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 29: Elastic_Tet4_regression
29/62 Test #29: Elastic_Tet4_regression ...............................   Passed    7.95 sec
      Start 30: Elastic_Tri3_timing
30/62 Test #30: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tri3_regression
31/62 Test #31: Elastic_Tri3_regression ...............................   Passed    0.21 sec
      Start 32: runBLASUnitTests
32/62 Test #32: runBLASUnitTests ......................................   Passed    0.18 sec
      Start 33: runPlatoMathHelpersUnitTests
33/62 Test #33: runPlatoMathHelpersUnitTests ..........................***Failed    0.23 sec
      Start 34: runCrsMatrixUtilsUnitTests
34/62 Test #34: runCrsMatrixUtilsUnitTests ............................   Passed    0.15 sec
      Start 35: runElementUnitTests
35/62 Test #35: runElementUnitTests ...................................   Passed    0.17 sec
      Start 36: runLinearMaterialModelUnitTests
36/62 Test #36: runLinearMaterialModelUnitTests .......................   Passed    0.14 sec
      Start 37: runMaterialBasisUnitTests
37/62 Test #37: runMaterialBasisUnitTests .............................   Passed    0.09 sec
      Start 38: runMeshMapUnitTests
38/62 Test #38: runMeshMapUnitTests ...................................***Failed    8.56 sec
      Start 39: runPlatoMaterialModelUnitTests
39/62 Test #39: runPlatoMaterialModelUnitTests ........................   Passed    0.14 sec
      Start 40: runPlatoMathTypesUnitTests
40/62 Test #40: runPlatoMathTypesUnitTests ............................   Passed    0.08 sec
      Start 41: runPlatoSpatialModelUnitTests
41/62 Test #41: runPlatoSpatialModelUnitTests .........................   Passed    0.22 sec
      Start 42: runReadDataUnitTests
42/62 Test #42: runReadDataUnitTests ..................................   Passed    0.19 sec
      Start 43: runTensorNormUnitTests
43/62 Test #43: runTensorNormUnitTests ................................   Passed    0.09 sec
      Start 44: runAugLagStressCriterionUnitTests
44/62 Test #44: runAugLagStressCriterionUnitTests .....................   Passed    0.27 sec
      Start 45: runAugLagStressUnitTests
45/62 Test #45: runAugLagStressUnitTests ..............................   Passed    0.20 sec
      Start 46: runCriterionStateResponseUnitTests
46/62 Test #46: runCriterionStateResponseUnitTests ....................   Passed    0.22 sec
      Start 47: runEllipticNitscheUnitTests
47/62 Test #47: runEllipticNitscheUnitTests ...........................   Passed    0.22 sec
      Start 48: runElastic_Tet10UnitTests
48/62 Test #48: runElastic_Tet10UnitTests .............................   Passed    0.20 sec
      Start 49: runElastostaticTotalLagrangianUnitTests
49/62 Test #49: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.21 sec
      Start 50: runElastostaticUnitTests
50/62 Test #50: runElastostaticUnitTests ..............................   Passed    0.23 sec
      Start 51: runElectroelasticUnitTests
51/62 Test #51: runElectroelasticUnitTests ............................   Passed    0.17 sec
      Start 52: runElectrostaticsUnitTests
52/62 Test #52: runElectrostaticsUnitTests ............................   Passed    0.19 sec
      Start 53: runElectroThermalUnitTests
53/62 Test #53: runElectroThermalUnitTests ............................   Passed    0.19 sec
      Start 54: runMultipointConstraintUnitTests
54/62 Test #54: runMultipointConstraintUnitTests ......................   Passed    0.18 sec
      Start 55: runSolutionFunctionUnitTests
55/62 Test #55: runSolutionFunctionUnitTests ..........................   Passed    0.17 sec
      Start 56: runSolverInterfaceUnitTests
56/62 Test #56: runSolverInterfaceUnitTests ...........................   Passed    0.26 sec
      Start 57: runThermoelasticUnitTests
57/62 Test #57: runThermoelasticUnitTests .............................   Passed    0.19 sec
      Start 58: runThermoelastostaticTotalLagrangianUnitTests
58/62 Test #58: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.22 sec
      Start 59: runThermostaticUnitTests
59/62 Test #59: runThermostaticUnitTests ..............................   Passed    0.20 sec
      Start 60: runVolumeAverageCriterionUnitTests
60/62 Test #60: runVolumeAverageCriterionUnitTests ....................   Passed    0.22 sec
      Start 61: runTachoSolverUnitTests
61/62 Test #61: runTachoSolverUnitTests ...............................   Passed    0.13 sec
      Start 62: runHelmholtzFilterUnitTests
62/62 Test #62: runHelmholtzFilterUnitTests ...........................   Passed    0.26 sec

89% tests passed, 7 tests failed out of 62

Label Time Summary:
large     = 557.37 sec*proc (3 tests)
medium    = 773.13 sec*proc (8 tests)
small     =  19.71 sec*proc (3 tests)

Total Test time (real) = 2676.00 sec

The following tests FAILED:
	 12 - Analyze_CompMin3D_2_constraints_KSAL (Failed)
	 14 - Analyze_DisplacementCriterion_MMA (Failed)
	 20 - Analyze_Uncertain_Load_OC (Failed)
	 23 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 27 - Analyze_ParallelESP_MMA (Failed)
	 33 - runPlatoMathHelpersUnitTests (Failed)
	 38 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   fmt4kba  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  y2emafd      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  mj2b3ya          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  mf5e2d7              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jergwif              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qvlf4as                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  4wzkcyd          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  e57jn6t          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cbsgnsi      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tdi42mn          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3fmz24d              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  kidw4w2              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  zn6kllm      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  vhqsjmv          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  zgp32eb              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  65iaifh                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hiruemc              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vt2hrqq                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ve6lk5x                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  olti27p              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  brdvfsj              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  327bdwi                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  er24gpt                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  i4oaaz2              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  v777a3a              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  w6c2rrq              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  jljqmin              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pyrz6ff              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t5oe4m3      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  u67r4rx      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ln27epv      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   raoxbau          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  6b2npdf              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2gpssve                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  n6aayu5                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  aj3vb3b              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   yxxtvhf              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  zdz4h2p                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3dhe7b4                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  i7ziw3s              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  iehkouo              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2mu6oms                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  tbkzb3g              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  4jo434b              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qd7oo4g                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vued72y                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gmbee6u                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xal3jkn              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  jvfucpv                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   y3bj463              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  64akrv6          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ril5wur      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   23ddpap      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   3nvhuhd          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  hxbgssz          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  6fpjdqu          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   4xvwerh          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   ocivryn              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   crl7smj              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   gg5cl53              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qlmtriw              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   md34sdf              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  2ujmihm                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  d5yohsf                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  o7glt6b                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  fl4c3wv                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xwc6kxg                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  lwq4og4              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   q7duibs              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cvjsuo7              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  z45rhry              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   fyvtwep      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  byeba4o          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  fottu4w          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  jp4dioo          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qk23iry              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gpef2pj          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  2honryz          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  yezha3b              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qx45iu                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  27ydvq3          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  qba44df              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  hsmco7y                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  xecy2s3              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  xfqnxaw                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  eayp7ef                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  2ywcj35                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  v422bo5                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  q5yuyiy                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  dl7tp4i                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  hneax7o              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  m46yuwj              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-tbkzb3ggaorlw4l7vznjwunel5u5oqyv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-xwc6kxgp2bmaghm3syq2yhw576flrjaq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-yezha3b2u36abavecmps35iw5rylqt6i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-2ujmihmetsfcagdz3ol5hwd3sztuhcno
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o
==> Installing cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna [47/77]
==> No binary for cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna
  Stage: 2m 40.66s.  Install: 1m 40.88s.  Post-install: 7.60s.  Total: 4m 29.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-327bdwia5bcspvnwzta73vxn6spw4vzx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr
==> Installing kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk [53/77]
==> No binary for kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk
  Stage: 0.93s.  Install: 0.00s.  Post-install: 0.04s.  Total: 1.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk
==> Installing hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi [54/77]
==> No binary for hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 24.24s.  Build: 6.16s.  Install: 1.46s.  Post-install: 0.12s.  Total: 32.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-brdvfsjszvurrpltyq4tivmcko7sjglx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4
==> Installing pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl [58/77]
==> No binary for pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 38.05s.  Build: 1m 5.97s.  Install: 6.65s.  Post-install: 0.11s.  Total: 1m 51.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-qd7oo4ggfxsxuqirfj6ltbjbsd627tnj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-vhqsjmvz5gg2hv5uwor5svteu5mihgyo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-4jo434bvvo4go25wkuzxn2e2rmi5m75l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-27ydvq3a2m4ipsxntr4dio352ausjip4
==> Installing openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck [65/77]
==> No binary for openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ee/ee46ad8eeee2c3ff70772160bff877cbf38c330a0bc3b3ddc811648b3396698f.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck
  Stage: 4.09s.  Autoreconf: 0.01s.  Configure: 2m 29.08s.  Build: 2m 24.91s.  Install: 25.96s.  Post-install: 0.50s.  Total: 5m 24.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-2honryzbxyp362tsubqyyqoudr5xmfof
==> Installing hdf5-1.12.2-ln27epveod27asd2jwgxd3yaj4mkjncw [67/77]
==> No binary for hdf5-1.12.2-ln27epveod27asd2jwgxd3yaj4mkjncw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ln27epveod27asd2jwgxd3yaj4mkjncw
  Stage: 0.29s.  Cmake: 29.21s.  Build: 22.17s.  Install: 0.73s.  Post-install: 0.18s.  Total: 52.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ln27epveod27asd2jwgxd3yaj4mkjncw
==> Installing parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx72 [68/77]
==> No binary for parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx72 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx72
  Stage: 0.16s.  Cmake: 0.83s.  Build: 1.55s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx72
==> Installing parallel-netcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv [69/77]
==> No binary for parallel-netcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 31.52s.  Build: 35.12s.  Install: 1.61s.  Post-install: 0.07s.  Total: 1m 8.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv
==> Installing amgx-2.3.0-3nvhuhdoddjzlrun74dkpxtlbhscbj3w [70/77]
==> No binary for amgx-2.3.0-3nvhuhdoddjzlrun74dkpxtlbhscbj3w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-3nvhuhdoddjzlrun74dkpxtlbhscbj3w
  Stage: 0.76s.  Cmake: 4.72s.  Build: 3m 33.73s.  Install: 1.42s.  Post-install: 0.69s.  Total: 3m 41.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-3nvhuhdoddjzlrun74dkpxtlbhscbj3w
==> Installing cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh [71/77]
==> No binary for cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh
  Stage: 0.08s.  Cmake: 2.59s.  Build: 26.73s.  Install: 0.31s.  Post-install: 0.05s.  Total: 29.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh
==> Installing matio-1.5.26-gg5cl53bqwf3s4uld7zywfxhvqiujhn7 [72/77]
==> No binary for matio-1.5.26-gg5cl53bqwf3s4uld7zywfxhvqiujhn7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-gg5cl53bqwf3s4uld7zywfxhvqiujhn7
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 10.67s.  Build: 15.42s.  Install: 0.33s.  Post-install: 0.05s.  Total: 26.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-gg5cl53bqwf3s4uld7zywfxhvqiujhn7
==> Installing netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w [73/77]
==> No binary for netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 30.10s.  Build: 15.38s.  Install: 2.02s.  Post-install: 0.06s.  Total: 48.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w
==> Installing trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel [74/77]
==> No binary for trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel
  Stage: 2.86s.  Cmake: 44.82s.  Build: 29m 36.84s.  Install: 4.74s.  Post-install: 1.76s.  Total: 30m 31.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel
==> Installing platoengine-develop-fyvtwep2kopspat7mhp4zeu533yzsvfl [75/77]
==> No binary for platoengine-develop-fyvtwep2kopspat7mhp4zeu533yzsvfl found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-fyvtwep2kopspat7mhp4zeu533yzsvfl/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-fyvtwep2kopspat7mhp4zeu533yzsvfl
  Stage: 0.00s.  Cmake: 10.67s.  Build: 3m 50.92s.  Install: 0.77s.  Post-install: 0.31s.  Total: 4m 2.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-fyvtwep2kopspat7mhp4zeu533yzsvfl
==> Installing platoanalyze-develop-23ddpapmpoo4v36sh7weonlbryily6h3 [76/77]
==> No binary for platoanalyze-develop-23ddpapmpoo4v36sh7weonlbryily6h3 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-23ddpapmpoo4v36sh7weonlbryily6h3/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-23ddpapmpoo4v36sh7weonlbryily6h3
  Stage: 0.00s.  Cmake: 3.88s.  Build: 19m 32.44s.  Install: 1.34s.  Post-install: 0.79s.  Total: 19m 38.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-23ddpapmpoo4v36sh7weonlbryily6h3
==> Installing morphormtests-main-fmt4kbambnerubmnz7etakdbv4poepma [77/77]
==> No binary for morphormtests-main-fmt4kbambnerubmnz7etakdbv4poepma found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-fmt4kbambnerubmnz7etakdbv4poepma/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-fmt4kbambnerubmnz7etakdbv4poepma
  Stage: 0.00s.  Cmake: 3.74s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-fmt4kbambnerubmnz7etakdbv4poepma
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.21 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.45 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.28 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   21.51 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  21.51 sec*proc (1 test)
small    =   1.97 sec*proc (4 tests)

Total Test time (real) =  23.49 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/62 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.47 sec
      Start  2: runPlatoMainUnitTester
 2/62 Test  #2: runPlatoMainUnitTester ................................   Passed   21.42 sec
      Start  3: runPlatoOperationsUnitTester
 3/62 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.25 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/62 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/62 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.18 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/62 Test  #6: Analyze_CompMin3D_Restart_OC ..........................***Failed    1.58 sec
      Start  7: Analyze_MassProp3D_MMA
 7/62 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  101.10 sec
      Start  8: Analyze_CompMin2D_OC
 8/62 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    7.10 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/62 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   34.05 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/62 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.89 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/62 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   31.76 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/62 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................***Failed   33.88 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/62 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.22 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/62 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  1519.06 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/62 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   73.62 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/62 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   73.86 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/62 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    2.65 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/62 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    4.04 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/62 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    3.68 sec
      Start 20: Analyze_Uncertain_Load_OC
20/62 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    1.68 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/62 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   64.24 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/62 Test #22: Analyze_Tmech_Opt_MMA .................................   Passed  405.90 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/62 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed    0.21 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/62 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    7.16 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/62 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   42.09 sec
      Start 26: Analyze_MultiScenario
26/62 Test #26: Analyze_MultiScenario .................................   Passed   78.95 sec
      Start 27: Analyze_ParallelESP_MMA
27/62 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    1.47 sec
      Start 28: Elastic_Tet4_timing
28/62 Test #28: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 29: Elastic_Tet4_regression
29/62 Test #29: Elastic_Tet4_regression ...............................   Passed    4.95 sec
      Start 30: Elastic_Tri3_timing
30/62 Test #30: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 31: Elastic_Tri3_regression
31/62 Test #31: Elastic_Tri3_regression ...............................   Passed    1.82 sec
      Start 32: runBLASUnitTests
32/62 Test #32: runBLASUnitTests ......................................   Passed    1.85 sec
      Start 33: runPlatoMathHelpersUnitTests
33/62 Test #33: runPlatoMathHelpersUnitTests ..........................***Failed    1.16 sec
      Start 34: runCrsMatrixUtilsUnitTests
34/62 Test #34: runCrsMatrixUtilsUnitTests ............................   Passed    1.06 sec
      Start 35: runElementUnitTests
35/62 Test #35: runElementUnitTests ...................................   Passed    1.16 sec
      Start 36: runLinearMaterialModelUnitTests
36/62 Test #36: runLinearMaterialModelUnitTests .......................   Passed    1.09 sec
      Start 37: runMaterialBasisUnitTests
37/62 Test #37: runMaterialBasisUnitTests .............................   Passed    0.18 sec
      Start 38: runMeshMapUnitTests
38/62 Test #38: runMeshMapUnitTests ...................................   Passed    9.34 sec
      Start 39: runPlatoMaterialModelUnitTests
39/62 Test #39: runPlatoMaterialModelUnitTests ........................   Passed    1.09 sec
      Start 40: runPlatoMathTypesUnitTests
40/62 Test #40: runPlatoMathTypesUnitTests ............................   Passed    0.16 sec
      Start 41: runPlatoSpatialModelUnitTests
41/62 Test #41: runPlatoSpatialModelUnitTests .........................   Passed    1.15 sec
      Start 42: runReadDataUnitTests
42/62 Test #42: runReadDataUnitTests ..................................   Passed    1.14 sec
      Start 43: runTensorNormUnitTests
43/62 Test #43: runTensorNormUnitTests ................................   Passed    0.24 sec
      Start 44: runAugLagStressCriterionUnitTests
44/62 Test #44: runAugLagStressCriterionUnitTests .....................   Passed    1.91 sec
      Start 45: runAugLagStressUnitTests
45/62 Test #45: runAugLagStressUnitTests ..............................   Passed    2.01 sec
      Start 46: runCriterionStateResponseUnitTests
46/62 Test #46: runCriterionStateResponseUnitTests ....................Subprocess aborted***Exception:   1.99 sec
      Start 47: runEllipticNitscheUnitTests
47/62 Test #47: runEllipticNitscheUnitTests ...........................   Passed    1.16 sec
      Start 48: runElastic_Tet10UnitTests
48/62 Test #48: runElastic_Tet10UnitTests .............................   Passed    1.87 sec
      Start 49: runElastostaticTotalLagrangianUnitTests
49/62 Test #49: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.11 sec
      Start 50: runElastostaticUnitTests
50/62 Test #50: runElastostaticUnitTests ..............................   Passed    1.13 sec
      Start 51: runElectroelasticUnitTests
51/62 Test #51: runElectroelasticUnitTests ............................   Passed    1.07 sec
      Start 52: runElectrostaticsUnitTests
52/62 Test #52: runElectrostaticsUnitTests ............................   Passed    1.13 sec
      Start 53: runElectroThermalUnitTests
53/62 Test #53: runElectroThermalUnitTests ............................   Passed    1.13 sec
      Start 54: runMultipointConstraintUnitTests
54/62 Test #54: runMultipointConstraintUnitTests ......................***Exception: SegFault  1.73 sec
      Start 55: runSolutionFunctionUnitTests
55/62 Test #55: runSolutionFunctionUnitTests ..........................   Passed    1.18 sec
      Start 56: runSolverInterfaceUnitTests
56/62 Test #56: runSolverInterfaceUnitTests ...........................   Passed    2.38 sec
      Start 57: runThermoelasticUnitTests
57/62 Test #57: runThermoelasticUnitTests .............................   Passed    1.81 sec
      Start 58: runThermoelastostaticTotalLagrangianUnitTests
58/62 Test #58: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.10 sec
      Start 59: runThermostaticUnitTests
59/62 Test #59: runThermostaticUnitTests ..............................Subprocess aborted***Exception:   1.20 sec
      Start 60: runVolumeAverageCriterionUnitTests
60/62 Test #60: runVolumeAverageCriterionUnitTests ....................   Passed    2.37 sec
      Start 61: runTachoSolverUnitTests
61/62 Test #61: runTachoSolverUnitTests ...............................   Passed    1.09 sec
      Start 62: runHelmholtzFilterUnitTests
62/62 Test #62: runHelmholtzFilterUnitTests ...........................   Passed    1.88 sec

79% tests passed, 13 tests failed out of 62

Label Time Summary:
large     = 1551.02 sec*proc (3 tests)
medium    = 306.13 sec*proc (8 tests)
small     =  21.28 sec*proc (3 tests)

Total Test time (real) = 2581.25 sec

The following tests FAILED:
	  6 - Analyze_CompMin3D_Restart_OC (Failed)
	 12 - Analyze_CompMin3D_2_constraints_KSAL (Failed)
	 14 - Analyze_DisplacementCriterion_MMA (Failed)
	 17 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 18 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 19 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 20 - Analyze_Uncertain_Load_OC (Failed)
	 23 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 27 - Analyze_ParallelESP_MMA (Failed)
	 33 - runPlatoMathHelpersUnitTests (Failed)
	 46 - runCriterionStateResponseUnitTests (Subprocess aborted)
	 54 - runMultipointConstraintUnitTests (SEGFAULT)
	 59 - runThermostaticUnitTests (Subprocess aborted)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
