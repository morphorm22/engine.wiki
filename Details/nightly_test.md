Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  48% (97/202)Updating files:  49% (99/202)Updating files:  50% (101/202)Updating files:  51% (104/202)Updating files:  52% (106/202)Updating files:  53% (108/202)Updating files:  54% (110/202)Updating files:  55% (112/202)Updating files:  56% (114/202)Updating files:  57% (116/202)Updating files:  58% (118/202)Updating files:  59% (120/202)Updating files:  60% (122/202)Updating files:  61% (124/202)Updating files:  62% (126/202)Updating files:  63% (128/202)Updating files:  64% (130/202)Updating files:  65% (132/202)Updating files:  66% (134/202)Updating files:  67% (136/202)Updating files:  68% (138/202)Updating files:  69% (140/202)Updating files:  70% (142/202)Updating files:  71% (144/202)Updating files:  72% (146/202)Updating files:  73% (148/202)Updating files:  74% (150/202)Updating files:  75% (152/202)Updating files:  76% (154/202)Updating files:  77% (156/202)Updating files:  78% (158/202)Updating files:  79% (160/202)Updating files:  80% (162/202)Updating files:  81% (164/202)Updating files:  81% (165/202)Updating files:  82% (166/202)Updating files:  83% (168/202)Updating files:  84% (170/202)Updating files:  85% (172/202)Updating files:  86% (174/202)Updating files:  87% (176/202)Updating files:  88% (178/202)Updating files:  89% (180/202)Updating files:  90% (182/202)Updating files:  91% (184/202)Updating files:  92% (186/202)Updating files:  93% (188/202)Updating files:  94% (190/202)Updating files:  95% (192/202)Updating files:  96% (194/202)Updating files:  97% (196/202)Updating files:  98% (198/202)Updating files:  99% (200/202)Updating files: 100% (202/202)Updating files: 100% (202/202), done.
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
 -   voglb47  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   bwevdek      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   g5jh25a          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   hql4q3e              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lpwixic                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fmhlwlf              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rtezwtg                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   wklfrtm              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   36txsks                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   h677yj4          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   lez2gtz          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   k7qu3ym      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zylonog          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   uf35rlq              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   luhtzks              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mo6xpwd                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   olnvccv                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xqzzokq              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mj3k237              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lgikaj2                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b7qpp3o                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   am4vgua                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   44otryr              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oapwfs4              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   zkv26ud              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   vu2n5hk              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kzgqvpp              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   izmxjii              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   xj3rh2n      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   trotaiw      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   5jj6r7g      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   newd6xl          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   gngtrk3              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uu54qnp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   i6nupek                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   76swpoa              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kku5hyb              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   hjq6vnb                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ryw5gju                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e7ism4c              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   eiw4y44              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hrcyd3c                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   malxaqq              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   m6g5vpy              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6pmsycw                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oyxdqnc                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   h2d2n66                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   r7czq4w              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uog77lf          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nn6ykwt      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   st35jrt      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   klbs6an          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   p5tdjkp          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   xw55yzz          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   pq7aluj              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ug5syuu              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lfw4udj              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   vrhuko6              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   yb5ol4m                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   pj6gtgt                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   4nyresj                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   aeby5ab                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   j2ekgvd                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   6xeibb3              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   qn7lxai              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zrhab4v              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   jn43vvr              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   2ec5ak3      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   r6yos4j          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   3avqlcm          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   7xxws7d          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x2nqc6b              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ytwql3o          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   au6sg2k          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   3elkfhp              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jgafcqn                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qeuy2w6          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   pj5wlkf              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   rygneoi                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   awhdvlo              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   7bmhlyf                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   ucpfufz                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ycdkpu7                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cxhzhsh                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   id4slv5                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   nkesdqj                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   pccxt3u              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tpm5cq6              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz [2/89]
==> No binary for gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
  Stage: 0.00s.  Install: 0.12s.  Post-install: 0.05s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
==> Installing gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e [3/89]
==> No binary for gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
  Stage: 0.66s.  Install: 18.17s.  Post-install: 0.01s.  Total: 18.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
==> Installing ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5 [4/89]
==> No binary for ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5
  Stage: 0.39s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5
==> Installing boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty [5/89]
==> No binary for boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
  Stage: 24.50s.  Install: 1m 3.86s.  Post-install: 2.60s.  Total: 1m 31.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
==> Installing pcre2-10.42-jgafcqn4l7ujkk2q5wwb42pg5mwwaqdk [6/89]
==> No binary for pcre2-10.42-jgafcqn4l7ujkk2q5wwb42pg5mwwaqdk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-jgafcqn4l7ujkk2q5wwb42pg5mwwaqdk
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 7.04s.  Build: 12.69s.  Install: 1.01s.  Post-install: 0.05s.  Total: 21.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-jgafcqn4l7ujkk2q5wwb42pg5mwwaqdk
==> Installing zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg [7/89]
==> No binary for zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
  Stage: 1.22s.  Edit: 0.73s.  Build: 0.52s.  Install: 0.93s.  Post-install: 0.01s.  Total: 3.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
==> Installing libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f [8/89]
==> No binary for libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
  Stage: 1.84s.  Autoreconf: 0.00s.  Configure: 8.56s.  Build: 1.31s.  Install: 0.49s.  Post-install: 0.02s.  Total: 12.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
==> Installing diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5 [9/89]
==> No binary for diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5 found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5
  Stage: 2.15s.  Autoreconf: 0.00s.  Configure: 41.43s.  Build: 1.88s.  Install: 1.00s.  Post-install: 0.03s.  Total: 46.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5
==> Installing xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7 [10/89]
==> No binary for xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7 found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
  Stage: 7.64s.  Autoreconf: 0.00s.  Configure: 13.46s.  Build: 3.63s.  Install: 2.59s.  Post-install: 0.06s.  Total: 27.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
==> Installing berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd [11/89]
==> No binary for berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd
  Stage: 1.29s.  Autoreconf: 0.00s.  Configure: 22.44s.  Build: 5.58s.  Install: 0.82s.  Post-install: 0.05s.  Total: 30.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd
==> Installing libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24 [12/89]
==> No binary for libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 7.62s.  Build: 0.84s.  Install: 0.22s.  Post-install: 0.01s.  Total: 9.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
==> Installing zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7 [13/89]
==> No binary for zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
  Stage: 2.06s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.20s.  Post-install: 0.02s.  Total: 15.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
==> Installing util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e [14/89]
==> No binary for util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.02s.  Total: 2.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e
==> Installing libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3 [15/89]
==> No binary for libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 6.76s.  Build: 0.73s.  Install: 0.33s.  Post-install: 0.02s.  Total: 8.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
==> Installing numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu [16/89]
==> No binary for numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 7.99s.  Build: 0.21s.  Install: 1.12s.  Post-install: 0.02s.  Total: 10.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
==> Installing lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv [17/89]
==> No binary for lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
  Stage: 0.42s.  Edit: 0.00s.  Build: 1.45s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
==> Installing findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc [18/89]
==> No binary for findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 1m 0.41s.  Build: 3.40s.  Install: 1.78s.  Post-install: 0.04s.  Total: 1m 6.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
==> Installing zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm [19/89]
==> No binary for zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
  Stage: 2.05s.  Autoreconf: 0.00s.  Configure: 4.75s.  Build: 1.02s.  Install: 0.13s.  Post-install: 0.01s.  Total: 8.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
==> Installing pkgconf-1.9.5-uog77lftedij6mifiiekcdyj5k3k2nms [20/89]
==> No binary for pkgconf-1.9.5-uog77lftedij6mifiiekcdyj5k3k2nms found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-uog77lftedij6mifiiekcdyj5k3k2nms
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 5.11s.  Build: 1.24s.  Install: 0.43s.  Post-install: 0.02s.  Total: 7.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-uog77lftedij6mifiiekcdyj5k3k2nms
==> Installing re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev [21/89]
==> No binary for re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev
  Stage: 0.61s.  Configure: 8.06s.  Build: 6.77s.  Install: 0.17s.  Post-install: 0.04s.  Total: 15.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev
==> Installing bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk [22/89]
==> No binary for bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk
  Stage: 0.46s.  Install: 1.88s.  Post-install: 0.01s.  Total: 2.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk
==> Installing m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d [23/89]
==> No binary for m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 51.77s.  Build: 3.44s.  Install: 0.88s.  Post-install: 0.03s.  Total: 56.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d
==> Installing libbsd-0.12.1-mo6xpwdqolegr4vnqxj46td3d6w5ol5n [24/89]
==> No binary for libbsd-0.12.1-mo6xpwdqolegr4vnqxj46td3d6w5ol5n found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-mo6xpwdqolegr4vnqxj46td3d6w5ol5n
  Stage: 1.39s.  Autoreconf: 0.00s.  Configure: 11.33s.  Build: 1.79s.  Install: 0.54s.  Post-install: 0.05s.  Total: 15.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-mo6xpwdqolegr4vnqxj46td3d6w5ol5n
==> Installing pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x [25/89]
==> No binary for pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
  Stage: 1.70s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.01s.  Total: 2.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
==> Installing ncurses-6.4-h677yj4a5bjafxiq46d7he3wl67zzeit [26/89]
==> No binary for ncurses-6.4-h677yj4a5bjafxiq46d7he3wl67zzeit found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-h677yj4a5bjafxiq46d7he3wl67zzeit
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 39.13s.  Build: 14.35s.  Install: 6.68s.  Post-install: 0.44s.  Total: 1m 1.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-h677yj4a5bjafxiq46d7he3wl67zzeit
==> Installing libxml2-2.10.3-lgikaj2siirs6dh5vobwfxx3agvqx5zz [27/89]
==> No binary for libxml2-2.10.3-lgikaj2siirs6dh5vobwfxx3agvqx5zz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-lgikaj2siirs6dh5vobwfxx3agvqx5zz/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-lgikaj2siirs6dh5vobwfxx3agvqx5zz/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-lgikaj2siirs6dh5vobwfxx3agvqx5zz
  Stage: 1.51s.  Autoreconf: 0.00s.  Configure: 9.14s.  Build: 5.13s.  Install: 0.54s.  Post-install: 0.06s.  Total: 16.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-lgikaj2siirs6dh5vobwfxx3agvqx5zz
==> Installing nghttp2-1.57.0-hql4q3eixnxemoti5kkkxggbjmwmjac6 [28/89]
==> No binary for nghttp2-1.57.0-hql4q3eixnxemoti5kkkxggbjmwmjac6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-hql4q3eixnxemoti5kkkxggbjmwmjac6
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 15.57s.  Build: 3.03s.  Install: 0.57s.  Post-install: 0.02s.  Total: 19.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-hql4q3eixnxemoti5kkkxggbjmwmjac6
==> Installing swig-4.1.1-3elkfhp34vjs7xgd4ma2iavcyaqwapea [29/89]
==> No binary for swig-4.1.1-3elkfhp34vjs7xgd4ma2iavcyaqwapea found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-3elkfhp34vjs7xgd4ma2iavcyaqwapea
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 12.73s.  Build: 4.13s.  Install: 7.72s.  Post-install: 0.14s.  Total: 25.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-3elkfhp34vjs7xgd4ma2iavcyaqwapea
==> Installing util-linux-uuid-2.38.1-kzgqvppc5lj2jweqe53gr6mdi5isqhn2 [30/89]
==> No binary for util-linux-uuid-2.38.1-kzgqvppc5lj2jweqe53gr6mdi5isqhn2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-kzgqvppc5lj2jweqe53gr6mdi5isqhn2
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 27.42s.  Build: 0.89s.  Install: 0.69s.  Post-install: 0.04s.  Total: 30.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-kzgqvppc5lj2jweqe53gr6mdi5isqhn2
==> Installing libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6 [31/89]
==> No binary for libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 11.95s.  Build: 1.56s.  Install: 0.82s.  Post-install: 0.03s.  Total: 14.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6
==> Installing bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe [32/89]
==> No binary for bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 40.88s.  Build: 1.89s.  Install: 1.66s.  Post-install: 0.07s.  Total: 45.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe
==> Installing expat-2.6.2-luhtzkshj2g5srorxrgezj7jjyqgeg26 [33/89]
==> No binary for expat-2.6.2-luhtzkshj2g5srorxrgezj7jjyqgeg26 found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-luhtzkshj2g5srorxrgezj7jjyqgeg26
  Stage: 1.87s.  Autoreconf: 0.00s.  Configure: 9.21s.  Build: 4.56s.  Install: 0.52s.  Post-install: 0.02s.  Total: 16.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-luhtzkshj2g5srorxrgezj7jjyqgeg26
==> Installing tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w [34/89]
==> No binary for tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 47.61s.  Build: 3.79s.  Install: 0.87s.  Post-install: 0.04s.  Total: 53.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w
==> Installing libedit-3.1-20230828-h2d2n662yuzfcesuamqe4iajdvxfmhux [35/89]
==> No binary for libedit-3.1-20230828-h2d2n662yuzfcesuamqe4iajdvxfmhux found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-h2d2n662yuzfcesuamqe4iajdvxfmhux
  Stage: 3.26s.  Autoreconf: 0.00s.  Configure: 9.78s.  Build: 2.09s.  Install: 0.42s.  Post-install: 0.02s.  Total: 15.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-h2d2n662yuzfcesuamqe4iajdvxfmhux
==> Installing readline-8.2-zkv26udxv6aic4hwl7golfjmm2aalnn6 [36/89]
==> No binary for readline-8.2-zkv26udxv6aic4hwl7golfjmm2aalnn6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-zkv26udxv6aic4hwl7golfjmm2aalnn6
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 9.80s.  Build: 1.13s.  Install: 0.18s.  Post-install: 0.02s.  Total: 12.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-zkv26udxv6aic4hwl7golfjmm2aalnn6
==> Installing libpciaccess-0.17-hjq6vnbicwuqmve6oc2bp47dbqlfafcz [37/89]
==> No binary for libpciaccess-0.17-hjq6vnbicwuqmve6oc2bp47dbqlfafcz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-hjq6vnbicwuqmve6oc2bp47dbqlfafcz
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 7.92s.  Build: 1.22s.  Install: 0.33s.  Post-install: 0.01s.  Total: 10.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hjq6vnbicwuqmve6oc2bp47dbqlfafcz
==> Installing gettext-0.22.4-mj3k2372cebnsblovxizplwh3ranfjek [38/89]
==> No binary for gettext-0.22.4-mj3k2372cebnsblovxizplwh3ranfjek found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-mj3k2372cebnsblovxizplwh3ranfjek
  Stage: 2.81s.  Autoreconf: 0.00s.  Configure: 2m 45.50s.  Build: 1m 40.85s.  Install: 27.16s.  Post-install: 0.37s.  Total: 4m 56.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-mj3k2372cebnsblovxizplwh3ranfjek
==> Installing sqlite-3.43.2-vu2n5hkxzmhyljt5apa563wrlk7aj2z4 [39/89]
==> No binary for sqlite-3.43.2-vu2n5hkxzmhyljt5apa563wrlk7aj2z4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-vu2n5hkxzmhyljt5apa563wrlk7aj2z4
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 6.30s.  Build: 1m 0.81s.  Install: 0.33s.  Post-install: 0.04s.  Total: 1m 8.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-vu2n5hkxzmhyljt5apa563wrlk7aj2z4
==> Installing gdbm-1.23-xqzzokqcjjqyfg7bprbgiafy3edk7dop [40/89]
==> No binary for gdbm-1.23-xqzzokqcjjqyfg7bprbgiafy3edk7dop found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-xqzzokqcjjqyfg7bprbgiafy3edk7dop
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 8.55s.  Build: 2.14s.  Install: 1.04s.  Post-install: 0.03s.  Total: 12.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xqzzokqcjjqyfg7bprbgiafy3edk7dop
==> Installing hwloc-2.9.1-kku5hybejbxl3w7qwnhzego6ibpbv2z4 [41/89]
==> No binary for hwloc-2.9.1-kku5hybejbxl3w7qwnhzego6ibpbv2z4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-kku5hybejbxl3w7qwnhzego6ibpbv2z4
  Stage: 0.86s.  Autoreconf: 0.00s.  Configure: 23.06s.  Build: 5.94s.  Install: 1.38s.  Post-install: 0.11s.  Total: 31.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-kku5hybejbxl3w7qwnhzego6ibpbv2z4
==> Installing perl-5.38.0-wklfrtm7aq3iqshpsmfyqygxo4eygybr [42/89]
==> No binary for perl-5.38.0-wklfrtm7aq3iqshpsmfyqygxo4eygybr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-wklfrtm7aq3iqshpsmfyqygxo4eygybr/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-wklfrtm7aq3iqshpsmfyqygxo4eygybr/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-wklfrtm7aq3iqshpsmfyqygxo4eygybr
  Stage: 1.54s.  Configure: 1m 12.65s.  Build: 25.20s.  Install: 15.34s.  Post-install: 0.48s.  Total: 1m 55.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-wklfrtm7aq3iqshpsmfyqygxo4eygybr
