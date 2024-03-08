Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  59% (106/178)Updating files:  60% (107/178)Updating files:  61% (109/178)Updating files:  62% (111/178)Updating files:  63% (113/178)Updating files:  64% (114/178)Updating files:  65% (116/178)Updating files:  66% (118/178)Updating files:  67% (120/178)Updating files:  68% (122/178)Updating files:  69% (123/178)Updating files:  70% (125/178)Updating files:  71% (127/178)Updating files:  72% (129/178)Updating files:  73% (130/178)Updating files:  74% (132/178)Updating files:  75% (134/178)Updating files:  76% (136/178)Updating files:  77% (138/178)Updating files:  78% (139/178)Updating files:  79% (141/178)Updating files:  80% (143/178)Updating files:  81% (145/178)Updating files:  82% (146/178)Updating files:  83% (148/178)Updating files:  84% (150/178)Updating files:  85% (152/178)Updating files:  86% (154/178)Updating files:  87% (155/178)Updating files:  88% (157/178)Updating files:  89% (159/178)Updating files:  90% (161/178)Updating files:  91% (162/178)Updating files:  92% (164/178)Updating files:  93% (166/178)Updating files:  94% (168/178)Updating files:  95% (170/178)Updating files:  96% (171/178)Updating files:  97% (173/178)Updating files:  98% (175/178)Updating files:  99% (177/178)Updating files: 100% (178/178)Updating files: 100% (178/178), done.
Cloning into 'moris'...
==> Created environment in /projects/NT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/NT_Morph
==> Removing cached information on repositories
==> gcc@12.3.0 has been removed
==> clang@15.0.7 has been removed
==> Added repo with namespace 'plato'.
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
==> Removing cached information on repositories
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk
 -   qnfbril  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   5qcz4eh      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   ypoful5          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s5kiqjx              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   azydtag          ^zlib-ng@2.1.6%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4eperjt      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lxw2jo3          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e3xadzz              ^expat@2.6.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q5ipijg              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qvi65x                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   3nwqvbt                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   clbn2ze                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   w226haa                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
 -   fpjgv3g              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   stwee4r              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   stwsmcb      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   zputaiu          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   ebqovnb              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6vufhcn              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   i4bdp2q              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bubmruw              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   b6jjbeq              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   n6uf4ev              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kcb3wkd                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cuyjb2n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2oft6bq              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   qzur26f              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   imiaa3w      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   i4fu5xw          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   2onfkrd          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   zy6dnoe          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   gxqewun              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   lzid2yd              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   avizn2g              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   gdolpto              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   be6vxlo                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2xxsvew                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   354rokq                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   gobae75              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   mttbddr              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gwhzp4k              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   tyuwr36      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   26yuatl          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   v4p445y          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gaf7yb5              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   63x3s63          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   udv77hw          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   6sn3lwq              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pshw7az          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   q5t6zbb              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   he3yc2y                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ep5c6mz              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   x5pckos                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   hrnzpoa                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ebymwa6                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   molbiwy                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   fgptv2z                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   vrnktih              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   huh3yvl              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th [1/88]
==> No binary for gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
  Stage: 0.00s.  Install: 0.08s.  Post-install: 0.08s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [2/88]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.67s.  Configure: 8.28s.  Build: 6.76s.  Install: 0.18s.  Post-install: 0.08s.  Total: 16.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [3/88]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.41s.  Install: 0.00s.  Post-install: 0.05s.  Total: 0.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [4/88]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.56s.  Install: 17.79s.  Post-install: 0.05s.  Total: 18.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [5/88]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 18.89s.  Install: 56.15s.  Post-install: 2.65s.  Total: 1m 17.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [6/88]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 7.07s.  Build: 12.78s.  Install: 1.00s.  Post-install: 0.08s.  Total: 21.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [7/88]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.35s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.20s.  Post-install: 0.05s.  Total: 13.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n [8/88]
==> No binary for xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
  Stage: 7.45s.  Autoreconf: 0.00s.  Configure: 13.65s.  Build: 3.72s.  Install: 2.61s.  Post-install: 0.09s.  Total: 27.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [9/88]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.39s.  Edit: 0.69s.  Build: 0.53s.  Install: 0.17s.  Post-install: 0.05s.  Total: 1.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [10/88]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 7.66s.  Build: 0.86s.  Install: 0.22s.  Post-install: 0.05s.  Total: 9.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5 [11/88]
==> No binary for zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5
  Stage: 1.96s.  Autoreconf: 0.00s.  Configure: 4.65s.  Build: 1.01s.  Install: 0.12s.  Post-install: 0.07s.  Total: 7.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [12/88]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.28s.  Autoreconf: 0.00s.  Configure: 9.12s.  Build: 1.28s.  Install: 0.49s.  Post-install: 0.05s.  Total: 12.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [13/88]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 6.75s.  Build: 0.73s.  Install: 0.34s.  Post-install: 0.07s.  Total: 8.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [14/88]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 1m 1.09s.  Build: 3.45s.  Install: 1.67s.  Post-install: 0.08s.  Total: 1m 6.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [15/88]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 5.17s.  Build: 1.27s.  Install: 0.42s.  Post-install: 0.05s.  Total: 7.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [16/88]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.22s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.05s.  Total: 1.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [17/88]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 22.19s.  Build: 7.82s.  Install: 1.34s.  Post-install: 0.07s.  Total: 31.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [18/88]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.34s.  Edit: 0.00s.  Build: 1.44s.  Install: 0.15s.  Post-install: 0.05s.  Total: 2.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [19/88]
==> No binary for berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
  Stage: 1.24s.  Autoreconf: 0.00s.  Configure: 22.39s.  Build: 5.65s.  Install: 0.84s.  Post-install: 0.06s.  Total: 30.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3 [20/88]
==> No binary for pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3 found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3
  Stage: 1.53s.  Edit: 0.00s.  Build: 1.19s.  Install: 0.00s.  Post-install: 0.04s.  Total: 2.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3
==> Installing libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o [21/88]
==> No binary for libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 10.19s.  Build: 1.26s.  Install: 0.54s.  Post-install: 0.09s.  Total: 12.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
==> Installing swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx [22/88]
==> No binary for swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 12.82s.  Build: 4.18s.  Install: 7.77s.  Post-install: 0.17s.  Total: 25.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [23/88]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 0.87s.  Autoreconf: 0.00s.  Configure: 27.83s.  Build: 0.88s.  Install: 0.66s.  Post-install: 0.07s.  Total: 30.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
==> Installing ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz [24/88]
==> No binary for ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 39.36s.  Build: 14.39s.  Install: 6.72s.  Post-install: 0.51s.  Total: 1m 1.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
==> Installing nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz [25/88]
==> No binary for nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 15.64s.  Build: 3.09s.  Install: 0.60s.  Post-install: 0.13s.  Total: 20.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
==> Installing diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j [26/88]
==> No binary for diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 41.09s.  Build: 1.71s.  Install: 0.95s.  Post-install: 0.11s.  Total: 44.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
==> Installing libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg [27/88]
==> No binary for libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg
  Stage: 1.43s.  Autoreconf: 0.00s.  Configure: 9.29s.  Build: 5.21s.  Install: 0.54s.  Post-install: 0.13s.  Total: 16.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg
==> Installing expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3 [28/88]
==> No binary for expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3 found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_0/expat-2.6.0.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
  Stage: 1.64s.  Autoreconf: 0.00s.  Configure: 9.31s.  Build: 4.79s.  Install: 0.52s.  Post-install: 0.12s.  Total: 16.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
