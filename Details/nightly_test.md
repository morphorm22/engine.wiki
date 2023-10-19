Building MORIS version of Plato!
Cloning into 'spack'...
Cloning into 'engine'...
Updating files:  90% (1189/1312)Updating files:  91% (1194/1312)Updating files:  92% (1208/1312)Updating files:  93% (1221/1312)Updating files:  94% (1234/1312)Updating files:  95% (1247/1312)Updating files:  96% (1260/1312)Updating files:  97% (1273/1312)Updating files:  98% (1286/1312)Updating files:  99% (1299/1312)Updating files: 100% (1312/1312)Updating files: 100% (1312/1312), done.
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
 -   aatrfh7  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   anqwv5b      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   4gcwmxo      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   kuvt6e6          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   jj36rlw              ^nghttp2@1.52.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ukvyih4          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   j4rskoy          ^zlib-ng@2.1.3%gcc@11.4.0+compat+opt build_system=autotools patches=299b958,ae9077a,b692621 arch=linux-ubuntu22.04-cascadelake
 -   drskx2e      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4sjzepp      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   d4wkejn      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   haizc2n      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   q6alekf          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   35fdkfq          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   rjts3zd          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5xt74mm              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zj22n2o          ^moris@main%gcc@11.4.0+default~examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   telkddn              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   gaf2ehg              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vodnxbk              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   mikumam              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   dmkf6et          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   yqmfcwu              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t6kdwls                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x4j4fsb          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2euhn6o          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   h6qrjtp              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   bul7szu                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   ols3oxx                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   udhkozf                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uqlxv3p              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4gowwo5                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aqphx2o                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   alkcvth                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   vajisge                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   et6z3se              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   636vszt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   bftckov              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2iccqkm                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qymienj          ^py-numpy@1.25.2%gcc@11.4.0+blas+lapack build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   uoxea3j              ^py-cython@0.29.36%gcc@11.4.0 build_system=python_pip patches=c4369ad arch=linux-ubuntu22.04-cascadelake
 -   llnwlac              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mfrhjip              ^py-setuptools@63.4.3%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   5uf3h5p              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ct7uk3c      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   66bkjih          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   juspylc              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gmasvbw          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   a474bb7              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aqkjrth                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gg2cme7          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   esaurx4          ^gettext@0.22.3%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ay7liyd              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   u2ornl5              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   canvasn              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   epjjuoj                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   zsb5u3n          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   sfr32ms          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   33lvucc          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   e64dtre          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nbazdse          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   4s2gkao          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6do4n5r          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l34wpok          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   i547ud2      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   cgxaxnd          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   6uctddh          ^hdf5@1.14.2%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vjj4sfr          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   fys7dwx              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e6r7653                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ssyqupb          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tr67ctj          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   nznnawh          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   c3kancv              ^c-blosc@1.21.4%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   g4pbk2s                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   k3n6bnh                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   3bags3z              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   a23kgap              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   l5lbyck          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w5horug              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   7pp6n3u                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   h4rokcg          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   4x4mf4u          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2tdsgju              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   hste2gw              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   alfzfoy                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   opbfg3l                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7vg5wt3          ^superlu-dist@8.1.2%gcc@11.4.0~cuda~int64~ipo~openmp~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   makf4ow          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs [1/66]
==> No binary for gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
  Stage: 0.55s.  Install: 18.43s.  Post-install: 0.04s.  Total: 19.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/66]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.36s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 [3/66]
==> No binary for boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.83.0/source/boost_1_83_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
  Stage: 18.88s.  Install: 1m 14.25s.  Post-install: 1.77s.  Total: 1m 34.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
==> Installing zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4 [4/66]
==> No binary for zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.3.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1542.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1561.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1562.patch
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4
  Stage: 1.98s.  Autoreconf: 0.00s.  Configure: 4.77s.  Build: 1.07s.  Install: 0.11s.  Post-install: 0.04s.  Total: 8.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4
==> Installing zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb [5/66]
==> No binary for zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
  Stage: 0.50s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.32s.  Post-install: 0.04s.  Total: 13.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
==> Installing lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u [6/66]
==> No binary for lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
  Stage: 0.44s.  Edit: 0.00s.  Build: 1.39s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
==> Installing autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de [7/66]
==> No binary for autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.04s.  Install: 0.21s.  Post-install: 0.09s.  Total: 2.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de
==> Installing xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct [8/66]
==> No binary for xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 12.50s.  Build: 3.64s.  Install: 2.33s.  Post-install: 0.06s.  Total: 19.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
==> Installing zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf [9/66]
==> No binary for zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
  Stage: 1.18s.  Edit: 0.71s.  Build: 0.53s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
==> Installing pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd [10/66]
==> No binary for pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 5.09s.  Build: 1.22s.  Install: 0.43s.  Post-install: 0.04s.  Total: 7.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
==> Installing libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn [11/66]
==> No binary for libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 21.79s.  Build: 7.71s.  Install: 1.31s.  Post-install: 0.06s.  Total: 31.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
==> Installing libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw [12/66]
==> No binary for libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 7.52s.  Build: 0.81s.  Install: 0.22s.  Post-install: 0.04s.  Total: 8.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
==> Installing findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr [13/66]
==> No binary for findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 59.74s.  Build: 3.32s.  Install: 1.67s.  Post-install: 0.05s.  Total: 1m 5.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
==> Installing util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo [14/66]
==> No binary for util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 1.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
==> Installing berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi [15/66]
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
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 22.38s.  Build: 5.62s.  Install: 0.82s.  Post-install: 0.05s.  Total: 30.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi
==> Installing pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa [16/66]
==> No binary for pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
  Stage: 0.21s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
==> Installing nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45 [17/66]
==> No binary for nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/9877caa62bd72dde1331da38ce039dadb049817a01c3bdee809da15b754771b8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 15.12s.  Build: 2.73s.  Install: 0.52s.  Post-install: 0.04s.  Total: 18.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
==> Installing ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel [18/66]
==> No binary for ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 39.10s.  Build: 14.21s.  Install: 6.62s.  Post-install: 0.32s.  Total: 1m 0.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
==> Installing libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a [19/66]
==> No binary for libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-u2ornl54cgtvpzkn3sap2vexyoitrn3a/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 9.24s.  Build: 5.18s.  Install: 0.52s.  Post-install: 0.06s.  Total: 16.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a
==> Installing diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb [20/66]
==> No binary for diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 40.64s.  Build: 1.72s.  Install: 0.94s.  Post-install: 0.05s.  Total: 43.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
==> Installing readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 [21/66]
==> No binary for readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 9.77s.  Build: 1.10s.  Install: 0.18s.  Post-install: 0.04s.  Total: 11.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
==> Installing libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui [22/66]
==> No binary for libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 10.88s.  Build: 1.90s.  Install: 0.34s.  Post-install: 0.04s.  Total: 13.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
==> Installing bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk [23/66]
==> No binary for bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
  Stage: 0.39s.  Install: 1.89s.  Post-install: 0.04s.  Total: 2.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
==> Installing m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5 [24/66]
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
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 51.80s.  Build: 3.49s.  Install: 0.90s.  Post-install: 0.05s.  Total: 56.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5
==> Installing gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo [25/66]
==> No binary for gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 8.55s.  Build: 2.24s.  Install: 1.06s.  Post-install: 0.04s.  Total: 12.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
==> Installing tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w [26/66]
==> No binary for tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 48.17s.  Build: 3.75s.  Install: 0.98s.  Post-install: 0.05s.  Total: 53.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
==> Installing libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac [27/66]
==> No binary for libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 11.78s.  Build: 1.58s.  Install: 0.81s.  Post-install: 0.06s.  Total: 14.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
==> Installing perl-5.38.0-et6z3sekps3zbavx2h2bht4un724l5ht [28/66]
==> No binary for perl-5.38.0-et6z3sekps3zbavx2h2bht4un724l5ht found: installing from source
File cpan/Compress-Raw-Zlib/Makefile.PL is read-only; trying to patch anyway
File cpan/Compress-Raw-Zlib/Zlib.xs is read-only; trying to patch anyway
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-et6z3sekps3zbavx2h2bht4un724l5ht/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-et6z3sekps3zbavx2h2bht4un724l5ht/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-et6z3sekps3zbavx2h2bht4un724l5ht
  Stage: 1.20s.  Configure: 1m 12.73s.  Build: 25.15s.  Install: 15.21s.  Post-install: 0.43s.  Total: 1m 54.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-et6z3sekps3zbavx2h2bht4un724l5ht
==> Installing gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw [29/66]
==> No binary for gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.3.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
  Stage: 3.11s.  Autoreconf: 0.00s.  Configure: 2m 45.73s.  Build: 1m 55.92s.  Install: 27.29s.  Post-install: 0.28s.  Total: 5m 12.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
==> Installing libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf [30/66]
==> No binary for libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 7.97s.  Build: 1.23s.  Install: 0.35s.  Post-install: 0.03s.  Total: 9.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
==> Installing autoconf-2.69-bul7szux6vuste2fuyve53nqygr4gea6 [31/66]
==> No binary for autoconf-2.69-bul7szux6vuste2fuyve53nqygr4gea6 found: installing from source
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
==> autoconf: Successfully installed autoconf-2.69-bul7szux6vuste2fuyve53nqygr4gea6
  Stage: 0.95s.  Autoreconf: 0.00s.  Configure: 2.25s.  Build: 1.22s.  Install: 0.54s.  Post-install: 0.05s.  Total: 5.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-bul7szux6vuste2fuyve53nqygr4gea6
