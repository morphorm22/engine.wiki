Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  47% (95/202)Updating files:  48% (97/202)Updating files:  49% (99/202)Updating files:  50% (101/202)Updating files:  51% (104/202)Updating files:  52% (106/202)Updating files:  53% (108/202)Updating files:  54% (110/202)Updating files:  55% (112/202)Updating files:  56% (114/202)Updating files:  57% (116/202)Updating files:  58% (118/202)Updating files:  59% (120/202)Updating files:  60% (122/202)Updating files:  61% (124/202)Updating files:  62% (126/202)Updating files:  63% (128/202)Updating files:  64% (130/202)Updating files:  65% (132/202)Updating files:  66% (134/202)Updating files:  67% (136/202)Updating files:  68% (138/202)Updating files:  69% (140/202)Updating files:  70% (142/202)Updating files:  71% (144/202)Updating files:  72% (146/202)Updating files:  73% (148/202)Updating files:  74% (150/202)Updating files:  75% (152/202)Updating files:  76% (154/202)Updating files:  77% (156/202)Updating files:  78% (158/202)Updating files:  79% (160/202)Updating files:  80% (162/202)Updating files:  81% (164/202)Updating files:  81% (165/202)Updating files:  82% (166/202)Updating files:  83% (168/202)Updating files:  84% (170/202)Updating files:  85% (172/202)Updating files:  86% (174/202)Updating files:  87% (176/202)Updating files:  88% (178/202)Updating files:  89% (180/202)Updating files:  90% (182/202)Updating files:  91% (184/202)Updating files:  92% (186/202)Updating files:  93% (188/202)Updating files:  94% (190/202)Updating files:  95% (192/202)Updating files:  96% (194/202)Updating files:  97% (196/202)Updating files:  98% (198/202)Updating files:  99% (200/202)Updating files: 100% (202/202)Updating files: 100% (202/202), done.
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
 -   55x6m7m  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   c3mfx5r      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   we65oad          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   px3hwrh              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6mncazu              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   x2zqsg4                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ruermg3          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   ll5ho36          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fo3dmax      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6vfqt5s          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   ivgskdr              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   nhtua3w                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kki3ovl              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   klspx47                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mr7xcc4                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jjiqjlm              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gct52ii              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xabzzed                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   4eipqt4                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   stdawpe                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   zgziepa                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   aaj4vq2              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5hkax7w              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   5skfb73              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   ocktqbp              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   si7yqor              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zmlnzqh              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   kclis5k      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  7mqiz5u      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dwvnsxk      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   hd73d2u      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   pyphohw          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   casm2i2              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pn4mqf7                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   em23ll6                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   molnll5              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   thnhrmf              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ibehxeg                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4vnaucm                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wpnnmjf              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4zo2o6j              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w3wr6bs                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   oewcgl4              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   o6zzv45              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mcnc6ad                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4yeeikh                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iemqu35                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nuv6eah              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   xilvwxq                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   iu2xndz              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   sjvxlcz          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mbskloa      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5zqtmrz      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   vl5norl          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   n5qfsae          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   act6ini          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   5qqj2j2              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   2uxqb72              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mwjzrfr              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   frtqbss              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   fjitwr4                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   aujy27s                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   c74lgkh                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   o4qmqpy                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   u42qq34                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   mzjl2in              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   qux2kio              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   v26jd47              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   srs4pxk              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   ryf4zgm      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   etaftbg          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   zy76ehv          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   ipmpgii          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mwnhjdi              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vlouy4b          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   jxprhtf          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ykr57ms              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4sqhawj                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bubxpm6          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   f5jnlh7              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   abgso2q                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   taddr4u              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   vetebit                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   c56hpls                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ncsl7ce                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   njoejzy                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   3zb2grq                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   3nhl73d                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   xil2k4d              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   wtgx2m5              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-7mqiz5uhrisyhi2uqq47kxhk533pxs36)
==> Installing gcc-runtime-11.4.0-kclis5krqgcwxd7ukglwez5n6pemr3t6 [2/90]
==> No binary for gcc-runtime-11.4.0-kclis5krqgcwxd7ukglwez5n6pemr3t6 found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-kclis5krqgcwxd7ukglwez5n6pemr3t6
  Stage: 0.00s.  Install: 0.11s.  Post-install: 0.05s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-kclis5krqgcwxd7ukglwez5n6pemr3t6
==> Installing ca-certificates-mozilla-2023-05-30-x2zqsg4kt2dawnrndqtcuhjri2chcm5k [3/90]
==> No binary for ca-certificates-mozilla-2023-05-30-x2zqsg4kt2dawnrndqtcuhjri2chcm5k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-x2zqsg4kt2dawnrndqtcuhjri2chcm5k
  Stage: 0.36s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-x2zqsg4kt2dawnrndqtcuhjri2chcm5k
==> Installing re2c-2.2-ncsl7cegfyr4i2dp4uyphpl3uyxrdfyg [4/90]
==> No binary for re2c-2.2-ncsl7cegfyr4i2dp4uyphpl3uyxrdfyg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-ncsl7cegfyr4i2dp4uyphpl3uyxrdfyg
  Stage: 0.74s.  Configure: 8.35s.  Build: 6.76s.  Install: 0.18s.  Post-install: 0.05s.  Total: 16.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-ncsl7cegfyr4i2dp4uyphpl3uyxrdfyg
==> Installing gmake-4.4.1-dwvnsxkliiagtuknn3ivvhw3hprkmyuz [5/90]
==> No binary for gmake-4.4.1-dwvnsxkliiagtuknn3ivvhw3hprkmyuz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-dwvnsxkliiagtuknn3ivvhw3hprkmyuz
  Stage: 0.55s.  Install: 17.89s.  Post-install: 0.01s.  Total: 18.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-dwvnsxkliiagtuknn3ivvhw3hprkmyuz
==> Installing boost-1.84.0-etaftbgr4d5zbpigctenwllw66ufqtz5 [6/90]
==> No binary for boost-1.84.0-etaftbgr4d5zbpigctenwllw66ufqtz5 found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-etaftbgr4d5zbpigctenwllw66ufqtz5
  Stage: 38.24s.  Install: 57.30s.  Post-install: 2.58s.  Total: 1m 38.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-etaftbgr4d5zbpigctenwllw66ufqtz5
==> Installing pcre2-10.42-4sqhawjadqfc7dbq5ndyzte4roii5hkc [7/90]
==> No binary for pcre2-10.42-4sqhawjadqfc7dbq5ndyzte4roii5hkc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-4sqhawjadqfc7dbq5ndyzte4roii5hkc
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 6.94s.  Build: 12.68s.  Install: 0.99s.  Post-install: 0.05s.  Total: 21.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-4sqhawjadqfc7dbq5ndyzte4roii5hkc
==> Installing libmd-1.0.4-mr7xcc4ss7y6csy3pozjan4oii3axmbk [8/90]
==> No binary for libmd-1.0.4-mr7xcc4ss7y6csy3pozjan4oii3axmbk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-mr7xcc4ss7y6csy3pozjan4oii3axmbk
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 6.73s.  Build: 0.74s.  Install: 0.34s.  Post-install: 0.02s.  Total: 8.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-mr7xcc4ss7y6csy3pozjan4oii3axmbk
==> Installing libiconv-1.17-xabzzede2dfavyhogxrjbryplgqm4cu7 [9/90]
==> No binary for libiconv-1.17-xabzzede2dfavyhogxrjbryplgqm4cu7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-xabzzede2dfavyhogxrjbryplgqm4cu7
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 21.91s.  Build: 7.88s.  Install: 1.30s.  Post-install: 0.04s.  Total: 31.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-xabzzede2dfavyhogxrjbryplgqm4cu7
==> Installing libffi-3.4.6-aaj4vq2feaofo7wnhzmh2txxf5wubrs6 [10/90]
==> No binary for libffi-3.4.6-aaj4vq2feaofo7wnhzmh2txxf5wubrs6 found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-aaj4vq2feaofo7wnhzmh2txxf5wubrs6
  Stage: 1.80s.  Autoreconf: 0.00s.  Configure: 8.58s.  Build: 1.28s.  Install: 0.48s.  Post-install: 0.02s.  Total: 12.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-aaj4vq2feaofo7wnhzmh2txxf5wubrs6
==> Installing zstd-1.5.6-u42qq34z2ndtbheo3yr2eo7ywxtipyf7 [11/90]
==> No binary for zstd-1.5.6-u42qq34z2ndtbheo3yr2eo7ywxtipyf7 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-u42qq34z2ndtbheo3yr2eo7ywxtipyf7
  Stage: 1.94s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.32s.  Post-install: 0.03s.  Total: 15.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-u42qq34z2ndtbheo3yr2eo7ywxtipyf7
==> Installing findutils-4.9.0-w3wr6bsk5pexa6v5hibdfsk6qfbv2boq [12/90]
==> No binary for findutils-4.9.0-w3wr6bsk5pexa6v5hibdfsk6qfbv2boq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-w3wr6bsk5pexa6v5hibdfsk6qfbv2boq
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 1m 1.41s.  Build: 3.37s.  Install: 1.73s.  Post-install: 0.04s.  Total: 1m 7.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-w3wr6bsk5pexa6v5hibdfsk6qfbv2boq
==> Installing zlib-1.3.1-srs4pxkaofsd53np6l47f4wtlc6hj6sr [13/90]
==> No binary for zlib-1.3.1-srs4pxkaofsd53np6l47f4wtlc6hj6sr found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-srs4pxkaofsd53np6l47f4wtlc6hj6sr
  Stage: 1.24s.  Edit: 0.71s.  Build: 0.53s.  Install: 0.93s.  Post-install: 0.01s.  Total: 3.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-srs4pxkaofsd53np6l47f4wtlc6hj6sr
