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
 -   wrv3sof  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   6oov5aw      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   xhaeoqh      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   py5e6uk          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   jj36rlw              ^nghttp2@1.52.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ukvyih4          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   j4rskoy          ^zlib-ng@2.1.3%gcc@11.4.0+compat+opt build_system=autotools patches=299b958,ae9077a,b692621 arch=linux-ubuntu22.04-cascadelake
 -   7iwjend      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4sjzepp      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zwajeq3      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ui23a7p      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   q6alekf          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   bhilchh          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   qcctu73          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kz6fshf              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   a3rst4l          ^moris@main%gcc@11.4.0+default~examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   fqd7pbn              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   qaaxd42              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   42h3ssw              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   egepjwf              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   uccthnu          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   yqmfcwu              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t6kdwls                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x4j4fsb          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lomebol          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   4nhpgcm              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   3p4qooo                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   3mbload                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   udhkozf                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2xio6fp              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   popggwr                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   k5mqgnx                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   alkcvth                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   vajisge                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   irkpaii              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   636vszt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   twbsgve              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   36l6eut                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vehxpjn          ^py-numpy@1.25.2%gcc@11.4.0+blas+lapack build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   ene56xr              ^py-cython@0.29.36%gcc@11.4.0 build_system=python_pip patches=c4369ad arch=linux-ubuntu22.04-cascadelake
 -   q7ospzz              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zcf2npb              ^py-setuptools@63.4.3%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   aiqdgoo              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6gkadb7      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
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
 -   aklg364          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   v43laou          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   e64dtre          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nbazdse          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   4s2gkao          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6do4n5r          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l34wpok          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   vcoi5ac      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   pqzc4uv          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   rb5gsm4          ^hdf5@1.14.2%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vjj4sfr          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   fys7dwx              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e6r7653                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uywo425          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   537crdn          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   ntvfxhg          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   3wfxioa              ^c-blosc@1.21.4%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   g4pbk2s                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   h3aewfu                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   4rjq4pe              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   a23kgap              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   m23hzvd          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w5horug              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   7pp6n3u                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6lnj6pg          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   vmm4i53          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   fwt5fno              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   d4x6mh3              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   alfzfoy                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dkbk7rw                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   g6p5pxf          ^superlu-dist@8.1.2%gcc@11.4.0~cuda~int64~ipo~openmp~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   makf4ow          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs [1/66]
==> No binary for gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
  Stage: 1.12s.  Install: 17.91s.  Post-install: 0.06s.  Total: 19.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/66]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.44s.  Install: 0.00s.  Post-install: 0.06s.  Total: 0.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 [3/66]
==> No binary for boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.83.0/source/boost_1_83_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
  Stage: 19.29s.  Install: 1m 14.52s.  Post-install: 1.76s.  Total: 1m 35.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
==> Installing autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de [4/66]
==> No binary for autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 1.56s.  Build: 0.04s.  Install: 0.21s.  Post-install: 0.09s.  Total: 2.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-alfzfoyf3nrpqate3kp3bwjr3gntu5de
==> Installing xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct [5/66]
==> No binary for xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 12.60s.  Build: 3.62s.  Install: 2.25s.  Post-install: 0.07s.  Total: 19.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
==> Installing zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4 [6/66]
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
  Stage: 2.02s.  Autoreconf: 0.00s.  Configure: 4.75s.  Build: 1.06s.  Install: 0.11s.  Post-install: 0.04s.  Total: 8.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4
==> Installing berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi [7/66]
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
  Stage: 2.93s.  Autoreconf: 0.00s.  Configure: 22.13s.  Build: 5.59s.  Install: 0.82s.  Post-install: 0.05s.  Total: 31.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi
==> Installing libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn [8/66]
==> No binary for libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 21.75s.  Build: 7.69s.  Install: 1.28s.  Post-install: 0.06s.  Total: 31.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
==> Installing pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd [9/66]
==> No binary for pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 5.02s.  Build: 1.28s.  Install: 0.43s.  Post-install: 0.04s.  Total: 7.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
==> Installing util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo [10/66]
==> No binary for util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 2.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
==> Installing findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr [11/66]
==> No binary for findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
  Stage: 0.87s.  Autoreconf: 0.00s.  Configure: 59.46s.  Build: 3.37s.  Install: 1.67s.  Post-install: 0.05s.  Total: 1m 5.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
==> Installing zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb [12/66]
==> No binary for zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
  Stage: 1.02s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.15s.  Post-install: 0.04s.  Total: 14.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
==> Installing zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf [13/66]
==> No binary for zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
  Stage: 1.29s.  Edit: 0.68s.  Build: 0.52s.  Install: 0.15s.  Post-install: 0.03s.  Total: 2.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
==> Installing libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw [14/66]
==> No binary for libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 7.45s.  Build: 0.84s.  Install: 0.22s.  Post-install: 0.04s.  Total: 9.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
==> Installing lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u [15/66]
==> No binary for lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
  Stage: 0.61s.  Edit: 0.00s.  Build: 1.48s.  Install: 0.13s.  Post-install: 0.04s.  Total: 2.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
==> Installing pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa [16/66]
==> No binary for pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
  Stage: 0.47s.  Edit: 0.00s.  Build: 1.19s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
==> Installing diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb [17/66]
==> No binary for diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 39.98s.  Build: 1.73s.  Install: 0.93s.  Post-install: 0.05s.  Total: 43.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
==> Installing libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a [18/66]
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
  Stage: 1.83s.  Autoreconf: 0.00s.  Configure: 9.22s.  Build: 5.16s.  Install: 0.52s.  Post-install: 0.06s.  Total: 16.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a
==> Installing nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45 [19/66]
==> No binary for nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/9877caa62bd72dde1331da38ce039dadb049817a01c3bdee809da15b754771b8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 14.79s.  Build: 2.73s.  Install: 0.51s.  Post-install: 0.04s.  Total: 18.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
==> Installing ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel [20/66]
==> No binary for ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
  Stage: 1.18s.  Autoreconf: 0.00s.  Configure: 38.73s.  Build: 14.31s.  Install: 6.48s.  Post-install: 0.32s.  Total: 1m 1.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
==> Installing bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk [21/66]
==> No binary for bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
  Stage: 0.60s.  Install: 1.94s.  Post-install: 0.04s.  Total: 2.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
==> Installing m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5 [22/66]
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
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 51.52s.  Build: 3.43s.  Install: 0.84s.  Post-install: 0.04s.  Total: 56.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5
==> Installing libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui [23/66]
==> No binary for libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 10.58s.  Build: 1.98s.  Install: 0.36s.  Post-install: 0.04s.  Total: 13.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
==> Installing readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 [24/66]
==> No binary for readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
  Stage: 1.40s.  Autoreconf: 0.00s.  Configure: 9.85s.  Build: 1.14s.  Install: 0.21s.  Post-install: 0.04s.  Total: 12.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
==> Installing tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w [25/66]
==> No binary for tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 48.60s.  Build: 3.76s.  Install: 0.90s.  Post-install: 0.05s.  Total: 54.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
==> Installing libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac [26/66]
==> No binary for libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 11.65s.  Build: 1.50s.  Install: 0.81s.  Post-install: 0.04s.  Total: 14.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
==> Installing gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo [27/66]
==> No binary for gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 8.40s.  Build: 2.21s.  Install: 1.03s.  Post-install: 0.05s.  Total: 12.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
==> Installing gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw [28/66]
==> No binary for gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.3.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
  Stage: 4.46s.  Autoreconf: 0.00s.  Configure: 2m 43.54s.  Build: 1m 55.55s.  Install: 26.94s.  Post-install: 0.28s.  Total: 5m 10.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
==> Installing libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf [29/66]
==> No binary for libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 7.95s.  Build: 1.16s.  Install: 0.34s.  Post-install: 0.03s.  Total: 10.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
==> Installing perl-5.38.0-irkpaiitkexd6lss4qqaho5gjlij6qij [30/66]
==> No binary for perl-5.38.0-irkpaiitkexd6lss4qqaho5gjlij6qij found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-irkpaiitkexd6lss4qqaho5gjlij6qij/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-irkpaiitkexd6lss4qqaho5gjlij6qij/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-irkpaiitkexd6lss4qqaho5gjlij6qij
  Stage: 1.65s.  Configure: 1m 12.31s.  Build: 25.02s.  Install: 15.16s.  Post-install: 0.36s.  Total: 1m 54.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-irkpaiitkexd6lss4qqaho5gjlij6qij
==> Installing hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5 [31/66]
==> No binary for hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 22.55s.  Build: 5.87s.  Install: 1.41s.  Post-install: 0.10s.  Total: 31.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
==> Installing bison-3.8.2-k5mqgnxwqhea4cf62hklnoapiimvtzys [32/66]
==> No binary for bison-3.8.2-k5mqgnxwqhea4cf62hklnoapiimvtzys found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-k5mqgnxwqhea4cf62hklnoapiimvtzys
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 42.24s.  Build: 1.93s.  Install: 1.61s.  Post-install: 0.07s.  Total: 46.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-k5mqgnxwqhea4cf62hklnoapiimvtzys
==> Installing texinfo-7.0.3-dkbk7rwbzxatbcwks7qnsvjds6cbys5f [33/66]
==> No binary for texinfo-7.0.3-dkbk7rwbzxatbcwks7qnsvjds6cbys5f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-dkbk7rwbzxatbcwks7qnsvjds6cbys5f
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 35.45s.  Build: 3.84s.  Install: 1.65s.  Post-install: 0.10s.  Total: 41.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-dkbk7rwbzxatbcwks7qnsvjds6cbys5f
==> Installing libxcrypt-4.4.35-aklg364b2ypquljycbt5avdveomhs6r6 [34/66]
==> No binary for libxcrypt-4.4.35-aklg364b2ypquljycbt5avdveomhs6r6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-aklg364b2ypquljycbt5avdveomhs6r6
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 9.43s.  Build: 1.86s.  Install: 0.32s.  Post-install: 0.04s.  Total: 12.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-aklg364b2ypquljycbt5avdveomhs6r6
==> Installing autoconf-2.69-3p4qooonf6srzq2ha2oodcvixjgftgkk [35/66]
==> No binary for autoconf-2.69-3p4qooonf6srzq2ha2oodcvixjgftgkk found: installing from source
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
==> autoconf: Successfully installed autoconf-2.69-3p4qooonf6srzq2ha2oodcvixjgftgkk
  Stage: 1.66s.  Autoreconf: 0.00s.  Configure: 2.24s.  Build: 1.25s.  Install: 0.54s.  Post-install: 0.05s.  Total: 5.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-3p4qooonf6srzq2ha2oodcvixjgftgkk