==> Installing autoconf-2.72-gngtrk3ug7c3dqiszctakepk5itkqcvv [43/89]
==> No binary for autoconf-2.72-gngtrk3ug7c3dqiszctakepk5itkqcvv found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-gngtrk3ug7c3dqiszctakepk5itkqcvv
  Stage: 3.39s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.28s.  Install: 0.21s.  Post-install: 0.03s.  Total: 5.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-gngtrk3ug7c3dqiszctakepk5itkqcvv
==> Installing openblas-0.3.26-6xeibb3kp2l5el7p4i4rzrg3zclcxrwj [44/89]
==> No binary for openblas-0.3.26-6xeibb3kp2l5el7p4i4rzrg3zclcxrwj found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-6xeibb3kp2l5el7p4i4rzrg3zclcxrwj
  Stage: 2.69s.  Edit: 0.00s.  Build: 3m 10.13s.  Install: 2.88s.  Post-install: 0.10s.  Total: 3m 15.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-6xeibb3kp2l5el7p4i4rzrg3zclcxrwj
==> Installing libxcrypt-4.4.35-oapwfs4dtkb3rxetgsula3g6fhc3kdym [45/89]
==> No binary for libxcrypt-4.4.35-oapwfs4dtkb3rxetgsula3g6fhc3kdym found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-oapwfs4dtkb3rxetgsula3g6fhc3kdym
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 9.52s.  Build: 1.86s.  Install: 0.34s.  Post-install: 0.02s.  Total: 12.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-oapwfs4dtkb3rxetgsula3g6fhc3kdym
==> Installing openssl-3.2.1-fmhlwlfqecjurlirt5kbbdc4jh2wz4re [46/89]
==> No binary for openssl-3.2.1-fmhlwlfqecjurlirt5kbbdc4jh2wz4re found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-fmhlwlfqecjurlirt5kbbdc4jh2wz4re
  Stage: 3.33s.  Install: 34.19s.  Post-install: 0.06s.  Total: 37.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-fmhlwlfqecjurlirt5kbbdc4jh2wz4re
==> Installing automake-1.16.5-76swpoac4ravud57v5xqvktbryi74uux [47/89]
==> No binary for automake-1.16.5-76swpoac4ravud57v5xqvktbryi74uux found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-76swpoac4ravud57v5xqvktbryi74uux
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 3.45s.  Build: 0.44s.  Install: 0.26s.  Post-install: 0.04s.  Total: 4.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-76swpoac4ravud57v5xqvktbryi74uux
==> Installing libevent-2.1.12-e7ism4c4zvmv5d7yymgc4objcl2hnzze [48/89]
==> No binary for libevent-2.1.12-e7ism4c4zvmv5d7yymgc4objcl2hnzze found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-e7ism4c4zvmv5d7yymgc4objcl2hnzze
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 19.06s.  Build: 3.48s.  Install: 0.74s.  Post-install: 0.03s.  Total: 23.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-e7ism4c4zvmv5d7yymgc4objcl2hnzze
==> Installing krb5-1.20.1-6pmsycweqq5tcoiinuqfrngm3qikw23n [49/89]
==> No binary for krb5-1.20.1-6pmsycweqq5tcoiinuqfrngm3qikw23n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-6pmsycweqq5tcoiinuqfrngm3qikw23n
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 28.13s.  Build: 17.51s.  Install: 2.28s.  Post-install: 0.06s.  Total: 48.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-6pmsycweqq5tcoiinuqfrngm3qikw23n
==> Installing curl-8.7.1-g5jh25appr3znthvfcnflu7qmrjwh2k7 [50/89]
==> No binary for curl-8.7.1-g5jh25appr3znthvfcnflu7qmrjwh2k7 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-g5jh25appr3znthvfcnflu7qmrjwh2k7
  Stage: 2.15s.  Autoreconf: 0.00s.  Configure: 35.53s.  Build: 7.62s.  Install: 1.83s.  Post-install: 0.09s.  Total: 47.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-g5jh25appr3znthvfcnflu7qmrjwh2k7
==> Installing python-3.11.7-zylonogvon3xouomxzzdciz4miq7w42q [51/89]
==> No binary for python-3.11.7-zylonogvon3xouomxzzdciz4miq7w42q found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-zylonogvon3xouomxzzdciz4miq7w42q
  Stage: 2.23s.  Configure: 1m 0.23s.  Build: 19.29s.  Install: 10.29s.  Post-install: 1.45s.  Total: 1m 33.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-zylonogvon3xouomxzzdciz4miq7w42q
==> Installing numactl-2.0.14-malxaqq4kkvpczsqx5r3razfpe5qt6px [52/89]
==> No binary for numactl-2.0.14-malxaqq4kkvpczsqx5r3razfpe5qt6px found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-malxaqq4kkvpczsqx5r3razfpe5qt6px
  Stage: 0.40s.  Autoreconf: 4.24s.  Configure: 4.69s.  Build: 1.50s.  Install: 0.53s.  Post-install: 0.02s.  Total: 11.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-malxaqq4kkvpczsqx5r3razfpe5qt6px
==> Installing pmix-5.0.1-r7czq4wc26eqaugdinuxefatztte36tv [53/89]
==> No binary for pmix-5.0.1-r7czq4wc26eqaugdinuxefatztte36tv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-r7czq4wc26eqaugdinuxefatztte36tv
  Stage: 1.07s.  Autoreconf: 0.00s.  Configure: 37.36s.  Build: 1m 4.77s.  Install: 6.56s.  Post-install: 0.10s.  Total: 1m 49.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-r7czq4wc26eqaugdinuxefatztte36tv
==> Installing openssh-9.7p1-m6g5vpyibx4qwxxg5owmkcefwu7tihvy [54/89]
==> No binary for openssh-9.7p1-m6g5vpyibx4qwxxg5owmkcefwu7tihvy found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-m6g5vpyibx4qwxxg5owmkcefwu7tihvy
  Stage: 1.41s.  Autoreconf: 0.00s.  Configure: 55.28s.  Build: 3.11s.  Install: 0.43s.  Post-install: 0.04s.  Total: 1m 0.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-m6g5vpyibx4qwxxg5owmkcefwu7tihvy
==> Installing cmake-3.27.9-bwevdeklxk73qxvys6zz4wjmwhio4rpf [55/89]
==> No binary for cmake-3.27.9-bwevdeklxk73qxvys6zz4wjmwhio4rpf found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-bwevdeklxk73qxvys6zz4wjmwhio4rpf
  Stage: 2.32s.  Bootstrap: 1m 11.77s.  Build: 1m 42.04s.  Install: 2.56s.  Post-install: 1.77s.  Total: 3m 0.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-bwevdeklxk73qxvys6zz4wjmwhio4rpf
==> Installing ninja-1.11.1-ucpfufzb3djf4v4p5cayijxjym7kqeda [56/89]
==> No binary for ninja-1.11.1-ucpfufzb3djf4v4p5cayijxjym7kqeda found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-ucpfufzb3djf4v4p5cayijxjym7kqeda
  Stage: 0.40s.  Configure: 20.12s.  Install: 0.02s.  Post-install: 0.04s.  Total: 20.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-ucpfufzb3djf4v4p5cayijxjym7kqeda
==> Installing esp-121Lin-k7qu3ymmrdylw7e4kadxze4tcl46dmws [57/89]
==> No binary for esp-121Lin-k7qu3ymmrdylw7e4kadxze4tcl46dmws found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-k7qu3ymmrdylw7e4kadxze4tcl46dmws
  Stage: 13.90s.  Install: 0.41s.  Post-install: 0.92s.  Total: 15.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-k7qu3ymmrdylw7e4kadxze4tcl46dmws
==> Installing py-pip-23.1.2-pccxt3umqk53h24trrdxh4mbxtbiyifg [58/89]
==> No binary for py-pip-23.1.2-pccxt3umqk53h24trrdxh4mbxtbiyifg found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-pccxt3umqk53h24trrdxh4mbxtbiyifg
  Stage: 1.50s.  Install: 2.34s.  Post-install: 0.19s.  Total: 4.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-pccxt3umqk53h24trrdxh4mbxtbiyifg
