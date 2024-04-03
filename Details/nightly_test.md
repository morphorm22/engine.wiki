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
 -   lxlmtle  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   kv3l3uh      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   xiuvvvu      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   byeba4o          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   fottu4w          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   jp4dioo          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qk23iry              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gpef2pj          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   i7pe2bl          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   yezha3b              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qx45iu                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jcu4loy          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   uvjp2ys              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   nmtch6k                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   gdbctgf              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   rckl7uq                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   eayp7ef                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2ywcj35                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   q32ic7k                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   sbywe7a                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   actracq                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   khaypqs              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uetolqh              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi [1/89]
==> No binary for gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.08s.  Total: 0.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi
==> Installing re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7 [2/89]
==> No binary for re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7
  Stage: 0.83s.  Configure: 8.15s.  Build: 6.79s.  Install: 0.18s.  Post-install: 0.07s.  Total: 16.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7
==> Installing boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda [3/89]
==> No binary for boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
  Stage: 19.05s.  Install: 56.33s.  Post-install: 2.56s.  Total: 1m 17.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
==> Installing ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl [4/89]
==> No binary for ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl
  Stage: 0.74s.  Install: 0.00s.  Post-install: 0.02s.  Total: 0.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl
==> Installing gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4 [5/89]
==> No binary for gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4
  Stage: 1.23s.  Install: 17.83s.  Post-install: 0.03s.  Total: 19.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4
==> Installing zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer [6/89]
==> No binary for zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer
  Stage: 2.03s.  Autoreconf: 0.00s.  Configure: 4.66s.  Build: 1.02s.  Install: 0.13s.  Post-install: 0.02s.  Total: 7.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer
==> Installing libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk [7/89]
==> No binary for libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 7.66s.  Build: 0.85s.  Install: 0.23s.  Post-install: 0.02s.  Total: 9.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk
==> Installing libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb [8/89]
==> No binary for libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb
  Stage: 1.57s.  Autoreconf: 0.00s.  Configure: 8.69s.  Build: 1.31s.  Install: 0.49s.  Post-install: 0.03s.  Total: 12.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb
==> Installing libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja [9/89]
==> No binary for libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 6.71s.  Build: 0.78s.  Install: 0.34s.  Post-install: 0.03s.  Total: 8.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja
==> Installing zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg [10/89]
==> No binary for zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg
  Stage: 0.66s.  Edit: 0.73s.  Build: 0.52s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg
==> Installing lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm [11/89]
==> No binary for lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm
  Stage: 0.38s.  Edit: 0.00s.  Build: 1.42s.  Install: 0.14s.  Post-install: 0.03s.  Total: 2.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm
==> Installing berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks [12/89]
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
  Stage: 1.21s.  Autoreconf: 0.00s.  Configure: 22.53s.  Build: 5.66s.  Install: 0.84s.  Post-install: 0.04s.  Total: 30.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks
==> Installing zstd-1.5.5-xwc6kxgp2bmaghm3syq2yhw576flrjaq [13/89]
==> No binary for zstd-1.5.5-xwc6kxgp2bmaghm3syq2yhw576flrjaq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-xwc6kxgp2bmaghm3syq2yhw576flrjaq
  Stage: 0.42s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.30s.  Post-install: 0.03s.  Total: 13.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-xwc6kxgp2bmaghm3syq2yhw576flrjaq
==> Installing pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o [14/89]
==> No binary for pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 5.20s.  Build: 1.31s.  Install: 0.42s.  Post-install: 0.03s.  Total: 7.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o
==> Installing numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw [15/89]
==> No binary for numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 8.05s.  Build: 0.18s.  Install: 1.12s.  Post-install: 0.03s.  Total: 9.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw
==> Installing findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4 [16/89]
==> No binary for findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 1m 1.20s.  Build: 3.34s.  Install: 1.69s.  Post-install: 0.04s.  Total: 1m 7.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4
==> Installing util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov [17/89]
==> No binary for util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.02s.  Total: 2.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov
==> Installing xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb [18/89]
==> No binary for xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb
  Stage: 7.33s.  Autoreconf: 0.00s.  Configure: 13.69s.  Build: 3.69s.  Install: 2.64s.  Post-install: 0.07s.  Total: 27.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb
==> Installing pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm [19/89]
==> No binary for pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 7.11s.  Build: 12.90s.  Install: 1.02s.  Post-install: 0.06s.  Total: 21.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm
==> Installing libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm [20/89]
==> No binary for libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 22.10s.  Build: 7.92s.  Install: 1.32s.  Post-install: 0.05s.  Total: 31.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm
==> Installing pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w [21/89]
==> No binary for pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w
  Stage: 1.57s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w
==> Installing libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w [22/89]
==> No binary for libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w
  Stage: 1.07s.  Autoreconf: 0.00s.  Configure: 11.54s.  Build: 1.79s.  Install: 0.57s.  Post-install: 0.06s.  Total: 15.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w
==> Installing ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey [23/89]
==> No binary for ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 39.28s.  Build: 14.50s.  Install: 6.80s.  Post-install: 0.45s.  Total: 1m 1.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey
==> Installing util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko [24/89]
==> No binary for util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko
  Stage: 1.41s.  Autoreconf: 0.00s.  Configure: 27.84s.  Build: 0.83s.  Install: 0.66s.  Post-install: 0.04s.  Total: 30.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko
==> Installing nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y [25/89]
==> No binary for nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 15.68s.  Build: 3.08s.  Install: 0.58s.  Post-install: 0.03s.  Total: 19.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y
==> Installing swig-4.1.1-yezha3b2u36abavecmps35iw5rylqt6i [26/89]
==> No binary for swig-4.1.1-yezha3b2u36abavecmps35iw5rylqt6i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-yezha3b2u36abavecmps35iw5rylqt6i
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 12.74s.  Build: 4.16s.  Install: 7.80s.  Post-install: 0.14s.  Total: 25.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-yezha3b2u36abavecmps35iw5rylqt6i
==> Installing diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh [27/89]
==> No binary for diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh
  Stage: 2.68s.  Autoreconf: 0.00s.  Configure: 42.19s.  Build: 1.87s.  Install: 0.93s.  Post-install: 0.04s.  Total: 47.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh
==> Installing libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm [28/89]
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
  Stage: 1.82s.  Autoreconf: 0.00s.  Configure: 9.46s.  Build: 5.15s.  Install: 0.55s.  Post-install: 0.06s.  Total: 17.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm
==> Installing expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek [29/89]
==> No binary for expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek
  Stage: 1.69s.  Autoreconf: 0.00s.  Configure: 9.29s.  Build: 4.59s.  Install: 0.54s.  Post-install: 0.03s.  Total: 16.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek
==> Installing readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp [30/89]
==> No binary for readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 10.02s.  Build: 1.13s.  Install: 0.20s.  Post-install: 0.04s.  Total: 12.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp
==> Installing libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb [31/89]
==> No binary for libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb
  Stage: 5.73s.  Autoreconf: 0.00s.  Configure: 9.82s.  Build: 2.14s.  Install: 0.44s.  Post-install: 0.03s.  Total: 18.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb
==> Installing bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya [32/89]
==> No binary for bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya
  Stage: 0.54s.  Install: 1.91s.  Post-install: 0.02s.  Total: 2.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya
==> Installing m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx [33/89]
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
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 51.98s.  Build: 3.49s.  Install: 0.94s.  Post-install: 0.04s.  Total: 57.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx
==> Installing sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o [34/89]
==> No binary for sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 6.49s.  Build: 1m 0.10s.  Install: 0.28s.  Post-install: 0.05s.  Total: 1m 7.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o
==> Installing gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv [35/89]
==> No binary for gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv
  Stage: 0.57s.  Autoreconf: 0.01s.  Configure: 8.58s.  Build: 2.22s.  Install: 1.04s.  Post-install: 0.04s.  Total: 12.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv
==> Installing tar-1.34-327bdwia5bcspvnwzta73vxn6spw4vzx [36/89]
==> No binary for tar-1.34-327bdwia5bcspvnwzta73vxn6spw4vzx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-327bdwia5bcspvnwzta73vxn6spw4vzx
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 48.81s.  Build: 3.84s.  Install: 0.94s.  Post-install: 0.05s.  Total: 54.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-327bdwia5bcspvnwzta73vxn6spw4vzx
==> Installing libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr [37/89]
==> No binary for libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 11.93s.  Build: 1.61s.  Install: 0.84s.  Post-install: 0.04s.  Total: 15.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr
==> Installing bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm [38/89]
==> No binary for bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 41.10s.  Build: 1.95s.  Install: 1.62s.  Post-install: 0.09s.  Total: 45.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm
==> Installing perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr [39/89]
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
  Stage: 1.28s.  Configure: 1m 13.67s.  Build: 25.07s.  Install: 15.36s.  Post-install: 0.49s.  Total: 1m 55.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr
==> Installing gettext-0.22.4-brdvfsjszvurrpltyq4tivmcko7sjglx [40/89]
==> No binary for gettext-0.22.4-brdvfsjszvurrpltyq4tivmcko7sjglx found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-brdvfsjszvurrpltyq4tivmcko7sjglx
  Stage: 8.75s.  Autoreconf: 0.00s.  Configure: 2m 47.53s.  Build: 1m 57.48s.  Install: 28.10s.  Post-install: 0.38s.  Total: 5m 22.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-brdvfsjszvurrpltyq4tivmcko7sjglx
==> Installing libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v [41/89]
==> No binary for libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 8.16s.  Build: 1.23s.  Install: 0.36s.  Post-install: 0.02s.  Total: 10.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v
==> Installing openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij [42/89]
==> No binary for openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij
  Stage: 5.34s.  Install: 34.29s.  Post-install: 0.07s.  Total: 39.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij
==> Installing libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj [43/89]
==> No binary for libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 9.68s.  Build: 1.82s.  Install: 0.33s.  Post-install: 0.03s.  Total: 12.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj
==> Installing autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4 [44/89]
==> No binary for autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4 found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4
  Stage: 2.09s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.28s.  Install: 0.22s.  Post-install: 0.04s.  Total: 4.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4
==> Installing openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra [45/89]
==> No binary for openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra
  Stage: 2.56s.  Edit: 0.00s.  Build: 3m 11.90s.  Install: 2.88s.  Post-install: 0.12s.  Total: 3m 17.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra
==> Installing hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh [46/89]
==> No binary for hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 23.49s.  Build: 6.14s.  Install: 1.46s.  Post-install: 0.12s.  Total: 31.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh
==> Installing krb5-1.20.1-qd7oo4ggfxsxuqirfj6ltbjbsd627tnj [47/89]
==> No binary for krb5-1.20.1-qd7oo4ggfxsxuqirfj6ltbjbsd627tnj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-qd7oo4ggfxsxuqirfj6ltbjbsd627tnj
  Stage: 1.21s.  Autoreconf: 0.00s.  Configure: 28.60s.  Build: 17.58s.  Install: 2.30s.  Post-install: 0.07s.  Total: 49.89s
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
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 18.98s.  Build: 3.52s.  Install: 0.71s.  Post-install: 0.04s.  Total: 23.79s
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
  Stage: 3.29s.  Autoreconf: 0.00s.  Configure: 36.04s.  Build: 8.01s.  Install: 1.54s.  Post-install: 0.11s.  Total: 49.12s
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
  Stage: 1.81s.  Configure: 1m 2.65s.  Build: 18.97s.  Install: 10.50s.  Post-install: 1.47s.  Total: 1m 35.54s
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
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 3.43s.  Build: 0.41s.  Install: 0.29s.  Post-install: 0.05s.  Total: 4.79s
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
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 55.83s.  Build: 3.10s.  Install: 0.69s.  Post-install: 0.05s.  Total: 1m 1.00s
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
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 38.02s.  Build: 1m 5.63s.  Install: 6.58s.  Post-install: 0.11s.  Total: 1m 51.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-pg3kuakcl6kxlgqkuibeblm73rkkk6t4
==> Installing cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii [54/89]
==> No binary for cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii
  Stage: 2.20s.  Bootstrap: 1m 12.08s.  Build: 1m 10.18s.  Install: 1.63s.  Post-install: 0.56s.  Total: 2m 26.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii
==> Installing esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3 [55/89]
==> No binary for esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3
  Stage: 15.05s.  Install: 0.43s.  Post-install: 0.95s.  Total: 16.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3
==> Installing ninja-1.11.1-eayp7efhuaptw7t5f7ceqitjcmxebks6 [56/89]
==> No binary for ninja-1.11.1-eayp7efhuaptw7t5f7ceqitjcmxebks6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-eayp7efhuaptw7t5f7ceqitjcmxebks6
  Stage: 0.36s.  Configure: 20.05s.  Install: 0.02s.  Post-install: 0.04s.  Total: 20.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-eayp7efhuaptw7t5f7ceqitjcmxebks6
==> Installing py-pip-23.1.2-khaypqsvbtuctqhceh23qotyclhdj5w3 [57/89]
==> No binary for py-pip-23.1.2-khaypqsvbtuctqhceh23qotyclhdj5w3 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-khaypqsvbtuctqhceh23qotyclhdj5w3
  Stage: 0.82s.  Install: 2.27s.  Post-install: 0.20s.  Total: 3.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-khaypqsvbtuctqhceh23qotyclhdj5w3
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
  Stage: 0.25s.  Autoreconf: 4.19s.  Configure: 4.77s.  Build: 1.56s.  Install: 0.55s.  Post-install: 0.03s.  Total: 11.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-tbkzb3ggaorlw4l7vznjwunel5u5oqyv
==> Installing snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di [59/89]
==> No binary for snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di
  Stage: 0.29s.  Cmake: 3.99s.  Build: 1.21s.  Install: 0.09s.  Post-install: 0.03s.  Total: 5.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di
==> Installing arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx [60/89]
==> No binary for arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx
  Stage: 0.48s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.03s.  Total: 1.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx
==> Installing libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7 [61/89]
==> No binary for libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7
  Stage: 0.46s.  Cmake: 0.76s.  Build: 0.86s.  Install: 0.15s.  Post-install: 0.03s.  Total: 2.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7
==> Installing googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6 [62/89]
==> No binary for googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6
  Stage: 0.59s.  Cmake: 1.43s.  Build: 8.67s.  Install: 0.16s.  Post-install: 0.04s.  Total: 10.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6
==> Installing metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t [63/89]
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
  Stage: 0.44s.  Cmake: 1.06s.  Build: 1.60s.  Install: 0.19s.  Post-install: 0.03s.  Total: 3.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t
==> Installing jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk [64/89]
==> No binary for jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
  Stage: 0.36s.  Cmake: 1.49s.  Build: 1.94s.  Install: 0.10s.  Post-install: 0.03s.  Total: 4.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
==> Installing netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz [65/89]
==> No binary for netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz
  Stage: 0.94s.  Cmake: 5.56s.  Build: 32.46s.  Install: 1.09s.  Post-install: 0.05s.  Total: 40.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz
==> Installing py-setuptools-69.2.0-nmtch6k4rr7ma3eeewkhpooa7a6ox7az [66/89]
==> No binary for py-setuptools-69.2.0-nmtch6k4rr7ma3eeewkhpooa7a6ox7az found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-nmtch6k4rr7ma3eeewkhpooa7a6ox7az
  Stage: 0.75s.  Install: 0.81s.  Post-install: 0.11s.  Total: 1.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-nmtch6k4rr7ma3eeewkhpooa7a6ox7az
==> Installing py-wheel-0.41.2-uetolqheyi3s56qs3vy6toramwr34hxz [67/89]
==> No binary for py-wheel-0.41.2-uetolqheyi3s56qs3vy6toramwr34hxz found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-uetolqheyi3s56qs3vy6toramwr34hxz
  Stage: 0.64s.  Install: 0.49s.  Post-install: 0.04s.  Total: 1.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-uetolqheyi3s56qs3vy6toramwr34hxz
==> Installing openmpi-5.0.2-pzqevvr6srfbdfkimjcan543sj54k3w2 [68/89]
==> No binary for openmpi-5.0.2-pzqevvr6srfbdfkimjcan543sj54k3w2 found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.2.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-pzqevvr6srfbdfkimjcan543sj54k3w2
  Stage: 5.42s.  Autoreconf: 0.01s.  Configure: 2m 28.76s.  Build: 2m 24.21s.  Install: 25.71s.  Post-install: 0.50s.  Total: 5m 24.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-pzqevvr6srfbdfkimjcan543sj54k3w2
==> Installing c-blosc-1.21.5-2ujmihmetsfcagdz3ol5hwd3sztuhcno [69/89]
==> No binary for c-blosc-1.21.5-2ujmihmetsfcagdz3ol5hwd3sztuhcno found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-2ujmihmetsfcagdz3ol5hwd3sztuhcno
  Stage: 0.50s.  Cmake: 0.59s.  Build: 0.87s.  Install: 0.13s.  Post-install: 0.03s.  Total: 2.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-2ujmihmetsfcagdz3ol5hwd3sztuhcno
==> Installing Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh [70/89]
==> No binary for Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh
  Stage: 1.17s.  Autoreconf: 0.75s.  Configure: 7.15s.  Build: 13.98s.  Install: 0.26s.  Post-install: 0.04s.  Total: 23.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh
==> Installing py-cython-3.0.8-uvjp2ys4jsgbnf5rwvffx3u74n736jvd [71/89]
==> No binary for py-cython-3.0.8-uvjp2ys4jsgbnf5rwvffx3u74n736jvd found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-uvjp2ys4jsgbnf5rwvffx3u74n736jvd
  Stage: 0.97s.  Install: 2m 34.78s.  Post-install: 0.15s.  Total: 2m 36.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-uvjp2ys4jsgbnf5rwvffx3u74n736jvd
==> Installing py-flit-core-3.9.0-actracq7nbsnbwel6xegbvtuzotbzboh [72/89]
==> No binary for py-flit-core-3.9.0-actracq7nbsnbwel6xegbvtuzotbzboh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-actracq7nbsnbwel6xegbvtuzotbzboh
  Stage: 0.33s.  Install: 0.65s.  Post-install: 0.06s.  Total: 1.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-actracq7nbsnbwel6xegbvtuzotbzboh
==> Installing meson-1.3.2-rckl7uqhxqcvdswtkrjxjd3bsco7xfjs [73/89]
==> No binary for meson-1.3.2-rckl7uqhxqcvdswtkrjxjd3bsco7xfjs found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-rckl7uqhxqcvdswtkrjxjd3bsco7xfjs
  Stage: 2.09s.  Install: 1.58s.  Post-install: 0.11s.  Total: 3.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-rckl7uqhxqcvdswtkrjxjd3bsco7xfjs
==> Installing hdf5-1.12.2-ftcjwo2utfuv4hdlhx3uw7bi2vwlay7z [74/89]
==> No binary for hdf5-1.12.2-ftcjwo2utfuv4hdlhx3uw7bi2vwlay7z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ftcjwo2utfuv4hdlhx3uw7bi2vwlay7z
  Stage: 1.04s.  Cmake: 28.94s.  Build: 22.09s.  Install: 0.71s.  Post-install: 0.17s.  Total: 53.07s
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
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 31.15s.  Build: 35.14s.  Install: 1.62s.  Post-install: 0.06s.  Total: 1m 8.76s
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
  Stage: 0.48s.  Cmake: 0.83s.  Build: 1.58s.  Install: 0.17s.  Post-install: 0.04s.  Total: 3.25s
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
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 14.32s.  Build: 1m 47.12s.  Install: 1.06s.  Post-install: 0.05s.  Total: 2m 3.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby
==> Installing py-packaging-23.1-sbywe7abguj2aoaelr33wl4cxvgzkosl [78/89]
==> No binary for py-packaging-23.1-sbywe7abguj2aoaelr33wl4cxvgzkosl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-sbywe7abguj2aoaelr33wl4cxvgzkosl
  Stage: 0.36s.  Install: 0.69s.  Post-install: 0.04s.  Total: 1.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-sbywe7abguj2aoaelr33wl4cxvgzkosl
==> Installing matio-1.5.26-6x4pa5a3pvcmoyi7r6crhwkwdoxmplok [79/89]
==> No binary for matio-1.5.26-6x4pa5a3pvcmoyi7r6crhwkwdoxmplok found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-6x4pa5a3pvcmoyi7r6crhwkwdoxmplok
  Stage: 1.89s.  Autoreconf: 0.00s.  Configure: 10.69s.  Build: 15.35s.  Install: 0.35s.  Post-install: 0.05s.  Total: 28.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-6x4pa5a3pvcmoyi7r6crhwkwdoxmplok
==> Installing cgns-4.4.0-qip37w2kam6od2s3chk7frspgycusy5p [80/89]
==> No binary for cgns-4.4.0-qip37w2kam6od2s3chk7frspgycusy5p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-qip37w2kam6od2s3chk7frspgycusy5p
  Stage: 0.70s.  Cmake: 2.49s.  Build: 26.53s.  Install: 0.31s.  Post-install: 0.05s.  Total: 30.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qip37w2kam6od2s3chk7frspgycusy5p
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
  Stage: 1.41s.  Autoreconf: 0.00s.  Configure: 29.56s.  Build: 15.24s.  Install: 2.05s.  Post-install: 0.06s.  Total: 48.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-sj74bd3gcabdeyrssarhlcgopxgcwhw6
==> Installing py-pyproject-metadata-0.7.1-q32ic7kfpbi7othuif5d4tij4t6ehthn [82/89]
==> No binary for py-pyproject-metadata-0.7.1-q32ic7kfpbi7othuif5d4tij4t6ehthn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-q32ic7kfpbi7othuif5d4tij4t6ehthn
  Stage: 0.18s.  Install: 0.77s.  Post-install: 0.08s.  Total: 1.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-q32ic7kfpbi7othuif5d4tij4t6ehthn
==> Installing trilinos-15.0.0-k3agylvos2mp7ccani6rlbdqurtlljxk [83/89]
==> No binary for trilinos-15.0.0-k3agylvos2mp7ccani6rlbdqurtlljxk found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-k3agylvos2mp7ccani6rlbdqurtlljxk
  Stage: 32.32s.  Cmake: 18.60s.  Build: 11m 9.41s.  Install: 3.58s.  Post-install: 1.41s.  Total: 12m 6.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-k3agylvos2mp7ccani6rlbdqurtlljxk
==> Installing py-meson-python-0.15.0-gdbctgfazrt3waukkwodoltpdlvixrpd [84/89]
==> No binary for py-meson-python-0.15.0-gdbctgfazrt3waukkwodoltpdlvixrpd found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-gdbctgfazrt3waukkwodoltpdlvixrpd
  Stage: 0.90s.  Install: 1.20s.  Post-install: 0.04s.  Total: 2.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-gdbctgfazrt3waukkwodoltpdlvixrpd
==> Installing py-numpy-1.26.4-jcu4loyre6ikmpglirtk2vklxdgitrh5 [85/89]
==> No binary for py-numpy-1.26.4-jcu4loyre6ikmpglirtk2vklxdgitrh5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-jcu4loyre6ikmpglirtk2vklxdgitrh5
  Stage: 1.97s.  Install: 50.16s.  Post-install: 0.30s.  Total: 52.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-jcu4loyre6ikmpglirtk2vklxdgitrh5
==> Installing nlopt-2.7.1-i7pe2bl3py5cqwcpervq3trofj6adps7 [86/89]
==> No binary for nlopt-2.7.1-i7pe2bl3py5cqwcpervq3trofj6adps7 found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-i7pe2bl3py5cqwcpervq3trofj6adps7
  Stage: 1.95s.  Cmake: 4.62s.  Build: 7.84s.  Install: 0.18s.  Post-install: 0.05s.  Total: 14.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-i7pe2bl3py5cqwcpervq3trofj6adps7