==> Installing libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp [29/88]
==> No binary for libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 10.92s.  Build: 2.01s.  Install: 0.33s.  Post-install: 0.10s.  Total: 13.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
==> Installing readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb [30/88]
==> No binary for readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 9.98s.  Build: 1.20s.  Install: 0.20s.  Post-install: 0.11s.  Total: 12.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
==> Installing m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd [31/88]
==> No binary for m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 52.05s.  Build: 3.51s.  Install: 0.91s.  Post-install: 0.10s.  Total: 57.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
==> Installing bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw [32/88]
==> No binary for bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
  Stage: 0.27s.  Install: 1.87s.  Post-install: 0.10s.  Total: 2.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
==> Installing sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p [33/88]
==> No binary for sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 6.50s.  Build: 1m 0.08s.  Install: 0.29s.  Post-install: 0.07s.  Total: 1m 7.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p
==> Installing gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx [34/88]
==> No binary for gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 8.61s.  Build: 2.17s.  Install: 1.09s.  Post-install: 0.06s.  Total: 12.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku [35/88]
==> No binary for libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 11.90s.  Build: 1.56s.  Install: 0.83s.  Post-install: 0.06s.  Total: 15.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
==> Installing bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz [36/88]
==> No binary for bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 41.21s.  Build: 1.92s.  Install: 1.64s.  Post-install: 0.10s.  Total: 45.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz
==> Installing tar-1.34-clbn2zeh3ptdett45llcs4vsdk6f4vxz [37/88]
==> No binary for tar-1.34-clbn2zeh3ptdett45llcs4vsdk6f4vxz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-clbn2zeh3ptdett45llcs4vsdk6f4vxz
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 48.35s.  Build: 3.89s.  Install: 0.90s.  Post-install: 0.07s.  Total: 53.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-clbn2zeh3ptdett45llcs4vsdk6f4vxz
==> Installing perl-5.38.0-2oft6bqrpnp6qlznungpyrpnxkm7gznp [38/88]
==> No binary for perl-5.38.0-2oft6bqrpnp6qlznungpyrpnxkm7gznp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-2oft6bqrpnp6qlznungpyrpnxkm7gznp/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-2oft6bqrpnp6qlznungpyrpnxkm7gznp/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-2oft6bqrpnp6qlznungpyrpnxkm7gznp
  Stage: 1.51s.  Configure: 1m 13.17s.  Build: 25.13s.  Install: 15.18s.  Post-install: 0.52s.  Total: 1m 55.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-2oft6bqrpnp6qlznungpyrpnxkm7gznp
==> Installing libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p [39/88]
==> No binary for libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 8.06s.  Build: 1.18s.  Install: 0.37s.  Post-install: 0.05s.  Total: 10.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
==> Installing gettext-0.22.4-q5ipijgg767hwe7i22ycccoqxw4qe5sx [40/88]
==> No binary for gettext-0.22.4-q5ipijgg767hwe7i22ycccoqxw4qe5sx found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-q5ipijgg767hwe7i22ycccoqxw4qe5sx
  Stage: 45.87s.  Autoreconf: 0.00s.  Configure: 2m 47.71s.  Build: 1m 56.86s.  Install: 28.01s.  Post-install: 0.40s.  Total: 5m 58.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-q5ipijgg767hwe7i22ycccoqxw4qe5sx
==> Installing autoconf-2.72-ebqovnbtf225gsotngiwhrvftxswx6ea [41/88]
==> No binary for autoconf-2.72-ebqovnbtf225gsotngiwhrvftxswx6ea found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-ebqovnbtf225gsotngiwhrvftxswx6ea
  Stage: 2.41s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.30s.  Install: 0.22s.  Post-install: 0.07s.  Total: 4.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-ebqovnbtf225gsotngiwhrvftxswx6ea
==> Installing openblas-0.3.26-gobae75fyk23fnixduw2kx6tr4slnmot [42/88]
==> No binary for openblas-0.3.26-gobae75fyk23fnixduw2kx6tr4slnmot found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-gobae75fyk23fnixduw2kx6tr4slnmot
  Stage: 4.16s.  Edit: 0.00s.  Build: 1m 14.97s.  Install: 2.85s.  Post-install: 0.09s.  Total: 1m 22.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-gobae75fyk23fnixduw2kx6tr4slnmot
==> Installing libxcrypt-4.4.35-fpjgv3gnolzpt7gjeu55xqumv47zbiws [43/88]
==> No binary for libxcrypt-4.4.35-fpjgv3gnolzpt7gjeu55xqumv47zbiws found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-fpjgv3gnolzpt7gjeu55xqumv47zbiws
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 9.70s.  Build: 1.82s.  Install: 0.33s.  Post-install: 0.05s.  Total: 12.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-fpjgv3gnolzpt7gjeu55xqumv47zbiws
==> Installing openssl-3.2.1-s5kiqjxylk5hlzolkzrea6mfa5kwrtad [44/88]
==> No binary for openssl-3.2.1-s5kiqjxylk5hlzolkzrea6mfa5kwrtad found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-s5kiqjxylk5hlzolkzrea6mfa5kwrtad
  Stage: 4.51s.  Install: 34.18s.  Post-install: 0.09s.  Total: 38.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-s5kiqjxylk5hlzolkzrea6mfa5kwrtad
==> Installing hwloc-2.9.1-i4bdp2qerx2batnmmiq5tqc3m6lf3dvk [45/88]
==> No binary for hwloc-2.9.1-i4bdp2qerx2batnmmiq5tqc3m6lf3dvk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-i4bdp2qerx2batnmmiq5tqc3m6lf3dvk
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 23.06s.  Build: 6.15s.  Install: 1.47s.  Post-install: 0.14s.  Total: 31.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-i4bdp2qerx2batnmmiq5tqc3m6lf3dvk
==> Installing automake-1.16.5-6vufhcn2thk7iz4rmwsinfonhwkzfbjt [46/88]
==> No binary for automake-1.16.5-6vufhcn2thk7iz4rmwsinfonhwkzfbjt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-6vufhcn2thk7iz4rmwsinfonhwkzfbjt
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 3.34s.  Build: 0.45s.  Install: 0.28s.  Post-install: 0.07s.  Total: 4.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-6vufhcn2thk7iz4rmwsinfonhwkzfbjt
==> Installing curl-8.6.0-ypoful5gdhfo7tfkqzugzfup2i7r37xn [47/88]
==> No binary for curl-8.6.0-ypoful5gdhfo7tfkqzugzfup2i7r37xn found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-ypoful5gdhfo7tfkqzugzfup2i7r37xn
  Stage: 2.18s.  Autoreconf: 0.00s.  Configure: 36.08s.  Build: 7.89s.  Install: 1.50s.  Post-install: 0.12s.  Total: 47.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-ypoful5gdhfo7tfkqzugzfup2i7r37xn
==> Installing python-3.11.7-lxw2jo37xjlmyhwz5fva4npxfvdxj6dt [48/88]
==> No binary for python-3.11.7-lxw2jo37xjlmyhwz5fva4npxfvdxj6dt found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-lxw2jo37xjlmyhwz5fva4npxfvdxj6dt
  Stage: 1.33s.  Configure: 1m 1.90s.  Build: 19.03s.  Install: 10.50s.  Post-install: 1.48s.  Total: 1m 34.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-lxw2jo37xjlmyhwz5fva4npxfvdxj6dt