==> Installing openmpi-5.0.3-newd6xlsyaslyji3lwivxfewtvenbq5u [59/89]
==> No binary for openmpi-5.0.3-newd6xlsyaslyji3lwivxfewtvenbq5u found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-newd6xlsyaslyji3lwivxfewtvenbq5u
  Stage: 6.21s.  Autoreconf: 0.00s.  Configure: 2m 26.68s.  Build: 2m 21.90s.  Install: 25.49s.  Post-install: 0.50s.  Total: 5m 20.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-newd6xlsyaslyji3lwivxfewtvenbq5u
==> Installing metis-5.1.0-lfw4udj4itoj3wgmgx6ft3hqcq6zmlks [60/89]
==> No binary for metis-5.1.0-lfw4udj4itoj3wgmgx6ft3hqcq6zmlks found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-lfw4udj4itoj3wgmgx6ft3hqcq6zmlks
  Stage: 0.75s.  Cmake: 1.01s.  Build: 1.66s.  Install: 0.19s.  Post-install: 0.03s.  Total: 3.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-lfw4udj4itoj3wgmgx6ft3hqcq6zmlks
==> Installing jsoncpp-1.9.5-ytwql3odmefehywpugjfeivvqwc4bpld [61/89]
==> No binary for jsoncpp-1.9.5-ytwql3odmefehywpugjfeivvqwc4bpld found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-ytwql3odmefehywpugjfeivvqwc4bpld
  Stage: 0.40s.  Cmake: 1.44s.  Build: 2.42s.  Install: 0.12s.  Post-install: 0.04s.  Total: 4.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-ytwql3odmefehywpugjfeivvqwc4bpld
==> Installing arborx-v1.1-klbs6anktwd46jmpq3yw6rpdhxyt7svy [62/89]
==> No binary for arborx-v1.1-klbs6anktwd46jmpq3yw6rpdhxyt7svy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-klbs6anktwd46jmpq3yw6rpdhxyt7svy
  Stage: 1.05s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-klbs6anktwd46jmpq3yw6rpdhxyt7svy
==> Installing googletest-1.12.1-3avqlcmczzydirc5expgvptsrf6k5rkr [63/89]
==> No binary for googletest-1.12.1-3avqlcmczzydirc5expgvptsrf6k5rkr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-3avqlcmczzydirc5expgvptsrf6k5rkr
  Stage: 0.54s.  Cmake: 1.42s.  Build: 12.36s.  Install: 0.17s.  Post-install: 0.03s.  Total: 14.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-3avqlcmczzydirc5expgvptsrf6k5rkr
==> Installing libaec-1.0.6-aeby5abnhj7cppf5zv4ru66egu3ufnyj [64/89]
==> No binary for libaec-1.0.6-aeby5abnhj7cppf5zv4ru66egu3ufnyj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-aeby5abnhj7cppf5zv4ru66egu3ufnyj
  Stage: 0.60s.  Cmake: 0.76s.  Build: 0.85s.  Install: 0.14s.  Post-install: 0.03s.  Total: 2.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-aeby5abnhj7cppf5zv4ru66egu3ufnyj
==> Installing snappy-1.1.10-4nyresjh7ugzb5bdf26mf45vlfn3wtku [65/89]
==> No binary for snappy-1.1.10-4nyresjh7ugzb5bdf26mf45vlfn3wtku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-4nyresjh7ugzb5bdf26mf45vlfn3wtku
  Stage: 0.48s.  Cmake: 4.02s.  Build: 1.22s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-4nyresjh7ugzb5bdf26mf45vlfn3wtku
==> Installing netlib-lapack-3.11.0-p5tdjkpd4dk6tco3n4tb3fjflxta57ol [66/89]
==> No binary for netlib-lapack-3.11.0-p5tdjkpd4dk6tco3n4tb3fjflxta57ol found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-p5tdjkpd4dk6tco3n4tb3fjflxta57ol
  Stage: 0.89s.  Cmake: 5.52s.  Build: 34.66s.  Install: 1.02s.  Post-install: 0.06s.  Total: 42.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-p5tdjkpd4dk6tco3n4tb3fjflxta57ol
==> Installing py-wheel-0.41.2-tpm5cq6iowcdejwi3u3vs723qhz4my67 [67/89]
==> No binary for py-wheel-0.41.2-tpm5cq6iowcdejwi3u3vs723qhz4my67 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-tpm5cq6iowcdejwi3u3vs723qhz4my67
  Stage: 1.27s.  Install: 0.47s.  Post-install: 0.03s.  Total: 1.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-tpm5cq6iowcdejwi3u3vs723qhz4my67
==> Installing py-setuptools-69.2.0-rygneoiecr5kddvtv4kdtacem5gzadvj [68/89]
==> No binary for py-setuptools-69.2.0-rygneoiecr5kddvtv4kdtacem5gzadvj found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-rygneoiecr5kddvtv4kdtacem5gzadvj
  Stage: 1.36s.  Install: 0.81s.  Post-install: 0.10s.  Total: 2.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-rygneoiecr5kddvtv4kdtacem5gzadvj
==> Installing hdf5-1.12.2-5jj6r7gq6fxs7mup73rzfq4qn7qrqoy4 [69/89]
==> No binary for hdf5-1.12.2-5jj6r7gq6fxs7mup73rzfq4qn7qrqoy4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-5jj6r7gq6fxs7mup73rzfq4qn7qrqoy4
  Stage: 1.97s.  Cmake: 28.47s.  Build: 24.85s.  Install: 0.84s.  Post-install: 0.38s.  Total: 56.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-5jj6r7gq6fxs7mup73rzfq4qn7qrqoy4
==> Installing parallel-netcdf-1.12.3-qn7lxaiws6jjwohoo3x7pjr3n2unpjln [70/89]
==> No binary for parallel-netcdf-1.12.3-qn7lxaiws6jjwohoo3x7pjr3n2unpjln found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-qn7lxaiws6jjwohoo3x7pjr3n2unpjln
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 30.67s.  Build: 35.11s.  Install: 1.60s.  Post-install: 0.06s.  Total: 1m 8.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qn7lxaiws6jjwohoo3x7pjr3n2unpjln
==> Installing parmetis-4.0.3-zrhab4vciniytykwtkqpq4iy6xdcvgqi [71/89]
==> No binary for parmetis-4.0.3-zrhab4vciniytykwtkqpq4iy6xdcvgqi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-zrhab4vciniytykwtkqpq4iy6xdcvgqi
  Stage: 0.70s.  Cmake: 0.80s.  Build: 1.42s.  Install: 0.15s.  Post-install: 0.03s.  Total: 3.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-zrhab4vciniytykwtkqpq4iy6xdcvgqi
==> Installing c-blosc-1.21.5-yb5ol4mqz4xqcs5kw4w2arcf7r72qtpd [72/89]
==> No binary for c-blosc-1.21.5-yb5ol4mqz4xqcs5kw4w2arcf7r72qtpd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-yb5ol4mqz4xqcs5kw4w2arcf7r72qtpd
  Stage: 0.53s.  Cmake: 0.60s.  Build: 0.91s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-yb5ol4mqz4xqcs5kw4w2arcf7r72qtpd
==> Installing Tpmumps-3.0.4-x2nqc6bqznjumw2d3cvozg5c2rowyzmj [73/89]
==> No binary for Tpmumps-3.0.4-x2nqc6bqznjumw2d3cvozg5c2rowyzmj found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-x2nqc6bqznjumw2d3cvozg5c2rowyzmj
  Stage: 1.41s.  Autoreconf: 0.96s.  Configure: 7.07s.  Build: 12.55s.  Install: 0.28s.  Post-install: 0.03s.  Total: 22.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-x2nqc6bqznjumw2d3cvozg5c2rowyzmj
==> Installing py-flit-core-3.9.0-nkesdqj3xelxrvavzl4anmukt2tpyeaj [74/89]
==> No binary for py-flit-core-3.9.0-nkesdqj3xelxrvavzl4anmukt2tpyeaj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-nkesdqj3xelxrvavzl4anmukt2tpyeaj
  Stage: 0.32s.  Install: 0.67s.  Post-install: 0.05s.  Total: 1.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-nkesdqj3xelxrvavzl4anmukt2tpyeaj
==> Installing meson-1.3.2-7bmhlyfdza4damxpznejjwgyoarm5cva [75/89]
==> No binary for meson-1.3.2-7bmhlyfdza4damxpznejjwgyoarm5cva found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-7bmhlyfdza4damxpznejjwgyoarm5cva
  Stage: 2.21s.  Install: 1.59s.  Post-install: 0.11s.  Total: 3.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-7bmhlyfdza4damxpznejjwgyoarm5cva