==> Installing libxcrypt-4.4.35-sfr32msuieiw3uiwpz777fsqpkn2jcgn [32/66]
==> No binary for libxcrypt-4.4.35-sfr32msuieiw3uiwpz777fsqpkn2jcgn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-sfr32msuieiw3uiwpz777fsqpkn2jcgn
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 9.52s.  Build: 1.86s.  Install: 0.35s.  Post-install: 0.04s.  Total: 12.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-sfr32msuieiw3uiwpz777fsqpkn2jcgn
==> Installing openssl-3.1.3-33lvucc4xvkrfqqsgu5xxnjuek2viq76 [33/66]
==> No binary for openssl-3.1.3-33lvucc4xvkrfqqsgu5xxnjuek2viq76 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.1.3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-33lvucc4xvkrfqqsgu5xxnjuek2viq76
  Stage: 1.90s.  Install: 29.16s.  Post-install: 0.07s.  Total: 31.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-33lvucc4xvkrfqqsgu5xxnjuek2viq76
==> Installing texinfo-7.0.3-opbfg3ltxzdrihgj53ejpi6qm4cxnavw [34/66]
==> No binary for texinfo-7.0.3-opbfg3ltxzdrihgj53ejpi6qm4cxnavw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-opbfg3ltxzdrihgj53ejpi6qm4cxnavw
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 35.59s.  Build: 3.84s.  Install: 1.66s.  Post-install: 0.10s.  Total: 42.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-opbfg3ltxzdrihgj53ejpi6qm4cxnavw
==> Installing bison-3.8.2-aqphx2oyh77v2mjsx72j5aow4rnexqrr [35/66]
==> No binary for bison-3.8.2-aqphx2oyh77v2mjsx72j5aow4rnexqrr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-aqphx2oyh77v2mjsx72j5aow4rnexqrr
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 42.99s.  Build: 1.91s.  Install: 1.58s.  Post-install: 0.07s.  Total: 47.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-aqphx2oyh77v2mjsx72j5aow4rnexqrr
==> Installing hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5 [36/66]
==> No binary for hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 23.06s.  Build: 5.99s.  Install: 1.40s.  Post-install: 0.10s.  Total: 31.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
==> Installing automake-1.16.5-ols3oxx2welzu6f67n562dlbzgusech7 [37/66]
==> No binary for automake-1.16.5-ols3oxx2welzu6f67n562dlbzgusech7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-ols3oxx2welzu6f67n562dlbzgusech7
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 3.42s.  Build: 0.43s.  Install: 0.28s.  Post-install: 0.05s.  Total: 4.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-ols3oxx2welzu6f67n562dlbzgusech7
==> Installing libevent-2.1.12-2iccqkmdgeiq2f7uwtcsi2shktc5lqu4 [38/66]
==> No binary for libevent-2.1.12-2iccqkmdgeiq2f7uwtcsi2shktc5lqu4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-2iccqkmdgeiq2f7uwtcsi2shktc5lqu4
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 18.77s.  Build: 3.50s.  Install: 0.69s.  Post-install: 0.05s.  Total: 23.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2iccqkmdgeiq2f7uwtcsi2shktc5lqu4
==> Installing curl-8.4.0-kuvt6e62zvesywr4piw7euz3btn2vq3v [39/66]
==> No binary for curl-8.4.0-kuvt6e62zvesywr4piw7euz3btn2vq3v found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.4.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-kuvt6e62zvesywr4piw7euz3btn2vq3v
  Stage: 3.26s.  Autoreconf: 0.00s.  Configure: 35.38s.  Build: 6.79s.  Install: 1.02s.  Post-install: 0.09s.  Total: 46.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-kuvt6e62zvesywr4piw7euz3btn2vq3v
==> Installing krb5-1.20.1-4gowwo5okhsulu2qe6kavnzojptm3ipd [40/66]
==> No binary for krb5-1.20.1-4gowwo5okhsulu2qe6kavnzojptm3ipd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-4gowwo5okhsulu2qe6kavnzojptm3ipd
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 27.99s.  Build: 17.26s.  Install: 2.25s.  Post-install: 0.07s.  Total: 48.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-4gowwo5okhsulu2qe6kavnzojptm3ipd
==> Installing numactl-2.0.14-h6qrjtpk35io72lfsancvrf5oeggiphx [41/66]
==> No binary for numactl-2.0.14-h6qrjtpk35io72lfsancvrf5oeggiphx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-h6qrjtpk35io72lfsancvrf5oeggiphx
  Stage: 0.23s.  Autoreconf: 4.64s.  Configure: 5.13s.  Build: 1.45s.  Install: 0.52s.  Post-install: 0.06s.  Total: 12.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-h6qrjtpk35io72lfsancvrf5oeggiphx
==> Installing gmp-6.2.1-2tdsgjuzlhynsefgdecucl4e6fbnzwtc [42/66]
==> No binary for gmp-6.2.1-2tdsgjuzlhynsefgdecucl4e6fbnzwtc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-2tdsgjuzlhynsefgdecucl4e6fbnzwtc
  Stage: 0.71s.  Autoreconf: 6.06s.  Configure: 28.02s.  Build: 10.71s.  Install: 1.05s.  Post-install: 0.04s.  Total: 46.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-2tdsgjuzlhynsefgdecucl4e6fbnzwtc
==> Installing pmix-5.0.1-bftckovmntwdydxga5dtmsj76szcxzsn [43/66]
==> No binary for pmix-5.0.1-bftckovmntwdydxga5dtmsj76szcxzsn found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.1/pmix-5.0.1.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-bftckovmntwdydxga5dtmsj76szcxzsn
  Stage: 2.44s.  Autoreconf: 0.00s.  Configure: 37.40s.  Build: 1m 4.89s.  Install: 6.51s.  Post-install: 0.10s.  Total: 1m 51.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-bftckovmntwdydxga5dtmsj76szcxzsn
==> Installing cmake-3.26.3-4gcwmxo4midzfpghkhmct5maje76zvyu [44/66]
==> No binary for cmake-3.26.3-4gcwmxo4midzfpghkhmct5maje76zvyu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-4gcwmxo4midzfpghkhmct5maje76zvyu
  Stage: 1.79s.  Bootstrap: 1m 8.85s.  Build: 1m 3.44s.  Install: 1.55s.  Post-install: 0.39s.  Total: 2m 16.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-4gcwmxo4midzfpghkhmct5maje76zvyu
==> Installing openssh-9.5p1-uqlxv3pwg5swb52ezfuoqccgrb5yejrj [45/66]
==> No binary for openssh-9.5p1-uqlxv3pwg5swb52ezfuoqccgrb5yejrj found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.5p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-uqlxv3pwg5swb52ezfuoqccgrb5yejrj
  Stage: 1.27s.  Autoreconf: 0.00s.  Configure: 51.29s.  Build: 3.06s.  Install: 0.42s.  Post-install: 0.05s.  Total: 56.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-uqlxv3pwg5swb52ezfuoqccgrb5yejrj
==> Installing mpfr-4.2.0-hste2gwwk436zxc7weezy2t4sxhvcehx [46/66]
==> No binary for mpfr-4.2.0-hste2gwwk436zxc7weezy2t4sxhvcehx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-hste2gwwk436zxc7weezy2t4sxhvcehx
  Stage: 0.51s.  Autoreconf: 9.57s.  Configure: 14.86s.  Build: 5.44s.  Install: 0.50s.  Post-install: 0.05s.  Total: 31.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-hste2gwwk436zxc7weezy2t4sxhvcehx
==> Installing metis-5.1.0-tr67ctjrqiukynuyaell3yszmfxp75ck [47/66]
==> No binary for metis-5.1.0-tr67ctjrqiukynuyaell3yszmfxp75ck found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-tr67ctjrqiukynuyaell3yszmfxp75ck
  Stage: 0.46s.  Cmake: 0.97s.  Build: 1.58s.  Install: 0.17s.  Post-install: 0.04s.  Total: 3.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-tr67ctjrqiukynuyaell3yszmfxp75ck
==> Installing snappy-1.1.10-k3n6bnh7p5zqbrpsv5xbu256h7i32g46 [48/66]
==> No binary for snappy-1.1.10-k3n6bnh7p5zqbrpsv5xbu256h7i32g46 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-k3n6bnh7p5zqbrpsv5xbu256h7i32g46
  Stage: 0.32s.  Cmake: 3.89s.  Build: 1.22s.  Install: 0.08s.  Post-install: 0.04s.  Total: 5.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-k3n6bnh7p5zqbrpsv5xbu256h7i32g46
==> Installing libaec-1.0.6-3bags3zxlqxbegt6f3oxi5i34tlk3pgg [49/66]
==> No binary for libaec-1.0.6-3bags3zxlqxbegt6f3oxi5i34tlk3pgg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-3bags3zxlqxbegt6f3oxi5i34tlk3pgg
  Stage: 0.36s.  Cmake: 0.76s.  Build: 0.80s.  Install: 0.13s.  Post-install: 0.04s.  Total: 2.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-3bags3zxlqxbegt6f3oxi5i34tlk3pgg
==> Installing eigen-3.4.0-vodnxbk3s6vhvvmsvhrxil4xk4mp5rnl [50/66]
==> No binary for eigen-3.4.0-vodnxbk3s6vhvvmsvhrxil4xk4mp5rnl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-vodnxbk3s6vhvvmsvhrxil4xk4mp5rnl
  Stage: 0.76s.  Cmake: 9.17s.  Build: 0.17s.  Install: 0.39s.  Post-install: 0.10s.  Total: 10.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-vodnxbk3s6vhvvmsvhrxil4xk4mp5rnl
==> Installing netlib-lapack-3.11.0-d4wkejnowjv7ux5f7m2v5m3tq4ipy4ai [51/66]
==> No binary for netlib-lapack-3.11.0-d4wkejnowjv7ux5f7m2v5m3tq4ipy4ai found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-d4wkejnowjv7ux5f7m2v5m3tq4ipy4ai
  Stage: 1.20s.  Cmake: 7.37s.  Build: 31.98s.  Install: 0.98s.  Post-install: 0.06s.  Total: 41.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-d4wkejnowjv7ux5f7m2v5m3tq4ipy4ai
