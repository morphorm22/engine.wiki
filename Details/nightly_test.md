Building MORIS version of Plato!
Cloning into 'spack'...
Cloning into 'engine'...
Updating files:  90% (1195/1318)Updating files:  91% (1200/1318)Updating files:  92% (1213/1318)Updating files:  93% (1226/1318)Updating files:  94% (1239/1318)Updating files:  95% (1253/1318)Updating files:  96% (1266/1318)Updating files:  97% (1279/1318)Updating files:  98% (1292/1318)Updating files:  99% (1305/1318)Updating files: 100% (1318/1318)Updating files: 100% (1318/1318), done.
Cloning into 'analyze'...
Cloning into 'moris'...
Switched to a new branch 'morp_full_lib'
Branch 'morp_full_lib' set up to track remote branch 'morp_full_lib' from 'origin'.
==> Created environment in /projects/NT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/NT_Morph
==> gcc@9.5.0 has been removed
==> gcc@12.3.0 has been removed
==> Added repo with namespace 'plato'.
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^cmake@3.26.3 ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk ^trilinos~mumps to environment /projects/NT_Morph
==> Configuring spec platoengine@=develop for development at path engine
==> Configuring spec platoanalyze@=develop for development at path analyze
==> Configuring spec moris@=main for development at path moris
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^cmake@3.26.3 ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk ^trilinos~mumps
 -   y4jptjo  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   lkuzndi      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   l2fyfud      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   2qztoyd          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   6ils3gr              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ukvyih4          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fi6cnsa          ^zlib-ng@2.1.4%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s5s4tct      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4sjzepp      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uic5a33      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   g7ysgdq      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   q6alekf          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   w5wc5pr          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   hfjcky7          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7tuegwn              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ylwg77j          ^moris@main%gcc@11.4.0+default~examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   vwvbnxn              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   vhmdkaz              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   yojoahf              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   7yetyhc              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   6slpkzh          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   rdaommj              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t6kdwls                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x4j4fsb          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3cdifdw          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   n5fvgjj              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   wfemchh                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   dwkvh7o                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   udhkozf                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nk5higg              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7qdqhat                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fxbfxwh                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   alkcvth                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   vajisge                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rftqcvj              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   636vszt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   tfwlmyk              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nwellgp                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d43djno          ^py-numpy@1.26.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   mxy2olj              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   26f4n3s                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   kv7rbbn              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   6i2njzu                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   vqkob6r              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   oyglxgl              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   szlhrbi                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   cmo3dxr                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   nriafzi              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ufeekpu      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   66bkjih          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   juspylc              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gmasvbw          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   a474bb7              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aqkjrth                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gg2cme7          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   p7geomf          ^gettext@0.22.3%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ay7liyd              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   bok6om7              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3e6ko2m              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   ybitmb7                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   zsb5u3n          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pgrvqnc          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   6vzkerd          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   e64dtre          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nbazdse          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   ovbmxor          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6do4n5r          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l34wpok          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   zqchliv      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   7n5ohex          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   4266ppd          ^hdf5@1.14.2%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ehbhwdw          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   fys7dwx              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e6r7653                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iscz72g          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vr2nn4u          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   cxuqax7          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   wyywydm              ^c-blosc@1.21.4%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   g4pbk2s                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   d25vugc                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7vvgsth              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   a23kgap              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   paucege          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w5horug              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   7pp6n3u                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rsvnku5          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   nkvpv65          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2x7ota7              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   35gzetr              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   alfzfoy                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lpx44rg                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   prl2242          ^superlu-dist@8.1.2%gcc@11.4.0~cuda~int64~ipo~openmp~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   makf4ow          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs [1/66]
==> No binary for gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
  Stage: 0.68s.  Install: 18.24s.  Post-install: 0.06s.  Total: 19.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/66]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.50s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 [3/66]
==> No binary for boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.83.0/source/boost_1_83_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
  Stage: 18.88s.  Install: 1m 14.78s.  Post-install: 1.80s.  Total: 1m 35.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
==> Installing util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo [4/66]
==> No binary for util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 2.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
==> Installing zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf [5/66]
==> No binary for zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
  Stage: 1.24s.  Edit: 0.71s.  Build: 0.52s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
==> Installing libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw [6/66]
==> No binary for libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 7.50s.  Build: 0.87s.  Install: 0.22s.  Post-install: 0.05s.  Total: 9.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
==> Installing zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd [7/66]
==> No binary for zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.4.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
  Stage: 1.93s.  Autoreconf: 0.00s.  Configure: 4.71s.  Build: 0.98s.  Install: 0.13s.  Post-install: 0.04s.  Total: 7.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
==> Installing libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn [8/66]
==> No binary for libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 21.79s.  Build: 7.87s.  Install: 1.29s.  Post-install: 0.06s.  Total: 31.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
==> Installing lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u [9/66]
==> No binary for lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
  Stage: 0.26s.  Edit: 0.00s.  Build: 1.43s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
==> Installing xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct [10/66]
==> No binary for xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 12.48s.  Build: 3.64s.  Install: 2.31s.  Post-install: 0.06s.  Total: 19.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
==> Installing findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr [11/66]
==> No binary for findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 59.98s.  Build: 3.37s.  Install: 1.71s.  Post-install: 0.05s.  Total: 1m 5.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
==> Installing berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi [12/66]
==> No binary for berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi
  Stage: 1.38s.  Autoreconf: 0.00s.  Configure: 22.35s.  Build: 5.61s.  Install: 0.81s.  Post-install: 0.07s.  Total: 30.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi
==> Installing pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd [13/66]
==> No binary for pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 5.02s.  Build: 1.23s.  Install: 0.41s.  Post-install: 0.04s.  Total: 7.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
==> Installing zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb [14/66]
==> No binary for zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
  Stage: 0.34s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.21s.  Post-install: 0.04s.  Total: 13.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
==> Installing autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de [15/66]
==> No binary for autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 1.56s.  Build: 0.04s.  Install: 0.22s.  Post-install: 0.10s.  Total: 2.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de
==> Installing pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa [16/66]
==> No binary for pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
  Stage: 0.23s.  Edit: 0.00s.  Build: 1.16s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
==> Installing diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb [17/66]
==> No binary for diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 40.53s.  Build: 1.74s.  Install: 0.94s.  Post-install: 0.07s.  Total: 43.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
==> Installing ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel [18/66]
==> No binary for ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 39.09s.  Build: 14.34s.  Install: 6.58s.  Post-install: 0.33s.  Total: 1m 0.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
==> Installing libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i [19/66]
==> No binary for libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-bok6om7setq5bog2242khihxgylh6x5i/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 9.37s.  Build: 5.13s.  Install: 0.54s.  Post-install: 0.06s.  Total: 16.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i
==> Installing nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e [20/66]
==> No binary for nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.57.0/nghttp2-1.57.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
  Stage: 1.58s.  Autoreconf: 0.00s.  Configure: 15.58s.  Build: 3.01s.  Install: 0.57s.  Post-install: 0.04s.  Total: 20.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
==> Installing m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5 [21/66]
==> No binary for m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 51.74s.  Build: 3.52s.  Install: 0.89s.  Post-install: 0.05s.  Total: 56.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5
==> Installing bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk [22/66]
==> No binary for bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
  Stage: 0.33s.  Install: 1.95s.  Post-install: 0.04s.  Total: 2.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
==> Installing readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 [23/66]
==> No binary for readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 9.78s.  Build: 1.17s.  Install: 0.19s.  Post-install: 0.04s.  Total: 11.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
==> Installing libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui [24/66]
==> No binary for libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 10.85s.  Build: 1.95s.  Install: 0.36s.  Post-install: 0.04s.  Total: 13.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
==> Installing libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac [25/66]
==> No binary for libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 11.83s.  Build: 1.54s.  Install: 0.82s.  Post-install: 0.04s.  Total: 14.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
==> Installing tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g [26/66]
==> No binary for tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 48.13s.  Build: 3.86s.  Install: 0.89s.  Post-install: 0.05s.  Total: 53.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
==> Installing gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo [27/66]
==> No binary for gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 8.57s.  Build: 2.23s.  Install: 1.04s.  Post-install: 0.04s.  Total: 12.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
==> Installing libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf [28/66]
==> No binary for libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 7.91s.  Build: 1.16s.  Install: 0.36s.  Post-install: 0.03s.  Total: 9.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
==> Installing gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t [29/66]
==> No binary for gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.3.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
  Stage: 2.94s.  Autoreconf: 0.00s.  Configure: 2m 45.41s.  Build: 1m 56.82s.  Install: 27.38s.  Post-install: 0.29s.  Total: 5m 12.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