==> Installing py-cython-3.0.8-pj5wlkfalfvgr3vlro5uffjgchifrlkz [76/89]
==> No binary for py-cython-3.0.8-pj5wlkfalfvgr3vlro5uffjgchifrlkz found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-pj5wlkfalfvgr3vlro5uffjgchifrlkz
  Stage: 1.64s.  Install: 2m 35.95s.  Post-install: 0.14s.  Total: 2m 37.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-pj5wlkfalfvgr3vlro5uffjgchifrlkz
==> Installing matio-1.5.26-ug5syuuvpvbchewvl2nj53vvxzmjfe65 [77/89]
==> No binary for matio-1.5.26-ug5syuuvpvbchewvl2nj53vvxzmjfe65 found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-ug5syuuvpvbchewvl2nj53vvxzmjfe65
  Stage: 2.12s.  Autoreconf: 0.00s.  Configure: 10.52s.  Build: 15.60s.  Install: 0.34s.  Post-install: 0.04s.  Total: 28.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-ug5syuuvpvbchewvl2nj53vvxzmjfe65
==> Installing cgns-4.4.0-pq7alujy7x2vn2dkxfonkwggol2klvts [78/89]
==> No binary for cgns-4.4.0-pq7alujy7x2vn2dkxfonkwggol2klvts found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-pq7alujy7x2vn2dkxfonkwggol2klvts
  Stage: 0.53s.  Cmake: 2.46s.  Build: 26.63s.  Install: 0.31s.  Post-install: 0.04s.  Total: 30.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-pq7alujy7x2vn2dkxfonkwggol2klvts
==> Installing netcdf-c-4.9.2-vrhuko6g6cvdslwrffzjp3lattedj2tj [79/89]
==> No binary for netcdf-c-4.9.2-vrhuko6g6cvdslwrffzjp3lattedj2tj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-vrhuko6g6cvdslwrffzjp3lattedj2tj
  Stage: 1.51s.  Autoreconf: 0.00s.  Configure: 29.62s.  Build: 15.20s.  Install: 1.99s.  Post-install: 0.05s.  Total: 48.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-vrhuko6g6cvdslwrffzjp3lattedj2tj
==> Installing ipopt-3.14.5-7xxws7dv765u547olrx64tvhza44vgiq [80/89]
==> No binary for ipopt-3.14.5-7xxws7dv765u547olrx64tvhza44vgiq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-7xxws7dv765u547olrx64tvhza44vgiq
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 14.14s.  Build: 1m 47.84s.  Install: 1.03s.  Post-install: 0.04s.  Total: 2m 3.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-7xxws7dv765u547olrx64tvhza44vgiq
==> Installing py-packaging-23.1-id4slv5k3mner7yse4szlbnsrc4s62xb [81/89]
==> No binary for py-packaging-23.1-id4slv5k3mner7yse4szlbnsrc4s62xb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-id4slv5k3mner7yse4szlbnsrc4s62xb
  Stage: 0.38s.  Install: 0.63s.  Post-install: 0.03s.  Total: 1.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-id4slv5k3mner7yse4szlbnsrc4s62xb
==> Installing trilinos-15.0.0-xw55yzzsuq56lx4qbccmwvsa6kapbynb [82/89]
==> No binary for trilinos-15.0.0-xw55yzzsuq56lx4qbccmwvsa6kapbynb found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-xw55yzzsuq56lx4qbccmwvsa6kapbynb
  Stage: 35.55s.  Cmake: 17.89s.  Build: 13m 3.66s.  Install: 4.89s.  Post-install: 3.33s.  Total: 14m 6.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-xw55yzzsuq56lx4qbccmwvsa6kapbynb
==> Installing py-pyproject-metadata-0.7.1-cxhzhshimo4zegaxqwxax4nj2mrjumxx [83/89]
==> No binary for py-pyproject-metadata-0.7.1-cxhzhshimo4zegaxqwxax4nj2mrjumxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-cxhzhshimo4zegaxqwxax4nj2mrjumxx
  Stage: 0.32s.  Install: 0.84s.  Post-install: 0.03s.  Total: 1.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-cxhzhshimo4zegaxqwxax4nj2mrjumxx
==> Installing py-meson-python-0.15.0-awhdvloiwex7thvcri7sbyxmhi7cz5xc [84/89]
==> No binary for py-meson-python-0.15.0-awhdvloiwex7thvcri7sbyxmhi7cz5xc found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-awhdvloiwex7thvcri7sbyxmhi7cz5xc
  Stage: 1.30s.  Install: 1.28s.  Post-install: 0.03s.  Total: 2.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-awhdvloiwex7thvcri7sbyxmhi7cz5xc
==> Installing py-numpy-1.26.4-qeuy2w6p7iudwagm7y4jj2zfae275zg7 [85/89]
==> No binary for py-numpy-1.26.4-qeuy2w6p7iudwagm7y4jj2zfae275zg7 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-qeuy2w6p7iudwagm7y4jj2zfae275zg7
  Stage: 2.03s.  Install: 50.45s.  Post-install: 0.29s.  Total: 52.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-qeuy2w6p7iudwagm7y4jj2zfae275zg7
==> Installing nlopt-2.7.1-au6sg2kjemyjz4d3bfwhgnijjwbmk76s [86/89]
==> No binary for nlopt-2.7.1-au6sg2kjemyjz4d3bfwhgnijjwbmk76s found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-au6sg2kjemyjz4d3bfwhgnijjwbmk76s
  Stage: 1.96s.  Cmake: 4.60s.  Build: 5.45s.  Install: 0.19s.  Post-install: 0.04s.  Total: 12.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-au6sg2kjemyjz4d3bfwhgnijjwbmk76s
==> Installing platoengine-develop-2ec5ak3sg6xtk3jajbtuorq2u5krascr [87/89]
==> No binary for platoengine-develop-2ec5ak3sg6xtk3jajbtuorq2u5krascr found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-2ec5ak3sg6xtk3jajbtuorq2u5krascr/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-2ec5ak3sg6xtk3jajbtuorq2u5krascr
  Stage: 0.00s.  Cmake: 3.83s.  Build: 2m 10.23s.  Install: 1.19s.  Post-install: 1.06s.  Total: 2m 16.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-2ec5ak3sg6xtk3jajbtuorq2u5krascr
==> Installing platoanalyze-develop-st35jrts4cz2y5r7qowqygpjchabkgqj [88/89]
==> No binary for platoanalyze-develop-st35jrts4cz2y5r7qowqygpjchabkgqj found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-st35jrts4cz2y5r7qowqygpjchabkgqj/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-st35jrts4cz2y5r7qowqygpjchabkgqj
  Stage: 0.00s.  Cmake: 3.21s.  Build: 7m 45.27s.  Install: 2.11s.  Post-install: 2.10s.  Total: 7m 52.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-st35jrts4cz2y5r7qowqygpjchabkgqj
==> Installing morphormtests-main-voglb47qixauwveu6ephm7onv4jtx3sl [89/89]
==> No binary for morphormtests-main-voglb47qixauwveu6ephm7onv4jtx3sl found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-voglb47qixauwveu6ephm7onv4jtx3sl/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-voglb47qixauwveu6ephm7onv4jtx3sl
  Stage: 0.00s.  Cmake: 1.16s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.06s.  Total: 1.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-voglb47qixauwveu6ephm7onv4jtx3sl
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.09 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.02 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.81 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.81 sec*proc (1 test)
small    =   1.24 sec*proc (4 tests)

Total Test time (real) =  15.06 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/64 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.06 sec
      Start  2: runPlatoMainUnitTester
 2/64 Test  #2: runPlatoMainUnitTester ................................   Passed   14.31 sec
      Start  3: runPlatoOperationsUnitTester
 3/64 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.09 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/64 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/64 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/64 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.69 sec
      Start  7: Analyze_MassProp3D_MMA
 7/64 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  148.09 sec
      Start  8: Analyze_CompMin2D_OC
 8/64 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    5.07 sec
      Start  9: Analyze_PruneRefine_2D
 9/64 Test  #9: Analyze_PruneRefine_2D ................................   Passed    8.15 sec
      Start 10: Analyze_PruneRefine_3D
10/64 Test #10: Analyze_PruneRefine_3D ................................   Passed   79.81 sec
      Start 11: Analyze_LocalConstraint_3D
