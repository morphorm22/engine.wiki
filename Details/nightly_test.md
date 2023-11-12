Building MORIS version of Plato!
Cloning into 'spack'...
Cloning into 'engine'...
Updating files:  90% (1187/1318)Updating files:  91% (1200/1318)Updating files:  92% (1213/1318)Updating files:  93% (1226/1318)Updating files:  93% (1227/1318)Updating files:  94% (1239/1318)Updating files:  95% (1253/1318)Updating files:  96% (1266/1318)Updating files:  97% (1279/1318)Updating files:  98% (1292/1318)Updating files:  99% (1305/1318)Updating files: 100% (1318/1318)Updating files: 100% (1318/1318), done.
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
 -   s2rt5hl  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   lkuzndi      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   l2fyfud      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   2qztoyd          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   6ils3gr              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ukvyih4          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fi6cnsa          ^zlib-ng@2.1.4%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s5s4tct      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4sjzepp      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uic5a33      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   v2ydd2s      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   q6alekf          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   w5wc5pr          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   btparc7          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nyj7pzl              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ksptm7z          ^moris@main%gcc@11.4.0+default~examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   ikmq3zd              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   vvf2fun              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   yojoahf              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   2bnaly3              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   4poyytb          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   rdaommj              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t6kdwls                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x4j4fsb          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xtgkhx2          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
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
 -   z6om6ug              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2mo7qto                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   voatss2          ^py-numpy@1.26.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   mxy2olj              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   26f4n3s                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   646hpll              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ciiaobk                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6togh2l              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2amqbwo              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ry6wkx7                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   22xtct4                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   vzkb5vv              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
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
 -   5nlb4bh      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   bw6rmyx          ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-cascadelake
 -   szs4vz5          ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools patches=4e9ea3f threads=none arch=linux-ubuntu22.04-cascadelake
 -   k3lt6i5              ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   qczkdmi          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   e3bonjd          ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ehbhwdw          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   fys7dwx              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e6r7653                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rgizkcs          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vr2nn4u          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   4oejsgv          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   hxujfdi              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   g4pbk2s                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   d25vugc                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7vvgsth              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   a23kgap              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ru7y4n7          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w5horug              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   7pp6n3u                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ftegyys          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   zmwji6a          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2x7ota7              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   35gzetr              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   alfzfoy                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lpx44rg                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   li2dylw          ^superlu-dist@8.1.2%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   makf4ow          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs [1/76]
==> No binary for gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
  Stage: 0.57s.  Install: 15.41s.  Post-install: 0.04s.  Total: 16.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/76]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.43s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 [3/76]
==> No binary for boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
  Stage: 23.10s.  Install: 1m 15.22s.  Post-install: 1.76s.  Total: 1m 40.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
==> Installing zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb [4/76]
==> No binary for zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
  Stage: 0.47s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.39s.  Post-install: 0.05s.  Total: 13.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
==> Installing util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo [5/76]
==> No binary for util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
  Stage: 0.22s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.05s.  Total: 1.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
==> Installing pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd [6/76]
==> No binary for pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 5.11s.  Build: 1.29s.  Install: 0.43s.  Post-install: 0.04s.  Total: 7.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
==> Installing xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct [7/76]
==> No binary for xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 12.68s.  Build: 3.70s.  Install: 2.35s.  Post-install: 0.06s.  Total: 19.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
==> Installing autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de [8/76]
==> No binary for autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 1.56s.  Build: 0.04s.  Install: 0.22s.  Post-install: 0.10s.  Total: 2.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de
==> Installing libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv [9/76]
==> No binary for libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 6.77s.  Build: 0.73s.  Install: 0.35s.  Post-install: 0.04s.  Total: 8.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
==> Installing findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr [10/76]
==> No binary for findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 1m 0.66s.  Build: 3.41s.  Install: 1.64s.  Post-install: 0.05s.  Total: 1m 6.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
==> Installing lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u [11/76]
==> No binary for lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
  Stage: 0.51s.  Edit: 0.00s.  Build: 1.48s.  Install: 0.14s.  Post-install: 0.06s.  Total: 2.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
==> Installing berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi [12/76]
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
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 22.20s.  Build: 5.70s.  Install: 0.86s.  Post-install: 0.07s.  Total: 30.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi
==> Installing libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw [13/76]
==> No binary for libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 7.57s.  Build: 0.82s.  Install: 0.23s.  Post-install: 0.04s.  Total: 9.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
==> Installing zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd [14/76]
==> No binary for zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a0/a0293475e6a44a3f6c045229fe50f69dc0eebc62a42405a51f19d46a5541e77a.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 4.77s.  Build: 1.00s.  Install: 0.13s.  Post-install: 0.04s.  Total: 6.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
==> Installing libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn [15/76]
==> No binary for libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 22.04s.  Build: 7.85s.  Install: 1.32s.  Post-install: 0.05s.  Total: 32.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
==> Installing zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf [16/76]
==> No binary for zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
  Stage: 0.35s.  Edit: 0.70s.  Build: 0.53s.  Install: 0.16s.  Post-install: 0.03s.  Total: 1.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
==> Installing libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih [17/76]
==> No binary for libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 9.07s.  Build: 1.27s.  Install: 0.50s.  Post-install: 0.04s.  Total: 11.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
==> Installing ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel [18/76]
==> No binary for ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 39.07s.  Build: 14.43s.  Install: 6.71s.  Post-install: 0.32s.  Total: 1m 1.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
==> Installing nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e [19/76]
==> No binary for nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 15.61s.  Build: 3.05s.  Install: 0.56s.  Post-install: 0.04s.  Total: 20.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
==> Installing util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr [20/76]
==> No binary for util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 27.76s.  Build: 0.91s.  Install: 0.65s.  Post-install: 0.06s.  Total: 30.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
==> Installing libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf [21/76]
==> No binary for libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 10.16s.  Build: 1.29s.  Install: 0.51s.  Post-install: 0.06s.  Total: 12.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
==> Installing pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa [22/76]
==> No binary for pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
  Stage: 0.24s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.04s.  Total: 1.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
==> Installing diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb [23/76]
==> No binary for diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 40.88s.  Build: 1.71s.  Install: 0.93s.  Post-install: 0.05s.  Total: 44.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
==> Installing libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i [24/76]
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
  Stage: 1.18s.  Autoreconf: 0.00s.  Configure: 9.30s.  Build: 5.21s.  Install: 0.55s.  Post-install: 0.06s.  Total: 16.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i
==> Installing readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 [25/76]
==> No binary for readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 9.95s.  Build: 1.14s.  Install: 0.20s.  Post-install: 0.04s.  Total: 11.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
==> Installing libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui [26/76]
==> No binary for libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 10.95s.  Build: 1.94s.  Install: 0.35s.  Post-install: 0.04s.  Total: 13.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
==> Installing expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq [27/76]
==> No binary for expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 9.03s.  Build: 4.98s.  Install: 0.53s.  Post-install: 0.04s.  Total: 15.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
==> Installing m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5 [28/76]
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
  Stage: 0.87s.  Autoreconf: 0.00s.  Configure: 52.16s.  Build: 3.48s.  Install: 0.89s.  Post-install: 0.05s.  Total: 57.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5
==> Installing bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk [29/76]
==> No binary for bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
  Stage: 0.42s.  Install: 1.87s.  Post-install: 0.03s.  Total: 2.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
==> Installing gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo [30/76]
==> No binary for gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 8.64s.  Build: 2.21s.  Install: 1.07s.  Post-install: 0.05s.  Total: 12.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
==> Installing sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2 [31/76]
==> No binary for sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 6.38s.  Build: 1m 0.15s.  Install: 0.34s.  Post-install: 0.06s.  Total: 1m 7.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
==> Installing libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac [32/76]
==> No binary for libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 11.88s.  Build: 1.54s.  Install: 0.84s.  Post-install: 0.04s.  Total: 14.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
==> Installing tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g [33/76]
==> No binary for tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 48.30s.  Build: 3.91s.  Install: 0.93s.  Post-install: 0.05s.  Total: 53.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
==> Installing perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm [34/76]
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
  Stage: 1.49s.  Configure: 1m 12.98s.  Build: 24.97s.  Install: 15.24s.  Post-install: 0.39s.  Total: 1m 55.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm
==> Installing libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf [35/76]
==> No binary for libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 8.04s.  Build: 1.17s.  Install: 0.34s.  Post-install: 0.03s.  Total: 9.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
==> Installing gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t [36/76]
==> No binary for gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b838228b3f8823a6c1eddf07297197c4db13f7e1b173b9ef93f3f945a63080b6.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
  Stage: 1.52s.  Autoreconf: 0.00s.  Configure: 2m 46.33s.  Build: 2m 3.09s.  Install: 28.02s.  Post-install: 0.28s.  Total: 5m 19.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