==> Installing openssl-3.1.3-v43laouxlq5hd33vmswblzdjdh6p7q2i [36/66]
==> No binary for openssl-3.1.3-v43laouxlq5hd33vmswblzdjdh6p7q2i found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.1.3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-v43laouxlq5hd33vmswblzdjdh6p7q2i
  Stage: 1.94s.  Install: 28.99s.  Post-install: 0.08s.  Total: 31.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-v43laouxlq5hd33vmswblzdjdh6p7q2i
==> Installing automake-1.16.5-3mbloadat4zoolh44if6ajjbikpct5dv [37/66]
==> No binary for automake-1.16.5-3mbloadat4zoolh44if6ajjbikpct5dv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-3mbloadat4zoolh44if6ajjbikpct5dv
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 3.42s.  Build: 0.43s.  Install: 0.28s.  Post-install: 0.05s.  Total: 5.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-3mbloadat4zoolh44if6ajjbikpct5dv
==> Installing curl-8.4.0-py5e6uk4ablabwq5b24wcoruarbjx3dq [38/66]
==> No binary for curl-8.4.0-py5e6uk4ablabwq5b24wcoruarbjx3dq found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.4.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-py5e6uk4ablabwq5b24wcoruarbjx3dq
  Stage: 2.06s.  Autoreconf: 0.00s.  Configure: 35.00s.  Build: 6.75s.  Install: 0.97s.  Post-install: 0.09s.  Total: 44.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-py5e6uk4ablabwq5b24wcoruarbjx3dq
==> Installing libevent-2.1.12-36l6eutitf4tvnd2x5uzppfypo3f3p7y [39/66]
==> No binary for libevent-2.1.12-36l6eutitf4tvnd2x5uzppfypo3f3p7y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-36l6eutitf4tvnd2x5uzppfypo3f3p7y
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 18.92s.  Build: 3.48s.  Install: 0.73s.  Post-install: 0.05s.  Total: 23.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-36l6eutitf4tvnd2x5uzppfypo3f3p7y
==> Installing krb5-1.20.1-popggwrrze4k4trdudqqsk4lcqiaoo42 [40/66]
==> No binary for krb5-1.20.1-popggwrrze4k4trdudqqsk4lcqiaoo42 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-popggwrrze4k4trdudqqsk4lcqiaoo42
  Stage: 1.21s.  Autoreconf: 0.00s.  Configure: 27.79s.  Build: 17.27s.  Install: 2.23s.  Post-install: 0.07s.  Total: 48.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-popggwrrze4k4trdudqqsk4lcqiaoo42
==> Installing numactl-2.0.14-4nhpgcmwgclfe2ucobli6nqoebfjjmp6 [41/66]
==> No binary for numactl-2.0.14-4nhpgcmwgclfe2ucobli6nqoebfjjmp6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-4nhpgcmwgclfe2ucobli6nqoebfjjmp6
  Stage: 0.51s.  Autoreconf: 4.57s.  Configure: 4.94s.  Build: 1.51s.  Install: 0.51s.  Post-install: 0.04s.  Total: 12.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-4nhpgcmwgclfe2ucobli6nqoebfjjmp6
==> Installing gmp-6.2.1-fwt5fnosj5hkzdxrouq5xmtzrn3jnvz2 [42/66]
==> No binary for gmp-6.2.1-fwt5fnosj5hkzdxrouq5xmtzrn3jnvz2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-fwt5fnosj5hkzdxrouq5xmtzrn3jnvz2
  Stage: 1.06s.  Autoreconf: 6.14s.  Configure: 27.82s.  Build: 10.46s.  Install: 1.06s.  Post-install: 0.04s.  Total: 46.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-fwt5fnosj5hkzdxrouq5xmtzrn3jnvz2
==> Installing cmake-3.26.3-xhaeoqhnq346hl37vrvoeagkemqiwc6y [43/66]
==> No binary for cmake-3.26.3-xhaeoqhnq346hl37vrvoeagkemqiwc6y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-xhaeoqhnq346hl37vrvoeagkemqiwc6y
  Stage: 1.98s.  Bootstrap: 1m 8.80s.  Build: 1m 2.51s.  Install: 1.58s.  Post-install: 0.38s.  Total: 2m 15.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-xhaeoqhnq346hl37vrvoeagkemqiwc6y
==> Installing pmix-5.0.1-twbsgvea44b2rbabmunfzdoxzkdaq2pj [44/66]
==> No binary for pmix-5.0.1-twbsgvea44b2rbabmunfzdoxzkdaq2pj found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.1/pmix-5.0.1.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-twbsgvea44b2rbabmunfzdoxzkdaq2pj
  Stage: 2.40s.  Autoreconf: 0.00s.  Configure: 37.22s.  Build: 1m 4.35s.  Install: 6.47s.  Post-install: 0.09s.  Total: 1m 50.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-twbsgvea44b2rbabmunfzdoxzkdaq2pj
==> Installing openssh-9.5p1-2xio6fp3veuyykyrtdd3t77lx4tkakuj [45/66]
==> No binary for openssh-9.5p1-2xio6fp3veuyykyrtdd3t77lx4tkakuj found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.5p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-2xio6fp3veuyykyrtdd3t77lx4tkakuj
  Stage: 1.30s.  Autoreconf: 0.00s.  Configure: 51.61s.  Build: 3.07s.  Install: 0.48s.  Post-install: 0.05s.  Total: 56.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2xio6fp3veuyykyrtdd3t77lx4tkakuj
==> Installing mpfr-4.2.0-d4x6mh3vzemyt72wnmovak5dh2zouwe3 [46/66]
==> No binary for mpfr-4.2.0-d4x6mh3vzemyt72wnmovak5dh2zouwe3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-d4x6mh3vzemyt72wnmovak5dh2zouwe3
  Stage: 0.87s.  Autoreconf: 9.76s.  Configure: 14.74s.  Build: 5.54s.  Install: 0.52s.  Post-install: 0.05s.  Total: 31.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-d4x6mh3vzemyt72wnmovak5dh2zouwe3
==> Installing eigen-3.4.0-42h3ssw5lspfdbfw2tgvli427ls6rdbg [47/66]
==> No binary for eigen-3.4.0-42h3ssw5lspfdbfw2tgvli427ls6rdbg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-42h3ssw5lspfdbfw2tgvli427ls6rdbg
  Stage: 0.97s.  Cmake: 9.23s.  Build: 0.18s.  Install: 0.41s.  Post-install: 0.10s.  Total: 10.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-42h3ssw5lspfdbfw2tgvli427ls6rdbg
==> Installing snappy-1.1.10-h3aewfu7t2j24pklyanyemh6czb5tww5 [48/66]
==> No binary for snappy-1.1.10-h3aewfu7t2j24pklyanyemh6czb5tww5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-h3aewfu7t2j24pklyanyemh6czb5tww5
  Stage: 0.58s.  Cmake: 3.83s.  Build: 1.19s.  Install: 0.08s.  Post-install: 0.04s.  Total: 5.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-h3aewfu7t2j24pklyanyemh6czb5tww5
==> Installing libaec-1.0.6-4rjq4pe3ydzip3jo3ws2tgfr4gfb6ftd [49/66]
==> No binary for libaec-1.0.6-4rjq4pe3ydzip3jo3ws2tgfr4gfb6ftd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-4rjq4pe3ydzip3jo3ws2tgfr4gfb6ftd
  Stage: 0.83s.  Cmake: 0.73s.  Build: 0.82s.  Install: 0.13s.  Post-install: 0.04s.  Total: 2.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4rjq4pe3ydzip3jo3ws2tgfr4gfb6ftd
==> Installing netlib-lapack-3.11.0-zwajeq332q3r5o2ye7u65kslhidelxmj [50/66]
==> No binary for netlib-lapack-3.11.0-zwajeq332q3r5o2ye7u65kslhidelxmj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-zwajeq332q3r5o2ye7u65kslhidelxmj
  Stage: 1.17s.  Cmake: 7.34s.  Build: 31.76s.  Install: 0.96s.  Post-install: 0.06s.  Total: 41.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-zwajeq332q3r5o2ye7u65kslhidelxmj
==> Installing metis-5.1.0-537crdnixfgdddll3sf3auzljhyaidmg [51/66]
==> No binary for metis-5.1.0-537crdnixfgdddll3sf3auzljhyaidmg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-537crdnixfgdddll3sf3auzljhyaidmg
  Stage: 0.93s.  Cmake: 1.00s.  Build: 1.52s.  Install: 0.18s.  Post-install: 0.04s.  Total: 3.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-537crdnixfgdddll3sf3auzljhyaidmg
==> Installing openmpi-4.1.3-lomebolrpjbchur53vepqg64qn23lr3q [52/66]
==> No binary for openmpi-4.1.3-lomebolrpjbchur53vepqg64qn23lr3q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-lomebolrpjbchur53vepqg64qn23lr3q
  Stage: 2.51s.  Autoreconf: 0.00s.  Configure: 3m 32.30s.  Build: 3m 17.70s.  Install: 25.64s.  Post-install: 0.13s.  Total: 7m 18.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-lomebolrpjbchur53vepqg64qn23lr3q
