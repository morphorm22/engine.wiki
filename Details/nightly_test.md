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
 -   z375atg  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   l6jytvh      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   bmiwgr2          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   as2h5kt              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7cu46sl      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cqkvn6t          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e3xadzz              ^expat@2.6.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   latxjyf              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qvi65x                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   i5j7kz4                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jnnjptd                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   gbw7ves                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
 -   qyyk4yv              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   idhpwvz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfzfrh5      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   idsfwzr          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   h4mtalz              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xtfi3dl              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   a6mx4ru              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   eqvxua6              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   kyfjvr2              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   tbvlbxp              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q46u3lf                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cuyjb2n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e3fljd6              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   yiuffsw              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   p3najt2      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   px2l4sj          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   llsocx6          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   tmcgp4m          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   yerufgw              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   t6acl46              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w3nkh42              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   wql33ci              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   k2b626e                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   epj2z64                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   pcp6d4a                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   vfpwnl7              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   u62pd4u              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fwc3m27              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   6my5guj      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   ylbdhog          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   sfgzfuw          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   usmxi4x              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   erc6rub          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ihnmnlb          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t5lsk2u          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   7gw6xwi              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   44gsja3                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   klk3vwe              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   epi67vb                  ^meson@1.2.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd,ae59765 arch=linux-ubuntu22.04-cascadelake
 -   4jub66u                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   5pfvk3f                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   nmiiu63                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   mgmmjt4                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   hvr5e4r              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   hxb6oxp              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th [1/88]
==> No binary for gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.08s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [2/88]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.54s.  Install: 17.94s.  Post-install: 0.05s.  Total: 18.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [3/88]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 19.18s.  Install: 56.70s.  Post-install: 2.63s.  Total: 1m 18.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [4/88]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.41s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [5/88]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.61s.  Configure: 8.15s.  Build: 6.72s.  Install: 0.18s.  Post-install: 0.08s.  Total: 15.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [6/88]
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
  Stage: 1.54s.  Autoreconf: 0.00s.  Configure: 22.63s.  Build: 5.65s.  Install: 0.83s.  Post-install: 0.06s.  Total: 30.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [7/88]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 22.08s.  Build: 7.79s.  Install: 1.31s.  Post-install: 0.09s.  Total: 31.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [8/88]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.55s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.44s.  Post-install: 0.05s.  Total: 14.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [9/88]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 6.78s.  Build: 0.79s.  Install: 0.35s.  Post-install: 0.05s.  Total: 8.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
==> Installing zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 [10/88]
==> No binary for zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
  Stage: 2.07s.  Autoreconf: 0.00s.  Configure: 4.82s.  Build: 0.99s.  Install: 0.12s.  Post-install: 0.05s.  Total: 8.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [11/88]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 1m 0.68s.  Build: 3.48s.  Install: 1.77s.  Post-install: 0.07s.  Total: 1m 6.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [12/88]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.48s.  Edit: 0.00s.  Build: 1.44s.  Install: 0.15s.  Post-install: 0.05s.  Total: 2.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [13/88]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 5.18s.  Build: 1.32s.  Install: 0.39s.  Post-install: 0.05s.  Total: 7.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [14/88]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.55s.  Edit: 0.72s.  Build: 0.52s.  Install: 0.17s.  Post-install: 0.05s.  Total: 2.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [15/88]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.31s.  Autoreconf: 0.00s.  Configure: 9.15s.  Build: 1.29s.  Install: 0.48s.  Post-install: 0.05s.  Total: 12.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [16/88]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 6.98s.  Build: 12.75s.  Install: 0.98s.  Post-install: 0.08s.  Total: 21.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [17/88]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 7.68s.  Build: 0.87s.  Install: 0.23s.  Post-install: 0.05s.  Total: 9.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n [18/88]
==> No binary for xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
  Stage: 7.53s.  Autoreconf: 0.00s.  Configure: 13.70s.  Build: 3.70s.  Install: 2.63s.  Post-install: 0.09s.  Total: 27.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [19/88]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.05s.  Total: 2.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j [20/88]
==> No binary for diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 40.94s.  Build: 1.73s.  Install: 0.99s.  Post-install: 0.06s.  Total: 44.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
==> Installing libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o [21/88]
==> No binary for libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 10.04s.  Build: 1.26s.  Install: 0.53s.  Post-install: 0.09s.  Total: 12.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
==> Installing pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn [22/88]
==> No binary for pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
  Stage: 1.66s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.05s.  Total: 2.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
==> Installing nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz [23/88]
==> No binary for nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 15.59s.  Build: 3.00s.  Install: 0.59s.  Post-install: 0.07s.  Total: 20.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
==> Installing ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz [24/88]
==> No binary for ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 39.35s.  Build: 14.36s.  Install: 6.73s.  Post-install: 0.52s.  Total: 1m 1.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [25/88]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 27.58s.  Build: 0.89s.  Install: 0.66s.  Post-install: 0.12s.  Total: 30.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
==> Installing swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh [26/88]
==> No binary for swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
  Stage: 0.97s.  Autoreconf: 0.00s.  Configure: 12.76s.  Build: 4.14s.  Install: 7.77s.  Post-install: 0.22s.  Total: 25.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
==> Installing libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b [27/88]
==> No binary for libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-i5j7kz4hqyatsv77yaklfjt2egcckb3b/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b
  Stage: 1.54s.  Autoreconf: 0.00s.  Configure: 9.30s.  Build: 5.14s.  Install: 0.53s.  Post-install: 0.13s.  Total: 16.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b
==> Installing bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw [28/88]
==> No binary for bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
  Stage: 0.39s.  Install: 1.93s.  Post-install: 0.11s.  Total: 2.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
==> Installing m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd [29/88]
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
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 52.19s.  Build: 3.49s.  Install: 1.00s.  Post-install: 0.11s.  Total: 57.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
==> Installing expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3 [30/88]
==> No binary for expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3 found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_0/expat-2.6.0.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
  Stage: 1.72s.  Autoreconf: 0.00s.  Configure: 9.28s.  Build: 4.80s.  Install: 0.54s.  Post-install: 0.10s.  Total: 16.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