==> Installing lz4-1.9.4-aujy27sj2uuayhu7yc3db7g4fsbj7qsp [14/90]
==> No binary for lz4-1.9.4-aujy27sj2uuayhu7yc3db7g4fsbj7qsp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-aujy27sj2uuayhu7yc3db7g4fsbj7qsp
  Stage: 0.42s.  Edit: 0.00s.  Build: 1.48s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-aujy27sj2uuayhu7yc3db7g4fsbj7qsp
==> Installing berkeley-db-18.1.40-xilvwxqtj5r35rs2j5eurhowwaob2zeo [15/90]
==> No binary for berkeley-db-18.1.40-xilvwxqtj5r35rs2j5eurhowwaob2zeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-xilvwxqtj5r35rs2j5eurhowwaob2zeo
  Stage: 1.39s.  Autoreconf: 0.00s.  Configure: 22.21s.  Build: 5.60s.  Install: 0.83s.  Post-install: 0.03s.  Total: 30.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-xilvwxqtj5r35rs2j5eurhowwaob2zeo
==> Installing pkgconf-1.9.5-sjvxlczb4atnrogag35njycanbn3p4gx [16/90]
==> No binary for pkgconf-1.9.5-sjvxlczb4atnrogag35njycanbn3p4gx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-sjvxlczb4atnrogag35njycanbn3p4gx
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 5.10s.  Build: 1.24s.  Install: 0.41s.  Post-install: 0.03s.  Total: 7.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-sjvxlczb4atnrogag35njycanbn3p4gx
==> Installing zlib-ng-2.1.6-ll5ho36l3zk57ytbvya2xrpyh4ocs6vx [17/90]
==> No binary for zlib-ng-2.1.6-ll5ho36l3zk57ytbvya2xrpyh4ocs6vx found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-ll5ho36l3zk57ytbvya2xrpyh4ocs6vx
  Stage: 1.90s.  Autoreconf: 0.00s.  Configure: 4.77s.  Build: 0.95s.  Install: 0.11s.  Post-install: 0.01s.  Total: 7.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-ll5ho36l3zk57ytbvya2xrpyh4ocs6vx
==> Installing util-macros-1.19.3-4vnaucmubbjja4fzxemr37xiuwai6zqw [18/90]
==> No binary for util-macros-1.19.3-4vnaucmubbjja4fzxemr37xiuwai6zqw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-4vnaucmubbjja4fzxemr37xiuwai6zqw
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 1.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-4vnaucmubbjja4fzxemr37xiuwai6zqw
==> Installing xz-5.4.6-zmlnzqhg5rxg4qlgwmmptoeuxk6gaoo2 [19/90]
==> No binary for xz-5.4.6-zmlnzqhg5rxg4qlgwmmptoeuxk6gaoo2 found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-zmlnzqhg5rxg4qlgwmmptoeuxk6gaoo2
  Stage: 7.51s.  Autoreconf: 0.00s.  Configure: 13.44s.  Build: 3.68s.  Install: 2.59s.  Post-install: 0.06s.  Total: 27.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-zmlnzqhg5rxg4qlgwmmptoeuxk6gaoo2
==> Installing libsigsegv-2.14-em23ll6wo4bz43bnypnhk27ivpfrdi3n [20/90]
==> No binary for libsigsegv-2.14-em23ll6wo4bz43bnypnhk27ivpfrdi3n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-em23ll6wo4bz43bnypnhk27ivpfrdi3n
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 7.56s.  Build: 0.84s.  Install: 0.22s.  Post-install: 0.01s.  Total: 9.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-em23ll6wo4bz43bnypnhk27ivpfrdi3n
==> Installing numdiff-5.9.0-mbskloazarflvndqd34a7mnl36vew6cg [21/90]
==> No binary for numdiff-5.9.0-mbskloazarflvndqd34a7mnl36vew6cg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-mbskloazarflvndqd34a7mnl36vew6cg
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 8.10s.  Build: 0.19s.  Install: 1.12s.  Post-install: 0.02s.  Total: 9.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-mbskloazarflvndqd34a7mnl36vew6cg
==> Installing libbsd-0.12.1-klspx47hccjbfhjicuox7ckeyjqeydn4 [22/90]
==> No binary for libbsd-0.12.1-klspx47hccjbfhjicuox7ckeyjqeydn4 found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-klspx47hccjbfhjicuox7ckeyjqeydn4
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 11.32s.  Build: 1.76s.  Install: 0.56s.  Post-install: 0.05s.  Total: 14.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-klspx47hccjbfhjicuox7ckeyjqeydn4
==> Installing diffutils-3.10-nhtua3wmcjzrhz7aflnkkphwy5hreqnz [23/90]
==> No binary for diffutils-3.10-nhtua3wmcjzrhz7aflnkkphwy5hreqnz found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-nhtua3wmcjzrhz7aflnkkphwy5hreqnz
  Stage: 2.61s.  Autoreconf: 0.00s.  Configure: 41.69s.  Build: 1.85s.  Install: 0.95s.  Post-install: 0.03s.  Total: 47.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-nhtua3wmcjzrhz7aflnkkphwy5hreqnz
==> Installing ncurses-6.4-ruermg3rbpsgwjkzudokvjue4dugp2vt [24/90]
==> No binary for ncurses-6.4-ruermg3rbpsgwjkzudokvjue4dugp2vt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ruermg3rbpsgwjkzudokvjue4dugp2vt
  Stage: 1.41s.  Autoreconf: 0.00s.  Configure: 39.29s.  Build: 14.26s.  Install: 6.65s.  Post-install: 0.45s.  Total: 1m 2.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ruermg3rbpsgwjkzudokvjue4dugp2vt
==> Installing util-linux-uuid-2.38.1-si7yqoreykbv2tsqv3mi6n3zkt5pzfg2 [25/90]
==> No binary for util-linux-uuid-2.38.1-si7yqoreykbv2tsqv3mi6n3zkt5pzfg2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-si7yqoreykbv2tsqv3mi6n3zkt5pzfg2
  Stage: 1.09s.  Autoreconf: 0.00s.  Configure: 27.62s.  Build: 0.85s.  Install: 0.72s.  Post-install: 0.04s.  Total: 30.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-si7yqoreykbv2tsqv3mi6n3zkt5pzfg2
==> Installing nghttp2-1.57.0-px3hwrhqcv2r4oejsf6slp66jsqpteay [26/90]
==> No binary for nghttp2-1.57.0-px3hwrhqcv2r4oejsf6slp66jsqpteay found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-px3hwrhqcv2r4oejsf6slp66jsqpteay
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 15.60s.  Build: 3.08s.  Install: 0.54s.  Post-install: 0.02s.  Total: 19.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-px3hwrhqcv2r4oejsf6slp66jsqpteay
==> Installing pigz-2.8-zgziepalygt56m3xlpi6bezvy4aot664 [27/90]
==> No binary for pigz-2.8-zgziepalygt56m3xlpi6bezvy4aot664 found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-zgziepalygt56m3xlpi6bezvy4aot664
  Stage: 1.73s.  Edit: 0.00s.  Build: 1.23s.  Install: 0.00s.  Post-install: 0.01s.  Total: 3.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-zgziepalygt56m3xlpi6bezvy4aot664
==> Installing swig-4.1.1-ykr57ms6ohcnujs44nphw22ayzsahfkf [28/90]
==> No binary for swig-4.1.1-ykr57ms6ohcnujs44nphw22ayzsahfkf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-ykr57ms6ohcnujs44nphw22ayzsahfkf
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 12.66s.  Build: 4.15s.  Install: 7.70s.  Post-install: 0.13s.  Total: 25.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-ykr57ms6ohcnujs44nphw22ayzsahfkf
==> Installing libxml2-2.10.3-4eipqt4y532upes4escttouk45tyjzsr [29/90]
==> No binary for libxml2-2.10.3-4eipqt4y532upes4escttouk45tyjzsr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-4eipqt4y532upes4escttouk45tyjzsr/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-4eipqt4y532upes4escttouk45tyjzsr/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-4eipqt4y532upes4escttouk45tyjzsr
  Stage: 1.79s.  Autoreconf: 0.00s.  Configure: 9.39s.  Build: 5.19s.  Install: 0.54s.  Post-install: 0.05s.  Total: 17.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-4eipqt4y532upes4escttouk45tyjzsr
==> Installing expat-2.6.2-kki3ovlsfradhdht464jejxdssxi54mp [30/90]
==> No binary for expat-2.6.2-kki3ovlsfradhdht464jejxdssxi54mp found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-kki3ovlsfradhdht464jejxdssxi54mp
  Stage: 1.79s.  Autoreconf: 0.00s.  Configure: 9.22s.  Build: 4.56s.  Install: 0.53s.  Post-install: 0.02s.  Total: 16.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-kki3ovlsfradhdht464jejxdssxi54mp
==> Installing bzip2-1.0.8-ivgskdrksc2slcv7xbrotkwoyej3kaju [31/90]
==> No binary for bzip2-1.0.8-ivgskdrksc2slcv7xbrotkwoyej3kaju found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-ivgskdrksc2slcv7xbrotkwoyej3kaju
  Stage: 1.08s.  Install: 1.94s.  Post-install: 0.01s.  Total: 3.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-ivgskdrksc2slcv7xbrotkwoyej3kaju