==> Installing c-blosc-1.21.4-3wfxioaze4xa5btyrk6rn6r4y4ymmodr [53/66]
==> No binary for c-blosc-1.21.4-3wfxioaze4xa5btyrk6rn6r4y4ymmodr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e7/e72bd03827b8564bbb3dc3ea0d0e689b4863871ce3861d946f2efd7a186ecf3e.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.4-3wfxioaze4xa5btyrk6rn6r4y4ymmodr
  Stage: 0.74s.  Cmake: 0.50s.  Build: 0.78s.  Install: 0.12s.  Post-install: 0.04s.  Total: 2.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-3wfxioaze4xa5btyrk6rn6r4y4ymmodr
==> Installing superlu-5.3.0-egepjwfikbqhzm7gcyevhr24gz3iy77r [54/66]
==> No binary for superlu-5.3.0-egepjwfikbqhzm7gcyevhr24gz3iy77r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-egepjwfikbqhzm7gcyevhr24gz3iy77r
  Stage: 0.90s.  Cmake: 1.13s.  Build: 1.47s.  Install: 0.20s.  Post-install: 0.04s.  Total: 3.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-egepjwfikbqhzm7gcyevhr24gz3iy77r
==> Installing suite-sparse-5.13.0-vmm4i53tj4rj2ms6vjm2vozzqzenwx6h [55/66]
==> No binary for suite-sparse-5.13.0-vmm4i53tj4rj2ms6vjm2vozzqzenwx6h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-vmm4i53tj4rj2ms6vjm2vozzqzenwx6h
  Stage: 5.47s.  Install: 18.25s.  Post-install: 0.06s.  Total: 23.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-vmm4i53tj4rj2ms6vjm2vozzqzenwx6h
==> Installing parallel-netcdf-1.12.3-m23hzvdb6xroxrdljhe2oz6nkf3fgxuk [56/66]
==> No binary for parallel-netcdf-1.12.3-m23hzvdb6xroxrdljhe2oz6nkf3fgxuk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-m23hzvdb6xroxrdljhe2oz6nkf3fgxuk
  Stage: 0.87s.  Autoreconf: 0.00s.  Configure: 31.13s.  Build: 33.35s.  Install: 1.55s.  Post-install: 0.07s.  Total: 1m 7.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-m23hzvdb6xroxrdljhe2oz6nkf3fgxuk
==> Installing parmetis-4.0.3-6lnj6pgr5ouxfhy4tanmxqoefpsycw53 [57/66]
==> No binary for parmetis-4.0.3-6lnj6pgr5ouxfhy4tanmxqoefpsycw53 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-6lnj6pgr5ouxfhy4tanmxqoefpsycw53
  Stage: 1.00s.  Cmake: 0.70s.  Build: 1.55s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-6lnj6pgr5ouxfhy4tanmxqoefpsycw53
==> Installing arpack-ng-3.8.0-qaaxd42jzwsjairetgh2jfdkc3batj6c [58/66]
==> No binary for arpack-ng-3.8.0-qaaxd42jzwsjairetgh2jfdkc3batj6c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-qaaxd42jzwsjairetgh2jfdkc3batj6c
  Stage: 0.57s.  Cmake: 7.77s.  Build: 3.53s.  Install: 0.18s.  Post-install: 0.05s.  Total: 12.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-qaaxd42jzwsjairetgh2jfdkc3batj6c
==> Installing hdf5-1.14.2-rb5gsm4gwkyrxq6zydoknlmw65lov6kj [59/66]
==> No binary for hdf5-1.14.2-rb5gsm4gwkyrxq6zydoknlmw65lov6kj found: installing from source
==> Fetching https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.14/hdf5-1.14.2/src/hdf5-1.14.2.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.2-rb5gsm4gwkyrxq6zydoknlmw65lov6kj
  Stage: 14.09s.  Cmake: 20.98s.  Build: 22.59s.  Install: 0.66s.  Post-install: 0.17s.  Total: 58.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-rb5gsm4gwkyrxq6zydoknlmw65lov6kj
==> Installing superlu-dist-8.1.2-g6p5pxfknfjv3rf2ab5ksxn6hxwa7jih [60/66]
==> No binary for superlu-dist-8.1.2-g6p5pxfknfjv3rf2ab5ksxn6hxwa7jih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b16c442bb01ea8b298c0aab9a2584aa4615d09786aac968cb2f3118c058206b.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.1.2-g6p5pxfknfjv3rf2ab5ksxn6hxwa7jih
  Stage: 0.77s.  Cmake: 9.11s.  Build: 9.33s.  Install: 0.31s.  Post-install: 0.07s.  Total: 19.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-g6p5pxfknfjv3rf2ab5ksxn6hxwa7jih
==> Installing armadillo-9.800.3-fqd7pbnt5epg62wf4ytf23bjcr337ori [61/66]
==> No binary for armadillo-9.800.3-fqd7pbnt5epg62wf4ytf23bjcr337ori found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-fqd7pbnt5epg62wf4ytf23bjcr337ori
  Stage: 0.97s.  Cmake: 0.66s.  Build: 0.69s.  Install: 0.14s.  Post-install: 0.10s.  Total: 2.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-fqd7pbnt5epg62wf4ytf23bjcr337ori
==> Installing cgns-4.4.0-pqzc4uvhyqqswn7b7sssh44kurawb6oa [62/66]
==> No binary for cgns-4.4.0-pqzc4uvhyqqswn7b7sssh44kurawb6oa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-pqzc4uvhyqqswn7b7sssh44kurawb6oa
  Stage: 0.68s.  Cmake: 2.43s.  Build: 26.61s.  Install: 0.28s.  Post-install: 0.05s.  Total: 30.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-pqzc4uvhyqqswn7b7sssh44kurawb6oa
==> Installing matio-1.5.17-uywo4254qiis3p7xrhkh2tfyepv7lp2j [63/66]
==> No binary for matio-1.5.17-uywo4254qiis3p7xrhkh2tfyepv7lp2j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-uywo4254qiis3p7xrhkh2tfyepv7lp2j
  Stage: 1.49s.  Autoreconf: 0.00s.  Configure: 9.65s.  Build: 15.49s.  Install: 0.33s.  Post-install: 0.09s.  Total: 27.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-uywo4254qiis3p7xrhkh2tfyepv7lp2j
==> Installing netcdf-c-4.9.2-ntvfxhgdojtdlb2ul6a4ereuzywdwvt2 [64/66]
==> No binary for netcdf-c-4.9.2-ntvfxhgdojtdlb2ul6a4ereuzywdwvt2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-ntvfxhgdojtdlb2ul6a4ereuzywdwvt2
  Stage: 2.73s.  Autoreconf: 0.00s.  Configure: 28.59s.  Build: 14.98s.  Install: 1.92s.  Post-install: 0.10s.  Total: 48.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ntvfxhgdojtdlb2ul6a4ereuzywdwvt2
==> Installing trilinos-14.0.0-vcoi5acbnczvjj63udoa3n6usjnhiqcq [65/66]
==> No binary for trilinos-14.0.0-vcoi5acbnczvjj63udoa3n6usjnhiqcq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-vcoi5acbnczvjj63udoa3n6usjnhiqcq
  Stage: 6.28s.  Cmake: 20.85s.  Build: 10m 43.96s.  Install: 3.68s.  Post-install: 1.11s.  Total: 11m 16.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vcoi5acbnczvjj63udoa3n6usjnhiqcq
==> Installing moris-main-a3rst4ldkujvv7oli3ozmwqoyv5s6jqv [66/66]
==> No binary for moris-main-a3rst4ldkujvv7oli3ozmwqoyv5s6jqv found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-a3rst4ldkujvv7oli3ozmwqoyv5s6jqv
  Stage: 0.00s.  Cmake: 6.64s.  Build: 4m 32.60s.  Install: 5.43s.  Post-install: 2.98s.  Total: 4m 47.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-a3rst4ldkujvv7oli3ozmwqoyv5s6jqv
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-v43laouxlq5hd33vmswblzdjdh6p7q2i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-537crdnixfgdddll3sf3auzljhyaidmg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-aklg364b2ypquljycbt5avdveomhs6r6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-h3aewfu7t2j24pklyanyemh6czb5tww5
==> Installing libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv [17/73]
==> No binary for libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 6.58s.  Build: 0.74s.  Install: 0.32s.  Post-install: 0.05s.  Total: 8.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-42h3ssw5lspfdbfw2tgvli427ls6rdbg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4rjq4pe3ydzip3jo3ws2tgfr4gfb6ftd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-zwajeq332q3r5o2ye7u65kslhidelxmj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-fwt5fnosj5hkzdxrouq5xmtzrn3jnvz2
==> Installing libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih [23/73]
==> No binary for libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 8.87s.  Build: 1.25s.  Install: 0.47s.  Post-install: 0.04s.  Total: 11.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
==> Installing pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 [24/73]
==> No binary for pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 7.32s.  Build: 12.67s.  Install: 0.97s.  Post-install: 0.06s.  Total: 21.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-4nhpgcmwgclfe2ucobli6nqoebfjjmp6
==> Installing numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp [26/73]
==> No binary for numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 7.90s.  Build: 0.19s.  Install: 1.09s.  Post-install: 0.04s.  Total: 9.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-36l6eutitf4tvnd2x5uzppfypo3f3p7y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
==> Installing util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr [30/73]
==> No binary for util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
  Stage: 1.43s.  Autoreconf: 0.00s.  Configure: 27.03s.  Build: 0.83s.  Install: 0.69s.  Post-install: 0.05s.  Total: 30.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-py5e6uk4ablabwq5b24wcoruarbjx3dq