==> Installing readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb [31/88]
==> No binary for readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 9.95s.  Build: 1.15s.  Install: 0.21s.  Post-install: 0.11s.  Total: 12.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
==> Installing libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp [32/88]
==> No binary for libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 11.11s.  Build: 1.92s.  Install: 0.37s.  Post-install: 0.05s.  Total: 13.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
==> Installing tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e [33/88]
==> No binary for tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 48.37s.  Build: 3.84s.  Install: 0.87s.  Post-install: 0.07s.  Total: 53.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e
==> Installing bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz [34/88]
==> No binary for bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 41.00s.  Build: 1.96s.  Install: 1.58s.  Post-install: 0.10s.  Total: 45.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz
==> Installing libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku [35/88]
==> No binary for libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 11.98s.  Build: 1.61s.  Install: 0.84s.  Post-install: 0.06s.  Total: 15.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
==> Installing sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7 [36/88]
==> No binary for sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 6.47s.  Build: 1m 0.08s.  Install: 0.31s.  Post-install: 0.08s.  Total: 1m 7.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
==> Installing gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx [37/88]
==> No binary for gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 8.56s.  Build: 2.23s.  Install: 1.10s.  Post-install: 0.06s.  Total: 12.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw [38/88]
==> No binary for gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw
  Stage: 3.39s.  Autoreconf: 0.00s.  Configure: 2m 48.10s.  Build: 1m 57.65s.  Install: 28.01s.  Post-install: 0.42s.  Total: 5m 17.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw
==> Installing libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p [39/88]
==> No binary for libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 8.17s.  Build: 1.17s.  Install: 0.33s.  Post-install: 0.05s.  Total: 10.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
==> Installing perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk [40/88]
==> No binary for perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk
  Stage: 2.11s.  Configure: 1m 13.54s.  Build: 25.23s.  Install: 15.44s.  Post-install: 0.51s.  Total: 1m 56.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk
==> Installing hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz [41/88]
==> No binary for hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 23.28s.  Build: 6.07s.  Install: 1.48s.  Post-install: 0.14s.  Total: 31.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz
==> Installing openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx [42/88]
==> No binary for openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx
  Stage: 2.57s.  Edit: 0.00s.  Build: 1m 15.19s.  Install: 2.88s.  Post-install: 0.09s.  Total: 1m 20.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx
==> Installing autoconf-2.72-h4mtalzudynkajujeavsyta3eqvoa7gm [43/88]
==> No binary for autoconf-2.72-h4mtalzudynkajujeavsyta3eqvoa7gm found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-h4mtalzudynkajujeavsyta3eqvoa7gm
  Stage: 2.98s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.25s.  Install: 0.21s.  Post-install: 0.07s.  Total: 5.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-h4mtalzudynkajujeavsyta3eqvoa7gm
==> Installing openssl-3.2.1-as2h5kta4ulb3qf7xz6uuzdx2e2cc5k3 [44/88]
==> No binary for openssl-3.2.1-as2h5kta4ulb3qf7xz6uuzdx2e2cc5k3 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-as2h5kta4ulb3qf7xz6uuzdx2e2cc5k3
  Stage: 2.33s.  Install: 34.24s.  Post-install: 0.09s.  Total: 36.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-as2h5kta4ulb3qf7xz6uuzdx2e2cc5k3
==> Installing libxcrypt-4.4.35-qyyk4yvncouk4t46zyl2htwrpssnkvp3 [45/88]
==> No binary for libxcrypt-4.4.35-qyyk4yvncouk4t46zyl2htwrpssnkvp3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-qyyk4yvncouk4t46zyl2htwrpssnkvp3
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 9.65s.  Build: 1.85s.  Install: 0.35s.  Post-install: 0.05s.  Total: 12.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-qyyk4yvncouk4t46zyl2htwrpssnkvp3
==> Installing automake-1.16.5-xtfi3dla3qbrkhw5p6uy7udoziim6wx6 [46/88]
==> No binary for automake-1.16.5-xtfi3dla3qbrkhw5p6uy7udoziim6wx6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-xtfi3dla3qbrkhw5p6uy7udoziim6wx6
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 3.40s.  Build: 0.43s.  Install: 0.28s.  Post-install: 0.07s.  Total: 4.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-xtfi3dla3qbrkhw5p6uy7udoziim6wx6
==> Installing krb5-1.20.1-q46u3lf6ektfbk7hfsbigcppz4lgkuvx [47/88]
==> No binary for krb5-1.20.1-q46u3lf6ektfbk7hfsbigcppz4lgkuvx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-q46u3lf6ektfbk7hfsbigcppz4lgkuvx
  Stage: 0.98s.  Autoreconf: 0.00s.  Configure: 28.53s.  Build: 17.43s.  Install: 2.29s.  Post-install: 0.09s.  Total: 49.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-q46u3lf6ektfbk7hfsbigcppz4lgkuvx
==> Installing libevent-2.1.12-eqvxua6dyaxlrfkfmzc4goglfs4vus5p [48/88]
==> No binary for libevent-2.1.12-eqvxua6dyaxlrfkfmzc4goglfs4vus5p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-eqvxua6dyaxlrfkfmzc4goglfs4vus5p
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 19.06s.  Build: 3.52s.  Install: 0.72s.  Post-install: 0.06s.  Total: 23.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-eqvxua6dyaxlrfkfmzc4goglfs4vus5p
==> Installing curl-8.6.0-bmiwgr2bfjz4fosssigjvdcqpns56wkz [49/88]
==> No binary for curl-8.6.0-bmiwgr2bfjz4fosssigjvdcqpns56wkz found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-bmiwgr2bfjz4fosssigjvdcqpns56wkz
  Stage: 2.27s.  Autoreconf: 0.00s.  Configure: 36.03s.  Build: 7.99s.  Install: 1.44s.  Post-install: 0.13s.  Total: 47.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-bmiwgr2bfjz4fosssigjvdcqpns56wkz
==> Installing python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6dal [50/88]
==> No binary for python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6dal found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6dal
  Stage: 1.78s.  Configure: 1m 2.55s.  Build: 18.93s.  Install: 10.50s.  Post-install: 1.48s.  Total: 1m 35.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6dal
==> Installing numactl-2.0.14-kyfjvr2zet6i3zmpem2blmqnezoy3bam [51/88]
==> No binary for numactl-2.0.14-kyfjvr2zet6i3zmpem2blmqnezoy3bam found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-kyfjvr2zet6i3zmpem2blmqnezoy3bam
  Stage: 0.46s.  Autoreconf: 4.14s.  Configure: 4.69s.  Build: 1.53s.  Install: 0.54s.  Post-install: 0.06s.  Total: 11.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-kyfjvr2zet6i3zmpem2blmqnezoy3bam