==> Installing libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf [37/76]
==> No binary for libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 9.53s.  Build: 1.86s.  Install: 0.36s.  Post-install: 0.04s.  Total: 12.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
==> Installing openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2 [38/76]
==> No binary for openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
  Stage: 1.40s.  Install: 29.44s.  Post-install: 0.07s.  Total: 30.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
==> Installing autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw [39/76]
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
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 2.30s.  Build: 1.26s.  Install: 0.56s.  Post-install: 0.05s.  Total: 5.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw
==> Installing hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass [40/76]
==> No binary for hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 23.23s.  Build: 6.02s.  Install: 1.47s.  Post-install: 0.10s.  Total: 31.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
==> Installing texinfo-7.0.3-lpx44rgw6yzlcw3ymxe346r5jf5tdcjn [41/76]
==> No binary for texinfo-7.0.3-lpx44rgw6yzlcw3ymxe346r5jf5tdcjn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-lpx44rgw6yzlcw3ymxe346r5jf5tdcjn
  Stage: 1.14s.  Autoreconf: 0.00s.  Configure: 36.16s.  Build: 3.86s.  Install: 1.65s.  Post-install: 0.10s.  Total: 43.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-lpx44rgw6yzlcw3ymxe346r5jf5tdcjn
==> Installing bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt [42/76]
==> No binary for bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 43.38s.  Build: 1.98s.  Install: 1.62s.  Post-install: 0.07s.  Total: 47.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt
==> Installing python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7 [43/76]
==> No binary for python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
  Stage: 2.04s.  Configure: 1m 0.89s.  Build: 19.12s.  Install: 10.37s.  Post-install: 1.09s.  Total: 1m 33.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
==> Installing curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i [44/76]
==> No binary for curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 35.65s.  Build: 6.81s.  Install: 1.05s.  Post-install: 0.09s.  Total: 44.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
==> Installing automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu [45/76]
==> No binary for automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 3.52s.  Build: 0.43s.  Install: 0.28s.  Post-install: 0.05s.  Total: 5.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu
==> Installing krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7 [46/76]
==> No binary for krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 28.51s.  Build: 17.00s.  Install: 2.27s.  Post-install: 0.07s.  Total: 48.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
==> Installing amdblis-4.1-bw6rmyxtbg5jw66ybecydzpdhzyrgwri [47/76]
==> No binary for amdblis-4.1-bw6rmyxtbg5jw66ybecydzpdhzyrgwri found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/a0/a05c6c7d359232580d1d599696053ad0beeedf50f3b88d5d22ee7d34375ab577.tar.gz
==> No patches needed for amdblis
==> amdblis: Executing phase: 'edit'
==> amdblis: Executing phase: 'build'
==> amdblis: Executing phase: 'install'
==> amdblis: Successfully installed amdblis-4.1-bw6rmyxtbg5jw66ybecydzpdhzyrgwri
  Stage: 1.36s.  Edit: 5.26s.  Build: 15.14s.  Install: 0.20s.  Post-install: 0.05s.  Total: 22.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-bw6rmyxtbg5jw66ybecydzpdhzyrgwri
==> Installing cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx [48/76]
==> No binary for cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
  Stage: 1.67s.  Bootstrap: 1m 9.26s.  Build: 1m 3.47s.  Install: 1.59s.  Post-install: 0.42s.  Total: 2m 16.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
==> Installing libevent-2.1.12-2mo7qtoo2nkf2tuh4j57xkr5qnceodvc [49/76]
==> No binary for libevent-2.1.12-2mo7qtoo2nkf2tuh4j57xkr5qnceodvc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-2mo7qtoo2nkf2tuh4j57xkr5qnceodvc
  Stage: 0.44s.  Autoreconf: 5.70s.  Configure: 19.20s.  Build: 3.52s.  Install: 0.69s.  Post-install: 0.05s.  Total: 29.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2mo7qtoo2nkf2tuh4j57xkr5qnceodvc
==> Installing gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq [50/76]
==> No binary for gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq
  Stage: 1.07s.  Autoreconf: 6.09s.  Configure: 28.36s.  Build: 10.79s.  Install: 1.05s.  Post-install: 0.04s.  Total: 47.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq
==> Installing numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk [51/76]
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
  Stage: 0.26s.  Autoreconf: 4.62s.  Configure: 5.17s.  Build: 1.56s.  Install: 0.54s.  Post-install: 0.04s.  Total: 12.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk
==> Installing openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex [52/76]
==> No binary for openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 52.34s.  Build: 3.09s.  Install: 0.59s.  Post-install: 0.09s.  Total: 56.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
==> Installing netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu [53/76]
==> No binary for netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
  Stage: 1.03s.  Cmake: 7.57s.  Build: 32.30s.  Install: 0.94s.  Post-install: 0.06s.  Total: 41.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
==> Installing metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn [54/76]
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
  Stage: 0.45s.  Cmake: 0.97s.  Build: 1.57s.  Install: 0.17s.  Post-install: 0.09s.  Total: 3.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn
==> Installing aocl-utils-4.1-k3lt6i5pobq3blkfd6vgfjpxewqgin3t [55/76]
==> No binary for aocl-utils-4.1-k3lt6i5pobq3blkfd6vgfjpxewqgin3t found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2f271f5eef07da366dae421af3c89286ebb6239047a31a46451758d4a06bc85.tar.gz
==> No patches needed for aocl-utils
==> aocl-utils: Executing phase: 'cmake'
==> aocl-utils: Executing phase: 'build'
==> aocl-utils: Executing phase: 'install'
==> aocl-utils: Successfully installed aocl-utils-4.1-k3lt6i5pobq3blkfd6vgfjpxewqgin3t
  Stage: 0.47s.  Cmake: 0.57s.  Build: 0.55s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/aocl-utils-4.1-k3lt6i5pobq3blkfd6vgfjpxewqgin3t
==> Installing eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh [56/76]
==> No binary for eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh
  Stage: 0.41s.  Cmake: 9.31s.  Build: 0.18s.  Install: 0.40s.  Post-install: 0.10s.  Total: 10.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh
==> Installing superlu-5.3.0-2bnaly3lm4sxskklvp733ajli637hhf7 [57/76]
==> No binary for superlu-5.3.0-2bnaly3lm4sxskklvp733ajli637hhf7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-2bnaly3lm4sxskklvp733ajli637hhf7
  Stage: 0.37s.  Cmake: 1.14s.  Build: 1.51s.  Install: 0.18s.  Post-install: 0.11s.  Total: 3.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-2bnaly3lm4sxskklvp733ajli637hhf7
==> Installing libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo [58/76]
==> No binary for libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
  Stage: 0.40s.  Cmake: 0.75s.  Build: 0.82s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
==> Installing snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax [59/76]
==> No binary for snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
  Stage: 0.29s.  Cmake: 3.89s.  Build: 1.23s.  Install: 0.08s.  Post-install: 0.08s.  Total: 5.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
==> Installing pmix-4.2.2-z6om6ugojgdunjhnspfc3thdxos4gqrr [60/76]
==> No binary for pmix-4.2.2-z6om6ugojgdunjhnspfc3thdxos4gqrr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-z6om6ugojgdunjhnspfc3thdxos4gqrr
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 40.15s.  Build: 1m 3.39s.  Install: 5.17s.  Post-install: 0.07s.  Total: 1m 49.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-z6om6ugojgdunjhnspfc3thdxos4gqrr
==> Installing mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx [61/76]
==> No binary for mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx
  Stage: 0.56s.  Autoreconf: 9.88s.  Configure: 14.91s.  Build: 5.59s.  Install: 0.56s.  Post-install: 0.10s.  Total: 31.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx
==> Installing amdlibflame-4.1-szs4vz5vevbvxrsseyp6rsuuzsxzb7un [62/76]
==> No binary for amdlibflame-4.1-szs4vz5vevbvxrsseyp6rsuuzsxzb7un found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/8a/8aed69c60d11cc17e058cabcb8a931cee4f343064ade3e73d3392b7214624b61.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/amdlibflame/supermat.patch
==> amdlibflame: Executing phase: 'autoreconf'
==> amdlibflame: Executing phase: 'configure'
==> amdlibflame: Executing phase: 'build'
==> amdlibflame: Executing phase: 'install'
==> amdlibflame: Successfully installed amdlibflame-4.1-szs4vz5vevbvxrsseyp6rsuuzsxzb7un
  Stage: 2.58s.  Autoreconf: 0.00s.  Configure: 22.80s.  Build: 1m 35.91s.  Install: 0.86s.  Post-install: 0.11s.  Total: 2m 2.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-szs4vz5vevbvxrsseyp6rsuuzsxzb7un
