Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  53% (99/184)Updating files:  54% (100/184)Updating files:  55% (102/184)Updating files:  56% (104/184)Updating files:  57% (105/184)Updating files:  58% (107/184)Updating files:  59% (109/184)Updating files:  60% (111/184)Updating files:  61% (113/184)Updating files:  62% (115/184)Updating files:  63% (116/184)Updating files:  64% (118/184)Updating files:  65% (120/184)Updating files:  66% (122/184)Updating files:  67% (124/184)Updating files:  68% (126/184)Updating files:  69% (127/184)Updating files:  70% (129/184)Updating files:  71% (131/184)Updating files:  72% (133/184)Updating files:  73% (135/184)Updating files:  74% (137/184)Updating files:  75% (138/184)Updating files:  76% (140/184)Updating files:  77% (142/184)Updating files:  78% (144/184)Updating files:  79% (146/184)Updating files:  80% (148/184)Updating files:  81% (150/184)Updating files:  82% (151/184)Updating files:  83% (153/184)Updating files:  84% (155/184)Updating files:  85% (157/184)Updating files:  86% (159/184)Updating files:  87% (161/184)Updating files:  88% (162/184)Updating files:  89% (164/184)Updating files:  90% (166/184)Updating files:  91% (168/184)Updating files:  92% (170/184)Updating files:  93% (172/184)Updating files:  94% (173/184)Updating files:  95% (175/184)Updating files:  96% (177/184)Updating files:  97% (179/184)Updating files:  98% (181/184)Updating files:  99% (183/184)Updating files: 100% (184/184)Updating files: 100% (184/184), done.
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
 -   bvv5rhp  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   y2emafd      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   mj2b3ya          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   mf5e2d7              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jergwif              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qvlf4as                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4wzkcyd          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   e57jn6t          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ieexvky      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   bnwalyv          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   zgp32eb              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   65iaifh                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hiruemc              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vt2hrqq                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ve6lk5x                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   olti27p              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jmqpbls              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3fmz24d                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   tdi42mn                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2mamsvk                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   er24gpt                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   i4oaaz2              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   v777a3a              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   w6c2rrq              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   jljqmin              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pyrz6ff              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kidw4w2              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   t5oe4m3      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   u67r4rx      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   7e3znpg      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   dyo2com          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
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
 -   ikq776f              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e6kzc3z                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vued72y                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gmbee6u                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xal3jkn              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   jvfucpv                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   pg3kuak              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   64akrv6          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ril5wur      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xxt7qii      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   hxbgssz          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   6fpjdqu          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ychk7o2          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   daaboea              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   xkj33l4              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qlmtriw              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   vajjdyl              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   rqeqzmy                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   d5yohsf                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   o7glt6b                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   fl4c3wv                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7s4ih5j                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   lwq4og4              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   7t4lwcl              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ry7k2ek              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   wjl7trm              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   bixfzyo      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   byeba4o          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   wdjay4t          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   jp4dioo          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qk23iry              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gpef2pj          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   rpygizk          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vh2bjty              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qx45iu                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dqq7syx          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   zttymyw              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   zcofwdq                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   k7sv543              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   xcsbp4d                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   o5fwfhe                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2ywcj35                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   54gjltm                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   yfpxqj7                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   3zhl65w                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   3enzt37              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6daxvxo              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi [1/89]
==> No binary for gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.06s.  Total: 0.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi
==> Installing ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl [2/89]
==> No binary for ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl
  Stage: 0.77s.  Install: 0.00s.  Post-install: 0.02s.  Total: 0.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qvlf4aszyuzib4xxutvsjekuaulnurdl
==> Installing boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda [3/89]
==> No binary for boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
  Stage: 18.97s.  Install: 56.50s.  Post-install: 2.57s.  Total: 1m 18.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
==> Installing gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4 [4/89]
==> No binary for gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4
  Stage: 0.75s.  Install: 18.02s.  Post-install: 0.04s.  Total: 18.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4
==> Installing re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7 [5/89]
==> No binary for re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7
  Stage: 0.67s.  Configure: 8.20s.  Build: 6.83s.  Install: 0.17s.  Post-install: 0.06s.  Total: 15.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-2ywcj356virunbql3vthx67t4hqce3t7
==> Installing util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov [6/89]
==> No binary for util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 1.50s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.02s.  Total: 2.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-3dhe7b4ug4z5r4dhgs54y6aampm5v5ov
==> Installing zstd-1.5.6-7s4ih5jx6pp4nuvf6pxpunplgog2kgti [7/89]
==> No binary for zstd-1.5.6-7s4ih5jx6pp4nuvf6pxpunplgog2kgti found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-7s4ih5jx6pp4nuvf6pxpunplgog2kgti
  Stage: 1.95s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.06s.  Post-install: 0.03s.  Total: 15.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-7s4ih5jx6pp4nuvf6pxpunplgog2kgti
==> Installing numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw [8/89]
==> No binary for numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 8.11s.  Build: 0.18s.  Install: 1.13s.  Post-install: 0.03s.  Total: 10.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw
==> Installing libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb [9/89]
==> No binary for libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb
  Stage: 1.85s.  Autoreconf: 0.00s.  Configure: 8.68s.  Build: 1.27s.  Install: 0.52s.  Post-install: 0.04s.  Total: 12.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb
==> Installing pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o [10/89]
==> No binary for pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 5.14s.  Build: 1.29s.  Install: 0.43s.  Post-install: 0.03s.  Total: 7.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o
==> Installing zlib-1.3.1-wjl7trmlminqvae2lvbtg25342gzerdu [11/89]
==> No binary for zlib-1.3.1-wjl7trmlminqvae2lvbtg25342gzerdu found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-wjl7trmlminqvae2lvbtg25342gzerdu
  Stage: 1.03s.  Edit: 0.70s.  Build: 0.53s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-wjl7trmlminqvae2lvbtg25342gzerdu
==> Installing xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb [12/89]
==> No binary for xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb
  Stage: 7.55s.  Autoreconf: 0.00s.  Configure: 13.71s.  Build: 3.72s.  Install: 2.66s.  Post-install: 0.07s.  Total: 27.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb
==> Installing libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja [13/89]
==> No binary for libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 6.75s.  Build: 0.74s.  Install: 0.32s.  Post-install: 0.03s.  Total: 8.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja
==> Installing findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4 [14/89]
==> No binary for findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 1m 0.68s.  Build: 3.46s.  Install: 1.68s.  Post-install: 0.06s.  Total: 1m 6.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4
==> Installing libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm [15/89]
==> No binary for libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 21.97s.  Build: 7.81s.  Install: 1.34s.  Post-install: 0.05s.  Total: 31.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm
==> Installing pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm [16/89]
==> No binary for pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm
  Stage: 1.10s.  Autoreconf: 0.00s.  Configure: 7.09s.  Build: 12.73s.  Install: 0.99s.  Post-install: 0.06s.  Total: 22.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm
==> Installing lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm [17/89]
==> No binary for lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm
  Stage: 0.47s.  Edit: 0.00s.  Build: 1.47s.  Install: 0.14s.  Post-install: 0.03s.  Total: 2.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm
==> Installing berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks [18/89]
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
  Stage: 1.64s.  Autoreconf: 0.00s.  Configure: 22.34s.  Build: 5.62s.  Install: 0.84s.  Post-install: 0.04s.  Total: 30.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks
==> Installing libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk [19/89]
==> No binary for libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 7.50s.  Build: 0.87s.  Install: 0.23s.  Post-install: 0.04s.  Total: 9.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk
==> Installing zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer [20/89]
==> No binary for zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer
  Stage: 2.09s.  Autoreconf: 0.00s.  Configure: 4.72s.  Build: 0.99s.  Install: 0.13s.  Post-install: 0.04s.  Total: 8.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer
==> Installing nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y [21/89]
==> No binary for nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 15.76s.  Build: 3.02s.  Install: 0.60s.  Post-install: 0.05s.  Total: 20.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y
==> Installing util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko [22/89]
==> No binary for util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 27.81s.  Build: 0.90s.  Install: 0.68s.  Post-install: 0.04s.  Total: 30.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko
==> Installing ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey [23/89]
==> No binary for ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 39.55s.  Build: 14.40s.  Install: 6.81s.  Post-install: 0.45s.  Total: 1m 1.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey
==> Installing libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w [24/89]
==> No binary for libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 11.55s.  Build: 1.81s.  Install: 0.57s.  Post-install: 0.06s.  Total: 15.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w
==> Installing diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh [25/89]
==> No binary for diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh
  Stage: 3.32s.  Autoreconf: 0.00s.  Configure: 42.07s.  Build: 1.86s.  Install: 1.01s.  Post-install: 0.05s.  Total: 48.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-65iaifhiy4smuuyb2umu4vptxj3twsjh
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
  Stage: 1.28s.  Autoreconf: 0.00s.  Configure: 9.38s.  Build: 5.15s.  Install: 0.52s.  Post-install: 0.06s.  Total: 16.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm
==> Installing pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w [27/89]
==> No binary for pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w
  Stage: 1.53s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w
==> Installing swig-4.1.1-vh2bjtye3yzqci5f4rfhkm63yiqhwqti [28/89]
==> No binary for swig-4.1.1-vh2bjtye3yzqci5f4rfhkm63yiqhwqti found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-vh2bjtye3yzqci5f4rfhkm63yiqhwqti
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 12.82s.  Build: 4.18s.  Install: 7.84s.  Post-install: 0.15s.  Total: 25.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-vh2bjtye3yzqci5f4rfhkm63yiqhwqti
==> Installing libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb [29/89]
==> No binary for libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb
  Stage: 4.87s.  Autoreconf: 0.00s.  Configure: 9.83s.  Build: 2.14s.  Install: 0.43s.  Post-install: 0.03s.  Total: 17.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb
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
  Stage: 1.11s.  Autoreconf: 0.00s.  Configure: 9.93s.  Build: 1.13s.  Install: 0.21s.  Post-install: 0.03s.  Total: 12.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp
==> Installing expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek [31/89]
==> No binary for expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek
  Stage: 1.68s.  Autoreconf: 0.00s.  Configure: 9.34s.  Build: 4.56s.  Install: 0.55s.  Post-install: 0.03s.  Total: 16.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek
==> Installing m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx [32/89]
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
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 52.69s.  Build: 3.52s.  Install: 0.93s.  Post-install: 0.04s.  Total: 58.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx
==> Installing bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya [33/89]
==> No binary for bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya
  Stage: 0.41s.  Install: 1.93s.  Post-install: 0.03s.  Total: 2.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya
==> Installing sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o [34/89]
==> No binary for sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 6.49s.  Build: 1m 0.28s.  Install: 0.30s.  Post-install: 0.05s.  Total: 1m 7.58s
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
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 8.60s.  Build: 2.26s.  Install: 1.09s.  Post-install: 0.03s.  Total: 12.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv
==> Installing bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm [36/89]
==> No binary for bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 41.35s.  Build: 1.92s.  Install: 1.63s.  Post-install: 0.08s.  Total: 45.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-vued72yn5t4crmnjkcmawevouu5nsttm
==> Installing libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr [37/89]
==> No binary for libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 11.82s.  Build: 1.56s.  Install: 0.84s.  Post-install: 0.03s.  Total: 14.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr
==> Installing tar-1.34-2mamsvkjgzkdka3q4rob5fje7vsmzdxc [38/89]
==> No binary for tar-1.34-2mamsvkjgzkdka3q4rob5fje7vsmzdxc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-2mamsvkjgzkdka3q4rob5fje7vsmzdxc
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 48.71s.  Build: 3.85s.  Install: 0.93s.  Post-install: 0.05s.  Total: 54.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-2mamsvkjgzkdka3q4rob5fje7vsmzdxc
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
  Stage: 1.37s.  Configure: 1m 13.22s.  Build: 25.08s.  Install: 15.28s.  Post-install: 0.51s.  Total: 1m 55.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr
==> Installing libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v [40/89]
==> No binary for libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 8.02s.  Build: 1.19s.  Install: 0.36s.  Post-install: 0.02s.  Total: 10.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v
==> Installing gettext-0.22.4-jmqpblsbpnwopqjmwyuosvsm4ize34ir [41/89]
==> No binary for gettext-0.22.4-jmqpblsbpnwopqjmwyuosvsm4ize34ir found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-jmqpblsbpnwopqjmwyuosvsm4ize34ir
  Stage: 4.01s.  Autoreconf: 0.00s.  Configure: 2m 49.21s.  Build: 1m 43.00s.  Install: 28.11s.  Post-install: 0.37s.  Total: 5m 4.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-jmqpblsbpnwopqjmwyuosvsm4ize34ir
==> Installing autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4 [42/89]
==> No binary for autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4 found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4
  Stage: 3.00s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.28s.  Install: 0.22s.  Post-install: 0.04s.  Total: 5.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4
==> Installing libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj [43/89]
==> No binary for libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 9.68s.  Build: 1.85s.  Install: 0.30s.  Post-install: 0.03s.  Total: 12.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj
==> Installing openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra [44/89]
==> No binary for openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra
  Stage: 2.60s.  Edit: 0.00s.  Build: 3m 12.07s.  Install: 2.87s.  Post-install: 0.12s.  Total: 3m 17.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra
==> Installing openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij [45/89]
==> No binary for openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij
  Stage: 2.08s.  Install: 34.44s.  Post-install: 0.07s.  Total: 36.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij
==> Installing hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh [46/89]
==> No binary for hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 23.55s.  Build: 5.99s.  Install: 1.43s.  Post-install: 0.12s.  Total: 31.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-aujxcy33h3yokq7xulcnlclxpd4o22lh
==> Installing automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih [47/89]
==> No binary for automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 3.42s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.05s.  Total: 4.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih
==> Installing krb5-1.20.1-e6kzc3z2ieqcij72uc5uqfnulsffxm52 [48/89]
==> No binary for krb5-1.20.1-e6kzc3z2ieqcij72uc5uqfnulsffxm52 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-e6kzc3z2ieqcij72uc5uqfnulsffxm52
  Stage: 0.74s.  Autoreconf: 0.00s.  Configure: 28.53s.  Build: 17.58s.  Install: 2.30s.  Post-install: 0.07s.  Total: 49.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-e6kzc3z2ieqcij72uc5uqfnulsffxm52
==> Installing python-3.11.7-bnwalyvk5kxtqw3bfdheigmpuzhwij2e [49/89]
==> No binary for python-3.11.7-bnwalyvk5kxtqw3bfdheigmpuzhwij2e found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-bnwalyvk5kxtqw3bfdheigmpuzhwij2e
  Stage: 1.40s.  Configure: 1m 2.34s.  Build: 18.97s.  Install: 10.39s.  Post-install: 1.45s.  Total: 1m 34.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-bnwalyvk5kxtqw3bfdheigmpuzhwij2e
==> Installing curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl [50/89]
==> No binary for curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl
  Stage: 3.14s.  Autoreconf: 0.00s.  Configure: 35.94s.  Build: 7.97s.  Install: 1.50s.  Post-install: 0.10s.  Total: 48.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl
==> Installing libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7 [51/89]
==> No binary for libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 19.34s.  Build: 3.48s.  Install: 0.73s.  Post-install: 0.04s.  Total: 24.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7
==> Installing numactl-2.0.14-tbkzb3ggaorlw4l7vznjwunel5u5oqyv [52/89]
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
  Stage: 0.26s.  Autoreconf: 4.18s.  Configure: 4.70s.  Build: 1.55s.  Install: 0.55s.  Post-install: 0.03s.  Total: 11.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-tbkzb3ggaorlw4l7vznjwunel5u5oqyv
==> Installing openssh-9.7p1-ikq776ffs6snnoofrrmzcp7cbngulbbj [53/89]
==> No binary for openssh-9.7p1-ikq776ffs6snnoofrrmzcp7cbngulbbj found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-ikq776ffs6snnoofrrmzcp7cbngulbbj
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 55.92s.  Build: 3.08s.  Install: 0.56s.  Post-install: 0.05s.  Total: 1m 0.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ikq776ffs6snnoofrrmzcp7cbngulbbj
==> Installing py-pip-23.1.2-3enzt37oahjxczgny7h5vnnnla27bvwr [54/89]
==> No binary for py-pip-23.1.2-3enzt37oahjxczgny7h5vnnnla27bvwr found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-3enzt37oahjxczgny7h5vnnnla27bvwr
  Stage: 0.76s.  Install: 2.24s.  Post-install: 0.20s.  Total: 3.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-3enzt37oahjxczgny7h5vnnnla27bvwr
==> Installing esp-121Lin-ieexvkyu5cha7scgafermlmtj2xgkdud [55/89]
==> No binary for esp-121Lin-ieexvkyu5cha7scgafermlmtj2xgkdud found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-ieexvkyu5cha7scgafermlmtj2xgkdud
  Stage: 37.44s.  Install: 0.42s.  Post-install: 0.94s.  Total: 38.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ieexvkyu5cha7scgafermlmtj2xgkdud
==> Installing ninja-1.11.1-o5fwfhebuhlug53f67tu3zipwgoixpqz [56/89]
==> No binary for ninja-1.11.1-o5fwfhebuhlug53f67tu3zipwgoixpqz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-o5fwfhebuhlug53f67tu3zipwgoixpqz
  Stage: 0.35s.  Configure: 19.88s.  Install: 0.02s.  Post-install: 0.04s.  Total: 20.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-o5fwfhebuhlug53f67tu3zipwgoixpqz
==> Installing cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii [57/89]
==> No binary for cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii
  Stage: 2.22s.  Bootstrap: 1m 11.64s.  Build: 1m 10.15s.  Install: 1.62s.  Post-install: 0.56s.  Total: 2m 26.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii
==> Installing pmix-5.0.1-pg3kuakcl6kxlgqkuibeblm73rkkk6t4 [58/89]
==> No binary for pmix-5.0.1-pg3kuakcl6kxlgqkuibeblm73rkkk6t4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-pg3kuakcl6kxlgqkuibeblm73rkkk6t4
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 38.31s.  Build: 1m 5.80s.  Install: 6.52s.  Post-install: 0.11s.  Total: 1m 51.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-pg3kuakcl6kxlgqkuibeblm73rkkk6t4
==> Installing py-wheel-0.41.2-6daxvxoju5n7snninvimdk5f6hin2xsx [59/89]
==> No binary for py-wheel-0.41.2-6daxvxoju5n7snninvimdk5f6hin2xsx found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-6daxvxoju5n7snninvimdk5f6hin2xsx
  Stage: 0.77s.  Install: 0.47s.  Post-install: 0.04s.  Total: 1.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-6daxvxoju5n7snninvimdk5f6hin2xsx
==> Installing py-setuptools-69.2.0-zcofwdqqwdssqxudjmfwy6qef76or56v [60/89]
==> No binary for py-setuptools-69.2.0-zcofwdqqwdssqxudjmfwy6qef76or56v found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-zcofwdqqwdssqxudjmfwy6qef76or56v
  Stage: 0.80s.  Install: 0.77s.  Post-install: 0.11s.  Total: 1.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-zcofwdqqwdssqxudjmfwy6qef76or56v
==> Installing metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t [61/89]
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
  Stage: 0.56s.  Cmake: 1.05s.  Build: 1.57s.  Install: 0.20s.  Post-install: 0.03s.  Total: 3.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t
==> Installing snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di [62/89]
==> No binary for snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di
  Stage: 0.40s.  Cmake: 4.01s.  Build: 1.20s.  Install: 0.09s.  Post-install: 0.03s.  Total: 5.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di
==> Installing libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7 [63/89]
==> No binary for libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7
  Stage: 0.33s.  Cmake: 0.80s.  Build: 0.86s.  Install: 0.15s.  Post-install: 0.03s.  Total: 2.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7
==> Installing netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz [64/89]
==> No binary for netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz
  Stage: 0.98s.  Cmake: 5.49s.  Build: 32.49s.  Install: 1.05s.  Post-install: 0.05s.  Total: 40.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz
==> Installing googletest-1.12.1-wdjay4txaa6vwqsvy2gksv662n4xad2k [65/89]
==> No binary for googletest-1.12.1-wdjay4txaa6vwqsvy2gksv662n4xad2k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-wdjay4txaa6vwqsvy2gksv662n4xad2k
  Stage: 0.56s.  Cmake: 1.38s.  Build: 8.62s.  Install: 0.16s.  Post-install: 0.04s.  Total: 10.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-wdjay4txaa6vwqsvy2gksv662n4xad2k
==> Installing jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk [66/89]
==> No binary for jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
  Stage: 0.47s.  Cmake: 1.47s.  Build: 1.92s.  Install: 0.09s.  Post-install: 0.03s.  Total: 4.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
==> Installing arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx [67/89]
==> No binary for arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx
  Stage: 0.50s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.10s.  Post-install: 0.03s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx
==> Installing openmpi-5.0.3-dyo2comf5j6rih4focagdnbnk2iuvbjb [68/89]
==> No binary for openmpi-5.0.3-dyo2comf5j6rih4focagdnbnk2iuvbjb found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-dyo2comf5j6rih4focagdnbnk2iuvbjb
  Stage: 6.10s.  Autoreconf: 0.00s.  Configure: 2m 28.77s.  Build: 2m 24.70s.  Install: 25.63s.  Post-install: 0.53s.  Total: 5m 25.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-dyo2comf5j6rih4focagdnbnk2iuvbjb
==> Installing py-flit-core-3.9.0-3zhl65wdeu54boczsui5jr727x4r4igy [69/89]
==> No binary for py-flit-core-3.9.0-3zhl65wdeu54boczsui5jr727x4r4igy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-3zhl65wdeu54boczsui5jr727x4r4igy
  Stage: 0.38s.  Install: 0.66s.  Post-install: 0.06s.  Total: 1.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-3zhl65wdeu54boczsui5jr727x4r4igy
==> Installing meson-1.3.2-xcsbp4doat2vlhvphij2ftuluzootann [70/89]
==> No binary for meson-1.3.2-xcsbp4doat2vlhvphij2ftuluzootann found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-xcsbp4doat2vlhvphij2ftuluzootann
  Stage: 2.17s.  Install: 1.65s.  Post-install: 0.11s.  Total: 4.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-xcsbp4doat2vlhvphij2ftuluzootann