==> Installing openmpi-4.1.3-2euhn6oqsnuhrixdi7wrvjzlcbvyyplu [52/66]
==> No binary for openmpi-4.1.3-2euhn6oqsnuhrixdi7wrvjzlcbvyyplu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-2euhn6oqsnuhrixdi7wrvjzlcbvyyplu
  Stage: 3.17s.  Autoreconf: 0.00s.  Configure: 3m 33.28s.  Build: 3m 18.59s.  Install: 25.89s.  Post-install: 0.12s.  Total: 7m 21.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-2euhn6oqsnuhrixdi7wrvjzlcbvyyplu
==> Installing c-blosc-1.21.4-c3kancvm3pjf4gv2ewhhphnrx7oaavqc [53/66]
==> No binary for c-blosc-1.21.4-c3kancvm3pjf4gv2ewhhphnrx7oaavqc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e7/e72bd03827b8564bbb3dc3ea0d0e689b4863871ce3861d946f2efd7a186ecf3e.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.4-c3kancvm3pjf4gv2ewhhphnrx7oaavqc
  Stage: 0.39s.  Cmake: 0.51s.  Build: 0.92s.  Install: 0.12s.  Post-install: 0.04s.  Total: 2.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-c3kancvm3pjf4gv2ewhhphnrx7oaavqc
==> Installing suite-sparse-5.13.0-4x4mf4uqsjtcafdmjkdasrwicweylhnu [54/66]
==> No binary for suite-sparse-5.13.0-4x4mf4uqsjtcafdmjkdasrwicweylhnu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-4x4mf4uqsjtcafdmjkdasrwicweylhnu
  Stage: 2.01s.  Install: 18.35s.  Post-install: 0.06s.  Total: 20.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-4x4mf4uqsjtcafdmjkdasrwicweylhnu
==> Installing superlu-5.3.0-mikumamr2bgzwb7zeabmudt5bi5efn2l [55/66]
==> No binary for superlu-5.3.0-mikumamr2bgzwb7zeabmudt5bi5efn2l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-mikumamr2bgzwb7zeabmudt5bi5efn2l
  Stage: 0.92s.  Cmake: 1.12s.  Build: 1.48s.  Install: 0.18s.  Post-install: 0.04s.  Total: 3.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-mikumamr2bgzwb7zeabmudt5bi5efn2l
==> Installing parallel-netcdf-1.12.3-l5lbyckzwllzxifm2xb6qdhuhbr23wtz [56/66]
==> No binary for parallel-netcdf-1.12.3-l5lbyckzwllzxifm2xb6qdhuhbr23wtz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-l5lbyckzwllzxifm2xb6qdhuhbr23wtz
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 31.18s.  Build: 33.33s.  Install: 1.58s.  Post-install: 0.07s.  Total: 1m 6.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-l5lbyckzwllzxifm2xb6qdhuhbr23wtz
==> Installing hdf5-1.14.2-6uctddh7n74vq6pcrgemzm5hv5blfwtl [57/66]
==> No binary for hdf5-1.14.2-6uctddh7n74vq6pcrgemzm5hv5blfwtl found: installing from source
==> Fetching https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.14/hdf5-1.14.2/src/hdf5-1.14.2.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.2-6uctddh7n74vq6pcrgemzm5hv5blfwtl
  Stage: 13.86s.  Cmake: 20.87s.  Build: 22.35s.  Install: 0.73s.  Post-install: 0.17s.  Total: 58.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-6uctddh7n74vq6pcrgemzm5hv5blfwtl
==> Installing parmetis-4.0.3-h4rokcgju6diw5n4vlqiv57zkdygmyzh [58/66]
==> No binary for parmetis-4.0.3-h4rokcgju6diw5n4vlqiv57zkdygmyzh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-h4rokcgju6diw5n4vlqiv57zkdygmyzh
  Stage: 0.44s.  Cmake: 0.73s.  Build: 1.54s.  Install: 0.15s.  Post-install: 0.05s.  Total: 3.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-h4rokcgju6diw5n4vlqiv57zkdygmyzh
==> Installing arpack-ng-3.8.0-gaf2ehggs355fvib2ofyuzvm76r743dg [59/66]
==> No binary for arpack-ng-3.8.0-gaf2ehggs355fvib2ofyuzvm76r743dg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-gaf2ehggs355fvib2ofyuzvm76r743dg
  Stage: 0.64s.  Cmake: 7.97s.  Build: 3.68s.  Install: 0.20s.  Post-install: 0.05s.  Total: 12.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-gaf2ehggs355fvib2ofyuzvm76r743dg
==> Installing matio-1.5.17-ssyqupb4dpsvzfxe56t72kpqbh2lh66g [60/66]
==> No binary for matio-1.5.17-ssyqupb4dpsvzfxe56t72kpqbh2lh66g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-ssyqupb4dpsvzfxe56t72kpqbh2lh66g
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 9.40s.  Build: 15.42s.  Install: 0.36s.  Post-install: 0.05s.  Total: 25.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-ssyqupb4dpsvzfxe56t72kpqbh2lh66g
==> Installing netcdf-c-4.9.2-nznnawhhmrfa3tkbuytbkrwxdfero7jd [61/66]
==> No binary for netcdf-c-4.9.2-nznnawhhmrfa3tkbuytbkrwxdfero7jd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-nznnawhhmrfa3tkbuytbkrwxdfero7jd
  Stage: 3.14s.  Autoreconf: 0.00s.  Configure: 28.75s.  Build: 15.19s.  Install: 1.94s.  Post-install: 0.06s.  Total: 49.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nznnawhhmrfa3tkbuytbkrwxdfero7jd
==> Installing cgns-4.4.0-cgxaxnd54zhujbzqdarkaha6epvh25xb [62/66]
==> No binary for cgns-4.4.0-cgxaxnd54zhujbzqdarkaha6epvh25xb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-cgxaxnd54zhujbzqdarkaha6epvh25xb
  Stage: 0.46s.  Cmake: 2.44s.  Build: 26.55s.  Install: 0.29s.  Post-install: 0.05s.  Total: 29.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-cgxaxnd54zhujbzqdarkaha6epvh25xb
==> Installing superlu-dist-8.1.2-7vg5wt32wxt3e5k5g7wlbwxpfondjt56 [63/66]
==> No binary for superlu-dist-8.1.2-7vg5wt32wxt3e5k5g7wlbwxpfondjt56 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b16c442bb01ea8b298c0aab9a2584aa4615d09786aac968cb2f3118c058206b.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.1.2-7vg5wt32wxt3e5k5g7wlbwxpfondjt56
  Stage: 0.76s.  Cmake: 9.33s.  Build: 9.28s.  Install: 0.32s.  Post-install: 0.11s.  Total: 19.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-7vg5wt32wxt3e5k5g7wlbwxpfondjt56
==> Installing armadillo-9.800.3-telkddntpyro5qhazny24suv7xipm3ct [64/66]
==> No binary for armadillo-9.800.3-telkddntpyro5qhazny24suv7xipm3ct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-telkddntpyro5qhazny24suv7xipm3ct
  Stage: 0.99s.  Cmake: 0.68s.  Build: 0.70s.  Install: 0.13s.  Post-install: 0.10s.  Total: 2.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-telkddntpyro5qhazny24suv7xipm3ct
==> Installing trilinos-14.0.0-i547ud2gcde37evvmswjuams6pol4ztz [65/66]
==> No binary for trilinos-14.0.0-i547ud2gcde37evvmswjuams6pol4ztz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-i547ud2gcde37evvmswjuams6pol4ztz
  Stage: 14.80s.  Cmake: 20.70s.  Build: 10m 47.47s.  Install: 3.48s.  Post-install: 1.09s.  Total: 11m 28.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-i547ud2gcde37evvmswjuams6pol4ztz
==> Installing moris-main-zj22n2orpj6irx3yj5rzxajsgsbjulbx [66/66]
==> No binary for moris-main-zj22n2orpj6irx3yj5rzxajsgsbjulbx found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-zj22n2orpj6irx3yj5rzxajsgsbjulbx
  Stage: 0.00s.  Cmake: 6.55s.  Build: 4m 35.03s.  Install: 5.48s.  Post-install: 2.99s.  Total: 4m 50.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-zj22n2orpj6irx3yj5rzxajsgsbjulbx
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-33lvucc4xvkrfqqsgu5xxnjuek2viq76
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-3bags3zxlqxbegt6f3oxi5i34tlk3pgg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
==> Installing pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 [11/73]
==> No binary for pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
  Stage: 0.95s.  Autoreconf: 0.00s.  Configure: 6.90s.  Build: 12.60s.  Install: 0.96s.  Post-install: 0.07s.  Total: 21.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-d4wkejnowjv7ux5f7m2v5m3tq4ipy4ai
==> Installing numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp [13/73]
==> No binary for numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 8.67s.  Build: 0.18s.  Install: 1.11s.  Post-install: 0.04s.  Total: 10.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-sfr32msuieiw3uiwpz777fsqpkn2jcgn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-k3n6bnh7p5zqbrpsv5xbu256h7i32g46
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-tr67ctjrqiukynuyaell3yszmfxp75ck
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-h6qrjtpk35io72lfsancvrf5oeggiphx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
==> Installing libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv [24/73]
==> No binary for libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 6.68s.  Build: 0.83s.  Install: 0.31s.  Post-install: 0.04s.  Total: 8.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-vodnxbk3s6vhvvmsvhrxil4xk4mp5rnl
==> Installing libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih [27/73]
==> No binary for libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 9.02s.  Build: 1.26s.  Install: 0.48s.  Post-install: 0.04s.  Total: 11.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-2tdsgjuzlhynsefgdecucl4e6fbnzwtc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2iccqkmdgeiq2f7uwtcsi2shktc5lqu4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-mikumamr2bgzwb7zeabmudt5bi5efn2l
==> Installing swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n [31/73]
==> No binary for swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n
  Stage: 0.97s.  Autoreconf: 0.00s.  Configure: 12.44s.  Build: 4.10s.  Install: 7.63s.  Post-install: 0.12s.  Total: 25.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-kuvt6e62zvesywr4piw7euz3btn2vq3v