==> Installing m4-1.4.19-pn4mqf7cwdhgjugatqcwjdywo7hpc22b [32/90]
==> No binary for m4-1.4.19-pn4mqf7cwdhgjugatqcwjdywo7hpc22b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-pn4mqf7cwdhgjugatqcwjdywo7hpc22b
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 51.79s.  Build: 3.54s.  Install: 0.97s.  Post-install: 0.03s.  Total: 57.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-pn4mqf7cwdhgjugatqcwjdywo7hpc22b
==> Installing readline-8.2-5skfb73etcy5ipkkjkdt743ibxowzrnd [33/90]
==> No binary for readline-8.2-5skfb73etcy5ipkkjkdt743ibxowzrnd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-5skfb73etcy5ipkkjkdt743ibxowzrnd
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 9.78s.  Build: 1.11s.  Install: 0.19s.  Post-install: 0.02s.  Total: 12.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-5skfb73etcy5ipkkjkdt743ibxowzrnd
==> Installing libedit-3.1-20230828-iemqu35lrkrik7evjrbbugnsdywmhd5t [34/90]
==> No binary for libedit-3.1-20230828-iemqu35lrkrik7evjrbbugnsdywmhd5t found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-iemqu35lrkrik7evjrbbugnsdywmhd5t
  Stage: 3.17s.  Autoreconf: 0.00s.  Configure: 9.79s.  Build: 2.06s.  Install: 0.42s.  Post-install: 0.02s.  Total: 15.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-iemqu35lrkrik7evjrbbugnsdywmhd5t
==> Installing tar-1.34-stdawpe2k4myg4nwsg4urqzd4g25brpk [35/90]
==> No binary for tar-1.34-stdawpe2k4myg4nwsg4urqzd4g25brpk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-stdawpe2k4myg4nwsg4urqzd4g25brpk
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 48.27s.  Build: 3.84s.  Install: 0.90s.  Post-install: 0.04s.  Total: 53.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-stdawpe2k4myg4nwsg4urqzd4g25brpk
==> Installing bison-3.8.2-4yeeikhmqgtbmfrf5m7hv6vu4hz2bc44 [36/90]
==> No binary for bison-3.8.2-4yeeikhmqgtbmfrf5m7hv6vu4hz2bc44 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-4yeeikhmqgtbmfrf5m7hv6vu4hz2bc44
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 40.70s.  Build: 1.92s.  Install: 1.55s.  Post-install: 0.06s.  Total: 45.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-4yeeikhmqgtbmfrf5m7hv6vu4hz2bc44
==> Installing libtool-2.4.7-4zo2o6j2zci4grseczqzefnw6b5gyh4j [37/90]
==> No binary for libtool-2.4.7-4zo2o6j2zci4grseczqzefnw6b5gyh4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-4zo2o6j2zci4grseczqzefnw6b5gyh4j
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 11.74s.  Build: 1.62s.  Install: 0.82s.  Post-install: 0.03s.  Total: 14.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-4zo2o6j2zci4grseczqzefnw6b5gyh4j
==> Installing gdbm-1.23-jjiqjlmog7mt4ayp6m7xwpfs2vtnwpk2 [38/90]
==> No binary for gdbm-1.23-jjiqjlmog7mt4ayp6m7xwpfs2vtnwpk2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-jjiqjlmog7mt4ayp6m7xwpfs2vtnwpk2
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 8.55s.  Build: 2.21s.  Install: 1.04s.  Post-install: 0.03s.  Total: 12.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-jjiqjlmog7mt4ayp6m7xwpfs2vtnwpk2
==> Installing sqlite-3.43.2-ocktqbpfamtf4qsvtd3a34joci4vf66d [39/90]
==> No binary for sqlite-3.43.2-ocktqbpfamtf4qsvtd3a34joci4vf66d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-ocktqbpfamtf4qsvtd3a34joci4vf66d
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 6.33s.  Build: 1m 0.92s.  Install: 0.31s.  Post-install: 0.04s.  Total: 1m 8.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ocktqbpfamtf4qsvtd3a34joci4vf66d
==> Installing gettext-0.22.4-gct52iitg4jqtj6asweudjixqlv5yeyx [40/90]
==> No binary for gettext-0.22.4-gct52iitg4jqtj6asweudjixqlv5yeyx found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-gct52iitg4jqtj6asweudjixqlv5yeyx
  Stage: 2.81s.  Autoreconf: 0.00s.  Configure: 2m 47.25s.  Build: 1m 42.29s.  Install: 27.36s.  Post-install: 0.37s.  Total: 5m 0.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-gct52iitg4jqtj6asweudjixqlv5yeyx
==> Installing libpciaccess-0.17-ibehxegnbcrpmbzuj5vgxp45uuuxl4ga [41/90]
==> No binary for libpciaccess-0.17-ibehxegnbcrpmbzuj5vgxp45uuuxl4ga found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-ibehxegnbcrpmbzuj5vgxp45uuuxl4ga
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 7.98s.  Build: 1.17s.  Install: 0.35s.  Post-install: 0.01s.  Total: 10.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-ibehxegnbcrpmbzuj5vgxp45uuuxl4ga
==> Installing perl-5.38.0-nuv6eahekaxm5yk36kvskylsrw2fatfz [42/90]
==> No binary for perl-5.38.0-nuv6eahekaxm5yk36kvskylsrw2fatfz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-nuv6eahekaxm5yk36kvskylsrw2fatfz/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-nuv6eahekaxm5yk36kvskylsrw2fatfz/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-nuv6eahekaxm5yk36kvskylsrw2fatfz
  Stage: 1.20s.  Configure: 1m 13.63s.  Build: 25.26s.  Install: 15.47s.  Post-install: 0.49s.  Total: 1m 56.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-nuv6eahekaxm5yk36kvskylsrw2fatfz
==> Installing hwloc-2.9.1-thnhrmflzobszd4mfs766fzjbjxg5nmn [43/90]
==> No binary for hwloc-2.9.1-thnhrmflzobszd4mfs766fzjbjxg5nmn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-thnhrmflzobszd4mfs766fzjbjxg5nmn
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 23.21s.  Build: 5.98s.  Install: 1.42s.  Post-install: 0.11s.  Total: 31.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-thnhrmflzobszd4mfs766fzjbjxg5nmn
==> Installing openblas-0.3.26-mzjl2in7xxsnx6xwboaaiftyg2prlfmo [44/90]
==> No binary for openblas-0.3.26-mzjl2in7xxsnx6xwboaaiftyg2prlfmo found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-mzjl2in7xxsnx6xwboaaiftyg2prlfmo
  Stage: 2.62s.  Edit: 0.00s.  Build: 3m 11.44s.  Install: 2.82s.  Post-install: 0.11s.  Total: 3m 17.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-mzjl2in7xxsnx6xwboaaiftyg2prlfmo
==> Installing openssl-3.2.1-6mncazuigs6n4ls7q6vrzodvljs7gac3 [45/90]
==> No binary for openssl-3.2.1-6mncazuigs6n4ls7q6vrzodvljs7gac3 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-6mncazuigs6n4ls7q6vrzodvljs7gac3
  Stage: 4.62s.  Install: 34.18s.  Post-install: 0.06s.  Total: 38.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-6mncazuigs6n4ls7q6vrzodvljs7gac3
==> Installing libxcrypt-4.4.35-5hkax7wbizpkgbl7hbshcbh473azipkw [46/90]
==> No binary for libxcrypt-4.4.35-5hkax7wbizpkgbl7hbshcbh473azipkw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-5hkax7wbizpkgbl7hbshcbh473azipkw
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 9.60s.  Build: 3.06s.  Install: 0.31s.  Post-install: 0.02s.  Total: 13.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-5hkax7wbizpkgbl7hbshcbh473azipkw
==> Installing autoconf-2.72-casm2i2jn64untl55k7gl6ajjoy3dw6q [47/90]
==> No binary for autoconf-2.72-casm2i2jn64untl55k7gl6ajjoy3dw6q found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-casm2i2jn64untl55k7gl6ajjoy3dw6q
  Stage: 2.06s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.27s.  Install: 0.21s.  Post-install: 0.03s.  Total: 4.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-casm2i2jn64untl55k7gl6ajjoy3dw6q
==> Installing curl-8.6.0-we65oadwrmbhz4gt2xzitwwtmjzsrgwq [48/90]
==> No binary for curl-8.6.0-we65oadwrmbhz4gt2xzitwwtmjzsrgwq found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-we65oadwrmbhz4gt2xzitwwtmjzsrgwq
  Stage: 3.17s.  Autoreconf: 0.00s.  Configure: 35.42s.  Build: 7.86s.  Install: 1.46s.  Post-install: 0.09s.  Total: 48.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-we65oadwrmbhz4gt2xzitwwtmjzsrgwq
==> Installing libevent-2.1.12-wpnnmjflipnbtr5uehqrrj7k2fvil5pe [49/90]
==> No binary for libevent-2.1.12-wpnnmjflipnbtr5uehqrrj7k2fvil5pe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-wpnnmjflipnbtr5uehqrrj7k2fvil5pe
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 19.01s.  Build: 3.49s.  Install: 0.69s.  Post-install: 0.03s.  Total: 23.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-wpnnmjflipnbtr5uehqrrj7k2fvil5pe
==> Installing krb5-1.20.1-mcnc6adnv3ifkekqxuwi3d2qwh2e7pm7 [50/90]
==> No binary for krb5-1.20.1-mcnc6adnv3ifkekqxuwi3d2qwh2e7pm7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-mcnc6adnv3ifkekqxuwi3d2qwh2e7pm7
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 28.39s.  Build: 17.56s.  Install: 2.29s.  Post-install: 0.06s.  Total: 49.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-mcnc6adnv3ifkekqxuwi3d2qwh2e7pm7
==> Installing python-3.11.7-6vfqt5srcs4fkr7c3sxrrv4w4mxzt6si [51/90]
==> No binary for python-3.11.7-6vfqt5srcs4fkr7c3sxrrv4w4mxzt6si found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-6vfqt5srcs4fkr7c3sxrrv4w4mxzt6si
  Stage: 2.13s.  Configure: 1m 1.75s.  Build: 19.05s.  Install: 10.35s.  Post-install: 1.44s.  Total: 1m 34.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-6vfqt5srcs4fkr7c3sxrrv4w4mxzt6si