==> Installing openssh-9.5p1-tbvlbxpf2uzvb3cfbqhjc43jvrx4va4p [52/88]
==> No binary for openssh-9.5p1-tbvlbxpf2uzvb3cfbqhjc43jvrx4va4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-tbvlbxpf2uzvb3cfbqhjc43jvrx4va4p
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 52.21s.  Build: 3.09s.  Install: 0.37s.  Post-install: 0.07s.  Total: 56.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-tbvlbxpf2uzvb3cfbqhjc43jvrx4va4p
==> Installing pmix-5.0.1-yiuffsw6bavnhvkaoemqkwqqsbzgtt4c [53/88]
==> No binary for pmix-5.0.1-yiuffsw6bavnhvkaoemqkwqqsbzgtt4c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-yiuffsw6bavnhvkaoemqkwqqsbzgtt4c
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 37.87s.  Build: 1m 5.58s.  Install: 6.64s.  Post-install: 0.13s.  Total: 1m 51.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-yiuffsw6bavnhvkaoemqkwqqsbzgtt4c
==> Installing cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz [54/88]
==> No binary for cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz
  Stage: 2.24s.  Bootstrap: 1m 11.51s.  Build: 1m 10.33s.  Install: 1.70s.  Post-install: 0.59s.  Total: 2m 26.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz
==> Installing ninja-1.11.1-4jub66unzv6to7ievucllq2t6q5z66ur [55/88]
==> No binary for ninja-1.11.1-4jub66unzv6to7ievucllq2t6q5z66ur found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-4jub66unzv6to7ievucllq2t6q5z66ur
  Stage: 0.46s.  Configure: 19.91s.  Install: 0.02s.  Post-install: 0.07s.  Total: 20.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-4jub66unzv6to7ievucllq2t6q5z66ur
==> Installing py-pip-23.1.2-hvr5e4ra365wm44ozvlj54dcpqtbv3qk [56/88]
==> No binary for py-pip-23.1.2-hvr5e4ra365wm44ozvlj54dcpqtbv3qk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-hvr5e4ra365wm44ozvlj54dcpqtbv3qk
  Stage: 0.40s.  Install: 2.24s.  Post-install: 0.23s.  Total: 2.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-hvr5e4ra365wm44ozvlj54dcpqtbv3qk
==> Installing esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab [57/88]
==> No binary for esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab
  Stage: 14.97s.  Install: 0.43s.  Post-install: 0.99s.  Total: 16.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab
==> Installing openmpi-5.0.2-idsfwzrcjaskkd7qkmqojrt3dw6s56ph [58/88]
==> No binary for openmpi-5.0.2-idsfwzrcjaskkd7qkmqojrt3dw6s56ph found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.2.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-idsfwzrcjaskkd7qkmqojrt3dw6s56ph
  Stage: 5.54s.  Autoreconf: 0.00s.  Configure: 2m 28.22s.  Build: 2m 24.08s.  Install: 25.56s.  Post-install: 0.50s.  Total: 5m 24.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-idsfwzrcjaskkd7qkmqojrt3dw6s56ph
==> Installing libaec-1.0.6-pcp6d4a23ftx5fmcqfiolm5nkltatq4r [59/88]
==> No binary for libaec-1.0.6-pcp6d4a23ftx5fmcqfiolm5nkltatq4r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-pcp6d4a23ftx5fmcqfiolm5nkltatq4r
  Stage: 0.46s.  Cmake: 0.77s.  Build: 0.87s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-pcp6d4a23ftx5fmcqfiolm5nkltatq4r
==> Installing arborx-v1.1-px2l4sjj3bsjlq7hmvt3ne35yejcfg6r [60/88]
==> No binary for arborx-v1.1-px2l4sjj3bsjlq7hmvt3ne35yejcfg6r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-px2l4sjj3bsjlq7hmvt3ne35yejcfg6r
  Stage: 0.47s.  Cmake: 0.38s.  Build: 0.07s.  Install: 0.09s.  Post-install: 0.06s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-px2l4sjj3bsjlq7hmvt3ne35yejcfg6r
==> Installing snappy-1.1.10-epj2z64yeav2idb2sqekalyujqfvk3vp [61/88]
==> No binary for snappy-1.1.10-epj2z64yeav2idb2sqekalyujqfvk3vp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-epj2z64yeav2idb2sqekalyujqfvk3vp
  Stage: 0.43s.  Cmake: 4.03s.  Build: 1.19s.  Install: 0.09s.  Post-install: 0.05s.  Total: 5.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-epj2z64yeav2idb2sqekalyujqfvk3vp
==> Installing metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr [62/88]
==> No binary for metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr
  Stage: 0.74s.  Cmake: 1.10s.  Build: 1.54s.  Install: 0.18s.  Post-install: 0.06s.  Total: 3.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr
==> Installing netlib-lapack-3.11.0-llsocx6e7gztheami7pgno67d4p3bzyg [63/88]
==> No binary for netlib-lapack-3.11.0-llsocx6e7gztheami7pgno67d4p3bzyg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-llsocx6e7gztheami7pgno67d4p3bzyg
  Stage: 1.11s.  Cmake: 5.56s.  Build: 32.30s.  Install: 1.05s.  Post-install: 0.07s.  Total: 40.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-llsocx6e7gztheami7pgno67d4p3bzyg
==> Installing googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26qubdkusfp [64/88]
==> No binary for googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26qubdkusfp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26qubdkusfp
  Stage: 0.52s.  Cmake: 1.35s.  Build: 8.67s.  Install: 0.16s.  Post-install: 0.06s.  Total: 10.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26qubdkusfp
==> Installing jsoncpp-1.9.5-erc6rubvc5a27q7nqxizudme6zcuafxp [65/88]
==> No binary for jsoncpp-1.9.5-erc6rubvc5a27q7nqxizudme6zcuafxp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-erc6rubvc5a27q7nqxizudme6zcuafxp
  Stage: 0.28s.  Cmake: 1.42s.  Build: 1.91s.  Install: 0.10s.  Post-install: 0.05s.  Total: 3.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-erc6rubvc5a27q7nqxizudme6zcuafxp
==> Installing py-wheel-0.41.2-hxb6oxpslmdfdjyp2j2vs3epw5rzq43j [66/88]
==> No binary for py-wheel-0.41.2-hxb6oxpslmdfdjyp2j2vs3epw5rzq43j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-hxb6oxpslmdfdjyp2j2vs3epw5rzq43j
  Stage: 0.31s.  Install: 0.48s.  Post-install: 0.07s.  Total: 0.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-hxb6oxpslmdfdjyp2j2vs3epw5rzq43j
==> Installing py-setuptools-68.0.0-44gsja3hofys4eonh63t2prwiwcvafyf [67/88]
==> No binary for py-setuptools-68.0.0-44gsja3hofys4eonh63t2prwiwcvafyf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-44gsja3hofys4eonh63t2prwiwcvafyf
  Stage: 0.36s.  Install: 0.75s.  Post-install: 0.13s.  Total: 1.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-44gsja3hofys4eonh63t2prwiwcvafyf