==> Installing util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr [34/73]
==> No binary for util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 26.98s.  Build: 0.88s.  Install: 0.64s.  Post-install: 0.06s.  Total: 29.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
==> Installing Tpmumps-3.0.4-5xt74mm26h7lsklcj6oxmkaibwfx73hm [35/73]
==> No binary for Tpmumps-3.0.4-5xt74mm26h7lsklcj6oxmkaibwfx73hm found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-5xt74mm26h7lsklcj6oxmkaibwfx73hm
  Stage: 1.16s.  Autoreconf: 0.84s.  Configure: 7.58s.  Build: 13.81s.  Install: 0.28s.  Post-install: 0.04s.  Total: 23.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-5xt74mm26h7lsklcj6oxmkaibwfx73hm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-c3kancvm3pjf4gv2ewhhphnrx7oaavqc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
==> Installing libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf [39/73]
==> No binary for libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 9.87s.  Build: 1.24s.  Install: 0.51s.  Post-install: 0.06s.  Total: 12.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
==> Installing sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu [41/73]
==> No binary for sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu
==> Warning: Skipping build of python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo since sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu failed
==> Warning: Skipping build of py-cython-0.29.36-uoxea3jsjrlsf6q6ypkypxkbsrjw2b2w since python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo failed
==> Warning: Skipping build of py-numpy-1.25.2-qymienjzihpaubx2cssrz7cxhkdz2btk since py-cython-0.29.36-uoxea3jsjrlsf6q6ypkypxkbsrjw2b2w failed
==> Warning: Skipping build of nlopt-2.7.0-dmkf6etesfrfqtw4p2f7cs3hlmopkego since py-numpy-1.25.2-qymienjzihpaubx2cssrz7cxhkdz2btk failed
==> Warning: Skipping build of platoengine-develop-haizc2ndaifudxx3t3zugsldrtc3a67b since nlopt-2.7.0-dmkf6etesfrfqtw4p2f7cs3hlmopkego failed
==> Warning: Skipping build of py-setuptools-63.4.3-mfrhjiphkxlxsrhbjknhvmxck42pir74 since python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo failed
==> Warning: Skipping build of py-wheel-0.41.2-5uf3h5p3s3xvxejqhpne27jrw2xwee7r since python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo failed
==> Warning: Skipping build of esp-121Lin-drskx2ejgmdpymspz3rfwl6a6q56vgv2 since python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo failed
==> Warning: Skipping build of py-pip-23.1.2-llnwlacp6vt7m3qx432zbpwwklpfjixi since python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo failed
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-hste2gwwk436zxc7weezy2t4sxhvcehx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-4gcwmxo4midzfpghkhmct5maje76zvyu
==> Installing ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm [44/73]
==> No binary for ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
==> Installing expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq [47/73]
==> No binary for expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_5_0/expat-2.5.0.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
  Stage: 27.80s.  Autoreconf: 0.00s.  Configure: 8.74s.  Build: 4.89s.  Install: 0.51s.  Post-install: 0.04s.  Total: 42.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-4x4mf4uqsjtcafdmjkdasrwicweylhnu
==> Installing googletest-1.12.1-35fdkfqhrjqr3uik65bugiihpdw6uf6s [49/73]
==> No binary for googletest-1.12.1-35fdkfqhrjqr3uik65bugiihpdw6uf6s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-35fdkfqhrjqr3uik65bugiihpdw6uf6s
  Stage: 0.56s.  Cmake: 1.10s.  Build: 8.61s.  Install: 0.15s.  Post-install: 0.04s.  Total: 10.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-35fdkfqhrjqr3uik65bugiihpdw6uf6s
==> Error: platoengine-develop-haizc2ndaifudxx3t3zugsldrtc3a67b: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-bftckovmntwdydxga5dtmsj76szcxzsn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-4gowwo5okhsulu2qe6kavnzojptm3ipd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-uqlxv3pwg5swb52ezfuoqccgrb5yejrj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-2euhn6oqsnuhrixdi7wrvjzlcbvyyplu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-l5lbyckzwllzxifm2xb6qdhuhbr23wtz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-gaf2ehggs355fvib2ofyuzvm76r743dg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-6uctddh7n74vq6pcrgemzm5hv5blfwtl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-h4rokcgju6diw5n4vlqiv57zkdygmyzh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-telkddntpyro5qhazny24suv7xipm3ct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-ssyqupb4dpsvzfxe56t72kpqbh2lh66g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nznnawhhmrfa3tkbuytbkrwxdfero7jd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-cgxaxnd54zhujbzqdarkaha6epvh25xb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-7vg5wt32wxt3e5k5g7wlbwxpfondjt56
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-i547ud2gcde37evvmswjuams6pol4ztz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-zj22n2orpj6irx3yj5rzxajsgsbjulbx
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-33lvucc4xvkrfqqsgu5xxnjuek2viq76
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-3bags3zxlqxbegt6f3oxi5i34tlk3pgg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-h6qrjtpk35io72lfsancvrf5oeggiphx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-vodnxbk3s6vhvvmsvhrxil4xk4mp5rnl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-d4wkejnowjv7ux5f7m2v5m3tq4ipy4ai
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-2tdsgjuzlhynsefgdecucl4e6fbnzwtc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-35fdkfqhrjqr3uik65bugiihpdw6uf6s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-tr67ctjrqiukynuyaell3yszmfxp75ck
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-sfr32msuieiw3uiwpz777fsqpkn2jcgn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-k3n6bnh7p5zqbrpsv5xbu256h7i32g46
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2iccqkmdgeiq2f7uwtcsi2shktc5lqu4
==> Installing sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu [33/75]
==> No binary for sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu found: installing from source
==> Fetching https://www.sqlite.org/2023/sqlite-autoconf-3430200.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 6.37s.  Build: 59.95s.  Install: 0.32s.  Post-install: 0.06s.  Total: 1m 7.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-kuvt6e62zvesywr4piw7euz3btn2vq3v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-mikumamr2bgzwb7zeabmudt5bi5efn2l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-hste2gwwk436zxc7weezy2t4sxhvcehx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-5xt74mm26h7lsklcj6oxmkaibwfx73hm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-c3kancvm3pjf4gv2ewhhphnrx7oaavqc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-4gcwmxo4midzfpghkhmct5maje76zvyu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-4x4mf4uqsjtcafdmjkdasrwicweylhnu
==> Installing ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm [47/75]
==> No binary for ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 13.78s.  Build: 1m 46.15s.  Install: 1.05s.  Post-install: 0.05s.  Total: 2m 1.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
==> Installing arborx-v1.1-anqwv5bwlmufcauickcilydecelm2dhc [50/75]
==> No binary for arborx-v1.1-anqwv5bwlmufcauickcilydecelm2dhc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-anqwv5bwlmufcauickcilydecelm2dhc
  Stage: 0.61s.  Cmake: 0.34s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-anqwv5bwlmufcauickcilydecelm2dhc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-bftckovmntwdydxga5dtmsj76szcxzsn
==> Installing python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo [52/75]
==> No binary for python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.6/Python-3.11.6.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo
  Stage: 1.23s.  Configure: 1m 1.04s.  Build: 18.91s.  Install: 10.34s.  Post-install: 1.06s.  Total: 1m 32.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-4gowwo5okhsulu2qe6kavnzojptm3ipd
==> Installing py-pip-23.1.2-llnwlacp6vt7m3qx432zbpwwklpfjixi [54/75]
==> No binary for py-pip-23.1.2-llnwlacp6vt7m3qx432zbpwwklpfjixi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-llnwlacp6vt7m3qx432zbpwwklpfjixi
  Stage: 0.64s.  Install: 2.24s.  Post-install: 0.18s.  Total: 3.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-llnwlacp6vt7m3qx432zbpwwklpfjixi
==> Installing esp-121Lin-drskx2ejgmdpymspz3rfwl6a6q56vgv2 [55/75]
==> No binary for esp-121Lin-drskx2ejgmdpymspz3rfwl6a6q56vgv2 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-drskx2ejgmdpymspz3rfwl6a6q56vgv2
  Stage: 12.39s.  Install: 0.40s.  Post-install: 0.83s.  Total: 13.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-drskx2ejgmdpymspz3rfwl6a6q56vgv2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-uqlxv3pwg5swb52ezfuoqccgrb5yejrj
==> Installing py-wheel-0.41.2-5uf3h5p3s3xvxejqhpne27jrw2xwee7r [57/75]
==> No binary for py-wheel-0.41.2-5uf3h5p3s3xvxejqhpne27jrw2xwee7r found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-5uf3h5p3s3xvxejqhpne27jrw2xwee7r
  Stage: 0.63s.  Install: 0.46s.  Post-install: 0.04s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-5uf3h5p3s3xvxejqhpne27jrw2xwee7r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-2euhn6oqsnuhrixdi7wrvjzlcbvyyplu