==> Installing automake-1.16.5-molnll5nkijbmiewqz265vnx6ve4lbv7 [52/90]
==> No binary for automake-1.16.5-molnll5nkijbmiewqz265vnx6ve4lbv7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-molnll5nkijbmiewqz265vnx6ve4lbv7
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 3.44s.  Build: 0.43s.  Install: 0.28s.  Post-install: 0.04s.  Total: 4.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-molnll5nkijbmiewqz265vnx6ve4lbv7
==> Installing cmake-3.27.9-c3mfx5rb73r2ejf4ufg2afjqbuafpaqd [53/90]
==> No binary for cmake-3.27.9-c3mfx5rb73r2ejf4ufg2afjqbuafpaqd found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-c3mfx5rb73r2ejf4ufg2afjqbuafpaqd
  Stage: 2.49s.  Bootstrap: 1m 11.85s.  Build: 1m 41.97s.  Install: 2.53s.  Post-install: 1.76s.  Total: 3m 0.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-c3mfx5rb73r2ejf4ufg2afjqbuafpaqd
==> Installing pmix-5.0.1-iu2xndzgt7yaznvz2xhnayo7dz6u2ov5 [54/90]
==> No binary for pmix-5.0.1-iu2xndzgt7yaznvz2xhnayo7dz6u2ov5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-iu2xndzgt7yaznvz2xhnayo7dz6u2ov5
  Stage: 1.21s.  Autoreconf: 0.00s.  Configure: 37.44s.  Build: 1m 4.91s.  Install: 6.54s.  Post-install: 0.10s.  Total: 1m 50.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-iu2xndzgt7yaznvz2xhnayo7dz6u2ov5
==> Installing openssh-9.7p1-o6zzv45tkvl4hivias46utnneh6ymz5z [55/90]
==> No binary for openssh-9.7p1-o6zzv45tkvl4hivias46utnneh6ymz5z found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-o6zzv45tkvl4hivias46utnneh6ymz5z
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 55.83s.  Build: 3.08s.  Install: 0.39s.  Post-install: 0.04s.  Total: 1m 0.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-o6zzv45tkvl4hivias46utnneh6ymz5z
==> Installing py-pip-23.1.2-xil2k4dalk42ddjiddnstqsi53jntjj3 [56/90]
==> No binary for py-pip-23.1.2-xil2k4dalk42ddjiddnstqsi53jntjj3 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-xil2k4dalk42ddjiddnstqsi53jntjj3
  Stage: 1.19s.  Install: 2.29s.  Post-install: 0.20s.  Total: 3.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-xil2k4dalk42ddjiddnstqsi53jntjj3
==> Installing ninja-1.11.1-c56hplsmy3lxwcc53w343hpwpmjw22d2 [57/90]
==> No binary for ninja-1.11.1-c56hplsmy3lxwcc53w343hpwpmjw22d2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-c56hplsmy3lxwcc53w343hpwpmjw22d2
  Stage: 0.44s.  Configure: 20.13s.  Install: 0.01s.  Post-install: 0.04s.  Total: 20.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-c56hplsmy3lxwcc53w343hpwpmjw22d2
==> Installing esp-121Lin-fo3dmax7c46ahl4gqrmuy72egz6x2uvr [58/90]
==> No binary for esp-121Lin-fo3dmax7c46ahl4gqrmuy72egz6x2uvr found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-fo3dmax7c46ahl4gqrmuy72egz6x2uvr
  Stage: 13.67s.  Install: 0.46s.  Post-install: 0.93s.  Total: 15.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-fo3dmax7c46ahl4gqrmuy72egz6x2uvr
==> Installing numactl-2.0.14-oewcgl4xgqsczumv6eja3la3rgojaicf [59/90]
==> No binary for numactl-2.0.14-oewcgl4xgqsczumv6eja3la3rgojaicf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-oewcgl4xgqsczumv6eja3la3rgojaicf
  Stage: 0.36s.  Autoreconf: 4.28s.  Configure: 4.76s.  Build: 1.51s.  Install: 0.51s.  Post-install: 0.02s.  Total: 11.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-oewcgl4xgqsczumv6eja3la3rgojaicf
==> Installing arborx-v1.1-vl5norl6p47ww7nvlw5w2no4qpnayn7g [60/90]
==> No binary for arborx-v1.1-vl5norl6p47ww7nvlw5w2no4qpnayn7g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-vl5norl6p47ww7nvlw5w2no4qpnayn7g
  Stage: 0.69s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-vl5norl6p47ww7nvlw5w2no4qpnayn7g
==> Installing metis-5.1.0-mwjzrfrdhxxe5udsogcxl77osvltxsh6 [61/90]
==> No binary for metis-5.1.0-mwjzrfrdhxxe5udsogcxl77osvltxsh6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-mwjzrfrdhxxe5udsogcxl77osvltxsh6
  Stage: 0.65s.  Cmake: 1.16s.  Build: 1.68s.  Install: 0.20s.  Post-install: 0.03s.  Total: 3.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-mwjzrfrdhxxe5udsogcxl77osvltxsh6
==> Installing snappy-1.1.10-c74lgkhnxa5b3lu6pdkixf7ehzk4irvk [62/90]
==> No binary for snappy-1.1.10-c74lgkhnxa5b3lu6pdkixf7ehzk4irvk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-c74lgkhnxa5b3lu6pdkixf7ehzk4irvk
  Stage: 0.53s.  Cmake: 4.04s.  Build: 1.21s.  Install: 0.08s.  Post-install: 0.02s.  Total: 5.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-c74lgkhnxa5b3lu6pdkixf7ehzk4irvk
==> Installing jsoncpp-1.9.5-vlouy4bftxkxh3n4v5zzpnpui3ebrxpx [63/90]
==> No binary for jsoncpp-1.9.5-vlouy4bftxkxh3n4v5zzpnpui3ebrxpx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-vlouy4bftxkxh3n4v5zzpnpui3ebrxpx
  Stage: 1.01s.  Cmake: 1.44s.  Build: 2.37s.  Install: 0.11s.  Post-install: 0.04s.  Total: 5.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-vlouy4bftxkxh3n4v5zzpnpui3ebrxpx
==> Installing libaec-1.0.6-o4qmqpyydl4yx3awmxg7dnsey45xrap4 [64/90]
==> No binary for libaec-1.0.6-o4qmqpyydl4yx3awmxg7dnsey45xrap4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-o4qmqpyydl4yx3awmxg7dnsey45xrap4
  Stage: 1.22s.  Cmake: 0.80s.  Build: 0.79s.  Install: 0.14s.  Post-install: 0.04s.  Total: 3.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-o4qmqpyydl4yx3awmxg7dnsey45xrap4
==> Installing netlib-lapack-3.11.0-n5qfsaeqz3ltjxckq7awqdojkrolcwaq [65/90]
==> No binary for netlib-lapack-3.11.0-n5qfsaeqz3ltjxckq7awqdojkrolcwaq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-n5qfsaeqz3ltjxckq7awqdojkrolcwaq
  Stage: 1.54s.  Cmake: 5.49s.  Build: 34.76s.  Install: 1.03s.  Post-install: 0.06s.  Total: 43.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-n5qfsaeqz3ltjxckq7awqdojkrolcwaq
==> Installing googletest-1.12.1-zy76ehvm33obccicszbofhhglixw62zd [66/90]
==> No binary for googletest-1.12.1-zy76ehvm33obccicszbofhhglixw62zd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-zy76ehvm33obccicszbofhhglixw62zd
  Stage: 1.07s.  Cmake: 1.40s.  Build: 12.32s.  Install: 0.17s.  Post-install: 0.04s.  Total: 15.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-zy76ehvm33obccicszbofhhglixw62zd
==> Installing py-wheel-0.41.2-wtgx2m5k4wvgpuvhhfwjnpxjsj4rrtk7 [67/90]
==> No binary for py-wheel-0.41.2-wtgx2m5k4wvgpuvhhfwjnpxjsj4rrtk7 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-wtgx2m5k4wvgpuvhhfwjnpxjsj4rrtk7
  Stage: 1.34s.  Install: 0.51s.  Post-install: 0.03s.  Total: 1.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-wtgx2m5k4wvgpuvhhfwjnpxjsj4rrtk7
==> Installing py-setuptools-69.2.0-abgso2qjkqkzpq7lrdcfr4ypmdar7lum [68/90]
==> No binary for py-setuptools-69.2.0-abgso2qjkqkzpq7lrdcfr4ypmdar7lum found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-abgso2qjkqkzpq7lrdcfr4ypmdar7lum
  Stage: 1.45s.  Install: 0.81s.  Post-install: 0.11s.  Total: 2.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-abgso2qjkqkzpq7lrdcfr4ypmdar7lum
==> Installing openmpi-5.0.3-pyphohwuzi4g7grbvtaicseiywlt4dyv [69/90]
==> No binary for openmpi-5.0.3-pyphohwuzi4g7grbvtaicseiywlt4dyv found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-pyphohwuzi4g7grbvtaicseiywlt4dyv
  Stage: 5.97s.  Autoreconf: 0.00s.  Configure: 2m 26.98s.  Build: 2m 22.79s.  Install: 25.43s.  Post-install: 0.49s.  Total: 5m 21.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-pyphohwuzi4g7grbvtaicseiywlt4dyv