11/64 Test #11: Analyze_LocalConstraint_3D ............................   Passed   13.82 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/64 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   40.31 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/64 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.25 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/64 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   52.98 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/64 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  229.64 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/64 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.57 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/64 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  525.73 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/64 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  134.22 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/64 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  134.71 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/64 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   19.15 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/64 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  290.16 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/64 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  186.57 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/64 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   37.36 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/64 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  906.03 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/64 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  552.66 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/64 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    7.27 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/64 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   83.54 sec
      Start 28: Analyze_MultiScenario
28/64 Test #28: Analyze_MultiScenario .................................   Passed  171.09 sec
      Start 29: Analyze_ParallelESP_MMA
29/64 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    0.41 sec
      Start 30: Elastic_Tet4_timing
30/64 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/64 Test #31: Elastic_Tet4_regression ...............................   Passed    8.28 sec
      Start 32: Elastic_Tri3_timing
32/64 Test #32: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 33: Elastic_Tri3_regression
33/64 Test #33: Elastic_Tri3_regression ...............................   Passed    0.18 sec
      Start 34: runBLASUnitTests
34/64 Test #34: runBLASUnitTests ......................................   Passed    0.18 sec
      Start 35: runPlatoMathHelpersUnitTests
35/64 Test #35: runPlatoMathHelpersUnitTests ..........................   Passed    0.23 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/64 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.17 sec
      Start 37: runElementUnitTests
37/64 Test #37: runElementUnitTests ...................................   Passed    0.18 sec
      Start 38: runLinearMaterialModelUnitTests
38/64 Test #38: runLinearMaterialModelUnitTests .......................   Passed    0.16 sec
      Start 39: runMaterialBasisUnitTests
39/64 Test #39: runMaterialBasisUnitTests .............................   Passed    0.09 sec
      Start 40: runMeshMapUnitTests
40/64 Test #40: runMeshMapUnitTests ...................................   Passed    8.69 sec
      Start 41: runPlatoMaterialModelUnitTests
41/64 Test #41: runPlatoMaterialModelUnitTests ........................   Passed    0.13 sec
      Start 42: runPlatoMathTypesUnitTests
42/64 Test #42: runPlatoMathTypesUnitTests ............................   Passed    0.08 sec
      Start 43: runPlatoSpatialModelUnitTests
43/64 Test #43: runPlatoSpatialModelUnitTests .........................   Passed    0.20 sec
      Start 44: runReadDataUnitTests
44/64 Test #44: runReadDataUnitTests ..................................   Passed    0.18 sec
      Start 45: runTensorNormUnitTests
45/64 Test #45: runTensorNormUnitTests ................................   Passed    0.09 sec
      Start 46: runAugLagStressCriterionUnitTests
46/64 Test #46: runAugLagStressCriterionUnitTests .....................   Passed    0.28 sec
      Start 47: runAugLagStressUnitTests
47/64 Test #47: runAugLagStressUnitTests ..............................   Passed    0.23 sec
      Start 48: runCriterionStateResponseUnitTests
48/64 Test #48: runCriterionStateResponseUnitTests ....................   Passed    0.20 sec
      Start 49: runEllipticNitscheUnitTests
49/64 Test #49: runEllipticNitscheUnitTests ...........................   Passed    0.19 sec
      Start 50: runElastic_Tet10UnitTests
50/64 Test #50: runElastic_Tet10UnitTests .............................   Passed    0.24 sec
      Start 51: runElastostaticTotalLagrangianUnitTests
51/64 Test #51: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.19 sec
      Start 52: runElastostaticUnitTests
52/64 Test #52: runElastostaticUnitTests ..............................   Passed    0.22 sec
      Start 53: runElectroelasticUnitTests
53/64 Test #53: runElectroelasticUnitTests ............................   Passed    0.17 sec
      Start 54: runElectrostaticsUnitTests
54/64 Test #54: runElectrostaticsUnitTests ............................   Passed    0.20 sec
      Start 55: runElectroThermalUnitTests
55/64 Test #55: runElectroThermalUnitTests ............................   Passed    0.19 sec
      Start 56: runMultipointConstraintUnitTests
56/64 Test #56: runMultipointConstraintUnitTests ......................   Passed    0.20 sec
      Start 57: runSolutionFunctionUnitTests
57/64 Test #57: runSolutionFunctionUnitTests ..........................   Passed    0.17 sec
      Start 58: runSolverInterfaceUnitTests
58/64 Test #58: runSolverInterfaceUnitTests ...........................   Passed    0.23 sec
      Start 59: runThermoelasticUnitTests
59/64 Test #59: runThermoelasticUnitTests .............................   Passed    0.18 sec
      Start 60: runThermoelastostaticTotalLagrangianUnitTests
60/64 Test #60: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.18 sec
      Start 61: runThermostaticUnitTests
61/64 Test #61: runThermostaticUnitTests ..............................   Passed    0.20 sec
      Start 62: runVolumeAverageCriterionUnitTests
62/64 Test #62: runVolumeAverageCriterionUnitTests ....................   Passed    0.23 sec
      Start 63: runTachoSolverUnitTests
63/64 Test #63: runTachoSolverUnitTests ...............................   Passed    0.13 sec
      Start 64: runHelmholtzFilterUnitTests
64/64 Test #64: runHelmholtzFilterUnitTests ...........................   Passed    0.20 sec

98% tests passed, 1 tests failed out of 64

Label Time Summary:
large     = 1131.38 sec*proc (3 tests)
medium    = 916.73 sec*proc (10 tests)
small     =  22.09 sec*proc (3 tests)

Total Test time (real) = 3687.60 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   coc5m35  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  bwevdek      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
[+]  g5jh25a          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  hql4q3e              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lpwixic                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fmhlwlf              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  rtezwtg                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  wklfrtm              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  36txsks                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
[+]  h677yj4          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  lez2gtz          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   crk7vxx      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lgikaj2          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  izmxjii              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  k7qu3ym      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  zylonog          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  uf35rlq              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  luhtzks              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mo6xpwd                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  olnvccv                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xqzzokq              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mj3k237              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b7qpp3o                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  am4vgua                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  44otryr              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  oapwfs4              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  zkv26ud              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  vu2n5hk              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  kzgqvpp              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xj3rh2n      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  trotaiw      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   l4lpczf      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   hbnosrm          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  gngtrk3              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uu54qnp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  i6nupek                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  76swpoa              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   n5zbrrv              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  hjq6vnb                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ryw5gju                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e7ism4c              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  eiw4y44              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hrcyd3c                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  malxaqq              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  m6g5vpy              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6pmsycw                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  oyxdqnc                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  h2d2n66                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   h6zte5j              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uog77lf          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  nn6ykwt      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7rulnyp      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   o2ndyfo          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  klbs6an          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  p5tdjkp          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   wi35qge          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   svt2xt7              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   cz7lm2r              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   jo6dtue              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lfw4udj              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   f6ylflj              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  yb5ol4m                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  pj6gtgt                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  4nyresj                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  aeby5ab                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  j2ekgvd                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  6xeibb3              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   pobkxt6              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   to7l5fx              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  jn43vvr              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   mu7sn4r      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  r6yos4j          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  3avqlcm          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  7xxws7d          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x2nqc6b              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ytwql3o          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  au6sg2k          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  3elkfhp              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jgafcqn                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeuy2w6          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  pj5wlkf              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  rygneoi                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  awhdvlo              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  7bmhlyf                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  ucpfufz                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ycdkpu7                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  cxhzhsh                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  id4slv5                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  nkesdqj                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  pccxt3u              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tpm5cq6              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-kzgqvppc5lj2jweqe53gr6mdi5isqhn2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-aeby5abnhj7cppf5zv4ru66egu3ufnyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-oapwfs4dtkb3rxetgsula3g6fhc3kdym
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hjq6vnbicwuqmve6oc2bp47dbqlfafcz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-uog77lftedij6mifiiekcdyj5k3k2nms
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-3avqlcmczzydirc5expgvptsrf6k5rkr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-klbs6anktwd46jmpq3yw6rpdhxyt7svy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-ytwql3odmefehywpugjfeivvqwc4bpld
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-hql4q3eixnxemoti5kkkxggbjmwmjac6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-lfw4udj4itoj3wgmgx6ft3hqcq6zmlks
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-jgafcqn4l7ujkk2q5wwb42pg5mwwaqdk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-4nyresjh7ugzb5bdf26mf45vlfn3wtku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-6xeibb3kp2l5el7p4i4rzrg3zclcxrwj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-malxaqq4kkvpczsqx5r3razfpe5qt6px
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-h677yj4a5bjafxiq46d7he3wl67zzeit
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-p5tdjkpd4dk6tco3n4tb3fjflxta57ol
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-lgikaj2siirs6dh5vobwfxx3agvqx5zz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-fmhlwlfqecjurlirt5kbbdc4jh2wz4re
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-3elkfhp34vjs7xgd4ma2iavcyaqwapea
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-mo6xpwdqolegr4vnqxj46td3d6w5ol5n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-yb5ol4mqz4xqcs5kw4w2arcf7r72qtpd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-h2d2n662yuzfcesuamqe4iajdvxfmhux
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-zkv26udxv6aic4hwl7golfjmm2aalnn6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-x2nqc6bqznjumw2d3cvozg5c2rowyzmj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w
==> Installing cuda-11.8.0-crk7vxxoooblmfz2fdajqa5rvmrqfwcl [44/77]
==> No binary for cuda-11.8.0-crk7vxxoooblmfz2fdajqa5rvmrqfwcl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-crk7vxxoooblmfz2fdajqa5rvmrqfwcl
  Stage: 1m 58.06s.  Install: 1m 43.42s.  Post-install: 7.59s.  Total: 3m 49.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-crk7vxxoooblmfz2fdajqa5rvmrqfwcl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-g5jh25appr3znthvfcnflu7qmrjwh2k7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-e7ism4c4zvmv5d7yymgc4objcl2hnzze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-luhtzkshj2g5srorxrgezj7jjyqgeg26
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-vu2n5hkxzmhyljt5apa563wrlk7aj2z4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xqzzokqcjjqyfg7bprbgiafy3edk7dop
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-7xxws7dv765u547olrx64tvhza44vgiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-mj3k2372cebnsblovxizplwh3ranfjek
==> Installing kokkos-nvcc-wrapper-4.1.00-cz7lm2ry4qcubkozb3mmhisgcddu3fhg [53/77]
==> No binary for kokkos-nvcc-wrapper-4.1.00-cz7lm2ry4qcubkozb3mmhisgcddu3fhg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-cz7lm2ry4qcubkozb3mmhisgcddu3fhg
  Stage: 0.56s.  Install: 0.00s.  Post-install: 0.02s.  Total: 0.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-cz7lm2ry4qcubkozb3mmhisgcddu3fhg