==> Installing py-setuptools-63.4.3-mfrhjiphkxlxsrhbjknhvmxck42pir74 [59/75]
==> No binary for py-setuptools-63.4.3-mfrhjiphkxlxsrhbjknhvmxck42pir74 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/s/setuptools/setuptools-63.4.3.tar.gz
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-63.4.3-mfrhjiphkxlxsrhbjknhvmxck42pir74
  Stage: 0.91s.  Install: 1.81s.  Post-install: 0.09s.  Total: 2.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-63.4.3-mfrhjiphkxlxsrhbjknhvmxck42pir74
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-h4rokcgju6diw5n4vlqiv57zkdygmyzh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-gaf2ehggs355fvib2ofyuzvm76r743dg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-l5lbyckzwllzxifm2xb6qdhuhbr23wtz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-6uctddh7n74vq6pcrgemzm5hv5blfwtl
==> Installing py-cython-0.29.36-uoxea3jsjrlsf6q6ypkypxkbsrjw2b2w [64/75]
==> No binary for py-cython-0.29.36-uoxea3jsjrlsf6q6ypkypxkbsrjw2b2w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/41c0cfd2d754e383c9eeb95effc9aa4ab847d0c9747077ddd7c0dcb68c3bc01f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-cython/5712.patch
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-0.29.36-uoxea3jsjrlsf6q6ypkypxkbsrjw2b2w
  Stage: 0.86s.  Install: 46.80s.  Post-install: 0.12s.  Total: 47.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-0.29.36-uoxea3jsjrlsf6q6ypkypxkbsrjw2b2w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-7vg5wt32wxt3e5k5g7wlbwxpfondjt56
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-telkddntpyro5qhazny24suv7xipm3ct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-ssyqupb4dpsvzfxe56t72kpqbh2lh66g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-cgxaxnd54zhujbzqdarkaha6epvh25xb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nznnawhhmrfa3tkbuytbkrwxdfero7jd
==> Installing py-numpy-1.25.2-qymienjzihpaubx2cssrz7cxhkdz2btk [70/75]
==> No binary for py-numpy-1.25.2-qymienjzihpaubx2cssrz7cxhkdz2btk found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.25.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.25.2-qymienjzihpaubx2cssrz7cxhkdz2btk
  Stage: 1.37s.  Install: 2m 51.46s.  Post-install: 0.25s.  Total: 2m 53.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.25.2-qymienjzihpaubx2cssrz7cxhkdz2btk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-i547ud2gcde37evvmswjuams6pol4ztz
==> Installing nlopt-2.7.0-dmkf6etesfrfqtw4p2f7cs3hlmopkego [72/75]
==> No binary for nlopt-2.7.0-dmkf6etesfrfqtw4p2f7cs3hlmopkego found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-dmkf6etesfrfqtw4p2f7cs3hlmopkego
  Stage: 0.71s.  Cmake: 5.53s.  Build: 7.79s.  Install: 0.17s.  Post-install: 0.05s.  Total: 14.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-dmkf6etesfrfqtw4p2f7cs3hlmopkego
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-zj22n2orpj6irx3yj5rzxajsgsbjulbx
==> Installing platoengine-develop-haizc2ndaifudxx3t3zugsldrtc3a67b [74/75]
==> No binary for platoengine-develop-haizc2ndaifudxx3t3zugsldrtc3a67b found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-haizc2ndaifudxx3t3zugsldrtc3a67b
  Stage: 0.00s.  Cmake: 7.39s.  Build: 1m 42.79s.  Install: 0.88s.  Post-install: 0.53s.  Total: 1m 51.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-haizc2ndaifudxx3t3zugsldrtc3a67b
==> Installing platoanalyze-develop-aatrfh7sdnzflbur47vxt5nhzdqh4phv [75/75]
==> No binary for platoanalyze-develop-aatrfh7sdnzflbur47vxt5nhzdqh4phv found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-aatrfh7sdnzflbur47vxt5nhzdqh4phv
  Stage: 0.00s.  Cmake: 3.77s.  Build: 7m 1.44s.  Install: 0.79s.  Post-install: 0.22s.  Total: 7m 6.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-aatrfh7sdnzflbur47vxt5nhzdqh4phv
==> Updating view at /projects/NT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-haizc2n
Test project /projects/NT_Morph/engine/spack-build-haizc2n
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.19 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.87 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.24 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   56.09 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    1.43 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed   10.80 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  767.86 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.68 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed  177.93 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    9.34 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed  141.79 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  244.49 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    9.89 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed  647.69 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  1162.41 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  1162.17 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.50 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.59 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.57 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    0.56 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   48.33 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  2127.75 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  2126.21 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    6.98 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed  151.52 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.30 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 2971.77 sec*proc (4 tests)
medium    = 3253.29 sec*proc (8 tests)
small     =  27.54 sec*proc (7 tests)

Total Test time (real) = 8865.23 sec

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
Output from these tests are in: /projects/NT_Morph/engine/spack-build-haizc2n/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-aatrfh7
Test project /projects/NT_Morph/analyze/spack-build-aatrfh7
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.28 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................   Passed    0.26 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................   Passed    0.27 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................   Passed    0.29 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.24 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.23 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.17 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................   Passed    0.25 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................   Passed    0.28 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................   Passed    0.25 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.17 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.17 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.23 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................   Passed    0.28 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................   Passed    0.29 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................   Passed    0.31 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................   Passed    0.25 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................   Passed    0.33 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................   Passed    0.26 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................   Passed    0.24 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................   Passed    0.25 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................   Passed    0.32 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............   Passed    0.28 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................   Passed    0.27 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.29 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........   Passed    0.26 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...   Passed    0.28 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................   Passed    0.31 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.23 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   10.55 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

94% tests passed, 2 tests failed out of 31

Total Test time (real) =  20.13 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	 30 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/analyze/spack-build-aatrfh7/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building plain Plato!
Cloning into 'spack'...
Cloning into 'engine'...
Updating files:  90% (1189/1312)Updating files:  91% (1194/1312)Updating files:  92% (1208/1312)Updating files:  93% (1221/1312)Updating files:  94% (1234/1312)Updating files:  95% (1247/1312)Updating files:  96% (1260/1312)Updating files:  97% (1273/1312)Updating files:  98% (1286/1312)Updating files:  99% (1299/1312)Updating files: 100% (1312/1312)Updating files: 100% (1312/1312), done.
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
 -   myd2csx  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/MFNT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   anqwv5b      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   4gcwmxo      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   kuvt6e6          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   jj36rlw              ^nghttp2@1.52.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ukvyih4          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   j4rskoy          ^zlib-ng@2.1.3%gcc@11.4.0+compat+opt build_system=autotools patches=299b958,ae9077a,b692621 arch=linux-ubuntu22.04-cascadelake
 -   drskx2e      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4sjzepp      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   d4wkejn      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   qvkswsa      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/MFNT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   35fdkfq          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   rjts3zd          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5xt74mm              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dmkf6et          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   yqmfcwu              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t6kdwls                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x4j4fsb          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wfqm2kf          ^openmpi@4.1.6%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   h6qrjtp              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   bul7szu                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   ols3oxx                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   udhkozf                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uqlxv3p              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4gowwo5                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aqphx2o                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   alkcvth                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   vajisge                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   et6z3se              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   636vszt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   bftckov              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2iccqkm                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qymienj          ^py-numpy@1.25.2%gcc@11.4.0+blas+lapack build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   uoxea3j              ^py-cython@0.29.36%gcc@11.4.0 build_system=python_pip patches=c4369ad arch=linux-ubuntu22.04-cascadelake
 -   llnwlac              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mfrhjip              ^py-setuptools@63.4.3%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   5uf3h5p              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ct7uk3c      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   66bkjih          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   juspylc              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gmasvbw          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   a474bb7              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aqkjrth                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gg2cme7          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   esaurx4          ^gettext@0.22.3%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ay7liyd              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   u2ornl5              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   canvasn              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   epjjuoj                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   zsb5u3n          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   sfr32ms          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   33lvucc          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   e64dtre          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nbazdse          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   4s2gkao          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6do4n5r          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l34wpok          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   7pwzmxm      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   kl76fyv          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7caoi6e              ^hdf5@1.14.2%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vjj4sfr          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   fys7dwx              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e6r7653                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xn2nx64          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tr67ctj          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   pgqk7dm          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   c3kancv              ^c-blosc@1.21.4%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   g4pbk2s                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   k3n6bnh                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   3bags3z              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   a23kgap              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   vwr2gnu          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w5horug              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   7pp6n3u                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nisvqcm          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   makf4ow          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs [1/78]
==> No binary for gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
  Stage: 0.55s.  Install: 18.19s.  Post-install: 0.04s.  Total: 18.80s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/78]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.37s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.43s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf [3/78]
==> No binary for boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.83.0/source/boost_1_83_0.tar.bz2
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
  Stage: 20.71s.  Install: 45.26s.  Post-install: 1.77s.  Total: 1m 7.79s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
==> Installing lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u [4/78]
==> No binary for lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
  Stage: 0.45s.  Edit: 0.00s.  Build: 1.43s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.12s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
==> Installing libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn [5/78]
==> No binary for libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 21.65s.  Build: 7.68s.  Install: 1.29s.  Post-install: 0.06s.  Total: 31.31s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
==> Installing util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo [6/78]
==> No binary for util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 1.91s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
==> Installing pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 [7/78]
==> No binary for pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 6.86s.  Build: 12.69s.  Install: 0.96s.  Post-install: 0.06s.  Total: 21.29s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
==> Installing zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4 [8/78]
==> No binary for zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.3.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1542.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1561.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1562.patch
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4
  Stage: 2.07s.  Autoreconf: 0.00s.  Configure: 4.69s.  Build: 1.04s.  Install: 0.12s.  Post-install: 0.05s.  Total: 8.02s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4
==> Installing xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct [9/78]
==> No binary for xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 12.59s.  Build: 3.65s.  Install: 2.30s.  Post-install: 0.06s.  Total: 19.22s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
==> Installing libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv [10/78]
==> No binary for libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 6.70s.  Build: 0.73s.  Install: 0.31s.  Post-install: 0.04s.  Total: 8.12s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
==> Installing berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi [11/78]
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
  Stage: 1.38s.  Autoreconf: 0.00s.  Configure: 22.24s.  Build: 5.62s.  Install: 0.82s.  Post-install: 0.05s.  Total: 30.17s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi
==> Installing findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr [12/78]
==> No binary for findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 1m 0.23s.  Build: 3.36s.  Install: 1.79s.  Post-install: 0.05s.  Total: 1m 5.94s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
==> Installing zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb [13/78]
==> No binary for zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
  Stage: 0.34s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.11s.  Post-install: 0.04s.  Total: 13.54s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
==> Installing libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw [14/78]
==> No binary for libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 7.52s.  Build: 0.84s.  Install: 0.21s.  Post-install: 0.05s.  Total: 8.94s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
==> Installing numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp [15/78]
==> No binary for numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 8.06s.  Build: 0.21s.  Install: 1.11s.  Post-install: 0.04s.  Total: 9.76s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
==> Installing pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd [16/78]
==> No binary for pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 5.08s.  Build: 1.22s.  Install: 0.41s.  Post-install: 0.04s.  Total: 7.07s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
==> Installing libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih [17/78]
==> No binary for libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 9.00s.  Build: 1.23s.  Install: 0.49s.  Post-install: 0.04s.  Total: 11.13s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
==> Installing zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf [18/78]
==> No binary for zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
  Stage: 1.17s.  Edit: 0.67s.  Build: 0.53s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.62s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
==> Installing diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb [19/78]
==> No binary for diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 40.74s.  Build: 1.76s.  Install: 0.95s.  Post-install: 0.05s.  Total: 43.94s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
==> Installing pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa [20/78]
==> No binary for pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
  Stage: 0.33s.  Edit: 0.00s.  Build: 1.19s.  Install: 0.00s.  Post-install: 0.05s.  Total: 1.63s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
==> Installing libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf [21/78]
==> No binary for libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 10.06s.  Build: 1.24s.  Install: 0.52s.  Post-install: 0.06s.  Total: 12.23s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
==> Installing ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel [22/78]
==> No binary for ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 39.07s.  Build: 14.29s.  Install: 6.58s.  Post-install: 0.35s.  Total: 1m 0.80s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
==> Installing libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a [23/78]
==> No binary for libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-u2ornl54cgtvpzkn3sap2vexyoitrn3a/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a
  Stage: 1.17s.  Autoreconf: 0.00s.  Configure: 9.17s.  Build: 5.16s.  Install: 0.51s.  Post-install: 0.06s.  Total: 16.14s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a
==> Installing util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr [24/78]
==> No binary for util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 27.37s.  Build: 0.88s.  Install: 0.68s.  Post-install: 0.05s.  Total: 29.88s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
==> Installing swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n [25/78]
==> No binary for swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 12.44s.  Build: 4.15s.  Install: 7.69s.  Post-install: 0.12s.  Total: 25.11s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n
==> Installing nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45 [26/78]
==> No binary for nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/9877caa62bd72dde1331da38ce039dadb049817a01c3bdee809da15b754771b8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 15.28s.  Build: 2.70s.  Install: 0.52s.  Post-install: 0.04s.  Total: 18.99s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
==> Installing m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5 [27/78]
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
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 51.75s.  Build: 3.44s.  Install: 0.87s.  Post-install: 0.04s.  Total: 56.64s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5
==> Installing bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk [28/78]
==> No binary for bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
  Stage: 0.36s.  Install: 1.90s.  Post-install: 0.06s.  Total: 2.36s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
==> Installing expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq [29/78]
==> No binary for expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 8.83s.  Build: 4.91s.  Install: 0.52s.  Post-install: 0.04s.  Total: 14.75s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
==> Installing readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 [30/78]
==> No binary for readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 9.77s.  Build: 1.18s.  Install: 0.20s.  Post-install: 0.04s.  Total: 11.80s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
==> Installing libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui [31/78]
==> No binary for libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 10.71s.  Build: 1.92s.  Install: 0.34s.  Post-install: 0.04s.  Total: 13.34s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
==> Installing libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac [32/78]
==> No binary for libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 11.67s.  Build: 1.52s.  Install: 0.81s.  Post-install: 0.04s.  Total: 14.52s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
==> Installing tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w [33/78]
==> No binary for tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 48.03s.  Build: 3.79s.  Install: 0.90s.  Post-install: 0.05s.  Total: 53.27s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
==> Installing gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo [34/78]
==> No binary for gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 8.46s.  Build: 2.17s.  Install: 1.04s.  Post-install: 0.04s.  Total: 12.11s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
==> Installing sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu [35/78]
==> No binary for sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu found: installing from source
==> Fetching https://www.sqlite.org/2023/sqlite-autoconf-3430200.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu
  Stage: 1.11s.  Autoreconf: 0.00s.  Configure: 6.38s.  Build: 1m 0.19s.  Install: 0.32s.  Post-install: 0.06s.  Total: 1m 8.14s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu
==> Installing libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf [36/78]
==> No binary for libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 7.86s.  Build: 1.18s.  Install: 0.35s.  Post-install: 0.03s.  Total: 9.80s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
==> Installing gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw [37/78]
==> No binary for gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.3.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
  Stage: 4.46s.  Autoreconf: 0.00s.  Configure: 2m 45.02s.  Build: 1m 56.39s.  Install: 27.26s.  Post-install: 0.28s.  Total: 5m 13.52s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
==> Installing perl-5.38.0-et6z3sekps3zbavx2h2bht4un724l5ht [38/78]
==> No binary for perl-5.38.0-et6z3sekps3zbavx2h2bht4un724l5ht found: installing from source
File cpan/Compress-Raw-Zlib/Makefile.PL is read-only; trying to patch anyway
File cpan/Compress-Raw-Zlib/Zlib.xs is read-only; trying to patch anyway
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-et6z3sekps3zbavx2h2bht4un724l5ht/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-et6z3sekps3zbavx2h2bht4un724l5ht/spack-src/cpanm/cpanm
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-et6z3sekps3zbavx2h2bht4un724l5ht
  Stage: 1.25s.  Configure: 1m 13.03s.  Build: 25.43s.  Install: 15.20s.  Post-install: 0.37s.  Total: 1m 55.36s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-et6z3sekps3zbavx2h2bht4un724l5ht
==> Installing hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5 [39/78]
==> No binary for hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 22.85s.  Build: 5.95s.  Install: 1.42s.  Post-install: 0.10s.  Total: 30.91s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
==> Installing libxcrypt-4.4.35-sfr32msuieiw3uiwpz777fsqpkn2jcgn [40/78]
==> No binary for libxcrypt-4.4.35-sfr32msuieiw3uiwpz777fsqpkn2jcgn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-sfr32msuieiw3uiwpz777fsqpkn2jcgn
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 9.51s.  Build: 1.82s.  Install: 0.34s.  Post-install: 0.04s.  Total: 12.11s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-sfr32msuieiw3uiwpz777fsqpkn2jcgn
==> Installing openssl-3.1.3-33lvucc4xvkrfqqsgu5xxnjuek2viq76 [41/78]
==> No binary for openssl-3.1.3-33lvucc4xvkrfqqsgu5xxnjuek2viq76 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.1.3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-33lvucc4xvkrfqqsgu5xxnjuek2viq76
  Stage: 1.98s.  Install: 29.13s.  Post-install: 0.07s.  Total: 31.25s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-33lvucc4xvkrfqqsgu5xxnjuek2viq76
==> Installing bison-3.8.2-aqphx2oyh77v2mjsx72j5aow4rnexqrr [42/78]
==> No binary for bison-3.8.2-aqphx2oyh77v2mjsx72j5aow4rnexqrr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-aqphx2oyh77v2mjsx72j5aow4rnexqrr
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 42.83s.  Build: 1.94s.  Install: 1.61s.  Post-install: 0.07s.  Total: 47.38s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-aqphx2oyh77v2mjsx72j5aow4rnexqrr
==> Installing autoconf-2.69-bul7szux6vuste2fuyve53nqygr4gea6 [43/78]
==> No binary for autoconf-2.69-bul7szux6vuste2fuyve53nqygr4gea6 found: installing from source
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
==> autoconf: Successfully installed autoconf-2.69-bul7szux6vuste2fuyve53nqygr4gea6
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 2.25s.  Build: 1.24s.  Install: 0.54s.  Post-install: 0.05s.  Total: 5.03s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-bul7szux6vuste2fuyve53nqygr4gea6
==> Installing curl-8.4.0-kuvt6e62zvesywr4piw7euz3btn2vq3v [44/78]
==> No binary for curl-8.4.0-kuvt6e62zvesywr4piw7euz3btn2vq3v found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.4.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-kuvt6e62zvesywr4piw7euz3btn2vq3v
  Stage: 2.01s.  Autoreconf: 0.00s.  Configure: 35.27s.  Build: 6.85s.  Install: 1.04s.  Post-install: 0.09s.  Total: 45.35s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-kuvt6e62zvesywr4piw7euz3btn2vq3v
==> Installing python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo [45/78]
==> No binary for python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.6/Python-3.11.6.tgz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo
  Stage: 1.60s.  Configure: 1m 1.26s.  Build: 18.86s.  Install: 10.40s.  Post-install: 1.05s.  Total: 1m 33.29s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-ct7uk3ccijs3fprkfrmmnlqhdgzh4fvo