==> Installing c-blosc-1.21.5-fjitwr4tqmnvmvactnoyjjiw7uomga6k [70/90]
==> No binary for c-blosc-1.21.5-fjitwr4tqmnvmvactnoyjjiw7uomga6k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-fjitwr4tqmnvmvactnoyjjiw7uomga6k
  Stage: 1.28s.  Cmake: 0.57s.  Build: 0.90s.  Install: 0.13s.  Post-install: 0.02s.  Total: 3.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-fjitwr4tqmnvmvactnoyjjiw7uomga6k
==> Installing Tpmumps-3.0.4-mwnhjdixseqsu22kgfi5uas4pho6vbb5 [71/90]
==> No binary for Tpmumps-3.0.4-mwnhjdixseqsu22kgfi5uas4pho6vbb5 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-mwnhjdixseqsu22kgfi5uas4pho6vbb5
  Stage: 1.45s.  Autoreconf: 0.90s.  Configure: 7.28s.  Build: 13.89s.  Install: 0.28s.  Post-install: 0.03s.  Total: 23.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-mwnhjdixseqsu22kgfi5uas4pho6vbb5
==> Installing py-flit-core-3.9.0-3nhl73d2np7ysfajxoay5plhdznxvmvv [72/90]
==> No binary for py-flit-core-3.9.0-3nhl73d2np7ysfajxoay5plhdznxvmvv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-3nhl73d2np7ysfajxoay5plhdznxvmvv
  Stage: 0.38s.  Install: 0.71s.  Post-install: 0.05s.  Total: 1.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-3nhl73d2np7ysfajxoay5plhdznxvmvv
==> Installing meson-1.3.2-vetebitqgefnogav5iegpsj3oh2uql7n [73/90]
==> No binary for meson-1.3.2-vetebitqgefnogav5iegpsj3oh2uql7n found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-vetebitqgefnogav5iegpsj3oh2uql7n
  Stage: 2.19s.  Install: 1.63s.  Post-install: 0.11s.  Total: 4.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-vetebitqgefnogav5iegpsj3oh2uql7n
==> Installing py-cython-3.0.8-f5jnlh7psv7ld4m5slgvl25xhzfyfdjn [74/90]
==> No binary for py-cython-3.0.8-f5jnlh7psv7ld4m5slgvl25xhzfyfdjn found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-f5jnlh7psv7ld4m5slgvl25xhzfyfdjn
  Stage: 1.63s.  Install: 2m 36.22s.  Post-install: 0.14s.  Total: 2m 38.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-f5jnlh7psv7ld4m5slgvl25xhzfyfdjn
==> Installing hdf5-1.12.2-hd73d2urjodf5kteywsmpiwfdqbbwug6 [75/90]
==> No binary for hdf5-1.12.2-hd73d2urjodf5kteywsmpiwfdqbbwug6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-hd73d2urjodf5kteywsmpiwfdqbbwug6
  Stage: 1.94s.  Cmake: 28.76s.  Build: 24.80s.  Install: 0.86s.  Post-install: 0.38s.  Total: 56.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-hd73d2urjodf5kteywsmpiwfdqbbwug6
==> Installing parallel-netcdf-1.12.3-qux2kiovgpybe3xi35qwqfv6ybiy2jjo [76/90]
==> No binary for parallel-netcdf-1.12.3-qux2kiovgpybe3xi35qwqfv6ybiy2jjo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-qux2kiovgpybe3xi35qwqfv6ybiy2jjo
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 30.71s.  Build: 35.09s.  Install: 1.58s.  Post-install: 0.06s.  Total: 1m 8.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qux2kiovgpybe3xi35qwqfv6ybiy2jjo
==> Installing parmetis-4.0.3-v26jd47tcokunt4nxrwdkt2qoc3ndis7 [77/90]
==> No binary for parmetis-4.0.3-v26jd47tcokunt4nxrwdkt2qoc3ndis7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-v26jd47tcokunt4nxrwdkt2qoc3ndis7
  Stage: 0.96s.  Cmake: 0.86s.  Build: 1.45s.  Install: 0.17s.  Post-install: 0.04s.  Total: 3.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-v26jd47tcokunt4nxrwdkt2qoc3ndis7
==> Installing ipopt-3.14.5-ipmpgiiziib567cy6vpkgdwwd2pwlooe [78/90]
==> No binary for ipopt-3.14.5-ipmpgiiziib567cy6vpkgdwwd2pwlooe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-ipmpgiiziib567cy6vpkgdwwd2pwlooe
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 14.21s.  Build: 1m 47.62s.  Install: 1.00s.  Post-install: 0.04s.  Total: 2m 4.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-ipmpgiiziib567cy6vpkgdwwd2pwlooe
==> Installing py-packaging-23.1-3zb2grqncd5c5k4peymawwdym3vkxm6e [79/90]
==> No binary for py-packaging-23.1-3zb2grqncd5c5k4peymawwdym3vkxm6e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-3zb2grqncd5c5k4peymawwdym3vkxm6e
  Stage: 0.42s.  Install: 0.65s.  Post-install: 0.03s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-3zb2grqncd5c5k4peymawwdym3vkxm6e
==> Installing matio-1.5.26-2uxqb72movuy4h2dfjy6uvtl36atnh2l [80/90]
==> No binary for matio-1.5.26-2uxqb72movuy4h2dfjy6uvtl36atnh2l found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-2uxqb72movuy4h2dfjy6uvtl36atnh2l
  Stage: 2.08s.  Autoreconf: 0.00s.  Configure: 10.56s.  Build: 15.38s.  Install: 0.33s.  Post-install: 0.04s.  Total: 28.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-2uxqb72movuy4h2dfjy6uvtl36atnh2l
==> Installing cgns-4.4.0-5qqj2j2abbuvghc4s4jt7sx5qay3coch [81/90]
==> No binary for cgns-4.4.0-5qqj2j2abbuvghc4s4jt7sx5qay3coch found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-5qqj2j2abbuvghc4s4jt7sx5qay3coch
  Stage: 0.81s.  Cmake: 2.56s.  Build: 26.85s.  Install: 0.32s.  Post-install: 0.04s.  Total: 30.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-5qqj2j2abbuvghc4s4jt7sx5qay3coch
==> Installing netcdf-c-4.9.2-frtqbss34sgfdbgcfquwotzwp3so6hqg [82/90]
==> No binary for netcdf-c-4.9.2-frtqbss34sgfdbgcfquwotzwp3so6hqg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-frtqbss34sgfdbgcfquwotzwp3so6hqg
  Stage: 1.75s.  Autoreconf: 0.00s.  Configure: 29.26s.  Build: 15.33s.  Install: 1.96s.  Post-install: 0.05s.  Total: 48.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-frtqbss34sgfdbgcfquwotzwp3so6hqg
==> Installing py-pyproject-metadata-0.7.1-njoejzymzrmfoxn4i4k7h7iptxqmgphm [83/90]
==> No binary for py-pyproject-metadata-0.7.1-njoejzymzrmfoxn4i4k7h7iptxqmgphm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-njoejzymzrmfoxn4i4k7h7iptxqmgphm
  Stage: 0.31s.  Install: 0.82s.  Post-install: 0.03s.  Total: 1.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-njoejzymzrmfoxn4i4k7h7iptxqmgphm
==> Installing trilinos-15.0.0-act6inivmvekindnxude2tj55ljvtvvu [84/90]
==> No binary for trilinos-15.0.0-act6inivmvekindnxude2tj55ljvtvvu found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-act6inivmvekindnxude2tj55ljvtvvu
  Stage: 31.90s.  Cmake: 18.38s.  Build: 12m 59.82s.  Install: 4.88s.  Post-install: 3.33s.  Total: 13m 59.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-act6inivmvekindnxude2tj55ljvtvvu
==> Installing py-meson-python-0.15.0-taddr4uxpgo2n2idoedby6fb6dcucevx [85/90]
==> No binary for py-meson-python-0.15.0-taddr4uxpgo2n2idoedby6fb6dcucevx found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-taddr4uxpgo2n2idoedby6fb6dcucevx
  Stage: 1.38s.  Install: 1.24s.  Post-install: 0.03s.  Total: 2.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-taddr4uxpgo2n2idoedby6fb6dcucevx
==> Installing py-numpy-1.26.4-bubxpm6fb7vbdzjob5stnjbx2ug4a76b [86/90]
==> No binary for py-numpy-1.26.4-bubxpm6fb7vbdzjob5stnjbx2ug4a76b found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-bubxpm6fb7vbdzjob5stnjbx2ug4a76b
  Stage: 2.14s.  Install: 57.55s.  Post-install: 0.29s.  Total: 1m 0.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-bubxpm6fb7vbdzjob5stnjbx2ug4a76b
==> Installing nlopt-2.7.1-jxprhtfmuahuflkbd4l4al6jhd5lpxlw [87/90]
==> No binary for nlopt-2.7.1-jxprhtfmuahuflkbd4l4al6jhd5lpxlw found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-jxprhtfmuahuflkbd4l4al6jhd5lpxlw
  Stage: 2.08s.  Cmake: 4.71s.  Build: 5.42s.  Install: 0.18s.  Post-install: 0.04s.  Total: 12.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-jxprhtfmuahuflkbd4l4al6jhd5lpxlw
==> Installing platoengine-develop-ryf4zgmrk4duw4mozluf3alvnrxm7jpd [88/90]
==> No binary for platoengine-develop-ryf4zgmrk4duw4mozluf3alvnrxm7jpd found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-ryf4zgmrk4duw4mozluf3alvnrxm7jpd/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-ryf4zgmrk4duw4mozluf3alvnrxm7jpd
  Stage: 0.00s.  Cmake: 3.97s.  Build: 2m 12.67s.  Install: 1.17s.  Post-install: 1.07s.  Total: 2m 19.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-ryf4zgmrk4duw4mozluf3alvnrxm7jpd