==> Installing libevent-2.1.12-bubmruwxcsishin533rdx42dcawyz3iu [49/88]
==> No binary for libevent-2.1.12-bubmruwxcsishin533rdx42dcawyz3iu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-bubmruwxcsishin533rdx42dcawyz3iu
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 19.24s.  Build: 3.47s.  Install: 0.72s.  Post-install: 0.06s.  Total: 24.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-bubmruwxcsishin533rdx42dcawyz3iu
==> Installing krb5-1.20.1-kcb3wkdrpuu2fwuur6pjlxcyioqagz3n [50/88]
==> No binary for krb5-1.20.1-kcb3wkdrpuu2fwuur6pjlxcyioqagz3n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-kcb3wkdrpuu2fwuur6pjlxcyioqagz3n
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 28.56s.  Build: 17.71s.  Install: 2.30s.  Post-install: 0.09s.  Total: 49.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-kcb3wkdrpuu2fwuur6pjlxcyioqagz3n
==> Installing numactl-2.0.14-b6jjbeqhqksaszmh2pn6uoh4qrfypvae [51/88]
==> No binary for numactl-2.0.14-b6jjbeqhqksaszmh2pn6uoh4qrfypvae found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-b6jjbeqhqksaszmh2pn6uoh4qrfypvae
  Stage: 0.33s.  Autoreconf: 4.10s.  Configure: 4.70s.  Build: 1.56s.  Install: 0.55s.  Post-install: 0.06s.  Total: 11.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-b6jjbeqhqksaszmh2pn6uoh4qrfypvae
==> Installing cmake-3.27.9-5qcz4ehlattt5g6swdb75vccwgv5oqgo [52/88]
==> No binary for cmake-3.27.9-5qcz4ehlattt5g6swdb75vccwgv5oqgo found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-5qcz4ehlattt5g6swdb75vccwgv5oqgo
  Stage: 3.13s.  Bootstrap: 1m 11.46s.  Build: 1m 10.05s.  Install: 1.64s.  Post-install: 0.59s.  Total: 2m 26.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-5qcz4ehlattt5g6swdb75vccwgv5oqgo
==> Installing esp-121Lin-4eperjtqhudqqh4ryujencr2lfz5iwkl [53/88]
==> No binary for esp-121Lin-4eperjtqhudqqh4ryujencr2lfz5iwkl found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-4eperjtqhudqqh4ryujencr2lfz5iwkl
  Stage: 14.98s.  Install: 0.42s.  Post-install: 0.97s.  Total: 16.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-4eperjtqhudqqh4ryujencr2lfz5iwkl
==> Installing ninja-1.11.1-hrnzpoazyl4nydogtnuotdb2g6ysa6zf [54/88]
==> No binary for ninja-1.11.1-hrnzpoazyl4nydogtnuotdb2g6ysa6zf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-hrnzpoazyl4nydogtnuotdb2g6ysa6zf
  Stage: 0.23s.  Configure: 19.88s.  Install: 0.02s.  Post-install: 0.10s.  Total: 20.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-hrnzpoazyl4nydogtnuotdb2g6ysa6zf
==> Installing py-pip-23.1.2-vrnktihmmxu46bzngimyx6gs2x6r5cde [55/88]
==> No binary for py-pip-23.1.2-vrnktihmmxu46bzngimyx6gs2x6r5cde found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-vrnktihmmxu46bzngimyx6gs2x6r5cde
  Stage: 0.28s.  Install: 2.26s.  Post-install: 0.23s.  Total: 2.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-vrnktihmmxu46bzngimyx6gs2x6r5cde
==> Installing pmix-5.0.1-qzur26f4quozpcjq4ynsraadkv6xeaaw [56/88]
==> No binary for pmix-5.0.1-qzur26f4quozpcjq4ynsraadkv6xeaaw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-qzur26f4quozpcjq4ynsraadkv6xeaaw
  Stage: 0.98s.  Autoreconf: 0.00s.  Configure: 37.97s.  Build: 1m 5.30s.  Install: 6.52s.  Post-install: 0.13s.  Total: 1m 51.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-qzur26f4quozpcjq4ynsraadkv6xeaaw
==> Installing openssh-9.5p1-n6uf4evn7jr2td75rjwcrxnytugru6da [57/88]
==> No binary for openssh-9.5p1-n6uf4evn7jr2td75rjwcrxnytugru6da found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-n6uf4evn7jr2td75rjwcrxnytugru6da
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 52.12s.  Build: 3.06s.  Install: 0.41s.  Post-install: 0.07s.  Total: 56.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-n6uf4evn7jr2td75rjwcrxnytugru6da
==> Installing googletest-1.12.1-26yuatl33qwmo5sbjvrjkhfbmn6htvoy [58/88]
==> No binary for googletest-1.12.1-26yuatl33qwmo5sbjvrjkhfbmn6htvoy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-26yuatl33qwmo5sbjvrjkhfbmn6htvoy
  Stage: 0.53s.  Cmake: 1.34s.  Build: 8.60s.  Install: 0.17s.  Post-install: 0.06s.  Total: 10.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-26yuatl33qwmo5sbjvrjkhfbmn6htvoy
==> Installing snappy-1.1.10-2xxsvew7nrd25tzclmf4kypdenmlgbjf [59/88]
==> No binary for snappy-1.1.10-2xxsvew7nrd25tzclmf4kypdenmlgbjf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-2xxsvew7nrd25tzclmf4kypdenmlgbjf
  Stage: 0.31s.  Cmake: 4.07s.  Build: 1.23s.  Install: 0.09s.  Post-install: 0.05s.  Total: 5.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-2xxsvew7nrd25tzclmf4kypdenmlgbjf
==> Installing jsoncpp-1.9.5-63x3s63jbnhvi5huuwvlotoa6r7vjewc [60/88]
==> No binary for jsoncpp-1.9.5-63x3s63jbnhvi5huuwvlotoa6r7vjewc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-63x3s63jbnhvi5huuwvlotoa6r7vjewc
  Stage: 0.38s.  Cmake: 1.46s.  Build: 1.92s.  Install: 0.10s.  Post-install: 0.06s.  Total: 4.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-63x3s63jbnhvi5huuwvlotoa6r7vjewc
==> Installing arborx-v1.1-i4fu5xw4tmkyfbu33krrbqtvdydsacr3 [61/88]
==> No binary for arborx-v1.1-i4fu5xw4tmkyfbu33krrbqtvdydsacr3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-i4fu5xw4tmkyfbu33krrbqtvdydsacr3
  Stage: 0.25s.  Cmake: 0.36s.  Build: 0.07s.  Install: 0.09s.  Post-install: 0.06s.  Total: 0.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-i4fu5xw4tmkyfbu33krrbqtvdydsacr3
==> Installing libaec-1.0.6-354rokqtdmupeyz7i5pf6bo6mofwmlld [62/88]
==> No binary for libaec-1.0.6-354rokqtdmupeyz7i5pf6bo6mofwmlld found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-354rokqtdmupeyz7i5pf6bo6mofwmlld
  Stage: 0.37s.  Cmake: 0.81s.  Build: 0.84s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-354rokqtdmupeyz7i5pf6bo6mofwmlld
==> Installing metis-5.1.0-avizn2gfkzm57w5xmv4hc6fbhhlspq6q [63/88]
==> No binary for metis-5.1.0-avizn2gfkzm57w5xmv4hc6fbhhlspq6q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-avizn2gfkzm57w5xmv4hc6fbhhlspq6q
  Stage: 0.67s.  Cmake: 1.11s.  Build: 1.54s.  Install: 0.18s.  Post-install: 0.06s.  Total: 3.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-avizn2gfkzm57w5xmv4hc6fbhhlspq6q
==> Installing netlib-lapack-3.11.0-2onfkrdng57t4uuegagqud7w7pmg7tkm [64/88]
==> No binary for netlib-lapack-3.11.0-2onfkrdng57t4uuegagqud7w7pmg7tkm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-2onfkrdng57t4uuegagqud7w7pmg7tkm
  Stage: 0.66s.  Cmake: 5.51s.  Build: 32.32s.  Install: 0.99s.  Post-install: 0.07s.  Total: 39.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-2onfkrdng57t4uuegagqud7w7pmg7tkm