==> Installing hdf5-1.12.2-lfzfrh574ubg4avdxbswgobb3i4mypno [68/88]
==> No binary for hdf5-1.12.2-lfzfrh574ubg4avdxbswgobb3i4mypno found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-lfzfrh574ubg4avdxbswgobb3i4mypno
  Stage: 1.46s.  Cmake: 28.80s.  Build: 22.61s.  Install: 0.73s.  Post-install: 0.20s.  Total: 53.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-lfzfrh574ubg4avdxbswgobb3i4mypno
==> Installing parallel-netcdf-1.12.3-u62pd4uii3e4j4g4vlro65xskjl5bsbd [69/88]
==> No binary for parallel-netcdf-1.12.3-u62pd4uii3e4j4g4vlro65xskjl5bsbd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-u62pd4uii3e4j4g4vlro65xskjl5bsbd
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 31.06s.  Build: 35.12s.  Install: 1.64s.  Post-install: 0.09s.  Total: 1m 8.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-u62pd4uii3e4j4g4vlro65xskjl5bsbd
==> Installing c-blosc-1.21.5-k2b626eizlt77le3msvbyvr7vdqcotcd [70/88]
==> No binary for c-blosc-1.21.5-k2b626eizlt77le3msvbyvr7vdqcotcd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-k2b626eizlt77le3msvbyvr7vdqcotcd
  Stage: 0.49s.  Cmake: 0.58s.  Build: 0.86s.  Install: 0.13s.  Post-install: 0.05s.  Total: 2.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-k2b626eizlt77le3msvbyvr7vdqcotcd
==> Installing parmetis-4.0.3-fwc3m276zrwkfadyvxxkmh4lov2mbs2f [71/88]
==> No binary for parmetis-4.0.3-fwc3m276zrwkfadyvxxkmh4lov2mbs2f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-fwc3m276zrwkfadyvxxkmh4lov2mbs2f
  Stage: 0.71s.  Cmake: 0.85s.  Build: 1.53s.  Install: 0.16s.  Post-install: 0.07s.  Total: 3.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-fwc3m276zrwkfadyvxxkmh4lov2mbs2f
==> Installing Tpmumps-3.0.4-usmxi4xhmpip3qdstyufpr33nkme2zwd [72/88]
==> No binary for Tpmumps-3.0.4-usmxi4xhmpip3qdstyufpr33nkme2zwd found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-usmxi4xhmpip3qdstyufpr33nkme2zwd
  Stage: 1.19s.  Autoreconf: 0.81s.  Configure: 7.04s.  Build: 13.81s.  Install: 0.29s.  Post-install: 0.06s.  Total: 23.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-usmxi4xhmpip3qdstyufpr33nkme2zwd
==> Installing py-flit-core-3.9.0-mgmmjt4mh6r3dtk3i7bwqtwbevsebrza [73/88]
==> No binary for py-flit-core-3.9.0-mgmmjt4mh6r3dtk3i7bwqtwbevsebrza found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-mgmmjt4mh6r3dtk3i7bwqtwbevsebrza
  Stage: 0.32s.  Install: 0.65s.  Post-install: 0.08s.  Total: 1.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-mgmmjt4mh6r3dtk3i7bwqtwbevsebrza
==> Installing meson-1.2.2-epi67vbg3cczs32trawycio42q45ucde [74/88]
==> No binary for meson-1.2.2-epi67vbg3cczs32trawycio42q45ucde found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1c/1caa0ef6082e311bdca9836e7907f548b8c3f041a42ed41f0ff916b83ac7dddd.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/python-3.12-support.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.2.2-epi67vbg3cczs32trawycio42q45ucde
  Stage: 0.63s.  Install: 1.56s.  Post-install: 0.14s.  Total: 2.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.2.2-epi67vbg3cczs32trawycio42q45ucde
==> Installing py-cython-3.0.8-7gw6xwitv2y5m52nwufjgwrwfrpdgp7c [75/88]
==> No binary for py-cython-3.0.8-7gw6xwitv2y5m52nwufjgwrwfrpdgp7c found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-7gw6xwitv2y5m52nwufjgwrwfrpdgp7c
  Stage: 0.96s.  Install: 2m 34.79s.  Post-install: 0.17s.  Total: 2m 36.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-7gw6xwitv2y5m52nwufjgwrwfrpdgp7c
==> Installing matio-1.5.26-t6acl46znncg5pslsiupbw5nj7sxgs35 [76/88]
==> No binary for matio-1.5.26-t6acl46znncg5pslsiupbw5nj7sxgs35 found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-t6acl46znncg5pslsiupbw5nj7sxgs35
  Stage: 1.87s.  Autoreconf: 0.00s.  Configure: 10.60s.  Build: 15.40s.  Install: 0.34s.  Post-install: 0.08s.  Total: 28.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-t6acl46znncg5pslsiupbw5nj7sxgs35
==> Installing cgns-4.4.0-yerufgwnqicuquyzffmhyr66datjk6yj [77/88]
==> No binary for cgns-4.4.0-yerufgwnqicuquyzffmhyr66datjk6yj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-yerufgwnqicuquyzffmhyr66datjk6yj
  Stage: 0.61s.  Cmake: 2.54s.  Build: 26.70s.  Install: 0.31s.  Post-install: 0.07s.  Total: 30.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yerufgwnqicuquyzffmhyr66datjk6yj
==> Installing netcdf-c-4.9.2-wql33cinzeltojntfo4m534wgagh7pll [78/88]
==> No binary for netcdf-c-4.9.2-wql33cinzeltojntfo4m534wgagh7pll found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-wql33cinzeltojntfo4m534wgagh7pll
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 29.39s.  Build: 15.32s.  Install: 2.01s.  Post-install: 0.08s.  Total: 48.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-wql33cinzeltojntfo4m534wgagh7pll
==> Installing ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph [79/88]
==> No binary for ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 14.18s.  Build: 1m 47.23s.  Install: 1.06s.  Post-install: 0.07s.  Total: 2m 3.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph
==> Installing py-packaging-23.1-nmiiu632addyileadyyxtqlgj2upkyhw [80/88]
==> No binary for py-packaging-23.1-nmiiu632addyileadyyxtqlgj2upkyhw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-nmiiu632addyileadyyxtqlgj2upkyhw
  Stage: 0.36s.  Install: 0.71s.  Post-install: 0.06s.  Total: 1.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-nmiiu632addyileadyyxtqlgj2upkyhw
==> Installing trilinos-15.0.0-tmcgp4miemvko2jfzri4zpkle2uploxw [81/88]
==> No binary for trilinos-15.0.0-tmcgp4miemvko2jfzri4zpkle2uploxw found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-tmcgp4miemvko2jfzri4zpkle2uploxw
  Stage: 32.20s.  Cmake: 18.17s.  Build: 11m 5.42s.  Install: 3.70s.  Post-install: 1.41s.  Total: 12m 1.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-tmcgp4miemvko2jfzri4zpkle2uploxw