==> Installing platoanalyze-develop-5zqtmrzhaf7gtjc4yb65oenmpc6kdzik [89/90]
==> No binary for platoanalyze-develop-5zqtmrzhaf7gtjc4yb65oenmpc6kdzik found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-5zqtmrzhaf7gtjc4yb65oenmpc6kdzik/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-5zqtmrzhaf7gtjc4yb65oenmpc6kdzik
  Stage: 0.00s.  Cmake: 3.18s.  Build: 7m 47.34s.  Install: 2.09s.  Post-install: 2.10s.  Total: 7m 54.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-5zqtmrzhaf7gtjc4yb65oenmpc6kdzik
==> Installing morphormtests-main-55x6m7mkb6c6rf4ovbohp2ym4f4viljh [90/90]
==> No binary for morphormtests-main-55x6m7mkb6c6rf4ovbohp2ym4f4viljh found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-55x6m7mkb6c6rf4ovbohp2ym4f4viljh/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-55x6m7mkb6c6rf4ovbohp2ym4f4viljh
  Stage: 0.00s.  Cmake: 1.20s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.06s.  Total: 1.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-55x6m7mkb6c6rf4ovbohp2ym4f4viljh
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.08 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.11 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.86 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.86 sec*proc (1 test)
small    =   1.30 sec*proc (4 tests)

Total Test time (real) =  16.17 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/64 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.06 sec
      Start  2: runPlatoMainUnitTester
 2/64 Test  #2: runPlatoMainUnitTester ................................   Passed   14.76 sec
      Start  3: runPlatoOperationsUnitTester
 3/64 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.08 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/64 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/64 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/64 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.62 sec
      Start  7: Analyze_MassProp3D_MMA
 7/64 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  148.68 sec
      Start  8: Analyze_CompMin2D_OC
 8/64 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    5.09 sec
      Start  9: Analyze_PruneRefine_2D
 9/64 Test  #9: Analyze_PruneRefine_2D ................................   Passed    8.11 sec
      Start 10: Analyze_PruneRefine_3D
10/64 Test #10: Analyze_PruneRefine_3D ................................   Passed   79.37 sec
      Start 11: Analyze_LocalConstraint_3D
11/64 Test #11: Analyze_LocalConstraint_3D ............................   Passed   13.98 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/64 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   40.65 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/64 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.20 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/64 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   52.47 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/64 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  230.63 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/64 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.52 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/64 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  524.98 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/64 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  133.07 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/64 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  133.67 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/64 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   19.21 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/64 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  292.68 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/64 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  184.61 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/64 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   37.11 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/64 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  898.65 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/64 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  546.94 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/64 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    7.22 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/64 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   82.99 sec
      Start 28: Analyze_MultiScenario
28/64 Test #28: Analyze_MultiScenario .................................   Passed  168.83 sec
      Start 29: Analyze_ParallelESP_MMA
29/64 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    0.42 sec
      Start 30: Elastic_Tet4_timing
30/64 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/64 Test #31: Elastic_Tet4_regression ...............................   Passed    8.30 sec
      Start 32: Elastic_Tri3_timing
32/64 Test #32: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 33: Elastic_Tri3_regression
33/64 Test #33: Elastic_Tri3_regression ...............................   Passed    0.21 sec
      Start 34: runBLASUnitTests
34/64 Test #34: runBLASUnitTests ......................................   Passed    0.20 sec
      Start 35: runPlatoMathHelpersUnitTests
35/64 Test #35: runPlatoMathHelpersUnitTests ..........................   Passed    0.21 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/64 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.15 sec
      Start 37: runElementUnitTests
37/64 Test #37: runElementUnitTests ...................................   Passed    0.17 sec
      Start 38: runLinearMaterialModelUnitTests
38/64 Test #38: runLinearMaterialModelUnitTests .......................   Passed    0.16 sec
      Start 39: runMaterialBasisUnitTests
39/64 Test #39: runMaterialBasisUnitTests .............................   Passed    0.08 sec
      Start 40: runMeshMapUnitTests
40/64 Test #40: runMeshMapUnitTests ...................................   Passed    8.86 sec
      Start 41: runPlatoMaterialModelUnitTests
41/64 Test #41: runPlatoMaterialModelUnitTests ........................   Passed    0.16 sec
      Start 42: runPlatoMathTypesUnitTests
42/64 Test #42: runPlatoMathTypesUnitTests ............................   Passed    0.08 sec
      Start 43: runPlatoSpatialModelUnitTests
43/64 Test #43: runPlatoSpatialModelUnitTests .........................   Passed    0.21 sec
      Start 44: runReadDataUnitTests
44/64 Test #44: runReadDataUnitTests ..................................   Passed    0.20 sec
      Start 45: runTensorNormUnitTests
45/64 Test #45: runTensorNormUnitTests ................................   Passed    0.09 sec
      Start 46: runAugLagStressCriterionUnitTests
46/64 Test #46: runAugLagStressCriterionUnitTests .....................   Passed    0.29 sec
      Start 47: runAugLagStressUnitTests
47/64 Test #47: runAugLagStressUnitTests ..............................   Passed    0.24 sec
      Start 48: runCriterionStateResponseUnitTests
48/64 Test #48: runCriterionStateResponseUnitTests ....................   Passed    0.20 sec
      Start 49: runEllipticNitscheUnitTests
49/64 Test #49: runEllipticNitscheUnitTests ...........................   Passed    0.21 sec
      Start 50: runElastic_Tet10UnitTests
50/64 Test #50: runElastic_Tet10UnitTests .............................   Passed    0.22 sec
      Start 51: runElastostaticTotalLagrangianUnitTests
51/64 Test #51: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.19 sec
      Start 52: runElastostaticUnitTests
52/64 Test #52: runElastostaticUnitTests ..............................   Passed    0.22 sec
      Start 53: runElectroelasticUnitTests
53/64 Test #53: runElectroelasticUnitTests ............................   Passed    0.17 sec
      Start 54: runElectrostaticsUnitTests
54/64 Test #54: runElectrostaticsUnitTests ............................   Passed    0.19 sec
      Start 55: runElectroThermalUnitTests
55/64 Test #55: runElectroThermalUnitTests ............................   Passed    0.19 sec
      Start 56: runMultipointConstraintUnitTests
56/64 Test #56: runMultipointConstraintUnitTests ......................   Passed    0.18 sec
      Start 57: runSolutionFunctionUnitTests
57/64 Test #57: runSolutionFunctionUnitTests ..........................   Passed    0.17 sec
      Start 58: runSolverInterfaceUnitTests
58/64 Test #58: runSolverInterfaceUnitTests ...........................   Passed    0.24 sec
      Start 59: runThermoelasticUnitTests
59/64 Test #59: runThermoelasticUnitTests .............................   Passed    0.19 sec
      Start 60: runThermoelastostaticTotalLagrangianUnitTests
60/64 Test #60: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.19 sec
      Start 61: runThermostaticUnitTests
61/64 Test #61: runThermostaticUnitTests ..............................   Passed    0.19 sec
      Start 62: runVolumeAverageCriterionUnitTests
62/64 Test #62: runVolumeAverageCriterionUnitTests ....................   Passed    0.22 sec
      Start 63: runTachoSolverUnitTests
63/64 Test #63: runTachoSolverUnitTests ...............................   Passed    0.16 sec
      Start 64: runHelmholtzFilterUnitTests
64/64 Test #64: runHelmholtzFilterUnitTests ...........................   Passed    0.21 sec

98% tests passed, 1 tests failed out of 64

Label Time Summary:
large     = 1124.38 sec*proc (3 tests)
medium    = 916.85 sec*proc (10 tests)
small     =  21.93 sec*proc (3 tests)

Total Test time (real) = 3670.70 sec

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
 -   n3qeusg  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  c3mfx5r      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