==> Installing py-wheel-0.41.2-huh3yvlxinuzd3ts2eixxqbltnk7q5zk [65/88]
==> No binary for py-wheel-0.41.2-huh3yvlxinuzd3ts2eixxqbltnk7q5zk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-huh3yvlxinuzd3ts2eixxqbltnk7q5zk
  Stage: 0.18s.  Install: 0.48s.  Post-install: 0.07s.  Total: 0.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-huh3yvlxinuzd3ts2eixxqbltnk7q5zk
==> Installing py-setuptools-68.0.0-he3yc2yelslul7pc6kykipchixdbpbz6 [66/88]
==> No binary for py-setuptools-68.0.0-he3yc2yelslul7pc6kykipchixdbpbz6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-he3yc2yelslul7pc6kykipchixdbpbz6
  Stage: 0.26s.  Install: 0.78s.  Post-install: 0.13s.  Total: 1.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-he3yc2yelslul7pc6kykipchixdbpbz6
==> Installing openmpi-5.0.2-zputaiukz3hbwl3pke5f5hnzoi3hfjnb [67/88]
==> No binary for openmpi-5.0.2-zputaiukz3hbwl3pke5f5hnzoi3hfjnb found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.2.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-zputaiukz3hbwl3pke5f5hnzoi3hfjnb
  Stage: 5.86s.  Autoreconf: 0.01s.  Configure: 2m 28.37s.  Build: 2m 24.31s.  Install: 25.31s.  Post-install: 0.49s.  Total: 5m 24.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-zputaiukz3hbwl3pke5f5hnzoi3hfjnb
==> Installing c-blosc-1.21.5-be6vxlo7hkwnc43citcgt2k5q4eejiqq [68/88]
==> No binary for c-blosc-1.21.5-be6vxlo7hkwnc43citcgt2k5q4eejiqq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-be6vxlo7hkwnc43citcgt2k5q4eejiqq
  Stage: 0.36s.  Cmake: 0.56s.  Build: 0.89s.  Install: 0.13s.  Post-install: 0.05s.  Total: 2.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-be6vxlo7hkwnc43citcgt2k5q4eejiqq
==> Installing Tpmumps-3.0.4-gaf7yb5ehhber23g2uert626opfbnnz3 [69/88]
==> No binary for Tpmumps-3.0.4-gaf7yb5ehhber23g2uert626opfbnnz3 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-gaf7yb5ehhber23g2uert626opfbnnz3
  Stage: 1.13s.  Autoreconf: 0.84s.  Configure: 7.17s.  Build: 13.84s.  Install: 0.27s.  Post-install: 0.06s.  Total: 23.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-gaf7yb5ehhber23g2uert626opfbnnz3
==> Installing py-flit-core-3.9.0-fgptv2zgxxfky3qqis27h2gnketmpvtg [70/88]
==> No binary for py-flit-core-3.9.0-fgptv2zgxxfky3qqis27h2gnketmpvtg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-fgptv2zgxxfky3qqis27h2gnketmpvtg
  Stage: 0.21s.  Install: 0.62s.  Post-install: 0.08s.  Total: 0.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-fgptv2zgxxfky3qqis27h2gnketmpvtg
==> Installing meson-1.3.2-x5pckosei22d7ts4gv4ljhh4rygsu6uu [71/88]
==> No binary for meson-1.3.2-x5pckosei22d7ts4gv4ljhh4rygsu6uu found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-x5pckosei22d7ts4gv4ljhh4rygsu6uu
  Stage: 2.13s.  Install: 1.56s.  Post-install: 0.14s.  Total: 3.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-x5pckosei22d7ts4gv4ljhh4rygsu6uu
==> Installing py-cython-3.0.8-q5t6zbbfpkc3afhqo3xlosxgppfcbw2n [72/88]
==> No binary for py-cython-3.0.8-q5t6zbbfpkc3afhqo3xlosxgppfcbw2n found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-q5t6zbbfpkc3afhqo3xlosxgppfcbw2n
  Stage: 0.81s.  Install: 2m 34.21s.  Post-install: 0.17s.  Total: 2m 35.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-q5t6zbbfpkc3afhqo3xlosxgppfcbw2n
==> Installing hdf5-1.12.2-stwsmcbx34ozjrrkqfdyj6r3njkdytgb [73/88]
==> No binary for hdf5-1.12.2-stwsmcbx34ozjrrkqfdyj6r3njkdytgb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-stwsmcbx34ozjrrkqfdyj6r3njkdytgb
  Stage: 1.10s.  Cmake: 28.88s.  Build: 22.08s.  Install: 0.74s.  Post-install: 0.20s.  Total: 53.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-stwsmcbx34ozjrrkqfdyj6r3njkdytgb
==> Installing parmetis-4.0.3-gwhzp4kb4k77rsouzjudc4qvwimledpc [74/88]
==> No binary for parmetis-4.0.3-gwhzp4kb4k77rsouzjudc4qvwimledpc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-gwhzp4kb4k77rsouzjudc4qvwimledpc
  Stage: 0.57s.  Cmake: 0.84s.  Build: 1.55s.  Install: 0.16s.  Post-install: 0.07s.  Total: 3.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-gwhzp4kb4k77rsouzjudc4qvwimledpc
==> Installing parallel-netcdf-1.12.3-mttbddrrgwegfidwav2i5vu5dvyamkim [75/88]
==> No binary for parallel-netcdf-1.12.3-mttbddrrgwegfidwav2i5vu5dvyamkim found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-mttbddrrgwegfidwav2i5vu5dvyamkim
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 30.83s.  Build: 35.14s.  Install: 1.65s.  Post-install: 0.09s.  Total: 1m 8.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-mttbddrrgwegfidwav2i5vu5dvyamkim
==> Installing ipopt-3.14.5-v4p445ylsu7zvhnixxlsc4m27cpz6fb4 [76/88]
==> No binary for ipopt-3.14.5-v4p445ylsu7zvhnixxlsc4m27cpz6fb4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-v4p445ylsu7zvhnixxlsc4m27cpz6fb4
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 14.31s.  Build: 1m 47.06s.  Install: 1.07s.  Post-install: 0.08s.  Total: 2m 3.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-v4p445ylsu7zvhnixxlsc4m27cpz6fb4
==> Installing py-packaging-23.1-molbiwylm3ccivddusva2xsny7at4dns [77/88]
==> No binary for py-packaging-23.1-molbiwylm3ccivddusva2xsny7at4dns found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-molbiwylm3ccivddusva2xsny7at4dns
  Stage: 0.33s.  Install: 0.64s.  Post-install: 0.06s.  Total: 1.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-molbiwylm3ccivddusva2xsny7at4dns
==> Installing cgns-4.4.0-gxqewun43gffeizrcbwgew543n6m4kh2 [78/88]
==> No binary for cgns-4.4.0-gxqewun43gffeizrcbwgew543n6m4kh2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-gxqewun43gffeizrcbwgew543n6m4kh2
  Stage: 0.70s.  Cmake: 2.50s.  Build: 26.56s.  Install: 0.31s.  Post-install: 0.07s.  Total: 30.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-gxqewun43gffeizrcbwgew543n6m4kh2
==> Installing matio-1.5.26-lzid2ydk2j5pft5sygiyttoqti4qrxyh [79/88]
==> No binary for matio-1.5.26-lzid2ydk2j5pft5sygiyttoqti4qrxyh found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-lzid2ydk2j5pft5sygiyttoqti4qrxyh
  Stage: 1.83s.  Autoreconf: 0.00s.  Configure: 10.63s.  Build: 15.36s.  Install: 0.33s.  Post-install: 0.08s.  Total: 28.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-lzid2ydk2j5pft5sygiyttoqti4qrxyh