==> Installing libevent-2.1.12-2iccqkmdgeiq2f7uwtcsi2shktc5lqu4 [46/78]
==> No binary for libevent-2.1.12-2iccqkmdgeiq2f7uwtcsi2shktc5lqu4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-2iccqkmdgeiq2f7uwtcsi2shktc5lqu4
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 18.82s.  Build: 3.52s.  Install: 0.70s.  Post-install: 0.05s.  Total: 23.54s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-2iccqkmdgeiq2f7uwtcsi2shktc5lqu4
==> Installing krb5-1.20.1-4gowwo5okhsulu2qe6kavnzojptm3ipd [47/78]
==> No binary for krb5-1.20.1-4gowwo5okhsulu2qe6kavnzojptm3ipd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-4gowwo5okhsulu2qe6kavnzojptm3ipd
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 28.08s.  Build: 17.26s.  Install: 2.25s.  Post-install: 0.07s.  Total: 48.39s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-4gowwo5okhsulu2qe6kavnzojptm3ipd
==> Installing automake-1.16.5-ols3oxx2welzu6f67n562dlbzgusech7 [48/78]
==> No binary for automake-1.16.5-ols3oxx2welzu6f67n562dlbzgusech7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-ols3oxx2welzu6f67n562dlbzgusech7
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 3.45s.  Build: 0.41s.  Install: 0.28s.  Post-install: 0.05s.  Total: 4.71s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-ols3oxx2welzu6f67n562dlbzgusech7
==> Installing cmake-3.26.3-4gcwmxo4midzfpghkhmct5maje76zvyu [49/78]
==> No binary for cmake-3.26.3-4gcwmxo4midzfpghkhmct5maje76zvyu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-4gcwmxo4midzfpghkhmct5maje76zvyu
  Stage: 0.89s.  Bootstrap: 1m 8.86s.  Build: 1m 3.36s.  Install: 1.61s.  Post-install: 0.39s.  Total: 2m 15.18s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-4gcwmxo4midzfpghkhmct5maje76zvyu
==> Installing esp-121Lin-drskx2ejgmdpymspz3rfwl6a6q56vgv2 [50/78]
==> No binary for esp-121Lin-drskx2ejgmdpymspz3rfwl6a6q56vgv2 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-drskx2ejgmdpymspz3rfwl6a6q56vgv2
  Stage: 43.65s.  Install: 0.41s.  Post-install: 0.84s.  Total: 44.99s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-drskx2ejgmdpymspz3rfwl6a6q56vgv2
==> Installing py-pip-23.1.2-llnwlacp6vt7m3qx432zbpwwklpfjixi [51/78]
==> No binary for py-pip-23.1.2-llnwlacp6vt7m3qx432zbpwwklpfjixi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-llnwlacp6vt7m3qx432zbpwwklpfjixi
  Stage: 0.28s.  Install: 2.27s.  Post-install: 0.15s.  Total: 2.80s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-llnwlacp6vt7m3qx432zbpwwklpfjixi
==> Installing pmix-5.0.1-bftckovmntwdydxga5dtmsj76szcxzsn [52/78]
==> No binary for pmix-5.0.1-bftckovmntwdydxga5dtmsj76szcxzsn found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.1/pmix-5.0.1.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-bftckovmntwdydxga5dtmsj76szcxzsn
  Stage: 2.35s.  Autoreconf: 0.00s.  Configure: 37.49s.  Build: 1m 4.96s.  Install: 6.53s.  Post-install: 0.10s.  Total: 1m 51.53s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-bftckovmntwdydxga5dtmsj76szcxzsn
==> Installing openssh-9.5p1-uqlxv3pwg5swb52ezfuoqccgrb5yejrj [53/78]
==> No binary for openssh-9.5p1-uqlxv3pwg5swb52ezfuoqccgrb5yejrj found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.5p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-uqlxv3pwg5swb52ezfuoqccgrb5yejrj
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 51.23s.  Build: 3.09s.  Install: 0.45s.  Post-install: 0.05s.  Total: 56.19s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-uqlxv3pwg5swb52ezfuoqccgrb5yejrj
==> Installing numactl-2.0.14-h6qrjtpk35io72lfsancvrf5oeggiphx [54/78]
==> No binary for numactl-2.0.14-h6qrjtpk35io72lfsancvrf5oeggiphx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-h6qrjtpk35io72lfsancvrf5oeggiphx
  Stage: 0.25s.  Autoreconf: 4.72s.  Configure: 5.05s.  Build: 1.48s.  Install: 0.52s.  Post-install: 0.05s.  Total: 12.17s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-h6qrjtpk35io72lfsancvrf5oeggiphx
==> Installing googletest-1.12.1-35fdkfqhrjqr3uik65bugiihpdw6uf6s [55/78]
==> No binary for googletest-1.12.1-35fdkfqhrjqr3uik65bugiihpdw6uf6s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-35fdkfqhrjqr3uik65bugiihpdw6uf6s
  Stage: 0.39s.  Cmake: 1.17s.  Build: 8.63s.  Install: 0.16s.  Post-install: 0.04s.  Total: 10.48s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-35fdkfqhrjqr3uik65bugiihpdw6uf6s
==> Installing netlib-lapack-3.11.0-d4wkejnowjv7ux5f7m2v5m3tq4ipy4ai [56/78]
==> No binary for netlib-lapack-3.11.0-d4wkejnowjv7ux5f7m2v5m3tq4ipy4ai found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-d4wkejnowjv7ux5f7m2v5m3tq4ipy4ai
  Stage: 0.64s.  Cmake: 7.48s.  Build: 31.94s.  Install: 0.96s.  Post-install: 0.06s.  Total: 41.16s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-d4wkejnowjv7ux5f7m2v5m3tq4ipy4ai
==> Installing libaec-1.0.6-3bags3zxlqxbegt6f3oxi5i34tlk3pgg [57/78]
==> No binary for libaec-1.0.6-3bags3zxlqxbegt6f3oxi5i34tlk3pgg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-3bags3zxlqxbegt6f3oxi5i34tlk3pgg
  Stage: 0.34s.  Cmake: 0.75s.  Build: 0.88s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.24s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-3bags3zxlqxbegt6f3oxi5i34tlk3pgg
==> Installing arborx-v1.1-anqwv5bwlmufcauickcilydecelm2dhc [58/78]
==> No binary for arborx-v1.1-anqwv5bwlmufcauickcilydecelm2dhc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-anqwv5bwlmufcauickcilydecelm2dhc
  Stage: 0.26s.  Cmake: 0.32s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 0.88s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-anqwv5bwlmufcauickcilydecelm2dhc
==> Installing snappy-1.1.10-k3n6bnh7p5zqbrpsv5xbu256h7i32g46 [59/78]
==> No binary for snappy-1.1.10-k3n6bnh7p5zqbrpsv5xbu256h7i32g46 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-k3n6bnh7p5zqbrpsv5xbu256h7i32g46
  Stage: 0.30s.  Cmake: 3.88s.  Build: 1.19s.  Install: 0.08s.  Post-install: 0.04s.  Total: 5.57s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-k3n6bnh7p5zqbrpsv5xbu256h7i32g46
==> Installing metis-5.1.0-tr67ctjrqiukynuyaell3yszmfxp75ck [60/78]
==> No binary for metis-5.1.0-tr67ctjrqiukynuyaell3yszmfxp75ck found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-tr67ctjrqiukynuyaell3yszmfxp75ck
  Stage: 0.43s.  Cmake: 1.04s.  Build: 1.57s.  Install: 0.18s.  Post-install: 0.04s.  Total: 3.34s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-tr67ctjrqiukynuyaell3yszmfxp75ck
==> Installing py-wheel-0.41.2-5uf3h5p3s3xvxejqhpne27jrw2xwee7r [61/78]
==> No binary for py-wheel-0.41.2-5uf3h5p3s3xvxejqhpne27jrw2xwee7r found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-5uf3h5p3s3xvxejqhpne27jrw2xwee7r
  Stage: 0.67s.  Install: 0.47s.  Post-install: 0.04s.  Total: 1.26s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-5uf3h5p3s3xvxejqhpne27jrw2xwee7r
==> Installing openmpi-4.1.6-wfqm2kfzs4iraytdecvrm5snayryf77r [62/78]
==> No binary for openmpi-4.1.6-wfqm2kfzs4iraytdecvrm5snayryf77r found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.6.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-wfqm2kfzs4iraytdecvrm5snayryf77r
  Stage: 3.13s.  Autoreconf: 0.00s.  Configure: 3m 32.60s.  Build: 3m 18.55s.  Install: 25.82s.  Post-install: 0.13s.  Total: 7m 20.48s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-wfqm2kfzs4iraytdecvrm5snayryf77r
==> Installing c-blosc-1.21.4-c3kancvm3pjf4gv2ewhhphnrx7oaavqc [63/78]
==> No binary for c-blosc-1.21.4-c3kancvm3pjf4gv2ewhhphnrx7oaavqc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e7/e72bd03827b8564bbb3dc3ea0d0e689b4863871ce3861d946f2efd7a186ecf3e.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.4-c3kancvm3pjf4gv2ewhhphnrx7oaavqc
  Stage: 0.35s.  Cmake: 0.50s.  Build: 0.74s.  Install: 0.12s.  Post-install: 0.04s.  Total: 1.85s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-c3kancvm3pjf4gv2ewhhphnrx7oaavqc
==> Installing Tpmumps-3.0.4-5xt74mm26h7lsklcj6oxmkaibwfx73hm [64/78]
==> No binary for Tpmumps-3.0.4-5xt74mm26h7lsklcj6oxmkaibwfx73hm found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-5xt74mm26h7lsklcj6oxmkaibwfx73hm
  Stage: 1.15s.  Autoreconf: 0.44s.  Configure: 7.55s.  Build: 13.81s.  Install: 0.28s.  Post-install: 0.04s.  Total: 23.37s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-5xt74mm26h7lsklcj6oxmkaibwfx73hm
==> Installing py-setuptools-63.4.3-mfrhjiphkxlxsrhbjknhvmxck42pir74 [65/78]
==> No binary for py-setuptools-63.4.3-mfrhjiphkxlxsrhbjknhvmxck42pir74 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/s/setuptools/setuptools-63.4.3.tar.gz
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-63.4.3-mfrhjiphkxlxsrhbjknhvmxck42pir74
  Stage: 0.92s.  Install: 1.79s.  Post-install: 0.09s.  Total: 2.89s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-63.4.3-mfrhjiphkxlxsrhbjknhvmxck42pir74