==> Installing py-cython-3.0.8-zttymywaps2ngfinw6mwfb2uzxcfl2bc [71/89]
==> No binary for py-cython-3.0.8-zttymywaps2ngfinw6mwfb2uzxcfl2bc found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-zttymywaps2ngfinw6mwfb2uzxcfl2bc
  Stage: 1.02s.  Install: 2m 34.45s.  Post-install: 0.15s.  Total: 2m 35.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-zttymywaps2ngfinw6mwfb2uzxcfl2bc
==> Installing c-blosc-1.21.5-rqeqzmynlik363lqptirxfm746eoa5b2 [72/89]
==> No binary for c-blosc-1.21.5-rqeqzmynlik363lqptirxfm746eoa5b2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-rqeqzmynlik363lqptirxfm746eoa5b2
  Stage: 0.47s.  Cmake: 0.62s.  Build: 0.85s.  Install: 0.13s.  Post-install: 0.03s.  Total: 2.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-rqeqzmynlik363lqptirxfm746eoa5b2
==> Installing Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh [73/89]
==> No binary for Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh
  Stage: 1.16s.  Autoreconf: 0.78s.  Configure: 7.18s.  Build: 13.90s.  Install: 0.30s.  Post-install: 0.04s.  Total: 23.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh
==> Installing hdf5-1.12.2-7e3znpgo6llm7vczohhdegdzl3o3mfqn [74/89]
==> No binary for hdf5-1.12.2-7e3znpgo6llm7vczohhdegdzl3o3mfqn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-7e3znpgo6llm7vczohhdegdzl3o3mfqn
  Stage: 1.19s.  Cmake: 28.80s.  Build: 22.13s.  Install: 0.70s.  Post-install: 0.17s.  Total: 53.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-7e3znpgo6llm7vczohhdegdzl3o3mfqn
==> Installing parmetis-4.0.3-ry7k2ekvv65xu47g2glvmnicyroxkp3g [75/89]
==> No binary for parmetis-4.0.3-ry7k2ekvv65xu47g2glvmnicyroxkp3g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-ry7k2ekvv65xu47g2glvmnicyroxkp3g
  Stage: 0.81s.  Cmake: 0.82s.  Build: 1.56s.  Install: 0.17s.  Post-install: 0.04s.  Total: 3.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-ry7k2ekvv65xu47g2glvmnicyroxkp3g
==> Installing parallel-netcdf-1.12.3-7t4lwcld5mfbi4gn3dz7kv6ozimuaxis [76/89]
==> No binary for parallel-netcdf-1.12.3-7t4lwcld5mfbi4gn3dz7kv6ozimuaxis found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-7t4lwcld5mfbi4gn3dz7kv6ozimuaxis
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 31.15s.  Build: 35.28s.  Install: 1.65s.  Post-install: 0.07s.  Total: 1m 8.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-7t4lwcld5mfbi4gn3dz7kv6ozimuaxis
==> Installing py-packaging-23.1-yfpxqj7k2bkk4uhnbutsmwac23arghla [77/89]
==> No binary for py-packaging-23.1-yfpxqj7k2bkk4uhnbutsmwac23arghla found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-yfpxqj7k2bkk4uhnbutsmwac23arghla
  Stage: 0.36s.  Install: 0.67s.  Post-install: 0.04s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-yfpxqj7k2bkk4uhnbutsmwac23arghla
==> Installing ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby [78/89]
==> No binary for ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 14.29s.  Build: 1m 47.14s.  Install: 1.02s.  Post-install: 0.05s.  Total: 2m 2.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby
==> Installing matio-1.5.26-xkj33l4bwftvk3h3yqfczuudwjzcmuxf [79/89]
==> No binary for matio-1.5.26-xkj33l4bwftvk3h3yqfczuudwjzcmuxf found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-xkj33l4bwftvk3h3yqfczuudwjzcmuxf
  Stage: 1.86s.  Autoreconf: 0.00s.  Configure: 10.52s.  Build: 15.49s.  Install: 0.33s.  Post-install: 0.05s.  Total: 28.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-xkj33l4bwftvk3h3yqfczuudwjzcmuxf
==> Installing cgns-4.4.0-daaboeazryysivnwwt2vcbfs4qre7jjo [80/89]
==> No binary for cgns-4.4.0-daaboeazryysivnwwt2vcbfs4qre7jjo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-daaboeazryysivnwwt2vcbfs4qre7jjo
  Stage: 0.60s.  Cmake: 2.48s.  Build: 26.59s.  Install: 0.31s.  Post-install: 0.05s.  Total: 30.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-daaboeazryysivnwwt2vcbfs4qre7jjo
==> Installing netcdf-c-4.9.2-vajjdyl54ec2gvmhlxzgscwbi7jk7txg [81/89]
==> No binary for netcdf-c-4.9.2-vajjdyl54ec2gvmhlxzgscwbi7jk7txg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-vajjdyl54ec2gvmhlxzgscwbi7jk7txg
  Stage: 1.37s.  Autoreconf: 0.00s.  Configure: 29.63s.  Build: 15.33s.  Install: 1.98s.  Post-install: 0.06s.  Total: 48.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-vajjdyl54ec2gvmhlxzgscwbi7jk7txg
==> Installing py-pyproject-metadata-0.7.1-54gjltmn7xabnmo5fxylmfayyrhnpskk [82/89]
==> No binary for py-pyproject-metadata-0.7.1-54gjltmn7xabnmo5fxylmfayyrhnpskk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-54gjltmn7xabnmo5fxylmfayyrhnpskk
  Stage: 0.35s.  Install: 0.73s.  Post-install: 0.03s.  Total: 1.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-54gjltmn7xabnmo5fxylmfayyrhnpskk
==> Installing trilinos-15.0.0-ychk7o2vi77x2xxqdevtswjlwpooga2j [83/89]
==> No binary for trilinos-15.0.0-ychk7o2vi77x2xxqdevtswjlwpooga2j found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-ychk7o2vi77x2xxqdevtswjlwpooga2j
  Stage: 31.48s.  Cmake: 18.51s.  Build: 11m 7.34s.  Install: 3.72s.  Post-install: 1.42s.  Total: 12m 3.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ychk7o2vi77x2xxqdevtswjlwpooga2j
==> Installing py-meson-python-0.15.0-k7sv543qur5t54prd2ulrszkdg4xq3jp [84/89]
==> No binary for py-meson-python-0.15.0-k7sv543qur5t54prd2ulrszkdg4xq3jp found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-k7sv543qur5t54prd2ulrszkdg4xq3jp
  Stage: 1.05s.  Install: 1.21s.  Post-install: 0.04s.  Total: 2.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-k7sv543qur5t54prd2ulrszkdg4xq3jp
==> Installing py-numpy-1.26.4-dqq7syxj7ytr2rblhdgfxwpqx6jkg376 [85/89]
==> No binary for py-numpy-1.26.4-dqq7syxj7ytr2rblhdgfxwpqx6jkg376 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-dqq7syxj7ytr2rblhdgfxwpqx6jkg376
  Stage: 2.12s.  Install: 50.23s.  Post-install: 0.30s.  Total: 52.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-dqq7syxj7ytr2rblhdgfxwpqx6jkg376
==> Installing nlopt-2.7.1-rpygizkwsfzmzamp7rfhki5il3inmbxz [86/89]
==> No binary for nlopt-2.7.1-rpygizkwsfzmzamp7rfhki5il3inmbxz found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-rpygizkwsfzmzamp7rfhki5il3inmbxz
  Stage: 2.08s.  Cmake: 4.75s.  Build: 7.82s.  Install: 0.19s.  Post-install: 0.05s.  Total: 15.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-rpygizkwsfzmzamp7rfhki5il3inmbxz