==> Installing sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu [33/73]
==> No binary for sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu found: installing from source
==> Fetching https://www.sqlite.org/2023/sqlite-autoconf-3430200.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 6.20s.  Build: 1m 0.15s.  Install: 0.31s.  Post-install: 0.06s.  Total: 1m 7.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-3wfxioaze4xa5btyrk6rn6r4y4ymmodr
==> Installing libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf [36/73]
==> No binary for libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 9.83s.  Build: 1.21s.  Install: 0.51s.  Post-install: 0.06s.  Total: 12.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-egepjwfikbqhzm7gcyevhr24gz3iy77r
==> Installing Tpmumps-3.0.4-kz6fshfnliwqcu5a7wb47psofottt4en [38/73]
==> No binary for Tpmumps-3.0.4-kz6fshfnliwqcu5a7wb47psofottt4en found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-kz6fshfnliwqcu5a7wb47psofottt4en
  Stage: 1.29s.  Autoreconf: 0.53s.  Configure: 7.49s.  Build: 13.67s.  Install: 0.27s.  Post-install: 0.04s.  Total: 23.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-kz6fshfnliwqcu5a7wb47psofottt4en
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-d4x6mh3vzemyt72wnmovak5dh2zouwe3
==> Installing swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n [42/73]
==> No binary for swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 12.39s.  Build: 4.11s.  Install: 7.51s.  Post-install: 0.12s.  Total: 24.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-xhaeoqhnq346hl37vrvoeagkemqiwc6y
==> Installing expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq [44/73]
==> No binary for expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 8.79s.  Build: 4.84s.  Install: 0.52s.  Post-install: 0.04s.  Total: 14.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
==> Installing ipopt-3.14.5-qcctu73ffiiwykqfgbecgl7jnqfer4f3 [45/73]
==> No binary for ipopt-3.14.5-qcctu73ffiiwykqfgbecgl7jnqfer4f3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-qcctu73ffiiwykqfgbecgl7jnqfer4f3
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 13.68s.  Build: 1m 46.00s.  Install: 0.99s.  Post-install: 0.05s.  Total: 2m 1.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-qcctu73ffiiwykqfgbecgl7jnqfer4f3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-vmm4i53tj4rj2ms6vjm2vozzqzenwx6h
==> Installing googletest-1.12.1-bhilchhu6f2siedt4xxnfo46omfuq2l6 [49/73]
==> No binary for googletest-1.12.1-bhilchhu6f2siedt4xxnfo46omfuq2l6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-bhilchhu6f2siedt4xxnfo46omfuq2l6
  Stage: 0.59s.  Cmake: 1.16s.  Build: 8.58s.  Install: 0.15s.  Post-install: 0.04s.  Total: 10.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-bhilchhu6f2siedt4xxnfo46omfuq2l6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-twbsgvea44b2rbabmunfzdoxzkdaq2pj
==> Installing python-3.11.6-6gkadb7xrv5ivya2bqafuwmeacmiyqjc [51/73]
==> No binary for python-3.11.6-6gkadb7xrv5ivya2bqafuwmeacmiyqjc found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.6/Python-3.11.6.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-6gkadb7xrv5ivya2bqafuwmeacmiyqjc
  Stage: 1.43s.  Configure: 1m 0.69s.  Build: 18.96s.  Install: 10.17s.  Post-install: 1.02s.  Total: 1m 32.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-6gkadb7xrv5ivya2bqafuwmeacmiyqjc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-popggwrrze4k4trdudqqsk4lcqiaoo42
==> Installing esp-121Lin-7iwjendgsfznizj4zmpqmpuwobvh3yfo [53/73]
==> No binary for esp-121Lin-7iwjendgsfznizj4zmpqmpuwobvh3yfo found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-7iwjendgsfznizj4zmpqmpuwobvh3yfo
  Stage: 14.15s.  Install: 0.43s.  Post-install: 0.84s.  Total: 15.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7iwjendgsfznizj4zmpqmpuwobvh3yfo
==> Installing py-pip-23.1.2-q7ospzzdwuampoc4smeo5nkcyp62ximu [54/73]
==> No binary for py-pip-23.1.2-q7ospzzdwuampoc4smeo5nkcyp62ximu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-q7ospzzdwuampoc4smeo5nkcyp62ximu
  Stage: 0.42s.  Install: 2.25s.  Post-install: 0.16s.  Total: 2.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-q7ospzzdwuampoc4smeo5nkcyp62ximu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2xio6fp3veuyykyrtdd3t77lx4tkakuj
==> Installing py-wheel-0.41.2-aiqdgoocas6emgbcsomtrbd5kfmoe5za [56/73]
==> No binary for py-wheel-0.41.2-aiqdgoocas6emgbcsomtrbd5kfmoe5za found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-aiqdgoocas6emgbcsomtrbd5kfmoe5za
  Stage: 0.79s.  Install: 0.48s.  Post-install: 0.04s.  Total: 1.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-aiqdgoocas6emgbcsomtrbd5kfmoe5za
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-lomebolrpjbchur53vepqg64qn23lr3q
==> Installing py-setuptools-63.4.3-zcf2npbiongh25xihj67brdx2ibtdklp [58/73]
==> No binary for py-setuptools-63.4.3-zcf2npbiongh25xihj67brdx2ibtdklp found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/s/setuptools/setuptools-63.4.3.tar.gz
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-63.4.3-zcf2npbiongh25xihj67brdx2ibtdklp
  Stage: 1.01s.  Install: 1.82s.  Post-install: 0.09s.  Total: 2.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-63.4.3-zcf2npbiongh25xihj67brdx2ibtdklp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-qaaxd42jzwsjairetgh2jfdkc3batj6c
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-rb5gsm4gwkyrxq6zydoknlmw65lov6kj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-m23hzvdb6xroxrdljhe2oz6nkf3fgxuk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-6lnj6pgr5ouxfhy4tanmxqoefpsycw53
==> Installing py-cython-0.29.36-ene56xrwr4jysqt5jyztkdfbrl5oowew [63/73]
==> No binary for py-cython-0.29.36-ene56xrwr4jysqt5jyztkdfbrl5oowew found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/41c0cfd2d754e383c9eeb95effc9aa4ab847d0c9747077ddd7c0dcb68c3bc01f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-cython/5712.patch
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-0.29.36-ene56xrwr4jysqt5jyztkdfbrl5oowew
  Stage: 0.55s.  Install: 46.98s.  Post-install: 0.10s.  Total: 47.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-0.29.36-ene56xrwr4jysqt5jyztkdfbrl5oowew
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-fqd7pbnt5epg62wf4ytf23bjcr337ori
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-pqzc4uvhyqqswn7b7sssh44kurawb6oa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-uywo4254qiis3p7xrhkh2tfyepv7lp2j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ntvfxhgdojtdlb2ul6a4ereuzywdwvt2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-g6p5pxfknfjv3rf2ab5ksxn6hxwa7jih
==> Installing py-numpy-1.25.2-vehxpjnw73eherrmbjj7rrof2oph7uvg [69/73]
==> No binary for py-numpy-1.25.2-vehxpjnw73eherrmbjj7rrof2oph7uvg found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.25.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.25.2-vehxpjnw73eherrmbjj7rrof2oph7uvg
  Stage: 1.61s.  Install: 2m 51.52s.  Post-install: 0.25s.  Total: 2m 53.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.25.2-vehxpjnw73eherrmbjj7rrof2oph7uvg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vcoi5acbnczvjj63udoa3n6usjnhiqcq
==> Installing nlopt-2.7.0-uccthnubgxlf4ir2m7c4s62q6xvgtry2 [71/73]
==> No binary for nlopt-2.7.0-uccthnubgxlf4ir2m7c4s62q6xvgtry2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-uccthnubgxlf4ir2m7c4s62q6xvgtry2
  Stage: 0.64s.  Cmake: 5.51s.  Build: 7.69s.  Install: 0.17s.  Post-install: 0.05s.  Total: 14.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-uccthnubgxlf4ir2m7c4s62q6xvgtry2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-a3rst4ldkujvv7oli3ozmwqoyv5s6jqv