==> Installing c-blosc-1.21.5-hxujfdikxfeigutuvdklevqr3pnzjmpj [63/76]
==> No binary for c-blosc-1.21.5-hxujfdikxfeigutuvdklevqr3pnzjmpj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-hxujfdikxfeigutuvdklevqr3pnzjmpj
  Stage: 0.42s.  Cmake: 0.54s.  Build: 0.85s.  Install: 0.13s.  Post-install: 0.08s.  Total: 2.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-hxujfdikxfeigutuvdklevqr3pnzjmpj
==> Installing openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio [64/76]
==> No binary for openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio
  Stage: 2.87s.  Autoreconf: 0.01s.  Configure: 3m 35.97s.  Build: 3m 20.54s.  Install: 25.92s.  Post-install: 0.13s.  Total: 7m 25.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio
==> Installing suite-sparse-5.13.0-zmwji6afvqqbfvmgz62uy4hmzu4spsp2 [65/76]
==> No binary for suite-sparse-5.13.0-zmwji6afvqqbfvmgz62uy4hmzu4spsp2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-zmwji6afvqqbfvmgz62uy4hmzu4spsp2
  Stage: 3.91s.  Install: 18.66s.  Post-install: 0.06s.  Total: 22.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-zmwji6afvqqbfvmgz62uy4hmzu4spsp2
==> Installing parmetis-4.0.3-ftegyystnjuexlscycvwggzmgomk2mpz [66/76]
==> No binary for parmetis-4.0.3-ftegyystnjuexlscycvwggzmgomk2mpz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-ftegyystnjuexlscycvwggzmgomk2mpz
  Stage: 0.55s.  Cmake: 0.77s.  Build: 1.56s.  Install: 0.17s.  Post-install: 0.05s.  Total: 3.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-ftegyystnjuexlscycvwggzmgomk2mpz
==> Installing parallel-netcdf-1.12.3-ru7y4n7pto2ewxygk3k627m4su265ucx [67/76]
==> No binary for parallel-netcdf-1.12.3-ru7y4n7pto2ewxygk3k627m4su265ucx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-ru7y4n7pto2ewxygk3k627m4su265ucx
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 31.53s.  Build: 33.74s.  Install: 1.59s.  Post-install: 0.07s.  Total: 1m 7.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ru7y4n7pto2ewxygk3k627m4su265ucx
==> Installing arpack-ng-3.8.0-vvf2funhxeqkuezxdbciib6nb24mhxq5 [68/76]
==> No binary for arpack-ng-3.8.0-vvf2funhxeqkuezxdbciib6nb24mhxq5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-vvf2funhxeqkuezxdbciib6nb24mhxq5
  Stage: 0.36s.  Cmake: 8.12s.  Build: 4.26s.  Install: 0.20s.  Post-install: 0.05s.  Total: 13.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-vvf2funhxeqkuezxdbciib6nb24mhxq5
==> Installing hdf5-1.14.3-e3bonjdstphi2eqvi5fcdi62jaethb5b [69/76]
==> No binary for hdf5-1.14.3-e3bonjdstphi2eqvi5fcdi62jaethb5b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-e3bonjdstphi2eqvi5fcdi62jaethb5b
  Stage: 2.06s.  Cmake: 20.92s.  Build: 22.72s.  Install: 0.63s.  Post-install: 0.17s.  Total: 46.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-e3bonjdstphi2eqvi5fcdi62jaethb5b
==> Installing superlu-dist-8.1.2-li2dylwervq24v64hbeyx2lpwkfrblbv [70/76]
==> No binary for superlu-dist-8.1.2-li2dylwervq24v64hbeyx2lpwkfrblbv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b16c442bb01ea8b298c0aab9a2584aa4615d09786aac968cb2f3118c058206b.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.1.2-li2dylwervq24v64hbeyx2lpwkfrblbv
  Stage: 0.79s.  Cmake: 9.48s.  Build: 9.75s.  Install: 0.33s.  Post-install: 0.08s.  Total: 20.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-li2dylwervq24v64hbeyx2lpwkfrblbv
==> Installing armadillo-9.800.3-ikmq3zdus2hrsa4mz5ggan2qxghami74 [71/76]
==> No binary for armadillo-9.800.3-ikmq3zdus2hrsa4mz5ggan2qxghami74 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-ikmq3zdus2hrsa4mz5ggan2qxghami74
  Stage: 0.65s.  Cmake: 0.69s.  Build: 0.69s.  Install: 0.14s.  Post-install: 0.10s.  Total: 2.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-ikmq3zdus2hrsa4mz5ggan2qxghami74
==> Installing netcdf-c-4.9.2-4oejsgv6dzywiolrn5r767m2rgs6jc6f [72/76]
==> No binary for netcdf-c-4.9.2-4oejsgv6dzywiolrn5r767m2rgs6jc6f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-4oejsgv6dzywiolrn5r767m2rgs6jc6f
  Stage: 1.14s.  Autoreconf: 0.00s.  Configure: 29.84s.  Build: 15.30s.  Install: 2.05s.  Post-install: 0.06s.  Total: 48.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-4oejsgv6dzywiolrn5r767m2rgs6jc6f
==> Installing cgns-4.4.0-qczkdmizvvsoeuzp4udrhsrbd4gox3nn [73/76]
==> No binary for cgns-4.4.0-qczkdmizvvsoeuzp4udrhsrbd4gox3nn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-qczkdmizvvsoeuzp4udrhsrbd4gox3nn
  Stage: 0.38s.  Cmake: 2.49s.  Build: 26.66s.  Install: 0.31s.  Post-install: 0.05s.  Total: 30.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qczkdmizvvsoeuzp4udrhsrbd4gox3nn
==> Installing matio-1.5.17-rgizkcsgezgda4szpxtpns3iuvrbbszy [74/76]
==> No binary for matio-1.5.17-rgizkcsgezgda4szpxtpns3iuvrbbszy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-rgizkcsgezgda4szpxtpns3iuvrbbszy
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 9.77s.  Build: 15.56s.  Install: 0.35s.  Post-install: 0.05s.  Total: 26.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-rgizkcsgezgda4szpxtpns3iuvrbbszy
==> Installing trilinos-14.0.0-5nlb4bhzf2rvoj4mlm5apdg6lzw73uul [75/76]
==> No binary for trilinos-14.0.0-5nlb4bhzf2rvoj4mlm5apdg6lzw73uul found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-5nlb4bhzf2rvoj4mlm5apdg6lzw73uul
  Stage: 11.07s.  Cmake: 21.51s.  Build: 10m 50.04s.  Install: 3.63s.  Post-install: 1.09s.  Total: 11m 27.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-5nlb4bhzf2rvoj4mlm5apdg6lzw73uul
==> Installing moris-main-ksptm7zdipbc373ddcwonf4p655uanvd [76/76]
==> No binary for moris-main-ksptm7zdipbc373ddcwonf4p655uanvd found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-ksptm7zdipbc373ddcwonf4p655uanvd
  Stage: 0.00s.  Cmake: 6.70s.  Build: 4m 34.21s.  Install: 5.67s.  Post-install: 3.02s.  Total: 4m 49.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-ksptm7zdipbc373ddcwonf4p655uanvd
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
==> Installing re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o [14/80]
==> No binary for re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
  Stage: 0.90s.  Configure: 8.15s.  Build: 6.81s.  Install: 0.17s.  Post-install: 0.07s.  Total: 16.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq
==> Installing numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp [20/80]
==> No binary for numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 8.10s.  Build: 0.20s.  Install: 1.21s.  Post-install: 0.04s.  Total: 10.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
==> Installing pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 [29/80]
==> No binary for pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
  Stage: 1.12s.  Autoreconf: 0.00s.  Configure: 6.96s.  Build: 12.72s.  Install: 1.00s.  Post-install: 0.07s.  Total: 21.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2mo7qtoo2nkf2tuh4j57xkr5qnceodvc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-hxujfdikxfeigutuvdklevqr3pnzjmpj
==> Installing swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4 [42/80]
==> No binary for swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 12.77s.  Build: 4.13s.  Install: 7.70s.  Post-install: 0.12s.  Total: 25.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-z6om6ugojgdunjhnspfc3thdxos4gqrr
==> Installing googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6 [47/80]
==> No binary for googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6
  Stage: 0.66s.  Cmake: 1.05s.  Build: 8.62s.  Install: 0.16s.  Post-install: 0.04s.  Total: 10.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-bw6rmyxtbg5jw66ybecydzpdhzyrgwri
==> Installing ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e [51/80]
==> No binary for ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e
  Stage: 0.79s.  Configure: 19.95s.  Install: 0.02s.  Post-install: 0.05s.  Total: 20.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e
==> Installing py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukcsovg [52/80]
==> No binary for py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukcsovg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukcsovg
  Stage: 0.38s.  Install: 2.23s.  Post-install: 0.15s.  Total: 2.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukcsovg
==> Installing esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir [53/80]
==> No binary for esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir
  Stage: 12.41s.  Install: 0.40s.  Post-install: 0.83s.  Total: 13.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
==> Installing Tpmumps-3.0.4-nyj7pzlnjwdivewg5jopijaazok2ruso [55/80]
==> No binary for Tpmumps-3.0.4-nyj7pzlnjwdivewg5jopijaazok2ruso found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-nyj7pzlnjwdivewg5jopijaazok2ruso
  Stage: 1.28s.  Autoreconf: 0.69s.  Configure: 7.16s.  Build: 13.79s.  Install: 0.27s.  Post-install: 0.05s.  Total: 23.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-nyj7pzlnjwdivewg5jopijaazok2ruso
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-2bnaly3lm4sxskklvp733ajli637hhf7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-szs4vz5vevbvxrsseyp6rsuuzsxzb7un
==> Installing py-setuptools-68.0.0-ciiaobkusy4fq55aohzzcl6tsdsxhjk3 [58/80]
==> No binary for py-setuptools-68.0.0-ciiaobkusy4fq55aohzzcl6tsdsxhjk3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-ciiaobkusy4fq55aohzzcl6tsdsxhjk3
  Stage: 0.51s.  Install: 0.78s.  Post-install: 0.09s.  Total: 1.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-ciiaobkusy4fq55aohzzcl6tsdsxhjk3
==> Installing py-wheel-0.41.2-vzkb5vvezg4rnoat2luacjlcudziw7nj [59/80]
==> No binary for py-wheel-0.41.2-vzkb5vvezg4rnoat2luacjlcudziw7nj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-vzkb5vvezg4rnoat2luacjlcudziw7nj
  Stage: 0.19s.  Install: 0.48s.  Post-install: 0.04s.  Total: 0.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-vzkb5vvezg4rnoat2luacjlcudziw7nj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio
==> Installing ipopt-3.14.5-btparc742gynibghapf66dv5uqx6pkku [61/80]
==> No binary for ipopt-3.14.5-btparc742gynibghapf66dv5uqx6pkku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-btparc742gynibghapf66dv5uqx6pkku
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 14.14s.  Build: 1m 46.73s.  Install: 1.03s.  Post-install: 0.05s.  Total: 2m 2.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-btparc742gynibghapf66dv5uqx6pkku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-zmwji6afvqqbfvmgz62uy4hmzu4spsp2
==> Installing py-flit-core-3.9.0-22xtct435blvts6u7bjzu5pbxpmuu76f [63/80]
==> No binary for py-flit-core-3.9.0-22xtct435blvts6u7bjzu5pbxpmuu76f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-22xtct435blvts6u7bjzu5pbxpmuu76f
  Stage: 0.48s.  Install: 0.73s.  Post-install: 0.08s.  Total: 1.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-22xtct435blvts6u7bjzu5pbxpmuu76f
==> Installing py-cython-3.0.4-646hpll6ebr6ajsfg3izjmvg4c3ah3ty [64/80]
==> No binary for py-cython-3.0.4-646hpll6ebr6ajsfg3izjmvg4c3ah3ty found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-646hpll6ebr6ajsfg3izjmvg4c3ah3ty
  Stage: 0.47s.  Install: 2m 34.99s.  Post-install: 0.13s.  Total: 2m 35.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-646hpll6ebr6ajsfg3izjmvg4c3ah3ty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ru7y4n7pto2ewxygk3k627m4su265ucx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-vvf2funhxeqkuezxdbciib6nb24mhxq5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-e3bonjdstphi2eqvi5fcdi62jaethb5b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-ftegyystnjuexlscycvwggzmgomk2mpz
==> Installing py-packaging-23.1-ry6wkx7knvnp7mv4x33jlvtfpm2wycwy [69/80]
==> No binary for py-packaging-23.1-ry6wkx7knvnp7mv4x33jlvtfpm2wycwy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-ry6wkx7knvnp7mv4x33jlvtfpm2wycwy
  Stage: 0.33s.  Install: 0.63s.  Post-install: 0.04s.  Total: 1.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-ry6wkx7knvnp7mv4x33jlvtfpm2wycwy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-ikmq3zdus2hrsa4mz5ggan2qxghami74
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-4oejsgv6dzywiolrn5r767m2rgs6jc6f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-rgizkcsgezgda4szpxtpns3iuvrbbszy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qczkdmizvvsoeuzp4udrhsrbd4gox3nn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-li2dylwervq24v64hbeyx2lpwkfrblbv
==> Installing py-pyproject-metadata-0.7.1-2amqbwodwbaonjolfxdpunmpm57hdtgo [75/80]
==> No binary for py-pyproject-metadata-0.7.1-2amqbwodwbaonjolfxdpunmpm57hdtgo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-2amqbwodwbaonjolfxdpunmpm57hdtgo
  Stage: 0.18s.  Install: 0.81s.  Post-install: 0.04s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-2amqbwodwbaonjolfxdpunmpm57hdtgo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-5nlb4bhzf2rvoj4mlm5apdg6lzw73uul
==> Installing py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr [77/80]
==> No binary for py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c8/c8c6c72d4a9f831f328efb1312642a1cafafaa88981d9ab76368d50d07d93cbe.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> Error: ProcessError: Command exited with status 1:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7/bin/python3.11' '-m' 'pip' '-vvv' '--no-input' '--no-cache-dir' '--disable-pip-version-check' 'install' '--no-deps' '--ignore-installed' '--no-build-isolation' '--no-warn-script-location' '--no-index' '--prefix=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr' '--config-settings=builddir=build' '--config-settings=compile-args=-j16' '--config-settings=setup-args=-Dblas=blis' '--config-settings=setup-args=-Dlapack=flame' '.'

2 errors found in build log:
     78      Run-time dependency blis found: YES AOCL-BLIS
     79      Message: BLAS symbol suffix:
     80      Found CMake: /usr/local/bin/cmake (3.25.1)
     81      WARNING: CMake Toolchain: Failed to determine CMake compilers stat
           e
     82      Run-time dependency flame found: NO (tried pkgconfig and cmake)
     83    
  >> 84    ../numpy/meson.build:194:2: ERROR: Problem encountered: No LAPACK li
           brary detected! Install one, or use the `allow-noblas` build option 
           (note, this may be up to 100x slower for some linear algebra operati
           ons).
     85    
     86      A full log can be found at /tmp/hansen/spack-stage/spack-stage-py-
           numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr/spack-src/build/meson-
           logs/meson-log.txt
     87      error: subprocess-exited-with-error
     88    
     89      × Preparing metadata (pyproject.toml) did not run successfully.
     90      │ exit code: 1
     91      ╰─> See above for output.
     92    
     93      note: This error originates from a subprocess, and is likely not a
            problem with pip.
     94      full command: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
           -cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5
           d7/bin/python3.11 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
           04-cascadelake/gcc-11.4.0/py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukc
           sovg/lib/python3.11/site-packages/pip/_vendor/pyproject_hooks/_in_pr
           ocess/_in_process.py prepare_metadata_for_build_wheel /tmp/tmp2wz7td
           uw
     95      cwd: /tmp/hansen/spack-stage/spack-stage-py-numpy-1.26.1-voatss2kz
           3wd4np6blxhlt65rzf2n3hr/spack-src
     96      Preparing metadata (pyproject.toml): finished with status 'error'
  >> 97    error: metadata-generation-failed
     98    
     99    × Encountered error while generating package metadata.
     100   ╰─> See above for output.
     101   
     102   note: This is an issue with the package mentioned above, not pip.
     103   hint: See above for details.

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr/spack-build-out.txt