==> Installing perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm [30/66]
==> No binary for perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-rftqcvjfm4ni76etgevbtybydr2j5xtm/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm
  Stage: 1.38s.  Configure: 1m 13.05s.  Build: 25.18s.  Install: 15.25s.  Post-install: 0.38s.  Total: 1m 55.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm
==> Installing hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass [31/66]
==> No binary for hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 23.01s.  Build: 6.06s.  Install: 1.41s.  Post-install: 0.10s.  Total: 31.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
==> Installing texinfo-7.0.3-lpx44rgw6yzlcw3ymxe346r5jf5tdcjn [32/66]
==> No binary for texinfo-7.0.3-lpx44rgw6yzlcw3ymxe346r5jf5tdcjn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-lpx44rgw6yzlcw3ymxe346r5jf5tdcjn
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 35.66s.  Build: 3.84s.  Install: 1.66s.  Post-install: 0.10s.  Total: 42.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-lpx44rgw6yzlcw3ymxe346r5jf5tdcjn
==> Installing libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf [33/66]
==> No binary for libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 9.54s.  Build: 1.83s.  Install: 0.33s.  Post-install: 0.04s.  Total: 12.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
==> Installing bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt [34/66]
==> No binary for bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 43.07s.  Build: 1.94s.  Install: 1.63s.  Post-install: 0.07s.  Total: 47.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt
==> Installing autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw [35/66]
==> No binary for autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/95/954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/77/7793209b33013dc0f81208718c68440c5aae80e7a1c4b8d336e382525af791a7
==> Fetching https://mirror.spack.io/_source-cache/archive/35/35c449281546376449766f92d49fc121ca50e330e60fefcfc9be2af3253082c2
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a49dd5bac3b62daa0ff688ab4d508d71dbd2f4f8d7e2a02321926346161bf3ee
==> Applied patch http://mirrors.mit.edu/gentoo-portage/sys-devel/autoconf/files/autoconf-2.69-fix-libtool-test.patch
==> Applied patch http://mirrors.mit.edu/gentoo-portage/sys-devel/autoconf/files/autoconf-2.69-perl-5.26.patch
==> Applied patch http://mirrors.mit.edu/gentoo-portage/sys-devel/autoconf/files/autoconf-2.69-perl-5.26-2.patch
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw
  Stage: 1.34s.  Autoreconf: 0.00s.  Configure: 2.28s.  Build: 1.27s.  Install: 0.55s.  Post-install: 0.05s.  Total: 5.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw
==> Installing openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2 [36/66]
==> No binary for openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.1.3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
  Stage: 1.90s.  Install: 29.32s.  Post-install: 0.07s.  Total: 31.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
==> Installing automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu [37/66]
==> No binary for automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 3.42s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.05s.  Total: 4.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu
==> Installing libevent-2.1.12-nwellgpjfcvdsve3oj6imkaz32o3c3od [38/66]
==> No binary for libevent-2.1.12-nwellgpjfcvdsve3oj6imkaz32o3c3od found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-nwellgpjfcvdsve3oj6imkaz32o3c3od
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 18.93s.  Build: 3.47s.  Install: 0.75s.  Post-install: 0.05s.  Total: 23.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-nwellgpjfcvdsve3oj6imkaz32o3c3od
==> Installing curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i [39/66]
==> No binary for curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.4.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
  Stage: 3.28s.  Autoreconf: 0.00s.  Configure: 35.20s.  Build: 6.71s.  Install: 1.07s.  Post-install: 0.09s.  Total: 46.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
==> Installing krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7 [40/66]
==> No binary for krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 28.06s.  Build: 17.46s.  Install: 2.26s.  Post-install: 0.07s.  Total: 48.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
==> Installing gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq [41/66]
==> No binary for gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq
  Stage: 0.72s.  Autoreconf: 6.15s.  Configure: 27.95s.  Build: 10.80s.  Install: 1.04s.  Post-install: 0.04s.  Total: 46.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq
==> Installing numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk [42/66]
==> No binary for numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk
  Stage: 0.39s.  Autoreconf: 4.62s.  Configure: 5.15s.  Build: 1.54s.  Install: 0.53s.  Post-install: 0.04s.  Total: 12.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk
==> Installing pmix-4.2.2-tfwlmykdj72u2u76qa4bmq7azau5f7u6 [43/66]
==> No binary for pmix-4.2.2-tfwlmykdj72u2u76qa4bmq7azau5f7u6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-tfwlmykdj72u2u76qa4bmq7azau5f7u6
  Stage: 0.99s.  Autoreconf: 0.00s.  Configure: 39.88s.  Build: 1m 2.67s.  Install: 5.21s.  Post-install: 0.07s.  Total: 1m 48.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-tfwlmykdj72u2u76qa4bmq7azau5f7u6
==> Installing cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx [44/66]
==> No binary for cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
  Stage: 1.01s.  Bootstrap: 1m 9.09s.  Build: 1m 3.28s.  Install: 1.61s.  Post-install: 0.39s.  Total: 2m 15.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
==> Installing openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex [45/66]
==> No binary for openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.5p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
  Stage: 1.34s.  Autoreconf: 0.00s.  Configure: 51.94s.  Build: 3.07s.  Install: 0.64s.  Post-install: 0.05s.  Total: 57.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
==> Installing mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx [46/66]
==> No binary for mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx
  Stage: 0.83s.  Autoreconf: 9.77s.  Configure: 14.92s.  Build: 5.53s.  Install: 0.54s.  Post-install: 0.05s.  Total: 31.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx
==> Installing eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh [47/66]
==> No binary for eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh
  Stage: 0.87s.  Cmake: 9.19s.  Build: 0.19s.  Install: 0.37s.  Post-install: 0.10s.  Total: 10.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh
==> Installing libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo [48/66]
==> No binary for libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
  Stage: 0.35s.  Cmake: 0.78s.  Build: 0.86s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
==> Installing snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax [49/66]
==> No binary for snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
  Stage: 0.30s.  Cmake: 3.86s.  Build: 1.22s.  Install: 0.08s.  Post-install: 0.04s.  Total: 5.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
==> Installing metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn [50/66]
==> No binary for metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn
  Stage: 0.45s.  Cmake: 0.98s.  Build: 1.58s.  Install: 0.18s.  Post-install: 0.04s.  Total: 3.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn
==> Installing netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu [51/66]
==> No binary for netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
  Stage: 1.00s.  Cmake: 7.48s.  Build: 32.17s.  Install: 0.98s.  Post-install: 0.06s.  Total: 41.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
==> Installing openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh [52/66]
==> No binary for openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh
  Stage: 3.14s.  Autoreconf: 0.00s.  Configure: 3m 34.18s.  Build: 3m 19.84s.  Install: 26.04s.  Post-install: 0.13s.  Total: 7m 23.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh
==> Installing c-blosc-1.21.4-wyywydmxivuuao7n7ve37cwds4z2xfmg [53/66]
==> No binary for c-blosc-1.21.4-wyywydmxivuuao7n7ve37cwds4z2xfmg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e7/e72bd03827b8564bbb3dc3ea0d0e689b4863871ce3861d946f2efd7a186ecf3e.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.4-wyywydmxivuuao7n7ve37cwds4z2xfmg
  Stage: 0.41s.  Cmake: 0.51s.  Build: 0.87s.  Install: 0.12s.  Post-install: 0.04s.  Total: 2.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-wyywydmxivuuao7n7ve37cwds4z2xfmg
==> Installing suite-sparse-5.13.0-nkvpv65adxhqq5ff7mrpfnvy5d6yssv5 [54/66]
==> No binary for suite-sparse-5.13.0-nkvpv65adxhqq5ff7mrpfnvy5d6yssv5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-nkvpv65adxhqq5ff7mrpfnvy5d6yssv5
  Stage: 2.09s.  Install: 18.40s.  Post-install: 0.06s.  Total: 20.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-nkvpv65adxhqq5ff7mrpfnvy5d6yssv5
==> Installing superlu-5.3.0-7yetyhcqmewl4umoawsff6427cp34duj [55/66]
==> No binary for superlu-5.3.0-7yetyhcqmewl4umoawsff6427cp34duj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-7yetyhcqmewl4umoawsff6427cp34duj
  Stage: 0.38s.  Cmake: 1.13s.  Build: 1.48s.  Install: 0.18s.  Post-install: 0.04s.  Total: 3.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-7yetyhcqmewl4umoawsff6427cp34duj