==> Installing py-pyproject-metadata-0.7.1-5pfvk3fbsgjnh3egoxxk66rixcybr4tf [82/88]
==> No binary for py-pyproject-metadata-0.7.1-5pfvk3fbsgjnh3egoxxk66rixcybr4tf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-5pfvk3fbsgjnh3egoxxk66rixcybr4tf
  Stage: 0.43s.  Install: 0.76s.  Post-install: 0.06s.  Total: 1.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-5pfvk3fbsgjnh3egoxxk66rixcybr4tf
==> Installing py-meson-python-0.15.0-klk3vwelbmzlv4u5iwkr3zwhrjj2gksf [83/88]
==> No binary for py-meson-python-0.15.0-klk3vwelbmzlv4u5iwkr3zwhrjj2gksf found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-klk3vwelbmzlv4u5iwkr3zwhrjj2gksf
  Stage: 0.68s.  Install: 1.28s.  Post-install: 0.06s.  Total: 2.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-klk3vwelbmzlv4u5iwkr3zwhrjj2gksf
==> Installing py-numpy-1.26.4-t5lsk2uex7ljs47uzsg4yuoudxlf6aui [84/88]
==> No binary for py-numpy-1.26.4-t5lsk2uex7ljs47uzsg4yuoudxlf6aui found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-t5lsk2uex7ljs47uzsg4yuoudxlf6aui
  Stage: 1.35s.  Install: 50.23s.  Post-install: 0.32s.  Total: 52.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-t5lsk2uex7ljs47uzsg4yuoudxlf6aui
==> Installing nlopt-2.7.1-ihnmnlb2oxi5mwdxokjdhoxp6pcfpsec [85/88]
==> No binary for nlopt-2.7.1-ihnmnlb2oxi5mwdxokjdhoxp6pcfpsec found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-ihnmnlb2oxi5mwdxokjdhoxp6pcfpsec
  Stage: 1.97s.  Cmake: 4.70s.  Build: 7.83s.  Install: 0.18s.  Post-install: 0.07s.  Total: 14.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-ihnmnlb2oxi5mwdxokjdhoxp6pcfpsec
==> Installing platoengine-develop-6my5gujel2dwpgu4ix6qlq3esxqzn5cf [86/88]
==> No binary for platoengine-develop-6my5gujel2dwpgu4ix6qlq3esxqzn5cf found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-6my5gujel2dwpgu4ix6qlq3esxqzn5cf
  Stage: 0.00s.  Cmake: 3.94s.  Build: 1m 42.21s.  Install: 0.61s.  Post-install: 0.25s.  Total: 1m 47.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-6my5gujel2dwpgu4ix6qlq3esxqzn5cf
==> Installing platoanalyze-develop-p3najt2iv6b5mss2viuz3mmrgp4zjmue [87/88]
==> No binary for platoanalyze-develop-p3najt2iv6b5mss2viuz3mmrgp4zjmue found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-p3najt2iv6b5mss2viuz3mmrgp4zjmue
  Stage: 0.00s.  Cmake: 3.36s.  Build: 7m 9.66s.  Install: 0.92s.  Post-install: 0.32s.  Total: 7m 14.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-p3najt2iv6b5mss2viuz3mmrgp4zjmue
==> Installing morphormtests-main-z375atgfoslhetzn7mhb22rxq7ge7jca [88/88]
==> No binary for morphormtests-main-z375atgfoslhetzn7mhb22rxq7ge7jca found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-z375atgfoslhetzn7mhb22rxq7ge7jca
  Stage: 0.00s.  Cmake: 0.86s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.09s.  Total: 1.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-z375atgfoslhetzn7mhb22rxq7ge7jca
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-6my5guj

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-6my5guj
Test project /projects/NT_Morph/engine/spack-build-6my5guj
    Start 1: PlatoTools_UnitTester
1/6 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/6 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.98 sec
    Start 3: nameOutput
3/6 Test #3: nameOutput .......................   Passed    0.01 sec
    Start 4: Plato_Operations_UnitTester
4/6 Test #4: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 5: PlatoSu2ToExodus_UnitTester
5/6 Test #5: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 6: PlatoMainUnitTester
6/6 Test #6: PlatoMainUnitTester ..............   Passed   14.10 sec

100% tests passed, 0 tests failed out of 6

Label Time Summary:
large    =  14.10 sec*proc (1 test)
small    =   1.20 sec*proc (4 tests)

Total Test time (real) =  15.31 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-z375atg

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-z375atg
Test project /projects/NT_Morph/morphormtests/spack-build-z375atg
      Start  1: runPlatoXMLGeneratorUnitTester
 1/60 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.04 sec
      Start  2: runPlatoMainUnitTester
 2/60 Test  #2: runPlatoMainUnitTester ................................   Passed   14.42 sec
      Start  3: runPlatoOperationsUnitTester
 3/60 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.09 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/60 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/60 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/60 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.82 sec
      Start  7: Analyze_MassProp3D_MMA
 7/60 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  141.89 sec
      Start  8: Analyze_CompMin2D_OC
 8/60 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.83 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/60 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   38.46 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/60 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.63 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/60 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.11 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/60 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  114.30 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/60 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.86 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/60 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  273.61 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/60 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................***Failed    0.10 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/60 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........***Failed    0.10 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/60 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    0.64 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/60 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    0.71 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/60 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    0.68 sec
      Start 20: Analyze_Uncertain_Load_OC
20/60 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    0.39 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/60 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   34.27 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/60 Test #22: Analyze_Tmech_Opt_MMA .................................   Passed  852.54 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/60 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  1690.44 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/60 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    6.18 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/60 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   79.13 sec
      Start 26: Analyze_MultiScenario
26/60 Test #26: Analyze_MultiScenario .................................   Passed  160.62 sec
      Start 27: Analyze_ParallelESP_MMA
27/60 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.40 sec
      Start 28: Elastic_Tet4_timing
28/60 Test #28: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 29: Elastic_Tet4_regression
29/60 Test #29: Elastic_Tet4_regression ...............................   Passed    8.01 sec
      Start 30: runBLASUnitTests
30/60 Test #30: runBLASUnitTests ......................................   Passed    0.16 sec
      Start 31: runPlatoMathHelpersUnitTests
31/60 Test #31: runPlatoMathHelpersUnitTests ..........................***Failed    0.20 sec
      Start 32: runCrsMatrixUtilsUnitTests
32/60 Test #32: runCrsMatrixUtilsUnitTests ............................   Passed    0.13 sec
      Start 33: runElementUnitTests