[+]  we65oad          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  px3hwrh              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6mncazu              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  x2zqsg4                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ruermg3          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  ll5ho36          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cgxgdjo      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  4eipqt4          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xabzzed              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  zmlnzqh              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  fo3dmax      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  6vfqt5s          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  ivgskdr              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  nhtua3w                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  kki3ovl              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  klspx47                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mr7xcc4                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jjiqjlm              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gct52ii              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  stdawpe                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  zgziepa                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  aaj4vq2              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5hkax7w              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  5skfb73              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  ocktqbp              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  si7yqor              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  kclis5k      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  7mqiz5u      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  dwvnsxk      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   nrx6ozb      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   bqnar2o          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  casm2i2              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pn4mqf7                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  em23ll6                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  molnll5              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   yv5f3wb              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  ibehxeg                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4vnaucm                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wpnnmjf              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4zo2o6j              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  w3wr6bs                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  oewcgl4              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  o6zzv45              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mcnc6ad                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4yeeikh                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  iemqu35                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  nuv6eah              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  xilvwxq                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   3vlsfd2              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  sjvxlcz          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mbskloa      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2hu4m6t      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   effxnzr          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vl5norl          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  n5qfsae          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ex4hffg          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   atdit7c              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   r4pbvlg              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ykt2t2t              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mwjzrfr              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   dt3my7a              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  fjitwr4                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  aujy27s                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  c74lgkh                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  o4qmqpy                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  u42qq34                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  mzjl2in              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   yse53fn              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ceugepz              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  srs4pxk              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   etcmf2d      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  etaftbg          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  zy76ehv          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ipmpgii          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mwnhjdi              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vlouy4b          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  jxprhtf          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ykr57ms              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4sqhawj                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bubxpm6          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  f5jnlh7              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  abgso2q                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  taddr4u              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  vetebit                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  c56hpls                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ncsl7ce                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  njoejzy                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  3zb2grq                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  3nhl73d                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  xil2k4d              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  wtgx2m5              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-7mqiz5uhrisyhi2uqq47kxhk533pxs36)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-kclis5krqgcwxd7ukglwez5n6pemr3t6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ruermg3rbpsgwjkzudokvjue4dugp2vt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-ll5ho36l3zk57ytbvya2xrpyh4ocs6vx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-mbskloazarflvndqd34a7mnl36vew6cg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-4sqhawjadqfc7dbq5ndyzte4roii5hkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-px3hwrhqcv2r4oejsf6slp66jsqpteay
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-mwjzrfrdhxxe5udsogcxl77osvltxsh6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-ivgskdrksc2slcv7xbrotkwoyej3kaju
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-vl5norl6p47ww7nvlw5w2no4qpnayn7g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-xabzzede2dfavyhogxrjbryplgqm4cu7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-ibehxegnbcrpmbzuj5vgxp45uuuxl4ga
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-xilvwxqtj5r35rs2j5eurhowwaob2zeo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-mr7xcc4ss7y6csy3pozjan4oii3axmbk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-si7yqoreykbv2tsqv3mi6n3zkt5pzfg2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-u42qq34z2ndtbheo3yr2eo7ywxtipyf7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-o4qmqpyydl4yx3awmxg7dnsey45xrap4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-dwvnsxkliiagtuknn3ivvhw3hprkmyuz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-etaftbgr4d5zbpigctenwllw66ufqtz5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-6mncazuigs6n4ls7q6vrzodvljs7gac3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-aaj4vq2feaofo7wnhzmh2txxf5wubrs6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-ykr57ms6ohcnujs44nphw22ayzsahfkf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-n5qfsaeqz3ltjxckq7awqdojkrolcwaq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-oewcgl4xgqsczumv6eja3la3rgojaicf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-zgziepalygt56m3xlpi6bezvy4aot664
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-c74lgkhnxa5b3lu6pdkixf7ehzk4irvk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-zmlnzqhg5rxg4qlgwmmptoeuxk6gaoo2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-em23ll6wo4bz43bnypnhk27ivpfrdi3n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-w3wr6bsk5pexa6v5hibdfsk6qfbv2boq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-srs4pxkaofsd53np6l47f4wtlc6hj6sr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-sjvxlczb4atnrogag35njycanbn3p4gx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-5skfb73etcy5ipkkjkdt743ibxowzrnd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-klspx47hccjbfhjicuox7ckeyjqeydn4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-5hkax7wbizpkgbl7hbshcbh473azipkw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-vlouy4bftxkxh3n4v5zzpnpui3ebrxpx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-zy76ehvm33obccicszbofhhglixw62zd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-aujy27sj2uuayhu7yc3db7g4fsbj7qsp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-mzjl2in7xxsnx6xwboaaiftyg2prlfmo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-wpnnmjflipnbtr5uehqrrj7k2fvil5pe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-stdawpe2k4myg4nwsg4urqzd4g25brpk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-pn4mqf7cwdhgjugatqcwjdywo7hpc22b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-iemqu35lrkrik7evjrbbugnsdywmhd5t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-we65oadwrmbhz4gt2xzitwwtmjzsrgwq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-4eipqt4y532upes4escttouk45tyjzsr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-jjiqjlmog7mt4ayp6m7xwpfs2vtnwpk2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ocktqbpfamtf4qsvtd3a34joci4vf66d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-kki3ovlsfradhdht464jejxdssxi54mp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-fjitwr4tqmnvmvactnoyjjiw7uomga6k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-mwnhjdixseqsu22kgfi5uas4pho6vbb5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-4zo2o6j2zci4grseczqzefnw6b5gyh4j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-c3mfx5rb73r2ejf4ufg2afjqbuafpaqd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-gct52iitg4jqtj6asweudjixqlv5yeyx
==> Installing cuda-11.8.0-cgxgdjojw26q225agntdyopbfmyguzma [53/78]
==> No binary for cuda-11.8.0-cgxgdjojw26q225agntdyopbfmyguzma found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-cgxgdjojw26q225agntdyopbfmyguzma
  Stage: 1m 0.13s.  Install: 1m 42.74s.  Post-install: 7.63s.  Total: 2m 50.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-cgxgdjojw26q225agntdyopbfmyguzma
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-nuv6eahekaxm5yk36kvskylsrw2fatfz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-ipmpgiiziib567cy6vpkgdwwd2pwlooe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-6vfqt5srcs4fkr7c3sxrrv4w4mxzt6si
==> Installing hwloc-2.9.1-yv5f3wbfha2tfl2dzobxyp2dex7dyyy4 [57/78]
==> No binary for hwloc-2.9.1-yv5f3wbfha2tfl2dzobxyp2dex7dyyy4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-yv5f3wbfha2tfl2dzobxyp2dex7dyyy4
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 24.51s.  Build: 6.15s.  Install: 1.41s.  Post-install: 0.12s.  Total: 32.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-yv5f3wbfha2tfl2dzobxyp2dex7dyyy4
==> Installing kokkos-nvcc-wrapper-4.1.00-r4pbvlgr2vuum46uqnnukp4eseph45t7 [58/78]
==> No binary for kokkos-nvcc-wrapper-4.1.00-r4pbvlgr2vuum46uqnnukp4eseph45t7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-r4pbvlgr2vuum46uqnnukp4eseph45t7
  Stage: 0.94s.  Install: 0.00s.  Post-install: 0.02s.  Total: 1.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-r4pbvlgr2vuum46uqnnukp4eseph45t7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-molnll5nkijbmiewqz265vnx6ve4lbv7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-mcnc6adnv3ifkekqxuwi3d2qwh2e7pm7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-casm2i2jn64untl55k7gl6ajjoy3dw6q
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-fo3dmax7c46ahl4gqrmuy72egz6x2uvr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-bubxpm6fb7vbdzjob5stnjbx2ug4a76b
==> Installing pmix-5.0.1-3vlsfd2n734qetieqiuf2aqj6johum3y [64/78]
==> No binary for pmix-5.0.1-3vlsfd2n734qetieqiuf2aqj6johum3y found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-3vlsfd2n734qetieqiuf2aqj6johum3y
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 38.03s.  Build: 1m 5.19s.  Install: 6.62s.  Post-install: 0.11s.  Total: 1m 50.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-3vlsfd2n734qetieqiuf2aqj6johum3y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-o6zzv45tkvl4hivias46utnneh6ymz5z
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-jxprhtfmuahuflkbd4l4al6jhd5lpxlw
==> Installing openmpi-5.0.3-bqnar2o7eyt4oyonthxkbf7qq5jnz3si [67/78]
==> No binary for openmpi-5.0.3-bqnar2o7eyt4oyonthxkbf7qq5jnz3si found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-bqnar2o7eyt4oyonthxkbf7qq5jnz3si
  Stage: 4.26s.  Autoreconf: 0.00s.  Configure: 2m 28.80s.  Build: 2m 23.21s.  Install: 25.53s.  Post-install: 0.51s.  Total: 5m 22.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-bqnar2o7eyt4oyonthxkbf7qq5jnz3si
==> Installing amgx-2.3.0-effxnzrooepnkmjtzafyhzftn2f7g42s [68/78]
==> No binary for amgx-2.3.0-effxnzrooepnkmjtzafyhzftn2f7g42s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-effxnzrooepnkmjtzafyhzftn2f7g42s
  Stage: 1.20s.  Cmake: 4.64s.  Build: 5m 20.97s.  Install: 3.86s.  Post-install: 4.56s.  Total: 5m 35.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-effxnzrooepnkmjtzafyhzftn2f7g42s
==> Installing parallel-netcdf-1.12.3-yse53fnaetlqn74pkbp34atl3gfadxan [69/78]
==> No binary for parallel-netcdf-1.12.3-yse53fnaetlqn74pkbp34atl3gfadxan found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-yse53fnaetlqn74pkbp34atl3gfadxan
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 31.21s.  Build: 35.51s.  Install: 1.57s.  Post-install: 0.07s.  Total: 1m 8.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-yse53fnaetlqn74pkbp34atl3gfadxan
==> Installing hdf5-1.12.2-nrx6ozbsn2hjpjeqb6de3uvdg4pzv3px [70/78]
==> No binary for hdf5-1.12.2-nrx6ozbsn2hjpjeqb6de3uvdg4pzv3px found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-nrx6ozbsn2hjpjeqb6de3uvdg4pzv3px
  Stage: 0.31s.  Cmake: 29.21s.  Build: 24.93s.  Install: 0.86s.  Post-install: 0.40s.  Total: 55.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-nrx6ozbsn2hjpjeqb6de3uvdg4pzv3px
==> Installing parmetis-4.0.3-ceugepzxpduci3cyov2oig23a4vott36 [71/78]
==> No binary for parmetis-4.0.3-ceugepzxpduci3cyov2oig23a4vott36 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-ceugepzxpduci3cyov2oig23a4vott36
  Stage: 0.12s.  Cmake: 0.84s.  Build: 1.53s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-ceugepzxpduci3cyov2oig23a4vott36
==> Installing matio-1.5.26-ykt2t2truwwsqupkryoq5wvvriliwc7m [72/78]
==> No binary for matio-1.5.26-ykt2t2truwwsqupkryoq5wvvriliwc7m found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-ykt2t2truwwsqupkryoq5wvvriliwc7m
  Stage: 0.22s.  Autoreconf: 0.00s.  Configure: 10.60s.  Build: 15.62s.  Install: 0.36s.  Post-install: 0.05s.  Total: 27.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-ykt2t2truwwsqupkryoq5wvvriliwc7m