==> Warning: Skipping build of platoengine-develop-v2ydd2ssmgoihmv7j3w4v7cwadifnqjj since py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr failed
==> Warning: Skipping build of nlopt-2.7.0-4poyytbpha7lam3lzbmi3vuzmtny6fcd since py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr failed
==> Error: platoengine-develop-v2ydd2ssmgoihmv7j3w4v7cwadifnqjj: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-ksptm7zdipbc373ddcwonf4p655uanvd
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-2x7ota7gzbdxrns5geeeioc4dvwvptwq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-yojoahfukkqm2vw7xq63af5qvubavmeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2mo7qtoo2nkf2tuh4j57xkr5qnceodvc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-35gzetr2b7zt4jeuhual57vdljesx3kx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-hxujfdikxfeigutuvdklevqr3pnzjmpj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
==> Installing arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc [47/80]
==> No binary for arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc
  Stage: 0.50s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-z6om6ugojgdunjhnspfc3thdxos4gqrr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-vzkb5vvezg4rnoat2luacjlcudziw7nj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukcsovg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-bw6rmyxtbg5jw66ybecydzpdhzyrgwri
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-ry6wkx7knvnp7mv4x33jlvtfpm2wycwy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-ciiaobkusy4fq55aohzzcl6tsdsxhjk3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-nyj7pzlnjwdivewg5jopijaazok2ruso
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-szs4vz5vevbvxrsseyp6rsuuzsxzb7un
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-2bnaly3lm4sxskklvp733ajli637hhf7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ru7y4n7pto2ewxygk3k627m4su265ucx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-e3bonjdstphi2eqvi5fcdi62jaethb5b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-ftegyystnjuexlscycvwggzmgomk2mpz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-2amqbwodwbaonjolfxdpunmpm57hdtgo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-646hpll6ebr6ajsfg3izjmvg4c3ah3ty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-btparc742gynibghapf66dv5uqx6pkku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-zmwji6afvqqbfvmgz62uy4hmzu4spsp2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-vvf2funhxeqkuezxdbciib6nb24mhxq5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qczkdmizvvsoeuzp4udrhsrbd4gox3nn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-4oejsgv6dzywiolrn5r767m2rgs6jc6f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-rgizkcsgezgda4szpxtpns3iuvrbbszy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-li2dylwervq24v64hbeyx2lpwkfrblbv
==> Installing py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr [74/80]
==> No binary for py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c8/c8c6c72d4a9f831f328efb1312642a1cafafaa88981d9ab76368d50d07d93cbe.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> Error: ProcessError: Command exited with status 1:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7/bin/python3.11' '-m' 'pip' '-vvv' '--no-input' '--no-cache-dir' '--disable-pip-version-check' 'install' '--no-deps' '--ignore-installed' '--no-build-isolation' '--no-warn-script-location' '--no-index' '--prefix=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr' '--config-settings=builddir=build' '--config-settings=compile-args=-j16' '--config-settings=setup-args=-Dblas=blis' '--config-settings=setup-args=-Dlapack=flame' '.'

2 errors found in build log:
     78      Run-time dependency blis found: YES AOCL-BLIS
     79      Message: BLAS symbol suffix:
     80      Found CMake: /usr/local/bin/cmake (3.25.1)
     81      WARNING: CMake Toolchain: Failed to determine CMake compilers stat
           e
     82      Run-time dependency flame found: NO (tried pkgconfig and cmake)
     83    
  >> 84    ../numpy/meson.build:194:2: ERROR: Problem encountered: No LAPACK li
           brary detected! Install one, or use the `allow-noblas` build option 
           (note, this may be up to 100x slower for some linear algebra operati
           ons).
     85    
     86      A full log can be found at /tmp/hansen/spack-stage/spack-stage-py-
           numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr/spack-src/build/meson-
           logs/meson-log.txt
     87      error: subprocess-exited-with-error
     88    
     89      × Preparing metadata (pyproject.toml) did not run successfully.
     90      │ exit code: 1
     91      ╰─> See above for output.
     92    
     93      note: This error originates from a subprocess, and is likely not a
            problem with pip.
     94      full command: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
           -cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5
           d7/bin/python3.11 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
           04-cascadelake/gcc-11.4.0/py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukc
           sovg/lib/python3.11/site-packages/pip/_vendor/pyproject_hooks/_in_pr
           ocess/_in_process.py prepare_metadata_for_build_wheel /tmp/tmpn0ero5
           ym
     95      cwd: /tmp/hansen/spack-stage/spack-stage-py-numpy-1.26.1-voatss2kz
           3wd4np6blxhlt65rzf2n3hr/spack-src
     96      Preparing metadata (pyproject.toml): finished with status 'error'
  >> 97    error: metadata-generation-failed
     98    
     99    × Encountered error while generating package metadata.
     100   ╰─> See above for output.
     101   
     102   note: This is an issue with the package mentioned above, not pip.
     103   hint: See above for details.

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr/spack-build-out.txt

==> Warning: Skipping build of nlopt-2.7.0-4poyytbpha7lam3lzbmi3vuzmtny6fcd since py-numpy-1.26.1-voatss2kz3wd4np6blxhlt65rzf2n3hr failed
==> Warning: Skipping build of platoengine-develop-v2ydd2ssmgoihmv7j3w4v7cwadifnqjj since nlopt-2.7.0-4poyytbpha7lam3lzbmi3vuzmtny6fcd failed
==> Warning: Skipping build of platoanalyze-develop-s2rt5hljejq3uwdmeht5kd6fbimfadwz since platoengine-develop-v2ydd2ssmgoihmv7j3w4v7cwadifnqjj failed
==> Error: platoanalyze-develop-s2rt5hljejq3uwdmeht5kd6fbimfadwz: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-ikmq3zdus2hrsa4mz5ggan2qxghami74
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-5nlb4bhzf2rvoj4mlm5apdg6lzw73uul
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-ksptm7zdipbc373ddcwonf4p655uanvd
==> Updating view at /projects/NT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-v2ydd2s
Failed to change working directory to "/projects/NT_Morph/engine/spack-build-v2ydd2s" : No such file or directory
Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-s2rt5hl
Failed to change working directory to "/projects/NT_Morph/analyze/spack-build-s2rt5hl" : No such file or directory
cp: cannot stat '/projects/NT_Morph/engine/spack-build-v2ydd2s/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/projects/NT_Morph/analyze/spack-build-s2rt5hl/Testing/Temporary/LastTest.log': No such file or directory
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
 -   qgrrzgb  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/MFNT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   lkuzndi      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   l2fyfud      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   2qztoyd          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   6ils3gr              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ukvyih4          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fi6cnsa          ^zlib-ng@2.1.4%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s5s4tct      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4sjzepp      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uic5a33      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   wgoghor      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/MFNT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   w5wc5pr          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   dn7pnw7          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dtlh2io              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   i63xzg6          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   rdaommj              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t6kdwls                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x4j4fsb          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4u5m74b          ^openmpi@4.1.6%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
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
 -   wi7kigl              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2mo7qto                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ryy2nrd          ^py-numpy@1.26.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   mxy2olj              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   26f4n3s                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   646hpll              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ciiaobk                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6togh2l              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2amqbwo              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ry6wkx7                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   22xtct4                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   vzkb5vv              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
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
 -   w3bcgyn      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   zbjl5ge          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   qok5k42              ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ehbhwdw          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   fys7dwx              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e6r7653                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q5jgq2l          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vr2nn4u          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   rpuxxye          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   hxujfdi              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   g4pbk2s                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   d25vugc                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7vvgsth              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   a23kgap              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   al75v7t          ^openblas@0.3.24%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   tjwdxox          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w5horug              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   7pp6n3u                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hgpdaas          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   makf4ow          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs [1/84]
==> No binary for gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
  Stage: 0.39s.  Install: 18.55s.  Post-install: 0.06s.  Total: 19.03s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/84]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.23s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.28s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf [3/84]
==> No binary for boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
  Stage: 18.25s.  Install: 45.29s.  Post-install: 1.74s.  Total: 1m 5.31s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
==> Installing re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o [4/84]
==> No binary for re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
  Stage: 0.83s.  Configure: 8.07s.  Build: 6.81s.  Install: 0.18s.  Post-install: 0.07s.  Total: 16.00s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
==> Installing libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih [5/84]
==> No binary for libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 9.12s.  Build: 1.32s.  Install: 0.47s.  Post-install: 0.06s.  Total: 11.66s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
==> Installing zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd [6/84]
==> No binary for zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a0/a0293475e6a44a3f6c045229fe50f69dc0eebc62a42405a51f19d46a5541e77a.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 4.73s.  Build: 0.99s.  Install: 0.13s.  Post-install: 0.04s.  Total: 6.29s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-fi6cnsa6lxkmzw23su6edhvzmi3or2yd
==> Installing lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u [7/84]
==> No binary for lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
  Stage: 0.49s.  Edit: 0.00s.  Build: 1.43s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.15s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
==> Installing berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi [8/84]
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
  Stage: 1.95s.  Autoreconf: 0.00s.  Configure: 22.29s.  Build: 5.64s.  Install: 0.83s.  Post-install: 0.05s.  Total: 30.82s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi
==> Installing pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd [9/84]
==> No binary for pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 5.11s.  Build: 1.29s.  Install: 0.42s.  Post-install: 0.04s.  Total: 7.32s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
==> Installing libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn [10/84]
==> No binary for libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 22.07s.  Build: 7.85s.  Install: 1.31s.  Post-install: 0.06s.  Total: 32.14s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
==> Installing zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf [11/84]
==> No binary for zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
  Stage: 0.31s.  Edit: 0.71s.  Build: 0.52s.  Install: 0.15s.  Post-install: 0.05s.  Total: 1.80s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