==> Installing platoengine-develop-ui23a7p24mwchhozvslrsdarb3p7sbrv [73/73]
==> No binary for platoengine-develop-ui23a7p24mwchhozvslrsdarb3p7sbrv found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-ui23a7p24mwchhozvslrsdarb3p7sbrv
  Stage: 0.00s.  Cmake: 7.89s.  Build: 1m 46.29s.  Install: 0.90s.  Post-install: 0.56s.  Total: 1m 55.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-ui23a7p24mwchhozvslrsdarb3p7sbrv
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-v43laouxlq5hd33vmswblzdjdh6p7q2i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-4nhpgcmwgclfe2ucobli6nqoebfjjmp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4rjq4pe3ydzip3jo3ws2tgfr4gfb6ftd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-bhilchhu6f2siedt4xxnfo46omfuq2l6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-h3aewfu7t2j24pklyanyemh6czb5tww5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-42h3ssw5lspfdbfw2tgvli427ls6rdbg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-aklg364b2ypquljycbt5avdveomhs6r6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-fwt5fnosj5hkzdxrouq5xmtzrn3jnvz2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-zwajeq332q3r5o2ye7u65kslhidelxmj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-537crdnixfgdddll3sf3auzljhyaidmg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-36l6eutitf4tvnd2x5uzppfypo3f3p7y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-d4x6mh3vzemyt72wnmovak5dh2zouwe3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-3wfxioaze4xa5btyrk6rn6r4y4ymmodr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-py5e6uk4ablabwq5b24wcoruarbjx3dq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-egepjwfikbqhzm7gcyevhr24gz3iy77r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-kz6fshfnliwqcu5a7wb47psofottt4en
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-vmm4i53tj4rj2ms6vjm2vozzqzenwx6h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-xhaeoqhnq346hl37vrvoeagkemqiwc6y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-qcctu73ffiiwykqfgbecgl7jnqfer4f3
==> Installing arborx-v1.1-6oov5awwg2t2a4niht2couqw5bibfcae [50/72]
==> No binary for arborx-v1.1-6oov5awwg2t2a4niht2couqw5bibfcae found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-6oov5awwg2t2a4niht2couqw5bibfcae
  Stage: 0.55s.  Cmake: 0.33s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-6oov5awwg2t2a4niht2couqw5bibfcae
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-6gkadb7xrv5ivya2bqafuwmeacmiyqjc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-popggwrrze4k4trdudqqsk4lcqiaoo42
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-twbsgvea44b2rbabmunfzdoxzkdaq2pj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-63.4.3-zcf2npbiongh25xihj67brdx2ibtdklp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7iwjendgsfznizj4zmpqmpuwobvh3yfo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2xio6fp3veuyykyrtdd3t77lx4tkakuj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.25.2-vehxpjnw73eherrmbjj7rrof2oph7uvg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-lomebolrpjbchur53vepqg64qn23lr3q
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-uccthnubgxlf4ir2m7c4s62q6xvgtry2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-rb5gsm4gwkyrxq6zydoknlmw65lov6kj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-qaaxd42jzwsjairetgh2jfdkc3batj6c
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-6lnj6pgr5ouxfhy4tanmxqoefpsycw53
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-m23hzvdb6xroxrdljhe2oz6nkf3fgxuk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-pqzc4uvhyqqswn7b7sssh44kurawb6oa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-uywo4254qiis3p7xrhkh2tfyepv7lp2j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-fqd7pbnt5epg62wf4ytf23bjcr337ori
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-g6p5pxfknfjv3rf2ab5ksxn6hxwa7jih
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ntvfxhgdojtdlb2ul6a4ereuzywdwvt2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vcoi5acbnczvjj63udoa3n6usjnhiqcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-a3rst4ldkujvv7oli3ozmwqoyv5s6jqv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-ui23a7p24mwchhozvslrsdarb3p7sbrv
==> Installing platoanalyze-develop-wrv3sofwcmrbcij4fbysvzwtqiycwjl6 [72/72]
==> No binary for platoanalyze-develop-wrv3sofwcmrbcij4fbysvzwtqiycwjl6 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-wrv3sofwcmrbcij4fbysvzwtqiycwjl6
  Stage: 0.00s.  Cmake: 3.63s.  Build: 7m 0.41s.  Install: 0.80s.  Post-install: 0.24s.  Total: 7m 5.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-wrv3sofwcmrbcij4fbysvzwtqiycwjl6
==> Updating view at /projects/NT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-ui23a7p
Test project /projects/NT_Morph/engine/spack-build-ui23a7p
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.19 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.90 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.25 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   56.15 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    1.42 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed   10.76 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  767.49 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.64 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed  178.05 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    9.32 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed  141.81 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  244.13 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    9.88 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed  647.03 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  1162.79 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  1162.44 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.50 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.61 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.58 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    1.57 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   48.27 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  2122.79 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  2123.89 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    6.94 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed  151.53 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.31 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 2968.88 sec*proc (4 tests)
medium    = 3254.58 sec*proc (8 tests)
small     =  27.49 sec*proc (7 tests)

Total Test time (real) = 8858.27 sec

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
Output from these tests are in: /projects/NT_Morph/engine/spack-build-ui23a7p/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-wrv3sof
Test project /projects/NT_Morph/analyze/spack-build-wrv3sof
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.30 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................   Passed    0.26 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................   Passed    0.27 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................   Passed    0.29 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.23 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.24 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.17 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................   Passed    0.26 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................   Passed    0.28 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................   Passed    0.29 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.16 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.18 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.23 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................   Passed    0.28 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................   Passed    0.30 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................   Passed    0.31 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................   Passed    0.27 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................   Passed    0.32 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................   Passed    0.28 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................   Passed    0.24 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................   Passed    0.25 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................   Passed    0.33 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............   Passed    0.28 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................   Passed    0.26 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.29 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........   Passed    0.27 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...   Passed    0.28 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................   Passed    0.34 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.24 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   10.54 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

94% tests passed, 2 tests failed out of 31

Total Test time (real) =  20.28 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	 30 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/analyze/spack-build-wrv3sof/Testing/Temporary/LastTest.log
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
 -   gque4xf  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/MFNT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   6oov5aw      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   xhaeoqh      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   py5e6uk          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   jj36rlw              ^nghttp2@1.52.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ukvyih4          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   j4rskoy          ^zlib-ng@2.1.3%gcc@11.4.0+compat+opt build_system=autotools patches=299b958,ae9077a,b692621 arch=linux-ubuntu22.04-cascadelake
 -   7iwjend      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4sjzepp      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zwajeq3      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ixh5f27      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/MFNT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   bhilchh          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   qcctu73          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kz6fshf              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uccthnu          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   yqmfcwu              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t6kdwls                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x4j4fsb          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zpyyxpp          ^openmpi@4.1.6%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   4nhpgcm              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   3p4qooo                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   3mbload                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   udhkozf                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2xio6fp              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   popggwr                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   k5mqgnx                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   alkcvth                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   vajisge                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   irkpaii              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   636vszt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   twbsgve              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   36l6eut                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vehxpjn          ^py-numpy@1.25.2%gcc@11.4.0+blas+lapack build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   ene56xr              ^py-cython@0.29.36%gcc@11.4.0 build_system=python_pip patches=c4369ad arch=linux-ubuntu22.04-cascadelake
 -   q7ospzz              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zcf2npb              ^py-setuptools@63.4.3%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   aiqdgoo              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6gkadb7      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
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
 -   aklg364          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   v43laou          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   e64dtre          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nbazdse          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   4s2gkao          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6do4n5r          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l34wpok          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   xhgryu7      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   v7tlha4          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   5uhf7bz              ^hdf5@1.14.2%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vjj4sfr          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   fys7dwx              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e6r7653                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kztihdf          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   537crdn          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   sj4dmtw          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   3wfxioa              ^c-blosc@1.21.4%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   g4pbk2s                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   h3aewfu                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   4rjq4pe              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   a23kgap              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   hsly4gv          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w5horug              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   7pp6n3u                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   exahuqd          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   makf4ow          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs [1/78]
==> No binary for gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
  Stage: 0.55s.  Install: 17.89s.  Post-install: 0.06s.  Total: 18.53s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-4sjzeppzutdddk4n4m3fi23esc3yaygs
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/78]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.40s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.47s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf [3/78]
==> No binary for boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.83.0/source/boost_1_83_0.tar.bz2
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
  Stage: 18.90s.  Install: 44.95s.  Post-install: 1.73s.  Total: 1m 5.61s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
==> Installing xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct [4/78]
==> No binary for xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 12.49s.  Build: 3.66s.  Install: 2.22s.  Post-install: 0.06s.  Total: 19.27s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-l34wpokhtlckvgb5o5fj5aaxufsxs4ct
==> Installing lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u [5/78]
==> No binary for lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
  Stage: 0.26s.  Edit: 0.00s.  Build: 1.46s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1.95s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-g4pbk2sbcepn5vwbqhwt4jkvtvwyil5u
==> Installing util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo [6/78]
==> No binary for util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 1.98s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-e6r7653wu6ahqowrpmuwzmwqt3jkooeo
==> Installing berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi [7/78]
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
  Stage: 1.32s.  Autoreconf: 0.00s.  Configure: 21.95s.  Build: 5.62s.  Install: 0.82s.  Post-install: 0.05s.  Total: 29.81s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-636vsztft3t4hu3iy4ex6ncewyh24goi
==> Installing findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr [8/78]
==> No binary for findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 59.65s.  Build: 3.35s.  Install: 1.64s.  Post-install: 0.08s.  Total: 1m 5.42s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-alkcvthu47ncss2v2r46huoy5mp6umtr
==> Installing pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 [9/78]
==> No binary for pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 6.81s.  Build: 12.57s.  Install: 0.96s.  Post-install: 0.07s.  Total: 21.05s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-t6kdwlsnsmozfzgbk3y2m2433tv33i52
==> Installing pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd [10/78]
==> No binary for pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 5.02s.  Build: 1.29s.  Install: 0.38s.  Post-install: 0.04s.  Total: 7.17s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-e64dtre2fpgfeuxavgbdyg5vaazm2yrd
==> Installing zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4 [11/78]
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
  Stage: 1.91s.  Autoreconf: 0.00s.  Configure: 4.70s.  Build: 1.06s.  Install: 0.14s.  Post-install: 0.04s.  Total: 7.92s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-j4rskoy5yptueo3a7cw2e2kfmuc77pe4
==> Installing libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn [12/78]
==> No binary for libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 21.60s.  Build: 7.73s.  Install: 1.26s.  Post-install: 0.05s.  Total: 31.18s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-ay7liyd5n36j2gnrranscoe5kimtlfzn
==> Installing libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw [13/78]
==> No binary for libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 7.37s.  Build: 0.83s.  Install: 0.21s.  Post-install: 0.04s.  Total: 8.90s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-7pp6n3u2aigc7v5gnbdya2kc75azotsw
==> Installing zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf [14/78]
==> No binary for zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
  Stage: 1.15s.  Edit: 0.69s.  Build: 0.52s.  Install: 0.16s.  Post-install: 0.05s.  Total: 2.62s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-makf4ow5yu2obbxhawhk4tfyve6brhnf
==> Installing libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv [15/78]
==> No binary for libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 6.60s.  Build: 0.72s.  Install: 0.33s.  Post-install: 0.04s.  Total: 8.01s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-aqkjrthe4escikefmqgo6jsciekkcbgv
==> Installing numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp [16/78]
==> No binary for numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 7.95s.  Build: 0.19s.  Install: 1.10s.  Post-install: 0.04s.  Total: 9.73s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x4j4fsbpdzels4ajts7tasnu5daaoowp
==> Installing zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb [17/78]
==> No binary for zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
  Stage: 0.34s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.08s.  Post-install: 0.05s.  Total: 13.52s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-a23kgap55ejwc7hamedw2v7ynr2s76vb