==> Installing parmetis-4.0.3-rsvnku5twk66wvd553fa3cze4sidn6ss [56/66]
==> No binary for parmetis-4.0.3-rsvnku5twk66wvd553fa3cze4sidn6ss found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-rsvnku5twk66wvd553fa3cze4sidn6ss
  Stage: 0.48s.  Cmake: 0.70s.  Build: 1.54s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-rsvnku5twk66wvd553fa3cze4sidn6ss
==> Installing hdf5-1.14.2-4266ppdbmptqunheym6sas6wyifpe4rc [57/66]
==> No binary for hdf5-1.14.2-4266ppdbmptqunheym6sas6wyifpe4rc found: installing from source
==> Fetching https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.14/hdf5-1.14.2/src/hdf5-1.14.2.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.2-4266ppdbmptqunheym6sas6wyifpe4rc
  Stage: 13.85s.  Cmake: 21.02s.  Build: 22.41s.  Install: 0.68s.  Post-install: 0.17s.  Total: 58.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-4266ppdbmptqunheym6sas6wyifpe4rc
==> Installing parallel-netcdf-1.12.3-paucege2xguqn7nxp6aq5oedfco7rv56 [58/66]
==> No binary for parallel-netcdf-1.12.3-paucege2xguqn7nxp6aq5oedfco7rv56 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-paucege2xguqn7nxp6aq5oedfco7rv56
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 31.33s.  Build: 33.39s.  Install: 1.60s.  Post-install: 0.11s.  Total: 1m 7.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-paucege2xguqn7nxp6aq5oedfco7rv56
==> Installing arpack-ng-3.8.0-vhmdkaz2ojeumoh4vgvgtip2i5utwhsk [59/66]
==> No binary for arpack-ng-3.8.0-vhmdkaz2ojeumoh4vgvgtip2i5utwhsk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-vhmdkaz2ojeumoh4vgvgtip2i5utwhsk
  Stage: 0.52s.  Cmake: 7.94s.  Build: 3.70s.  Install: 0.18s.  Post-install: 0.05s.  Total: 12.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-vhmdkaz2ojeumoh4vgvgtip2i5utwhsk
==> Installing superlu-dist-8.1.2-prl224252eqeu7qekmlqpcg3fzp4bd3v [60/66]
==> No binary for superlu-dist-8.1.2-prl224252eqeu7qekmlqpcg3fzp4bd3v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b16c442bb01ea8b298c0aab9a2584aa4615d09786aac968cb2f3118c058206b.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.1.2-prl224252eqeu7qekmlqpcg3fzp4bd3v
  Stage: 0.88s.  Cmake: 9.41s.  Build: 9.28s.  Install: 0.32s.  Post-install: 0.07s.  Total: 20.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-prl224252eqeu7qekmlqpcg3fzp4bd3v
==> Installing matio-1.5.17-iscz72glbmqi5dnqqthipyll7m3us3zn [61/66]
==> No binary for matio-1.5.17-iscz72glbmqi5dnqqthipyll7m3us3zn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-iscz72glbmqi5dnqqthipyll7m3us3zn
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 9.64s.  Build: 15.59s.  Install: 0.35s.  Post-install: 0.10s.  Total: 26.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-iscz72glbmqi5dnqqthipyll7m3us3zn
==> Installing cgns-4.4.0-7n5ohextcbphmcsi4rviiofsyrbdymrk [62/66]
==> No binary for cgns-4.4.0-7n5ohextcbphmcsi4rviiofsyrbdymrk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-7n5ohextcbphmcsi4rviiofsyrbdymrk
  Stage: 0.71s.  Cmake: 2.47s.  Build: 26.58s.  Install: 0.29s.  Post-install: 0.05s.  Total: 30.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-7n5ohextcbphmcsi4rviiofsyrbdymrk
==> Installing netcdf-c-4.9.2-cxuqax7jvbwv6ff7qmnebe6oilsacrro [63/66]
==> No binary for netcdf-c-4.9.2-cxuqax7jvbwv6ff7qmnebe6oilsacrro found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-cxuqax7jvbwv6ff7qmnebe6oilsacrro
  Stage: 1.42s.  Autoreconf: 0.00s.  Configure: 29.03s.  Build: 15.12s.  Install: 1.95s.  Post-install: 0.06s.  Total: 47.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cxuqax7jvbwv6ff7qmnebe6oilsacrro
==> Installing armadillo-9.800.3-vwvbnxnfe4zhmqyykmmulnulnhy6dzzq [64/66]
==> No binary for armadillo-9.800.3-vwvbnxnfe4zhmqyykmmulnulnhy6dzzq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-vwvbnxnfe4zhmqyykmmulnulnhy6dzzq
  Stage: 0.74s.  Cmake: 0.67s.  Build: 0.67s.  Install: 0.14s.  Post-install: 0.10s.  Total: 2.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-vwvbnxnfe4zhmqyykmmulnulnhy6dzzq
==> Installing trilinos-14.0.0-zqchlivjur2f4eygiq7pcn2gjtdjty3w [65/66]
==> No binary for trilinos-14.0.0-zqchlivjur2f4eygiq7pcn2gjtdjty3w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-zqchlivjur2f4eygiq7pcn2gjtdjty3w
  Stage: 15.39s.  Cmake: 21.29s.  Build: 10m 44.97s.  Install: 3.60s.  Post-install: 1.11s.  Total: 11m 26.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-zqchlivjur2f4eygiq7pcn2gjtdjty3w
==> Installing moris-main-ylwg77ju7gxskmslge3r2jqfsr5oohrg [66/66]
==> No binary for moris-main-ylwg77ju7gxskmslge3r2jqfsr5oohrg found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-ylwg77ju7gxskmslge3r2jqfsr5oohrg
  Stage: 0.00s.  Cmake: 6.57s.  Build: 4m 32.35s.  Install: 5.68s.  Post-install: 3.10s.  Total: 4m 47.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-ylwg77ju7gxskmslge3r2jqfsr5oohrg
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
==> Installing re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o [7/78]
==> No binary for re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
  Stage: 0.48s.  Configure: 8.11s.  Build: 6.72s.  Install: 0.18s.  Post-install: 0.07s.  Total: 15.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk
==> Installing pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 [16/78]
==> No binary for pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 7.21s.  Build: 12.71s.  Install: 0.95s.  Post-install: 0.07s.  Total: 21.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
==> Installing libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih [17/78]
==> No binary for libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 9.15s.  Build: 1.28s.  Install: 0.48s.  Post-install: 0.04s.  Total: 11.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq
==> Installing numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp [19/78]
==> No binary for numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 8.03s.  Build: 0.19s.  Install: 1.11s.  Post-install: 0.04s.  Total: 9.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
==> Installing libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv [20/78]
==> No binary for libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 6.65s.  Build: 0.77s.  Install: 0.32s.  Post-install: 0.06s.  Total: 8.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-nwellgpjfcvdsve3oj6imkaz32o3c3od
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
==> Installing sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2 [33/78]
==> No binary for sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2 found: installing from source
==> Fetching https://www.sqlite.org/2023/sqlite-autoconf-3430200.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
  Stage: 1.09s.  Autoreconf: 0.00s.  Configure: 6.31s.  Build: 1m 0.42s.  Install: 0.30s.  Post-install: 0.06s.  Total: 1m 8.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-7yetyhcqmewl4umoawsff6427cp34duj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx
==> Installing libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf [36/78]
==> No binary for libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 10.14s.  Build: 1.22s.  Install: 0.55s.  Post-install: 0.06s.  Total: 12.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-wyywydmxivuuao7n7ve37cwds4z2xfmg
==> Installing util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr [38/78]
==> No binary for util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 27.35s.  Build: 0.85s.  Install: 0.70s.  Post-install: 0.05s.  Total: 29.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
==> Installing Tpmumps-3.0.4-7tuegwnd76f3o2bf6v2jumgvqc4qpt35 [39/78]
==> No binary for Tpmumps-3.0.4-7tuegwnd76f3o2bf6v2jumgvqc4qpt35 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-7tuegwnd76f3o2bf6v2jumgvqc4qpt35
  Stage: 1.19s.  Autoreconf: 0.90s.  Configure: 7.63s.  Build: 13.68s.  Install: 0.26s.  Post-install: 0.04s.  Total: 23.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-7tuegwnd76f3o2bf6v2jumgvqc4qpt35
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
==> Installing swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4 [41/78]
==> No binary for swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4
  Stage: 1.21s.  Autoreconf: 0.00s.  Configure: 12.60s.  Build: 4.20s.  Install: 7.70s.  Post-install: 0.12s.  Total: 25.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-nkvpv65adxhqq5ff7mrpfnvy5d6yssv5
