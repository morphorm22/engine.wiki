Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  50% (125/249)Updating files:  51% (127/249)Updating files:  52% (130/249)Updating files:  53% (132/249)Updating files:  54% (135/249)Updating files:  55% (137/249)Updating files:  56% (140/249)Updating files:  57% (142/249)Updating files:  58% (145/249)Updating files:  59% (147/249)Updating files:  60% (150/249)Updating files:  61% (152/249)Updating files:  62% (155/249)Updating files:  63% (157/249)Updating files:  64% (160/249)Updating files:  65% (162/249)Updating files:  66% (165/249)Updating files:  67% (167/249)Updating files:  68% (170/249)Updating files:  69% (172/249)Updating files:  70% (175/249)Updating files:  71% (177/249)Updating files:  72% (180/249)Updating files:  73% (182/249)Updating files:  74% (185/249)Updating files:  75% (187/249)Updating files:  76% (190/249)Updating files:  77% (192/249)Updating files:  78% (195/249)Updating files:  79% (197/249)Updating files:  80% (200/249)Updating files:  81% (202/249)Updating files:  82% (205/249)Updating files:  83% (207/249)Updating files:  84% (210/249)Updating files:  85% (212/249)Updating files:  86% (215/249)Updating files:  87% (217/249)Updating files:  88% (220/249)Updating files:  89% (222/249)Updating files:  90% (225/249)Updating files:  91% (227/249)Updating files:  92% (230/249)Updating files:  93% (232/249)Updating files:  94% (235/249)Updating files:  95% (237/249)Updating files:  96% (240/249)Updating files:  97% (242/249)Updating files:  98% (245/249)Updating files:  99% (247/249)Updating files: 100% (249/249)Updating files: 100% (249/249), done.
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
 -   ik43ha2  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   kj5ifwh      ^cmake@3.30.2%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo patches=dbc3892 arch=linux-ubuntu22.04-cascadelake
 -   t3zmu4i          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   iro7sri              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   altgwtk                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   g3ygfny              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mlkrwif              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   a3ruivt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   7ioyfbf          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   b6atsqk          ^zlib-ng@2.2.1%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xc5lmpe      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   jsiirgo          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   53j4inr              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   bos5kiw              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t332xsx                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6q7yeps                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5xgxufb              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   upwdpna              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   25e26fp                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   6cjgxot                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l2vkrib                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   jklt23l                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   wthyrag              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7osiwev              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   uzerul4              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   ekrmpkc              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q65chmw              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aewbylb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   plre6gc      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iplukj3      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   coigoyc      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   dyk5jih          ^openmpi@5.0.5%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   lytcmtu              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vaxolz7                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   vlgrtsz                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jvvofd4              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ddjcdme              ^hwloc@2.9.3%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   kt4ihtk                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u53frdk                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4gjpcya              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fpfmuzm              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3ldq2hm                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   2jjxcry              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   e4adkye              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2flw53g                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   77uvohg                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lzrsdqe                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   n4f7pof              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7j7o45e          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   twjwwhi      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   j2boe2u      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   2nkilqj          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   5pazk7x          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ci22ysd          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   zhmvrzx              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   q5c4whm              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e7v623t              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   pmusn3o              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   zmgbabk                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   mxknhtk                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   3eou6ps                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   vdjbx5u                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   rfke57l                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   whrizt7              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   yuhjqry              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   it6fcjk              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   cji6ks2              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   icrvkq7      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   bo2h3ps          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   dqbezpq          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   yno5ijh          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   622sp6x              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ybfphjp          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   r5q2r7e          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ppkcvf6              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tc3nfxz              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   h7at5qx                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   au4cdh4          ^py-numpy@2.0.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   ichnbbw              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   agh3hcl                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   yugbh3t              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   pidkdfd                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   l4xcd3e                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   r3tye5e                          ^re2c@3.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uze4tfl                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   jatyblu                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ttuvmfg                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   as73kws              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   docty5k              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc [2/91]
==> No binary for gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
  Stage: 0.00s.  Install: 0.10s.  Post-install: 0.04s.  Total: 0.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
==> Installing boost-1.85.0-bo2h3ps76hguhl6wygrcjbri6yw6nsug [3/91]
==> No binary for boost-1.85.0-bo2h3ps76hguhl6wygrcjbri6yw6nsug found: installing from source
==> Fetching https://archives.boost.io/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-bo2h3ps76hguhl6wygrcjbri6yw6nsug
  Stage: 55.65s.  Install: 1m 3.63s.  Post-install: 2.61s.  Total: 2m 1.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-bo2h3ps76hguhl6wygrcjbri6yw6nsug
==> Installing gmake-4.4.1-iplukj3dq53z2gz7fyujaw6c4nvaepit [4/91]
==> No binary for gmake-4.4.1-iplukj3dq53z2gz7fyujaw6c4nvaepit found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-iplukj3dq53z2gz7fyujaw6c4nvaepit
  Stage: 0.22s.  Install: 17.99s.  Post-install: 0.01s.  Total: 18.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-iplukj3dq53z2gz7fyujaw6c4nvaepit