==> Installing libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih [18/78]
==> No binary for libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 8.99s.  Build: 1.24s.  Install: 0.46s.  Post-install: 0.04s.  Total: 11.23s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-zsb5u3ncxdbuewbtslkdwtihffoytuih
==> Installing nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45 [19/78]
==> No binary for nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/9877caa62bd72dde1331da38ce039dadb049817a01c3bdee809da15b754771b8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 14.89s.  Build: 2.73s.  Install: 0.51s.  Post-install: 0.04s.  Total: 18.65s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-jj36rlwpb6c3vkovjfqt6nijnhugga45
==> Installing util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr [20/78]
==> No binary for util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 27.15s.  Build: 0.89s.  Install: 0.65s.  Post-install: 0.05s.  Total: 29.65s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-6do4n5r43hso3kx72edxzxctgxlsihkr
==> Installing ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel [21/78]
==> No binary for ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 38.89s.  Build: 14.23s.  Install: 6.59s.  Post-install: 0.32s.  Total: 1m 0.56s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ukvyih4m4slnqrp5jjzzzymiqwbnsuel
==> Installing swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n [22/78]
==> No binary for swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 12.41s.  Build: 4.13s.  Install: 7.52s.  Post-install: 0.12s.  Total: 24.87s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-yqmfcwub5vneqasfkw2j4jv3ieuk3f4n
==> Installing pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa [23/78]
==> No binary for pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
  Stage: 0.22s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.49s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-epjjuojluohlandyo2pgqiqpebjcxjaa
==> Installing diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb [24/78]
==> No binary for diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 40.32s.  Build: 1.74s.  Install: 0.89s.  Post-install: 0.05s.  Total: 43.51s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-juspylc5cubsrdose7xscnnbaody6dzb
==> Installing libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a [25/78]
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
  Stage: 1.18s.  Autoreconf: 0.00s.  Configure: 9.18s.  Build: 5.17s.  Install: 0.52s.  Post-install: 0.06s.  Total: 16.19s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-u2ornl54cgtvpzkn3sap2vexyoitrn3a
==> Installing libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf [26/78]
==> No binary for libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 9.85s.  Build: 1.20s.  Install: 0.50s.  Post-install: 0.07s.  Total: 11.98s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-a474bb7m4x34fuq22obfu33btqywhcpf
==> Installing readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 [27/78]
==> No binary for readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 9.94s.  Build: 1.13s.  Install: 0.19s.  Post-install: 0.04s.  Total: 11.91s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-nbazdseaxzdmimkqcrytc4b32p2kand7
==> Installing libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui [28/78]
==> No binary for libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 10.55s.  Build: 1.86s.  Install: 0.35s.  Post-install: 0.04s.  Total: 13.16s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-vajisgem3xxfy44v6vtr2iyuyjlxr6ui
==> Installing m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5 [29/78]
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
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 51.32s.  Build: 3.46s.  Install: 0.90s.  Post-install: 0.04s.  Total: 56.22s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-w5horug7o2byejxx6v5cwpqqf6najgx5
==> Installing bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk [30/78]
==> No binary for bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
  Stage: 0.32s.  Install: 1.91s.  Post-install: 0.04s.  Total: 2.32s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-66bkjihftw7hwnihjadrjyuem3bijjzk
==> Installing expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq [31/78]
==> No binary for expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 8.87s.  Build: 4.82s.  Install: 0.52s.  Post-install: 0.04s.  Total: 14.65s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-gmasvbwo7h7j5hfsuuxnhq222f4t66iq
==> Installing sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu [32/78]
==> No binary for sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu found: installing from source
==> Fetching https://www.sqlite.org/2023/sqlite-autoconf-3430200.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu
  Stage: 1.10s.  Autoreconf: 0.00s.  Configure: 6.31s.  Build: 1m 0.09s.  Install: 0.27s.  Post-install: 0.06s.  Total: 1m 7.90s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-4s2gkao2xkwghqct266zvypbf3k7znsu
==> Installing gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo [33/78]
==> No binary for gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 8.34s.  Build: 2.18s.  Install: 1.05s.  Post-install: 0.05s.  Total: 12.00s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-gg2cme7dobyoww5smnzojryt66dek5xo
==> Installing libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac [34/78]
==> No binary for libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 11.69s.  Build: 1.52s.  Install: 0.81s.  Post-install: 0.04s.  Total: 14.49s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-udhkozfb5ks7ldyijubpmkrc5zhy7tac
==> Installing tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w [35/78]
==> No binary for tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 47.88s.  Build: 3.76s.  Install: 0.91s.  Post-install: 0.05s.  Total: 53.18s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-canvasnnwmbw7bk2dgpqgp6o7ij4iw7w
==> Installing perl-5.38.0-irkpaiitkexd6lss4qqaho5gjlij6qij [36/78]
==> No binary for perl-5.38.0-irkpaiitkexd6lss4qqaho5gjlij6qij found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-irkpaiitkexd6lss4qqaho5gjlij6qij/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-irkpaiitkexd6lss4qqaho5gjlij6qij/spack-src/cpanm/cpanm
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-irkpaiitkexd6lss4qqaho5gjlij6qij
  Stage: 1.33s.  Configure: 1m 12.03s.  Build: 25.07s.  Install: 15.10s.  Post-install: 0.37s.  Total: 1m 53.97s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-irkpaiitkexd6lss4qqaho5gjlij6qij
==> Installing libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf [37/78]
==> No binary for libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 7.78s.  Build: 1.18s.  Install: 0.34s.  Post-install: 0.03s.  Total: 9.71s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-fys7dwxm4rucbtusfmqp27bqhjeoq6gf
==> Installing gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw [38/78]
==> No binary for gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.3.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
  Stage: 3.19s.  Autoreconf: 0.00s.  Configure: 2m 43.79s.  Build: 1m 55.42s.  Install: 26.97s.  Post-install: 0.28s.  Total: 5m 9.72s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.3-esaurx4hhuw72swepsmuovma5ffsxhnw
==> Installing autoconf-2.69-3p4qooonf6srzq2ha2oodcvixjgftgkk [39/78]
==> No binary for autoconf-2.69-3p4qooonf6srzq2ha2oodcvixjgftgkk found: installing from source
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
==> autoconf: Successfully installed autoconf-2.69-3p4qooonf6srzq2ha2oodcvixjgftgkk
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 2.24s.  Build: 1.25s.  Install: 0.54s.  Post-install: 0.05s.  Total: 5.18s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-3p4qooonf6srzq2ha2oodcvixjgftgkk
==> Installing libxcrypt-4.4.35-aklg364b2ypquljycbt5avdveomhs6r6 [40/78]
==> No binary for libxcrypt-4.4.35-aklg364b2ypquljycbt5avdveomhs6r6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-aklg364b2ypquljycbt5avdveomhs6r6
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 9.42s.  Build: 1.89s.  Install: 0.36s.  Post-install: 0.04s.  Total: 12.10s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-aklg364b2ypquljycbt5avdveomhs6r6
==> Installing openssl-3.1.3-v43laouxlq5hd33vmswblzdjdh6p7q2i [41/78]
==> No binary for openssl-3.1.3-v43laouxlq5hd33vmswblzdjdh6p7q2i found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.1.3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-v43laouxlq5hd33vmswblzdjdh6p7q2i
  Stage: 1.93s.  Install: 29.14s.  Post-install: 0.07s.  Total: 31.20s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-v43laouxlq5hd33vmswblzdjdh6p7q2i
==> Installing hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5 [42/78]
==> No binary for hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 22.64s.  Build: 6.06s.  Install: 1.39s.  Post-install: 0.10s.  Total: 30.77s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-vjj4sfrmz3pg55adfbar4oix273e2iy5
==> Installing bison-3.8.2-k5mqgnxwqhea4cf62hklnoapiimvtzys [43/78]
==> No binary for bison-3.8.2-k5mqgnxwqhea4cf62hklnoapiimvtzys found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-k5mqgnxwqhea4cf62hklnoapiimvtzys
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 42.66s.  Build: 1.91s.  Install: 1.62s.  Post-install: 0.07s.  Total: 46.96s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-k5mqgnxwqhea4cf62hklnoapiimvtzys
==> Installing automake-1.16.5-3mbloadat4zoolh44if6ajjbikpct5dv [44/78]
==> No binary for automake-1.16.5-3mbloadat4zoolh44if6ajjbikpct5dv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-3mbloadat4zoolh44if6ajjbikpct5dv
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 3.42s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.05s.  Total: 4.68s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-3mbloadat4zoolh44if6ajjbikpct5dv
==> Installing curl-8.4.0-py5e6uk4ablabwq5b24wcoruarbjx3dq [45/78]
==> No binary for curl-8.4.0-py5e6uk4ablabwq5b24wcoruarbjx3dq found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.4.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-py5e6uk4ablabwq5b24wcoruarbjx3dq
  Stage: 2.11s.  Autoreconf: 0.00s.  Configure: 35.07s.  Build: 6.73s.  Install: 1.01s.  Post-install: 0.09s.  Total: 45.11s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-py5e6uk4ablabwq5b24wcoruarbjx3dq
==> Installing libevent-2.1.12-36l6eutitf4tvnd2x5uzppfypo3f3p7y [46/78]
==> No binary for libevent-2.1.12-36l6eutitf4tvnd2x5uzppfypo3f3p7y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-36l6eutitf4tvnd2x5uzppfypo3f3p7y
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 18.69s.  Build: 3.47s.  Install: 0.76s.  Post-install: 0.05s.  Total: 23.42s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-36l6eutitf4tvnd2x5uzppfypo3f3p7y
==> Installing python-3.11.6-6gkadb7xrv5ivya2bqafuwmeacmiyqjc [47/78]
==> No binary for python-3.11.6-6gkadb7xrv5ivya2bqafuwmeacmiyqjc found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.6/Python-3.11.6.tgz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-6gkadb7xrv5ivya2bqafuwmeacmiyqjc
  Stage: 1.57s.  Configure: 1m 1.42s.  Build: 18.85s.  Install: 10.05s.  Post-install: 1.05s.  Total: 1m 33.05s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-6gkadb7xrv5ivya2bqafuwmeacmiyqjc