==> Installing platoengine-develop-xiuvvvut32tnp5kxpzyfchcyhx2m74vo [87/89]
==> No binary for platoengine-develop-xiuvvvut32tnp5kxpzyfchcyhx2m74vo found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-xiuvvvut32tnp5kxpzyfchcyhx2m74vo/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-xiuvvvut32tnp5kxpzyfchcyhx2m74vo
  Stage: 0.00s.  Cmake: 3.97s.  Build: 1m 46.81s.  Install: 0.63s.  Post-install: 0.23s.  Total: 1m 51.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-xiuvvvut32tnp5kxpzyfchcyhx2m74vo
==> Installing platoanalyze-develop-kv3l3uht4jaic4x6elwwrrkbvdcgpsen [88/89]
==> No binary for platoanalyze-develop-kv3l3uht4jaic4x6elwwrrkbvdcgpsen found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-kv3l3uht4jaic4x6elwwrrkbvdcgpsen/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-kv3l3uht4jaic4x6elwwrrkbvdcgpsen
  Stage: 0.00s.  Cmake: 3.30s.  Build: 7m 9.91s.  Install: 0.88s.  Post-install: 0.29s.  Total: 7m 14.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-kv3l3uht4jaic4x6elwwrrkbvdcgpsen
==> Installing morphormtests-main-lxlmtlegk2u4bcvdiyzaecu4e7tu57lr [89/89]
==> No binary for morphormtests-main-lxlmtlegk2u4bcvdiyzaecu4e7tu57lr found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-lxlmtlegk2u4bcvdiyzaecu4e7tu57lr/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-lxlmtlegk2u4bcvdiyzaecu4e7tu57lr
  Stage: 0.00s.  Cmake: 0.85s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 1.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-lxlmtlegk2u4bcvdiyzaecu4e7tu57lr
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.06 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.60 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.60 sec*proc (1 test)
small    =   1.28 sec*proc (4 tests)

Total Test time (real) =  15.88 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/62 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.16 sec
      Start  2: runPlatoMainUnitTester
 2/62 Test  #2: runPlatoMainUnitTester ................................   Passed   14.34 sec
      Start  3: runPlatoOperationsUnitTester
 3/62 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.09 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/62 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/62 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/62 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.86 sec
      Start  7: Analyze_MassProp3D_MMA
 7/62 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  140.33 sec
      Start  8: Analyze_CompMin2D_OC
 8/62 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.88 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/62 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   38.62 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/62 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.69 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/62 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.21 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/62 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................***Failed   35.83 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/62 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.91 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/62 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  505.56 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/62 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  127.09 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/62 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  128.47 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/62 Test #17: Analyze_Helmholtz3D_Projection_OC .....................   Passed   16.47 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/62 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  277.41 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/62 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  159.39 sec
      Start 20: Analyze_Uncertain_Load_OC
20/62 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    0.39 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/62 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   34.58 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/62 Test #22: Analyze_Tmech_Opt_MMA .................................   Passed  857.71 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/62 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed    0.11 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/62 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    6.20 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/62 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   80.17 sec
      Start 26: Analyze_MultiScenario
26/62 Test #26: Analyze_MultiScenario .................................   Passed  160.89 sec
      Start 27: Analyze_ParallelESP_MMA
27/62 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.41 sec
      Start 28: Elastic_Tet4_timing
28/62 Test #28: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 29: Elastic_Tet4_regression
29/62 Test #29: Elastic_Tet4_regression ...............................   Passed    7.98 sec
      Start 30: Elastic_Tri3_timing
30/62 Test #30: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tri3_regression
31/62 Test #31: Elastic_Tri3_regression ...............................   Passed    0.23 sec
      Start 32: runBLASUnitTests
32/62 Test #32: runBLASUnitTests ......................................   Passed    0.19 sec
      Start 33: runPlatoMathHelpersUnitTests
33/62 Test #33: runPlatoMathHelpersUnitTests ..........................***Failed    0.24 sec
      Start 34: runCrsMatrixUtilsUnitTests
34/62 Test #34: runCrsMatrixUtilsUnitTests ............................   Passed    0.16 sec
      Start 35: runElementUnitTests
35/62 Test #35: runElementUnitTests ...................................   Passed    0.18 sec
      Start 36: runLinearMaterialModelUnitTests
36/62 Test #36: runLinearMaterialModelUnitTests .......................   Passed    0.16 sec
      Start 37: runMaterialBasisUnitTests
37/62 Test #37: runMaterialBasisUnitTests .............................   Passed    0.09 sec
      Start 38: runMeshMapUnitTests
38/62 Test #38: runMeshMapUnitTests ...................................***Failed    8.58 sec
      Start 39: runPlatoMaterialModelUnitTests
39/62 Test #39: runPlatoMaterialModelUnitTests ........................   Passed    0.14 sec
      Start 40: runPlatoMathTypesUnitTests
40/62 Test #40: runPlatoMathTypesUnitTests ............................   Passed    0.08 sec
      Start 41: runPlatoSpatialModelUnitTests
41/62 Test #41: runPlatoSpatialModelUnitTests .........................   Passed    0.20 sec
      Start 42: runReadDataUnitTests
42/62 Test #42: runReadDataUnitTests ..................................   Passed    0.18 sec
      Start 43: runTensorNormUnitTests
43/62 Test #43: runTensorNormUnitTests ................................   Passed    0.09 sec
      Start 44: runAugLagStressCriterionUnitTests
44/62 Test #44: runAugLagStressCriterionUnitTests .....................   Passed    0.28 sec
      Start 45: runAugLagStressUnitTests
45/62 Test #45: runAugLagStressUnitTests ..............................   Passed    0.22 sec
      Start 46: runCriterionStateResponseUnitTests
46/62 Test #46: runCriterionStateResponseUnitTests ....................   Passed    0.21 sec
      Start 47: runEllipticNitscheUnitTests
47/62 Test #47: runEllipticNitscheUnitTests ...........................   Passed    0.21 sec
      Start 48: runElastic_Tet10UnitTests
48/62 Test #48: runElastic_Tet10UnitTests .............................   Passed    0.21 sec
      Start 49: runElastostaticTotalLagrangianUnitTests
49/62 Test #49: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.19 sec
      Start 50: runElastostaticUnitTests
50/62 Test #50: runElastostaticUnitTests ..............................   Passed    0.22 sec
      Start 51: runElectroelasticUnitTests
51/62 Test #51: runElectroelasticUnitTests ............................   Passed    0.19 sec
      Start 52: runElectrostaticsUnitTests
52/62 Test #52: runElectrostaticsUnitTests ............................   Passed    0.21 sec
      Start 53: runElectroThermalUnitTests
53/62 Test #53: runElectroThermalUnitTests ............................   Passed    0.19 sec
      Start 54: runMultipointConstraintUnitTests
54/62 Test #54: runMultipointConstraintUnitTests ......................   Passed    0.18 sec
      Start 55: runSolutionFunctionUnitTests
55/62 Test #55: runSolutionFunctionUnitTests ..........................   Passed    0.18 sec
      Start 56: runSolverInterfaceUnitTests
56/62 Test #56: runSolverInterfaceUnitTests ...........................   Passed    0.26 sec
      Start 57: runThermoelasticUnitTests
57/62 Test #57: runThermoelasticUnitTests .............................   Passed    0.18 sec
      Start 58: runThermoelastostaticTotalLagrangianUnitTests
58/62 Test #58: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.20 sec
      Start 59: runThermostaticUnitTests
59/62 Test #59: runThermostaticUnitTests ..............................   Passed    0.21 sec
      Start 60: runVolumeAverageCriterionUnitTests
60/62 Test #60: runVolumeAverageCriterionUnitTests ....................   Passed    0.20 sec
      Start 61: runTachoSolverUnitTests
61/62 Test #61: runTachoSolverUnitTests ...............................   Passed    0.13 sec
      Start 62: runHelmholtzFilterUnitTests
62/62 Test #62: runHelmholtzFilterUnitTests ...........................   Passed    0.24 sec

89% tests passed, 7 tests failed out of 62

Label Time Summary:
large     = 554.88 sec*proc (3 tests)
medium    = 775.22 sec*proc (8 tests)
small     =  19.81 sec*proc (3 tests)

Total Test time (real) = 2683.32 sec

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
 -   3mhfxkf  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   evuxw65      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   3zbtfef      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  byeba4o          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  fottu4w          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  jp4dioo          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qk23iry              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gpef2pj          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  i7pe2bl          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  yezha3b              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qx45iu                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jcu4loy          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  uvjp2ys              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  nmtch6k                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  gdbctgf              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  rckl7uq                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  eayp7ef                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  2ywcj35                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  q32ic7k                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  sbywe7a                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  actracq                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  khaypqs              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  uetolqh              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-xwc6kxgp2bmaghm3syq2yhw576flrjaq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-tbkzb3ggaorlw4l7vznjwunel5u5oqyv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-2ujmihmetsfcagdz3ol5hwd3sztuhcno
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-327bdwia5bcspvnwzta73vxn6spw4vzx
==> Installing cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna [45/77]
==> No binary for cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna
  Stage: 52.73s.  Install: 1m 42.14s.  Post-install: 7.57s.  Total: 2m 42.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-yezha3b2u36abavecmps35iw5rylqt6i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-brdvfsjszvurrpltyq4tivmcko7sjglx
==> Installing hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi [52/77]
==> No binary for hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 24.52s.  Build: 6.09s.  Install: 1.45s.  Post-install: 0.12s.  Total: 32.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi
==> Installing kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk [53/77]
==> No binary for kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk
  Stage: 0.58s.  Install: 0.00s.  Post-install: 0.02s.  Total: 0.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-qd7oo4ggfxsxuqirfj6ltbjbsd627tnj
==> Installing pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl [57/77]
==> No binary for pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 38.30s.  Build: 1m 5.95s.  Install: 6.62s.  Post-install: 0.11s.  Total: 1m 51.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-vhqsjmvz5gg2hv5uwor5svteu5mihgyo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-4jo434bvvo4go25wkuzxn2e2rmi5m75l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-jcu4loyre6ikmpglirtk2vklxdgitrh5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3
==> Installing openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck [65/77]
==> No binary for openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ee/ee46ad8eeee2c3ff70772160bff877cbf38c330a0bc3b3ddc811648b3396698f.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck
  Stage: 4.10s.  Autoreconf: 0.01s.  Configure: 2m 29.51s.  Build: 2m 24.00s.  Install: 25.64s.  Post-install: 0.50s.  Total: 5m 24.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-i7pe2bl3py5cqwcpervq3trofj6adps7
==> Installing parallel-netcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv [67/77]
==> No binary for parallel-netcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 31.41s.  Build: 35.24s.  Install: 1.61s.  Post-install: 0.07s.  Total: 1m 8.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv
==> Installing amgx-2.3.0-3nvhuhdoddjzlrun74dkpxtlbhscbj3w [68/77]
==> No binary for amgx-2.3.0-3nvhuhdoddjzlrun74dkpxtlbhscbj3w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-3nvhuhdoddjzlrun74dkpxtlbhscbj3w
  Stage: 0.41s.  Cmake: 4.73s.  Build: 3m 33.88s.  Install: 1.42s.  Post-install: 0.69s.  Total: 3m 41.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-3nvhuhdoddjzlrun74dkpxtlbhscbj3w
==> Installing hdf5-1.12.2-ln27epveod27asd2jwgxd3yaj4mkjncw [69/77]
==> No binary for hdf5-1.12.2-ln27epveod27asd2jwgxd3yaj4mkjncw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ln27epveod27asd2jwgxd3yaj4mkjncw
  Stage: 0.35s.  Cmake: 29.18s.  Build: 22.37s.  Install: 0.73s.  Post-install: 0.17s.  Total: 52.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ln27epveod27asd2jwgxd3yaj4mkjncw
==> Installing parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx72 [70/77]
==> No binary for parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx72 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx72
  Stage: 0.13s.  Cmake: 0.88s.  Build: 1.57s.  Install: 0.17s.  Post-install: 0.04s.  Total: 2.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx72