==> Installing xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct [12/84]
==> No binary for xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 12.77s.  Build: 3.66s.  Install: 2.41s.  Post-install: 0.08s.  Total: 19.77s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
==> Installing libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv [13/84]
==> No binary for libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 6.81s.  Build: 0.74s.  Install: 0.32s.  Post-install: 0.04s.  Total: 8.52s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
==> Installing libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw [14/84]
==> No binary for libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 7.60s.  Build: 0.89s.  Install: 0.21s.  Post-install: 0.04s.  Total: 9.06s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
==> Installing numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp [15/84]
==> No binary for numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 8.05s.  Build: 0.20s.  Install: 1.12s.  Post-install: 0.05s.  Total: 9.79s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
==> Installing zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb [16/84]
==> No binary for zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
  Stage: 0.47s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.21s.  Post-install: 0.04s.  Total: 13.77s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
==> Installing findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr [17/84]
==> No binary for findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 1m 0.72s.  Build: 3.32s.  Install: 1.71s.  Post-install: 0.05s.  Total: 1m 6.33s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
==> Installing pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 [18/84]
==> No binary for pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 7.04s.  Build: 12.64s.  Install: 1.01s.  Post-install: 0.07s.  Total: 21.43s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
==> Installing util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo [19/84]
==> No binary for util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 2.00s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
==> Installing pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa [20/84]
==> No binary for pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
  Stage: 0.23s.  Edit: 0.00s.  Build: 1.19s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.51s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-ybitmb74fajhqgam4xc7ea3cjjh3xmoa
==> Installing nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e [21/84]
==> No binary for nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 15.58s.  Build: 3.03s.  Install: 0.58s.  Post-install: 0.04s.  Total: 19.67s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-6ils3gramopsfka6ff4ezibx2egqvw3e
==> Installing ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel [22/84]
==> No binary for ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 39.19s.  Build: 14.28s.  Install: 6.75s.  Post-install: 0.32s.  Total: 1m 1.02s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
==> Installing util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr [23/84]
==> No binary for util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
  Stage: 1.51s.  Autoreconf: 0.00s.  Configure: 27.65s.  Build: 0.89s.  Install: 0.63s.  Post-install: 0.07s.  Total: 30.82s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
==> Installing diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb [24/84]
==> No binary for diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 40.78s.  Build: 1.74s.  Install: 0.99s.  Post-install: 0.05s.  Total: 44.07s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
==> Installing libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i [25/84]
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
  Stage: 1.29s.  Autoreconf: 0.00s.  Configure: 9.42s.  Build: 5.19s.  Install: 0.52s.  Post-install: 0.06s.  Total: 16.56s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-bok6om7setq5bog2242khihxgylh6x5i
==> Installing libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf [26/84]
==> No binary for libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 10.11s.  Build: 1.28s.  Install: 0.54s.  Post-install: 0.07s.  Total: 12.36s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
==> Installing swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4 [27/84]
==> No binary for swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 12.73s.  Build: 4.15s.  Install: 7.74s.  Post-install: 0.12s.  Total: 25.40s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-rdaommj6zk25j5a7vu2avknwwe6rzpr4
==> Installing readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 [28/84]
==> No binary for readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 9.93s.  Build: 1.08s.  Install: 0.20s.  Post-install: 0.07s.  Total: 12.13s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
==> Installing libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui [29/84]
==> No binary for libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 10.99s.  Build: 1.98s.  Install: 0.35s.  Post-install: 0.04s.  Total: 13.74s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
==> Installing m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5 [30/84]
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
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 52.22s.  Build: 3.56s.  Install: 0.96s.  Post-install: 0.05s.  Total: 57.29s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5
==> Installing bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk [31/84]
==> No binary for bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
  Stage: 0.64s.  Install: 1.95s.  Post-install: 0.04s.  Total: 2.66s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
==> Installing expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq [32/84]
==> No binary for expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 9.03s.  Build: 4.94s.  Install: 0.52s.  Post-install: 0.04s.  Total: 14.94s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
==> Installing sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2 [33/84]
==> No binary for sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 6.40s.  Build: 1m 0.39s.  Install: 0.30s.  Post-install: 0.07s.  Total: 1m 7.62s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ovbmxorolkmr7pi42bomvgu7nkd5jnl2
==> Installing gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo [34/84]
==> No binary for gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 8.53s.  Build: 2.22s.  Install: 1.07s.  Post-install: 0.04s.  Total: 12.38s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
==> Installing libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac [35/84]
==> No binary for libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 11.88s.  Build: 1.60s.  Install: 0.83s.  Post-install: 0.04s.  Total: 15.05s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
==> Installing tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g [36/84]
==> No binary for tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 48.69s.  Build: 3.84s.  Install: 0.91s.  Post-install: 0.05s.  Total: 54.08s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-3e6ko2m56mvbypyiotkyti5jxgge5k5g
==> Installing perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm [37/84]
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
  Stage: 2.15s.  Configure: 1m 13.46s.  Build: 25.19s.  Install: 15.31s.  Post-install: 0.37s.  Total: 1m 56.55s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-rftqcvjfm4ni76etgevbtybydr2j5xtm
==> Installing libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf [38/84]
==> No binary for libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 8.06s.  Build: 1.17s.  Install: 0.36s.  Post-install: 0.03s.  Total: 9.99s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
==> Installing gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t [39/84]
==> No binary for gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b838228b3f8823a6c1eddf07297197c4db13f7e1b173b9ef93f3f945a63080b6.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
  Stage: 1.07s.  Autoreconf: 0.00s.  Configure: 2m 46.32s.  Build: 1m 56.66s.  Install: 27.69s.  Post-install: 0.29s.  Total: 5m 12.13s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-p7geomfybbwju2iiuvvvqzf2uqxpwo6t
==> Installing openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2 [40/84]
==> No binary for openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
  Stage: 0.84s.  Install: 29.45s.  Post-install: 0.07s.  Total: 30.43s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6vzkerdnuwtjz3u7zn6gtldcc2mwr3i2
==> Installing autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw [41/84]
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
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 2.28s.  Build: 1.27s.  Install: 0.56s.  Post-install: 0.05s.  Total: 5.31s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-wfemchhs2dd36rxvdgbldq2i7xmet6sw
==> Installing libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf [42/84]
==> No binary for libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 9.58s.  Build: 1.84s.  Install: 0.33s.  Post-install: 0.04s.  Total: 12.20s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-pgrvqncrbin5ni44uxsafhjhfnpsfzpf
==> Installing openblas-0.3.24-al75v7tagrd7y4y7r6wtmrjp4242mem3 [43/84]
==> No binary for openblas-0.3.24-al75v7tagrd7y4y7r6wtmrjp4242mem3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ce/ceadc5065da97bd92404cac7254da66cc6eb192679cf1002098688978d4d5132.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.24-al75v7tagrd7y4y7r6wtmrjp4242mem3
  Stage: 1.33s.  Edit: 0.00s.  Build: 1m 15.02s.  Install: 2.84s.  Post-install: 0.08s.  Total: 1m 19.35s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.24-al75v7tagrd7y4y7r6wtmrjp4242mem3
==> Installing hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass [44/84]
==> No binary for hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 23.17s.  Build: 6.00s.  Install: 1.41s.  Post-install: 0.10s.  Total: 31.31s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-ehbhwdw2ysga3z2hoinqrmyl6mzukass
==> Installing bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt [45/84]
==> No binary for bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 43.19s.  Build: 1.98s.  Install: 1.58s.  Post-install: 0.07s.  Total: 47.49s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-fxbfxwhas7kztvq2jpopzdbpe522cyjt
==> Installing curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i [46/84]
==> No binary for curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
  Stage: 0.95s.  Autoreconf: 0.00s.  Configure: 35.71s.  Build: 6.92s.  Install: 1.02s.  Post-install: 0.09s.  Total: 44.79s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-2qztoydm4iztj5vtvx7pkspjbdccuv3i
==> Installing automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu [47/84]
==> No binary for automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 3.47s.  Build: 0.45s.  Install: 0.29s.  Post-install: 0.05s.  Total: 4.73s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-dwkvh7oyxnojdpkcrgtix7hvtz2l4gmu
==> Installing python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7 [48/84]
==> No binary for python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
  Stage: 1.22s.  Configure: 1m 1.74s.  Build: 19.13s.  Install: 10.38s.  Post-install: 1.05s.  Total: 1m 33.62s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ufeekpul6kdegx3yubwupggdpfwpz5d7
==> Installing krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7 [49/84]
==> No binary for krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 28.49s.  Build: 17.31s.  Install: 2.27s.  Post-install: 0.07s.  Total: 49.21s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-7qdqhatspzhjrkm6gfw574y3plyln5r7
==> Installing cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx [50/84]
==> No binary for cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
  Stage: 0.98s.  Bootstrap: 1m 9.61s.  Build: 1m 2.60s.  Install: 1.60s.  Post-install: 0.39s.  Total: 2m 15.25s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-l2fyfudxqbiwftl77psj3j5czuppowfx