==> Installing krb5-1.20.1-popggwrrze4k4trdudqqsk4lcqiaoo42 [48/78]
==> No binary for krb5-1.20.1-popggwrrze4k4trdudqqsk4lcqiaoo42 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-popggwrrze4k4trdudqqsk4lcqiaoo42
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 27.85s.  Build: 17.02s.  Install: 2.22s.  Post-install: 0.07s.  Total: 47.89s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-popggwrrze4k4trdudqqsk4lcqiaoo42
==> Installing numactl-2.0.14-4nhpgcmwgclfe2ucobli6nqoebfjjmp6 [49/78]
==> No binary for numactl-2.0.14-4nhpgcmwgclfe2ucobli6nqoebfjjmp6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-4nhpgcmwgclfe2ucobli6nqoebfjjmp6
  Stage: 0.25s.  Autoreconf: 4.68s.  Configure: 4.93s.  Build: 1.48s.  Install: 0.53s.  Post-install: 0.04s.  Total: 12.00s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-4nhpgcmwgclfe2ucobli6nqoebfjjmp6
==> Installing cmake-3.26.3-xhaeoqhnq346hl37vrvoeagkemqiwc6y [50/78]
==> No binary for cmake-3.26.3-xhaeoqhnq346hl37vrvoeagkemqiwc6y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-xhaeoqhnq346hl37vrvoeagkemqiwc6y
  Stage: 0.85s.  Bootstrap: 1m 16.37s.  Build: 1m 3.37s.  Install: 1.64s.  Post-install: 0.38s.  Total: 2m 22.67s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-xhaeoqhnq346hl37vrvoeagkemqiwc6y
==> Installing pmix-5.0.1-twbsgvea44b2rbabmunfzdoxzkdaq2pj [51/78]
==> No binary for pmix-5.0.1-twbsgvea44b2rbabmunfzdoxzkdaq2pj found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.1/pmix-5.0.1.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-twbsgvea44b2rbabmunfzdoxzkdaq2pj
  Stage: 2.43s.  Autoreconf: 0.00s.  Configure: 37.31s.  Build: 1m 4.19s.  Install: 6.44s.  Post-install: 0.10s.  Total: 1m 50.58s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-twbsgvea44b2rbabmunfzdoxzkdaq2pj
==> Installing py-pip-23.1.2-q7ospzzdwuampoc4smeo5nkcyp62ximu [52/78]
==> No binary for py-pip-23.1.2-q7ospzzdwuampoc4smeo5nkcyp62ximu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-q7ospzzdwuampoc4smeo5nkcyp62ximu
  Stage: 0.29s.  Install: 2.24s.  Post-install: 0.15s.  Total: 2.79s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-q7ospzzdwuampoc4smeo5nkcyp62ximu
==> Installing esp-121Lin-7iwjendgsfznizj4zmpqmpuwobvh3yfo [53/78]
==> No binary for esp-121Lin-7iwjendgsfznizj4zmpqmpuwobvh3yfo found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-7iwjendgsfznizj4zmpqmpuwobvh3yfo
  Stage: 25.65s.  Install: 0.41s.  Post-install: 0.82s.  Total: 26.98s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7iwjendgsfznizj4zmpqmpuwobvh3yfo
==> Installing openssh-9.5p1-2xio6fp3veuyykyrtdd3t77lx4tkakuj [54/78]
==> No binary for openssh-9.5p1-2xio6fp3veuyykyrtdd3t77lx4tkakuj found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.5p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-2xio6fp3veuyykyrtdd3t77lx4tkakuj
  Stage: 1.24s.  Autoreconf: 0.00s.  Configure: 51.95s.  Build: 3.06s.  Install: 0.57s.  Post-install: 0.05s.  Total: 56.99s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2xio6fp3veuyykyrtdd3t77lx4tkakuj
==> Installing metis-5.1.0-537crdnixfgdddll3sf3auzljhyaidmg [55/78]
==> No binary for metis-5.1.0-537crdnixfgdddll3sf3auzljhyaidmg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-537crdnixfgdddll3sf3auzljhyaidmg
  Stage: 0.45s.  Cmake: 1.00s.  Build: 1.55s.  Install: 0.17s.  Post-install: 0.04s.  Total: 3.30s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-537crdnixfgdddll3sf3auzljhyaidmg
==> Installing googletest-1.12.1-bhilchhu6f2siedt4xxnfo46omfuq2l6 [56/78]
==> No binary for googletest-1.12.1-bhilchhu6f2siedt4xxnfo46omfuq2l6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-bhilchhu6f2siedt4xxnfo46omfuq2l6
  Stage: 0.31s.  Cmake: 1.13s.  Build: 8.59s.  Install: 0.15s.  Post-install: 0.04s.  Total: 10.32s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-bhilchhu6f2siedt4xxnfo46omfuq2l6
==> Installing snappy-1.1.10-h3aewfu7t2j24pklyanyemh6czb5tww5 [57/78]
==> No binary for snappy-1.1.10-h3aewfu7t2j24pklyanyemh6czb5tww5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-h3aewfu7t2j24pklyanyemh6czb5tww5
  Stage: 0.33s.  Cmake: 3.88s.  Build: 1.21s.  Install: 0.08s.  Post-install: 0.04s.  Total: 5.63s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-h3aewfu7t2j24pklyanyemh6czb5tww5
==> Installing libaec-1.0.6-4rjq4pe3ydzip3jo3ws2tgfr4gfb6ftd [58/78]
==> No binary for libaec-1.0.6-4rjq4pe3ydzip3jo3ws2tgfr4gfb6ftd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-4rjq4pe3ydzip3jo3ws2tgfr4gfb6ftd
  Stage: 0.35s.  Cmake: 0.73s.  Build: 0.86s.  Install: 0.13s.  Post-install: 0.04s.  Total: 2.21s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4rjq4pe3ydzip3jo3ws2tgfr4gfb6ftd
==> Installing arborx-v1.1-6oov5awwg2t2a4niht2couqw5bibfcae [59/78]
==> No binary for arborx-v1.1-6oov5awwg2t2a4niht2couqw5bibfcae found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-6oov5awwg2t2a4niht2couqw5bibfcae
  Stage: 0.24s.  Cmake: 0.33s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 0.86s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-6oov5awwg2t2a4niht2couqw5bibfcae
==> Installing netlib-lapack-3.11.0-zwajeq332q3r5o2ye7u65kslhidelxmj [60/78]
==> No binary for netlib-lapack-3.11.0-zwajeq332q3r5o2ye7u65kslhidelxmj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-zwajeq332q3r5o2ye7u65kslhidelxmj
  Stage: 0.66s.  Cmake: 7.33s.  Build: 31.84s.  Install: 1.00s.  Post-install: 0.06s.  Total: 40.96s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-zwajeq332q3r5o2ye7u65kslhidelxmj
==> Installing py-wheel-0.41.2-aiqdgoocas6emgbcsomtrbd5kfmoe5za [61/78]
==> No binary for py-wheel-0.41.2-aiqdgoocas6emgbcsomtrbd5kfmoe5za found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-aiqdgoocas6emgbcsomtrbd5kfmoe5za
  Stage: 0.71s.  Install: 0.47s.  Post-install: 0.04s.  Total: 1.31s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-aiqdgoocas6emgbcsomtrbd5kfmoe5za
==> Installing openmpi-4.1.6-zpyyxpptco4zswghukjbdykdlchi72lt [62/78]
==> No binary for openmpi-4.1.6-zpyyxpptco4zswghukjbdykdlchi72lt found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.6.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-zpyyxpptco4zswghukjbdykdlchi72lt
  Stage: 3.09s.  Autoreconf: 0.00s.  Configure: 3m 30.73s.  Build: 3m 17.78s.  Install: 25.92s.  Post-install: 0.12s.  Total: 7m 17.90s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-zpyyxpptco4zswghukjbdykdlchi72lt
==> Installing c-blosc-1.21.4-3wfxioaze4xa5btyrk6rn6r4y4ymmodr [63/78]
==> No binary for c-blosc-1.21.4-3wfxioaze4xa5btyrk6rn6r4y4ymmodr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e7/e72bd03827b8564bbb3dc3ea0d0e689b4863871ce3861d946f2efd7a186ecf3e.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.4-3wfxioaze4xa5btyrk6rn6r4y4ymmodr
  Stage: 0.38s.  Cmake: 0.53s.  Build: 0.85s.  Install: 0.12s.  Post-install: 0.04s.  Total: 2.01s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-3wfxioaze4xa5btyrk6rn6r4y4ymmodr
==> Installing Tpmumps-3.0.4-kz6fshfnliwqcu5a7wb47psofottt4en [64/78]
==> No binary for Tpmumps-3.0.4-kz6fshfnliwqcu5a7wb47psofottt4en found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-kz6fshfnliwqcu5a7wb47psofottt4en
  Stage: 1.21s.  Autoreconf: 0.57s.  Configure: 7.54s.  Build: 13.66s.  Install: 0.27s.  Post-install: 0.04s.  Total: 23.39s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-kz6fshfnliwqcu5a7wb47psofottt4en
==> Installing py-setuptools-63.4.3-zcf2npbiongh25xihj67brdx2ibtdklp [65/78]
==> No binary for py-setuptools-63.4.3-zcf2npbiongh25xihj67brdx2ibtdklp found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/s/setuptools/setuptools-63.4.3.tar.gz
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-63.4.3-zcf2npbiongh25xihj67brdx2ibtdklp
  Stage: 0.88s.  Install: 1.80s.  Post-install: 0.09s.  Total: 2.86s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-63.4.3-zcf2npbiongh25xihj67brdx2ibtdklp