==> Installing netcdf-c-4.9.2-gdolptognudgfz4x5crvdt22vaycwctz [80/88]
==> No binary for netcdf-c-4.9.2-gdolptognudgfz4x5crvdt22vaycwctz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-gdolptognudgfz4x5crvdt22vaycwctz
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 29.43s.  Build: 15.21s.  Install: 1.97s.  Post-install: 0.08s.  Total: 48.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gdolptognudgfz4x5crvdt22vaycwctz
==> Installing py-pyproject-metadata-0.7.1-ebymwa6km2ectoi4scwgjtb3j3r3kdnp [81/88]
==> No binary for py-pyproject-metadata-0.7.1-ebymwa6km2ectoi4scwgjtb3j3r3kdnp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-ebymwa6km2ectoi4scwgjtb3j3r3kdnp
  Stage: 0.18s.  Install: 0.73s.  Post-install: 0.06s.  Total: 1.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-ebymwa6km2ectoi4scwgjtb3j3r3kdnp
==> Installing trilinos-15.0.0-zy6dnoef5demmkcet42qz6imcifngyob [82/88]
==> No binary for trilinos-15.0.0-zy6dnoef5demmkcet42qz6imcifngyob found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-zy6dnoef5demmkcet42qz6imcifngyob
  Stage: 36.53s.  Cmake: 18.04s.  Build: 11m 11.85s.  Install: 3.75s.  Post-install: 1.41s.  Total: 12m 12.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-zy6dnoef5demmkcet42qz6imcifngyob
==> Installing py-meson-python-0.15.0-ep5c6mzcm7kh35v64x2hq4ieh6qxhudi [83/88]
==> No binary for py-meson-python-0.15.0-ep5c6mzcm7kh35v64x2hq4ieh6qxhudi found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-ep5c6mzcm7kh35v64x2hq4ieh6qxhudi
  Stage: 0.74s.  Install: 1.20s.  Post-install: 0.06s.  Total: 2.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-ep5c6mzcm7kh35v64x2hq4ieh6qxhudi
==> Installing py-numpy-1.26.4-pshw7az4gx722dfj4glnshywfm4qm2gm [84/88]
==> No binary for py-numpy-1.26.4-pshw7az4gx722dfj4glnshywfm4qm2gm found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-pshw7az4gx722dfj4glnshywfm4qm2gm
  Stage: 1.33s.  Install: 50.31s.  Post-install: 0.32s.  Total: 52.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-pshw7az4gx722dfj4glnshywfm4qm2gm
==> Installing nlopt-2.7.1-udv77hwcpuawliaqqjk7i5bjd232cuvl [85/88]
==> No binary for nlopt-2.7.1-udv77hwcpuawliaqqjk7i5bjd232cuvl found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-udv77hwcpuawliaqqjk7i5bjd232cuvl
  Stage: 1.95s.  Cmake: 4.68s.  Build: 7.76s.  Install: 0.20s.  Post-install: 0.07s.  Total: 14.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-udv77hwcpuawliaqqjk7i5bjd232cuvl
==> Installing platoengine-develop-tyuwr365uayy6xikulrlrgkfsjepmzjq [86/88]
==> No binary for platoengine-develop-tyuwr365uayy6xikulrlrgkfsjepmzjq found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-tyuwr365uayy6xikulrlrgkfsjepmzjq
  Stage: 0.00s.  Cmake: 3.90s.  Build: 1m 44.39s.  Install: 0.60s.  Post-install: 0.26s.  Total: 1m 49.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-tyuwr365uayy6xikulrlrgkfsjepmzjq
==> Installing platoanalyze-develop-imiaa3wl6mgjkafidhtk5bgkl25roctg [87/88]
==> No binary for platoanalyze-develop-imiaa3wl6mgjkafidhtk5bgkl25roctg found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-imiaa3wl6mgjkafidhtk5bgkl25roctg
  Stage: 0.00s.  Cmake: 3.25s.  Build: 7m 9.24s.  Install: 0.87s.  Post-install: 0.32s.  Total: 7m 13.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-imiaa3wl6mgjkafidhtk5bgkl25roctg
==> Installing morphormtests-main-qnfbrilti5wg5xve24endfyumbf5vtdh [88/88]
==> No binary for morphormtests-main-qnfbrilti5wg5xve24endfyumbf5vtdh found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-qnfbrilti5wg5xve24endfyumbf5vtdh
  Stage: 0.00s.  Cmake: 0.85s.  Build: 0.03s.  Install: 0.07s.  Post-install: 0.09s.  Total: 1.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-qnfbrilti5wg5xve24endfyumbf5vtdh
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-tyuwr36

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-tyuwr36
Test project /projects/NT_Morph/engine/spack-build-tyuwr36
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.06 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.11 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.27 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.27 sec*proc (1 test)
small    =   1.27 sec*proc (4 tests)

Total Test time (real) =  15.55 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-qnfbril

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-qnfbril
Test project /projects/NT_Morph/morphormtests/spack-build-qnfbril
      Start  1: runPlatoXMLGeneratorUnitTester
 1/60 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    0.95 sec
      Start  2: runPlatoMainUnitTester
 2/60 Test  #2: runPlatoMainUnitTester ................................   Passed   14.46 sec
      Start  3: runPlatoOperationsUnitTester
 3/60 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.12 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/60 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/60 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/60 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.90 sec
      Start  7: Analyze_MassProp3D_MMA
 7/60 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  139.60 sec
      Start  8: Analyze_CompMin2D_OC
 8/60 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.84 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/60 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   38.14 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/60 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.61 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/60 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.40 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/60 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  112.51 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/60 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.91 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/60 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  272.23 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/60 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................***Failed    0.09 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/60 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........***Failed    0.10 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/60 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    0.64 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/60 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    0.70 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/60 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    0.68 sec
      Start 20: Analyze_Uncertain_Load_OC
20/60 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    0.39 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/60 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   34.44 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/60 Test #22: Analyze_Tmech_Opt_MMA .................................   Passed  846.67 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/60 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  1683.49 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/60 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    6.18 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/60 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   79.32 sec
      Start 26: Analyze_MultiScenario
26/60 Test #26: Analyze_MultiScenario .................................   Passed  158.63 sec
      Start 27: Analyze_ParallelESP_MMA
27/60 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.39 sec
      Start 28: Elastic_Tet4_timing
28/60 Test #28: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 29: Elastic_Tet4_regression
29/60 Test #29: Elastic_Tet4_regression ...............................   Passed    7.92 sec
      Start 30: runBLASUnitTests
30/60 Test #30: runBLASUnitTests ......................................   Passed    0.16 sec
      Start 31: runPlatoMathHelpersUnitTests
31/60 Test #31: runPlatoMathHelpersUnitTests ..........................***Failed    0.22 sec
      Start 32: runCrsMatrixUtilsUnitTests
32/60 Test #32: runCrsMatrixUtilsUnitTests ............................   Passed    0.16 sec
      Start 33: runElementUnitTests
33/60 Test #33: runElementUnitTests ...................................   Passed    0.16 sec
      Start 34: runLinearMaterialModelUnitTests
34/60 Test #34: runLinearMaterialModelUnitTests .......................   Passed    0.15 sec
      Start 35: runMaterialBasisUnitTests
35/60 Test #35: runMaterialBasisUnitTests .............................   Passed    0.09 sec
      Start 36: runMeshMapUnitTests
36/60 Test #36: runMeshMapUnitTests ...................................***Failed    8.59 sec
      Start 37: runPlatoMaterialModelUnitTests