==> Installing expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq [45/78]
==> No binary for expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 8.92s.  Build: 5.02s.  Install: 0.53s.  Post-install: 0.06s.  Total: 14.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
==> Installing ipopt-3.14.5-hfjcky7ppvhoq4gshf75lr2p73osrmro [46/78]
==> No binary for ipopt-3.14.5-hfjcky7ppvhoq4gshf75lr2p73osrmro found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-hfjcky7ppvhoq4gshf75lr2p73osrmro
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 13.99s.  Build: 1m 46.71s.  Install: 0.96s.  Post-install: 0.05s.  Total: 2m 2.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfjcky7ppvhoq4gshf75lr2p73osrmro
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
==> Installing googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6 [50/78]
==> No binary for googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6
  Stage: 0.59s.  Cmake: 1.14s.  Build: 8.68s.  Install: 0.15s.  Post-install: 0.04s.  Total: 10.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-tfwlmykdj72u2u76qa4bmq7azau5f7u6
==> Installing python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7 [52/78]
==> No binary for python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7 found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.6/Python-3.11.6.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
  Stage: 1.55s.  Configure: 1m 1.09s.  Build: 18.90s.  Install: 10.47s.  Post-install: 1.06s.  Total: 1m 33.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
==> Installing esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir [54/78]
==> No binary for esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir
  Stage: 12.30s.  Install: 0.41s.  Post-install: 0.85s.  Total: 13.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir
==> Installing ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e [55/78]
==> No binary for ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e
  Stage: 0.31s.  Configure: 20.11s.  Install: 0.01s.  Post-install: 0.05s.  Total: 20.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e
==> Installing py-pip-23.1.2-vqkob6rzllzei4ftu63adj5f2zmatwgj [56/78]
==> No binary for py-pip-23.1.2-vqkob6rzllzei4ftu63adj5f2zmatwgj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-vqkob6rzllzei4ftu63adj5f2zmatwgj
  Stage: 0.29s.  Install: 2.21s.  Post-install: 0.15s.  Total: 2.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-vqkob6rzllzei4ftu63adj5f2zmatwgj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
==> Installing py-wheel-0.41.2-nriafziyajetxawwzeaj3agric2rpv77 [58/78]
==> No binary for py-wheel-0.41.2-nriafziyajetxawwzeaj3agric2rpv77 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-nriafziyajetxawwzeaj3agric2rpv77
  Stage: 0.79s.  Install: 0.48s.  Post-install: 0.05s.  Total: 1.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-nriafziyajetxawwzeaj3agric2rpv77
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh
==> Installing py-flit-core-3.9.0-cmo3dxrszjmvyqvfr2x2evhtom5vdydz [60/78]
==> No binary for py-flit-core-3.9.0-cmo3dxrszjmvyqvfr2x2evhtom5vdydz found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/f/flit-core/flit_core-3.9.0.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-cmo3dxrszjmvyqvfr2x2evhtom5vdydz
  Stage: 0.64s.  Install: 0.73s.  Post-install: 0.06s.  Total: 1.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-cmo3dxrszjmvyqvfr2x2evhtom5vdydz
==> Installing py-setuptools-68.0.0-6i2njzusjk35ihfqpzqwegsqy66hdvv5 [61/78]
==> No binary for py-setuptools-68.0.0-6i2njzusjk35ihfqpzqwegsqy66hdvv5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/s/setuptools/setuptools-68.0.0.tar.gz
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-6i2njzusjk35ihfqpzqwegsqy66hdvv5
  Stage: 0.95s.  Install: 1.49s.  Post-install: 0.13s.  Total: 2.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-6i2njzusjk35ihfqpzqwegsqy66hdvv5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-rsvnku5twk66wvd553fa3cze4sidn6ss
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-vhmdkaz2ojeumoh4vgvgtip2i5utwhsk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-4266ppdbmptqunheym6sas6wyifpe4rc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-paucege2xguqn7nxp6aq5oedfco7rv56
==> Installing py-packaging-23.1-szlhrbiorpbt3ldox2455ejzpadlsp3o [66/78]
==> No binary for py-packaging-23.1-szlhrbiorpbt3ldox2455ejzpadlsp3o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-szlhrbiorpbt3ldox2455ejzpadlsp3o
  Stage: 0.21s.  Install: 0.69s.  Post-install: 0.06s.  Total: 1.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-szlhrbiorpbt3ldox2455ejzpadlsp3o
==> Installing py-cython-3.0.4-kv7rbbnmrovezqda2l6qov4zfas2y2ra [67/78]
==> No binary for py-cython-3.0.4-kv7rbbnmrovezqda2l6qov4zfas2y2ra found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.4.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-kv7rbbnmrovezqda2l6qov4zfas2y2ra
  Stage: 0.86s.  Install: 2m 34.45s.  Post-install: 0.17s.  Total: 2m 35.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-kv7rbbnmrovezqda2l6qov4zfas2y2ra
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-prl224252eqeu7qekmlqpcg3fzp4bd3v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-vwvbnxnfe4zhmqyykmmulnulnhy6dzzq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-iscz72glbmqi5dnqqthipyll7m3us3zn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-7n5ohextcbphmcsi4rviiofsyrbdymrk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cxuqax7jvbwv6ff7qmnebe6oilsacrro
==> Installing py-pyproject-metadata-0.7.1-oyglxgln4ewmh44tsesatmwlt22v4wes [73/78]
==> No binary for py-pyproject-metadata-0.7.1-oyglxgln4ewmh44tsesatmwlt22v4wes found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-oyglxgln4ewmh44tsesatmwlt22v4wes
  Stage: 0.29s.  Install: 0.78s.  Post-install: 0.04s.  Total: 1.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-oyglxgln4ewmh44tsesatmwlt22v4wes
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-zqchlivjur2f4eygiq7pcn2gjtdjty3w
==> Installing py-numpy-1.26.1-d43djnoztic2hwk2keq4r7rvlmf6uns5 [75/78]
==> No binary for py-numpy-1.26.1-d43djnoztic2hwk2keq4r7rvlmf6uns5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.1-d43djnoztic2hwk2keq4r7rvlmf6uns5
  Stage: 1.24s.  Install: 51.28s.  Post-install: 0.23s.  Total: 52.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.1-d43djnoztic2hwk2keq4r7rvlmf6uns5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-ylwg77ju7gxskmslge3r2jqfsr5oohrg
==> Installing nlopt-2.7.0-6slpkzhi5zsbzh2gn2sdxlkaxwphd5nd [77/78]
==> No binary for nlopt-2.7.0-6slpkzhi5zsbzh2gn2sdxlkaxwphd5nd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-6slpkzhi5zsbzh2gn2sdxlkaxwphd5nd
  Stage: 0.66s.  Cmake: 5.50s.  Build: 5.05s.  Install: 0.18s.  Post-install: 0.05s.  Total: 11.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-6slpkzhi5zsbzh2gn2sdxlkaxwphd5nd
==> Installing platoengine-develop-g7ysgdqj5sdkj6wfdf6hrgorn5sp2icl [78/78]
==> No binary for platoengine-develop-g7ysgdqj5sdkj6wfdf6hrgorn5sp2icl found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-g7ysgdqj5sdkj6wfdf6hrgorn5sp2icl
  Stage: 0.00s.  Cmake: 7.69s.  Build: 1m 43.10s.  Install: 0.92s.  Post-install: 0.56s.  Total: 1m 52.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-g7ysgdqj5sdkj6wfdf6hrgorn5sp2icl
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-nwellgpjfcvdsve3oj6imkaz32o3c3od
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-7yetyhcqmewl4umoawsff6427cp34duj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-7tuegwnd76f3o2bf6v2jumgvqc4qpt35
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-wyywydmxivuuao7n7ve37cwds4z2xfmg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-nkvpv65adxhqq5ff7mrpfnvy5d6yssv5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfjcky7ppvhoq4gshf75lr2p73osrmro
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
==> Installing arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc [50/71]
==> No binary for arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc
  Stage: 0.62s.  Cmake: 0.33s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-tfwlmykdj72u2u76qa4bmq7azau5f7u6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.1-d43djnoztic2hwk2keq4r7rvlmf6uns5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-6slpkzhi5zsbzh2gn2sdxlkaxwphd5nd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-vhmdkaz2ojeumoh4vgvgtip2i5utwhsk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-4266ppdbmptqunheym6sas6wyifpe4rc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-paucege2xguqn7nxp6aq5oedfco7rv56
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-rsvnku5twk66wvd553fa3cze4sidn6ss
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-vwvbnxnfe4zhmqyykmmulnulnhy6dzzq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-iscz72glbmqi5dnqqthipyll7m3us3zn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-7n5ohextcbphmcsi4rviiofsyrbdymrk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cxuqax7jvbwv6ff7qmnebe6oilsacrro
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-prl224252eqeu7qekmlqpcg3fzp4bd3v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-zqchlivjur2f4eygiq7pcn2gjtdjty3w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-ylwg77ju7gxskmslge3r2jqfsr5oohrg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-g7ysgdqj5sdkj6wfdf6hrgorn5sp2icl
==> Installing platoanalyze-develop-y4jptjofvar4buxmrn3i3mrs7l22cual [71/71]
==> No binary for platoanalyze-develop-y4jptjofvar4buxmrn3i3mrs7l22cual found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-y4jptjofvar4buxmrn3i3mrs7l22cual
  Stage: 0.00s.  Cmake: 3.73s.  Build: 7m 2.68s.  Install: 0.76s.  Post-install: 0.29s.  Total: 7m 7.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-y4jptjofvar4buxmrn3i3mrs7l22cual