==> Installing parallel-netcdf-1.12.3-hsly4gvlomto2ratzwcqfv4pgva6u74n [66/78]
==> No binary for parallel-netcdf-1.12.3-hsly4gvlomto2ratzwcqfv4pgva6u74n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-hsly4gvlomto2ratzwcqfv4pgva6u74n
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 31.12s.  Build: 33.21s.  Install: 1.55s.  Post-install: 0.07s.  Total: 1m 6.47s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-hsly4gvlomto2ratzwcqfv4pgva6u74n
==> Installing parmetis-4.0.3-exahuqdquqx7yckkx7gr7dqlhoalqn6z [67/78]
==> No binary for parmetis-4.0.3-exahuqdquqx7yckkx7gr7dqlhoalqn6z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-exahuqdquqx7yckkx7gr7dqlhoalqn6z
  Stage: 0.47s.  Cmake: 0.74s.  Build: 1.55s.  Install: 0.15s.  Post-install: 0.05s.  Total: 3.09s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-exahuqdquqx7yckkx7gr7dqlhoalqn6z
==> Installing hdf5-1.14.2-5uhf7bzsjfubsjz2v2ffirkcuouyltq5 [68/78]
==> No binary for hdf5-1.14.2-5uhf7bzsjfubsjz2v2ffirkcuouyltq5 found: installing from source
==> Fetching https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.14/hdf5-1.14.2/src/hdf5-1.14.2.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.2-5uhf7bzsjfubsjz2v2ffirkcuouyltq5
  Stage: 14.09s.  Cmake: 20.92s.  Build: 22.45s.  Install: 0.69s.  Post-install: 0.17s.  Total: 58.44s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-5uhf7bzsjfubsjz2v2ffirkcuouyltq5
==> Installing ipopt-3.14.5-qcctu73ffiiwykqfgbecgl7jnqfer4f3 [69/78]
==> No binary for ipopt-3.14.5-qcctu73ffiiwykqfgbecgl7jnqfer4f3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-qcctu73ffiiwykqfgbecgl7jnqfer4f3
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 13.72s.  Build: 1m 46.29s.  Install: 0.95s.  Post-install: 0.05s.  Total: 2m 1.48s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-qcctu73ffiiwykqfgbecgl7jnqfer4f3
==> Installing py-cython-0.29.36-ene56xrwr4jysqt5jyztkdfbrl5oowew [70/78]
==> No binary for py-cython-0.29.36-ene56xrwr4jysqt5jyztkdfbrl5oowew found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/41c0cfd2d754e383c9eeb95effc9aa4ab847d0c9747077ddd7c0dcb68c3bc01f.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/py-cython/5712.patch
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-0.29.36-ene56xrwr4jysqt5jyztkdfbrl5oowew
  Stage: 0.40s.  Install: 46.94s.  Post-install: 0.10s.  Total: 47.53s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-0.29.36-ene56xrwr4jysqt5jyztkdfbrl5oowew
==> Installing netcdf-c-4.9.2-sj4dmtwfclnm5p7xabjg2vkys4tgfi6x [71/78]
==> No binary for netcdf-c-4.9.2-sj4dmtwfclnm5p7xabjg2vkys4tgfi6x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-sj4dmtwfclnm5p7xabjg2vkys4tgfi6x
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 28.70s.  Build: 15.13s.  Install: 1.95s.  Post-install: 0.06s.  Total: 47.15s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-sj4dmtwfclnm5p7xabjg2vkys4tgfi6x
==> Installing matio-1.5.17-kztihdfapuiwfe7y342r6x6no5r5hqej [72/78]
==> No binary for matio-1.5.17-kztihdfapuiwfe7y342r6x6no5r5hqej found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-kztihdfapuiwfe7y342r6x6no5r5hqej
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 9.54s.  Build: 15.56s.  Install: 0.35s.  Post-install: 0.09s.  Total: 26.28s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-kztihdfapuiwfe7y342r6x6no5r5hqej
==> Installing cgns-4.4.0-v7tlha455j6swagb4owkxrnqxp5dnfes [73/78]
==> No binary for cgns-4.4.0-v7tlha455j6swagb4owkxrnqxp5dnfes found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-v7tlha455j6swagb4owkxrnqxp5dnfes
  Stage: 0.39s.  Cmake: 2.44s.  Build: 26.51s.  Install: 0.28s.  Post-install: 0.05s.  Total: 29.88s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-v7tlha455j6swagb4owkxrnqxp5dnfes
==> Installing py-numpy-1.25.2-vehxpjnw73eherrmbjj7rrof2oph7uvg [74/78]
==> No binary for py-numpy-1.25.2-vehxpjnw73eherrmbjj7rrof2oph7uvg found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.25.2.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.25.2-vehxpjnw73eherrmbjj7rrof2oph7uvg
  Stage: 1.17s.  Install: 2m 51.68s.  Post-install: 0.25s.  Total: 2m 53.19s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.25.2-vehxpjnw73eherrmbjj7rrof2oph7uvg
==> Installing trilinos-14.0.0-xhgryu7gdzhd6jn4jdm4r23hu7ogul42 [75/78]
==> No binary for trilinos-14.0.0-xhgryu7gdzhd6jn4jdm4r23hu7ogul42 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-xhgryu7gdzhd6jn4jdm4r23hu7ogul42
  Stage: 6.40s.  Cmake: 20.11s.  Build: 10m 45.04s.  Install: 3.54s.  Post-install: 1.00s.  Total: 11m 16.67s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-xhgryu7gdzhd6jn4jdm4r23hu7ogul42
==> Installing nlopt-2.7.0-uccthnubgxlf4ir2m7c4s62q6xvgtry2 [76/78]
==> No binary for nlopt-2.7.0-uccthnubgxlf4ir2m7c4s62q6xvgtry2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-uccthnubgxlf4ir2m7c4s62q6xvgtry2
  Stage: 0.49s.  Cmake: 5.54s.  Build: 7.74s.  Install: 0.18s.  Post-install: 0.09s.  Total: 14.17s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-uccthnubgxlf4ir2m7c4s62q6xvgtry2
==> Installing platoengine-develop-ixh5f27mr6pbupelxbu6pilm6mtbk63r [77/78]
==> No binary for platoengine-develop-ixh5f27mr6pbupelxbu6pilm6mtbk63r found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-ixh5f27mr6pbupelxbu6pilm6mtbk63r
  Stage: 0.00s.  Cmake: 4.81s.  Build: 1m 24.55s.  Install: 0.58s.  Post-install: 0.20s.  Total: 1m 30.31s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-ixh5f27mr6pbupelxbu6pilm6mtbk63r
==> Installing platoanalyze-develop-gque4xfbjfugs4kve36d4kpxryp6hwjz [78/78]
==> No binary for platoanalyze-develop-gque4xfbjfugs4kve36d4kpxryp6hwjz found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-gque4xfbjfugs4kve36d4kpxryp6hwjz
  Stage: 0.00s.  Cmake: 3.50s.  Build: 6m 57.22s.  Install: 0.78s.  Post-install: 0.24s.  Total: 7m 1.93s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-gque4xfbjfugs4kve36d4kpxryp6hwjz
==> Updating view at /projects/MFNT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/MFNT_Morph/engine/spack-build-ixh5f27
Test project /projects/MFNT_Morph/engine/spack-build-ixh5f27
      Start  1: PlatoTools_UnitTester
 1/26 Test  #1: PlatoTools_UnitTester .................................   Passed    0.20 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/26 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.87 sec
      Start  3: Plato_Operations_UnitTester
 3/26 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.24 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/26 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/26 Test  #5: PlatoMainUnitTester ...................................   Passed   56.14 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/26 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed   10.75 sec
      Start  7: Analyze_MassProp3D_MMA
 7/26 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  766.06 sec
      Start  8: Analyze_CompMin2D_OC
 8/26 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    5.66 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/26 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed  177.90 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/26 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    9.30 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/26 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed  141.60 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/26 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  243.98 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/26 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    9.86 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/26 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  647.12 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/26 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  1161.79 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/26 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  1161.33 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/26 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.54 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/26 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.58 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/26 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.58 sec
      Start 20: Analyze_Uncertain_Load_OC
20/26 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    0.57 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/26 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   48.20 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/26 Test #22: Analyze_Tmech_Opt_MMA .................................***Failed  2126.95 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/26 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  2125.30 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/26 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    6.93 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/26 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed  150.80 sec
      Start 26: Analyze_ParallelESP_MMA
26/26 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.29 sec

65% tests passed, 9 tests failed out of 26

Label Time Summary:
large     = 2970.16 sec*proc (4 tests)
medium    = 3249.33 sec*proc (8 tests)
small     =  27.43 sec*proc (7 tests)

Total Test time (real) = 8856.59 sec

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
Output from these tests are in: /projects/MFNT_Morph/engine/spack-build-ixh5f27/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Internal ctest changing into directory: /projects/MFNT_Morph/analyze/spack-build-gque4xf
Test project /projects/MFNT_Morph/analyze/spack-build-gque4xf
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.29 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................   Passed    0.27 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................   Passed    0.27 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................   Passed    0.29 sec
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
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.23 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................   Passed    0.28 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................   Passed    0.28 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................   Passed    0.31 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................   Passed    0.27 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................   Passed    0.31 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................   Passed    0.27 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................   Passed    0.25 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................   Passed    0.25 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................   Passed    0.30 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............   Passed    0.27 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................   Passed    0.26 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.30 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........   Passed    0.27 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...   Passed    0.27 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................   Passed    0.33 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.23 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   11.07 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

94% tests passed, 2 tests failed out of 31

Total Test time (real) =  20.64 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	 30 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/MFNT_Morph/analyze/spack-build-gque4xf/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