==> Installing cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh [71/77]
==> No binary for cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh
  Stage: 0.08s.  Cmake: 2.58s.  Build: 26.72s.  Install: 0.31s.  Post-install: 0.05s.  Total: 29.89s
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
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 10.63s.  Build: 15.40s.  Install: 0.38s.  Post-install: 0.05s.  Total: 26.78s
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
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 30.10s.  Build: 15.48s.  Install: 2.01s.  Post-install: 0.06s.  Total: 48.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w
==> Installing trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel [74/77]
==> No binary for trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel
  Stage: 2.93s.  Cmake: 44.58s.  Build: 29m 12.59s.  Install: 4.77s.  Post-install: 1.77s.  Total: 30m 7.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel
==> Installing platoengine-develop-3zbtfef2vsr777tjsd3rngrgtnuggfhg [75/77]
==> No binary for platoengine-develop-3zbtfef2vsr777tjsd3rngrgtnuggfhg found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

9 errors found in build log:
     1556    [ 54%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGeneratorStagesOperationsUtilities.cpp.o
     1557    cd /projects/NT_Morph/engine/build/base/src/input_generator && /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin/mpic++ -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD
             _IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_
             ENABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MP
             I -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf5iu55c3/include 
             -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioor
             ybnqtozgx2tmpxtxu3hgobby/include -I/projects/NT_Morph/engine/base/
             src/dakota -I/projects/NT_Morph/engine/base/src/analyze -I/project
             s/NT_Morph/engine/base/src/optimize -I/projects/NT_Morph/engine/ba
             se/src/operations -I/projects/NT_Morph/engine/base/src/tools -I/pr
             ojects/NT_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/
             base/src/models -I/projects/NT_Morph/engine/base/src/data_layer -I
             /projects/NT_Morph/engine/base/src/input_generator -I/projects/NT_
             Morph/engine/base/src/Filters -I/projects/NT_Morph/engine/base/src
             /interface -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/pr
             ojects/NT_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLi
             brary -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             Agent -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             BoundedSupportFunction -I/projects/NT_Morph/engine/base/src/PlatoS
             ubproblemLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/e
             ngine/base/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph
             /engine/base/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morp
             h/engine/base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_
             Morph/engine/base/src/PlatoSubproblemLibrary/ParameterData -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/SpatialSearch
             ing -I/projects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/
             engine/apps/services/unittest -I/projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm
             5f7xbet2aykjhbft7nizfk/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             4xvwerhzfs54c3n6izfvhoffmikw4jel/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf
             -c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isystem 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5
             ap4t/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7wsggdr3gzq5y
             edvc5mhrmdx72/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6
             h3wq4doasgqwcxgg/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3
             -q7duibsmgkf2rckxxs4ntzwvfu3yuhdv/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-
             4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh/include -march=skylake-avx5
             12 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures-t
             his -arch=sm_86   -fPIC -fpermissive --expt-extended-lambda --expt
             -relaxed-constexpr -lgfortran  -fPIC -fpermissive --expt-extended-
             lambda --expt-relaxed-constexpr -lgfortran -march=skylake-avx512 -
             mtune=skylake-avx512 -extended-lambda -Wext-lambda-captures-this -
             arch=sm_86 -MD -MT base/src/input_generator/CMakeFiles/XMLGenerato
             r.dir/XMLGeneratorStagesOperationsUtilities.cpp.o -MF CMakeFiles/X
             MLGenerator.dir/XMLGeneratorStagesOperationsUtilities.cpp.o.d -o C
             MakeFiles/XMLGenerator.dir/XMLGeneratorStagesOperationsUtilities.c
             pp.o -c /projects/NT_Morph/engine/base/src/input_generator/XMLGene
             ratorStagesOperationsUtilities.cpp
     1558    [ 55%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/PSL_Test_Standardization.cpp.o
     1559    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DNDE
             BUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf
             5iu55c3/include -I/projects/NT_Morph/engine/apps -I/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt
             -3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby/include -I/projects/NT_Mo
             rph/engine/base/src/dakota -I/projects/NT_Morph/engine/base/src/an
             alyze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT
             _Morph/engine/base/src/operations -I/projects/NT_Morph/engine/base
             /src/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/
             NT_Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/s
             rc/data_layer -I/projects/NT_Morph/engine/base/src/input_generator
              -I/projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph
             /engine/base/src/interface -I/projects/NT_Morph/engine/base/src/ge
             ometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToP
             latoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/p
             rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Param
             eterData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/pr
             ojects/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph
             /engine/base/src/prune/main -I/projects/NT_Morph/engine/base/src/s
             upport_structure/main -I/projects/NT_Morph/engine/base/src/Decompo
             seMesh -I/projects/NT_Morph/engine/apps/services -I/projects/NT_Mo
             rph/engine/apps/services/proxy -I/projects/NT_Morph/engine/base/sr
             c/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/engine/base
             /src/PlatoSubproblemLibrary/AbstractInterface -I/projects/NT_Morph
             /engine/base/src/PlatoSubproblemLibrary/ActivationFunction -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLossFunct
             ion -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Da
             taOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/DecisionMetric -I/projects/NT_Morph/engine/base/src/PlatoSub
             problemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -
             I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Neighbo
             rsSearching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/SupervisedLearning -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/VectorKernel -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv
             6jf4cokra/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3
             do47c5pbzi5ap4t/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7w
             sggdr3gzq5yedvc5mhrmdx72/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rh
             ryxjjpl55n6h3wq4doasgqwcxgg/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-ne
             tcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6/incl
             ude -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda 
             -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt
             -extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fperm
             issive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT apps/services/unittest/C
             MakeFiles/PlatoMainUnitTester.dir/PSL_Test_Standardization.cpp.o -
             MF CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Standardization.cpp
             .o.d -o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Standardizatio
             n.cpp.o -c /projects/NT_Morph/engine/apps/services/unittest/PSL_Te
             st_Standardization.cpp
     1560    [ 56%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseBlock.c
             pp.o
     1561    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121L
             in-zn6kllmxq52fqorp2ia5v7bxf5iu55c3/include -I/projects/NT_Morph/e
             ngine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgob
             by/include -I/projects/NT_Morph/engine/base/src/dakota -I/projects
             /NT_Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base
             /src/optimize -I/projects/NT_Morph/engine/base/src/operations -I/p
             rojects/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine
             /base/src/proxy -I/projects/NT_Morph/engine/base/src/models -I/pro
             jects/NT_Morph/engine/base/src/data_layer -I/projects/NT_Morph/eng
             ine/base/src/input_generator -I/projects/NT_Morph/engine/base/src/
             Filters -I/projects/NT_Morph/engine/base/src/interface -I/projects
             /NT_Morph/engine/base/src/geometry/ESP -I/projects/NT_Morph/engine
             /base/src/EngineInterfaceToPlatoSubproblemLibrary -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/Agent -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/BoundedSupportFunction
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Discr
             eteGlobalOptimization -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Example -I/projects/NT_Morph/engine/base/src/Plato
             SubproblemLibrary/Filter -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/base/src/P
             latoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/base/src/
             PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/SpatialSearching -I/projects/NT_Mor
             ph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/services/u
             nittest -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
             /include -I/projects/NT_Morph/engine/base/src/input_generator/unit
             test/.. -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhof
             fmikw4jel/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqt
             rhuhsqzevtriwamvbtia6/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-md
             34sdfataz6iqb56mudpjl6yts2oj5w/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx
             72/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgq
             wcxgg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7duibsmgk
             f2rckxxs4ntzwvfu3yuhdv/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ocivr
             yne7fw6hxywal2e5s6hzulqfksh/include -march=skylake-avx512 -mtune=s
             kylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch=s
             m_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-co
             nstexpr -lgfortran  -fPIC -fpermissive --expt-extended-lambda --ex
             pt-relaxed-constexpr -lgfortran -Wno-unused-variable -Wno-write-st
             rings -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/input_gen
             erator/unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorParseBlock.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/XMLGeneratorParseBlock.cpp.o.d -o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/XMLGeneratorParseBlock.cpp.o -c /project
             s/NT_Morph/engine/base/src/input_generator/XMLGeneratorParseBlock.
             cpp
  >> 1562    /projects/NT_Morph/engine/base/src/input_generator/XMLGeneratorGra
             dBasedOptimizerOptions.cpp(53): error: the object has type qualifi
             ers that are not compatible with the member function "XMLGen::Opti
             mizationParameters::setValue"
     1563                object type is: const XMLGen::OptimizationParameters
     1564    
  >> 1565    /projects/NT_Morph/engine/base/src/input_generator/XMLGeneratorGra
             dBasedOptimizerOptions.cpp(54): error: the object has type qualifi
             ers that are not compatible with the member function "XMLGen::Opti
             mizationParameters::setValue"
     1566                object type is: const XMLGen::OptimizationParameters
     1567    
     1568    [ 56%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseLoads.c
             pp.o
     1569    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121L
             in-zn6kllmxq52fqorp2ia5v7bxf5iu55c3/include -I/projects/NT_Morph/e
             ngine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgob
             by/include -I/projects/NT_Morph/engine/base/src/dakota -I/projects
             /NT_Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base
             /src/optimize -I/projects/NT_Morph/engine/base/src/operations -I/p
             rojects/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine
             /base/src/proxy -I/projects/NT_Morph/engine/base/src/models -I/pro
             jects/NT_Morph/engine/base/src/data_layer -I/projects/NT_Morph/eng
             ine/base/src/input_generator -I/projects/NT_Morph/engine/base/src/
             Filters -I/projects/NT_Morph/engine/base/src/interface -I/projects
             /NT_Morph/engine/base/src/geometry/ESP -I/projects/NT_Morph/engine
             /base/src/EngineInterfaceToPlatoSubproblemLibrary -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/Agent -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/BoundedSupportFunction
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Discr
             eteGlobalOptimization -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Example -I/projects/NT_Morph/engine/base/src/Plato
             SubproblemLibrary/Filter -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/base/src/P
             latoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/base/src/
             PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/SpatialSearching -I/projects/NT_Mor
             ph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/services/u
             nittest -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
             /include -I/projects/NT_Morph/engine/base/src/input_generator/unit
             test/.. -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhof
             fmikw4jel/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqt
             rhuhsqzevtriwamvbtia6/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-md
             34sdfataz6iqb56mudpjl6yts2oj5w/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx
             72/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgq
             wcxgg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7duibsmgk
             f2rckxxs4ntzwvfu3yuhdv/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ocivr
             yne7fw6hxywal2e5s6hzulqfksh/include -march=skylake-avx512 -mtune=s
             kylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch=s
             m_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-co
             nstexpr -lgfortran  -fPIC -fpermissive --expt-extended-lambda --ex
             pt-relaxed-constexpr -lgfortran -Wno-unused-variable -Wno-write-st
             rings -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/input_gen
             erator/unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorParseLoads.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/XMLGeneratorParseLoads.cpp.o.d -o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/XMLGeneratorParseLoads.cpp.o -c /project
             s/NT_Morph/engine/base/src/input_generator/XMLGeneratorParseLoads.
             cpp
     1570    2 errors detected in the compilation of "/projects/NT_Morph/engine
             /base/src/input_generator/XMLGeneratorGradBasedOptimizerOptions.cp
             p".
     1571    [ 56%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/PSL_Test_Random.cpp.o
     1572    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DNDE
             BUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf
             5iu55c3/include -I/projects/NT_Morph/engine/apps -I/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt
             -3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby/include -I/projects/NT_Mo
             rph/engine/base/src/dakota -I/projects/NT_Morph/engine/base/src/an
             alyze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT
             _Morph/engine/base/src/operations -I/projects/NT_Morph/engine/base
             /src/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/
             NT_Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/s
             rc/data_layer -I/projects/NT_Morph/engine/base/src/input_generator
              -I/projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph
             /engine/base/src/interface -I/projects/NT_Morph/engine/base/src/ge
             ometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToP
             latoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/p
             rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Param
             eterData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/pr
             ojects/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph
             /engine/base/src/prune/main -I/projects/NT_Morph/engine/base/src/s
             upport_structure/main -I/projects/NT_Morph/engine/base/src/Decompo
             seMesh -I/projects/NT_Morph/engine/apps/services -I/projects/NT_Mo
             rph/engine/apps/services/proxy -I/projects/NT_Morph/engine/base/sr
             c/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/engine/base
             /src/PlatoSubproblemLibrary/AbstractInterface -I/projects/NT_Morph
             /engine/base/src/PlatoSubproblemLibrary/ActivationFunction -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLossFunct
             ion -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Da
             taOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/DecisionMetric -I/projects/NT_Morph/engine/base/src/PlatoSub
             problemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -
             I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Neighbo
             rsSearching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/SupervisedLearning -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/VectorKernel -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv
             6jf4cokra/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3
             do47c5pbzi5ap4t/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7w
             sggdr3gzq5yedvc5mhrmdx72/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rh
             ryxjjpl55n6h3wq4doasgqwcxgg/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-ne
             tcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6/incl
             ude -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda 
             -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt
             -extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fperm
             issive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT apps/services/unittest/C
             MakeFiles/PlatoMainUnitTester.dir/PSL_Test_Random.cpp.o -MF CMakeF
             iles/PlatoMainUnitTester.dir/PSL_Test_Random.cpp.o.d -o CMakeFiles
             /PlatoMainUnitTester.dir/PSL_Test_Random.cpp.o -c /projects/NT_Mor
             ph/engine/apps/services/unittest/PSL_Test_Random.cpp
  >> 1573    make[2]: *** [base/src/input_generator/CMakeFiles/XMLGenerator.dir
             /build.make:499: base/src/input_generator/CMakeFiles/XMLGenerator.
             dir/XMLGeneratorGradBasedOptimizerOptions.cpp.o] Error 1
     1574    make[2]: *** Waiting for unfinished jobs....
     1575    [ 56%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/PSL_Test_ParameterData.cpp.o
     1576    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DNDE
             BUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf
             5iu55c3/include -I/projects/NT_Morph/engine/apps -I/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt
             -3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby/include -I/projects/NT_Mo
             rph/engine/base/src/dakota -I/projects/NT_Morph/engine/base/src/an
             alyze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT
             _Morph/engine/base/src/operations -I/projects/NT_Morph/engine/base
             /src/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/
             NT_Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/s
             rc/data_layer -I/projects/NT_Morph/engine/base/src/input_generator
              -I/projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph
             /engine/base/src/interface -I/projects/NT_Morph/engine/base/src/ge
             ometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToP
             latoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/p
             rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Param
             eterData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/pr
             ojects/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph
             /engine/base/src/prune/main -I/projects/NT_Morph/engine/base/src/s
             upport_structure/main -I/projects/NT_Morph/engine/base/src/Decompo
             seMesh -I/projects/NT_Morph/engine/apps/services -I/projects/NT_Mo
             rph/engine/apps/services/proxy -I/projects/NT_Morph/engine/base/sr
             c/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/engine/base
             /src/PlatoSubproblemLibrary/AbstractInterface -I/projects/NT_Morph
             /engine/base/src/PlatoSubproblemLibrary/ActivationFunction -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLossFunct
             ion -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Da
             taOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/DecisionMetric -I/projects/NT_Morph/engine/base/src/PlatoSub
             problemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -
             I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Neighbo
             rsSearching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/SupervisedLearning -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/VectorKernel -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv
             6jf4cokra/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3
             do47c5pbzi5ap4t/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7w
             sggdr3gzq5yedvc5mhrmdx72/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rh
             ryxjjpl55n6h3wq4doasgqwcxgg/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-ne
             tcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6/incl
             ude -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda 
             -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt
             -extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fperm
             issive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT apps/services/unittest/C
             MakeFiles/PlatoMainUnitTester.dir/PSL_Test_ParameterData.cpp.o -MF
              CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_ParameterData.cpp.o.d
              -o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_ParameterData.cpp.
             o -c /projects/NT_Morph/engine/apps/services/unittest/PSL_Test_Par
             ameterData.cpp
     1577    [ 56%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseOutput.
             cpp.o
     1578    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121L
             in-zn6kllmxq52fqorp2ia5v7bxf5iu55c3/include -I/projects/NT_Morph/e
             ngine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgob
             by/include -I/projects/NT_Morph/engine/base/src/dakota -I/projects
             /NT_Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base
             /src/optimize -I/projects/NT_Morph/engine/base/src/operations -I/p
             rojects/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine
             /base/src/proxy -I/projects/NT_Morph/engine/base/src/models -I/pro
             jects/NT_Morph/engine/base/src/data_layer -I/projects/NT_Morph/eng
             ine/base/src/input_generator -I/projects/NT_Morph/engine/base/src/
             Filters -I/projects/NT_Morph/engine/base/src/interface -I/projects
             /NT_Morph/engine/base/src/geometry/ESP -I/projects/NT_Morph/engine
             /base/src/EngineInterfaceToPlatoSubproblemLibrary -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/Agent -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/BoundedSupportFunction
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Discr
             eteGlobalOptimization -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Example -I/projects/NT_Morph/engine/base/src/Plato
             SubproblemLibrary/Filter -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/base/src/P
             latoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/base/src/
             PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/SpatialSearching -I/projects/NT_Mor
             ph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/services/u
             nittest -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
             /include -I/projects/NT_Morph/engine/base/src/input_generator/unit
             test/.. -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhof
             fmikw4jel/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqt
             rhuhsqzevtriwamvbtia6/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-md
             34sdfataz6iqb56mudpjl6yts2oj5w/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx
             72/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgq
             wcxgg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7duibsmgk
             f2rckxxs4ntzwvfu3yuhdv/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ocivr
             yne7fw6hxywal2e5s6hzulqfksh/include -march=skylake-avx512 -mtune=s
             kylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch=s
             m_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-co
             nstexpr -lgfortran  -fPIC -fpermissive --expt-extended-lambda --ex
             pt-relaxed-constexpr -lgfortran -Wno-unused-variable -Wno-write-st
             rings -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/input_gen
             erator/unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorParseOutput.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/XMLGeneratorParseOutput.cpp.o.d -o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorParseOutput.cpp.o -c /proj
             ects/NT_Morph/engine/base/src/input_generator/XMLGeneratorParseOut
             put.cpp
     1579    [ 56%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorRunMetadata.
             cpp.o

     ...

     1604    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DNDE
             BUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf
             5iu55c3/include -I/projects/NT_Morph/engine/apps -I/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt
             -3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby/include -I/projects/NT_Mo
             rph/engine/base/src/dakota -I/projects/NT_Morph/engine/base/src/an
             alyze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT
             _Morph/engine/base/src/operations -I/projects/NT_Morph/engine/base
             /src/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/
             NT_Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/s
             rc/data_layer -I/projects/NT_Morph/engine/base/src/input_generator
              -I/projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph
             /engine/base/src/interface -I/projects/NT_Morph/engine/base/src/ge
             ometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToP
             latoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/p
             rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Param
             eterData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/pr
             ojects/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph
             /engine/base/src/prune/main -I/projects/NT_Morph/engine/base/src/s
             upport_structure/main -I/projects/NT_Morph/engine/base/src/Decompo
             seMesh -I/projects/NT_Morph/engine/apps/services -I/projects/NT_Mo
             rph/engine/apps/services/proxy -I/projects/NT_Morph/engine/base/sr
             c/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/engine/base
             /src/PlatoSubproblemLibrary/AbstractInterface -I/projects/NT_Morph
             /engine/base/src/PlatoSubproblemLibrary/ActivationFunction -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLossFunct
             ion -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Da
             taOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/DecisionMetric -I/projects/NT_Morph/engine/base/src/PlatoSub
             problemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -
             I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Neighbo
             rsSearching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/SupervisedLearning -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/VectorKernel -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv
             6jf4cokra/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3
             do47c5pbzi5ap4t/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7w
             sggdr3gzq5yedvc5mhrmdx72/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rh
             ryxjjpl55n6h3wq4doasgqwcxgg/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-ne
             tcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6/incl
             ude -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda 
             -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt
             -extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fperm
             issive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT apps/services/unittest/C
             MakeFiles/PlatoMainUnitTester.dir/PSL_Test_MpiWrapperInterface.cpp
             .o -MF CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_MpiWrapperInter
             face.cpp.o.d -o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_MpiWra
             pperInterface.cpp.o -c /projects/NT_Morph/engine/apps/services/uni
             ttest/PSL_Test_MpiWrapperInterface.cpp
     1605    [ 57%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/PSL_Test_MpiWrapperImplementation.cpp.o
     1606    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DNDE
             BUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf
             5iu55c3/include -I/projects/NT_Morph/engine/apps -I/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt
             -3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby/include -I/projects/NT_Mo
             rph/engine/base/src/dakota -I/projects/NT_Morph/engine/base/src/an
             alyze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT
             _Morph/engine/base/src/operations -I/projects/NT_Morph/engine/base
             /src/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/
             NT_Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/s
             rc/data_layer -I/projects/NT_Morph/engine/base/src/input_generator
              -I/projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph
             /engine/base/src/interface -I/projects/NT_Morph/engine/base/src/ge
             ometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToP
             latoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/p
             rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Param
             eterData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/pr
             ojects/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph
             /engine/base/src/prune/main -I/projects/NT_Morph/engine/base/src/s
             upport_structure/main -I/projects/NT_Morph/engine/base/src/Decompo
             seMesh -I/projects/NT_Morph/engine/apps/services -I/projects/NT_Mo
             rph/engine/apps/services/proxy -I/projects/NT_Morph/engine/base/sr
             c/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/engine/base
             /src/PlatoSubproblemLibrary/AbstractInterface -I/projects/NT_Morph
             /engine/base/src/PlatoSubproblemLibrary/ActivationFunction -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLossFunct
             ion -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Da
             taOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/DecisionMetric -I/projects/NT_Morph/engine/base/src/PlatoSub
             problemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -
             I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Neighbo
             rsSearching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/SupervisedLearning -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/VectorKernel -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv
             6jf4cokra/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3
             do47c5pbzi5ap4t/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7w
             sggdr3gzq5yedvc5mhrmdx72/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rh
             ryxjjpl55n6h3wq4doasgqwcxgg/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-ne
             tcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6/incl
             ude -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda 
             -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt
             -extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fperm
             issive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT apps/services/unittest/C
             MakeFiles/PlatoMainUnitTester.dir/PSL_Test_MpiWrapperImplementatio
             n.cpp.o -MF CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_MpiWrapper
             Implementation.cpp.o.d -o CMakeFiles/PlatoMainUnitTester.dir/PSL_T
             est_MpiWrapperImplementation.cpp.o -c /projects/NT_Morph/engine/ap
             ps/services/unittest/PSL_Test_MpiWrapperImplementation.cpp
     1607    [ 58%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParserUtilit
             ies.cpp.o
     1608    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121L
             in-zn6kllmxq52fqorp2ia5v7bxf5iu55c3/include -I/projects/NT_Morph/e
             ngine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgob
             by/include -I/projects/NT_Morph/engine/base/src/dakota -I/projects
             /NT_Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base
             /src/optimize -I/projects/NT_Morph/engine/base/src/operations -I/p
             rojects/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine
             /base/src/proxy -I/projects/NT_Morph/engine/base/src/models -I/pro
             jects/NT_Morph/engine/base/src/data_layer -I/projects/NT_Morph/eng
             ine/base/src/input_generator -I/projects/NT_Morph/engine/base/src/
             Filters -I/projects/NT_Morph/engine/base/src/interface -I/projects
             /NT_Morph/engine/base/src/geometry/ESP -I/projects/NT_Morph/engine
             /base/src/EngineInterfaceToPlatoSubproblemLibrary -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/Agent -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/BoundedSupportFunction
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Discr
             eteGlobalOptimization -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Example -I/projects/NT_Morph/engine/base/src/Plato
             SubproblemLibrary/Filter -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/base/src/P
             latoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/base/src/
             PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/SpatialSearching -I/projects/NT_Mor
             ph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/services/u
             nittest -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
             /include -I/projects/NT_Morph/engine/base/src/input_generator/unit
             test/.. -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhof
             fmikw4jel/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqt
             rhuhsqzevtriwamvbtia6/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-md
             34sdfataz6iqb56mudpjl6yts2oj5w/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx
             72/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgq
             wcxgg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7duibsmgk
             f2rckxxs4ntzwvfu3yuhdv/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ocivr
             yne7fw6hxywal2e5s6hzulqfksh/include -march=skylake-avx512 -mtune=s
             kylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch=s
             m_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-co
             nstexpr -lgfortran  -fPIC -fpermissive --expt-extended-lambda --ex
             pt-relaxed-constexpr -lgfortran -Wno-unused-variable -Wno-write-st
             rings -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/input_gen
             erator/unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorParserUtilities.cpp.o -MF CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/XMLGeneratorParserUtilities.cpp.o.d -o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParserUtilities.cp
             p.o -c /projects/NT_Morph/engine/base/src/input_generator/XMLGener
             atorParserUtilities.cpp
     1609    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
  >> 1610    make[1]: *** [CMakeFiles/Makefile2:1589: base/src/input_generator/
             CMakeFiles/XMLGenerator.dir/all] Error 2
     1611    make[1]: *** Waiting for unfinished jobs....
     1612    [ 59%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/PSL_Test_MeshScaleAgent.cpp.o
     1613    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DNDE
             BUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf
             5iu55c3/include -I/projects/NT_Morph/engine/apps -I/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt
             -3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby/include -I/projects/NT_Mo
             rph/engine/base/src/dakota -I/projects/NT_Morph/engine/base/src/an
             alyze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT
             _Morph/engine/base/src/operations -I/projects/NT_Morph/engine/base
             /src/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/
             NT_Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/s
             rc/data_layer -I/projects/NT_Morph/engine/base/src/input_generator
              -I/projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph
             /engine/base/src/interface -I/projects/NT_Morph/engine/base/src/ge
             ometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToP
             latoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/p
             rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Param
             eterData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/pr
             ojects/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph
             /engine/base/src/prune/main -I/projects/NT_Morph/engine/base/src/s
             upport_structure/main -I/projects/NT_Morph/engine/base/src/Decompo
             seMesh -I/projects/NT_Morph/engine/apps/services -I/projects/NT_Mo
             rph/engine/apps/services/proxy -I/projects/NT_Morph/engine/base/sr
             c/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/engine/base
             /src/PlatoSubproblemLibrary/AbstractInterface -I/projects/NT_Morph
             /engine/base/src/PlatoSubproblemLibrary/ActivationFunction -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLossFunct
             ion -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Da
             taOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/DecisionMetric -I/projects/NT_Morph/engine/base/src/PlatoSub
             problemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -
             I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Neighbo
             rsSearching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/SupervisedLearning -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/VectorKernel -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv
             6jf4cokra/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3
             do47c5pbzi5ap4t/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7w
             sggdr3gzq5yedvc5mhrmdx72/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rh
             ryxjjpl55n6h3wq4doasgqwcxgg/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-ne
             tcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6/incl
             ude -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda 
             -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt
             -extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fperm
             issive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT apps/services/unittest/C
             MakeFiles/PlatoMainUnitTester.dir/PSL_Test_MeshScaleAgent.cpp.o -M
             F CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_MeshScaleAgent.cpp.o
             .d -o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_MeshScaleAgent.c
             pp.o -c /projects/NT_Morph/engine/apps/services/unittest/PSL_Test_
             MeshScaleAgent.cpp
     1614    [ 59%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/PSL_Test_Mesh.cpp.o
     1615    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DNDE
             BUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/esp-121Lin-zn6kllmxq52fqorp2ia5v7bxf
             5iu55c3/include -I/projects/NT_Morph/engine/apps -I/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt
             -3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby/include -I/projects/NT_Mo
             rph/engine/base/src/dakota -I/projects/NT_Morph/engine/base/src/an
             alyze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT
             _Morph/engine/base/src/operations -I/projects/NT_Morph/engine/base
             /src/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/
             NT_Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/s
             rc/data_layer -I/projects/NT_Morph/engine/base/src/input_generator
              -I/projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph
             /engine/base/src/interface -I/projects/NT_Morph/engine/base/src/ge
             ometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToP
             latoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/p
             rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Param
             eterData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/pr
             ojects/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph
             /engine/base/src/prune/main -I/projects/NT_Morph/engine/base/src/s
             upport_structure/main -I/projects/NT_Morph/engine/base/src/Decompo
             seMesh -I/projects/NT_Morph/engine/apps/services -I/projects/NT_Mo
             rph/engine/apps/services/proxy -I/projects/NT_Morph/engine/base/sr
             c/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/engine/base
             /src/PlatoSubproblemLibrary/AbstractInterface -I/projects/NT_Morph
             /engine/base/src/PlatoSubproblemLibrary/ActivationFunction -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLossFunct
             ion -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Da
             taOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/DecisionMetric -I/projects/NT_Morph/engine/base/src/PlatoSub
             problemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -
             I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Neighbo
             rsSearching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/SupervisedLearning -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/VectorKernel -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv
             6jf4cokra/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3
             do47c5pbzi5ap4t/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7w
             sggdr3gzq5yedvc5mhrmdx72/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rh
             ryxjjpl55n6h3wq4doasgqwcxgg/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-ne
             tcdf-1.12.3-q7duibsmgkf2rckxxs4ntzwvfu3yuhdv/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6/incl
             ude -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda 
             -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt
             -extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fperm
             issive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT apps/services/unittest/C
             MakeFiles/PlatoMainUnitTester.dir/PSL_Test_Mesh.cpp.o -MF CMakeFil
             es/PlatoMainUnitTester.dir/PSL_Test_Mesh.cpp.o.d -o CMakeFiles/Pla
             toMainUnitTester.dir/PSL_Test_Mesh.cpp.o -c /projects/NT_Morph/eng
             ine/apps/services/unittest/PSL_Test_Mesh.cpp
     1616    [ 59%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseConstra
             int.cpp.o

     ...

     1688    [ 64%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorInterfaceFil
             eUtilities.cpp.o
     1689    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121L
             in-zn6kllmxq52fqorp2ia5v7bxf5iu55c3/include -I/projects/NT_Morph/e
             ngine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgob
             by/include -I/projects/NT_Morph/engine/base/src/dakota -I/projects
             /NT_Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base
             /src/optimize -I/projects/NT_Morph/engine/base/src/operations -I/p
             rojects/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine
             /base/src/proxy -I/projects/NT_Morph/engine/base/src/models -I/pro
             jects/NT_Morph/engine/base/src/data_layer -I/projects/NT_Morph/eng
             ine/base/src/input_generator -I/projects/NT_Morph/engine/base/src/
             Filters -I/projects/NT_Morph/engine/base/src/interface -I/projects
             /NT_Morph/engine/base/src/geometry/ESP -I/projects/NT_Morph/engine
             /base/src/EngineInterfaceToPlatoSubproblemLibrary -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/Agent -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/BoundedSupportFunction
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Discr
             eteGlobalOptimization -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Example -I/projects/NT_Morph/engine/base/src/Plato
             SubproblemLibrary/Filter -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/base/src/P
             latoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/base/src/
             PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/SpatialSearching -I/projects/NT_Mor
             ph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/services/u
             nittest -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
             /include -I/projects/NT_Morph/engine/base/src/input_generator/unit
             test/.. -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhof
             fmikw4jel/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqt
             rhuhsqzevtriwamvbtia6/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-md
             34sdfataz6iqb56mudpjl6yts2oj5w/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx
             72/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgq
             wcxgg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7duibsmgk
             f2rckxxs4ntzwvfu3yuhdv/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ocivr
             yne7fw6hxywal2e5s6hzulqfksh/include -march=skylake-avx512 -mtune=s
             kylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch=s
             m_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-co
             nstexpr -lgfortran  -fPIC -fpermissive --expt-extended-lambda --ex
             pt-relaxed-constexpr -lgfortran -Wno-unused-variable -Wno-write-st
             rings -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/input_gen
             erator/unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorInterfaceFileUtilities.cpp.o -MF CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/__/XMLGeneratorInterfaceFileUtilities.cpp.o.d 
             -o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorInte
             rfaceFileUtilities.cpp.o -c /projects/NT_Morph/engine/base/src/inp
             ut_generator/XMLGeneratorInterfaceFileUtilities.cpp
     1690    [ 64%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorGradBasedOpt
             imizerOptions.cpp.o
     1691    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121L
             in-zn6kllmxq52fqorp2ia5v7bxf5iu55c3/include -I/projects/NT_Morph/e
             ngine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgob
             by/include -I/projects/NT_Morph/engine/base/src/dakota -I/projects
             /NT_Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base
             /src/optimize -I/projects/NT_Morph/engine/base/src/operations -I/p
             rojects/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine
             /base/src/proxy -I/projects/NT_Morph/engine/base/src/models -I/pro
             jects/NT_Morph/engine/base/src/data_layer -I/projects/NT_Morph/eng
             ine/base/src/input_generator -I/projects/NT_Morph/engine/base/src/
             Filters -I/projects/NT_Morph/engine/base/src/interface -I/projects
             /NT_Morph/engine/base/src/geometry/ESP -I/projects/NT_Morph/engine
             /base/src/EngineInterfaceToPlatoSubproblemLibrary -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/Agent -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/BoundedSupportFunction
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Discr
             eteGlobalOptimization -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Example -I/projects/NT_Morph/engine/base/src/Plato
             SubproblemLibrary/Filter -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/base/src/P
             latoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/base/src/
             PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/SpatialSearching -I/projects/NT_Mor
             ph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/services/u
             nittest -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
             /include -I/projects/NT_Morph/engine/base/src/input_generator/unit
             test/.. -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhof
             fmikw4jel/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqt
             rhuhsqzevtriwamvbtia6/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-md
             34sdfataz6iqb56mudpjl6yts2oj5w/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx
             72/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgq
             wcxgg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7duibsmgk
             f2rckxxs4ntzwvfu3yuhdv/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ocivr
             yne7fw6hxywal2e5s6hzulqfksh/include -march=skylake-avx512 -mtune=s
             kylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch=s
             m_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-co
             nstexpr -lgfortran  -fPIC -fpermissive --expt-extended-lambda --ex
             pt-relaxed-constexpr -lgfortran -Wno-unused-variable -Wno-write-st
             rings -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/input_gen
             erator/unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorGradBasedOptimizerOptions.cpp.o -MF CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/XMLGeneratorGradBasedOptimizerOptions.cp
             p.o.d -o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenerat
             orGradBasedOptimizerOptions.cpp.o -c /projects/NT_Morph/engine/bas
             e/src/input_generator/XMLGeneratorGradBasedOptimizerOptions.cpp
     1692    [ 64%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorStagesOperat
             ionsUtilities.cpp.o
     1693    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121L
             in-zn6kllmxq52fqorp2ia5v7bxf5iu55c3/include -I/projects/NT_Morph/e
             ngine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgob
             by/include -I/projects/NT_Morph/engine/base/src/dakota -I/projects
             /NT_Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base
             /src/optimize -I/projects/NT_Morph/engine/base/src/operations -I/p
             rojects/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine
             /base/src/proxy -I/projects/NT_Morph/engine/base/src/models -I/pro
             jects/NT_Morph/engine/base/src/data_layer -I/projects/NT_Morph/eng
             ine/base/src/input_generator -I/projects/NT_Morph/engine/base/src/
             Filters -I/projects/NT_Morph/engine/base/src/interface -I/projects
             /NT_Morph/engine/base/src/geometry/ESP -I/projects/NT_Morph/engine
             /base/src/EngineInterfaceToPlatoSubproblemLibrary -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/Agent -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/BoundedSupportFunction
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Discr
             eteGlobalOptimization -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/Example -I/projects/NT_Morph/engine/base/src/Plato
             SubproblemLibrary/Filter -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/base/src/P
             latoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/base/src/
             PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/SpatialSearching -I/projects/NT_Mor
             ph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/services/u
             nittest -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
             /include -I/projects/NT_Morph/engine/base/src/input_generator/unit
             test/.. -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhof
             fmikw4jel/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqt
             rhuhsqzevtriwamvbtia6/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-md
             34sdfataz6iqb56mudpjl6yts2oj5w/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx
             72/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgq
             wcxgg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7duibsmgk
             f2rckxxs4ntzwvfu3yuhdv/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ocivr
             yne7fw6hxywal2e5s6hzulqfksh/include -march=skylake-avx512 -mtune=s
             kylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch=s
             m_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-co
             nstexpr -lgfortran  -fPIC -fpermissive --expt-extended-lambda --ex
             pt-relaxed-constexpr -lgfortran -Wno-unused-variable -Wno-write-st
             rings -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda
              -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/input_gen
             erator/unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorStagesOperationsUtilities.cpp.o -MF CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/XMLGeneratorStagesOperationsUtilities.cp
             p.o.d -o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenerat
             orStagesOperationsUtilities.cpp.o -c /projects/NT_Morph/engine/bas
             e/src/input_generator/XMLGeneratorStagesOperationsUtilities.cpp
  >> 1694    /projects/NT_Morph/engine/base/src/input_generator/XMLGeneratorGra
             dBasedOptimizerOptions.cpp(53): error: the object has type qualifi
             ers that are not compatible with the member function "XMLGen::Opti
             mizationParameters::setValue"
     1695                object type is: const XMLGen::OptimizationParameters
     1696    
  >> 1697    /projects/NT_Morph/engine/base/src/input_generator/XMLGeneratorGra
             dBasedOptimizerOptions.cpp(54): error: the object has type qualifi
             ers that are not compatible with the member function "XMLGen::Opti
             mizationParameters::setValue"
     1698                object type is: const XMLGen::OptimizationParameters
     1699    
     1700    2 errors detected in the compilation of "/projects/NT_Morph/engine
             /base/src/input_generator/XMLGeneratorGradBasedOptimizerOptions.cp
             p".
  >> 1701    make[2]: *** [base/src/input_generator/unittest/CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/build.make:849: base/src/input_generator
             /unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torGradBasedOptimizerOptions.cpp.o] Error 1
     1702    make[2]: *** Waiting for unfinished jobs....
     1703    [ 64%] Linking CXX executable PlatoMainUnitTester
     1704    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii/bin/cmake -E cm
             ake_link_script CMakeFiles/PlatoMainUnitTester.dir/link.txt --verb
             ose=1
     1705    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.2-raoxbau7yokzolvgxhvxjrobgm2xzsck/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt-
             extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fpermi
             ssive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -
             DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 -ar
             ch=sm_86 CMakeFiles/PlatoMainUnitTester.dir/UnitMain.cpp.o CMakeFi
             les/PlatoMainUnitTester.dir/parse_unit_test.cpp.o CMakeFiles/Plato
             MainUnitTester.dir/Plato_StkMeshUtils.cpp.o CMakeFiles/PlatoMainUn
             itTester.dir/Plato_PlatoProxyApp.cpp.o CMakeFiles/PlatoMainUnitTes
             ter.dir/Plato_PhysicsProxyApp.cpp.o CMakeFiles/PlatoMainUnitTester
             .dir/Plato_StructuralTopologyOptimizationProxyGoldResults.cpp.o CM
             akeFiles/PlatoMainUnitTester.dir/Plato_Test_GradFreeCriteria.cpp.o
              CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_ParticleSwarm.cpp.o
              CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_Proxy.cpp.o CMakeFi
             les/PlatoMainUnitTester.dir/Plato_Test_Hessian.cpp.o CMakeFiles/Pl
             atoMainUnitTester.dir/Plato_Test_SimpleRocket.cpp.o CMakeFiles/Pla
             toMainUnitTester.dir/Plato_Test_KokkosAlgebra.cpp.o CMakeFiles/Pla
             toMainUnitTester.dir/Plato_Test_InputData.cpp.o CMakeFiles/PlatoMa
             inUnitTester.dir/Plato_Test_LinearAlgebra.cpp.o CMakeFiles/PlatoMa
             inUnitTester.dir/Plato_Test_OptimizersIO.cpp.o CMakeFiles/PlatoMai
             nUnitTester.dir/Plato_Test_OptimalityCriteria.cpp.o CMakeFiles/Pla
             toMainUnitTester.dir/Plato_Test_DataFactory.cpp.o CMakeFiles/Plato
             MainUnitTester.dir/Plato_Test_KelleySachsBounds.cpp.o CMakeFiles/P
             latoMainUnitTester.dir/Plato_Test_AugmentedLagrangian.cpp.o CMakeF
             iles/PlatoMainUnitTester.dir/Plato_Test_UnconstrainedMethodMovingA
             symptotes.cpp.o CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_Boun
             ds.cpp.o CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_SimpleTopOp
             t.cpp.o CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_Statistics.c
             pp.o CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_OptimizationTes
             tFunctions.cpp.o CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_Vec
             tor3DVariations.cpp.o CMakeFiles/PlatoMainUnitTester.dir/Plato_Tes
             t_UniqueCounter.cpp.o CMakeFiles/PlatoMainUnitTester.dir/Plato_Tes
             t_SimpleRocketOptimization.cpp.o CMakeFiles/PlatoMainUnitTester.di
             r/Plato_Test_UncertainLoadGeneratorXML.cpp.o CMakeFiles/PlatoMainU
             nitTester.dir/Plato_Test_UncertainMaterial.cpp.o CMakeFiles/PlatoM
             ainUnitTester.dir/Plato_Test_Srom.cpp.o CMakeFiles/PlatoMainUnitTe
             ster.dir/Plato_Test_LocalStatisticsOperations.cpp.o CMakeFiles/Pla
             toMainUnitTester.dir/Plato_Test_MethodMovingAsymptotes.cpp.o CMake
             Files/PlatoMainUnitTester.dir/Plato_Test_WriteParameterStudyData.c
             pp.o CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_FreeFunctions.c
             pp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Triangle.cpp.o CM
             akeFiles/PlatoMainUnitTester.dir/PSL_Test_OverhangFilter.cpp.o CMa
             keFiles/PlatoMainUnitTester.dir/PSL_Test_KernelThenHeavisideFilter
             .cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Standardization
             .cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Random.cpp.o CM
             akeFiles/PlatoMainUnitTester.dir/PSL_Test_ParameterData.cpp.o CMak
             eFiles/PlatoMainUnitTester.dir/PSL_Test_ParallelExchanger.cpp.o CM
             akeFiles/PlatoMainUnitTester.dir/PSL_Test_NearestNeighborSearches.
             cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_MpiWrapperInterf
             ace.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_MpiWrapperIm
             plementation.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Mes
             hScaleAgent.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Mesh
             .cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_KernelFilter.cp
             p.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_GradientCheck.cpp.
             o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_GlobalUtilities.cpp.
             o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_FreeHelpers.cpp.o CM
             akeFiles/PlatoMainUnitTester.dir/PSL_Test_FixedRadiusNearestNeighb
             orsSearches.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Dens
             eMatrixImplementation.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL
             _Test_DenseMatrixBuilder.cpp.o CMakeFiles/PlatoMainUnitTester.dir/
             PSL_Test_ConjugateGradient.cpp.o CMakeFiles/PlatoMainUnitTester.di
             r/PSL_Test_CompressedRowSparseMatrixImplementation.cpp.o CMakeFile
             s/PlatoMainUnitTester.dir/PSL_Test_CompressedRowSparseMatrixBuilde
             r.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_BoundingBoxSea
             rches.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_BoundingBo
             xMortonHierarchy.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test
             _BoundingBox.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Bas
             icDiscreteObjective.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_T
             est_BasicDenseVectorOperations.cpp.o CMakeFiles/PlatoMainUnitTeste
             r.dir/PSL_Test_AbstractAuthority.cpp.o CMakeFiles/PlatoMainUnitTes
             ter.dir/PSL_Test_Point.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PS
             L_Test_Vector.cpp.o CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_
             TimersTree.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Ortho
             gonalGridUtilities.cpp.o CMakeFiles/PlatoMainUnitTester.dir/PSL_Te
             st_RegularHex8.cpp.o -o PlatoMainUnitTester  -Wl,-rpath,/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
             1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib:/projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib:/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ociv
             ryne7fw6hxywal2e5s6hzulqfksh/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-md34sdfa
             taz6iqb56mudpjl6yts2oj5w/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7du
             ibsmgkf2rckxxs4ntzwvfu3yuhdv/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cvjsuo7w
             sggdr3gzq5yedvc5mhrmdx72/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6b
             x3do47c5pbzi5ap4t/lib:/projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doas
             gqwcxgg/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4c
             okra/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi/li
             b:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvbtia6/lib
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::: ../libPlatoApp.a /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tm
             pxtxu3hgobby/lib/libipopt.so ../../../base/src/tools/libPlatoParse
             r.a ../../../base/src/tools/libPlatoExceptions.a ../../../base/src
             /tools/libPlatoConsole.a ../../../base/src/analyze/libPlatoAnalyze
             .a ../../../base/src/data_layer/libPlatoDataLayer.a ../../../base/
             src/Filters/libPlatoFilters.a ../../../base/src/interface/libPlato
             Interface.a ../../../base/src/models/libPlatoPenaltyModels.a ../..
             /../base/src/optimize/libPlatoOptimizer.a ../../../base/src/proxy/
             libPlatoProxy.a ../../../base/src/PlatoSubproblemLibrary/Agent/lib
             PlatoPSLAgent.a ../../../base/src/PlatoSubproblemLibraryInterface/
             libPlatoPlatoKernelLibraryInterface.a ../../../base/src/PlatoSubpr
             oblemLibrary/SpatialSearching/libPlatoPSLSpatialSearching.a ../../
             ../base/src/PlatoSubproblemLibrary/AbstractInterface/libPlatoPSLAb
             stractInterface.a ../../../base/src/PlatoSubproblemLibrary/Bounded
             SupportFunction/libPlatoPSLBoundedSupportFunction.a ../../../base/
             src/PlatoSubproblemLibrary/DiscreteGlobalOptimization/libPlatoPSLD
             iscreteGlobalOptimization.a ../../../base/src/PlatoSubproblemLibra
             ry/Example/libPlatoPSLExample.a ../../../base/src/PlatoSubproblemL
             ibrary/Filter/libPlatoPSLFilter.a ../../../base/src/PlatoSubproble
             mLibrary/Geometry/libPlatoPSLGeometry.a ../../../base/src/PlatoSub
             problemLibrary/Helper/libPlatoPSLHelper.a ../../../base/src/PlatoS
             ubproblemLibrary/ParameterData/libPlatoPSLParameterData.a ../../..
             /base/src/operations/libPlatoOperations.a ../../../base/src/operat
             ions/libPlatoOperations.a ../../../base/src/prune/main/libPrune.a 
             ../../../base/src/geometry/ESP/libPlatoGeometryESP.a ../../../base
             /src/geometry/ESP/libPlatoGeometryESP.a ../../../base/src/support_
             structure/main/libSupportStructureLib.a ../../../base/src/Decompos
             eMesh/libPlatoDecomposeMesh.a ../../../base/src/DecomposeMesh/libP
             latoDecomposeMesh.a /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxt
             xu3hgobby/lib/libipopt.so ../../../base/src/tools/libPlatoParser.a
              ../../../base/src/tools/libPlatoExceptions.a ../../../base/src/to
             ols/libPlatoConsole.a ../../../base/src/analyze/libPlatoAnalyze.a 
             ../../../base/src/data_layer/libPlatoDataLayer.a ../../../base/src
             /Filters/libPlatoFilters.a ../../../base/src/interface/libPlatoInt
             erface.a ../../../base/src/models/libPlatoPenaltyModels.a ../../..
             /base/src/optimize/libPlatoOptimizer.a ../../../base/src/proxy/lib
             PlatoProxy.a ../../../base/src/PlatoSubproblemLibrary/Agent/libPla
             toPSLAgent.a ../../../base/src/PlatoSubproblemLibraryInterface/lib
             PlatoPlatoKernelLibraryInterface.a ../../../base/src/PlatoSubprobl
             emLibrary/SpatialSearching/libPlatoPSLSpatialSearching.a ../../../
             base/src/PlatoSubproblemLibrary/AbstractInterface/libPlatoPSLAbstr
             actInterface.a ../../../base/src/PlatoSubproblemLibrary/BoundedSup
             portFunction/libPlatoPSLBoundedSupportFunction.a ../../../base/src
             /PlatoSubproblemLibrary/DiscreteGlobalOptimization/libPlatoPSLDisc
             reteGlobalOptimization.a ../../../base/src/PlatoSubproblemLibrary/
             Example/libPlatoPSLExample.a ../../../base/src/PlatoSubproblemLibr
             ary/Filter/libPlatoPSLFilter.a ../../../base/src/PlatoSubproblemLi
             brary/Geometry/libPlatoPSLGeometry.a ../../../base/src/PlatoSubpro
             blemLibrary/Helper/libPlatoPSLHelper.a ../../../base/src/PlatoSubp
             roblemLibrary/ParameterData/libPlatoPSLParameterData.a ../../../ba
             se/src/operations/libPlatoOperations.a ../../../base/src/operation
             s/libPlatoOperations.a ../../../base/src/prune/main/libPrune.a ../
             ../../base/src/geometry/ESP/libPlatoGeometryESP.a ../../../base/sr
             c/geometry/ESP/libPlatoGeometryESP.a ../../../base/src/support_str
             ucture/main/libSupportStructureLib.a ../../../base/src/DecomposeMe
             sh/libPlatoDecomposeMesh.a ../../../base/src/DecomposeMesh/libPlat
             oDecomposeMesh.a ../../../base/src/Filters/libPlatoFilters.a ../..
             /../base/src/data_layer/libPlatoDataLayer.a ../../../base/src/tool
             s/libPlatoParser.a ../../../base/src/tools/libPlatoExceptions.a ..
             /../../base/src/tools/libPlatoConsole.a /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4
             dioorybnqtozgx2tmpxtxu3hgobby/lib/libipopt.so ../../../base/src/an
             alyze/libPlatoAnalyze.a ../libPlatoApp.a /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-by
             eba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_serialization.so.1.84.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/l
             ibmuelu-adapters.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n
             6izfvhoffmikw4jel/lib/libmuelu.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4
             xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libpercept.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libstk_emend.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/
             lib/libstk_balance_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzf
             s54c3n6izfvhoffmikw4jel/lib/libstk_tools_lib.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libstk_transfer_
             utils_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvho
             ffmikw4jel/lib/libstk_io_util.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4x
             vwerhzfs54c3n6izfvhoffmikw4jel/lib/libstk_io.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libstk_mesh_base
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4je
             l/lib/libstk_transfer.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs
             54c3n6izfvhoffmikw4jel/lib/libstk_search.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libstk_topology.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib
             /libstk_expreval.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n
             6izfvhoffmikw4jel/lib/libstk_math.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libstk_coupling.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libstk
             _util_command_line.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c
             3n6izfvhoffmikw4jel/lib/libstk_util_diag.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libstk_util_registry
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4je
             l/lib/libstk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs
             54c3n6izfvhoffmikw4jel/lib/libstk_util_parallel.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libstk_util_u
             til.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw
             4jel/lib/libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs
             54c3n6izfvhoffmikw4jel/lib/libintrepid.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libifpack2.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libana
             sazitpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvh
             offmikw4jel/lib/libModeLaplace.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4
             xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libanasaziepetra.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libanasa
             zi.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4
             jel/lib/libmapvarlib.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs5
             4c3n6izfvhoffmikw4jel/lib/libsuplib_cpp.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libsuplib_c.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libs
             uplib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmi
             kw4jel/lib/libsupes.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54
             c3n6izfvhoffmikw4jel/lib/libaprepro_lib.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libchaco.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libio_i
             nfo_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoff
             mikw4jel/lib/libIonit.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs
             54c3n6izfvhoffmikw4jel/lib/libIotr.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libIohb.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libIogs.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/
             libIotm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoff
             mikw4jel/lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs5
             4c3n6izfvhoffmikw4jel/lib/libIovs.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libIonull.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libIocgns.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/l
             ib/libIopg.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvh
             offmikw4jel/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwer
             hzfs54c3n6izfvhoffmikw4jel/lib/libIoex.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libIoss.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/cgns-4.4.0-ocivryne7fw6hxywal2e5s6hzulqfksh/lib/libcgns.so /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libnem
             esis.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmik
             w4jel/lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwer
             hzfs54c3n6izfvhoffmikw4jel/lib/libexodus_for.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libexodus.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/netcdf-c-4.9.2-md34sdfataz6iqb56mudpjl6yts2oj5w/lib/li
             bnetcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-q7duibsmgkf2rckxxs4ntz
             wvfu3yuhdv/lib/libpnetcdf.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs5
             4c3n6izfvhoffmikw4jel/lib/libamesos2.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libtacho.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libbelosxp
             etra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmik
             w4jel/lib/libbelostpetra.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerh
             zfs54c3n6izfvhoffmikw4jel/lib/libbelosepetra.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libbelos.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/li
             bml.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw
             4jel/lib/libifpack.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c
             3n6izfvhoffmikw4jel/lib/libzoltan2.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libpamgen_extras.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libp
             amgen.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmi
             kw4jel/lib/libamesos.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs5
             4c3n6izfvhoffmikw4jel/lib/libgaleri-xpetra.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libgaleri-epetra.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/
             lib/libaztecoo.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6i
             zfvhoffmikw4jel/lib/libxpetra-sup.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libxpetra.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libtrilinoss
             s.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4j
             el/lib/libtpetraext.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54
             c3n6izfvhoffmikw4jel/lib/libtpetrainout.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libtpetra.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libtpe
             traclassic.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvh
             offmikw4jel/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-cbsgns
             i3ra4sx34b5stfan5pf267wxna/lib64/libcusolver.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libepetraext.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/lib
             triutils.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhof
             fmikw4jel/lib/libshards.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhz
             fs54c3n6izfvhoffmikw4jel/lib/libzoltan.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-
             4.0.3-cvjsuo7wsggdr3gzq5yedvc5mhrmdx72/lib/libparmetis.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t/lib/libmetis.so -lm
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/zlib-1.3-z45rhryxjjpl55n6h3wq4doasgqwcxgg/lib/libz.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libe
             petra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmi
             kw4jel/lib/libminitensor.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerh
             zfs54c3n6izfvhoffmikw4jel/lib/libsacado.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libkokkoskernels.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t/lib/lib
             metis.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4je
             l/lib/libteuchoskokkoscomm.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwe
             rhzfs54c3n6izfvhoffmikw4jel/lib/libteuchoskokkoscompat.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libteu
             chosremainder.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6iz
             fvhoffmikw4jel/lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0
             .3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra/lib/libopenblas.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra/lib/libopenblas
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib
             /libteuchoscomm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6
             izfvhoffmikw4jel/lib/libteuchosparameterlist.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libteuchosparser
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4je
             l/lib/libteuchoscore.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2ep
             fevuk3hhh6vtd7asda/lib/libboost_filesystem-mt.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
             .84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_filesystem.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboo
             st_graph-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7
             asda/lib/libboost_graph.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfe
             vuk3hhh6vtd7asda/lib/libboost_math_tr1.so /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-b
             yeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_math_tr1f-mt.so /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_ma
             th_tr1f.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
             /lib/libboost_math_tr1-mt.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2ep
             fevuk3hhh6vtd7asda/lib/libboost_math_c99.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0
             -byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_math_c99f-mt.so /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_
             math_tr1l.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7as
             da/lib/libboost_math_c99l.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2ep
             fevuk3hhh6vtd7asda/lib/libboost_math_c99f.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.
             0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_math_c99-mt.so /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_
             math_tr1l-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd
             7asda/lib/libboost_math_c99l-mt.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4
             kew2epfevuk3hhh6vtd7asda/lib/libboost_program_options.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_progra
             m_options-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd
             7asda/lib/libboost_regex.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epf
             evuk3hhh6vtd7asda/lib/libboost_regex-mt.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-
             byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_wserialization.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost
             _serialization.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6v
             td7asda/lib/libboost_serialization-mt.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-by
             eba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_wserialization-mt.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboos
             t_stacktrace_basic.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3h
             hh6vtd7asda/lib/libboost_stacktrace_addr2line-mt.so /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boos
             t-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_stacktrace_
             basic-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asd
             a/lib/libboost_stacktrace_noop.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4k
             ew2epfevuk3hhh6vtd7asda/lib/libboost_stacktrace_noop-mt.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_stac
             ktrace_backtrace-mt.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3
             hhh6vtd7asda/lib/libboost_stacktrace_addr2line.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
             1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda/lib/libboost_stacktrace_ba
             cktrace.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
             /lib/libboost_system-mt.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfe
             vuk3hhh6vtd7asda/lib/libboost_system.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libkokkossimd.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libkokkosa
             lgorithms.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-4xvwerhzfs54c3n6izfvho
             ffmikw4jel/lib/libkokkoscontainers.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-4xvwerhzfs54c3n6izfvhoffmikw4jel/lib/libkokkoscore.so.15.0 /usr
             /lib/x86_64-linux-gnu/libdl.a /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi
             34ekglvsphkw4nrtgi/lib/libhwloc.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-cbsgnsi3r
             a4sx34b5stfan5pf267wxna/lib64/libcublas.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-c
             bsgnsi3ra4sx34b5stfan5pf267wxna/lib64/libcublasLt.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cud
             a-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna/lib64/libculibos.a /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna/lib64/libcufft.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna/lib64/lib
             cudart.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/googletest-1.12.1-fottu4wsjqtrhuhsqzevtriwamvb
             tia6/lib/libgtest.so.1.12.1
     1706    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
     1707    [ 64%] Built target PlatoMainUnitTester
     1708    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
  >> 1709    make[1]: *** [CMakeFiles/Makefile2:1635: base/src/input_generator/
             unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/all] Error 2
     1710    make[1]: Leaving directory '/projects/NT_Morph/engine/build'
  >> 1711    make: *** [Makefile:149: all] Error 2
     1712    ==> platoengine: Executing phase: 'install'
     1713    ==> [2024-04-02-05:18:01.932044] 'make' '-j16' 'install'
     1714    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii/bin/cmake 
             -S/projects/NT_Morph/engine -B/projects/NT_Morph/engine/build --ch
             eck-build-system CMakeFiles/Makefile.cmake 0
     1715    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii/bin/cmake 
             -E cmake_progress_start /projects/NT_Morph/engine/build/CMakeFiles
              /projects/NT_Morph/engine/build//CMakeFiles/progress.marks
     1716    make  -f CMakeFiles/Makefile2 all
     1717    make[1]: Entering directory '/projects/NT_Morph/engine/build'

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoengine-develop-3zbtfef2vsr777tjsd3rngrgtnuggfhg/spack-build-out.txt

==> Warning: Skipping build of platoanalyze-develop-evuxw6576vtvrualbbiazj6mih2xwufx since platoengine-develop-3zbtfef2vsr777tjsd3rngrgtnuggfhg failed
==> Warning: Skipping build of morphormtests-main-3mhfxkfeznewcixfgxegtsarsjfcce3m since platoanalyze-develop-evuxw6576vtvrualbbiazj6mih2xwufx failed
==> Error: morphormtests-main-3mhfxkfeznewcixfgxegtsarsjfcce3m: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.18 sec
    Start 2: PlatoXMLGenerator_UnitTester
Could not find executable /projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
Unable to find executable: /projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....***Not Run   0.00 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.26 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   21.37 sec

80% tests passed, 1 tests failed out of 5

Label Time Summary:
large    =  21.37 sec*proc (1 test)
small    =   0.45 sec*proc (4 tests)

Total Test time (real) =  21.84 sec

The following tests FAILED:
	  2 - PlatoXMLGenerator_UnitTester (Not Run)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