==> Installing hwloc-2.9.1-n5zbrrvkvphjfpbe6ht2ntnnyqquxxvh [54/77]
==> No binary for hwloc-2.9.1-n5zbrrvkvphjfpbe6ht2ntnnyqquxxvh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-n5zbrrvkvphjfpbe6ht2ntnnyqquxxvh
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 24.05s.  Build: 6.14s.  Install: 1.39s.  Post-install: 0.12s.  Total: 31.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-n5zbrrvkvphjfpbe6ht2ntnnyqquxxvh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-bwevdeklxk73qxvys6zz4wjmwhio4rpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-wklfrtm7aq3iqshpsmfyqygxo4eygybr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-zylonogvon3xouomxzzdciz4miq7w42q
==> Installing pmix-5.0.1-h6zte5joadeni3vckxm2atlalwzoq5fv [58/77]
==> No binary for pmix-5.0.1-h6zte5joadeni3vckxm2atlalwzoq5fv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-h6zte5joadeni3vckxm2atlalwzoq5fv
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 37.56s.  Build: 1m 4.93s.  Install: 6.56s.  Post-install: 0.11s.  Total: 1m 49.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-h6zte5joadeni3vckxm2atlalwzoq5fv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-gngtrk3ug7c3dqiszctakepk5itkqcvv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-6pmsycweqq5tcoiinuqfrngm3qikw23n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-k7qu3ymmrdylw7e4kadxze4tcl46dmws
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-qeuy2w6p7iudwagm7y4jj2zfae275zg7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-76swpoac4ravud57v5xqvktbryi74uux
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-m6g5vpyibx4qwxxg5owmkcefwu7tihvy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-au6sg2kjemyjz4d3bfwhgnijjwbmk76s
==> Installing openmpi-5.0.3-hbnosrmqpz2aiqj5zptrkwpxnrjm7ypb [66/77]
==> No binary for openmpi-5.0.3-hbnosrmqpz2aiqj5zptrkwpxnrjm7ypb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-hbnosrmqpz2aiqj5zptrkwpxnrjm7ypb
  Stage: 4.31s.  Autoreconf: 0.00s.  Configure: 2m 27.57s.  Build: 2m 22.50s.  Install: 25.49s.  Post-install: 0.51s.  Total: 5m 20.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-hbnosrmqpz2aiqj5zptrkwpxnrjm7ypb
==> Installing parallel-netcdf-1.12.3-pobkxt6ckgdj7jggyh2ldbdjlu3z5b4h [67/77]
==> No binary for parallel-netcdf-1.12.3-pobkxt6ckgdj7jggyh2ldbdjlu3z5b4h found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-pobkxt6ckgdj7jggyh2ldbdjlu3z5b4h
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 31.03s.  Build: 35.37s.  Install: 1.59s.  Post-install: 0.07s.  Total: 1m 8.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-pobkxt6ckgdj7jggyh2ldbdjlu3z5b4h
==> Installing amgx-2.3.0-o2ndyfoplukydvbhawy3pitaq33n5sqb [68/77]
==> No binary for amgx-2.3.0-o2ndyfoplukydvbhawy3pitaq33n5sqb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-o2ndyfoplukydvbhawy3pitaq33n5sqb
  Stage: 0.84s.  Cmake: 4.74s.  Build: 5m 21.45s.  Install: 3.91s.  Post-install: 4.53s.  Total: 5m 35.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-o2ndyfoplukydvbhawy3pitaq33n5sqb
==> Installing parmetis-4.0.3-to7l5fxmw4b7zgf37tma4rmvqn4s3nln [69/77]
==> No binary for parmetis-4.0.3-to7l5fxmw4b7zgf37tma4rmvqn4s3nln found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-to7l5fxmw4b7zgf37tma4rmvqn4s3nln
  Stage: 0.11s.  Cmake: 0.85s.  Build: 1.48s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-to7l5fxmw4b7zgf37tma4rmvqn4s3nln
==> Installing hdf5-1.12.2-l4lpczflaoljkv64hvwcm6mf52iyok2f [70/77]
==> No binary for hdf5-1.12.2-l4lpczflaoljkv64hvwcm6mf52iyok2f found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-l4lpczflaoljkv64hvwcm6mf52iyok2f
  Stage: 0.34s.  Cmake: 29.09s.  Build: 25.09s.  Install: 0.83s.  Post-install: 0.39s.  Total: 55.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-l4lpczflaoljkv64hvwcm6mf52iyok2f
==> Installing matio-1.5.26-jo6dtuetuoz5n5r4z6luvbsmfiqnhefr [71/77]
==> No binary for matio-1.5.26-jo6dtuetuoz5n5r4z6luvbsmfiqnhefr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-jo6dtuetuoz5n5r4z6luvbsmfiqnhefr
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 10.55s.  Build: 15.63s.  Install: 0.35s.  Post-install: 0.05s.  Total: 26.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-jo6dtuetuoz5n5r4z6luvbsmfiqnhefr
==> Installing cgns-4.4.0-svt2xt74nuu67rt54cwc3x2uclskkmkz [72/77]
==> No binary for cgns-4.4.0-svt2xt74nuu67rt54cwc3x2uclskkmkz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-svt2xt74nuu67rt54cwc3x2uclskkmkz
  Stage: 0.08s.  Cmake: 2.56s.  Build: 26.91s.  Install: 0.31s.  Post-install: 0.05s.  Total: 30.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-svt2xt74nuu67rt54cwc3x2uclskkmkz
==> Installing netcdf-c-4.9.2-f6ylfljh22tfjzzdd736qypndey4q6yl [73/77]
==> No binary for netcdf-c-4.9.2-f6ylfljh22tfjzzdd736qypndey4q6yl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-f6ylfljh22tfjzzdd736qypndey4q6yl
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 29.38s.  Build: 15.13s.  Install: 2.01s.  Post-install: 0.06s.  Total: 47.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f6ylfljh22tfjzzdd736qypndey4q6yl
==> Installing trilinos-15.0.0-wi35qgekpakz3heyl3ukmsgyg2zttzmb [74/77]
==> No binary for trilinos-15.0.0-wi35qgekpakz3heyl3ukmsgyg2zttzmb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-wi35qgekpakz3heyl3ukmsgyg2zttzmb
  Stage: 2.82s.  Cmake: 44.46s.  Build: 32m 41.02s.  Install: 6.48s.  Post-install: 4.50s.  Total: 33m 40.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wi35qgekpakz3heyl3ukmsgyg2zttzmb