37/60 Test #37: runPlatoMaterialModelUnitTests ........................   Passed    0.15 sec
      Start 38: runPlatoMathTypesUnitTests
38/60 Test #38: runPlatoMathTypesUnitTests ............................   Passed    0.07 sec
      Start 39: runPlatoSpatialModelUnitTests
39/60 Test #39: runPlatoSpatialModelUnitTests .........................   Passed    0.22 sec
      Start 40: runReadDataUnitTests
40/60 Test #40: runReadDataUnitTests ..................................   Passed    0.17 sec
      Start 41: runTensorNormUnitTests
41/60 Test #41: runTensorNormUnitTests ................................   Passed    0.08 sec
      Start 42: runAugLagStressCriterionUnitTests
42/60 Test #42: runAugLagStressCriterionUnitTests .....................   Passed    0.19 sec
      Start 43: runAugLagStressUnitTests
43/60 Test #43: runAugLagStressUnitTests ..............................   Passed    0.22 sec
      Start 44: runCriterionStateResponseUnitTests
44/60 Test #44: runCriterionStateResponseUnitTests ....................   Passed    0.16 sec
      Start 45: runEllipticNitscheUnitTests
45/60 Test #45: runEllipticNitscheUnitTests ...........................   Passed    0.18 sec
      Start 46: runElastic_Tet10UnitTests
46/60 Test #46: runElastic_Tet10UnitTests .............................   Passed    0.23 sec
      Start 47: runElastostaticTotalLagrangianUnitTests
47/60 Test #47: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.21 sec
      Start 48: runElastostaticUnitTests
48/60 Test #48: runElastostaticUnitTests ..............................   Passed    0.22 sec
      Start 49: runElectroelasticUnitTests
49/60 Test #49: runElectroelasticUnitTests ............................   Passed    0.14 sec
      Start 50: runElectrostaticsUnitTests
50/60 Test #50: runElectrostaticsUnitTests ............................   Passed    0.19 sec
      Start 51: runElectroThermalUnitTests
51/60 Test #51: runElectroThermalUnitTests ............................   Passed    0.18 sec
      Start 52: runMultipointConstraintUnitTests
52/60 Test #52: runMultipointConstraintUnitTests ......................   Passed    0.18 sec
      Start 53: runSolutionFunctionUnitTests
53/60 Test #53: runSolutionFunctionUnitTests ..........................   Passed    0.17 sec
      Start 54: runSolverInterfaceUnitTests
54/60 Test #54: runSolverInterfaceUnitTests ...........................   Passed    0.23 sec
      Start 55: runThermoelasticUnitTests
55/60 Test #55: runThermoelasticUnitTests .............................   Passed    0.17 sec
      Start 56: runThermoelastostaticTotalLagrangianUnitTests
56/60 Test #56: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.21 sec
      Start 57: runThermostaticUnitTests
57/60 Test #57: runThermostaticUnitTests ..............................   Passed    0.20 sec
      Start 58: runVolumeAverageCriterionUnitTests
58/60 Test #58: runVolumeAverageCriterionUnitTests ....................   Passed    0.23 sec
      Start 59: runTachoSolverUnitTests
59/60 Test #59: runTachoSolverUnitTests ...............................   Passed    0.16 sec
      Start 60: runHelmholtzFilterUnitTests
60/60 Test #60: runHelmholtzFilterUnitTests ...........................   Passed    0.25 sec

83% tests passed, 10 tests failed out of 60

Label Time Summary:
large     = 2005.12 sec*proc (3 tests)
medium    = 225.68 sec*proc (8 tests)
small     =  19.70 sec*proc (3 tests)

Total Test time (real) = 3487.40 sec

The following tests FAILED:
	 14 - Analyze_DisplacementCriterion_MMA (Failed)
	 15 - Analyze_FixedBlocks_NoEnforceBounds_OC (Failed)
	 16 - Analyze_FixedBlocks_DefaultEnforceBounds_OC (Failed)
	 17 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 18 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 19 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 20 - Analyze_Uncertain_Load_OC (Failed)
	 27 - Analyze_ParallelESP_MMA (Failed)
	 31 - runPlatoMathHelpersUnitTests (Failed)
	 36 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-qnfbril/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   bpdk47h  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  5qcz4eh      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  ypoful5          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  s5kiqjx              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  azydtag          ^zlib-ng@2.1.6%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dijc5kf      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3nwqvbt          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qvi65x              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  4eperjt      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lxw2jo3          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e3xadzz              ^expat@2.6.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  q5ipijg              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  clbn2ze                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  w226haa                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  fpjgv3g              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  stwee4r              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   52epsry      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   c4s6mn3          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  ebqovnb              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6vufhcn              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   77fasg4              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bubmruw              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  b6jjbeq              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  n6uf4ev              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  kcb3wkd                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cuyjb2n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2oft6bq              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   t7jo35c              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s6b4pbd      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   bxsovd4          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  i4fu5xw          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  2onfkrd          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   3jnho4s          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   wiz3rjc              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   wqw2kez              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mv7otpd              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  avizn2g              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   3n3qcmo              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  be6vxlo                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2xxsvew                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  354rokq                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  gobae75              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   lbo52pq              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6vmbrdu              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   xhydrt3      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  26yuatl          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  v4p445y          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gaf7yb5              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  63x3s63          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  udv77hw          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  6sn3lwq              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pshw7az          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  q5t6zbb              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  he3yc2y                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ep5c6mz              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  x5pckos                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  hrnzpoa                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ebymwa6                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  molbiwy                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  fgptv2z                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  vrnktih              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  huh3yvl              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-fpjgv3gnolzpt7gjeu55xqumv47zbiws
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-26yuatl33qwmo5sbjvrjkhfbmn6htvoy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-b6jjbeqhqksaszmh2pn6uoh4qrfypvae
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-354rokqtdmupeyz7i5pf6bo6mofwmlld
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-63x3s63jbnhvi5huuwvlotoa6r7vjewc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-i4fu5xw4tmkyfbu33krrbqtvdydsacr3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-2xxsvew7nrd25tzclmf4kypdenmlgbjf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-gobae75fyk23fnixduw2kx6tr4slnmot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-2onfkrdng57t4uuegagqud7w7pmg7tkm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-s5kiqjxylk5hlzolkzrea6mfa5kwrtad
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-avizn2gfkzm57w5xmv4hc6fbhhlspq6q
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-be6vxlo7hkwnc43citcgt2k5q4eejiqq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-bubmruwxcsishin533rdx42dcawyz3iu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-ypoful5gdhfo7tfkqzugzfup2i7r37xn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-gaf7yb5ehhber23g2uert626opfbnnz3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-clbn2zeh3ptdett45llcs4vsdk6f4vxz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-2oft6bqrpnp6qlznungpyrpnxkm7gznp
==> Installing cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r [50/76]
==> No binary for cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r
  Stage: 1m 45.12s.  Install: 1m 41.36s.  Post-install: 7.62s.  Total: 3m 34.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-5qcz4ehlattt5g6swdb75vccwgv5oqgo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-v4p445ylsu7zvhnixxlsc4m27cpz6fb4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-q5ipijgg767hwe7i22ycccoqxw4qe5sx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-6vufhcn2thk7iz4rmwsinfonhwkzfbjt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-ebqovnbtf225gsotngiwhrvftxswx6ea
==> Installing kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e [56/76]
==> No binary for kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e
  Stage: 0.88s.  Install: 0.00s.  Post-install: 0.05s.  Total: 0.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e