==> Installing hdf5-1.14.2-7caoi6e64z3z75zkgyi7kvyjytivkv4h [66/78]
==> No binary for hdf5-1.14.2-7caoi6e64z3z75zkgyi7kvyjytivkv4h found: installing from source
==> Fetching https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.14/hdf5-1.14.2/src/hdf5-1.14.2.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.2-7caoi6e64z3z75zkgyi7kvyjytivkv4h
  Stage: 14.18s.  Cmake: 20.73s.  Build: 22.28s.  Install: 0.69s.  Post-install: 0.17s.  Total: 58.16s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-7caoi6e64z3z75zkgyi7kvyjytivkv4h
==> Installing parallel-netcdf-1.12.3-vwr2gnu2gafv4dqnum65kmo23so5zdbd [67/78]
==> No binary for parallel-netcdf-1.12.3-vwr2gnu2gafv4dqnum65kmo23so5zdbd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-vwr2gnu2gafv4dqnum65kmo23so5zdbd
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 31.09s.  Build: 33.49s.  Install: 1.57s.  Post-install: 0.07s.  Total: 1m 6.72s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-vwr2gnu2gafv4dqnum65kmo23so5zdbd
==> Installing parmetis-4.0.3-nisvqcme2b4ssqyibtavegdjqb5l5d7s [68/78]
==> No binary for parmetis-4.0.3-nisvqcme2b4ssqyibtavegdjqb5l5d7s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-nisvqcme2b4ssqyibtavegdjqb5l5d7s
  Stage: 0.51s.  Cmake: 0.71s.  Build: 1.53s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.10s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-nisvqcme2b4ssqyibtavegdjqb5l5d7s
==> Installing ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm [69/78]
==> No binary for ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 13.93s.  Build: 1m 46.73s.  Install: 1.04s.  Post-install: 0.05s.  Total: 2m 2.21s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-rjts3zdtywmsxla5gzsa7iamfrzys6fm
==> Installing py-cython-0.29.36-uoxea3jsjrlsf6q6ypkypxkbsrjw2b2w [70/78]
==> No binary for py-cython-0.29.36-uoxea3jsjrlsf6q6ypkypxkbsrjw2b2w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/41c0cfd2d754e383c9eeb95effc9aa4ab847d0c9747077ddd7c0dcb68c3bc01f.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/py-cython/5712.patch
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-0.29.36-uoxea3jsjrlsf6q6ypkypxkbsrjw2b2w
  Stage: 0.41s.  Install: 47.10s.  Post-install: 0.10s.  Total: 47.68s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-0.29.36-uoxea3jsjrlsf6q6ypkypxkbsrjw2b2w
==> Installing matio-1.5.17-xn2nx64hpkgoxyjfdnfakvb5ghurg6th [71/78]
==> No binary for matio-1.5.17-xn2nx64hpkgoxyjfdnfakvb5ghurg6th found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-xn2nx64hpkgoxyjfdnfakvb5ghurg6th
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 9.54s.  Build: 15.62s.  Install: 0.35s.  Post-install: 0.05s.  Total: 26.29s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-xn2nx64hpkgoxyjfdnfakvb5ghurg6th
==> Installing cgns-4.4.0-kl76fyvyp576tk4qg66hv7uvm3yp5prx [72/78]
==> No binary for cgns-4.4.0-kl76fyvyp576tk4qg66hv7uvm3yp5prx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-kl76fyvyp576tk4qg66hv7uvm3yp5prx
  Stage: 0.40s.  Cmake: 2.47s.  Build: 26.46s.  Install: 0.29s.  Post-install: 0.09s.  Total: 29.87s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-kl76fyvyp576tk4qg66hv7uvm3yp5prx
==> Installing netcdf-c-4.9.2-pgqk7dmgsm6zfg7zhcapf7oa7edf6faq [73/78]
==> No binary for netcdf-c-4.9.2-pgqk7dmgsm6zfg7zhcapf7oa7edf6faq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-pgqk7dmgsm6zfg7zhcapf7oa7edf6faq
  Stage: 1.21s.  Autoreconf: 0.00s.  Configure: 28.64s.  Build: 14.98s.  Install: 1.94s.  Post-install: 0.06s.  Total: 47.03s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pgqk7dmgsm6zfg7zhcapf7oa7edf6faq
==> Installing py-numpy-1.25.2-qymienjzihpaubx2cssrz7cxhkdz2btk [74/78]
==> No binary for py-numpy-1.25.2-qymienjzihpaubx2cssrz7cxhkdz2btk found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.25.2.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.25.2-qymienjzihpaubx2cssrz7cxhkdz2btk
  Stage: 1.12s.  Install: 2m 51.77s.  Post-install: 0.25s.  Total: 2m 53.22s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.25.2-qymienjzihpaubx2cssrz7cxhkdz2btk
==> Installing trilinos-14.0.0-7pwzmxmk7ivz4sn3n6srkvyl7pa2xkbl [75/78]
==> No binary for trilinos-14.0.0-7pwzmxmk7ivz4sn3n6srkvyl7pa2xkbl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-7pwzmxmk7ivz4sn3n6srkvyl7pa2xkbl
  Stage: 6.11s.  Cmake: 20.12s.  Build: 10m 35.57s.  Install: 3.44s.  Post-install: 1.01s.  Total: 11m 6.81s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7pwzmxmk7ivz4sn3n6srkvyl7pa2xkbl
==> Installing nlopt-2.7.0-dmkf6etesfrfqtw4p2f7cs3hlmopkego [76/78]
==> No binary for nlopt-2.7.0-dmkf6etesfrfqtw4p2f7cs3hlmopkego found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-dmkf6etesfrfqtw4p2f7cs3hlmopkego
  Stage: 0.49s.  Cmake: 5.52s.  Build: 7.69s.  Install: 0.18s.  Post-install: 0.09s.  Total: 14.12s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-dmkf6etesfrfqtw4p2f7cs3hlmopkego
==> Installing platoengine-develop-qvkswsa5romcv4pd4gxkbyslokpvdsgn [77/78]
==> No binary for platoengine-develop-qvkswsa5romcv4pd4gxkbyslokpvdsgn found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-qvkswsa5romcv4pd4gxkbyslokpvdsgn
  Stage: 0.00s.  Cmake: 4.58s.  Build: 1m 26.95s.  Install: 0.58s.  Post-install: 0.20s.  Total: 1m 32.50s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-qvkswsa5romcv4pd4gxkbyslokpvdsgn
==> Installing platoanalyze-develop-myd2csxdz3tiooe6q7dej73rqkfjfuf3 [78/78]
==> No binary for platoanalyze-develop-myd2csxdz3tiooe6q7dej73rqkfjfuf3 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-myd2csxdz3tiooe6q7dej73rqkfjfuf3
  Stage: 0.00s.  Cmake: 3.42s.  Build: 6m 57.66s.  Install: 0.83s.  Post-install: 0.24s.  Total: 7m 2.34s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-myd2csxdz3tiooe6q7dej73rqkfjfuf3
==> Updating view at /projects/MFNT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/MFNT_Morph/engine/spack-build-qvkswsa
Test project /projects/MFNT_Morph/engine/spack-build-qvkswsa
      Start  1: PlatoTools_UnitTester
 1/26 Test  #1: PlatoTools_UnitTester .................................   Passed    0.20 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/26 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.92 sec
      Start  3: Plato_Operations_UnitTester
 3/26 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.23 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/26 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/26 Test  #5: PlatoMainUnitTester ...................................   Passed   56.12 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/26 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed   10.81 sec
      Start  7: Analyze_MassProp3D_MMA
 7/26 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  766.93 sec
      Start  8: Analyze_CompMin2D_OC
 8/26 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    5.72 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/26 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed  177.75 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/26 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    9.33 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/26 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed  141.69 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/26 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  245.07 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/26 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    9.89 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/26 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  647.76 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/26 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  1163.06 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/26 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  1162.62 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/26 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.49 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/26 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.56 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/26 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.66 sec
      Start 20: Analyze_Uncertain_Load_OC
20/26 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    0.58 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/26 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   48.29 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/26 Test #22: Analyze_Tmech_Opt_MMA .................................***Failed  2131.36 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/26 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  2129.97 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/26 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    6.97 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/26 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed  150.88 sec
      Start 26: Analyze_ParallelESP_MMA
26/26 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.29 sec

65% tests passed, 9 tests failed out of 26

Label Time Summary:
large     = 2975.55 sec*proc (4 tests)
medium    = 3252.84 sec*proc (8 tests)
small     =  27.57 sec*proc (7 tests)

Total Test time (real) = 8871.21 sec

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
Output from these tests are in: /projects/MFNT_Morph/engine/spack-build-qvkswsa/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Internal ctest changing into directory: /projects/MFNT_Morph/analyze/spack-build-myd2csx
Test project /projects/MFNT_Morph/analyze/spack-build-myd2csx
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.28 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................   Passed    0.26 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................   Passed    0.26 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................   Passed    0.30 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.23 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.24 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.17 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................   Passed    0.25 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................   Passed    0.28 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................   Passed    0.25 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.17 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.17 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.26 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................   Passed    0.28 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................   Passed    0.30 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................   Passed    0.32 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................   Passed    0.27 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................   Passed    0.32 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................   Passed    0.26 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................   Passed    0.24 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................   Passed    0.25 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................   Passed    0.33 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............   Passed    0.27 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................   Passed    0.24 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.31 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........   Passed    0.27 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...   Passed    0.28 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................   Passed    0.34 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.23 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   10.58 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

94% tests passed, 2 tests failed out of 31

Total Test time (real) =  20.25 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	 30 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/MFNT_Morph/analyze/spack-build-myd2csx/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