==> Installing ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 [5/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
  Stage: 0.11s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
==> Installing libsigsegv-2.14-vlgrtszjldyi3y47shvoebz7tj4mhwfj [6/91]
==> No binary for libsigsegv-2.14-vlgrtszjldyi3y47shvoebz7tj4mhwfj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-vlgrtszjldyi3y47shvoebz7tj4mhwfj
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 7.77s.  Build: 0.84s.  Install: 0.21s.  Post-install: 0.01s.  Total: 9.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-vlgrtszjldyi3y47shvoebz7tj4mhwfj
==> Installing pkgconf-2.2.0-7j7o45etygmlmywzz7ujimxys55gefxa [7/91]
==> No binary for pkgconf-2.2.0-7j7o45etygmlmywzz7ujimxys55gefxa found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-7j7o45etygmlmywzz7ujimxys55gefxa
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 5.23s.  Build: 1.30s.  Install: 0.43s.  Post-install: 0.02s.  Total: 7.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7j7o45etygmlmywzz7ujimxys55gefxa
==> Installing lz4-1.9.4-mxknhtkim4ailfplar46jp7r2dx5jfx5 [8/91]
==> No binary for lz4-1.9.4-mxknhtkim4ailfplar46jp7r2dx5jfx5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-mxknhtkim4ailfplar46jp7r2dx5jfx5
  Stage: 0.26s.  Edit: 0.00s.  Build: 1.43s.  Install: 0.14s.  Post-install: 0.02s.  Total: 1.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-mxknhtkim4ailfplar46jp7r2dx5jfx5
==> Installing util-macros-1.20.1-u53frdkmcb7kxznx4wqjk4anu373syqm [9/91]
==> No binary for util-macros-1.20.1-u53frdkmcb7kxznx4wqjk4anu373syqm found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-u53frdkmcb7kxznx4wqjk4anu373syqm
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 2.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-u53frdkmcb7kxznx4wqjk4anu373syqm
==> Installing zstd-1.5.6-rfke57lxft5oyzhtzrjbcvyxkcdf7fyo [10/91]
==> No binary for zstd-1.5.6-rfke57lxft5oyzhtzrjbcvyxkcdf7fyo found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-rfke57lxft5oyzhtzrjbcvyxkcdf7fyo
  Stage: 1.22s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.04s.  Post-install: 0.02s.  Total: 14.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-rfke57lxft5oyzhtzrjbcvyxkcdf7fyo
==> Installing zlib-ng-2.2.1-b6atsqkolbzmrvmc3nzl4eefj7swan3h [11/91]
==> No binary for zlib-ng-2.2.1-b6atsqkolbzmrvmc3nzl4eefj7swan3h found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.2.1.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.1-b6atsqkolbzmrvmc3nzl4eefj7swan3h
  Stage: 1.20s.  Autoreconf: 0.00s.  Configure: 4.74s.  Build: 1.01s.  Install: 0.13s.  Post-install: 0.01s.  Total: 7.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.1-b6atsqkolbzmrvmc3nzl4eefj7swan3h
==> Installing findutils-4.9.0-3ldq2hmrcfwjccicapo4o4kpqal7tt7w [12/91]
==> No binary for findutils-4.9.0-3ldq2hmrcfwjccicapo4o4kpqal7tt7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-3ldq2hmrcfwjccicapo4o4kpqal7tt7w
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 1m 1.07s.  Build: 3.47s.  Install: 1.68s.  Post-install: 0.04s.  Total: 1m 6.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-3ldq2hmrcfwjccicapo4o4kpqal7tt7w
==> Installing numdiff-5.9.0-twjwwhilx2ydkkflpkw77fc7yhstcdne [13/91]
==> No binary for numdiff-5.9.0-twjwwhilx2ydkkflpkw77fc7yhstcdne found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-twjwwhilx2ydkkflpkw77fc7yhstcdne
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 8.25s.  Build: 0.18s.  Install: 1.15s.  Post-install: 0.02s.  Total: 10.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-twjwwhilx2ydkkflpkw77fc7yhstcdne
==> Installing libffi-3.4.6-wthyragw4k3xyoahgpecpwbngbqxs3gq [14/91]
==> No binary for libffi-3.4.6-wthyragw4k3xyoahgpecpwbngbqxs3gq found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-wthyragw4k3xyoahgpecpwbngbqxs3gq
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 8.76s.  Build: 1.25s.  Install: 0.47s.  Post-install: 0.01s.  Total: 11.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-wthyragw4k3xyoahgpecpwbngbqxs3gq
==> Installing libiconv-1.17-25e26fpshqknll2ifhmpq76w2utroi4k [15/91]
==> No binary for libiconv-1.17-25e26fpshqknll2ifhmpq76w2utroi4k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-25e26fpshqknll2ifhmpq76w2utroi4k
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 22.39s.  Build: 7.89s.  Install: 1.32s.  Post-install: 0.04s.  Total: 32.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-25e26fpshqknll2ifhmpq76w2utroi4k
==> Installing zlib-1.3.1-cji6ks2dc6n77bsv6prdgr4r3cnzv7as [16/91]
==> No binary for zlib-1.3.1-cji6ks2dc6n77bsv6prdgr4r3cnzv7as found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-cji6ks2dc6n77bsv6prdgr4r3cnzv7as
  Stage: 0.64s.  Edit: 0.75s.  Build: 0.54s.  Install: 0.17s.  Post-install: 0.01s.  Total: 2.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-cji6ks2dc6n77bsv6prdgr4r3cnzv7as
==> Installing pcre2-10.43-h7at5qxbtf5vrpfj3povhe2w4ugczxwj [17/91]
==> No binary for pcre2-10.43-h7at5qxbtf5vrpfj3povhe2w4ugczxwj found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-h7at5qxbtf5vrpfj3povhe2w4ugczxwj
  Stage: 1.17s.  Autoreconf: 0.00s.  Configure: 7.30s.  Build: 12.54s.  Install: 1.01s.  Post-install: 0.05s.  Total: 22.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-h7at5qxbtf5vrpfj3povhe2w4ugczxwj
==> Installing berkeley-db-18.1.40-a3ruivtyyayw3uwfzh5dom5io6m6dllp [18/91]
==> No binary for berkeley-db-18.1.40-a3ruivtyyayw3uwfzh5dom5io6m6dllp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-a3ruivtyyayw3uwfzh5dom5io6m6dllp
  Stage: 1.32s.  Autoreconf: 0.00s.  Configure: 22.77s.  Build: 5.65s.  Install: 0.85s.  Post-install: 0.03s.  Total: 30.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-a3ruivtyyayw3uwfzh5dom5io6m6dllp
==> Installing libmd-1.0.4-6q7yepsh6z6phgrpcaxfrwze6bz2o7r5 [19/91]
==> No binary for libmd-1.0.4-6q7yepsh6z6phgrpcaxfrwze6bz2o7r5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-6q7yepsh6z6phgrpcaxfrwze6bz2o7r5
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 6.81s.  Build: 0.76s.  Install: 0.33s.  Post-install: 0.02s.  Total: 8.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-6q7yepsh6z6phgrpcaxfrwze6bz2o7r5
==> Installing xz-5.4.6-aewbylbmqid3wnoscavrje4bc33cuqyt [20/91]
==> No binary for xz-5.4.6-aewbylbmqid3wnoscavrje4bc33cuqyt found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-aewbylbmqid3wnoscavrje4bc33cuqyt
  Stage: 3.32s.  Autoreconf: 0.00s.  Configure: 13.98s.  Build: 3.71s.  Install: 2.63s.  Post-install: 0.06s.  Total: 23.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-aewbylbmqid3wnoscavrje4bc33cuqyt
==> Installing re2c-3.0-r3tye5e6mh6ciivoa4fedlqw7sa6y2j4 [21/91]
==> No binary for re2c-3.0-r3tye5e6mh6ciivoa4fedlqw7sa6y2j4 found: installing from source
==> Fetching https://github.com/skvadrik/re2c/releases/download/3.0/re2c-3.0.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.0-r3tye5e6mh6ciivoa4fedlqw7sa6y2j4
  Stage: 1.00s.  Configure: 8.06s.  Build: 9.70s.  Install: 0.22s.  Post-install: 0.06s.  Total: 19.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-3.0-r3tye5e6mh6ciivoa4fedlqw7sa6y2j4
==> Installing util-linux-uuid-2.40.2-q65chmwvsjfd5e5gfkx5ia3btc3qbkze [22/91]
==> No binary for util-linux-uuid-2.40.2-q65chmwvsjfd5e5gfkx5ia3btc3qbkze found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.2.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-q65chmwvsjfd5e5gfkx5ia3btc3qbkze
  Stage: 5.92s.  Autoreconf: 0.00s.  Configure: 31.58s.  Build: 0.96s.  Install: 0.71s.  Post-install: 0.10s.  Total: 39.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-q65chmwvsjfd5e5gfkx5ia3btc3qbkze
==> Installing ncurses-6.5-7ioyfbfxyrolhgbmts5vksv7q73rcfp6 [23/91]
==> No binary for ncurses-6.5-7ioyfbfxyrolhgbmts5vksv7q73rcfp6 found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-7ioyfbfxyrolhgbmts5vksv7q73rcfp6
  Stage: 1.50s.  Autoreconf: 0.00s.  Configure: 40.94s.  Build: 14.60s.  Install: 6.60s.  Post-install: 0.44s.  Total: 1m 4.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-7ioyfbfxyrolhgbmts5vksv7q73rcfp6
==> Installing pigz-2.8-jklt23lye3i4f2hdb5s2svkra4ed5tn7 [24/91]
==> No binary for pigz-2.8-jklt23lye3i4f2hdb5s2svkra4ed5tn7 found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-jklt23lye3i4f2hdb5s2svkra4ed5tn7
  Stage: 0.97s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.01s.  Total: 2.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-jklt23lye3i4f2hdb5s2svkra4ed5tn7
==> Installing diffutils-3.10-altgwtkndw2aou5vtn6ey7ix323dohy5 [25/91]
==> No binary for diffutils-3.10-altgwtkndw2aou5vtn6ey7ix323dohy5 found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-altgwtkndw2aou5vtn6ey7ix323dohy5
  Stage: 1.33s.  Autoreconf: 0.00s.  Configure: 42.11s.  Build: 1.84s.  Install: 0.99s.  Post-install: 0.04s.  Total: 46.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-altgwtkndw2aou5vtn6ey7ix323dohy5
==> Installing swig-4.1.1-tc3nfxzk4oouwc5r7vhlevxaywhffl4c [26/91]
==> No binary for swig-4.1.1-tc3nfxzk4oouwc5r7vhlevxaywhffl4c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-tc3nfxzk4oouwc5r7vhlevxaywhffl4c
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 12.89s.  Build: 4.14s.  Install: 7.86s.  Post-install: 0.13s.  Total: 25.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-tc3nfxzk4oouwc5r7vhlevxaywhffl4c
==> Installing libbsd-0.12.2-t332xsxsju6zqjvevl77dezrv36xj7lz [27/91]
==> No binary for libbsd-0.12.2-t332xsxsju6zqjvevl77dezrv36xj7lz found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-t332xsxsju6zqjvevl77dezrv36xj7lz
  Stage: 0.95s.  Autoreconf: 0.00s.  Configure: 12.11s.  Build: 1.81s.  Install: 0.58s.  Post-install: 0.05s.  Total: 15.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-t332xsxsju6zqjvevl77dezrv36xj7lz
==> Installing libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc [28/91]
==> No binary for libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc
  Stage: 1.13s.  Autoreconf: 0.00s.  Configure: 9.47s.  Build: 5.19s.  Install: 0.52s.  Post-install: 0.05s.  Total: 16.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc
==> Installing libedit-3.1-20230828-lzrsdqefel3fircsnkvm4tghdu2slsm5 [29/91]
==> No binary for libedit-3.1-20230828-lzrsdqefel3fircsnkvm4tghdu2slsm5 found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-lzrsdqefel3fircsnkvm4tghdu2slsm5
  Stage: 2.29s.  Autoreconf: 0.00s.  Configure: 9.82s.  Build: 2.08s.  Install: 0.42s.  Post-install: 0.02s.  Total: 14.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-lzrsdqefel3fircsnkvm4tghdu2slsm5
==> Installing readline-8.2-uzerul4nrgffz2movi7c4voz75audhuz [30/91]
==> No binary for readline-8.2-uzerul4nrgffz2movi7c4voz75audhuz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-uzerul4nrgffz2movi7c4voz75audhuz
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 9.95s.  Build: 1.16s.  Install: 0.20s.  Post-install: 0.02s.  Total: 11.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-uzerul4nrgffz2movi7c4voz75audhuz
==> Installing nghttp2-1.62.0-iro7sriefg4gjxq6mf7nhcmg6en3pjyk [31/91]
==> No binary for nghttp2-1.62.0-iro7sriefg4gjxq6mf7nhcmg6en3pjyk found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-iro7sriefg4gjxq6mf7nhcmg6en3pjyk
  Stage: 0.97s.  Autoreconf: 0.01s.  Configure: 16.09s.  Build: 2.71s.  Install: 0.49s.  Post-install: 0.02s.  Total: 20.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-iro7sriefg4gjxq6mf7nhcmg6en3pjyk
==> Installing bzip2-1.0.8-53j4inrhvrfx2jmhnygofmc3j5ei4ykt [32/91]
==> No binary for bzip2-1.0.8-53j4inrhvrfx2jmhnygofmc3j5ei4ykt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-53j4inrhvrfx2jmhnygofmc3j5ei4ykt
  Stage: 0.15s.  Install: 1.90s.  Post-install: 0.01s.  Total: 2.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-53j4inrhvrfx2jmhnygofmc3j5ei4ykt
==> Installing m4-1.4.19-vaxolz7jqrhu4xpux2x2wywenu4g3a2q [33/91]
==> No binary for m4-1.4.19-vaxolz7jqrhu4xpux2x2wywenu4g3a2q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-vaxolz7jqrhu4xpux2x2wywenu4g3a2q
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 52.79s.  Build: 3.43s.  Install: 0.99s.  Post-install: 0.03s.  Total: 57.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-vaxolz7jqrhu4xpux2x2wywenu4g3a2q
==> Installing expat-2.6.2-bos5kiws6g2oco2dbneoumqnpd5urmpx [34/91]
==> No binary for expat-2.6.2-bos5kiws6g2oco2dbneoumqnpd5urmpx found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-bos5kiws6g2oco2dbneoumqnpd5urmpx
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 9.35s.  Build: 4.55s.  Install: 0.55s.  Post-install: 0.02s.  Total: 15.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-bos5kiws6g2oco2dbneoumqnpd5urmpx
==> Installing sqlite-3.46.0-ekrmpkcjxcfyvijvjh5f2i2ive3n4dsn [35/91]
==> No binary for sqlite-3.46.0-ekrmpkcjxcfyvijvjh5f2i2ive3n4dsn found: installing from source
==> Fetching https://www.sqlite.org/2024/sqlite-autoconf-3460000.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-ekrmpkcjxcfyvijvjh5f2i2ive3n4dsn
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 6.57s.  Build: 1m 2.00s.  Install: 0.30s.  Post-install: 0.04s.  Total: 1m 9.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-ekrmpkcjxcfyvijvjh5f2i2ive3n4dsn
==> Installing gdbm-1.23-5xgxufb72hcqdfv4qmwk5qmtl2bf3oce [36/91]
==> No binary for gdbm-1.23-5xgxufb72hcqdfv4qmwk5qmtl2bf3oce found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-5xgxufb72hcqdfv4qmwk5qmtl2bf3oce
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 8.74s.  Build: 2.21s.  Install: 1.05s.  Post-install: 0.02s.  Total: 12.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-5xgxufb72hcqdfv4qmwk5qmtl2bf3oce
==> Installing tar-1.34-l2vkrib5rg3swx3w2o743moundwz7fqc [37/91]
==> No binary for tar-1.34-l2vkrib5rg3swx3w2o743moundwz7fqc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-l2vkrib5rg3swx3w2o743moundwz7fqc
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 48.95s.  Build: 3.81s.  Install: 0.91s.  Post-install: 0.04s.  Total: 54.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-l2vkrib5rg3swx3w2o743moundwz7fqc
==> Installing libtool-2.4.7-fpfmuzmig5bezbozechzddgpniwvm26k [38/91]
==> No binary for libtool-2.4.7-fpfmuzmig5bezbozechzddgpniwvm26k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-fpfmuzmig5bezbozechzddgpniwvm26k
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 12.05s.  Build: 1.60s.  Install: 0.84s.  Post-install: 0.03s.  Total: 14.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-fpfmuzmig5bezbozechzddgpniwvm26k
==> Installing bison-3.8.2-77uvohgoh6bnb23ktvpf4jcfack32woa [39/91]
==> No binary for bison-3.8.2-77uvohgoh6bnb23ktvpf4jcfack32woa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-77uvohgoh6bnb23ktvpf4jcfack32woa
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 41.42s.  Build: 1.96s.  Install: 1.61s.  Post-install: 0.07s.  Total: 45.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-77uvohgoh6bnb23ktvpf4jcfack32woa
==> Installing perl-5.40.0-mlkrwifzimw3mnims4puwncari37uqcg [40/91]
==> No binary for perl-5.40.0-mlkrwifzimw3mnims4puwncari37uqcg found: installing from source
==> Fetching http://www.cpan.org/src/5.0/perl-5.40.0.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-mlkrwifzimw3mnims4puwncari37uqcg/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-mlkrwifzimw3mnims4puwncari37uqcg/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-mlkrwifzimw3mnims4puwncari37uqcg
  Stage: 2.17s.  Configure: 1m 14.13s.  Build: 26.04s.  Install: 15.97s.  Post-install: 0.54s.  Total: 1m 58.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.40.0-mlkrwifzimw3mnims4puwncari37uqcg
==> Installing gettext-0.22.5-upwdpnapdp7mssppu6yufoio5zxge7pq [41/91]
==> No binary for gettext-0.22.5-upwdpnapdp7mssppu6yufoio5zxge7pq found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-upwdpnapdp7mssppu6yufoio5zxge7pq
  Stage: 2.63s.  Autoreconf: 0.00s.  Configure: 2m 50.13s.  Build: 1m 42.85s.  Install: 28.15s.  Post-install: 0.37s.  Total: 5m 4.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-upwdpnapdp7mssppu6yufoio5zxge7pq
==> Installing libpciaccess-0.17-kt4ihtkfhknzxbe5tcbpifo5zo3gxabo [42/91]
==> No binary for libpciaccess-0.17-kt4ihtkfhknzxbe5tcbpifo5zo3gxabo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-kt4ihtkfhknzxbe5tcbpifo5zo3gxabo
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 8.21s.  Build: 1.16s.  Install: 0.36s.  Post-install: 0.01s.  Total: 10.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-kt4ihtkfhknzxbe5tcbpifo5zo3gxabo
==> Installing openssl-3.3.1-g3ygfnymyye6y4wlxx6co36fiec5xwdb [43/91]
==> No binary for openssl-3.3.1-g3ygfnymyye6y4wlxx6co36fiec5xwdb found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.1-g3ygfnymyye6y4wlxx6co36fiec5xwdb
  Stage: 1.66s.  Install: 35.62s.  Post-install: 0.06s.  Total: 37.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-g3ygfnymyye6y4wlxx6co36fiec5xwdb
==> Installing libxcrypt-4.4.35-7osiwev4twgt67x63gknibsm2g736bno [44/91]
==> No binary for libxcrypt-4.4.35-7osiwev4twgt67x63gknibsm2g736bno found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-7osiwev4twgt67x63gknibsm2g736bno
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 9.87s.  Build: 1.86s.  Install: 0.38s.  Post-install: 0.02s.  Total: 12.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7osiwev4twgt67x63gknibsm2g736bno
==> Installing openblas-0.3.27-whrizt7mx6l6h4xityu5q3mwrf4lei4d [45/91]
==> No binary for openblas-0.3.27-whrizt7mx6l6h4xityu5q3mwrf4lei4d found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.27/OpenBLAS-0.3.27.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.27-whrizt7mx6l6h4xityu5q3mwrf4lei4d
  Stage: 1.94s.  Edit: 0.00s.  Build: 3m 32.62s.  Install: 3.32s.  Post-install: 0.11s.  Total: 3m 38.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-whrizt7mx6l6h4xityu5q3mwrf4lei4d
==> Installing autoconf-2.72-lytcmtud4tpylbm45cxo7iydykj3ji35 [46/91]
==> No binary for autoconf-2.72-lytcmtud4tpylbm45cxo7iydykj3ji35 found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-lytcmtud4tpylbm45cxo7iydykj3ji35
  Stage: 1.65s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.28s.  Install: 0.22s.  Post-install: 0.03s.  Total: 3.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-lytcmtud4tpylbm45cxo7iydykj3ji35
==> Installing hwloc-2.9.3-ddjcdme2mi6dsda6rgp6xzhrp7jjx2mn [47/91]
==> No binary for hwloc-2.9.3-ddjcdme2mi6dsda6rgp6xzhrp7jjx2mn found: installing from source
==> Fetching https://download.open-mpi.org/release/hwloc/v2.9/hwloc-2.9.3.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-ddjcdme2mi6dsda6rgp6xzhrp7jjx2mn
  Stage: 1.49s.  Autoreconf: 0.00s.  Configure: 23.73s.  Build: 6.03s.  Install: 1.44s.  Post-install: 0.11s.  Total: 32.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-ddjcdme2mi6dsda6rgp6xzhrp7jjx2mn
==> Installing curl-8.7.1-t3zmu4i6d4h5zi2sbrnv4ws7ljdkn4ez [48/91]
==> No binary for curl-8.7.1-t3zmu4i6d4h5zi2sbrnv4ws7ljdkn4ez found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-t3zmu4i6d4h5zi2sbrnv4ws7ljdkn4ez
  Stage: 2.76s.  Autoreconf: 0.00s.  Configure: 36.22s.  Build: 7.80s.  Install: 1.81s.  Post-install: 0.09s.  Total: 48.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-t3zmu4i6d4h5zi2sbrnv4ws7ljdkn4ez
==> Installing libevent-2.1.12-4gjpcyayfsmbkbg74tnuxyk3za2t573h [49/91]
==> No binary for libevent-2.1.12-4gjpcyayfsmbkbg74tnuxyk3za2t573h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-4gjpcyayfsmbkbg74tnuxyk3za2t573h
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 19.14s.  Build: 3.51s.  Install: 0.75s.  Post-install: 0.03s.  Total: 23.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-4gjpcyayfsmbkbg74tnuxyk3za2t573h
==> Installing krb5-1.21.2-2flw53g47ozkwsnfrttiwzb6p7k4tmfw [50/91]
==> No binary for krb5-1.21.2-2flw53g47ozkwsnfrttiwzb6p7k4tmfw found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-2flw53g47ozkwsnfrttiwzb6p7k4tmfw
  Stage: 1.80s.  Autoreconf: 0.00s.  Configure: 28.88s.  Build: 17.53s.  Install: 2.33s.  Post-install: 0.06s.  Total: 50.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-2flw53g47ozkwsnfrttiwzb6p7k4tmfw
==> Installing python-3.11.7-jsiirgorgu5m43zbiee562koo4umfcfz [51/91]
==> No binary for python-3.11.7-jsiirgorgu5m43zbiee562koo4umfcfz found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-jsiirgorgu5m43zbiee562koo4umfcfz
  Stage: 1.33s.  Configure: 1m 2.32s.  Build: 19.08s.  Install: 10.69s.  Post-install: 1.44s.  Total: 1m 34.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-jsiirgorgu5m43zbiee562koo4umfcfz
==> Installing automake-1.16.5-jvvofd423kvplzlshpbeg6yf2mgr3b3k [52/91]
==> No binary for automake-1.16.5-jvvofd423kvplzlshpbeg6yf2mgr3b3k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-jvvofd423kvplzlshpbeg6yf2mgr3b3k
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 3.42s.  Build: 0.45s.  Install: 0.29s.  Post-install: 0.04s.  Total: 4.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-jvvofd423kvplzlshpbeg6yf2mgr3b3k
==> Installing cmake-3.30.2-kj5ifwhk7xbp22zjugialxfl6uonzyfo [53/91]
==> No binary for cmake-3.30.2-kj5ifwhk7xbp22zjugialxfl6uonzyfo found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.30.2/cmake-3.30.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/cmake/mr-9623.patch
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.30.2-kj5ifwhk7xbp22zjugialxfl6uonzyfo
  Stage: 1.54s.  Bootstrap: 1m 17.03s.  Build: 1m 53.75s.  Install: 2.88s.  Post-install: 2.00s.  Total: 3m 17.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.30.2-kj5ifwhk7xbp22zjugialxfl6uonzyfo
==> Installing pmix-5.0.2-n4f7pofxs5zbybhq5wf2zzazegr5kimg [54/91]
==> No binary for pmix-5.0.2-n4f7pofxs5zbybhq5wf2zzazegr5kimg found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.2/pmix-5.0.2.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-n4f7pofxs5zbybhq5wf2zzazegr5kimg
  Stage: 1.71s.  Autoreconf: 0.00s.  Configure: 38.20s.  Build: 1m 6.45s.  Install: 6.82s.  Post-install: 0.10s.  Total: 1m 53.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-n4f7pofxs5zbybhq5wf2zzazegr5kimg
==> Installing openssh-9.7p1-e4adkyeqleof4pff33kodgk72mjtnuqz [55/91]
==> No binary for openssh-9.7p1-e4adkyeqleof4pff33kodgk72mjtnuqz found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-e4adkyeqleof4pff33kodgk72mjtnuqz
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 56.56s.  Build: 3.04s.  Install: 0.50s.  Post-install: 0.04s.  Total: 1m 1.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-e4adkyeqleof4pff33kodgk72mjtnuqz
==> Installing python-venv-1.0-ppkcvf63wnbpm4u3ipjd7ihih73b3yqo [56/91]
==> No binary for python-venv-1.0-ppkcvf63wnbpm4u3ipjd7ihih73b3yqo found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-ppkcvf63wnbpm4u3ipjd7ihih73b3yqo
  Stage: 0.00s.  Install: 0.06s.  Post-install: 0.02s.  Total: 0.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-ppkcvf63wnbpm4u3ipjd7ihih73b3yqo
==> Installing esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7 [57/91]
==> No binary for esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7 found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7
        https://mirror.spack.io/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz: DetailedHTTPError: GET https://mirror.spack.io/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz returned 404: Not Found
    https://mirror.spack.io/esp/esp-121Lin.tgz: DetailedHTTPError: GET https://mirror.spack.io/esp/esp-121Lin.tgz returned 404: Not Found
    https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz: URLError: <urlopen error _ssl.c:990: The handshake operation timed out>
==> Warning: Skipping build of morphormtests-main-ik43ha2icqg4zg4fmpl6yead7x2n3kmu since esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7 failed
==> Warning: Skipping build of platoanalyze-develop-j2boe2uni6fa23bdsnw7yyyvpupva6w7 since esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7 failed
==> Warning: Skipping build of platoengine-develop-icrvkq7l3ee4yocl273zy6ceepvzyv2c since esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7 failed
==> Installing ninja-1.12.0-l4xcd3er3fbsfx5ciuu4anrlrxbe74gb [58/91]
==> No binary for ninja-1.12.0-l4xcd3er3fbsfx5ciuu4anrlrxbe74gb found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-l4xcd3er3fbsfx5ciuu4anrlrxbe74gb
  Stage: 1.01s.  Configure: 18.35s.  Install: 0.02s.  Post-install: 0.04s.  Total: 19.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-l4xcd3er3fbsfx5ciuu4anrlrxbe74gb
==> Installing numactl-2.0.14-2jjxcry5u57qhredh4cga6sjr43h5x6g [59/91]
==> No binary for numactl-2.0.14-2jjxcry5u57qhredh4cga6sjr43h5x6g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-2jjxcry5u57qhredh4cga6sjr43h5x6g
  Stage: 0.32s.  Autoreconf: 4.24s.  Configure: 4.81s.  Build: 1.55s.  Install: 0.56s.  Post-install: 0.02s.  Total: 11.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-2jjxcry5u57qhredh4cga6sjr43h5x6g
==> Installing netlib-lapack-3.11.0-5pazk7xbos6ryrcfnqqh3qmsrbjbxp3j [60/91]
==> No binary for netlib-lapack-3.11.0-5pazk7xbos6ryrcfnqqh3qmsrbjbxp3j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-5pazk7xbos6ryrcfnqqh3qmsrbjbxp3j
  Stage: 0.84s.  Cmake: 5.61s.  Build: 35.09s.  Install: 1.02s.  Post-install: 0.05s.  Total: 42.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-5pazk7xbos6ryrcfnqqh3qmsrbjbxp3j
==> Installing jsoncpp-1.9.5-ybfphjpjilwhtrmjywrcrvu4k4ungbpo [61/91]
==> No binary for jsoncpp-1.9.5-ybfphjpjilwhtrmjywrcrvu4k4ungbpo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-ybfphjpjilwhtrmjywrcrvu4k4ungbpo
  Stage: 0.38s.  Cmake: 1.44s.  Build: 2.44s.  Install: 0.12s.  Post-install: 0.04s.  Total: 4.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-ybfphjpjilwhtrmjywrcrvu4k4ungbpo
==> Installing arborx-v1.1-2nkilqjcggzoxnrlfbmgyfvn336ir3oq [62/91]
==> No binary for arborx-v1.1-2nkilqjcggzoxnrlfbmgyfvn336ir3oq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-2nkilqjcggzoxnrlfbmgyfvn336ir3oq
  Stage: 0.38s.  Cmake: 0.37s.  Build: 0.07s.  Install: 0.10s.  Post-install: 0.02s.  Total: 1.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-2nkilqjcggzoxnrlfbmgyfvn336ir3oq
==> Installing libaec-1.0.6-vdjbx5uybsbyl3ddomtpsrwt4m2drkhn [63/91]
==> No binary for libaec-1.0.6-vdjbx5uybsbyl3ddomtpsrwt4m2drkhn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-vdjbx5uybsbyl3ddomtpsrwt4m2drkhn
  Stage: 0.18s.  Cmake: 0.82s.  Build: 0.85s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-vdjbx5uybsbyl3ddomtpsrwt4m2drkhn
==> Installing metis-5.1.0-e7v623tqbtblypurhfw5hwgrxy3yribt [64/91]
==> No binary for metis-5.1.0-e7v623tqbtblypurhfw5hwgrxy3yribt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-e7v623tqbtblypurhfw5hwgrxy3yribt
  Stage: 0.26s.  Cmake: 1.05s.  Build: 1.66s.  Install: 0.20s.  Post-install: 0.03s.  Total: 3.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-e7v623tqbtblypurhfw5hwgrxy3yribt
==> Installing googletest-1.12.1-dqbezpqmee3zillazcsh64ghgyihthfg [65/91]
==> No binary for googletest-1.12.1-dqbezpqmee3zillazcsh64ghgyihthfg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-dqbezpqmee3zillazcsh64ghgyihthfg
  Stage: 0.41s.  Cmake: 1.50s.  Build: 12.75s.  Install: 0.18s.  Post-install: 0.04s.  Total: 14.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-dqbezpqmee3zillazcsh64ghgyihthfg
==> Installing snappy-1.1.10-3eou6pskfg6me6o6galnnyiazgujzgb7 [66/91]
==> No binary for snappy-1.1.10-3eou6pskfg6me6o6galnnyiazgujzgb7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-3eou6pskfg6me6o6galnnyiazgujzgb7
  Stage: 0.39s.  Cmake: 4.11s.  Build: 1.20s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-3eou6pskfg6me6o6galnnyiazgujzgb7
==> Installing py-pip-23.1.2-as73kwsqvu4pgyi6e5x77t24zxj6uhqn [67/91]
==> No binary for py-pip-23.1.2-as73kwsqvu4pgyi6e5x77t24zxj6uhqn found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-as73kwsqvu4pgyi6e5x77t24zxj6uhqn
  Stage: 0.45s.  Install: 2.23s.  Post-install: 0.20s.  Total: 2.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-as73kwsqvu4pgyi6e5x77t24zxj6uhqn
==> Installing openmpi-5.0.5-dyk5jihu7rbhdr3wokms4m4dxazyybj5 [68/91]
==> No binary for openmpi-5.0.5-dyk5jihu7rbhdr3wokms4m4dxazyybj5 found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.5.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.5-dyk5jihu7rbhdr3wokms4m4dxazyybj5
  Stage: 6.34s.  Autoreconf: 0.00s.  Configure: 2m 29.88s.  Build: 2m 24.34s.  Install: 25.92s.  Post-install: 0.49s.  Total: 5m 27.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-dyk5jihu7rbhdr3wokms4m4dxazyybj5
==> Installing Tpmumps-3.0.4-622sp6xkic36dmryynt3367k2nupcbds [69/91]
==> No binary for Tpmumps-3.0.4-622sp6xkic36dmryynt3367k2nupcbds found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-622sp6xkic36dmryynt3367k2nupcbds
  Stage: 0.94s.  Autoreconf: 0.39s.  Configure: 7.20s.  Build: 12.39s.  Install: 0.27s.  Post-install: 0.03s.  Total: 21.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-622sp6xkic36dmryynt3367k2nupcbds
==> Installing c-blosc-1.21.5-zmgbabk5nd5czruut2vraxgbaf6b5ynn [70/91]
==> No binary for c-blosc-1.21.5-zmgbabk5nd5czruut2vraxgbaf6b5ynn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-zmgbabk5nd5czruut2vraxgbaf6b5ynn
  Stage: 0.53s.  Cmake: 0.61s.  Build: 0.80s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-zmgbabk5nd5czruut2vraxgbaf6b5ynn
==> Installing py-setuptools-69.2.0-agh3hcl7wfcidadrk2qeahn2h4b4fpwg [71/91]
==> No binary for py-setuptools-69.2.0-agh3hcl7wfcidadrk2qeahn2h4b4fpwg found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-agh3hcl7wfcidadrk2qeahn2h4b4fpwg
  Stage: 0.40s.  Install: 0.80s.  Post-install: 0.10s.  Total: 1.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-agh3hcl7wfcidadrk2qeahn2h4b4fpwg
==> Installing py-wheel-0.41.2-docty5kx533gcbjriunl7jwkntcucr24 [72/91]
==> No binary for py-wheel-0.41.2-docty5kx533gcbjriunl7jwkntcucr24 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-docty5kx533gcbjriunl7jwkntcucr24
  Stage: 0.51s.  Install: 0.49s.  Post-install: 0.03s.  Total: 1.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-docty5kx533gcbjriunl7jwkntcucr24
==> Installing parallel-netcdf-1.12.3-yuhjqry5wgsfn5xwazd7sipfgghigxki [73/91]
==> No binary for parallel-netcdf-1.12.3-yuhjqry5wgsfn5xwazd7sipfgghigxki found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-yuhjqry5wgsfn5xwazd7sipfgghigxki
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 31.39s.  Build: 35.36s.  Install: 1.62s.  Post-install: 0.06s.  Total: 1m 9.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-yuhjqry5wgsfn5xwazd7sipfgghigxki
==> Installing hdf5-1.12.2-coigoyclv3oootteclgxn7mylkzolwpc [74/91]
==> No binary for hdf5-1.12.2-coigoyclv3oootteclgxn7mylkzolwpc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-coigoyclv3oootteclgxn7mylkzolwpc
  Stage: 0.93s.  Cmake: 29.59s.  Build: 24.84s.  Install: 0.84s.  Post-install: 0.39s.  Total: 56.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-coigoyclv3oootteclgxn7mylkzolwpc
==> Installing parmetis-4.0.3-it6fcjkmasor5xgekcmetsfuclozspe6 [75/91]
==> No binary for parmetis-4.0.3-it6fcjkmasor5xgekcmetsfuclozspe6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-it6fcjkmasor5xgekcmetsfuclozspe6
  Stage: 0.24s.  Cmake: 0.78s.  Build: 1.49s.  Install: 0.17s.  Post-install: 0.03s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-it6fcjkmasor5xgekcmetsfuclozspe6
==> Installing ipopt-3.14.5-yno5ijh7m3qugrx5fjo4kg4arjght75y [76/91]
==> No binary for ipopt-3.14.5-yno5ijh7m3qugrx5fjo4kg4arjght75y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-yno5ijh7m3qugrx5fjo4kg4arjght75y
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 14.37s.  Build: 1m 47.23s.  Install: 1.03s.  Post-install: 0.04s.  Total: 2m 3.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-yno5ijh7m3qugrx5fjo4kg4arjght75y
==> Installing py-flit-core-3.9.0-jatybluir32lgz4pk6f2b6v3g5nodc2o [77/91]
==> No binary for py-flit-core-3.9.0-jatybluir32lgz4pk6f2b6v3g5nodc2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-jatybluir32lgz4pk6f2b6v3g5nodc2o
  Stage: 0.26s.  Install: 0.70s.  Post-install: 0.05s.  Total: 1.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-jatybluir32lgz4pk6f2b6v3g5nodc2o
==> Installing meson-1.5.1-pidkdfdlb5vwvim4yf4rbz6uz4rbjw64 [78/91]
==> No binary for meson-1.5.1-pidkdfdlb5vwvim4yf4rbz6uz4rbjw64 found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.5.1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-pidkdfdlb5vwvim4yf4rbz6uz4rbjw64
  Stage: 1.33s.  Install: 1.61s.  Post-install: 0.11s.  Total: 3.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.5.1-pidkdfdlb5vwvim4yf4rbz6uz4rbjw64
==> Installing py-cython-3.0.10-ichnbbwohm3hinopuwlrph5dagrxhtsm [79/91]
==> No binary for py-cython-3.0.10-ichnbbwohm3hinopuwlrph5dagrxhtsm found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-ichnbbwohm3hinopuwlrph5dagrxhtsm
  Stage: 0.61s.  Install: 2m 34.98s.  Post-install: 0.14s.  Total: 2m 35.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-ichnbbwohm3hinopuwlrph5dagrxhtsm
==> Installing netcdf-c-4.9.2-pmusn3ozh5jipsoeziuo2vb65x3g5udr [80/91]
==> No binary for netcdf-c-4.9.2-pmusn3ozh5jipsoeziuo2vb65x3g5udr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-pmusn3ozh5jipsoeziuo2vb65x3g5udr
  Stage: 1.50s.  Autoreconf: 0.00s.  Configure: 29.81s.  Build: 15.42s.  Install: 2.03s.  Post-install: 0.05s.  Total: 48.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pmusn3ozh5jipsoeziuo2vb65x3g5udr
==> Installing matio-1.5.26-q5c4whmytonuecy3kcnf7qu7jmiirui2 [81/91]
==> No binary for matio-1.5.26-q5c4whmytonuecy3kcnf7qu7jmiirui2 found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-q5c4whmytonuecy3kcnf7qu7jmiirui2
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 10.70s.  Build: 15.35s.  Install: 0.36s.  Post-install: 0.04s.  Total: 27.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-q5c4whmytonuecy3kcnf7qu7jmiirui2
==> Installing cgns-4.4.0-zhmvrzxblzvjyw2kk7jms7p5xlc6wcd3 [82/91]
==> No binary for cgns-4.4.0-zhmvrzxblzvjyw2kk7jms7p5xlc6wcd3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-zhmvrzxblzvjyw2kk7jms7p5xlc6wcd3
  Stage: 0.16s.  Cmake: 2.57s.  Build: 26.48s.  Install: 0.32s.  Post-install: 0.04s.  Total: 29.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-zhmvrzxblzvjyw2kk7jms7p5xlc6wcd3
==> Installing py-packaging-23.1-uze4tflohzcgk4xsrwtv3gwn6hspn3b3 [83/91]
==> No binary for py-packaging-23.1-uze4tflohzcgk4xsrwtv3gwn6hspn3b3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-uze4tflohzcgk4xsrwtv3gwn6hspn3b3
  Stage: 0.30s.  Install: 0.64s.  Post-install: 0.03s.  Total: 1.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-uze4tflohzcgk4xsrwtv3gwn6hspn3b3
==> Installing trilinos-15.0.0-ci22ysdqiukdvslkezrdzaagicmcoas3 [84/91]
==> No binary for trilinos-15.0.0-ci22ysdqiukdvslkezrdzaagicmcoas3 found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-ci22ysdqiukdvslkezrdzaagicmcoas3
  Stage: 32.71s.  Cmake: 18.29s.  Build: 13m 13.11s.  Install: 4.80s.  Post-install: 3.30s.  Total: 14m 12.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ci22ysdqiukdvslkezrdzaagicmcoas3
==> Installing py-pyproject-metadata-0.7.1-ttuvmfguki3ks4nfvh6j5mm3botnl2zl [85/91]
==> No binary for py-pyproject-metadata-0.7.1-ttuvmfguki3ks4nfvh6j5mm3botnl2zl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-ttuvmfguki3ks4nfvh6j5mm3botnl2zl
  Stage: 0.25s.  Install: 0.83s.  Post-install: 0.03s.  Total: 1.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-ttuvmfguki3ks4nfvh6j5mm3botnl2zl
==> Installing py-meson-python-0.16.0-yugbh3th4msj35vwrdqarzhmfwltkbzl [86/91]
==> No binary for py-meson-python-0.16.0-yugbh3th4msj35vwrdqarzhmfwltkbzl found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.16.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-yugbh3th4msj35vwrdqarzhmfwltkbzl
  Stage: 1.51s.  Install: 1.21s.  Post-install: 0.03s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-yugbh3th4msj35vwrdqarzhmfwltkbzl
==> Installing py-numpy-2.0.1-au4cdh4op3kst6jxqa7tsvv3rm7k26jo [87/91]
==> No binary for py-numpy-2.0.1-au4cdh4op3kst6jxqa7tsvv3rm7k26jo found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-2.0.1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.0.1-au4cdh4op3kst6jxqa7tsvv3rm7k26jo
  Stage: 4.27s.  Install: 56.41s.  Post-install: 0.30s.  Total: 1m 1.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-2.0.1-au4cdh4op3kst6jxqa7tsvv3rm7k26jo
==> Installing nlopt-2.7.1-r5q2r7ekjxv6phe7zba6tj4ckpzllo6w [88/91]
==> No binary for nlopt-2.7.1-r5q2r7ekjxv6phe7zba6tj4ckpzllo6w found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-r5q2r7ekjxv6phe7zba6tj4ckpzllo6w
  Stage: 1.34s.  Cmake: 4.82s.  Build: 5.42s.  Install: 0.19s.  Post-install: 0.04s.  Total: 11.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-r5q2r7ekjxv6phe7zba6tj4ckpzllo6w
==> Error: morphormtests-main-ik43ha2icqg4zg4fmpl6yead7x2n3kmu: Package was not installed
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
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized 1 spec:
 -   tsmodby  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  kj5ifwh      ^cmake@3.30.2%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo patches=dbc3892 arch=linux-ubuntu22.04-cascadelake
[+]  t3zmu4i          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  iro7sri              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  altgwtk                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  g3ygfny              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  mlkrwif              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  a3ruivt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
[+]  7ioyfbf          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  b6atsqk          ^zlib-ng@2.2.1%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bz6opt3      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  6cjgxot          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  25e26fp              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  aewbylb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   xc5lmpe      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  jsiirgo          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  53j4inr              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  bos5kiw              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t332xsx                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6q7yeps                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5xgxufb              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  upwdpna              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  l2vkrib                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  jklt23l                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  wthyrag              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7osiwev              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  uzerul4              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  ekrmpkc              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  q65chmw              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  plre6gc      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  iplukj3      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ga44di5      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   juzqeni          ^openmpi@5.0.5%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  lytcmtu              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vaxolz7                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  vlgrtsz                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jvvofd4              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   idvwedy              ^hwloc@2.9.3%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  kt4ihtk                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  u53frdk                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4gjpcya              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fpfmuzm              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3ldq2hm                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  2jjxcry              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  e4adkye              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2flw53g                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  77uvohg                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lzrsdqe                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   yrvujdm              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7j7o45e          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  twjwwhi      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zrlmegl      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   gvmm7tc          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  2nkilqj          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  5pazk7x          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   brrjrci          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   wqphajb              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   s3uc52p              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   qzvykfp              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e7v623t              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   d7syh3x              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  zmgbabk                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mxknhtk                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  3eou6ps                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vdjbx5u                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  rfke57l                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  whrizt7              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   bv4lrpz              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fb4d4dc              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  cji6ks2              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   cpws3yw      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  bo2h3ps          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  dqbezpq          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  yno5ijh          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  622sp6x              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ybfphjp          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  r5q2r7e          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ppkcvf6              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tc3nfxz              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  h7at5qx                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  au4cdh4          ^py-numpy@2.0.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  ichnbbw              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  agh3hcl                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  yugbh3t              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  pidkdfd                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  l4xcd3e                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  r3tye5e                          ^re2c@3.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  uze4tfl                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  jatyblu                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  ttuvmfg                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  as73kws              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  docty5k              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.1-b6atsqkolbzmrvmc3nzl4eefj7swan3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-e7v623tqbtblypurhfw5hwgrxy3yribt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-q65chmwvsjfd5e5gfkx5ia3btc3qbkze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7j7o45etygmlmywzz7ujimxys55gefxa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-2jjxcry5u57qhredh4cga6sjr43h5x6g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-whrizt7mx6l6h4xityu5q3mwrf4lei4d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-mxknhtkim4ailfplar46jp7r2dx5jfx5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7osiwev4twgt67x63gknibsm2g736bno
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-bo2h3ps76hguhl6wygrcjbri6yw6nsug
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-rfke57lxft5oyzhtzrjbcvyxkcdf7fyo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-a3ruivtyyayw3uwfzh5dom5io6m6dllp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-3eou6pskfg6me6o6galnnyiazgujzgb7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-aewbylbmqid3wnoscavrje4bc33cuqyt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-3ldq2hmrcfwjccicapo4o4kpqal7tt7w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-h7at5qxbtf5vrpfj3povhe2w4ugczxwj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-wthyragw4k3xyoahgpecpwbngbqxs3gq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-dqbezpqmee3zillazcsh64ghgyihthfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-vdjbx5uybsbyl3ddomtpsrwt4m2drkhn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-iplukj3dq53z2gz7fyujaw6c4nvaepit
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-iro7sriefg4gjxq6mf7nhcmg6en3pjyk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-tc3nfxzk4oouwc5r7vhlevxaywhffl4c
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-5pazk7xbos6ryrcfnqqh3qmsrbjbxp3j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-cji6ks2dc6n77bsv6prdgr4r3cnzv7as
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-7ioyfbfxyrolhgbmts5vksv7q73rcfp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-ybfphjpjilwhtrmjywrcrvu4k4ungbpo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-kt4ihtkfhknzxbe5tcbpifo5zo3gxabo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-twjwwhilx2ydkkflpkw77fc7yhstcdne
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-jklt23lye3i4f2hdb5s2svkra4ed5tn7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-6q7yepsh6z6phgrpcaxfrwze6bz2o7r5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-vlgrtszjldyi3y47shvoebz7tj4mhwfj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-g3ygfnymyye6y4wlxx6co36fiec5xwdb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-fpfmuzmig5bezbozechzddgpniwvm26k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-zmgbabk5nd5czruut2vraxgbaf6b5ynn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-25e26fpshqknll2ifhmpq76w2utroi4k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-2nkilqjcggzoxnrlfbmgyfvn336ir3oq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-53j4inrhvrfx2jmhnygofmc3j5ei4ykt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-622sp6xkic36dmryynt3367k2nupcbds
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-uzerul4nrgffz2movi7c4voz75audhuz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-lzrsdqefel3fircsnkvm4tghdu2slsm5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-t332xsxsju6zqjvevl77dezrv36xj7lz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-vaxolz7jqrhu4xpux2x2wywenu4g3a2q
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-t3zmu4i6d4h5zi2sbrnv4ws7ljdkn4ez
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-4gjpcyayfsmbkbg74tnuxyk3za2t573h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-l2vkrib5rg3swx3w2o743moundwz7fqc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-yno5ijh7m3qugrx5fjo4kg4arjght75y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-ekrmpkcjxcfyvijvjh5f2i2ive3n4dsn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-5xgxufb72hcqdfv4qmwk5qmtl2bf3oce
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-bos5kiws6g2oco2dbneoumqnpd5urmpx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.30.2-kj5ifwhk7xbp22zjugialxfl6uonzyfo
==> Installing cuda-11.8.0-bz6opt3zhcvecfhfpzkulobuipoivph3 [53/79]
==> No binary for cuda-11.8.0-bz6opt3zhcvecfhfpzkulobuipoivph3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-bz6opt3zhcvecfhfpzkulobuipoivph3
  Stage: 2m 36.37s.  Install: 1m 41.82s.  Post-install: 7.59s.  Total: 4m 25.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-bz6opt3zhcvecfhfpzkulobuipoivph3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-upwdpnapdp7mssppu6yufoio5zxge7pq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.40.0-mlkrwifzimw3mnims4puwncari37uqcg
==> Installing kokkos-nvcc-wrapper-4.3.01-s3uc52pd5phis4syrxascb3rhwrxmurl [56/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-s3uc52pd5phis4syrxascb3rhwrxmurl found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-s3uc52pd5phis4syrxascb3rhwrxmurl
  Stage: 1.25s.  Install: 0.00s.  Post-install: 0.02s.  Total: 1.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-s3uc52pd5phis4syrxascb3rhwrxmurl
==> Installing hwloc-2.9.3-idvwedy56mperbjfdkst4kierqm4oab2 [57/79]
==> No binary for hwloc-2.9.3-idvwedy56mperbjfdkst4kierqm4oab2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/59/5985db3a30bbe51234c2cd26ebe4ae9b4c3352ab788b1a464c40c0483bf4de59.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-idvwedy56mperbjfdkst4kierqm4oab2
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 24.81s.  Build: 6.16s.  Install: 1.43s.  Post-install: 0.17s.  Total: 32.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-idvwedy56mperbjfdkst4kierqm4oab2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-jsiirgorgu5m43zbiee562koo4umfcfz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-jvvofd423kvplzlshpbeg6yf2mgr3b3k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-lytcmtud4tpylbm45cxo7iydykj3ji35
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-2flw53g47ozkwsnfrttiwzb6p7k4tmfw
==> Installing pmix-5.0.2-yrvujdmmwtzwpq66mhkgld6nkh2dzc4h [62/79]
==> No binary for pmix-5.0.2-yrvujdmmwtzwpq66mhkgld6nkh2dzc4h found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/28/28227ff2ba925da2c3fece44502f23a91446017de0f5a58f5cea9370c514b83c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-yrvujdmmwtzwpq66mhkgld6nkh2dzc4h
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 38.33s.  Build: 1m 6.52s.  Install: 6.72s.  Post-install: 0.11s.  Total: 1m 52.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-yrvujdmmwtzwpq66mhkgld6nkh2dzc4h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-ppkcvf63wnbpm4u3ipjd7ihih73b3yqo
==> Installing esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7 [64/79]
==> No binary for esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7 found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7
        https://mirror.spack.io/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz: DetailedHTTPError: GET https://mirror.spack.io/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz returned 404: Not Found
    https://mirror.spack.io/esp/esp-121Lin.tgz: DetailedHTTPError: GET https://mirror.spack.io/esp/esp-121Lin.tgz returned 404: Not Found
    https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz: URLError: <urlopen error _ssl.c:990: The handshake operation timed out>
==> Warning: Skipping build of platoanalyze-develop-zrlmegl6klcs4seuvv4fva2ypmjqwsaf since esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7 failed
==> Warning: Skipping build of morphormtests-main-tsmodby42i2erhesmgkx3zo3pqwu7mm3 since platoanalyze-develop-zrlmegl6klcs4seuvv4fva2ypmjqwsaf failed
==> Warning: Skipping build of platoengine-develop-cpws3ywcjqa6e343mnnyvylposf3gciz since esp-121Lin-xc5lmpe257ei4fazd7utnfeyfavyjla7 failed
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-e4adkyeqleof4pff33kodgk72mjtnuqz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-2.0.1-au4cdh4op3kst6jxqa7tsvv3rm7k26jo
==> Installing openmpi-5.0.5-juzqenin64ajc6s5zi52shfqqqadfh65 [67/79]
==> No binary for openmpi-5.0.5-juzqenin64ajc6s5zi52shfqqqadfh65 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/65/6588d57c0a4bd299a24103f4e196051b29e8b55fbda49e11d5b3d32030a32776.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.5-juzqenin64ajc6s5zi52shfqqqadfh65
  Stage: 4.18s.  Autoreconf: 0.00s.  Configure: 2m 30.98s.  Build: 2m 24.43s.  Install: 25.62s.  Post-install: 0.50s.  Total: 5m 25.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-juzqenin64ajc6s5zi52shfqqqadfh65
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-r5q2r7ekjxv6phe7zba6tj4ckpzllo6w
==> Installing hdf5-1.12.2-ga44di5t6abtdkthr5r5ttvkq4zmxvy5 [69/79]
==> No binary for hdf5-1.12.2-ga44di5t6abtdkthr5r5ttvkq4zmxvy5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ga44di5t6abtdkthr5r5ttvkq4zmxvy5
  Stage: 0.29s.  Cmake: 29.77s.  Build: 24.77s.  Install: 0.82s.  Post-install: 0.39s.  Total: 56.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ga44di5t6abtdkthr5r5ttvkq4zmxvy5
==> Installing amgx-2.3.0-gvmm7tcbit36bayey5jetrunjumz4pjd [70/79]
==> No binary for amgx-2.3.0-gvmm7tcbit36bayey5jetrunjumz4pjd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-gvmm7tcbit36bayey5jetrunjumz4pjd
  Stage: 0.15s.  Cmake: 4.72s.  Build: 5m 19.42s.  Install: 3.94s.  Post-install: 4.54s.  Total: 5m 32.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-gvmm7tcbit36bayey5jetrunjumz4pjd
==> Installing parallel-netcdf-1.12.3-bv4lrpzd7t3otca2ylcx5pnokog4xnd7 [71/79]
==> No binary for parallel-netcdf-1.12.3-bv4lrpzd7t3otca2ylcx5pnokog4xnd7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-bv4lrpzd7t3otca2ylcx5pnokog4xnd7
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.78s.  Build: 35.24s.  Install: 1.63s.  Post-install: 0.06s.  Total: 1m 8.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-bv4lrpzd7t3otca2ylcx5pnokog4xnd7
==> Installing parmetis-4.0.3-fb4d4dczpuv46s3jlwsywyc2euigdy3v [72/79]
==> No binary for parmetis-4.0.3-fb4d4dczpuv46s3jlwsywyc2euigdy3v found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-fb4d4dczpuv46s3jlwsywyc2euigdy3v
  Stage: 0.11s.  Cmake: 0.81s.  Build: 1.53s.  Install: 0.18s.  Post-install: 0.04s.  Total: 2.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-fb4d4dczpuv46s3jlwsywyc2euigdy3v
==> Installing matio-1.5.26-qzvykfpukt2hzjnj5mohmazb2rlqilss [73/79]
==> No binary for matio-1.5.26-qzvykfpukt2hzjnj5mohmazb2rlqilss found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-qzvykfpukt2hzjnj5mohmazb2rlqilss
  Stage: 0.12s.  Autoreconf: 0.00s.  Configure: 10.64s.  Build: 15.40s.  Install: 0.37s.  Post-install: 0.05s.  Total: 26.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-qzvykfpukt2hzjnj5mohmazb2rlqilss
==> Installing cgns-4.4.0-wqphajborjevf6cotkitmbkh5amjci5s [74/79]
==> No binary for cgns-4.4.0-wqphajborjevf6cotkitmbkh5amjci5s found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-wqphajborjevf6cotkitmbkh5amjci5s
  Stage: 0.08s.  Cmake: 2.58s.  Build: 26.91s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-wqphajborjevf6cotkitmbkh5amjci5s
==> Installing netcdf-c-4.9.2-d7syh3xljdn2k2gwnhwqghhe2tidp4jk [75/79]
==> No binary for netcdf-c-4.9.2-d7syh3xljdn2k2gwnhwqghhe2tidp4jk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-d7syh3xljdn2k2gwnhwqghhe2tidp4jk
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 30.36s.  Build: 15.37s.  Install: 2.01s.  Post-install: 0.06s.  Total: 48.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-d7syh3xljdn2k2gwnhwqghhe2tidp4jk
==> Installing trilinos-15.0.0-brrjrcijunmgjzvwrg2hzgqgosjgec3d [76/79]
==> No binary for trilinos-15.0.0-brrjrcijunmgjzvwrg2hzgqgosjgec3d found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-brrjrcijunmgjzvwrg2hzgqgosjgec3d
  Stage: 2.91s.  Cmake: 45.02s.  Build: 33m 25.81s.  Install: 6.53s.  Post-install: 4.58s.  Total: 34m 25.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-brrjrcijunmgjzvwrg2hzgqgosjgec3d
==> Error: morphormtests-main-tsmodby42i2erhesmgkx3zo3pqwu7mm3: Package was not installed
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