==> Installing numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk [51/84]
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
  Stage: 0.27s.  Autoreconf: 4.78s.  Configure: 5.23s.  Build: 1.56s.  Install: 0.54s.  Post-install: 0.04s.  Total: 12.52s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-n5fvgjjkyxgyujboybpzrhwk2ptp73sk
==> Installing libevent-2.1.12-2mo7qtoo2nkf2tuh4j57xkr5qnceodvc [52/84]
==> No binary for libevent-2.1.12-2mo7qtoo2nkf2tuh4j57xkr5qnceodvc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-2mo7qtoo2nkf2tuh4j57xkr5qnceodvc
  Stage: 0.36s.  Autoreconf: 5.76s.  Configure: 19.41s.  Build: 3.50s.  Install: 0.70s.  Post-install: 0.05s.  Total: 29.89s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2mo7qtoo2nkf2tuh4j57xkr5qnceodvc
==> Installing esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir [53/84]
==> No binary for esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir
  Stage: 18.28s.  Install: 0.42s.  Post-install: 0.83s.  Total: 19.60s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-s5s4tct45vabx6jrexe5z3fpjfpq6eir
==> Installing ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e [54/84]
==> No binary for ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e
  Stage: 0.28s.  Configure: 20.17s.  Install: 0.01s.  Post-install: 0.05s.  Total: 20.62s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-mxy2oljolbw736doh7qif43vnn6mpd3e
==> Installing py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukcsovg [55/84]
==> No binary for py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukcsovg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukcsovg
  Stage: 0.39s.  Install: 2.23s.  Post-install: 0.15s.  Total: 2.88s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-6togh2lzdogfwdkvnwbvibt7iukcsovg
==> Installing openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex [56/84]
==> No binary for openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 52.18s.  Build: 3.11s.  Install: 0.46s.  Post-install: 0.05s.  Total: 56.31s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-nk5higgdms4u7nqukdy2pcb2kh52hoex
==> Installing arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc [57/84]
==> No binary for arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc
  Stage: 0.29s.  Cmake: 0.32s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 0.89s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-lkuzndih44yon5tywdu22vfvuuoluucc
==> Installing metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn [58/84]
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
  Stage: 0.46s.  Cmake: 1.03s.  Build: 1.54s.  Install: 0.19s.  Post-install: 0.04s.  Total: 3.35s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vr2nn4uo45eyxclbnn2xwsp7loewr3rn
==> Installing netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu [59/84]
==> No binary for netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
  Stage: 0.63s.  Cmake: 7.44s.  Build: 32.26s.  Install: 1.00s.  Post-install: 0.06s.  Total: 41.47s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-uic5a33sqv4zzny46g3qeaw5bmmuclsu
==> Installing libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo [60/84]
==> No binary for libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
  Stage: 0.47s.  Cmake: 0.76s.  Build: 0.85s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.35s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7vvgsthh5f2dv5i32tps2gf6osibg5zo
==> Installing snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax [61/84]
==> No binary for snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
  Stage: 0.38s.  Cmake: 3.86s.  Build: 1.19s.  Install: 0.08s.  Post-install: 0.04s.  Total: 5.64s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-d25vugc2mqvhw7ramjkyu6tw3d2eqmax
==> Installing googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6 [62/84]
==> No binary for googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6
  Stage: 0.28s.  Cmake: 1.13s.  Build: 8.64s.  Install: 0.15s.  Post-install: 0.04s.  Total: 10.34s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w5wc5prf5ofcx5buetxwuuc6fq7ctgj6
==> Installing pmix-5.0.1-wi7kigltrbh37mtaon3xiq36alkx3og5 [63/84]
==> No binary for pmix-5.0.1-wi7kigltrbh37mtaon3xiq36alkx3og5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-wi7kigltrbh37mtaon3xiq36alkx3og5
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 38.07s.  Build: 1m 5.58s.  Install: 6.56s.  Post-install: 0.10s.  Total: 1m 51.36s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-wi7kigltrbh37mtaon3xiq36alkx3og5
==> Installing py-setuptools-68.0.0-ciiaobkusy4fq55aohzzcl6tsdsxhjk3 [64/84]
==> No binary for py-setuptools-68.0.0-ciiaobkusy4fq55aohzzcl6tsdsxhjk3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-ciiaobkusy4fq55aohzzcl6tsdsxhjk3
  Stage: 0.27s.  Install: 0.80s.  Post-install: 0.09s.  Total: 1.23s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-ciiaobkusy4fq55aohzzcl6tsdsxhjk3
==> Installing py-wheel-0.41.2-vzkb5vvezg4rnoat2luacjlcudziw7nj [65/84]
==> No binary for py-wheel-0.41.2-vzkb5vvezg4rnoat2luacjlcudziw7nj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-vzkb5vvezg4rnoat2luacjlcudziw7nj
  Stage: 0.31s.  Install: 0.51s.  Post-install: 0.04s.  Total: 0.96s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-vzkb5vvezg4rnoat2luacjlcudziw7nj
==> Installing Tpmumps-3.0.4-dtlh2iombj7kc3qmauej4yzksse3m7rp [66/84]
==> No binary for Tpmumps-3.0.4-dtlh2iombj7kc3qmauej4yzksse3m7rp found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-dtlh2iombj7kc3qmauej4yzksse3m7rp
  Stage: 1.13s.  Autoreconf: 0.56s.  Configure: 7.03s.  Build: 13.86s.  Install: 0.26s.  Post-install: 0.07s.  Total: 23.04s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-dtlh2iombj7kc3qmauej4yzksse3m7rp
==> Installing c-blosc-1.21.5-hxujfdikxfeigutuvdklevqr3pnzjmpj [67/84]
==> No binary for c-blosc-1.21.5-hxujfdikxfeigutuvdklevqr3pnzjmpj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-hxujfdikxfeigutuvdklevqr3pnzjmpj
  Stage: 0.37s.  Cmake: 0.54s.  Build: 0.86s.  Install: 0.12s.  Post-install: 0.04s.  Total: 2.02s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-hxujfdikxfeigutuvdklevqr3pnzjmpj
==> Installing openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on [68/84]
==> No binary for openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f7/f740994485516deb63b5311af122c265179f5328a0d857a567b85db00b11e415.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on
  Stage: 2.40s.  Autoreconf: 0.01s.  Configure: 3m 35.49s.  Build: 3m 20.44s.  Install: 25.92s.  Post-install: 0.12s.  Total: 7m 24.71s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on
==> Installing py-cython-3.0.4-646hpll6ebr6ajsfg3izjmvg4c3ah3ty [69/84]
==> No binary for py-cython-3.0.4-646hpll6ebr6ajsfg3izjmvg4c3ah3ty found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-646hpll6ebr6ajsfg3izjmvg4c3ah3ty
  Stage: 0.47s.  Install: 2m 34.51s.  Post-install: 0.13s.  Total: 2m 35.24s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-646hpll6ebr6ajsfg3izjmvg4c3ah3ty
==> Installing py-flit-core-3.9.0-22xtct435blvts6u7bjzu5pbxpmuu76f [70/84]
==> No binary for py-flit-core-3.9.0-22xtct435blvts6u7bjzu5pbxpmuu76f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-22xtct435blvts6u7bjzu5pbxpmuu76f
  Stage: 0.36s.  Install: 0.68s.  Post-install: 0.06s.  Total: 1.17s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-22xtct435blvts6u7bjzu5pbxpmuu76f
==> Installing ipopt-3.14.5-dn7pnw7bmehc3342qa3uo5snjgcmjzor [71/84]
==> No binary for ipopt-3.14.5-dn7pnw7bmehc3342qa3uo5snjgcmjzor found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-dn7pnw7bmehc3342qa3uo5snjgcmjzor
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 14.19s.  Build: 1m 47.26s.  Install: 1.00s.  Post-install: 0.05s.  Total: 2m 3.08s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-dn7pnw7bmehc3342qa3uo5snjgcmjzor
==> Installing parmetis-4.0.3-hgpdaas2ru5uomzhkz3mejuaghmfehdm [72/84]
==> No binary for parmetis-4.0.3-hgpdaas2ru5uomzhkz3mejuaghmfehdm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-hgpdaas2ru5uomzhkz3mejuaghmfehdm
  Stage: 0.57s.  Cmake: 0.75s.  Build: 1.55s.  Install: 0.16s.  Post-install: 0.04s.  Total: 3.26s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-hgpdaas2ru5uomzhkz3mejuaghmfehdm
==> Installing hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk [73/84]
==> No binary for hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk
  Stage: 1.14s.  Cmake: 21.01s.  Build: 22.87s.  Install: 0.60s.  Post-install: 0.17s.  Total: 45.91s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk
==> Installing parallel-netcdf-1.12.3-tjwdxoxazy3qtwj53fondwbom3z3ejdk [74/84]
==> No binary for parallel-netcdf-1.12.3-tjwdxoxazy3qtwj53fondwbom3z3ejdk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-tjwdxoxazy3qtwj53fondwbom3z3ejdk
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 31.74s.  Build: 33.37s.  Install: 1.58s.  Post-install: 0.07s.  Total: 1m 7.34s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-tjwdxoxazy3qtwj53fondwbom3z3ejdk
==> Installing py-packaging-23.1-ry6wkx7knvnp7mv4x33jlvtfpm2wycwy [75/84]
==> No binary for py-packaging-23.1-ry6wkx7knvnp7mv4x33jlvtfpm2wycwy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-ry6wkx7knvnp7mv4x33jlvtfpm2wycwy
  Stage: 0.38s.  Install: 0.61s.  Post-install: 0.04s.  Total: 1.17s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-ry6wkx7knvnp7mv4x33jlvtfpm2wycwy
==> Installing cgns-4.4.0-zbjl5ge2vf2f53zvetgm2mx5q24uwtvq [76/84]
==> No binary for cgns-4.4.0-zbjl5ge2vf2f53zvetgm2mx5q24uwtvq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-zbjl5ge2vf2f53zvetgm2mx5q24uwtvq
  Stage: 0.36s.  Cmake: 2.51s.  Build: 26.63s.  Install: 0.31s.  Post-install: 0.05s.  Total: 30.05s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-zbjl5ge2vf2f53zvetgm2mx5q24uwtvq
==> Installing matio-1.5.17-q5jgq2l4seonxhgvverclfpziek2sblc [77/84]
==> No binary for matio-1.5.17-q5jgq2l4seonxhgvverclfpziek2sblc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-q5jgq2l4seonxhgvverclfpziek2sblc
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 9.78s.  Build: 15.65s.  Install: 0.38s.  Post-install: 0.05s.  Total: 26.66s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-q5jgq2l4seonxhgvverclfpziek2sblc
==> Installing netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt [78/84]
==> No binary for netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt
  Stage: 1.18s.  Autoreconf: 0.00s.  Configure: 29.83s.  Build: 15.24s.  Install: 2.03s.  Post-install: 0.06s.  Total: 48.50s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt
==> Installing py-pyproject-metadata-0.7.1-2amqbwodwbaonjolfxdpunmpm57hdtgo [79/84]
==> No binary for py-pyproject-metadata-0.7.1-2amqbwodwbaonjolfxdpunmpm57hdtgo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-2amqbwodwbaonjolfxdpunmpm57hdtgo
  Stage: 0.22s.  Install: 0.81s.  Post-install: 0.04s.  Total: 1.14s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-2amqbwodwbaonjolfxdpunmpm57hdtgo
==> Installing trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f [80/84]
==> No binary for trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f
  Stage: 6.04s.  Cmake: 20.27s.  Build: 10m 40.80s.  Install: 3.57s.  Post-install: 1.01s.  Total: 11m 12.25s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f
==> Installing py-numpy-1.26.1-ryy2nrdmwfiebrh263tgkkpkhkv36xc3 [81/84]
==> No binary for py-numpy-1.26.1-ryy2nrdmwfiebrh263tgkkpkhkv36xc3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c8/c8c6c72d4a9f831f328efb1312642a1cafafaa88981d9ab76368d50d07d93cbe.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.1-ryy2nrdmwfiebrh263tgkkpkhkv36xc3
  Stage: 1.43s.  Install: 53.42s.  Post-install: 0.22s.  Total: 55.20s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.1-ryy2nrdmwfiebrh263tgkkpkhkv36xc3
==> Installing nlopt-2.7.0-i63xzg6dkkq2ubl4ml7r3zj34ym5axfq [82/84]
==> No binary for nlopt-2.7.0-i63xzg6dkkq2ubl4ml7r3zj34ym5axfq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-i63xzg6dkkq2ubl4ml7r3zj34ym5axfq
  Stage: 0.74s.  Cmake: 5.63s.  Build: 7.80s.  Install: 0.19s.  Post-install: 0.05s.  Total: 14.54s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-i63xzg6dkkq2ubl4ml7r3zj34ym5axfq
==> Installing platoengine-develop-wgoghorf4ej2res3nyuwyeepxmavfkzk [83/84]
==> No binary for platoengine-develop-wgoghorf4ej2res3nyuwyeepxmavfkzk found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-wgoghorf4ej2res3nyuwyeepxmavfkzk
  Stage: 0.00s.  Cmake: 4.76s.  Build: 1m 25.10s.  Install: 0.58s.  Post-install: 0.20s.  Total: 1m 30.85s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-wgoghorf4ej2res3nyuwyeepxmavfkzk
==> Installing platoanalyze-develop-qgrrzgb2dj65fy6vcix75gpzxyya3q62 [84/84]
==> No binary for platoanalyze-develop-qgrrzgb2dj65fy6vcix75gpzxyya3q62 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-qgrrzgb2dj65fy6vcix75gpzxyya3q62
  Stage: 0.00s.  Cmake: 3.52s.  Build: 6m 59.93s.  Install: 0.80s.  Post-install: 0.24s.  Total: 7m 4.70s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-qgrrzgb2dj65fy6vcix75gpzxyya3q62
==> Updating view at /projects/MFNT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/MFNT_Morph/engine/spack-build-wgoghor
Test project /projects/MFNT_Morph/engine/spack-build-wgoghor
      Start  1: PlatoTools_UnitTester
 1/26 Test  #1: PlatoTools_UnitTester .................................   Passed    0.21 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/26 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.95 sec
      Start  3: Plato_Operations_UnitTester
 3/26 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.26 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/26 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/26 Test  #5: PlatoMainUnitTester ...................................   Passed   14.49 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/26 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    8.05 sec
      Start  7: Analyze_MassProp3D_MMA
 7/26 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  141.99 sec
      Start  8: Analyze_CompMin2D_OC
 8/26 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    5.04 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/26 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   38.76 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/26 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.75 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/26 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.36 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/26 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  114.04 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/26 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.04 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/26 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed   84.23 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/26 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  126.66 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/26 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  126.79 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/26 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.54 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/26 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.58 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/26 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.56 sec
      Start 20: Analyze_Uncertain_Load_OC
20/26 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    0.58 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/26 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   34.17 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/26 Test #22: Analyze_Tmech_Opt_MMA .................................***Failed  351.84 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/26 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  353.05 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/26 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    6.31 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/26 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   80.09 sec
      Start 26: Analyze_ParallelESP_MMA
26/26 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.31 sec

65% tests passed, 9 tests failed out of 26

Label Time Summary:
large     = 501.13 sec*proc (4 tests)
medium    = 484.27 sec*proc (8 tests)
small     =  21.54 sec*proc (7 tests)

Total Test time (real) = 1555.68 sec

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
Output from these tests are in: /projects/MFNT_Morph/engine/spack-build-wgoghor/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Internal ctest changing into directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb
Test project /projects/MFNT_Morph/analyze/spack-build-qgrrzgb
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.17 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    2.20 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    2.19 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................***Failed    2.18 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.24 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.24 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.18 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................***Failed    2.19 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................***Failed    2.19 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................***Failed    2.20 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.17 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.18 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.25 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................***Failed    2.19 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    2.19 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    2.19 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    2.19 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    2.19 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    2.18 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    2.19 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    2.19 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    2.19 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    2.20 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    2.18 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.32 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    2.19 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    2.19 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    2.19 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.23 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   10.64 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

29% tests passed, 22 tests failed out of 31

Total Test time (real) =  58.45 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	  2 - runBLASUnitTests (Failed)
	  3 - runElectroThermalUnitTests (Failed)
	  4 - runEllipticNitscheUnitTests (Failed)
	  8 - runReadDataUnitTests (Failed)
	  9 - runPlatoSpatialModelUnitTests (Failed)
	 10 - runElementUnitTests (Failed)
	 14 - runThermostaticUnitTests (Failed)
	 15 - runElastostaticUnitTests (Failed)
	 16 - runElastic_Tet10UnitTests (Failed)
	 17 - runThermoelasticUnitTests (Failed)
	 18 - runAugLagStressUnitTests (Failed)
	 19 - runElectrostaticsUnitTests (Failed)
	 20 - runElectroelasticUnitTests (Failed)
	 21 - runSolutionFunctionUnitTests (Failed)
	 22 - runSolverInterfaceUnitTests (Failed)
	 23 - runAugLagStressCriterionUnitTests (Failed)
	 24 - runMultipointConstraintUnitTests (Failed)
	 26 - runElastostaticTotalLagrangianUnitTests (Failed)
	 27 - runThermoelastostaticTotalLagrangianUnitTests (Failed)
	 28 - runHelmholtzFilterUnitTests (Failed)
	 30 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