==> Installing hwloc-2.9.1-77fasg4kawmak4nnvesh3j7r77gvbr2w [57/76]
==> No binary for hwloc-2.9.1-77fasg4kawmak4nnvesh3j7r77gvbr2w found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-77fasg4kawmak4nnvesh3j7r77gvbr2w
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 24.58s.  Build: 6.29s.  Install: 1.43s.  Post-install: 0.14s.  Total: 32.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-77fasg4kawmak4nnvesh3j7r77gvbr2w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-lxw2jo37xjlmyhwz5fva4npxfvdxj6dt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-kcb3wkdrpuu2fwuur6pjlxcyioqagz3n
==> Installing pmix-5.0.1-t7jo35cdzcvsu72cwcofbsebmfzaxn34 [60/76]
==> No binary for pmix-5.0.1-t7jo35cdzcvsu72cwcofbsebmfzaxn34 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-t7jo35cdzcvsu72cwcofbsebmfzaxn34
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 38.20s.  Build: 1m 6.01s.  Install: 6.60s.  Post-install: 0.13s.  Total: 1m 51.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-t7jo35cdzcvsu72cwcofbsebmfzaxn34
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-4eperjtqhudqqh4ryujencr2lfz5iwkl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-pshw7az4gx722dfj4glnshywfm4qm2gm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-n6uf4evn7jr2td75rjwcrxnytugru6da
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-udv77hwcpuawliaqqjk7i5bjd232cuvl
==> Installing openmpi-5.0.2-c4s6mn35ishezezrsn54hbn4kabo64ym [65/76]
==> No binary for openmpi-5.0.2-c4s6mn35ishezezrsn54hbn4kabo64ym found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ee/ee46ad8eeee2c3ff70772160bff877cbf38c330a0bc3b3ddc811648b3396698f.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-c4s6mn35ishezezrsn54hbn4kabo64ym
  Stage: 4.22s.  Autoreconf: 0.00s.  Configure: 2m 29.23s.  Build: 2m 24.09s.  Install: 25.47s.  Post-install: 0.50s.  Total: 5m 23.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-c4s6mn35ishezezrsn54hbn4kabo64ym
==> Installing amgx-2.3.0-bxsovd4zcgw3jc3ue34i7gpg5nhwp2vu [66/76]
==> No binary for amgx-2.3.0-bxsovd4zcgw3jc3ue34i7gpg5nhwp2vu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-bxsovd4zcgw3jc3ue34i7gpg5nhwp2vu
  Stage: 0.75s.  Cmake: 4.82s.  Build: 3m 32.96s.  Install: 1.42s.  Post-install: 0.71s.  Total: 3m 40.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-bxsovd4zcgw3jc3ue34i7gpg5nhwp2vu
==> Installing parallel-netcdf-1.12.3-lbo52pqgabalocmhhrimjdvvvwu4zkia [67/76]
==> No binary for parallel-netcdf-1.12.3-lbo52pqgabalocmhhrimjdvvvwu4zkia found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-lbo52pqgabalocmhhrimjdvvvwu4zkia
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 31.50s.  Build: 35.21s.  Install: 1.63s.  Post-install: 0.09s.  Total: 1m 8.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-lbo52pqgabalocmhhrimjdvvvwu4zkia
==> Installing hdf5-1.12.2-52epsryvkyfvfw5oz2ygvw3xtonhvmch [68/76]
==> No binary for hdf5-1.12.2-52epsryvkyfvfw5oz2ygvw3xtonhvmch found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-52epsryvkyfvfw5oz2ygvw3xtonhvmch
  Stage: 0.25s.  Cmake: 28.99s.  Build: 22.09s.  Install: 0.70s.  Post-install: 0.20s.  Total: 52.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-52epsryvkyfvfw5oz2ygvw3xtonhvmch
==> Installing parmetis-4.0.3-6vmbrduoi3aixidtiafzcxyq6iibnmd5 [69/76]
==> No binary for parmetis-4.0.3-6vmbrduoi3aixidtiafzcxyq6iibnmd5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-6vmbrduoi3aixidtiafzcxyq6iibnmd5
  Stage: 0.14s.  Cmake: 0.87s.  Build: 1.60s.  Install: 0.16s.  Post-install: 0.07s.  Total: 2.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-6vmbrduoi3aixidtiafzcxyq6iibnmd5
==> Installing netcdf-c-4.9.2-3n3qcmodi3jg7s5mkgboptlpc3sjckkf [70/76]
==> No binary for netcdf-c-4.9.2-3n3qcmodi3jg7s5mkgboptlpc3sjckkf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-3n3qcmodi3jg7s5mkgboptlpc3sjckkf
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 29.70s.  Build: 15.18s.  Install: 1.99s.  Post-install: 0.08s.  Total: 47.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-3n3qcmodi3jg7s5mkgboptlpc3sjckkf
==> Installing matio-1.5.26-mv7otpdsm7yljqe5o7hjtucelhp3piaj [71/76]
==> No binary for matio-1.5.26-mv7otpdsm7yljqe5o7hjtucelhp3piaj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-mv7otpdsm7yljqe5o7hjtucelhp3piaj
  Stage: 0.12s.  Autoreconf: 0.00s.  Configure: 10.56s.  Build: 15.33s.  Install: 0.35s.  Post-install: 0.08s.  Total: 26.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-mv7otpdsm7yljqe5o7hjtucelhp3piaj
==> Installing cgns-4.4.0-wiz3rjcb3jqak35eeact5nqtrnvbrreo [72/76]
==> No binary for cgns-4.4.0-wiz3rjcb3jqak35eeact5nqtrnvbrreo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-wiz3rjcb3jqak35eeact5nqtrnvbrreo
  Stage: 0.07s.  Cmake: 2.56s.  Build: 26.65s.  Install: 0.32s.  Post-install: 0.07s.  Total: 29.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-wiz3rjcb3jqak35eeact5nqtrnvbrreo
==> Installing trilinos-15.0.0-3jnho4sqiin4mudtz7j5uq57lreqa5nu [73/76]
==> No binary for trilinos-15.0.0-3jnho4sqiin4mudtz7j5uq57lreqa5nu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-3jnho4sqiin4mudtz7j5uq57lreqa5nu
  Stage: 3.00s.  Cmake: 45.10s.  Build: 29m 48.88s.  Install: 4.67s.  Post-install: 1.70s.  Total: 30m 44.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-3jnho4sqiin4mudtz7j5uq57lreqa5nu
==> Installing platoengine-develop-xhydrt3dbbyada7q5xwfdlxcpir3uttb [74/76]
==> No binary for platoengine-develop-xhydrt3dbbyada7q5xwfdlxcpir3uttb found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-xhydrt3dbbyada7q5xwfdlxcpir3uttb
  Stage: 0.00s.  Cmake: 10.52s.  Build: 3m 45.57s.  Install: 0.72s.  Post-install: 0.33s.  Total: 3m 57.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-xhydrt3dbbyada7q5xwfdlxcpir3uttb
==> Installing platoanalyze-develop-s6b4pbdk6xppyf5efd7xxn4f5lzxmr7s [75/76]
==> No binary for platoanalyze-develop-s6b4pbdk6xppyf5efd7xxn4f5lzxmr7s found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-s6b4pbdk6xppyf5efd7xxn4f5lzxmr7s
  Stage: 0.00s.  Cmake: 3.89s.  Build: 19m 30.72s.  Install: 1.36s.  Post-install: 0.81s.  Total: 19m 37.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-s6b4pbdk6xppyf5efd7xxn4f5lzxmr7s
==> Installing morphormtests-main-bpdk47h3hex33wgiajposhlj2ec3kn25 [76/76]
==> No binary for morphormtests-main-bpdk47h3hex33wgiajposhlj2ec3kn25 found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-bpdk47h3hex33wgiajposhlj2ec3kn25
  Stage: 0.00s.  Cmake: 3.84s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.09s.  Total: 4.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bpdk47h3hex33wgiajposhlj2ec3kn25
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-xhydrt3

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-xhydrt3
Test project /projects/NT_Morph/engine/spack-build-xhydrt3
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.20 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.51 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.27 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   22.03 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  22.03 sec*proc (1 test)
small    =   1.98 sec*proc (4 tests)