33/60 Test #33: runElementUnitTests ...................................   Passed    0.17 sec
      Start 34: runLinearMaterialModelUnitTests
34/60 Test #34: runLinearMaterialModelUnitTests .......................   Passed    0.13 sec
      Start 35: runMaterialBasisUnitTests
35/60 Test #35: runMaterialBasisUnitTests .............................   Passed    0.09 sec
      Start 36: runMeshMapUnitTests
36/60 Test #36: runMeshMapUnitTests ...................................***Failed    8.63 sec
      Start 37: runPlatoMaterialModelUnitTests
37/60 Test #37: runPlatoMaterialModelUnitTests ........................   Passed    0.16 sec
      Start 38: runPlatoMathTypesUnitTests
38/60 Test #38: runPlatoMathTypesUnitTests ............................   Passed    0.08 sec
      Start 39: runPlatoSpatialModelUnitTests
39/60 Test #39: runPlatoSpatialModelUnitTests .........................   Passed    0.21 sec
      Start 40: runReadDataUnitTests
40/60 Test #40: runReadDataUnitTests ..................................   Passed    0.18 sec
      Start 41: runTensorNormUnitTests
41/60 Test #41: runTensorNormUnitTests ................................   Passed    0.09 sec
      Start 42: runAugLagStressCriterionUnitTests
42/60 Test #42: runAugLagStressCriterionUnitTests .....................   Passed    0.20 sec
      Start 43: runAugLagStressUnitTests
43/60 Test #43: runAugLagStressUnitTests ..............................   Passed    0.24 sec
      Start 44: runCriterionStateResponseUnitTests
44/60 Test #44: runCriterionStateResponseUnitTests ....................   Passed    0.19 sec
      Start 45: runEllipticNitscheUnitTests
45/60 Test #45: runEllipticNitscheUnitTests ...........................   Passed    0.19 sec
      Start 46: runElastic_Tet10UnitTests
46/60 Test #46: runElastic_Tet10UnitTests .............................   Passed    0.21 sec
      Start 47: runElastostaticTotalLagrangianUnitTests
47/60 Test #47: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.17 sec
      Start 48: runElastostaticUnitTests
48/60 Test #48: runElastostaticUnitTests ..............................   Passed    0.20 sec
      Start 49: runElectroelasticUnitTests
49/60 Test #49: runElectroelasticUnitTests ............................   Passed    0.14 sec
      Start 50: runElectrostaticsUnitTests
50/60 Test #50: runElectrostaticsUnitTests ............................   Passed    0.17 sec
      Start 51: runElectroThermalUnitTests
51/60 Test #51: runElectroThermalUnitTests ............................   Passed    0.19 sec
      Start 52: runMultipointConstraintUnitTests
52/60 Test #52: runMultipointConstraintUnitTests ......................   Passed    0.18 sec
      Start 53: runSolutionFunctionUnitTests
53/60 Test #53: runSolutionFunctionUnitTests ..........................   Passed    0.18 sec
      Start 54: runSolverInterfaceUnitTests
54/60 Test #54: runSolverInterfaceUnitTests ...........................   Passed    0.25 sec
      Start 55: runThermoelasticUnitTests
55/60 Test #55: runThermoelasticUnitTests .............................   Passed    0.16 sec
      Start 56: runThermoelastostaticTotalLagrangianUnitTests
56/60 Test #56: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.16 sec
      Start 57: runThermostaticUnitTests
57/60 Test #57: runThermostaticUnitTests ..............................   Passed    0.19 sec
      Start 58: runVolumeAverageCriterionUnitTests
58/60 Test #58: runVolumeAverageCriterionUnitTests ....................   Passed    0.22 sec
      Start 59: runTachoSolverUnitTests
59/60 Test #59: runTachoSolverUnitTests ...............................   Passed    0.15 sec
      Start 60: runHelmholtzFilterUnitTests
60/60 Test #60: runHelmholtzFilterUnitTests ...........................   Passed    0.25 sec

83% tests passed, 10 tests failed out of 60

Label Time Summary:
large     = 2013.16 sec*proc (3 tests)
medium    = 227.78 sec*proc (8 tests)
small     =  19.67 sec*proc (3 tests)

Total Test time (real) = 3507.26 sec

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
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-z375atg/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   q5uhdbg  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  l6jytvh      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  bmiwgr2          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  as2h5kt              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4gbya5a      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  i5j7kz4          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qvi65x              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  7cu46sl      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  cqkvn6t          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e3xadzz              ^expat@2.6.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  latxjyf              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jnnjptd                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  gbw7ves                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  qyyk4yv              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  idhpwvz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2mnm3ac      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   eirltzn          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  h4mtalz              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xtfi3dl              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mfrfqfg              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  eqvxua6              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  kyfjvr2              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  tbvlbxp              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  q46u3lf                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cuyjb2n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e3fljd6              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   znvwhk5              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3qitm4v      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   eegh34n          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  px2l4sj          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  llsocx6          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   t7w425v          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   5m3glms              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   l6jkgcy              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   hmw2wmq              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  w3nkh42              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   cajyg6w              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  k2b626e                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  epj2z64                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  pcp6d4a                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  vfpwnl7              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   gshazzp              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jmhd6xu              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   d65v62e      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  ylbdhog          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sfgzfuw          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  usmxi4x              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  erc6rub          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ihnmnlb          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t5lsk2u          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  7gw6xwi              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  44gsja3                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  klk3vwe              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  epi67vb                  ^meson@1.2.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd,ae59765 arch=linux-ubuntu22.04-cascadelake
[+]  4jub66u                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  5pfvk3f                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  nmiiu63                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  mgmmjt4                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  hvr5e4r              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  hxb6oxp              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-px2l4sjj3bsjlq7hmvt3ne35yejcfg6r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-kyfjvr2zet6i3zmpem2blmqnezoy3bam
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-pcp6d4a23ftx5fmcqfiolm5nkltatq4r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-epj2z64yeav2idb2sqekalyujqfvk3vp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-qyyk4yvncouk4t46zyl2htwrpssnkvp3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-erc6rubvc5a27q7nqxizudme6zcuafxp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-llsocx6e7gztheami7pgno67d4p3bzyg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26qubdkusfp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-as2h5kta4ulb3qf7xz6uuzdx2e2cc5k3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-k2b626eizlt77le3msvbyvr7vdqcotcd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-usmxi4xhmpip3qdstyufpr33nkme2zwd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-eqvxua6dyaxlrfkfmzc4goglfs4vus5p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-bmiwgr2bfjz4fosssigjvdcqpns56wkz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
==> Installing cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran [47/76]
==> No binary for cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran
  Stage: 2m 3.82s.  Install: 1m 40.66s.  Post-install: 7.62s.  Total: 3m 52.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw
==> Installing kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr [53/76]
==> No binary for kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr
  Stage: 0.80s.  Install: 0.00s.  Post-install: 0.06s.  Total: 0.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr
==> Installing hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu [54/76]
==> No binary for hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 24.70s.  Build: 6.26s.  Install: 1.46s.  Post-install: 0.14s.  Total: 32.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6dal
==> Installing pmix-5.0.1-znvwhk5fpt4hrhqbockglugnnxir2b46 [57/76]
==> No binary for pmix-5.0.1-znvwhk5fpt4hrhqbockglugnnxir2b46 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-znvwhk5fpt4hrhqbockglugnnxir2b46
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 38.18s.  Build: 1m 5.45s.  Install: 6.59s.  Post-install: 0.13s.  Total: 1m 51.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-znvwhk5fpt4hrhqbockglugnnxir2b46
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-xtfi3dla3qbrkhw5p6uy7udoziim6wx6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-q46u3lf6ektfbk7hfsbigcppz4lgkuvx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-h4mtalzudynkajujeavsyta3eqvoa7gm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-t5lsk2uex7ljs47uzsg4yuoudxlf6aui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-tbvlbxpf2uzvb3cfbqhjc43jvrx4va4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-ihnmnlb2oxi5mwdxokjdhoxp6pcfpsec
==> Installing openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm [65/76]
==> No binary for openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ee/ee46ad8eeee2c3ff70772160bff877cbf38c330a0bc3b3ddc811648b3396698f.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm
  Stage: 4.10s.  Autoreconf: 0.00s.  Configure: 2m 29.20s.  Build: 2m 24.22s.  Install: 25.75s.  Post-install: 0.50s.  Total: 5m 24.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm
==> Installing hdf5-1.12.2-2mnm3acz3uchvterwitmwevwie6qevpy [66/76]
==> No binary for hdf5-1.12.2-2mnm3acz3uchvterwitmwevwie6qevpy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-2mnm3acz3uchvterwitmwevwie6qevpy
  Stage: 0.31s.  Cmake: 29.00s.  Build: 22.05s.  Install: 0.74s.  Post-install: 0.20s.  Total: 52.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-2mnm3acz3uchvterwitmwevwie6qevpy
==> Installing parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r [67/76]
==> No binary for parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r
  Stage: 0.12s.  Cmake: 0.86s.  Build: 1.56s.  Install: 0.16s.  Post-install: 0.07s.  Total: 2.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r
==> Installing amgx-2.3.0-eegh34n6calnpaifiln7sttayhsc3wht [68/76]
==> No binary for amgx-2.3.0-eegh34n6calnpaifiln7sttayhsc3wht found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-eegh34n6calnpaifiln7sttayhsc3wht
  Stage: 0.84s.  Cmake: 4.76s.  Build: 3m 33.41s.  Install: 1.40s.  Post-install: 0.71s.  Total: 3m 41.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-eegh34n6calnpaifiln7sttayhsc3wht
==> Installing parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf [69/76]
==> No binary for parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 31.35s.  Build: 35.05s.  Install: 1.63s.  Post-install: 0.09s.  Total: 1m 8.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf
==> Installing cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo [70/76]
==> No binary for cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo
  Stage: 0.08s.  Cmake: 2.56s.  Build: 26.68s.  Install: 0.32s.  Post-install: 0.07s.  Total: 29.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo
==> Installing matio-1.5.26-hmw2wmqhkwj5cob3s6ids57vk2rnajnu [71/76]
==> No binary for matio-1.5.26-hmw2wmqhkwj5cob3s6ids57vk2rnajnu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-hmw2wmqhkwj5cob3s6ids57vk2rnajnu
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 10.62s.  Build: 15.36s.  Install: 0.35s.  Post-install: 0.08s.  Total: 26.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-hmw2wmqhkwj5cob3s6ids57vk2rnajnu
==> Installing netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy [72/76]
==> No binary for netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 29.75s.  Build: 15.34s.  Install: 2.03s.  Post-install: 0.08s.  Total: 47.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy
==> Installing trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w [73/76]
==> No binary for trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w
  Stage: 2.79s.  Cmake: 44.75s.  Build: 30m 6.51s.  Install: 4.70s.  Post-install: 1.72s.  Total: 31m 1.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w
==> Installing platoengine-develop-d65v62ec27eunls4cbs73rflg64x4ivd [74/76]
==> No binary for platoengine-develop-d65v62ec27eunls4cbs73rflg64x4ivd found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-d65v62ec27eunls4cbs73rflg64x4ivd
  Stage: 0.00s.  Cmake: 10.59s.  Build: 3m 47.67s.  Install: 0.73s.  Post-install: 0.33s.  Total: 3m 59.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-d65v62ec27eunls4cbs73rflg64x4ivd
==> Installing platoanalyze-develop-3qitm4vm6yxede6spyzbaacdu77ziqac [75/76]
==> No binary for platoanalyze-develop-3qitm4vm6yxede6spyzbaacdu77ziqac found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-3qitm4vm6yxede6spyzbaacdu77ziqac
  Stage: 0.00s.  Cmake: 3.90s.  Build: 19m 33.65s.  Install: 1.32s.  Post-install: 0.82s.  Total: 19m 40.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-3qitm4vm6yxede6spyzbaacdu77ziqac
==> Installing morphormtests-main-q5uhdbgw6zjqv3pi7hjc2dx5ka7gqztc [76/76]
==> No binary for morphormtests-main-q5uhdbgw6zjqv3pi7hjc2dx5ka7gqztc found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-q5uhdbgw6zjqv3pi7hjc2dx5ka7gqztc
  Stage: 0.00s.  Cmake: 3.96s.  Build: 0.03s.  Install: 0.07s.  Post-install: 0.10s.  Total: 4.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-q5uhdbgw6zjqv3pi7hjc2dx5ka7gqztc
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-d65v62e

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-d65v62e
Test project /projects/NT_Morph/engine/spack-build-d65v62e
    Start 1: PlatoTools_UnitTester
1/6 Test #1: PlatoTools_UnitTester ............   Passed    0.18 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/6 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.36 sec
    Start 3: nameOutput
3/6 Test #3: nameOutput .......................   Passed    0.01 sec
    Start 4: Plato_Operations_UnitTester
4/6 Test #4: Plato_Operations_UnitTester ......   Passed    0.30 sec
    Start 5: PlatoSu2ToExodus_UnitTester
5/6 Test #5: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 6: PlatoMainUnitTester
6/6 Test #6: PlatoMainUnitTester ..............   Passed   21.21 sec

100% tests passed, 0 tests failed out of 6