==> Installing netcdf-c-4.9.2-dt3my7avgzndk7fvqbj5wfhikzbyxtr3 [73/78]
==> No binary for netcdf-c-4.9.2-dt3my7avgzndk7fvqbj5wfhikzbyxtr3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-dt3my7avgzndk7fvqbj5wfhikzbyxtr3
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 29.70s.  Build: 15.27s.  Install: 1.99s.  Post-install: 0.06s.  Total: 47.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dt3my7avgzndk7fvqbj5wfhikzbyxtr3
==> Installing cgns-4.4.0-atdit7cwjabjxzrdu2vqji5b2n5ajuft [74/78]
==> No binary for cgns-4.4.0-atdit7cwjabjxzrdu2vqji5b2n5ajuft found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-atdit7cwjabjxzrdu2vqji5b2n5ajuft
  Stage: 0.08s.  Cmake: 2.47s.  Build: 27.17s.  Install: 0.32s.  Post-install: 0.06s.  Total: 30.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-atdit7cwjabjxzrdu2vqji5b2n5ajuft
==> Installing trilinos-15.0.0-ex4hffgnzqlzqrhwlrmo4tbjgiwxqbyj [75/78]
==> No binary for trilinos-15.0.0-ex4hffgnzqlzqrhwlrmo4tbjgiwxqbyj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-ex4hffgnzqlzqrhwlrmo4tbjgiwxqbyj
  Stage: 2.69s.  Cmake: 44.75s.  Build: 33m 16.20s.  Install: 6.47s.  Post-install: 4.49s.  Total: 34m 15.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ex4hffgnzqlzqrhwlrmo4tbjgiwxqbyj
==> Installing platoengine-develop-etcmf2dqichzbxcc36r3w7tmjblyzyeo [76/78]
==> No binary for platoengine-develop-etcmf2dqichzbxcc36r3w7tmjblyzyeo found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-etcmf2dqichzbxcc36r3w7tmjblyzyeo/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-etcmf2dqichzbxcc36r3w7tmjblyzyeo
  Stage: 0.00s.  Cmake: 10.55s.  Build: 4m 52.35s.  Install: 1.27s.  Post-install: 1.15s.  Total: 5m 5.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-etcmf2dqichzbxcc36r3w7tmjblyzyeo
==> Installing platoanalyze-develop-2hu4m6takvztgflbev2mzhq6atd42an2 [77/78]
==> No binary for platoanalyze-develop-2hu4m6takvztgflbev2mzhq6atd42an2 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-2hu4m6takvztgflbev2mzhq6atd42an2/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-2hu4m6takvztgflbev2mzhq6atd42an2
  Stage: 0.00s.  Cmake: 3.89s.  Build: 20m 47.89s.  Install: 2.93s.  Post-install: 3.12s.  Total: 20m 58.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-2hu4m6takvztgflbev2mzhq6atd42an2
==> Installing morphormtests-main-n3qeusghfvypnbtz7chbeyltz2gwdl54 [78/78]
==> No binary for morphormtests-main-n3qeusghfvypnbtz7chbeyltz2gwdl54 found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-n3qeusghfvypnbtz7chbeyltz2gwdl54/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-n3qeusghfvypnbtz7chbeyltz2gwdl54
  Stage: 0.00s.  Cmake: 4.10s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-n3qeusghfvypnbtz7chbeyltz2gwdl54
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.20 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.09 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.27 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   15.05 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  15.05 sec*proc (1 test)
small    =   1.59 sec*proc (4 tests)

Total Test time (real) =  16.65 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/64 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.15 sec
      Start  2: runPlatoMainUnitTester
 2/64 Test  #2: runPlatoMainUnitTester ................................   Passed   15.21 sec
      Start  3: runPlatoOperationsUnitTester
 3/64 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.25 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/64 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/64 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.19 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/64 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    4.65 sec
      Start  7: Analyze_MassProp3D_MMA
 7/64 Test  #7: Analyze_MassProp3D_MMA ................................   Passed   53.67 sec
      Start  8: Analyze_CompMin2D_OC
 8/64 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.41 sec
      Start  9: Analyze_PruneRefine_2D
 9/64 Test  #9: Analyze_PruneRefine_2D ................................   Passed    6.55 sec
      Start 10: Analyze_PruneRefine_3D
10/64 Test #10: Analyze_PruneRefine_3D ................................   Passed   30.14 sec
      Start 11: Analyze_LocalConstraint_3D
11/64 Test #11: Analyze_LocalConstraint_3D ............................   Passed    8.97 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/64 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   25.55 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/64 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    4.36 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/64 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   18.31 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/64 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed   68.62 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/64 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    4.50 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/64 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  340.57 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/64 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   52.34 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/64 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   52.64 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/64 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed    8.66 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/64 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed   97.83 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/64 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed   50.00 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/64 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   21.27 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/64 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  347.22 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/64 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  210.55 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/64 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    4.71 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/64 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   28.29 sec
      Start 28: Analyze_MultiScenario
28/64 Test #28: Analyze_MultiScenario .................................   Passed   61.47 sec
      Start 29: Analyze_ParallelESP_MMA
29/64 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    1.46 sec
      Start 30: Elastic_Tet4_timing
30/64 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/64 Test #31: Elastic_Tet4_regression ...............................   Passed    5.02 sec
      Start 32: Elastic_Tri3_timing
32/64 Test #32: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 33: Elastic_Tri3_regression
33/64 Test #33: Elastic_Tri3_regression ...............................   Passed    1.86 sec
      Start 34: runBLASUnitTests
34/64 Test #34: runBLASUnitTests ......................................   Passed    1.85 sec
      Start 35: runPlatoMathHelpersUnitTests
35/64 Test #35: runPlatoMathHelpersUnitTests ..........................   Passed    1.19 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/64 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    1.06 sec
      Start 37: runElementUnitTests
37/64 Test #37: runElementUnitTests ...................................   Passed    1.11 sec
      Start 38: runLinearMaterialModelUnitTests
38/64 Test #38: runLinearMaterialModelUnitTests .......................   Passed    1.14 sec
      Start 39: runMaterialBasisUnitTests
39/64 Test #39: runMaterialBasisUnitTests .............................   Passed    0.22 sec
      Start 40: runMeshMapUnitTests
40/64 Test #40: runMeshMapUnitTests ...................................   Passed    9.68 sec
      Start 41: runPlatoMaterialModelUnitTests
41/64 Test #41: runPlatoMaterialModelUnitTests ........................   Passed    1.08 sec
      Start 42: runPlatoMathTypesUnitTests
42/64 Test #42: runPlatoMathTypesUnitTests ............................   Passed    0.19 sec
      Start 43: runPlatoSpatialModelUnitTests
43/64 Test #43: runPlatoSpatialModelUnitTests .........................   Passed    1.12 sec
      Start 44: runReadDataUnitTests
44/64 Test #44: runReadDataUnitTests ..................................   Passed    1.08 sec
      Start 45: runTensorNormUnitTests
45/64 Test #45: runTensorNormUnitTests ................................   Passed    0.19 sec
      Start 46: runAugLagStressCriterionUnitTests
46/64 Test #46: runAugLagStressCriterionUnitTests .....................   Passed    1.95 sec
      Start 47: runAugLagStressUnitTests
47/64 Test #47: runAugLagStressUnitTests ..............................   Passed    2.03 sec
      Start 48: runCriterionStateResponseUnitTests
48/64 Test #48: runCriterionStateResponseUnitTests ....................   Passed    1.94 sec
      Start 49: runEllipticNitscheUnitTests
49/64 Test #49: runEllipticNitscheUnitTests ...........................   Passed    1.18 sec
      Start 50: runElastic_Tet10UnitTests
50/64 Test #50: runElastic_Tet10UnitTests .............................   Passed    1.86 sec
      Start 51: runElastostaticTotalLagrangianUnitTests
51/64 Test #51: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.18 sec
      Start 52: runElastostaticUnitTests
52/64 Test #52: runElastostaticUnitTests ..............................   Passed    1.17 sec
      Start 53: runElectroelasticUnitTests
53/64 Test #53: runElectroelasticUnitTests ............................   Passed    1.12 sec
      Start 54: runElectrostaticsUnitTests
54/64 Test #54: runElectrostaticsUnitTests ............................   Passed    1.18 sec
      Start 55: runElectroThermalUnitTests
55/64 Test #55: runElectroThermalUnitTests ............................   Passed    1.13 sec
      Start 56: runMultipointConstraintUnitTests
56/64 Test #56: runMultipointConstraintUnitTests ......................   Passed    1.87 sec
      Start 57: runSolutionFunctionUnitTests
57/64 Test #57: runSolutionFunctionUnitTests ..........................   Passed    1.17 sec
      Start 58: runSolverInterfaceUnitTests
58/64 Test #58: runSolverInterfaceUnitTests ...........................   Passed    2.42 sec
      Start 59: runThermoelasticUnitTests
59/64 Test #59: runThermoelasticUnitTests .............................   Passed    1.82 sec
      Start 60: runThermoelastostaticTotalLagrangianUnitTests
60/64 Test #60: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.18 sec
      Start 61: runThermostaticUnitTests
61/64 Test #61: runThermostaticUnitTests ..............................   Passed    1.14 sec
      Start 62: runVolumeAverageCriterionUnitTests
62/64 Test #62: runVolumeAverageCriterionUnitTests ....................   Passed    2.37 sec
      Start 63: runTachoSolverUnitTests
63/64 Test #63: runTachoSolverUnitTests ...............................   Passed    1.11 sec
      Start 64: runHelmholtzFilterUnitTests
64/64 Test #64: runHelmholtzFilterUnitTests ...........................   Passed    1.84 sec

98% tests passed, 1 tests failed out of 64

Label Time Summary:
large     = 569.44 sec*proc (3 tests)
medium    = 343.48 sec*proc (10 tests)
small     =  13.57 sec*proc (3 tests)

Total Test time (real) = 1580.05 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