==> Installing platoengine-develop-mu7sn4rle2libkh4wyiohejzmkv4uckk [75/77]
==> No binary for platoengine-develop-mu7sn4rle2libkh4wyiohejzmkv4uckk found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-mu7sn4rle2libkh4wyiohejzmkv4uckk/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-mu7sn4rle2libkh4wyiohejzmkv4uckk
  Stage: 0.00s.  Cmake: 10.62s.  Build: 4m 51.83s.  Install: 1.30s.  Post-install: 1.10s.  Total: 5m 5.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-mu7sn4rle2libkh4wyiohejzmkv4uckk
==> Installing platoanalyze-develop-7rulnypmhl7fzm3lkdeuipt6qdduw6cv [76/77]
==> No binary for platoanalyze-develop-7rulnypmhl7fzm3lkdeuipt6qdduw6cv found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-7rulnypmhl7fzm3lkdeuipt6qdduw6cv/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-7rulnypmhl7fzm3lkdeuipt6qdduw6cv
  Stage: 0.00s.  Cmake: 3.68s.  Build: 20m 44.59s.  Install: 2.88s.  Post-install: 3.10s.  Total: 20m 54.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-7rulnypmhl7fzm3lkdeuipt6qdduw6cv
==> Installing morphormtests-main-coc5m35zjh3pkmoxovvv3ih66bapkzns [77/77]
==> No binary for morphormtests-main-coc5m35zjh3pkmoxovvv3ih66bapkzns found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-coc5m35zjh3pkmoxovvv3ih66bapkzns/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-coc5m35zjh3pkmoxovvv3ih66bapkzns
  Stage: 0.00s.  Cmake: 4.16s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-coc5m35zjh3pkmoxovvv3ih66bapkzns
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.22 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.23 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.26 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.92 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.92 sec*proc (1 test)
small    =   1.72 sec*proc (4 tests)

Total Test time (real) =  15.65 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/64 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.05 sec
      Start  2: runPlatoMainUnitTester
 2/64 Test  #2: runPlatoMainUnitTester ................................   Passed   13.94 sec
      Start  3: runPlatoOperationsUnitTester
 3/64 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.25 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/64 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.01 sec
      Start  5: runPlatoToolsUnitTester
 5/64 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.19 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/64 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    4.67 sec
      Start  7: Analyze_MassProp3D_MMA
 7/64 Test  #7: Analyze_MassProp3D_MMA ................................   Passed   54.07 sec
      Start  8: Analyze_CompMin2D_OC
 8/64 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.42 sec
      Start  9: Analyze_PruneRefine_2D
 9/64 Test  #9: Analyze_PruneRefine_2D ................................   Passed    6.44 sec
      Start 10: Analyze_PruneRefine_3D
10/64 Test #10: Analyze_PruneRefine_3D ................................   Passed   30.21 sec
      Start 11: Analyze_LocalConstraint_3D
11/64 Test #11: Analyze_LocalConstraint_3D ............................   Passed    8.93 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/64 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   25.48 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/64 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    4.44 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/64 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   18.21 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/64 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed   68.85 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/64 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    4.54 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/64 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  364.44 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/64 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   52.33 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/64 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   52.48 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/64 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed    8.69 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/64 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed   97.66 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/64 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed   51.40 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/64 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   21.17 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/64 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  344.88 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/64 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  207.31 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/64 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    4.62 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/64 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   28.06 sec
      Start 28: Analyze_MultiScenario
28/64 Test #28: Analyze_MultiScenario .................................   Passed   61.29 sec
      Start 29: Analyze_ParallelESP_MMA
29/64 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    1.53 sec
      Start 30: Elastic_Tet4_timing
30/64 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/64 Test #31: Elastic_Tet4_regression ...............................   Passed    4.94 sec
      Start 32: Elastic_Tri3_timing
32/64 Test #32: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 33: Elastic_Tri3_regression
33/64 Test #33: Elastic_Tri3_regression ...............................   Passed    1.83 sec
      Start 34: runBLASUnitTests
34/64 Test #34: runBLASUnitTests ......................................   Passed    1.83 sec
      Start 35: runPlatoMathHelpersUnitTests
35/64 Test #35: runPlatoMathHelpersUnitTests ..........................   Passed    1.24 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/64 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    1.07 sec
      Start 37: runElementUnitTests
37/64 Test #37: runElementUnitTests ...................................   Passed    1.21 sec
      Start 38: runLinearMaterialModelUnitTests
38/64 Test #38: runLinearMaterialModelUnitTests .......................   Passed    1.07 sec
      Start 39: runMaterialBasisUnitTests
39/64 Test #39: runMaterialBasisUnitTests .............................   Passed    0.19 sec
      Start 40: runMeshMapUnitTests
40/64 Test #40: runMeshMapUnitTests ...................................   Passed    9.56 sec
      Start 41: runPlatoMaterialModelUnitTests
41/64 Test #41: runPlatoMaterialModelUnitTests ........................   Passed    1.13 sec
      Start 42: runPlatoMathTypesUnitTests
42/64 Test #42: runPlatoMathTypesUnitTests ............................   Passed    0.19 sec
      Start 43: runPlatoSpatialModelUnitTests
43/64 Test #43: runPlatoSpatialModelUnitTests .........................   Passed    1.15 sec
      Start 44: runReadDataUnitTests
44/64 Test #44: runReadDataUnitTests ..................................   Passed    1.07 sec
      Start 45: runTensorNormUnitTests
45/64 Test #45: runTensorNormUnitTests ................................   Passed    0.17 sec
      Start 46: runAugLagStressCriterionUnitTests
46/64 Test #46: runAugLagStressCriterionUnitTests .....................   Passed    1.88 sec
      Start 47: runAugLagStressUnitTests
47/64 Test #47: runAugLagStressUnitTests ..............................   Passed    2.05 sec
      Start 48: runCriterionStateResponseUnitTests
48/64 Test #48: runCriterionStateResponseUnitTests ....................   Passed    1.86 sec
      Start 49: runEllipticNitscheUnitTests
49/64 Test #49: runEllipticNitscheUnitTests ...........................   Passed    1.17 sec
      Start 50: runElastic_Tet10UnitTests
50/64 Test #50: runElastic_Tet10UnitTests .............................   Passed    1.87 sec
      Start 51: runElastostaticTotalLagrangianUnitTests
51/64 Test #51: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.11 sec
      Start 52: runElastostaticUnitTests
52/64 Test #52: runElastostaticUnitTests ..............................   Passed    1.17 sec
      Start 53: runElectroelasticUnitTests
53/64 Test #53: runElectroelasticUnitTests ............................   Passed    1.12 sec
      Start 54: runElectrostaticsUnitTests
54/64 Test #54: runElectrostaticsUnitTests ............................   Passed    1.16 sec
      Start 55: runElectroThermalUnitTests
55/64 Test #55: runElectroThermalUnitTests ............................   Passed    1.12 sec
      Start 56: runMultipointConstraintUnitTests
56/64 Test #56: runMultipointConstraintUnitTests ......................   Passed    1.84 sec
      Start 57: runSolutionFunctionUnitTests
57/64 Test #57: runSolutionFunctionUnitTests ..........................   Passed    1.12 sec
      Start 58: runSolverInterfaceUnitTests
58/64 Test #58: runSolverInterfaceUnitTests ...........................   Passed    2.38 sec
      Start 59: runThermoelasticUnitTests
59/64 Test #59: runThermoelasticUnitTests .............................   Passed    1.84 sec
      Start 60: runThermoelastostaticTotalLagrangianUnitTests
60/64 Test #60: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.19 sec
      Start 61: runThermostaticUnitTests
61/64 Test #61: runThermostaticUnitTests ..............................   Passed    1.12 sec
      Start 62: runVolumeAverageCriterionUnitTests
62/64 Test #62: runVolumeAverageCriterionUnitTests ....................   Passed    2.38 sec
      Start 63: runTachoSolverUnitTests
63/64 Test #63: runTachoSolverUnitTests ...............................   Passed    1.06 sec
      Start 64: runHelmholtzFilterUnitTests
64/64 Test #64: runHelmholtzFilterUnitTests ...........................   Passed    1.84 sec

98% tests passed, 1 tests failed out of 64

Label Time Summary:
large     = 589.97 sec*proc (3 tests)
medium    = 343.29 sec*proc (10 tests)
small     =  13.61 sec*proc (3 tests)

Total Test time (real) = 1597.58 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