==> Updating view at /projects/NT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-g7ysgdq
Test project /projects/NT_Morph/engine/spack-build-g7ysgdq
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.19 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.95 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.24 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   56.23 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    1.42 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed   10.82 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  769.16 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.66 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed  177.80 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    9.34 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed  142.21 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  245.02 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    9.87 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed  648.24 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  1165.11 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  1165.22 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.49 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.58 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.54 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    1.56 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   47.95 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  2132.90 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  2135.10 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    6.95 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed  151.51 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.30 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 2981.79 sec*proc (4 tests)
medium    = 3261.30 sec*proc (8 tests)
small     =  27.56 sec*proc (7 tests)

Total Test time (real) = 8888.42 sec

The following tests FAILED:
	  6 - PlatoXTK_UnitTester (Failed)
	 15 - Analyze_DisplacementCriterion_MMA (Failed)
	 18 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 19 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 20 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 21 - Analyze_Uncertain_Load_OC (Failed)
	 23 - Analyze_Tmech_Opt_MMA (Failed)
	 24 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 26 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 27 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-g7ysgdq/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-y4jptjo
Test project /projects/NT_Morph/analyze/spack-build-y4jptjo
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.29 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................   Passed    0.27 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................   Passed    0.28 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................   Passed    0.30 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.25 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.24 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.18 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................   Passed    0.26 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................   Passed    0.27 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................   Passed    0.26 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.17 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.18 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.24 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................   Passed    0.29 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................   Passed    0.29 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................   Passed    0.30 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................   Passed    0.27 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................   Passed    0.31 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................   Passed    0.27 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................   Passed    0.25 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................   Passed    0.26 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................   Passed    0.32 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............   Passed    0.29 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................   Passed    0.27 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.31 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........   Passed    0.26 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...   Passed    0.28 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................   Passed    0.35 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.24 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   10.57 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

94% tests passed, 2 tests failed out of 31

Total Test time (real) =  20.35 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	 30 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/analyze/spack-build-y4jptjo/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building plain Plato!
Cloning into 'spack'...
Cloning into 'engine'...
Updating files:  90% (1195/1318)Updating files:  91% (1200/1318)Updating files:  92% (1213/1318)Updating files:  93% (1226/1318)Updating files:  94% (1239/1318)Updating files:  95% (1253/1318)Updating files:  96% (1266/1318)Updating files:  97% (1279/1318)Updating files:  98% (1292/1318)Updating files:  99% (1305/1318)Updating files: 100% (1318/1318)Updating files: 100% (1318/1318), done.
Cloning into 'analyze'...
==> Created environment in /projects/MFNT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/MFNT_Morph
==> gcc@9.5.0 has been removed
==> gcc@12.3.0 has been removed
==> Added repo with namespace 'plato'.
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^cmake@3.26.3 ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing ^trilinos~mumps to environment /projects/MFNT_Morph
==> Configuring spec platoengine@=develop for development at path engine
==> Configuring spec platoanalyze@=develop for development at path analyze
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^cmake@3.26.3 ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing ^trilinos~mumps
 -   l3ftrls  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/MFNT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   lkuzndi      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   l2fyfud      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   2qztoyd          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   6ils3gr              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ukvyih4          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fi6cnsa          ^zlib-ng@2.1.4%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s5s4tct      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4sjzepp      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uic5a33      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   n436g5l      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/MFNT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   w5wc5pr          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   hfjcky7          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7tuegwn              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6slpkzh          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   rdaommj              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t6kdwls                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x4j4fsb          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nsqkkny          ^openmpi@4.1.6%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   n5fvgjj              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   wfemchh                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   dwkvh7o                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   udhkozf                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nk5higg              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7qdqhat                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fxbfxwh                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   alkcvth                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   vajisge                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rftqcvj              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   636vszt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   ssrpr5b              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nwellgp                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d43djno          ^py-numpy@1.26.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   mxy2olj              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   26f4n3s                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   kv7rbbn              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   6i2njzu                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   vqkob6r              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   oyglxgl              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   szlhrbi                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   cmo3dxr                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   nriafzi              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ufeekpu      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   66bkjih          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   juspylc              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gmasvbw          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   a474bb7              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aqkjrth                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gg2cme7          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   p7geomf          ^gettext@0.22.3%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ay7liyd              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   bok6om7              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3e6ko2m              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   ybitmb7                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   zsb5u3n          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pgrvqnc          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   6vzkerd          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   e64dtre          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nbazdse          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   ovbmxor          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6do4n5r          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l34wpok          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   5h4dcmc      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   plt64pc          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   m6jxhh5              ^hdf5@1.14.2%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ehbhwdw          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   fys7dwx              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e6r7653                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   sftz7q3          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vr2nn4u          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   3wlywk2          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   wyywydm              ^c-blosc@1.21.4%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   g4pbk2s                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   d25vugc                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7vvgsth              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   a23kgap              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   unm6fai          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w5horug              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   7pp6n3u                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jg4erjg          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   makf4ow          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs [1/83]
==> No binary for gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
  Stage: 1.01s.  Install: 18.18s.  Post-install: 0.04s.  Total: 19.26s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/83]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.69s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.75s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf [3/83]
==> No binary for boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.83.0/source/boost_1_83_0.tar.bz2
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
  Stage: 20.29s.  Install: 44.81s.  Post-install: 1.78s.  Total: 1m 6.91s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
==> Installing re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o [4/83]
==> No binary for re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
  Stage: 0.65s.  Configure: 8.06s.  Build: 6.72s.  Install: 0.18s.  Post-install: 0.07s.  Total: 15.73s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
==> Installing lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u [5/83]
==> No binary for lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
  Stage: 0.59s.  Edit: 0.00s.  Build: 1.44s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.26s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
==> Installing numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp [6/83]
==> No binary for numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 8.01s.  Build: 0.20s.  Install: 1.12s.  Post-install: 0.04s.  Total: 9.74s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
==> Installing zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd [7/83]
==> No binary for zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.4.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
  Stage: 1.99s.  Autoreconf: 0.00s.  Configure: 4.80s.  Build: 0.99s.  Install: 0.12s.  Post-install: 0.04s.  Total: 8.01s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
==> Installing libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw [8/83]
==> No binary for libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 7.59s.  Build: 0.83s.  Install: 0.21s.  Post-install: 0.05s.  Total: 9.11s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
==> Installing pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd [9/83]
==> No binary for pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 5.01s.  Build: 1.29s.  Install: 0.42s.  Post-install: 0.04s.  Total: 7.20s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
==> Installing zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb [10/83]
==> No binary for zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
  Stage: 0.36s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.15s.  Post-install: 0.04s.  Total: 13.60s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
==> Installing zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf [11/83]
==> No binary for zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
  Stage: 1.15s.  Edit: 0.69s.  Build: 0.52s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.59s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
==> Installing xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct [12/83]
==> No binary for xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 12.58s.  Build: 3.59s.  Install: 2.37s.  Post-install: 0.06s.  Total: 19.23s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
==> Installing berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi [13/83]
==> No binary for berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi
  Stage: 1.32s.  Autoreconf: 0.00s.  Configure: 22.27s.  Build: 5.60s.  Install: 0.83s.  Post-install: 0.05s.  Total: 30.13s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi
==> Installing libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv [14/83]
==> No binary for libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 6.66s.  Build: 0.69s.  Install: 0.33s.  Post-install: 0.04s.  Total: 8.36s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
==> Installing findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr [15/83]
==> No binary for findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 1m 0.19s.  Build: 3.44s.  Install: 1.83s.  Post-install: 0.05s.  Total: 1m 6.14s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
==> Installing libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn [16/83]
==> No binary for libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 22.04s.  Build: 7.86s.  Install: 1.30s.  Post-install: 0.06s.  Total: 32.15s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
==> Installing util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo [17/83]
==> No binary for util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 2.16s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
==> Installing libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih [18/83]
==> No binary for libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 9.07s.  Build: 1.26s.  Install: 0.45s.  Post-install: 0.04s.  Total: 11.33s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
==> Installing pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 [19/83]
==> No binary for pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 6.88s.  Build: 12.60s.  Install: 0.99s.  Post-install: 0.07s.  Total: 21.31s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
==> Installing pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa [20/83]
==> No binary for pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
  Stage: 0.34s.  Edit: 0.00s.  Build: 1.20s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.63s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
==> Installing util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr [21/83]
==> No binary for util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 27.51s.  Build: 0.88s.  Install: 0.69s.  Post-install: 0.05s.  Total: 30.00s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
==> Installing ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel [22/83]
==> No binary for ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 39.22s.  Build: 14.45s.  Install: 6.69s.  Post-install: 0.34s.  Total: 1m 1.78s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
==> Installing nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e [23/83]
==> No binary for nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.57.0/nghttp2-1.57.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
  Stage: 1.45s.  Autoreconf: 0.00s.  Configure: 15.43s.  Build: 3.03s.  Install: 0.58s.  Post-install: 0.04s.  Total: 20.60s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
==> Installing libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf [24/83]
==> No binary for libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 10.14s.  Build: 1.28s.  Install: 0.53s.  Post-install: 0.06s.  Total: 12.37s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
==> Installing diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb [25/83]
==> No binary for diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 40.68s.  Build: 1.77s.  Install: 0.96s.  Post-install: 0.05s.  Total: 44.09s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
==> Installing libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i [26/83]
==> No binary for libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-bok6om7setq5bog2242khihxgylh6x5i/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i
  Stage: 1.42s.  Autoreconf: 0.00s.  Configure: 9.33s.  Build: 5.11s.  Install: 0.52s.  Post-install: 0.06s.  Total: 16.52s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i
==> Installing swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4 [27/83]
==> No binary for swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 12.68s.  Build: 4.13s.  Install: 7.72s.  Post-install: 0.12s.  Total: 25.26s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4
==> Installing libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui [28/83]
==> No binary for libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 10.77s.  Build: 1.94s.  Install: 0.37s.  Post-install: 0.04s.  Total: 13.46s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
==> Installing readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 [29/83]
==> No binary for readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
  Stage: 1.31s.  Autoreconf: 0.00s.  Configure: 9.98s.  Build: 1.14s.  Install: 0.20s.  Post-install: 0.06s.  Total: 12.76s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
==> Installing expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq [30/83]
==> No binary for expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 8.95s.  Build: 4.91s.  Install: 0.51s.  Post-install: 0.04s.  Total: 14.87s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
==> Installing bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk [31/83]
==> No binary for bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
  Stage: 0.29s.  Install: 1.93s.  Post-install: 0.04s.  Total: 2.29s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
==> Installing m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5 [32/83]
==> No binary for m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 52.17s.  Build: 3.48s.  Install: 0.90s.  Post-install: 0.05s.  Total: 57.25s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5
==> Installing gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo [33/83]
==> No binary for gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 8.62s.  Build: 2.16s.  Install: 1.03s.  Post-install: 0.04s.  Total: 12.27s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
==> Installing sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2 [34/83]
==> No binary for sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2 found: installing from source
==> Fetching https://www.sqlite.org/2023/sqlite-autoconf-3430200.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
  Stage: 1.11s.  Autoreconf: 0.00s.  Configure: 6.41s.  Build: 1m 0.13s.  Install: 0.34s.  Post-install: 0.06s.  Total: 1m 8.12s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
==> Installing tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g [35/83]
==> No binary for tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 48.35s.  Build: 3.83s.  Install: 0.87s.  Post-install: 0.07s.  Total: 53.77s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
==> Installing libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac [36/83]
==> No binary for libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 11.85s.  Build: 1.53s.  Install: 0.82s.  Post-install: 0.04s.  Total: 14.79s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
==> Installing perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm [37/83]
==> No binary for perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-rftqcvjfm4ni76etgevbtybydr2j5xtm/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm/spack-src/cpanm/cpanm
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm
  Stage: 1.28s.  Configure: 1m 13.07s.  Build: 25.11s.  Install: 15.32s.  Post-install: 0.36s.  Total: 1m 55.22s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm
==> Installing gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t [38/83]
==> No binary for gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.3.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
  Stage: 2.95s.  Autoreconf: 0.00s.  Configure: 2m 45.66s.  Build: 1m 56.14s.  Install: 27.23s.  Post-install: 0.29s.  Total: 5m 12.35s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
==> Installing libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf [39/83]
==> No binary for libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 8.00s.  Build: 1.16s.  Install: 0.35s.  Post-install: 0.04s.  Total: 10.07s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
==> Installing autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw [40/83]
==> No binary for autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/95/954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/77/7793209b33013dc0f81208718c68440c5aae80e7a1c4b8d336e382525af791a7
==> Fetching https://mirror.spack.io/_source-cache/archive/35/35c449281546376449766f92d49fc121ca50e330e60fefcfc9be2af3253082c2
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a49dd5bac3b62daa0ff688ab4d508d71dbd2f4f8d7e2a02321926346161bf3ee
==> Applied patch http://mirrors.mit.edu/gentoo-portage/sys-devel/autoconf/files/autoconf-2.69-fix-libtool-test.patch
==> Applied patch http://mirrors.mit.edu/gentoo-portage/sys-devel/autoconf/files/autoconf-2.69-perl-5.26.patch
==> Applied patch http://mirrors.mit.edu/gentoo-portage/sys-devel/autoconf/files/autoconf-2.69-perl-5.26-2.patch
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw
  Stage: 1.46s.  Autoreconf: 0.00s.  Configure: 2.27s.  Build: 1.24s.  Install: 0.55s.  Post-install: 0.05s.  Total: 5.67s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw
==> Installing libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf [41/83]
==> No binary for libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 9.49s.  Build: 1.92s.  Install: 0.32s.  Post-install: 0.04s.  Total: 12.20s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
==> Installing openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2 [42/83]
==> No binary for openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.1.3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
  Stage: 1.95s.  Install: 29.18s.  Post-install: 0.07s.  Total: 31.27s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
==> Installing bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt [43/83]
==> No binary for bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 43.25s.  Build: 1.95s.  Install: 1.69s.  Post-install: 0.07s.  Total: 47.74s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt
==> Installing hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass [44/83]
==> No binary for hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 23.10s.  Build: 6.03s.  Install: 1.40s.  Post-install: 0.11s.  Total: 31.21s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
==> Installing automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu [45/83]
==> No binary for automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 3.54s.  Build: 0.42s.  Install: 0.28s.  Post-install: 0.05s.  Total: 4.91s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu
==> Installing python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7 [46/83]
==> No binary for python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7 found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.6/Python-3.11.6.tgz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
  Stage: 1.59s.  Configure: 1m 1.02s.  Build: 18.90s.  Install: 10.28s.  Post-install: 1.05s.  Total: 1m 32.95s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
==> Installing libevent-2.1.12-nwellgpjfcvdsve3oj6imkaz32o3c3od [47/83]
==> No binary for libevent-2.1.12-nwellgpjfcvdsve3oj6imkaz32o3c3od found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-nwellgpjfcvdsve3oj6imkaz32o3c3od
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 18.87s.  Build: 3.54s.  Install: 0.70s.  Post-install: 0.05s.  Total: 23.74s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-nwellgpjfcvdsve3oj6imkaz32o3c3od
==> Installing curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i [48/83]
==> No binary for curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.4.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
  Stage: 2.10s.  Autoreconf: 0.00s.  Configure: 35.61s.  Build: 6.71s.  Install: 1.06s.  Post-install: 0.09s.  Total: 45.66s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
==> Installing krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7 [49/83]
==> No binary for krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 28.00s.  Build: 17.23s.  Install: 2.27s.  Post-install: 0.07s.  Total: 48.31s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
==> Installing numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk [50/83]
==> No binary for numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk
  Stage: 0.48s.  Autoreconf: 4.69s.  Configure: 5.13s.  Build: 1.52s.  Install: 0.53s.  Post-install: 0.04s.  Total: 12.48s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk
==> Installing esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir [51/83]
==> No binary for esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir
  Stage: 1m 18.35s.  Install: 0.42s.  Post-install: 0.83s.  Total: 1m 19.70s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir
==> Installing py-pip-23.1.2-vqkob6rzllzei4ftu63adj5f2zmatwgj [52/83]
==> No binary for py-pip-23.1.2-vqkob6rzllzei4ftu63adj5f2zmatwgj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-vqkob6rzllzei4ftu63adj5f2zmatwgj
  Stage: 0.32s.  Install: 2.21s.  Post-install: 0.16s.  Total: 2.75s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-vqkob6rzllzei4ftu63adj5f2zmatwgj
==> Installing ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e [53/83]
==> No binary for ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e
  Stage: 0.35s.  Configure: 19.93s.  Install: 0.02s.  Post-install: 0.05s.  Total: 20.42s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e
==> Installing pmix-5.0.1-ssrpr5blunrw3fmmaouorzpwfwk365un [54/83]
==> No binary for pmix-5.0.1-ssrpr5blunrw3fmmaouorzpwfwk365un found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.1/pmix-5.0.1.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-ssrpr5blunrw3fmmaouorzpwfwk365un
  Stage: 2.41s.  Autoreconf: 0.00s.  Configure: 37.35s.  Build: 1m 5.02s.  Install: 6.56s.  Post-install: 0.10s.  Total: 1m 51.54s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-ssrpr5blunrw3fmmaouorzpwfwk365un
==> Installing cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx [55/83]
==> No binary for cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
  Stage: 2.01s.  Bootstrap: 1m 9.15s.  Build: 1m 2.92s.  Install: 1.57s.  Post-install: 0.39s.  Total: 2m 16.10s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
==> Installing openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex [56/83]
==> No binary for openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.5p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 52.09s.  Build: 3.07s.  Install: 0.39s.  Post-install: 0.06s.  Total: 57.01s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
==> Installing py-wheel-0.41.2-nriafziyajetxawwzeaj3agric2rpv77 [57/83]
==> No binary for py-wheel-0.41.2-nriafziyajetxawwzeaj3agric2rpv77 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-nriafziyajetxawwzeaj3agric2rpv77
  Stage: 0.66s.  Install: 0.49s.  Post-install: 0.04s.  Total: 1.27s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-nriafziyajetxawwzeaj3agric2rpv77
==> Installing snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax [58/83]
==> No binary for snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
  Stage: 0.28s.  Cmake: 3.79s.  Build: 1.18s.  Install: 0.08s.  Post-install: 0.04s.  Total: 5.48s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
==> Installing libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo [59/83]
==> No binary for libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
  Stage: 0.47s.  Cmake: 0.74s.  Build: 0.85s.  Install: 0.13s.  Post-install: 0.04s.  Total: 2.32s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
==> Installing googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6 [60/83]
==> No binary for googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6
  Stage: 0.30s.  Cmake: 1.11s.  Build: 8.65s.  Install: 0.16s.  Post-install: 0.04s.  Total: 10.35s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6
==> Installing metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn [61/83]
==> No binary for metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn
  Stage: 0.55s.  Cmake: 1.01s.  Build: 1.56s.  Install: 0.17s.  Post-install: 0.04s.  Total: 3.41s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn
==> Installing netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu [62/83]
==> No binary for netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
  Stage: 0.62s.  Cmake: 7.47s.  Build: 32.11s.  Install: 0.96s.  Post-install: 0.06s.  Total: 41.30s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
==> Installing arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc [63/83]
==> No binary for arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc
  Stage: 0.27s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 0.91s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc
==> Installing openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad [64/83]
==> No binary for openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.6.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad
  Stage: 3.12s.  Autoreconf: 0.00s.  Configure: 3m 33.47s.  Build: 3m 19.00s.  Install: 25.90s.  Post-install: 0.13s.  Total: 7m 21.86s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad
==> Installing py-flit-core-3.9.0-cmo3dxrszjmvyqvfr2x2evhtom5vdydz [65/83]
==> No binary for py-flit-core-3.9.0-cmo3dxrszjmvyqvfr2x2evhtom5vdydz found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/f/flit-core/flit_core-3.9.0.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-cmo3dxrszjmvyqvfr2x2evhtom5vdydz
  Stage: 0.69s.  Install: 0.65s.  Post-install: 0.06s.  Total: 1.50s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-cmo3dxrszjmvyqvfr2x2evhtom5vdydz
==> Installing py-setuptools-68.0.0-6i2njzusjk35ihfqpzqwegsqy66hdvv5 [66/83]
==> No binary for py-setuptools-68.0.0-6i2njzusjk35ihfqpzqwegsqy66hdvv5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/s/setuptools/setuptools-68.0.0.tar.gz
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-6i2njzusjk35ihfqpzqwegsqy66hdvv5
  Stage: 0.77s.  Install: 1.42s.  Post-install: 0.09s.  Total: 2.36s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-6i2njzusjk35ihfqpzqwegsqy66hdvv5
==> Installing c-blosc-1.21.4-wyywydmxivuuao7n7ve37cwds4z2xfmg [67/83]
==> No binary for c-blosc-1.21.4-wyywydmxivuuao7n7ve37cwds4z2xfmg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e7/e72bd03827b8564bbb3dc3ea0d0e689b4863871ce3861d946f2efd7a186ecf3e.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.4-wyywydmxivuuao7n7ve37cwds4z2xfmg
  Stage: 0.51s.  Cmake: 0.54s.  Build: 0.78s.  Install: 0.12s.  Post-install: 0.04s.  Total: 2.08s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-wyywydmxivuuao7n7ve37cwds4z2xfmg
==> Installing Tpmumps-3.0.4-7tuegwnd76f3o2bf6v2jumgvqc4qpt35 [68/83]
==> No binary for Tpmumps-3.0.4-7tuegwnd76f3o2bf6v2jumgvqc4qpt35 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-7tuegwnd76f3o2bf6v2jumgvqc4qpt35
  Stage: 1.21s.  Autoreconf: 0.42s.  Configure: 7.67s.  Build: 13.86s.  Install: 0.26s.  Post-install: 0.04s.  Total: 23.58s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-7tuegwnd76f3o2bf6v2jumgvqc4qpt35
==> Installing parallel-netcdf-1.12.3-unm6fai7wjbih4s2qkcksa7q4vfrfsxb [69/83]
==> No binary for parallel-netcdf-1.12.3-unm6fai7wjbih4s2qkcksa7q4vfrfsxb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-unm6fai7wjbih4s2qkcksa7q4vfrfsxb
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 31.46s.  Build: 33.53s.  Install: 1.59s.  Post-install: 0.07s.  Total: 1m 7.15s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-unm6fai7wjbih4s2qkcksa7q4vfrfsxb
==> Installing hdf5-1.14.2-m6jxhh5tmklr3fpy6g6xx7lhaond24zd [70/83]
==> No binary for hdf5-1.14.2-m6jxhh5tmklr3fpy6g6xx7lhaond24zd found: installing from source
==> Fetching https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.14/hdf5-1.14.2/src/hdf5-1.14.2.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.2-m6jxhh5tmklr3fpy6g6xx7lhaond24zd
  Stage: 14.06s.  Cmake: 21.22s.  Build: 22.43s.  Install: 0.67s.  Post-install: 0.17s.  Total: 58.67s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-m6jxhh5tmklr3fpy6g6xx7lhaond24zd
==> Installing parmetis-4.0.3-jg4erjgwwsr6rpjewvpfsaoz6rwzy4n6 [71/83]
==> No binary for parmetis-4.0.3-jg4erjgwwsr6rpjewvpfsaoz6rwzy4n6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-jg4erjgwwsr6rpjewvpfsaoz6rwzy4n6
  Stage: 0.62s.  Cmake: 0.74s.  Build: 1.53s.  Install: 0.14s.  Post-install: 0.05s.  Total: 3.24s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jg4erjgwwsr6rpjewvpfsaoz6rwzy4n6
==> Installing py-packaging-23.1-szlhrbiorpbt3ldox2455ejzpadlsp3o [72/83]
==> No binary for py-packaging-23.1-szlhrbiorpbt3ldox2455ejzpadlsp3o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-szlhrbiorpbt3ldox2455ejzpadlsp3o
  Stage: 0.26s.  Install: 0.59s.  Post-install: 0.04s.  Total: 0.98s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-szlhrbiorpbt3ldox2455ejzpadlsp3o