Label Time Summary:
large    =  21.21 sec*proc (1 test)
small    =   1.87 sec*proc (4 tests)

Total Test time (real) =  23.09 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-q5uhdbg

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-q5uhdbg
Test project /projects/NT_Morph/morphormtests/spack-build-q5uhdbg
      Start  1: runPlatoXMLGeneratorUnitTester
 1/60 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.44 sec
      Start  2: runPlatoMainUnitTester
 2/60 Test  #2: runPlatoMainUnitTester ................................   Passed   22.02 sec
      Start  3: runPlatoOperationsUnitTester
 3/60 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.28 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/60 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/60 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.22 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/60 Test  #6: Analyze_CompMin3D_Restart_OC ..........................***Failed    1.57 sec
      Start  7: Analyze_MassProp3D_MMA
 7/60 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  101.17 sec
      Start  8: Analyze_CompMin2D_OC
 8/60 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    7.17 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/60 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   34.11 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/60 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.00 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/60 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   31.94 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/60 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed   58.96 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/60 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.24 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/60 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  784.75 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/60 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................***Failed    0.24 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/60 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........***Failed    0.20 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/60 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.84 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/60 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.86 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/60 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.88 sec
      Start 20: Analyze_Uncertain_Load_OC
20/60 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    1.69 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/60 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   64.41 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/60 Test #22: Analyze_Tmech_Opt_MMA .................................   Passed  404.87 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/60 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  791.70 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/60 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    7.31 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/60 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   42.32 sec
      Start 26: Analyze_MultiScenario
26/60 Test #26: Analyze_MultiScenario .................................   Passed   79.20 sec
      Start 27: Analyze_ParallelESP_MMA
27/60 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    1.52 sec
      Start 28: Elastic_Tet4_timing
28/60 Test #28: Elastic_Tet4_timing ...................................   Passed    0.02 sec
      Start 29: Elastic_Tet4_regression
29/60 Test #29: Elastic_Tet4_regression ...............................   Passed    5.04 sec
      Start 30: runBLASUnitTests
30/60 Test #30: runBLASUnitTests ......................................   Passed    1.87 sec
      Start 31: runPlatoMathHelpersUnitTests
31/60 Test #31: runPlatoMathHelpersUnitTests ..........................***Failed    1.17 sec
      Start 32: runCrsMatrixUtilsUnitTests
32/60 Test #32: runCrsMatrixUtilsUnitTests ............................   Passed    1.12 sec
      Start 33: runElementUnitTests
33/60 Test #33: runElementUnitTests ...................................   Passed    1.10 sec
      Start 34: runLinearMaterialModelUnitTests
34/60 Test #34: runLinearMaterialModelUnitTests .......................   Passed    1.07 sec
      Start 35: runMaterialBasisUnitTests
35/60 Test #35: runMaterialBasisUnitTests .............................   Passed    0.20 sec
      Start 36: runMeshMapUnitTests
36/60 Test #36: runMeshMapUnitTests ...................................   Passed    9.42 sec
      Start 37: runPlatoMaterialModelUnitTests
37/60 Test #37: runPlatoMaterialModelUnitTests ........................   Passed    1.07 sec
      Start 38: runPlatoMathTypesUnitTests
38/60 Test #38: runPlatoMathTypesUnitTests ............................   Passed    0.16 sec
      Start 39: runPlatoSpatialModelUnitTests
39/60 Test #39: runPlatoSpatialModelUnitTests .........................   Passed    1.12 sec
      Start 40: runReadDataUnitTests
40/60 Test #40: runReadDataUnitTests ..................................   Passed    1.10 sec
      Start 41: runTensorNormUnitTests
41/60 Test #41: runTensorNormUnitTests ................................   Passed    0.21 sec
      Start 42: runAugLagStressCriterionUnitTests
42/60 Test #42: runAugLagStressCriterionUnitTests .....................   Passed    1.89 sec
      Start 43: runAugLagStressUnitTests
43/60 Test #43: runAugLagStressUnitTests ..............................   Passed    2.10 sec
      Start 44: runCriterionStateResponseUnitTests
44/60 Test #44: runCriterionStateResponseUnitTests ....................Subprocess aborted***Exception:   2.02 sec
      Start 45: runEllipticNitscheUnitTests
45/60 Test #45: runEllipticNitscheUnitTests ...........................   Passed    1.17 sec
      Start 46: runElastic_Tet10UnitTests
46/60 Test #46: runElastic_Tet10UnitTests .............................   Passed    1.91 sec
      Start 47: runElastostaticTotalLagrangianUnitTests
47/60 Test #47: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.14 sec
      Start 48: runElastostaticUnitTests
48/60 Test #48: runElastostaticUnitTests ..............................   Passed    1.23 sec
      Start 49: runElectroelasticUnitTests
49/60 Test #49: runElectroelasticUnitTests ............................   Passed    1.08 sec
      Start 50: runElectrostaticsUnitTests
50/60 Test #50: runElectrostaticsUnitTests ............................   Passed    1.14 sec
      Start 51: runElectroThermalUnitTests
51/60 Test #51: runElectroThermalUnitTests ............................   Passed    1.15 sec
      Start 52: runMultipointConstraintUnitTests
52/60 Test #52: runMultipointConstraintUnitTests ......................***Exception: SegFault  1.78 sec
      Start 53: runSolutionFunctionUnitTests
53/60 Test #53: runSolutionFunctionUnitTests ..........................   Passed    1.15 sec
      Start 54: runSolverInterfaceUnitTests
54/60 Test #54: runSolverInterfaceUnitTests ...........................   Passed    2.43 sec
      Start 55: runThermoelasticUnitTests
55/60 Test #55: runThermoelasticUnitTests .............................   Passed    1.85 sec
      Start 56: runThermoelastostaticTotalLagrangianUnitTests
56/60 Test #56: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.14 sec
      Start 57: runThermostaticUnitTests
57/60 Test #57: runThermostaticUnitTests ..............................Subprocess aborted***Exception:   1.21 sec
      Start 58: runVolumeAverageCriterionUnitTests
58/60 Test #58: runVolumeAverageCriterionUnitTests ....................   Passed    2.44 sec
      Start 59: runTachoSolverUnitTests
59/60 Test #59: runTachoSolverUnitTests ...............................   Passed    1.12 sec
      Start 60: runHelmholtzFilterUnitTests
60/60 Test #60: runHelmholtzFilterUnitTests ...........................   Passed    1.94 sec

78% tests passed, 13 tests failed out of 60

Label Time Summary:
large     = 1608.40 sec*proc (3 tests)
medium    = 156.48 sec*proc (8 tests)
small     =  21.55 sec*proc (3 tests)

Total Test time (real) = 2511.57 sec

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
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-q5uhdbg/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