==> Installing platoengine-develop-bixfzyoymp756gyd46z3c5vkixzm7eqf [87/89]
==> No binary for platoengine-develop-bixfzyoymp756gyd46z3c5vkixzm7eqf found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-bixfzyoymp756gyd46z3c5vkixzm7eqf/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-bixfzyoymp756gyd46z3c5vkixzm7eqf
  Stage: 0.00s.  Cmake: 3.90s.  Build: 1m 45.46s.  Install: 0.61s.  Post-install: 0.23s.  Total: 1m 50.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-bixfzyoymp756gyd46z3c5vkixzm7eqf
==> Installing platoanalyze-develop-xxt7qiikvdck3267r34cgdlf43k6afum [88/89]
==> No binary for platoanalyze-develop-xxt7qiikvdck3267r34cgdlf43k6afum found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-xxt7qiikvdck3267r34cgdlf43k6afum/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-xxt7qiikvdck3267r34cgdlf43k6afum
  Stage: 0.00s.  Cmake: 3.29s.  Build: 7m 9.30s.  Install: 0.95s.  Post-install: 0.32s.  Total: 7m 14.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-xxt7qiikvdck3267r34cgdlf43k6afum
==> Installing morphormtests-main-bvv5rhpfmaw4sj4dzomsphebzrt5yfap [89/89]
==> No binary for morphormtests-main-bvv5rhpfmaw4sj4dzomsphebzrt5yfap found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bvv5rhpfmaw4sj4dzomsphebzrt5yfap/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-bvv5rhpfmaw4sj4dzomsphebzrt5yfap
  Stage: 0.00s.  Cmake: 0.80s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 1.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bvv5rhpfmaw4sj4dzomsphebzrt5yfap
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....***Failed    1.21 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.13 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.61 sec

80% tests passed, 1 tests failed out of 5

Label Time Summary:
large    =  14.61 sec*proc (1 test)
small    =   1.45 sec*proc (4 tests)

Total Test time (real) =  16.07 sec