==> Installing py-cython-3.0.4-kv7rbbnmrovezqda2l6qov4zfas2y2ra [73/83]
==> No binary for py-cython-3.0.4-kv7rbbnmrovezqda2l6qov4zfas2y2ra found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.4.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-kv7rbbnmrovezqda2l6qov4zfas2y2ra
  Stage: 0.88s.  Install: 2m 34.49s.  Post-install: 0.17s.  Total: 2m 35.64s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-kv7rbbnmrovezqda2l6qov4zfas2y2ra
==> Installing ipopt-3.14.5-hfjcky7ppvhoq4gshf75lr2p73osrmro [74/83]
==> No binary for ipopt-3.14.5-hfjcky7ppvhoq4gshf75lr2p73osrmro found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-hfjcky7ppvhoq4gshf75lr2p73osrmro
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 13.98s.  Build: 1m 47.09s.  Install: 1.01s.  Post-install: 0.09s.  Total: 2m 2.65s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfjcky7ppvhoq4gshf75lr2p73osrmro
==> Installing matio-1.5.17-sftz7q3oua6plkfbzcwmfbycgvp3zwzw [75/83]
==> No binary for matio-1.5.17-sftz7q3oua6plkfbzcwmfbycgvp3zwzw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-sftz7q3oua6plkfbzcwmfbycgvp3zwzw
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 9.53s.  Build: 15.60s.  Install: 0.34s.  Post-install: 0.09s.  Total: 26.40s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-sftz7q3oua6plkfbzcwmfbycgvp3zwzw
==> Installing cgns-4.4.0-plt64pcvkjx5hu76rewqayyibcy3yfyv [76/83]
==> No binary for cgns-4.4.0-plt64pcvkjx5hu76rewqayyibcy3yfyv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-plt64pcvkjx5hu76rewqayyibcy3yfyv
  Stage: 0.41s.  Cmake: 2.52s.  Build: 26.83s.  Install: 0.29s.  Post-install: 0.05s.  Total: 30.29s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-plt64pcvkjx5hu76rewqayyibcy3yfyv
==> Installing netcdf-c-4.9.2-3wlywk26szvad52qmhcujoofojsojsde [77/83]
==> No binary for netcdf-c-4.9.2-3wlywk26szvad52qmhcujoofojsojsde found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-3wlywk26szvad52qmhcujoofojsojsde
  Stage: 2.69s.  Autoreconf: 0.00s.  Configure: 29.04s.  Build: 15.13s.  Install: 1.97s.  Post-install: 0.06s.  Total: 49.03s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-3wlywk26szvad52qmhcujoofojsojsde
==> Installing py-pyproject-metadata-0.7.1-oyglxgln4ewmh44tsesatmwlt22v4wes [78/83]
==> No binary for py-pyproject-metadata-0.7.1-oyglxgln4ewmh44tsesatmwlt22v4wes found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-oyglxgln4ewmh44tsesatmwlt22v4wes
  Stage: 0.19s.  Install: 0.78s.  Post-install: 0.04s.  Total: 1.13s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-oyglxgln4ewmh44tsesatmwlt22v4wes
==> Installing trilinos-14.0.0-5h4dcmc3t4cms2l5gv6yhc6li3ussbtq [79/83]
==> No binary for trilinos-14.0.0-5h4dcmc3t4cms2l5gv6yhc6li3ussbtq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-5h4dcmc3t4cms2l5gv6yhc6li3ussbtq
  Stage: 6.58s.  Cmake: 20.25s.  Build: 10m 42.74s.  Install: 3.60s.  Post-install: 1.01s.  Total: 11m 14.79s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-5h4dcmc3t4cms2l5gv6yhc6li3ussbtq
==> Installing py-numpy-1.26.1-d43djnoztic2hwk2keq4r7rvlmf6uns5 [80/83]
==> No binary for py-numpy-1.26.1-d43djnoztic2hwk2keq4r7rvlmf6uns5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.1.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.1-d43djnoztic2hwk2keq4r7rvlmf6uns5
  Stage: 1.44s.  Install: 51.54s.  Post-install: 0.23s.  Total: 53.32s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.1-d43djnoztic2hwk2keq4r7rvlmf6uns5
==> Installing nlopt-2.7.0-6slpkzhi5zsbzh2gn2sdxlkaxwphd5nd [81/83]
==> No binary for nlopt-2.7.0-6slpkzhi5zsbzh2gn2sdxlkaxwphd5nd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-6slpkzhi5zsbzh2gn2sdxlkaxwphd5nd
  Stage: 0.44s.  Cmake: 5.50s.  Build: 5.05s.  Install: 0.17s.  Post-install: 0.05s.  Total: 11.35s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-6slpkzhi5zsbzh2gn2sdxlkaxwphd5nd
==> Installing platoengine-develop-n436g5lt3777dtckxyf3xb3jltzwtkgw [82/83]
==> No binary for platoengine-develop-n436g5lt3777dtckxyf3xb3jltzwtkgw found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-n436g5lt3777dtckxyf3xb3jltzwtkgw
  Stage: 0.00s.  Cmake: 4.74s.  Build: 1m 27.92s.  Install: 0.60s.  Post-install: 0.20s.  Total: 1m 33.65s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-n436g5lt3777dtckxyf3xb3jltzwtkgw
==> Installing platoanalyze-develop-l3ftrls37uxivym6gaeccfaxq6wc2vpd [83/83]
==> No binary for platoanalyze-develop-l3ftrls37uxivym6gaeccfaxq6wc2vpd found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-l3ftrls37uxivym6gaeccfaxq6wc2vpd
  Stage: 0.00s.  Cmake: 3.55s.  Build: 6m 58.41s.  Install: 0.79s.  Post-install: 0.24s.  Total: 7m 3.21s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-l3ftrls37uxivym6gaeccfaxq6wc2vpd
==> Updating view at /projects/MFNT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/MFNT_Morph/engine/spack-build-n436g5l
Test project /projects/MFNT_Morph/engine/spack-build-n436g5l
      Start  1: PlatoTools_UnitTester
 1/26 Test  #1: PlatoTools_UnitTester .................................   Passed    0.19 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/26 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.93 sec
      Start  3: Plato_Operations_UnitTester
 3/26 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.24 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/26 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/26 Test  #5: PlatoMainUnitTester ...................................   Passed   56.29 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/26 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed   10.81 sec
      Start  7: Analyze_MassProp3D_MMA
 7/26 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  767.72 sec
      Start  8: Analyze_CompMin2D_OC
 8/26 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    5.70 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/26 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed  178.32 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/26 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    9.31 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/26 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed  142.17 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/26 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  245.41 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/26 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    9.89 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/26 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  648.43 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/26 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  1166.04 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/26 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  1165.65 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/26 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.53 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/26 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.59 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/26 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.60 sec
      Start 20: Analyze_Uncertain_Load_OC
20/26 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    1.57 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/26 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   48.36 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/26 Test #22: Analyze_Tmech_Opt_MMA .................................***Failed  2136.42 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/26 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  2129.98 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/26 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    6.98 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/26 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed  151.52 sec
      Start 26: Analyze_ParallelESP_MMA
26/26 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.30 sec

65% tests passed, 9 tests failed out of 26

Label Time Summary:
large     = 2976.87 sec*proc (4 tests)
medium    = 3261.32 sec*proc (8 tests)
small     =  27.56 sec*proc (7 tests)

Total Test time (real) = 8886.99 sec

The following tests FAILED:
	 14 - Analyze_DisplacementCriterion_MMA (Failed)
	 17 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 18 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 19 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 20 - Analyze_Uncertain_Load_OC (Failed)
	 22 - Analyze_Tmech_Opt_MMA (Failed)
	 23 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 25 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 26 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/MFNT_Morph/engine/spack-build-n436g5l/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Internal ctest changing into directory: /projects/MFNT_Morph/analyze/spack-build-l3ftrls
Test project /projects/MFNT_Morph/analyze/spack-build-l3ftrls
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.27 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................   Passed    0.27 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................   Passed    0.29 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................   Passed    0.29 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.24 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.23 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.17 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................   Passed    0.26 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................   Passed    0.28 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................   Passed    0.25 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.17 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.17 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.24 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................   Passed    0.28 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................   Passed    0.30 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................   Passed    0.29 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................   Passed    0.25 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................   Passed    0.32 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................   Passed    0.26 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................   Passed    0.24 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................   Passed    0.25 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................   Passed    0.31 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............   Passed    0.27 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................   Passed    0.27 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.31 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........   Passed    0.26 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...   Passed    0.26 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................   Passed    0.34 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.23 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   10.62 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

94% tests passed, 2 tests failed out of 31

Total Test time (real) =  20.25 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	 30 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/MFNT_Morph/analyze/spack-build-l3ftrls/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