Total Test time (real) =  24.02 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-bpdk47h

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-bpdk47h
Test project /projects/NT_Morph/morphormtests/spack-build-bpdk47h
      Start  1: runPlatoXMLGeneratorUnitTester
 1/60 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.35 sec
      Start  2: runPlatoMainUnitTester
 2/60 Test  #2: runPlatoMainUnitTester ................................   Passed   22.00 sec
      Start  3: runPlatoOperationsUnitTester
 3/60 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.25 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/60 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.01 sec
      Start  5: runPlatoToolsUnitTester
 5/60 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.20 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/60 Test  #6: Analyze_CompMin3D_Restart_OC ..........................***Failed    1.56 sec
      Start  7: Analyze_MassProp3D_MMA
 7/60 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  100.77 sec
      Start  8: Analyze_CompMin2D_OC
 8/60 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    7.25 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/60 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   34.11 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/60 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.94 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/60 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   31.89 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/60 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed   58.81 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/60 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.19 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/60 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  821.61 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/60 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................***Failed    0.20 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/60 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........***Failed    0.20 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/60 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.86 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/60 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.89 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/60 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.84 sec
      Start 20: Analyze_Uncertain_Load_OC
20/60 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    1.67 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/60 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   64.24 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/60 Test #22: Analyze_Tmech_Opt_MMA .................................   Passed  404.67 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/60 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  798.17 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/60 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    7.16 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/60 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   42.20 sec
      Start 26: Analyze_MultiScenario
26/60 Test #26: Analyze_MultiScenario .................................   Passed   79.50 sec
      Start 27: Analyze_ParallelESP_MMA
27/60 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    1.53 sec
      Start 28: Elastic_Tet4_timing
28/60 Test #28: Elastic_Tet4_timing ...................................   Passed    0.02 sec
      Start 29: Elastic_Tet4_regression
29/60 Test #29: Elastic_Tet4_regression ...............................   Passed    5.02 sec
      Start 30: runBLASUnitTests
30/60 Test #30: runBLASUnitTests ......................................   Passed    1.92 sec
      Start 31: runPlatoMathHelpersUnitTests
31/60 Test #31: runPlatoMathHelpersUnitTests ..........................***Failed    1.16 sec
      Start 32: runCrsMatrixUtilsUnitTests
32/60 Test #32: runCrsMatrixUtilsUnitTests ............................   Passed    1.08 sec
      Start 33: runElementUnitTests
33/60 Test #33: runElementUnitTests ...................................   Passed    1.13 sec
      Start 34: runLinearMaterialModelUnitTests
34/60 Test #34: runLinearMaterialModelUnitTests .......................   Passed    1.10 sec
      Start 35: runMaterialBasisUnitTests
35/60 Test #35: runMaterialBasisUnitTests .............................   Passed    0.19 sec
      Start 36: runMeshMapUnitTests
36/60 Test #36: runMeshMapUnitTests ...................................   Passed    9.45 sec
      Start 37: runPlatoMaterialModelUnitTests
37/60 Test #37: runPlatoMaterialModelUnitTests ........................   Passed    1.12 sec
      Start 38: runPlatoMathTypesUnitTests
38/60 Test #38: runPlatoMathTypesUnitTests ............................   Passed    0.19 sec
      Start 39: runPlatoSpatialModelUnitTests
39/60 Test #39: runPlatoSpatialModelUnitTests .........................   Passed    1.12 sec
      Start 40: runReadDataUnitTests
40/60 Test #40: runReadDataUnitTests ..................................   Passed    1.14 sec
      Start 41: runTensorNormUnitTests
41/60 Test #41: runTensorNormUnitTests ................................   Passed    0.19 sec
      Start 42: runAugLagStressCriterionUnitTests
42/60 Test #42: runAugLagStressCriterionUnitTests .....................   Passed    1.88 sec
      Start 43: runAugLagStressUnitTests
43/60 Test #43: runAugLagStressUnitTests ..............................   Passed    2.03 sec
      Start 44: runCriterionStateResponseUnitTests
44/60 Test #44: runCriterionStateResponseUnitTests ....................Subprocess aborted***Exception:   1.97 sec
      Start 45: runEllipticNitscheUnitTests
45/60 Test #45: runEllipticNitscheUnitTests ...........................   Passed    1.21 sec
      Start 46: runElastic_Tet10UnitTests
46/60 Test #46: runElastic_Tet10UnitTests .............................   Passed    1.91 sec
      Start 47: runElastostaticTotalLagrangianUnitTests
47/60 Test #47: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.12 sec
      Start 48: runElastostaticUnitTests
48/60 Test #48: runElastostaticUnitTests ..............................   Passed    1.16 sec
      Start 49: runElectroelasticUnitTests
49/60 Test #49: runElectroelasticUnitTests ............................   Passed    1.13 sec
      Start 50: runElectrostaticsUnitTests
50/60 Test #50: runElectrostaticsUnitTests ............................   Passed    1.17 sec
      Start 51: runElectroThermalUnitTests
51/60 Test #51: runElectroThermalUnitTests ............................   Passed    1.12 sec
      Start 52: runMultipointConstraintUnitTests
52/60 Test #52: runMultipointConstraintUnitTests ......................***Exception: SegFault  1.80 sec
      Start 53: runSolutionFunctionUnitTests
53/60 Test #53: runSolutionFunctionUnitTests ..........................   Passed    1.09 sec
      Start 54: runSolverInterfaceUnitTests
54/60 Test #54: runSolverInterfaceUnitTests ...........................   Passed    2.43 sec
      Start 55: runThermoelasticUnitTests
55/60 Test #55: runThermoelasticUnitTests .............................   Passed    1.81 sec
      Start 56: runThermoelastostaticTotalLagrangianUnitTests
56/60 Test #56: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.15 sec
      Start 57: runThermostaticUnitTests
57/60 Test #57: runThermostaticUnitTests ..............................Subprocess aborted***Exception:   1.21 sec
      Start 58: runVolumeAverageCriterionUnitTests
58/60 Test #58: runVolumeAverageCriterionUnitTests ....................   Passed    2.42 sec
      Start 59: runTachoSolverUnitTests
59/60 Test #59: runTachoSolverUnitTests ...............................   Passed    1.09 sec
      Start 60: runHelmholtzFilterUnitTests
60/60 Test #60: runHelmholtzFilterUnitTests ...........................   Passed    1.90 sec

78% tests passed, 13 tests failed out of 60

Label Time Summary:
large     = 1651.66 sec*proc (3 tests)
medium    = 156.03 sec*proc (8 tests)
small     =  21.29 sec*proc (3 tests)

Total Test time (real) = 2553.50 sec

The following tests FAILED:
	  6 - Analyze_CompMin3D_Restart_OC (Failed)
	 14 - Analyze_DisplacementCriterion_MMA (Failed)
	 15 - Analyze_FixedBlocks_NoEnforceBounds_OC (Failed)
	 16 - Analyze_FixedBlocks_DefaultEnforceBounds_OC (Failed)
	 17 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 18 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 19 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 20 - Analyze_Uncertain_Load_OC (Failed)
	 27 - Analyze_ParallelESP_MMA (Failed)
	 31 - runPlatoMathHelpersUnitTests (Failed)
	 44 - runCriterionStateResponseUnitTests (Subprocess aborted)
	 52 - runMultipointConstraintUnitTests (SEGFAULT)
	 57 - runThermostaticUnitTests (Subprocess aborted)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-bpdk47h/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