The following tests FAILED:
	  2 - PlatoXMLGenerator_UnitTester (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/61 Test  #1: runPlatoXMLGeneratorUnitTester ........................***Failed    1.10 sec
      Start  2: runPlatoMainUnitTester
 2/61 Test  #2: runPlatoMainUnitTester ................................   Passed   14.27 sec
      Start  3: runPlatoOperationsUnitTester
 3/61 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.12 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/61 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/61 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/61 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.98 sec
      Start  7: Analyze_MassProp3D_MMA
 7/61 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  143.80 sec
      Start  8: Analyze_CompMin2D_OC
 8/61 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.83 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/61 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   39.14 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/61 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.75 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/61 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.94 sec
      Start 12: Analyze_CompMin3D_2_constraints_MMA
12/61 Test #12: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  216.40 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/61 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.99 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/61 Test #14: Analyze_DisplacementCriterion_MMA .....................   Passed  509.38 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/61 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  129.93 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/61 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  129.47 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/61 Test #17: Analyze_Helmholtz3D_Projection_OC .....................   Passed   17.77 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/61 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  280.11 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/61 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  171.10 sec
      Start 20: Analyze_Thermal_Opt_MMA
20/61 Test #20: Analyze_Thermal_Opt_MMA ...............................   Passed   34.34 sec
      Start 21: Analyze_Tmech_Opt_MMA
21/61 Test #21: Analyze_Tmech_Opt_MMA .................................   Passed  863.17 sec
      Start 22: Analyze_Tmech_PNorm_Opt_MMA
22/61 Test #22: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  525.66 sec
      Start 23: Analyze_VolAvgTensile_MMA
23/61 Test #23: Analyze_VolAvgTensile_MMA .............................   Passed    6.28 sec
      Start 24: Analyze_Thermomechanics_MMA_IPOPT
24/61 Test #24: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   80.17 sec
      Start 25: Analyze_MultiScenario
25/61 Test #25: Analyze_MultiScenario .................................   Passed  162.62 sec
      Start 26: Analyze_ParallelESP_MMA
26/61 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.39 sec
      Start 27: Elastic_Tet4_timing
27/61 Test #27: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 28: Elastic_Tet4_regression
28/61 Test #28: Elastic_Tet4_regression ...............................   Passed    8.08 sec
      Start 29: Elastic_Tri3_timing
29/61 Test #29: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 30: Elastic_Tri3_regression
30/61 Test #30: Elastic_Tri3_regression ...............................   Passed    0.23 sec
      Start 31: runBLASUnitTests
31/61 Test #31: runBLASUnitTests ......................................   Passed    0.19 sec
      Start 32: runPlatoMathHelpersUnitTests
32/61 Test #32: runPlatoMathHelpersUnitTests ..........................***Failed    0.20 sec
      Start 33: runCrsMatrixUtilsUnitTests
33/61 Test #33: runCrsMatrixUtilsUnitTests ............................   Passed    0.13 sec
      Start 34: runElementUnitTests
34/61 Test #34: runElementUnitTests ...................................   Passed    0.17 sec
      Start 35: runLinearMaterialModelUnitTests
35/61 Test #35: runLinearMaterialModelUnitTests .......................   Passed    0.15 sec
      Start 36: runMaterialBasisUnitTests
36/61 Test #36: runMaterialBasisUnitTests .............................   Passed    0.09 sec
      Start 37: runMeshMapUnitTests
37/61 Test #37: runMeshMapUnitTests ...................................***Failed    8.62 sec
      Start 38: runPlatoMaterialModelUnitTests
38/61 Test #38: runPlatoMaterialModelUnitTests ........................   Passed    0.14 sec
      Start 39: runPlatoMathTypesUnitTests
39/61 Test #39: runPlatoMathTypesUnitTests ............................   Passed    0.08 sec
      Start 40: runPlatoSpatialModelUnitTests
40/61 Test #40: runPlatoSpatialModelUnitTests .........................   Passed    0.21 sec
      Start 41: runReadDataUnitTests
41/61 Test #41: runReadDataUnitTests ..................................   Passed    0.19 sec
      Start 42: runTensorNormUnitTests
42/61 Test #42: runTensorNormUnitTests ................................   Passed    0.08 sec
      Start 43: runAugLagStressCriterionUnitTests
43/61 Test #43: runAugLagStressCriterionUnitTests .....................   Passed    0.27 sec
      Start 44: runAugLagStressUnitTests
44/61 Test #44: runAugLagStressUnitTests ..............................   Passed    0.23 sec
      Start 45: runCriterionStateResponseUnitTests
45/61 Test #45: runCriterionStateResponseUnitTests ....................   Passed    0.19 sec
      Start 46: runEllipticNitscheUnitTests
46/61 Test #46: runEllipticNitscheUnitTests ...........................   Passed    0.19 sec
      Start 47: runElastic_Tet10UnitTests
47/61 Test #47: runElastic_Tet10UnitTests .............................   Passed    0.22 sec
      Start 48: runElastostaticTotalLagrangianUnitTests
48/61 Test #48: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.17 sec
      Start 49: runElastostaticUnitTests
49/61 Test #49: runElastostaticUnitTests ..............................   Passed    0.20 sec
      Start 50: runElectroelasticUnitTests
50/61 Test #50: runElectroelasticUnitTests ............................   Passed    0.18 sec
      Start 51: runElectrostaticsUnitTests
51/61 Test #51: runElectrostaticsUnitTests ............................   Passed    0.21 sec
      Start 52: runElectroThermalUnitTests
52/61 Test #52: runElectroThermalUnitTests ............................   Passed    0.17 sec
      Start 53: runMultipointConstraintUnitTests
53/61 Test #53: runMultipointConstraintUnitTests ......................   Passed    0.16 sec
      Start 54: runSolutionFunctionUnitTests
54/61 Test #54: runSolutionFunctionUnitTests ..........................   Passed    0.15 sec
      Start 55: runSolverInterfaceUnitTests
55/61 Test #55: runSolverInterfaceUnitTests ...........................   Passed    0.22 sec
      Start 56: runThermoelasticUnitTests
56/61 Test #56: runThermoelasticUnitTests .............................   Passed    0.16 sec
      Start 57: runThermoelastostaticTotalLagrangianUnitTests
57/61 Test #57: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.21 sec
      Start 58: runThermostaticUnitTests
58/61 Test #58: runThermostaticUnitTests ..............................   Passed    0.19 sec
      Start 59: runVolumeAverageCriterionUnitTests
59/61 Test #59: runVolumeAverageCriterionUnitTests ....................   Passed    0.20 sec
      Start 60: runTachoSolverUnitTests
60/61 Test #60: runTachoSolverUnitTests ...............................   Passed    0.13 sec
      Start 61: runHelmholtzFilterUnitTests
61/61 Test #61: runHelmholtzFilterUnitTests ...........................   Passed    0.21 sec

93% tests passed, 4 tests failed out of 61

Label Time Summary:
large     = 1084.98 sec*proc (3 tests)
medium    = 786.08 sec*proc (7 tests)
small     =  20.02 sec*proc (3 tests)

Total Test time (real) = 3424.09 sec

The following tests FAILED:
	  1 - runPlatoXMLGeneratorUnitTester (Failed)
	 26 - Analyze_ParallelESP_MMA (Failed)
	 32 - runPlatoMathHelpersUnitTests (Failed)
	 37 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   urbvcph  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
[+]  ieexvky      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  bnwalyv          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  zgp32eb              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  65iaifh                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hiruemc              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vt2hrqq                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ve6lk5x                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  olti27p              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jmqpbls              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2mamsvk                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  er24gpt                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  i4oaaz2              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  v777a3a              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  w6c2rrq              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  jljqmin              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pyrz6ff              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t5oe4m3      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  u67r4rx      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   vvpol4v      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   nnsc6i7          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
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
[+]  ikq776f              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e6kzc3z                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vued72y                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gmbee6u                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xal3jkn              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  jvfucpv                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   y3bj463              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  64akrv6          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ril5wur      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qysm4kl      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   epfvqse          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  hxbgssz          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  6fpjdqu          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   pe7yf4u          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   2n7kg5o              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   crl7smj              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   vc5ubfs              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qlmtriw              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   ejlzjog              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  rqeqzmy                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  d5yohsf                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  o7glt6b                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  fl4c3wv                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  7s4ih5j                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  lwq4og4              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   npxqlde              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   azik7mv              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  wjl7trm              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   ayvpmyu      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  byeba4o          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  wdjay4t          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  jp4dioo          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qk23iry              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gpef2pj          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  rpygizk          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vh2bjty              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qx45iu                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  dqq7syx          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  zttymyw              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  zcofwdq                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  k7sv543              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  xcsbp4d                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  o5fwfhe                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  2ywcj35                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  54gjltm                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  yfpxqj7                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  3zhl65w                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  3enzt37              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  6daxvxo              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-t5oe4m3flad3sndo2tu2orurtnuawcfi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-4wzkcydqhmfv75jgaimcpgf76a6ooaey
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-tbkzb3ggaorlw4l7vznjwunel5u5oqyv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-7s4ih5jx6pp4nuvf6pxpunplgog2kgti
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-jvfucpvqxrikch22uc47zmvbsfpqxyks
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-kidw4w253dmq7lim2q2iej7aysl65zgb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-zgp32ebhgdkjdmcpvtgsurjclgjlyxya
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-e57jn6tvumez2isslwb23izbp5qwvaer
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-byeba4o4kew2epfevuk3hhh6vtd7asda
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-zdz4h2pa7ekadlwcf6kcbvljiwbeqz6v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-3fmz24drzs6mqjaagnnnykrvvqwalkwm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-v777a3aatyd25hk5otojexd3l4keeekj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-u67r4rxxka4aiwnp3xasoribxpzw3ti4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-er24gpts7xdkhkymbdxaaqtfkgkdqh3w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-w6c2rrqjpehxynfmi6vdzhitpwlonltp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-tdi42mnzufawkatospwhunvuuazj2dkm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-mf5e2d7itbey3xy6gwnvlem4dkwczm5y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-64akrv6jbw2drwhldlnfevhgv6qhna4o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-2qx45iug3tlhwlcccs5wd5fgrdilugkm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-wdjay4txaa6vwqsvy2gksv662n4xad2k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-wjl7trmlminqvae2lvbtg25342gzerdu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-6fpjdquflpqwnbjvafu5nkno4bv4didz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-gpef2pjhnm5f7xbet2aykjhbft7nizfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-fl4c3wvwxqpgoxjcw2wukx6atxk4gae7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-i4oaaz2yrzw6ccny45kzbeeq6kfbfxwb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-n6aayu5wnvljpfyoumgxruqfdbb2klyk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-2mu6omsb4deypitatacdp5vdrgp4kdf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qlmtriwmnfr6f6bx3do47c5pbzi5ap4t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-hxbgsszlchftcifwciqplsfpdrklarqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-ve6lk5xsa4fwvx4uqob7lmydvenacpja
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-d5yohsfwqkzdwj5vnfkszcet4i4hbqqm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jergwifxabhdwkeuhigqdidsv3egrjij
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o7glt6b3ogqzjkpezl5hvdjln6qiv7di
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-ril5wursdhxzaz4ve5laedezltrfizbw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-lwq4og4hh5ca2gfvsvkfihv6jf4cokra
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-2mamsvkjgzkdka3q4rob5fje7vsmzdxc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-olti27phs6zd7dyzkk7tsjjzswb3vdwv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-jljqminrzlgaydewotbwl5pwwzirre2o
==> Installing cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna [39/77]
==> No binary for cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna
  Stage: 1m 37.30s.  Install: 1m 40.56s.  Post-install: 7.58s.  Total: 3m 25.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-cbsgnsi3ra4sx34b5stfan5pf267wxna
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-pyrz6ffrvishomzz4opx5vosoacqevko
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-gmbee6u6subulp5kxoj6dssdt2xvq3sb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-vh2bjtye3yzqci5f4rfhkm63yiqhwqti
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-2gpssvebp7ebvt4q3tmvryppacli5pvx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-vt2hrqqeg7tmnwrwps232v2benesk33w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-mj2b3yarukmqjdeq52hemxz5etoyigyl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-i7ziw3stmol2z6forz4ers47g6emrxv7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-rqeqzmynlik363lqptirxfm746eoa5b2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qk23irynw3zt6ifz765iz4pmakv456rh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-jmqpblsbpnwopqjmwyuosvsm4ize34ir
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-xal3jkn7cmtng2gf736g4nrvf2wkausr
==> Installing hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi [51/77]
==> No binary for hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi
  Stage: 0.12s.  Autoreconf: 0.00s.  Configure: 24.55s.  Build: 6.21s.  Install: 1.47s.  Post-install: 0.12s.  Total: 32.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-yxxtvhfhnprkzi34ekglvsphkw4nrtgi
==> Installing kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk [52/77]
==> No binary for kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk
  Stage: 1.11s.  Install: 0.00s.  Post-install: 0.02s.  Total: 1.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-crl7smjzoegimb6rrecocemtnp54zkqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-iehkouodrpeffgkxlnld3vnhou4pj6mr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-hiruemcssk5ifxcbhtsq4r2gzjsoirek
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-y2emafd6bqonmkcf27ilfy5wzx77edii
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jp4dioorybnqtozgx2tmpxtxu3hgobby
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-6b2npdfhapsopx4gaqjtxdg2dyj2zhv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-e6kzc3z2ieqcij72uc5uqfnulsffxm52
==> Installing pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl [59/77]
==> No binary for pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 38.31s.  Build: 1m 5.83s.  Install: 6.56s.  Post-install: 0.11s.  Total: 1m 51.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-y3bj463hpwebqfbwx47dg4nzzsifaekl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-bnwalyvk5kxtqw3bfdheigmpuzhwij2e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-aj3vb3bubkcwtqu27wvblqjjub5iw3ih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ikq776ffs6snnoofrrmzcp7cbngulbbj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ieexvkyu5cha7scgafermlmtj2xgkdud
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-dqq7syxj7ytr2rblhdgfxwpqx6jkg376
==> Installing openmpi-5.0.3-nnsc6i73lmtkem72w6hqemfaolnb2sed [65/77]
==> No binary for openmpi-5.0.3-nnsc6i73lmtkem72w6hqemfaolnb2sed found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-nnsc6i73lmtkem72w6hqemfaolnb2sed
  Stage: 4.16s.  Autoreconf: 0.01s.  Configure: 2m 29.10s.  Build: 2m 24.63s.  Install: 25.63s.  Post-install: 0.53s.  Total: 5m 24.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-nnsc6i73lmtkem72w6hqemfaolnb2sed
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-rpygizkwsfzmzamp7rfhki5il3inmbxz
==> Installing parmetis-4.0.3-azik7mvzx2v2vcg7ftcpf6zpgbgt2k4v [67/77]
==> No binary for parmetis-4.0.3-azik7mvzx2v2vcg7ftcpf6zpgbgt2k4v found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-azik7mvzx2v2vcg7ftcpf6zpgbgt2k4v
  Stage: 0.12s.  Cmake: 0.88s.  Build: 1.59s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-azik7mvzx2v2vcg7ftcpf6zpgbgt2k4v
==> Installing parallel-netcdf-1.12.3-npxqldeezj42wh5hfppogevrwcu474r5 [68/77]
==> No binary for parallel-netcdf-1.12.3-npxqldeezj42wh5hfppogevrwcu474r5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-npxqldeezj42wh5hfppogevrwcu474r5
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.71s.  Build: 35.43s.  Install: 1.61s.  Post-install: 0.07s.  Total: 1m 9.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-npxqldeezj42wh5hfppogevrwcu474r5
==> Installing hdf5-1.12.2-vvpol4vnhay27ttwmd4j62igpt32xt5f [69/77]
==> No binary for hdf5-1.12.2-vvpol4vnhay27ttwmd4j62igpt32xt5f found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-vvpol4vnhay27ttwmd4j62igpt32xt5f
  Stage: 0.30s.  Cmake: 29.16s.  Build: 22.12s.  Install: 0.71s.  Post-install: 0.18s.  Total: 52.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-vvpol4vnhay27ttwmd4j62igpt32xt5f
==> Installing amgx-2.3.0-epfvqseegcstte2daartbg2vnscjcuef [70/77]
==> No binary for amgx-2.3.0-epfvqseegcstte2daartbg2vnscjcuef found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-epfvqseegcstte2daartbg2vnscjcuef
  Stage: 0.89s.  Cmake: 4.74s.  Build: 3m 33.83s.  Install: 1.38s.  Post-install: 0.69s.  Total: 3m 41.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-epfvqseegcstte2daartbg2vnscjcuef
==> Installing netcdf-c-4.9.2-ejlzjogmu4yvifhusg7x5kzcj63xanhw [71/77]
==> No binary for netcdf-c-4.9.2-ejlzjogmu4yvifhusg7x5kzcj63xanhw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-ejlzjogmu4yvifhusg7x5kzcj63xanhw
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 30.30s.  Build: 15.36s.  Install: 2.02s.  Post-install: 0.06s.  Total: 48.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ejlzjogmu4yvifhusg7x5kzcj63xanhw
==> Installing matio-1.5.26-vc5ubfs2evikyv44hkbjn2nhkhnojnam [72/77]
==> No binary for matio-1.5.26-vc5ubfs2evikyv44hkbjn2nhkhnojnam found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-vc5ubfs2evikyv44hkbjn2nhkhnojnam
  Stage: 0.20s.  Autoreconf: 0.00s.  Configure: 10.71s.  Build: 15.44s.  Install: 0.34s.  Post-install: 0.05s.  Total: 26.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-vc5ubfs2evikyv44hkbjn2nhkhnojnam
==> Installing cgns-4.4.0-2n7kg5oqtsggdzcusgj5yl3x2kwb77cp [73/77]
==> No binary for cgns-4.4.0-2n7kg5oqtsggdzcusgj5yl3x2kwb77cp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-2n7kg5oqtsggdzcusgj5yl3x2kwb77cp
  Stage: 0.08s.  Cmake: 2.54s.  Build: 26.66s.  Install: 0.31s.  Post-install: 0.05s.  Total: 29.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-2n7kg5oqtsggdzcusgj5yl3x2kwb77cp
==> Installing trilinos-15.0.0-pe7yf4uh3jo2f2wcj5cidparnjcchxma [74/77]
==> No binary for trilinos-15.0.0-pe7yf4uh3jo2f2wcj5cidparnjcchxma found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-pe7yf4uh3jo2f2wcj5cidparnjcchxma
  Stage: 2.87s.  Cmake: 44.91s.  Build: 30m 13.25s.  Install: 4.76s.  Post-install: 1.71s.  Total: 31m 8.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-pe7yf4uh3jo2f2wcj5cidparnjcchxma
==> Installing platoengine-develop-ayvpmyuf5brvpu5rgfwiv4gg6dckmjuw [75/77]
==> No binary for platoengine-develop-ayvpmyuf5brvpu5rgfwiv4gg6dckmjuw found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-ayvpmyuf5brvpu5rgfwiv4gg6dckmjuw/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-ayvpmyuf5brvpu5rgfwiv4gg6dckmjuw
  Stage: 0.00s.  Cmake: 10.44s.  Build: 3m 53.83s.  Install: 0.75s.  Post-install: 0.33s.  Total: 4m 5.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-ayvpmyuf5brvpu5rgfwiv4gg6dckmjuw
==> Installing platoanalyze-develop-qysm4kl3wwhn5oqjmkp5vae5qchm6h42 [76/77]
==> No binary for platoanalyze-develop-qysm4kl3wwhn5oqjmkp5vae5qchm6h42 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-qysm4kl3wwhn5oqjmkp5vae5qchm6h42/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-qysm4kl3wwhn5oqjmkp5vae5qchm6h42
  Stage: 0.00s.  Cmake: 3.81s.  Build: 19m 21.36s.  Install: 1.39s.  Post-install: 0.79s.  Total: 19m 27.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-qysm4kl3wwhn5oqjmkp5vae5qchm6h42
==> Installing morphormtests-main-urbvcphtjeefeugiiqpb33nk6j7gh5zi [77/77]
==> No binary for morphormtests-main-urbvcphtjeefeugiiqpb33nk6j7gh5zi found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-urbvcphtjeefeugiiqpb33nk6j7gh5zi/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-urbvcphtjeefeugiiqpb33nk6j7gh5zi
  Stage: 0.00s.  Cmake: 3.88s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-urbvcphtjeefeugiiqpb33nk6j7gh5zi
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.19 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....***Failed    1.65 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.28 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.03 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   21.62 sec

80% tests passed, 1 tests failed out of 5

Label Time Summary:
large    =  21.62 sec*proc (1 test)
small    =   2.15 sec*proc (4 tests)

Total Test time (real) =  23.80 sec

The following tests FAILED:
	  2 - PlatoXMLGenerator_UnitTester (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/61 Test  #1: runPlatoXMLGeneratorUnitTester ........................***Failed    1.52 sec
      Start  2: runPlatoMainUnitTester
 2/61 Test  #2: runPlatoMainUnitTester ................................   Passed   21.58 sec
      Start  3: runPlatoOperationsUnitTester
 3/61 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.27 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/61 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.01 sec
      Start  5: runPlatoToolsUnitTester
 5/61 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.20 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/61 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed   10.18 sec
      Start  7: Analyze_MassProp3D_MMA
 7/61 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  102.03 sec
      Start  8: Analyze_CompMin2D_OC
 8/61 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    7.12 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/61 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   34.09 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/61 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.96 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/61 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   31.91 sec
      Start 12: Analyze_CompMin3D_2_constraints_MMA
12/61 Test #12: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  129.96 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/61 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.19 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/61 Test #14: Analyze_DisplacementCriterion_MMA .....................   Passed  1433.47 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/61 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   73.63 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/61 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   74.01 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/61 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    2.70 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/61 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    4.09 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/61 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    3.74 sec
      Start 20: Analyze_Thermal_Opt_MMA
20/61 Test #20: Analyze_Thermal_Opt_MMA ...............................   Passed   64.45 sec
      Start 21: Analyze_Tmech_Opt_MMA
21/61 Test #21: Analyze_Tmech_Opt_MMA .................................   Passed  405.71 sec
      Start 22: Analyze_Tmech_PNorm_Opt_MMA
22/61 Test #22: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  242.58 sec
      Start 23: Analyze_VolAvgTensile_MMA
23/61 Test #23: Analyze_VolAvgTensile_MMA .............................   Passed    7.16 sec
      Start 24: Analyze_Thermomechanics_MMA_IPOPT
24/61 Test #24: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   42.19 sec
      Start 25: Analyze_MultiScenario
25/61 Test #25: Analyze_MultiScenario .................................   Passed   79.50 sec
      Start 26: Analyze_ParallelESP_MMA
26/61 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    1.48 sec
      Start 27: Elastic_Tet4_timing
27/61 Test #27: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 28: Elastic_Tet4_regression
28/61 Test #28: Elastic_Tet4_regression ...............................   Passed    4.94 sec
      Start 29: Elastic_Tri3_timing
29/61 Test #29: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 30: Elastic_Tri3_regression
30/61 Test #30: Elastic_Tri3_regression ...............................   Passed    1.85 sec
      Start 31: runBLASUnitTests
31/61 Test #31: runBLASUnitTests ......................................   Passed    1.84 sec
      Start 32: runPlatoMathHelpersUnitTests
32/61 Test #32: runPlatoMathHelpersUnitTests ..........................***Failed    1.19 sec
      Start 33: runCrsMatrixUtilsUnitTests
33/61 Test #33: runCrsMatrixUtilsUnitTests ............................   Passed    1.09 sec
      Start 34: runElementUnitTests
34/61 Test #34: runElementUnitTests ...................................   Passed    1.08 sec
      Start 35: runLinearMaterialModelUnitTests
35/61 Test #35: runLinearMaterialModelUnitTests .......................   Passed    1.09 sec
      Start 36: runMaterialBasisUnitTests
36/61 Test #36: runMaterialBasisUnitTests .............................   Passed    0.19 sec
      Start 37: runMeshMapUnitTests
37/61 Test #37: runMeshMapUnitTests ...................................   Passed    9.38 sec
      Start 38: runPlatoMaterialModelUnitTests
38/61 Test #38: runPlatoMaterialModelUnitTests ........................   Passed    1.07 sec
      Start 39: runPlatoMathTypesUnitTests
39/61 Test #39: runPlatoMathTypesUnitTests ............................   Passed    0.17 sec
      Start 40: runPlatoSpatialModelUnitTests
40/61 Test #40: runPlatoSpatialModelUnitTests .........................   Passed    1.11 sec
      Start 41: runReadDataUnitTests
41/61 Test #41: runReadDataUnitTests ..................................   Passed    1.09 sec
      Start 42: runTensorNormUnitTests
42/61 Test #42: runTensorNormUnitTests ................................   Passed    0.20 sec
      Start 43: runAugLagStressCriterionUnitTests
43/61 Test #43: runAugLagStressCriterionUnitTests .....................   Passed    1.88 sec
      Start 44: runAugLagStressUnitTests
44/61 Test #44: runAugLagStressUnitTests ..............................   Passed    2.12 sec
      Start 45: runCriterionStateResponseUnitTests
45/61 Test #45: runCriterionStateResponseUnitTests ....................   Passed    1.87 sec
      Start 46: runEllipticNitscheUnitTests
46/61 Test #46: runEllipticNitscheUnitTests ...........................   Passed    1.17 sec
      Start 47: runElastic_Tet10UnitTests
47/61 Test #47: runElastic_Tet10UnitTests .............................   Passed    1.91 sec
      Start 48: runElastostaticTotalLagrangianUnitTests
48/61 Test #48: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.13 sec
      Start 49: runElastostaticUnitTests
49/61 Test #49: runElastostaticUnitTests ..............................   Passed    1.17 sec
      Start 50: runElectroelasticUnitTests
50/61 Test #50: runElectroelasticUnitTests ............................   Passed    1.17 sec
      Start 51: runElectrostaticsUnitTests
51/61 Test #51: runElectrostaticsUnitTests ............................   Passed    1.13 sec
      Start 52: runElectroThermalUnitTests
52/61 Test #52: runElectroThermalUnitTests ............................   Passed    1.18 sec
      Start 53: runMultipointConstraintUnitTests
53/61 Test #53: runMultipointConstraintUnitTests ......................   Passed    1.82 sec
      Start 54: runSolutionFunctionUnitTests
54/61 Test #54: runSolutionFunctionUnitTests ..........................   Passed    1.09 sec
      Start 55: runSolverInterfaceUnitTests
55/61 Test #55: runSolverInterfaceUnitTests ...........................   Passed    2.39 sec
      Start 56: runThermoelasticUnitTests
56/61 Test #56: runThermoelasticUnitTests .............................   Passed    1.87 sec
      Start 57: runThermoelastostaticTotalLagrangianUnitTests
57/61 Test #57: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.16 sec
      Start 58: runThermostaticUnitTests
58/61 Test #58: runThermostaticUnitTests ..............................   Passed    1.15 sec
      Start 59: runVolumeAverageCriterionUnitTests
59/61 Test #59: runVolumeAverageCriterionUnitTests ....................   Passed    2.45 sec
      Start 60: runTachoSolverUnitTests
60/61 Test #60: runTachoSolverUnitTests ...............................   Passed    1.08 sec
      Start 61: runHelmholtzFilterUnitTests
61/61 Test #61: runHelmholtzFilterUnitTests ...........................***Exception: SegFault  1.74 sec

89% tests passed, 7 tests failed out of 61

Label Time Summary:
large     = 1707.95 sec*proc (3 tests)
medium    = 305.78 sec*proc (7 tests)
small     =  21.32 sec*proc (3 tests)

Total Test time (real) = 2843.59 sec

The following tests FAILED:
	  1 - runPlatoXMLGeneratorUnitTester (Failed)
	 17 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 18 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 19 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 26 - Analyze_ParallelESP_MMA (Failed)
	 32 - runPlatoMathHelpersUnitTests (Failed)
	 61 - runHelmholtzFilterUnitTests (SEGFAULT)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
