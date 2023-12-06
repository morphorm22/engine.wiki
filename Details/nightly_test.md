Building Plato Nightly Test Suite!
Cloning into 'spack'...
Cloning into 'engine'...
Updating files:  90% (1195/1319)Updating files:  91% (1201/1319)Updating files:  92% (1214/1319)Updating files:  93% (1227/1319)Updating files:  94% (1240/1319)Updating files:  95% (1254/1319)Updating files:  96% (1267/1319)Updating files:  97% (1280/1319)Updating files:  98% (1293/1319)Updating files:  99% (1306/1319)Updating files: 100% (1319/1319)Updating files: 100% (1319/1319), done.
Cloning into 'analyze'...
Cloning into 'moris'...
Switched to a new branch 'working'
Branch 'working' set up to track remote branch 'working' from 'origin'.
Switched to a new branch 'working'
Branch 'working' set up to track remote branch 'working' from 'origin'.
==> Created environment in /projects/NT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/NT_Morph
==> gcc@9.5.0 has been removed
==> gcc@12.3.0 has been removed
==> clang@14.0.0 has been removed
==> Added repo with namespace 'plato'.
==> Configuring spec platoengine@=develop for development at path engine
==> Configuring spec platoanalyze@=develop for development at path analyze
==> Configuring spec moris@=main for development at path moris
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^moris+examples+tests ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /projects/NT_Morph
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^moris+examples+tests ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
 -   qwnnv35  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   6bbl3aj      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   zvucj22      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   d3ffha5          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   2q4ldyx              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ovybaif          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ntetlzg          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gkbkzvl      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ev77m7t      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   alep2uz      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   f2bhcvo      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   q6alekf          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   zabzc5g          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   j3nweyy          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   exmbufw              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   eydkydu          ^moris@main%gcc@11.4.0+default+examples~gcmma~ipo~lapack~lbfgs~mkl~mumps+openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   tltajr2              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   t5lulhx              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mdrkjn6              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   dcx46qe              ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   wvfdfb5              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ckxx5g4          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   tbdn3hd              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vf3nrf3                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x6fod3w          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zt4nigg          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   ibosxtc              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   angyb47                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   c2zgvar                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ftrzsix                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4ee2q6m              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   izfyat2                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   y5tkebw                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cskwdeg                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   mrn3ci7                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rkvzxom              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   vr4eugi                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   xnnubdr              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dzgr3sh                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   c6docfm          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   v7xsgnk              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   26f4n3s                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   m355xsp              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   sjsv6fp                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   dby275s              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   35diovv              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   kzixcwz                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   l3gyftl                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   2jv3ioy              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3hpn5h2      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   g2u76wx          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tfaf7zc              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xlcqgov          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6nc4rmw              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vku65h3                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pv5d4uh          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3bzafcq          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   43urn4r              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   3rwmu55              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qomvdr7              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   b7xp56n                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   rror2o3          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
 -   ulwt4cg          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   tsrdtcy          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zyuulhw          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d45kc52          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   x445t6p          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xzqtcht          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jzsfpfo          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   gahn7zq      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   4mcljux          ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-cascadelake
 -   lxv34te          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   2oomubu          ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mdqyp2n          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   f7ewj24              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2nxa5kc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iru5brb          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u6jdfu5          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   v3ks5w2          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   mwkzbtx              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   srtgw3f                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   mtbmf3k                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   atc5zd6              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   nt5qsuq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   7n5f7n6          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rs2rpcl              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   emkfssk                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wzi25wa          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   rkgp7cx          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zbr62g2              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   e37zc6v              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   h75ajr6                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   22iz4yb                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mbtpyul          ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   badqdrb          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al [1/75]
==> No binary for gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
  Stage: 0.40s.  Install: 17.83s.  Post-install: 0.04s.  Total: 18.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/75]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.23s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 [3/75]
==> No binary for boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
  Stage: 17.62s.  Install: 1m 14.78s.  Post-install: 1.77s.  Total: 1m 34.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
==> Installing findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5 [4/75]
==> No binary for findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 1m 0.57s.  Build: 3.39s.  Install: 1.61s.  Post-install: 0.07s.  Total: 1m 6.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5
==> Installing util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy [5/75]
==> No binary for util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 1.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy
==> Installing zlib-ng-2.1.5-ntetlzgjrkrtfzzgtp45pwgbjufrjtrg [6/75]
==> No binary for zlib-ng-2.1.5-ntetlzgjrkrtfzzgtp45pwgbjufrjtrg found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-ntetlzgjrkrtfzzgtp45pwgbjufrjtrg
  Stage: 1.97s.  Autoreconf: 0.00s.  Configure: 4.75s.  Build: 0.98s.  Install: 0.13s.  Post-install: 0.04s.  Total: 7.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-ntetlzgjrkrtfzzgtp45pwgbjufrjtrg
==> Installing lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx [7/75]
==> No binary for lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
  Stage: 0.26s.  Edit: 0.00s.  Build: 1.51s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
==> Installing zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs [8/75]
==> No binary for zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
  Stage: 0.34s.  Edit: 0.70s.  Build: 0.53s.  Install: 0.17s.  Post-install: 0.04s.  Total: 1.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
==> Installing berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws [9/75]
==> No binary for berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 22.24s.  Build: 5.63s.  Install: 0.84s.  Post-install: 0.05s.  Total: 30.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws
==> Installing libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm [10/75]
==> No binary for libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 6.78s.  Build: 0.75s.  Install: 0.34s.  Post-install: 0.04s.  Total: 8.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
==> Installing libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5 [11/75]
==> No binary for libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 9.15s.  Build: 1.25s.  Install: 0.49s.  Post-install: 0.04s.  Total: 12.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
==> Installing autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7 [12/75]
==> No binary for autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 1.57s.  Build: 0.04s.  Install: 0.22s.  Post-install: 0.09s.  Total: 2.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7
==> Installing pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23 [13/75]
==> No binary for pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 5.17s.  Build: 1.32s.  Install: 0.39s.  Post-install: 0.06s.  Total: 7.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
==> Installing libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh [14/75]
==> No binary for libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 22.17s.  Build: 7.82s.  Install: 1.33s.  Post-install: 0.06s.  Total: 32.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
==> Installing zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg [15/75]
==> No binary for zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
  Stage: 0.46s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.19s.  Post-install: 0.04s.  Total: 13.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
==> Installing xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk [16/75]
==> No binary for xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 12.73s.  Build: 3.75s.  Install: 2.39s.  Post-install: 0.07s.  Total: 19.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
==> Installing libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc [17/75]
==> No binary for libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 7.51s.  Build: 0.87s.  Install: 0.24s.  Post-install: 0.04s.  Total: 9.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
==> Installing pigz-2.7-b7xp56njv7dzizlby35yirqemsmqhsyu [18/75]
==> No binary for pigz-2.7-b7xp56njv7dzizlby35yirqemsmqhsyu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-b7xp56njv7dzizlby35yirqemsmqhsyu
  Stage: 0.33s.  Edit: 0.00s.  Build: 1.23s.  Install: 0.00s.  Post-install: 0.05s.  Total: 1.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-b7xp56njv7dzizlby35yirqemsmqhsyu
==> Installing libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5 [19/75]
==> No binary for libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 10.28s.  Build: 1.26s.  Install: 0.53s.  Post-install: 0.06s.  Total: 12.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
==> Installing nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt [20/75]
==> No binary for nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 15.49s.  Build: 3.02s.  Install: 0.56s.  Post-install: 0.04s.  Total: 19.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
==> Installing util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4 [21/75]
==> No binary for util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
  Stage: 1.31s.  Autoreconf: 0.00s.  Configure: 27.57s.  Build: 0.87s.  Install: 0.71s.  Post-install: 0.09s.  Total: 30.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
==> Installing ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64 [22/75]
==> No binary for ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 39.23s.  Build: 14.36s.  Install: 6.69s.  Post-install: 0.35s.  Total: 1m 1.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
==> Installing diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j [23/75]
==> No binary for diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 40.88s.  Build: 1.80s.  Install: 0.94s.  Post-install: 0.05s.  Total: 44.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j
==> Installing libxml2-2.10.3-3rwmu55mk5iku3mtjuevkuyh6laf54si [24/75]
==> No binary for libxml2-2.10.3-3rwmu55mk5iku3mtjuevkuyh6laf54si found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-3rwmu55mk5iku3mtjuevkuyh6laf54si/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-3rwmu55mk5iku3mtjuevkuyh6laf54si/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-3rwmu55mk5iku3mtjuevkuyh6laf54si
  Stage: 1.44s.  Autoreconf: 0.00s.  Configure: 9.39s.  Build: 5.16s.  Install: 0.52s.  Post-install: 0.08s.  Total: 16.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3rwmu55mk5iku3mtjuevkuyh6laf54si
==> Installing expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi [25/75]
==> No binary for expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 9.04s.  Build: 4.90s.  Install: 0.53s.  Post-install: 0.04s.  Total: 15.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
==> Installing readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde [26/75]
==> No binary for readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
  Stage: 0.74s.  Autoreconf: 0.00s.  Configure: 9.91s.  Build: 1.15s.  Install: 0.20s.  Post-install: 0.05s.  Total: 12.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
==> Installing libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus [27/75]
==> No binary for libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 10.97s.  Build: 1.99s.  Install: 0.38s.  Post-install: 0.06s.  Total: 13.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
==> Installing bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq [28/75]
==> No binary for bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
  Stage: 0.31s.  Install: 1.88s.  Post-install: 0.04s.  Total: 2.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
==> Installing m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu [29/75]
==> No binary for m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 52.22s.  Build: 3.49s.  Install: 0.97s.  Post-install: 0.04s.  Total: 57.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu
==> Installing gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o [30/75]
==> No binary for gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 8.64s.  Build: 2.19s.  Install: 1.07s.  Post-install: 0.04s.  Total: 12.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
==> Installing sqlite-3.43.2-x445t6pp3zdroymzqn7bhx6czgp5ayey [31/75]
==> No binary for sqlite-3.43.2-x445t6pp3zdroymzqn7bhx6czgp5ayey found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-x445t6pp3zdroymzqn7bhx6czgp5ayey
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 6.37s.  Build: 1m 0.24s.  Install: 0.34s.  Post-install: 0.06s.  Total: 1m 7.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-x445t6pp3zdroymzqn7bhx6czgp5ayey
==> Installing tar-1.34-qomvdr7fl3ms6kfpoblcnj475noggjoc [32/75]
==> No binary for tar-1.34-qomvdr7fl3ms6kfpoblcnj475noggjoc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-qomvdr7fl3ms6kfpoblcnj475noggjoc
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 48.75s.  Build: 3.86s.  Install: 0.96s.  Post-install: 0.05s.  Total: 54.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-qomvdr7fl3ms6kfpoblcnj475noggjoc
==> Installing libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn [33/75]
==> No binary for libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 11.90s.  Build: 1.57s.  Install: 0.84s.  Post-install: 0.04s.  Total: 14.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn
==> Installing perl-5.38.0-rkvzxomugsub3nda4ceqcqwdv57vwuhf [34/75]
==> No binary for perl-5.38.0-rkvzxomugsub3nda4ceqcqwdv57vwuhf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-rkvzxomugsub3nda4ceqcqwdv57vwuhf/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-rkvzxomugsub3nda4ceqcqwdv57vwuhf/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-rkvzxomugsub3nda4ceqcqwdv57vwuhf
  Stage: 1.25s.  Configure: 1m 12.89s.  Build: 25.15s.  Install: 15.27s.  Post-install: 0.37s.  Total: 1m 55.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-rkvzxomugsub3nda4ceqcqwdv57vwuhf
==> Installing gettext-0.22.4-3bzafcqm5kswfkh6myolcn2gkhbj5qq4 [35/75]
==> No binary for gettext-0.22.4-3bzafcqm5kswfkh6myolcn2gkhbj5qq4 found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-3bzafcqm5kswfkh6myolcn2gkhbj5qq4
  Stage: 3.14s.  Autoreconf: 0.00s.  Configure: 2m 47.45s.  Build: 1m 57.33s.  Install: 27.95s.  Post-install: 0.29s.  Total: 5m 16.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-3bzafcqm5kswfkh6myolcn2gkhbj5qq4
==> Installing libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6 [36/75]
==> No binary for libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 8.09s.  Build: 1.18s.  Install: 0.35s.  Post-install: 0.05s.  Total: 10.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
==> Installing openblas-0.3.25-dcx46qejq5rll6jolbcebfgblvv476s3 [37/75]
==> No binary for openblas-0.3.25-dcx46qejq5rll6jolbcebfgblvv476s3 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.25/OpenBLAS-0.3.25.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.25-dcx46qejq5rll6jolbcebfgblvv476s3
  Stage: 2.29s.  Edit: 0.00s.  Build: 1m 15.37s.  Install: 2.86s.  Post-install: 0.08s.  Total: 1m 20.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-dcx46qejq5rll6jolbcebfgblvv476s3
==> Installing libxcrypt-4.4.35-ulwt4cgvelshqtr5e3sgkeoh5zmqwr4d [38/75]
==> No binary for libxcrypt-4.4.35-ulwt4cgvelshqtr5e3sgkeoh5zmqwr4d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ulwt4cgvelshqtr5e3sgkeoh5zmqwr4d
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 9.63s.  Build: 1.80s.  Install: 0.34s.  Post-install: 0.04s.  Total: 12.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ulwt4cgvelshqtr5e3sgkeoh5zmqwr4d
==> Installing openssl-3.1.3-tsrdtcyegjdaqnwemxk7xylptuiztcpz [39/75]
==> No binary for openssl-3.1.3-tsrdtcyegjdaqnwemxk7xylptuiztcpz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-tsrdtcyegjdaqnwemxk7xylptuiztcpz
  Stage: 0.80s.  Install: 29.21s.  Post-install: 0.08s.  Total: 30.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-tsrdtcyegjdaqnwemxk7xylptuiztcpz
==> Installing autoconf-2.69-angyb47qoxu5tzirwouf6uljhf2zbbpj [40/75]
==> No binary for autoconf-2.69-angyb47qoxu5tzirwouf6uljhf2zbbpj found: installing from source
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
==> autoconf: Successfully installed autoconf-2.69-angyb47qoxu5tzirwouf6uljhf2zbbpj
  Stage: 1.45s.  Autoreconf: 0.00s.  Configure: 2.28s.  Build: 1.28s.  Install: 0.56s.  Post-install: 0.05s.  Total: 5.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-angyb47qoxu5tzirwouf6uljhf2zbbpj
==> Installing texinfo-7.0.3-22iz4ybtsavvmuv6rw4wzo4bftejzf5n [41/75]
==> No binary for texinfo-7.0.3-22iz4ybtsavvmuv6rw4wzo4bftejzf5n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-22iz4ybtsavvmuv6rw4wzo4bftejzf5n
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 36.23s.  Build: 3.81s.  Install: 1.66s.  Post-install: 0.10s.  Total: 42.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-22iz4ybtsavvmuv6rw4wzo4bftejzf5n
==> Installing bison-3.8.2-y5tkebwg3te5ocaymxrr246sxtophprp [42/75]
==> No binary for bison-3.8.2-y5tkebwg3te5ocaymxrr246sxtophprp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-y5tkebwg3te5ocaymxrr246sxtophprp
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 43.08s.  Build: 1.96s.  Install: 1.59s.  Post-install: 0.07s.  Total: 47.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-y5tkebwg3te5ocaymxrr246sxtophprp
==> Installing hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk [43/75]
==> No binary for hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 23.14s.  Build: 5.97s.  Install: 1.43s.  Post-install: 0.10s.  Total: 31.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk
==> Installing python-3.11.6-3hpn5h2txaev4kg34gb7nutif3dfzjea [44/75]
==> No binary for python-3.11.6-3hpn5h2txaev4kg34gb7nutif3dfzjea found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-3hpn5h2txaev4kg34gb7nutif3dfzjea
  Stage: 2.24s.  Configure: 1m 1.58s.  Build: 19.15s.  Install: 10.53s.  Post-install: 1.10s.  Total: 1m 34.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-3hpn5h2txaev4kg34gb7nutif3dfzjea
==> Installing curl-8.4.0-d3ffha523fm7xialyhm6flmc6hnrbe7v [45/75]
==> No binary for curl-8.4.0-d3ffha523fm7xialyhm6flmc6hnrbe7v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-d3ffha523fm7xialyhm6flmc6hnrbe7v
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 35.67s.  Build: 6.94s.  Install: 1.03s.  Post-install: 0.09s.  Total: 44.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-d3ffha523fm7xialyhm6flmc6hnrbe7v
==> Installing automake-1.16.5-c2zgvarcp56srhdpgjigqcyllzcqr2q4 [46/75]
==> No binary for automake-1.16.5-c2zgvarcp56srhdpgjigqcyllzcqr2q4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-c2zgvarcp56srhdpgjigqcyllzcqr2q4
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 3.46s.  Build: 0.45s.  Install: 0.29s.  Post-install: 0.05s.  Total: 4.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-c2zgvarcp56srhdpgjigqcyllzcqr2q4
==> Installing krb5-1.20.1-izfyat236usigdnvk5f2gsclit3xip2e [47/75]
==> No binary for krb5-1.20.1-izfyat236usigdnvk5f2gsclit3xip2e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-izfyat236usigdnvk5f2gsclit3xip2e
  Stage: 0.99s.  Autoreconf: 0.00s.  Configure: 28.39s.  Build: 17.38s.  Install: 2.28s.  Post-install: 0.11s.  Total: 49.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-izfyat236usigdnvk5f2gsclit3xip2e
==> Installing amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil [48/75]
==> No binary for amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/a0/a05c6c7d359232580d1d599696053ad0beeedf50f3b88d5d22ee7d34375ab577.tar.gz
==> No patches needed for amdblis
==> amdblis: Executing phase: 'edit'
==> amdblis: Executing phase: 'build'
==> amdblis: Executing phase: 'install'
==> amdblis: Successfully installed amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil
  Stage: 0.72s.  Edit: 5.25s.  Build: 15.12s.  Install: 0.21s.  Post-install: 0.05s.  Total: 21.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil
==> Installing cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a [49/75]
==> No binary for cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a
  Stage: 1.98s.  Bootstrap: 1m 10.97s.  Build: 1m 9.93s.  Install: 1.73s.  Post-install: 0.41s.  Total: 2m 25.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a
==> Installing libevent-2.1.12-dzgr3shpkafdcbkxe2ek5nghq2tkyicb [50/75]
==> No binary for libevent-2.1.12-dzgr3shpkafdcbkxe2ek5nghq2tkyicb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-dzgr3shpkafdcbkxe2ek5nghq2tkyicb
  Stage: 0.34s.  Autoreconf: 5.38s.  Configure: 19.37s.  Build: 3.49s.  Install: 0.71s.  Post-install: 0.05s.  Total: 29.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-dzgr3shpkafdcbkxe2ek5nghq2tkyicb
==> Installing gmp-6.2.1-zbr62g2fj743gcva5eaytxotovdsnzmz [51/75]
==> No binary for gmp-6.2.1-zbr62g2fj743gcva5eaytxotovdsnzmz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-zbr62g2fj743gcva5eaytxotovdsnzmz
  Stage: 0.75s.  Autoreconf: 6.20s.  Configure: 28.60s.  Build: 10.87s.  Install: 1.08s.  Post-install: 0.04s.  Total: 47.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-zbr62g2fj743gcva5eaytxotovdsnzmz
==> Installing numactl-2.0.14-ibosxtcgdpkir7iarqlw5ra7tugj4gv4 [52/75]
==> No binary for numactl-2.0.14-ibosxtcgdpkir7iarqlw5ra7tugj4gv4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-ibosxtcgdpkir7iarqlw5ra7tugj4gv4
  Stage: 0.23s.  Autoreconf: 4.68s.  Configure: 5.17s.  Build: 1.51s.  Install: 0.53s.  Post-install: 0.04s.  Total: 12.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-ibosxtcgdpkir7iarqlw5ra7tugj4gv4
==> Installing openssh-9.5p1-4ee2q6mu53v2shxm6t5q5gpv5tvohtyj [53/75]
==> No binary for openssh-9.5p1-4ee2q6mu53v2shxm6t5q5gpv5tvohtyj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-4ee2q6mu53v2shxm6t5q5gpv5tvohtyj
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 52.12s.  Build: 3.07s.  Install: 0.48s.  Post-install: 0.09s.  Total: 56.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-4ee2q6mu53v2shxm6t5q5gpv5tvohtyj
==> Installing snappy-1.1.10-mtbmf3koxy7mogww2khxacctgdkm4hk4 [54/75]
==> No binary for snappy-1.1.10-mtbmf3koxy7mogww2khxacctgdkm4hk4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-mtbmf3koxy7mogww2khxacctgdkm4hk4
  Stage: 0.34s.  Cmake: 3.94s.  Build: 1.22s.  Install: 0.09s.  Post-install: 0.09s.  Total: 5.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-mtbmf3koxy7mogww2khxacctgdkm4hk4
==> Installing eigen-3.4.0-mdrkjn65uqvkbzdkfezg6fvqty2kr4dc [55/75]
==> No binary for eigen-3.4.0-mdrkjn65uqvkbzdkfezg6fvqty2kr4dc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-mdrkjn65uqvkbzdkfezg6fvqty2kr4dc
  Stage: 0.82s.  Cmake: 9.52s.  Build: 0.20s.  Install: 0.38s.  Post-install: 0.10s.  Total: 11.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-mdrkjn65uqvkbzdkfezg6fvqty2kr4dc
==> Installing netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2 [56/75]
==> No binary for netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2
  Stage: 0.63s.  Cmake: 5.41s.  Build: 32.36s.  Install: 1.03s.  Post-install: 0.06s.  Total: 39.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2
==> Installing superlu-5.3.0-wvfdfb52oj3dunqkkqgiiav4tyypqdv2 [57/75]
==> No binary for superlu-5.3.0-wvfdfb52oj3dunqkkqgiiav4tyypqdv2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-wvfdfb52oj3dunqkkqgiiav4tyypqdv2
  Stage: 0.40s.  Cmake: 1.26s.  Build: 1.49s.  Install: 0.19s.  Post-install: 0.09s.  Total: 3.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-wvfdfb52oj3dunqkkqgiiav4tyypqdv2
==> Installing metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo [58/75]
==> No binary for metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo
  Stage: 0.80s.  Cmake: 1.06s.  Build: 1.60s.  Install: 0.20s.  Post-install: 0.09s.  Total: 3.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo
==> Installing libaec-1.0.6-atc5zd6h7ymydf3meuxuo7jx4kkzex3g [59/75]
==> No binary for libaec-1.0.6-atc5zd6h7ymydf3meuxuo7jx4kkzex3g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-atc5zd6h7ymydf3meuxuo7jx4kkzex3g
  Stage: 0.47s.  Cmake: 0.79s.  Build: 0.87s.  Install: 0.14s.  Post-install: 0.09s.  Total: 2.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-atc5zd6h7ymydf3meuxuo7jx4kkzex3g
==> Installing pmix-4.2.2-xnnubdrhkfrf7p6mlgoa6kyfwt6phj4l [60/75]
==> No binary for pmix-4.2.2-xnnubdrhkfrf7p6mlgoa6kyfwt6phj4l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-xnnubdrhkfrf7p6mlgoa6kyfwt6phj4l
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 40.53s.  Build: 1m 3.50s.  Install: 5.24s.  Post-install: 0.07s.  Total: 1m 50.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-xnnubdrhkfrf7p6mlgoa6kyfwt6phj4l
==> Installing mpfr-4.2.0-e37zc6v3s25hi67dyiqkkkgheplhi7xr [61/75]
==> No binary for mpfr-4.2.0-e37zc6v3s25hi67dyiqkkkgheplhi7xr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-e37zc6v3s25hi67dyiqkkkgheplhi7xr
  Stage: 0.83s.  Autoreconf: 9.70s.  Configure: 15.05s.  Build: 5.58s.  Install: 0.56s.  Post-install: 0.10s.  Total: 31.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-e37zc6v3s25hi67dyiqkkkgheplhi7xr
==> Installing c-blosc-1.21.5-mwkzbtx4fq7iw2ubjzgcmhzoaudp5uth [62/75]
==> No binary for c-blosc-1.21.5-mwkzbtx4fq7iw2ubjzgcmhzoaudp5uth found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-mwkzbtx4fq7iw2ubjzgcmhzoaudp5uth
  Stage: 0.33s.  Cmake: 0.57s.  Build: 0.75s.  Install: 0.12s.  Post-install: 0.08s.  Total: 1.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-mwkzbtx4fq7iw2ubjzgcmhzoaudp5uth
==> Installing openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6 [63/75]
==> No binary for openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6
  Stage: 2.68s.  Autoreconf: 0.00s.  Configure: 3m 36.01s.  Build: 3m 20.96s.  Install: 25.86s.  Post-install: 0.13s.  Total: 7m 25.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6
==> Installing suite-sparse-5.13.0-rkgp7cxyt434eqhco3n56qryudoo5vpx [64/75]
==> No binary for suite-sparse-5.13.0-rkgp7cxyt434eqhco3n56qryudoo5vpx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-rkgp7cxyt434eqhco3n56qryudoo5vpx
  Stage: 2.25s.  Install: 18.49s.  Post-install: 0.06s.  Total: 20.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-rkgp7cxyt434eqhco3n56qryudoo5vpx
==> Installing hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba [65/75]
==> No binary for hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba
  Stage: 1.17s.  Cmake: 21.29s.  Build: 22.64s.  Install: 0.70s.  Post-install: 0.17s.  Total: 46.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba
==> Installing parmetis-4.0.3-wzi25wau566oemgmon3smjqr7733sr2l [66/75]
==> No binary for parmetis-4.0.3-wzi25wau566oemgmon3smjqr7733sr2l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-wzi25wau566oemgmon3smjqr7733sr2l
  Stage: 0.57s.  Cmake: 0.88s.  Build: 1.56s.  Install: 0.17s.  Post-install: 0.05s.  Total: 3.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-wzi25wau566oemgmon3smjqr7733sr2l
==> Installing parallel-netcdf-1.12.3-7n5f7n6m5wkxmtdkafleuhesl3n24vez [67/75]
==> No binary for parallel-netcdf-1.12.3-7n5f7n6m5wkxmtdkafleuhesl3n24vez found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-7n5f7n6m5wkxmtdkafleuhesl3n24vez
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 31.82s.  Build: 33.81s.  Install: 1.64s.  Post-install: 0.07s.  Total: 1m 7.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-7n5f7n6m5wkxmtdkafleuhesl3n24vez
==> Installing arpack-ng-3.8.0-t5lulhx5lg3o27nx4s2rfj42jp3shfsx [68/75]
==> No binary for arpack-ng-3.8.0-t5lulhx5lg3o27nx4s2rfj42jp3shfsx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-t5lulhx5lg3o27nx4s2rfj42jp3shfsx
  Stage: 0.41s.  Cmake: 5.87s.  Build: 3.80s.  Install: 0.20s.  Post-install: 0.05s.  Total: 10.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-t5lulhx5lg3o27nx4s2rfj42jp3shfsx
==> Installing cgns-4.4.0-lxv34tewpgnkrsjfxi6inav6ui24w6ez [69/75]
==> No binary for cgns-4.4.0-lxv34tewpgnkrsjfxi6inav6ui24w6ez found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-lxv34tewpgnkrsjfxi6inav6ui24w6ez
  Stage: 0.64s.  Cmake: 2.63s.  Build: 26.74s.  Install: 0.31s.  Post-install: 0.05s.  Total: 30.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-lxv34tewpgnkrsjfxi6inav6ui24w6ez
==> Installing matio-1.5.17-iru5brbeiypkx7ybk3qicyqdkvt46flx [70/75]
==> No binary for matio-1.5.17-iru5brbeiypkx7ybk3qicyqdkvt46flx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-iru5brbeiypkx7ybk3qicyqdkvt46flx
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 9.78s.  Build: 15.65s.  Install: 0.37s.  Post-install: 0.05s.  Total: 26.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-iru5brbeiypkx7ybk3qicyqdkvt46flx
==> Installing superlu-dist-8.2.1-mbtpyulbgojuqiqomov2fug4aoxa5upv [71/75]
==> No binary for superlu-dist-8.2.1-mbtpyulbgojuqiqomov2fug4aoxa5upv found: installing from source
==> Fetching https://github.com/xiaoyeli/superlu_dist/archive/v8.2.1.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-mbtpyulbgojuqiqomov2fug4aoxa5upv
  Stage: 1.91s.  Cmake: 7.09s.  Build: 9.38s.  Install: 0.34s.  Post-install: 0.08s.  Total: 18.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-mbtpyulbgojuqiqomov2fug4aoxa5upv
==> Installing netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp [72/75]
==> No binary for netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 29.89s.  Build: 15.27s.  Install: 2.04s.  Post-install: 0.06s.  Total: 48.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp
==> Installing armadillo-9.800.3-tltajr2m7xh7eqoamlmjhpcpsledkbib [73/75]
==> No binary for armadillo-9.800.3-tltajr2m7xh7eqoamlmjhpcpsledkbib found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-tltajr2m7xh7eqoamlmjhpcpsledkbib
  Stage: 0.74s.  Cmake: 0.81s.  Build: 0.63s.  Install: 0.15s.  Post-install: 0.11s.  Total: 2.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-tltajr2m7xh7eqoamlmjhpcpsledkbib
==> Installing trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne [74/75]
==> No binary for trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne
  Stage: 10.95s.  Cmake: 18.87s.  Build: 10m 46.18s.  Install: 3.63s.  Post-install: 1.12s.  Total: 11m 21.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne
==> Installing moris-main-eydkydug6ykjf3d7foqby2owab7ebuvn [75/75]
==> No binary for moris-main-eydkydug6ykjf3d7foqby2owab7ebuvn found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-eydkydug6ykjf3d7foqby2owab7ebuvn
  Stage: 0.00s.  Cmake: 7.09s.  Build: 6m 11.44s.  Install: 5.92s.  Post-install: 2.21s.  Total: 6m 26.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-eydkydug6ykjf3d7foqby2owab7ebuvn
==> Updating view at /projects/NT_Morph/.spack-env/view
Building MORIS version of Plato!
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-ntetlzgjrkrtfzzgtp45pwgbjufrjtrg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ulwt4cgvelshqtr5e3sgkeoh5zmqwr4d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
==> Installing re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o [14/80]
==> No binary for re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
  Stage: 0.63s.  Configure: 8.19s.  Build: 6.86s.  Install: 0.17s.  Post-install: 0.07s.  Total: 15.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-mtbmf3koxy7mogww2khxacctgdkm4hk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-zbr62g2fj743gcva5eaytxotovdsnzmz
==> Installing numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h [19/80]
==> No binary for numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 8.18s.  Build: 0.19s.  Install: 1.11s.  Post-install: 0.04s.  Total: 10.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-atc5zd6h7ymydf3meuxuo7jx4kkzex3g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-dcx46qejq5rll6jolbcebfgblvv476s3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
==> Installing pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx [25/80]
==> No binary for pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 6.92s.  Build: 12.84s.  Install: 0.99s.  Post-install: 0.07s.  Total: 21.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-tsrdtcyegjdaqnwemxk7xylptuiztcpz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-b7xp56njv7dzizlby35yirqemsmqhsyu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-mdrkjn65uqvkbzdkfezg6fvqty2kr4dc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-ibosxtcgdpkir7iarqlw5ra7tugj4gv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-e37zc6v3s25hi67dyiqkkkgheplhi7xr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-x445t6pp3zdroymzqn7bhx6czgp5ayey
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3rwmu55mk5iku3mtjuevkuyh6laf54si
==> Installing swig-4.1.1-tbdn3hddqumwfsgavsjltrrmeimehkt7 [38/80]
==> No binary for swig-4.1.1-tbdn3hddqumwfsgavsjltrrmeimehkt7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-tbdn3hddqumwfsgavsjltrrmeimehkt7
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 12.79s.  Build: 4.17s.  Install: 7.76s.  Post-install: 0.12s.  Total: 25.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-tbdn3hddqumwfsgavsjltrrmeimehkt7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-d3ffha523fm7xialyhm6flmc6hnrbe7v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-dzgr3shpkafdcbkxe2ek5nghq2tkyicb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-mwkzbtx4fq7iw2ubjzgcmhzoaudp5uth
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-qomvdr7fl3ms6kfpoblcnj475noggjoc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-3bzafcqm5kswfkh6myolcn2gkhbj5qq4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-xnnubdrhkfrf7p6mlgoa6kyfwt6phj4l
==> Installing googletest-1.12.1-zabzc5gymjo57z3fhg4vpyjiqtkuombm [48/80]
==> No binary for googletest-1.12.1-zabzc5gymjo57z3fhg4vpyjiqtkuombm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-zabzc5gymjo57z3fhg4vpyjiqtkuombm
  Stage: 0.57s.  Cmake: 1.30s.  Build: 8.75s.  Install: 0.17s.  Post-install: 0.04s.  Total: 10.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-zabzc5gymjo57z3fhg4vpyjiqtkuombm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-3hpn5h2txaev4kg34gb7nutif3dfzjea
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-izfyat236usigdnvk5f2gsclit3xip2e
==> Installing ninja-1.11.1-v7xsgnkrn7dnrm6bcuvhzqjendquu6es [51/80]
==> No binary for ninja-1.11.1-v7xsgnkrn7dnrm6bcuvhzqjendquu6es found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-v7xsgnkrn7dnrm6bcuvhzqjendquu6es
  Stage: 0.53s.  Configure: 19.73s.  Install: 0.02s.  Post-install: 0.05s.  Total: 20.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-v7xsgnkrn7dnrm6bcuvhzqjendquu6es
==> Installing esp-121Lin-gkbkzvlotjj7vyio473kigg5mzlomcjj [52/80]
==> No binary for esp-121Lin-gkbkzvlotjj7vyio473kigg5mzlomcjj found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-gkbkzvlotjj7vyio473kigg5mzlomcjj
  Stage: 12.24s.  Install: 0.44s.  Post-install: 0.84s.  Total: 13.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-gkbkzvlotjj7vyio473kigg5mzlomcjj
==> Installing py-pip-23.1.2-dby275ssi6dy5rcgi27krp5gpfrnc4th [53/80]
==> No binary for py-pip-23.1.2-dby275ssi6dy5rcgi27krp5gpfrnc4th found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-dby275ssi6dy5rcgi27krp5gpfrnc4th
  Stage: 0.31s.  Install: 2.26s.  Post-install: 0.15s.  Total: 2.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-dby275ssi6dy5rcgi27krp5gpfrnc4th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-4ee2q6mu53v2shxm6t5q5gpv5tvohtyj
==> Installing py-wheel-0.41.2-2jv3ioybqjuvrsqxj5g2d5t2553sw3pp [56/80]
==> No binary for py-wheel-0.41.2-2jv3ioybqjuvrsqxj5g2d5t2553sw3pp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-2jv3ioybqjuvrsqxj5g2d5t2553sw3pp
  Stage: 0.50s.  Install: 0.49s.  Post-install: 0.04s.  Total: 1.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-2jv3ioybqjuvrsqxj5g2d5t2553sw3pp
==> Installing py-setuptools-68.0.0-sjsv6fp45dxvjqftndvjik37nhkveozj [57/80]
==> No binary for py-setuptools-68.0.0-sjsv6fp45dxvjqftndvjik37nhkveozj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-sjsv6fp45dxvjqftndvjik37nhkveozj
  Stage: 0.50s.  Install: 0.79s.  Post-install: 0.09s.  Total: 1.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-sjsv6fp45dxvjqftndvjik37nhkveozj
==> Installing Tpmumps-3.0.4-exmbufwigjjf2nqlogidiln3e6znq5i7 [58/80]
==> No binary for Tpmumps-3.0.4-exmbufwigjjf2nqlogidiln3e6znq5i7 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-exmbufwigjjf2nqlogidiln3e6znq5i7
  Stage: 1.15s.  Autoreconf: 1.35s.  Configure: 7.10s.  Build: 13.75s.  Install: 0.26s.  Post-install: 0.05s.  Total: 23.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-exmbufwigjjf2nqlogidiln3e6znq5i7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-rkgp7cxyt434eqhco3n56qryudoo5vpx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-wvfdfb52oj3dunqkkqgiiav4tyypqdv2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6
==> Installing py-flit-core-3.9.0-l3gyftlm5y6fy5birqix7onyrr3y2qh5 [62/80]
==> No binary for py-flit-core-3.9.0-l3gyftlm5y6fy5birqix7onyrr3y2qh5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-l3gyftlm5y6fy5birqix7onyrr3y2qh5
  Stage: 0.44s.  Install: 0.69s.  Post-install: 0.09s.  Total: 1.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-l3gyftlm5y6fy5birqix7onyrr3y2qh5
==> Installing py-cython-3.0.4-m355xspzgauraycceohja44v3gc2lst7 [63/80]
==> No binary for py-cython-3.0.4-m355xspzgauraycceohja44v3gc2lst7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-m355xspzgauraycceohja44v3gc2lst7
  Stage: 0.77s.  Install: 2m 34.28s.  Post-install: 0.13s.  Total: 2m 35.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-m355xspzgauraycceohja44v3gc2lst7
==> Installing ipopt-3.14.5-j3nweyylx62ekm3jw3nyg4d3o4qysn22 [64/80]
==> No binary for ipopt-3.14.5-j3nweyylx62ekm3jw3nyg4d3o4qysn22 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-j3nweyylx62ekm3jw3nyg4d3o4qysn22
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 14.25s.  Build: 1m 46.69s.  Install: 1.04s.  Post-install: 0.05s.  Total: 2m 2.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-j3nweyylx62ekm3jw3nyg4d3o4qysn22
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-wzi25wau566oemgmon3smjqr7733sr2l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-t5lulhx5lg3o27nx4s2rfj42jp3shfsx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-7n5f7n6m5wkxmtdkafleuhesl3n24vez
==> Installing py-packaging-23.1-kzixcwzje62hnh7hv7g63hskowimec4w [69/80]
==> No binary for py-packaging-23.1-kzixcwzje62hnh7hv7g63hskowimec4w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-kzixcwzje62hnh7hv7g63hskowimec4w
  Stage: 0.24s.  Install: 0.61s.  Post-install: 0.08s.  Total: 1.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-kzixcwzje62hnh7hv7g63hskowimec4w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-mbtpyulbgojuqiqomov2fug4aoxa5upv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-tltajr2m7xh7eqoamlmjhpcpsledkbib
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-iru5brbeiypkx7ybk3qicyqdkvt46flx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-lxv34tewpgnkrsjfxi6inav6ui24w6ez
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp
==> Installing py-pyproject-metadata-0.7.1-35diovvkqphd3v2n6ovlvbvrxqzayghi [75/80]
==> No binary for py-pyproject-metadata-0.7.1-35diovvkqphd3v2n6ovlvbvrxqzayghi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-35diovvkqphd3v2n6ovlvbvrxqzayghi
  Stage: 0.17s.  Install: 0.78s.  Post-install: 0.04s.  Total: 1.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-35diovvkqphd3v2n6ovlvbvrxqzayghi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne
==> Installing py-numpy-1.26.2-c6docfmzgyoycwh5x2andm4f5ygt2hic [77/80]
==> No binary for py-numpy-1.26.2-c6docfmzgyoycwh5x2andm4f5ygt2hic found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.2-c6docfmzgyoycwh5x2andm4f5ygt2hic
  Stage: 1.30s.  Install: 51.68s.  Post-install: 0.22s.  Total: 53.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-c6docfmzgyoycwh5x2andm4f5ygt2hic
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-eydkydug6ykjf3d7foqby2owab7ebuvn
==> Installing nlopt-2.7.0-ckxx5g46dytuvuqwbhdjmdln5e22tvsk [79/80]
==> No binary for nlopt-2.7.0-ckxx5g46dytuvuqwbhdjmdln5e22tvsk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-ckxx5g46dytuvuqwbhdjmdln5e22tvsk
  Stage: 0.31s.  Cmake: 5.70s.  Build: 7.75s.  Install: 0.19s.  Post-install: 0.05s.  Total: 14.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-ckxx5g46dytuvuqwbhdjmdln5e22tvsk
==> Installing platoengine-develop-f2bhcvom7betox2pxoq6we545aookk5q [80/80]
==> No binary for platoengine-develop-f2bhcvom7betox2pxoq6we545aookk5q found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-f2bhcvom7betox2pxoq6we545aookk5q
  Stage: 0.00s.  Cmake: 7.04s.  Build: 2m 3.60s.  Install: 1.41s.  Post-install: 1.24s.  Total: 2m 13.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-f2bhcvom7betox2pxoq6we545aookk5q
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-ntetlzgjrkrtfzzgtp45pwgbjufrjtrg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-zabzc5gymjo57z3fhg4vpyjiqtkuombm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-ibosxtcgdpkir7iarqlw5ra7tugj4gv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-mtbmf3koxy7mogww2khxacctgdkm4hk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-dcx46qejq5rll6jolbcebfgblvv476s3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-b7xp56njv7dzizlby35yirqemsmqhsyu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-zbr62g2fj743gcva5eaytxotovdsnzmz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-atc5zd6h7ymydf3meuxuo7jx4kkzex3g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-mdrkjn65uqvkbzdkfezg6fvqty2kr4dc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-tsrdtcyegjdaqnwemxk7xylptuiztcpz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ulwt4cgvelshqtr5e3sgkeoh5zmqwr4d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-x445t6pp3zdroymzqn7bhx6czgp5ayey
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3rwmu55mk5iku3mtjuevkuyh6laf54si
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-tbdn3hddqumwfsgavsjltrrmeimehkt7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-e37zc6v3s25hi67dyiqkkkgheplhi7xr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-d3ffha523fm7xialyhm6flmc6hnrbe7v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-dzgr3shpkafdcbkxe2ek5nghq2tkyicb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-qomvdr7fl3ms6kfpoblcnj475noggjoc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-mwkzbtx4fq7iw2ubjzgcmhzoaudp5uth
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-3bzafcqm5kswfkh6myolcn2gkhbj5qq4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-xnnubdrhkfrf7p6mlgoa6kyfwt6phj4l
==> Installing arborx-v1.1-6bbl3ajwmnqu47gd7y5qzddayv7xufbl [48/73]
==> No binary for arborx-v1.1-6bbl3ajwmnqu47gd7y5qzddayv7xufbl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-6bbl3ajwmnqu47gd7y5qzddayv7xufbl
  Stage: 0.50s.  Cmake: 0.37s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-6bbl3ajwmnqu47gd7y5qzddayv7xufbl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-izfyat236usigdnvk5f2gsclit3xip2e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-3hpn5h2txaev4kg34gb7nutif3dfzjea
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-4ee2q6mu53v2shxm6t5q5gpv5tvohtyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-gkbkzvlotjj7vyio473kigg5mzlomcjj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-rkgp7cxyt434eqhco3n56qryudoo5vpx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-c6docfmzgyoycwh5x2andm4f5ygt2hic
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-wvfdfb52oj3dunqkkqgiiav4tyypqdv2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-exmbufwigjjf2nqlogidiln3e6znq5i7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-t5lulhx5lg3o27nx4s2rfj42jp3shfsx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-wzi25wau566oemgmon3smjqr7733sr2l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-7n5f7n6m5wkxmtdkafleuhesl3n24vez
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-ckxx5g46dytuvuqwbhdjmdln5e22tvsk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-j3nweyylx62ekm3jw3nyg4d3o4qysn22
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-tltajr2m7xh7eqoamlmjhpcpsledkbib
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-iru5brbeiypkx7ybk3qicyqdkvt46flx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-lxv34tewpgnkrsjfxi6inav6ui24w6ez
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-mbtpyulbgojuqiqomov2fug4aoxa5upv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-eydkydug6ykjf3d7foqby2owab7ebuvn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-f2bhcvom7betox2pxoq6we545aookk5q
==> Installing platoanalyze-develop-qwnnv35v7scmopdopgk5j2b7tq5hwwkj [73/73]
==> No binary for platoanalyze-develop-qwnnv35v7scmopdopgk5j2b7tq5hwwkj found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-qwnnv35v7scmopdopgk5j2b7tq5hwwkj
  Stage: 0.00s.  Cmake: 3.94s.  Build: 7m 9.95s.  Install: 0.85s.  Post-install: 0.27s.  Total: 7m 15.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-qwnnv35v7scmopdopgk5j2b7tq5hwwkj
==> Updating view at /projects/NT_Morph/.spack-env/view

Moris test location is /projects/NT_Morph/moris/spack-build-eydkydu

Internal ctest changing into directory: /projects/NT_Morph/moris/spack-build-eydkydu
Test project /projects/NT_Morph/moris/spack-build-eydkydu
      Start  1: ASR-test-1-procs
 1/70 Test  #1: ASR-test-1-procs .................   Passed    0.17 sec
      Start  2: ASR-test-2-procs
 2/70 Test  #2: ASR-test-2-procs .................   Passed    0.18 sec
      Start  3: ASR-test-4-procs
 3/70 Test  #3: ASR-test-4-procs .................   Passed    0.18 sec
      Start  4: CHR-test-1-procs
 4/70 Test  #4: CHR-test-1-procs .................   Passed    1.36 sec
      Start  5: CHR-test-2-procs
 5/70 Test  #5: CHR-test-2-procs .................   Passed    1.36 sec
      Start  6: CHR-test-4-procs
 6/70 Test  #6: CHR-test-4-procs .................   Passed    1.36 sec
      Start  7: CNT-test-1-procs
 7/70 Test  #7: CNT-test-1-procs .................   Passed    0.18 sec
      Start  8: CNT-test-2-procs
 8/70 Test  #8: CNT-test-2-procs .................   Passed    0.17 sec
      Start  9: CNT-test-4-procs
 9/70 Test  #9: CNT-test-4-procs .................   Passed    0.19 sec
      Start 10: EXC-test-1-procs
10/70 Test #10: EXC-test-1-procs .................   Passed    0.18 sec
      Start 11: EXC-test-2-procs
11/70 Test #11: EXC-test-2-procs .................   Passed    0.17 sec
      Start 12: EXC-test-4-procs
12/70 Test #12: EXC-test-4-procs .................   Passed    0.18 sec
      Start 13: IOS-test-1-procs
13/70 Test #13: IOS-test-1-procs .................   Passed    0.17 sec
      Start 14: IOS-test-2-procs
14/70 Test #14: IOS-test-2-procs .................   Passed    0.17 sec
      Start 15: IOS-test-4-procs
15/70 Test #15: IOS-test-4-procs .................   Passed    0.19 sec
      Start 16: ALG-test-1-procs
16/70 Test #16: ALG-test-1-procs .................   Passed    0.17 sec
      Start 17: ALG-test-2-procs
17/70 Test #17: ALG-test-2-procs .................   Passed    0.19 sec
      Start 18: ALG-test-4-procs
18/70 Test #18: ALG-test-4-procs .................   Passed    0.18 sec
      Start 19: LINALG-test-1-procs
19/70 Test #19: LINALG-test-1-procs ..............   Passed   53.75 sec
      Start 20: LINALG-test-2-procs
20/70 Test #20: LINALG-test-2-procs ..............   Passed   48.61 sec
      Start 21: LINALG-test-4-procs
21/70 Test #21: LINALG-test-4-procs ..............   Passed   53.81 sec
      Start 22: COM-test-1-procs
22/70 Test #22: COM-test-1-procs .................   Passed    0.17 sec
      Start 23: COM-test-2-procs
23/70 Test #23: COM-test-2-procs .................   Passed    0.18 sec
      Start 24: COM-test-4-procs
24/70 Test #24: COM-test-4-procs .................   Passed    0.18 sec
      Start 25: DLA-test-1-procs
25/70 Test #25: DLA-test-1-procs .................   Passed    0.20 sec
      Start 26: DLA-test-2-procs
26/70 Test #26: DLA-test-2-procs .................   Passed    0.19 sec
      Start 27: DLA-test-4-procs
27/70 Test #27: DLA-test-4-procs .................   Passed    0.22 sec
      Start 28: MTK-test-1-procs
28/70 Test #28: MTK-test-1-procs .................   Passed    0.49 sec
      Start 29: MTK-test-2-procs
29/70 Test #29: MTK-test-2-procs .................   Passed    0.22 sec
      Start 30: MTK-test-4-procs
30/70 Test #30: MTK-test-4-procs .................   Passed    0.25 sec
      Start 31: HMR-test-1-procs
31/70 Test #31: HMR-test-1-procs .................   Passed   13.32 sec
      Start 32: HMR-test-2-procs
32/70 Test #32: HMR-test-2-procs .................   Passed   41.83 sec
      Start 33: HMR-test-4-procs
33/70 Test #33: HMR-test-4-procs .................   Passed   47.50 sec
      Start 34: HMR-test-12-procs
34/70 Test #34: HMR-test-12-procs ................   Passed    0.35 sec
      Start 35: GEN-test-1-procs
35/70 Test #35: GEN-test-1-procs .................   Passed    6.30 sec
      Start 36: GEN-test-2-procs
36/70 Test #36: GEN-test-2-procs .................   Passed    4.85 sec
      Start 37: GEN-test-4-procs
37/70 Test #37: GEN-test-4-procs .................   Passed    3.73 sec
      Start 38: MSI-test-1-procs
38/70 Test #38: MSI-test-1-procs .................   Passed    0.28 sec
      Start 39: MSI-test-2-procs
39/70 Test #39: MSI-test-2-procs .................   Passed    0.20 sec
      Start 40: MSI-test-4-procs
40/70 Test #40: MSI-test-4-procs .................   Passed    0.21 sec
      Start 41: NLA-test-1-procs
41/70 Test #41: NLA-test-1-procs .................   Passed    0.21 sec
      Start 42: NLA-test-2-procs
42/70 Test #42: NLA-test-2-procs .................   Passed    0.20 sec
      Start 43: NLA-test-4-procs
43/70 Test #43: NLA-test-4-procs .................   Passed   22.45 sec
      Start 44: WRK-test-1-procs
44/70 Test #44: WRK-test-1-procs .................***Failed    2.28 sec
      Start 45: WRK-test-2-procs
45/70 Test #45: WRK-test-2-procs .................   Passed    0.21 sec
      Start 46: WRK-test-4-procs
46/70 Test #46: WRK-test-4-procs .................   Passed    0.21 sec
      Start 47: XTK-test-1-procs
47/70 Test #47: XTK-test-1-procs .................   Passed    0.71 sec
      Start 48: XTK-test-2-procs
48/70 Test #48: XTK-test-2-procs .................   Passed    0.42 sec
      Start 49: XTK-test-4-procs
49/70 Test #49: XTK-test-4-procs .................   Passed    0.38 sec
      Start 50: TOL-test-1-procs
50/70 Test #50: TOL-test-1-procs .................   Passed    0.18 sec
      Start 51: TOL-test-2-procs
51/70 Test #51: TOL-test-2-procs .................   Passed    0.17 sec
      Start 52: TOL-test-4-procs
52/70 Test #52: TOL-test-4-procs .................   Passed    0.18 sec
      Start 53: MDL-test-1-procs
53/70 Test #53: MDL-test-1-procs .................   Passed   90.68 sec
      Start 54: MDL-test-2-procs
54/70 Test #54: MDL-test-2-procs .................   Passed    1.25 sec
      Start 55: MDL-test-4-procs
55/70 Test #55: MDL-test-4-procs .................   Passed    0.22 sec
      Start 56: INT-test-1-procs
56/70 Test #56: INT-test-1-procs .................   Passed  281.46 sec
      Start 57: INT-test-2-procs
57/70 Test #57: INT-test-2-procs .................   Passed  288.22 sec
      Start 58: INT-test-4-procs
58/70 Test #58: INT-test-4-procs .................   Passed  299.55 sec
      Start 59: TSA-test-1-procs
59/70 Test #59: TSA-test-1-procs .................   Passed    0.58 sec
      Start 60: TSA-test-2-procs
60/70 Test #60: TSA-test-2-procs .................   Passed    0.20 sec
      Start 61: TSA-test-4-procs
61/70 Test #61: TSA-test-4-procs .................   Passed    0.20 sec
      Start 62: SDF-test-1-procs
62/70 Test #62: SDF-test-1-procs .................   Passed    0.23 sec
      Start 63: SDF-test-2-procs
63/70 Test #63: SDF-test-2-procs .................   Passed    0.19 sec
      Start 64: SDF-test-4-procs
64/70 Test #64: SDF-test-4-procs .................   Passed    0.20 sec
      Start 65: VIS-test-1-procs
65/70 Test #65: VIS-test-1-procs .................***Failed    2.35 sec
      Start 66: VIS-test-2-procs
66/70 Test #66: VIS-test-2-procs .................   Passed    0.21 sec
      Start 67: VIS-test-4-procs
67/70 Test #67: VIS-test-4-procs .................   Passed    0.22 sec
      Start 68: OPT-test-1-procs
68/70 Test #68: OPT-test-1-procs .................***Failed    2.18 sec
      Start 69: OPT-test-2-procs
69/70 Test #69: OPT-test-2-procs .................***Failed    1.19 sec
      Start 70: OPT-test-4-procs
70/70 Test #70: OPT-test-4-procs .................***Failed    2.19 sec

93% tests passed, 5 tests failed out of 70

Total Test time (real) = 1282.66 sec

The following tests FAILED:
	 44 - WRK-test-1-procs (Failed)
	 65 - VIS-test-1-procs (Failed)
	 68 - OPT-test-1-procs (Failed)
	 69 - OPT-test-2-procs (Failed)
	 70 - OPT-test-4-procs (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/moris/spack-build-eydkydu/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Engine test location is /projects/NT_Morph/engine/spack-build-f2bhcvo

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-f2bhcvo
Test project /projects/NT_Morph/engine/spack-build-f2bhcvo
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.17 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.88 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.23 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   13.33 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    0.20 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed    8.46 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  140.66 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.92 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed   38.22 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.14 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.50 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  119.14 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.43 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed   81.28 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  125.02 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  125.06 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.48 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.59 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.57 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    1.54 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   36.12 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  368.93 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  369.40 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    6.68 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   76.65 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.30 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 513.51 sec*proc (4 tests)
medium    = 477.93 sec*proc (8 tests)
small     =  22.55 sec*proc (7 tests)

Total Test time (real) = 1586.94 sec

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
Output from these tests are in: /projects/NT_Morph/engine/spack-build-f2bhcvo/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Analyze test location is /projects/NT_Morph/analyze/spack-build-qwnnv35

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-qwnnv35
Test project /projects/NT_Morph/analyze/spack-build-qwnnv35
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.17 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    2.21 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    2.20 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................***Failed    2.20 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.25 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.25 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.19 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................***Failed    2.20 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................***Failed    2.21 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................***Failed    2.21 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.18 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.18 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.25 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................***Failed    2.21 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    2.19 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    2.20 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    2.21 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    2.20 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    2.20 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    2.20 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    2.20 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    2.21 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    2.20 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    2.20 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.32 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    2.20 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    2.20 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    2.21 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.24 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   10.72 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

29% tests passed, 22 tests failed out of 31

Total Test time (real) =  58.81 sec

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
Output from these tests are in: /projects/NT_Morph/analyze/spack-build-qwnnv35/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building MORIS-Free Plato!
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk
 -   sdlv5ml  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
[+]  6bbl3aj      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  zvucj22      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  d3ffha5          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  2q4ldyx              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ovybaif          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ntetlzg          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gkbkzvl      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ev77m7t      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  alep2uz      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   nahpnzv      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  zabzc5g          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  j3nweyy          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  exmbufw              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ckxx5g4          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  tbdn3hd              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vf3nrf3                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6fod3w          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u6kj2y3          ^openmpi@4.1.6%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  ibosxtc              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  angyb47                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
[+]  c2zgvar                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ftrzsix                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4ee2q6m              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  izfyat2                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  y5tkebw                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cskwdeg                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  mrn3ci7                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rkvzxom              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  vr4eugi                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   x3mkug6              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  dzgr3sh                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  c6docfm          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  v7xsgnk              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  26f4n3s                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  m355xsp              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  sjsv6fp                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  dby275s              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  35diovv              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  kzixcwz                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  l3gyftl                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  2jv3ioy              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3hpn5h2      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  g2u76wx          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tfaf7zc              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xlcqgov          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6nc4rmw              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vku65h3                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pv5d4uh          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3bzafcq          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  43urn4r              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  3rwmu55              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qomvdr7              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  b7xp56n                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  rror2o3          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  ulwt4cg          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  tsrdtcy          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  zyuulhw          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  d45kc52          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  x445t6p          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xzqtcht          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jzsfpfo          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   4vqtztf      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos+strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
[+]  4mcljux          ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-cascadelake
 -   y5z7jli          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ieobc3b              ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mdqyp2n          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  f7ewj24              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2nxa5kc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cojaiuy          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  u6jdfu5          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   kidjm3n          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  mwkzbtx              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  srtgw3f                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  mtbmf3k                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  atc5zd6              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  nt5qsuq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   szs7xcf          ^netlib-scalapack@2.2.0%gcc@11.4.0~ipo~pic+shared build_system=cmake build_type=Release generator=make patches=072b006,1c9ce5f,244a9aa arch=linux-ubuntu22.04-cascadelake
 -   gf27t7z          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rs2rpcl              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  emkfssk                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qbrhf2u          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   usld4xj          ^strumpack@7.2.0%gcc@11.4.0+butterflypack+c_interface~count_flops~cuda~ipo~magma+mpi+openmp+parmetis~rocm~scotch+shared+slate~task_timers+zfp build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ixjqcyw              ^butterflypack@2.4.0%gcc@11.4.0~ipo+openmp+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   3epc5zn                  ^arpack-ng@3.9.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   xxoivxp                  ^sed@4.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uhn7ex7              ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=openmp arch=linux-ubuntu22.04-cascadelake
 -   xdbzv75              ^slate@2023.08.25%gcc@11.4.0~cuda~ipo+mpi+openmp~rocm+shared~sycl build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ytprgjd                  ^blaspp@2023.08.25%gcc@11.4.0~cuda~ipo+openmp~rocm+shared~sycl build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   y3oybx2                  ^lapackpp@2023.08.25%gcc@11.4.0~cuda~ipo~rocm+shared~sycl build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   qy2annx              ^zfp@1.0.0%gcc@11.4.0~aligned~c~cuda~daz~fasthash~fortran~ipo~openmp~profile~python+shared~strided~tight-error~twoway+utilities bsws=64 build_system=cmake build_type=Release generator=make round=never arch=linux-ubuntu22.04-cascadelake
[+]  badqdrb          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-6bbl3ajwmnqu47gd7y5qzddayv7xufbl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-ntetlzgjrkrtfzzgtp45pwgbjufrjtrg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ulwt4cgvelshqtr5e3sgkeoh5zmqwr4d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
==> Installing boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf [14/77]
==> No binary for boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
  Stage: 16.98s.  Install: 45.64s.  Post-install: 1.79s.  Total: 1m 4.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-zabzc5gymjo57z3fhg4vpyjiqtkuombm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-ibosxtcgdpkir7iarqlw5ra7tugj4gv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-tsrdtcyegjdaqnwemxk7xylptuiztcpz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-atc5zd6h7ymydf3meuxuo7jx4kkzex3g
==> Installing sed-4.9-xxoivxpaslyvewisq4p7ry5fpotpmqow [25/77]
==> No binary for sed-4.9-xxoivxpaslyvewisq4p7ry5fpotpmqow found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6e/6e226b732e1cd739464ad6862bd1a1aba42d7982922da7a53519631d24975181.tar.xz
==> No patches needed for sed
==> sed: Executing phase: 'autoreconf'
==> sed: Executing phase: 'configure'
==> sed: Executing phase: 'build'
==> sed: Executing phase: 'install'
==> sed: Successfully installed sed-4.9-xxoivxpaslyvewisq4p7ry5fpotpmqow
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 37.75s.  Build: 1.66s.  Install: 0.86s.  Post-install: 0.05s.  Total: 41.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sed-4.9-xxoivxpaslyvewisq4p7ry5fpotpmqow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-b7xp56njv7dzizlby35yirqemsmqhsyu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-mtbmf3koxy7mogww2khxacctgdkm4hk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3rwmu55mk5iku3mtjuevkuyh6laf54si
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-tbdn3hddqumwfsgavsjltrrmeimehkt7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-x445t6pp3zdroymzqn7bhx6czgp5ayey
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-d3ffha523fm7xialyhm6flmc6hnrbe7v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-dzgr3shpkafdcbkxe2ek5nghq2tkyicb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-qomvdr7fl3ms6kfpoblcnj475noggjoc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-mwkzbtx4fq7iw2ubjzgcmhzoaudp5uth
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-rkvzxomugsub3nda4ceqcqwdv57vwuhf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-3bzafcqm5kswfkh6myolcn2gkhbj5qq4
==> Installing pmix-5.0.1-x3mkug63o6hxz2wgq4ufk5e7hitrq6b5 [49/77]
==> No binary for pmix-5.0.1-x3mkug63o6hxz2wgq4ufk5e7hitrq6b5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-x3mkug63o6hxz2wgq4ufk5e7hitrq6b5
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 37.90s.  Build: 1m 5.86s.  Install: 6.53s.  Post-install: 0.14s.  Total: 1m 51.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-x3mkug63o6hxz2wgq4ufk5e7hitrq6b5
==> Installing openblas-0.3.25-uhn7ex7mgqhh74yndskkpruno2sfapzv [50/77]
==> No binary for openblas-0.3.25-uhn7ex7mgqhh74yndskkpruno2sfapzv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/4c/4c25cb30c4bb23eddca05d7d0a85997b8db6144f5464ba7f8c09ce91e2f35543.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.25-uhn7ex7mgqhh74yndskkpruno2sfapzv
  Stage: 0.50s.  Edit: 0.00s.  Build: 1m 21.69s.  Install: 2.95s.  Post-install: 0.13s.  Total: 1m 25.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-uhn7ex7mgqhh74yndskkpruno2sfapzv
==> Installing zfp-1.0.0-qy2annx7l4jomv2vskryk3yuuuwlwfnn [51/77]
==> No binary for zfp-1.0.0-qy2annx7l4jomv2vskryk3yuuuwlwfnn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0e/0ea08ae3e50e3c92f8b8cf41ba5b6e2de8892bc4a4ca0c59b8945b6c2ab617c4.tar.gz
==> No patches needed for zfp
==> zfp: Executing phase: 'cmake'
==> zfp: Executing phase: 'build'
==> zfp: Executing phase: 'install'
==> zfp: Successfully installed zfp-1.0.0-qy2annx7l4jomv2vskryk3yuuuwlwfnn
  Stage: 0.54s.  Cmake: 0.97s.  Build: 1.18s.  Install: 0.15s.  Post-install: 0.04s.  Total: 3.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zfp-1.0.0-qy2annx7l4jomv2vskryk3yuuuwlwfnn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-izfyat236usigdnvk5f2gsclit3xip2e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-3hpn5h2txaev4kg34gb7nutif3dfzjea
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-4ee2q6mu53v2shxm6t5q5gpv5tvohtyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-gkbkzvlotjj7vyio473kigg5mzlomcjj
==> Installing openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau [57/77]
==> No binary for openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f7/f740994485516deb63b5311af122c265179f5328a0d857a567b85db00b11e415.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau
  Stage: 2.52s.  Autoreconf: 0.01s.  Configure: 3m 35.27s.  Build: 3m 21.01s.  Install: 26.16s.  Post-install: 0.13s.  Total: 7m 25.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau
==> Installing blaspp-2023.08.25-ytprgjdlzj7hgyw43zh6n45mye5milks [58/77]
==> No binary for blaspp-2023.08.25-ytprgjdlzj7hgyw43zh6n45mye5milks found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1d/1d9c7227a6d8776944aa866592142b7b51c6e4ba5529d168eb8ae2b329c47401.tar.gz
==> No patches needed for blaspp
==> blaspp: Executing phase: 'cmake'
==> blaspp: Executing phase: 'build'
==> blaspp: Executing phase: 'install'
==> blaspp: Successfully installed blaspp-2023.08.25-ytprgjdlzj7hgyw43zh6n45mye5milks
  Stage: 0.60s.  Cmake: 3.30s.  Build: 2.61s.  Install: 0.19s.  Post-install: 0.05s.  Total: 6.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/blaspp-2023.08.25-ytprgjdlzj7hgyw43zh6n45mye5milks
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-exmbufwigjjf2nqlogidiln3e6znq5i7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-c6docfmzgyoycwh5x2andm4f5ygt2hic
==> Installing arpack-ng-3.9.0-3epc5znnqiwnict4knilbxds4kydx2nt [61/77]
==> No binary for arpack-ng-3.9.0-3epc5znnqiwnict4knilbxds4kydx2nt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/24/24f2a2b259992d3c797d80f626878aa8e2ed5009d549dad57854bbcfb95e1ed0.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.9.0-3epc5znnqiwnict4knilbxds4kydx2nt
  Stage: 0.58s.  Cmake: 3.22s.  Build: 3.80s.  Install: 0.20s.  Post-install: 0.05s.  Total: 8.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.9.0-3epc5znnqiwnict4knilbxds4kydx2nt
==> Installing parallel-netcdf-1.12.3-gf27t7zvosutzd7s3n4g6pdarl44v26i [62/77]
==> No binary for parallel-netcdf-1.12.3-gf27t7zvosutzd7s3n4g6pdarl44v26i found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-gf27t7zvosutzd7s3n4g6pdarl44v26i
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.81s.  Build: 33.54s.  Install: 1.59s.  Post-install: 0.07s.  Total: 1m 7.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gf27t7zvosutzd7s3n4g6pdarl44v26i
==> Installing hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv [63/77]
==> No binary for hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv
  Stage: 0.33s.  Cmake: 21.27s.  Build: 22.47s.  Install: 0.76s.  Post-install: 0.17s.  Total: 45.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv
==> Installing netlib-scalapack-2.2.0-szs7xcf25uakh24fmcnt6uwy5jpxeau6 [64/77]
==> No binary for netlib-scalapack-2.2.0-szs7xcf25uakh24fmcnt6uwy5jpxeau6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/40/40b9406c20735a9a3009d863318cb8d3e496fb073d201c5463df810e01ab2a57.tgz
==> Fetching https://mirror.spack.io/_source-cache/archive/07/072b006e485f0ca4cba56096912a986e4d3da73aae51c2205928aa5eb842cefd
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/netlib-scalapack/gcc10-compatibility.patch
==> Applied patch https://github.com/Reference-ScaLAPACK/scalapack/commit/d4d0066c041cf19a23f8b3aa62fbcf5f0a33c166.patch?full_index=1
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/netlib-scalapack/fix-build-macos.patch
==> netlib-scalapack: Executing phase: 'cmake'
==> netlib-scalapack: Executing phase: 'build'
==> netlib-scalapack: Executing phase: 'install'
==> netlib-scalapack: Successfully installed netlib-scalapack-2.2.0-szs7xcf25uakh24fmcnt6uwy5jpxeau6
  Stage: 1.12s.  Cmake: 4.17s.  Build: 15.31s.  Install: 0.53s.  Post-install: 0.06s.  Total: 21.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-scalapack-2.2.0-szs7xcf25uakh24fmcnt6uwy5jpxeau6
==> Installing parmetis-4.0.3-qbrhf2uhsb74yupapedpn7b3sznuidz5 [65/77]
==> No binary for parmetis-4.0.3-qbrhf2uhsb74yupapedpn7b3sznuidz5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-qbrhf2uhsb74yupapedpn7b3sznuidz5
  Stage: 0.12s.  Cmake: 0.87s.  Build: 1.56s.  Install: 0.15s.  Post-install: 0.05s.  Total: 2.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-qbrhf2uhsb74yupapedpn7b3sznuidz5
==> Installing lapackpp-2023.08.25-y3oybx2nncjzjjnsq4uoaykcvlyy7t3a [66/77]
==> No binary for lapackpp-2023.08.25-y3oybx2nncjzjjnsq4uoaykcvlyy7t3a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9effdd616a4a183a9b37c2ad33c85ddd3d6071b183e8c35e02243fbaa7333d4d.tar.gz
==> No patches needed for lapackpp
==> lapackpp: Executing phase: 'cmake'
==> lapackpp: Executing phase: 'build'
==> lapackpp: Executing phase: 'install'
==> lapackpp: Successfully installed lapackpp-2023.08.25-y3oybx2nncjzjjnsq4uoaykcvlyy7t3a
  Stage: 0.59s.  Cmake: 2.73s.  Build: 14.62s.  Install: 0.52s.  Post-install: 0.05s.  Total: 18.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lapackpp-2023.08.25-y3oybx2nncjzjjnsq4uoaykcvlyy7t3a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-j3nweyylx62ekm3jw3nyg4d3o4qysn22
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-ckxx5g46dytuvuqwbhdjmdln5e22tvsk
==> Installing matio-1.5.17-cojaiuypcrl2j5z6ixax37qule4wkcjt [69/77]
==> No binary for matio-1.5.17-cojaiuypcrl2j5z6ixax37qule4wkcjt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-cojaiuypcrl2j5z6ixax37qule4wkcjt
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 9.62s.  Build: 15.67s.  Install: 0.36s.  Post-install: 0.05s.  Total: 26.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-cojaiuypcrl2j5z6ixax37qule4wkcjt
==> Installing netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n [70/77]
==> No binary for netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 29.85s.  Build: 15.23s.  Install: 2.00s.  Post-install: 0.06s.  Total: 47.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n
==> Installing cgns-4.4.0-y5z7jlihrzwn2oaqoqkhdkhen7lz4vxk [71/77]
==> No binary for cgns-4.4.0-y5z7jlihrzwn2oaqoqkhdkhen7lz4vxk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-y5z7jlihrzwn2oaqoqkhdkhen7lz4vxk
  Stage: 0.07s.  Cmake: 2.57s.  Build: 26.66s.  Install: 0.32s.  Post-install: 0.05s.  Total: 29.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-y5z7jlihrzwn2oaqoqkhdkhen7lz4vxk
==> Installing butterflypack-2.4.0-ixjqcywomaw5isqf6ygsaa7hxgjtfz6q [72/77]
==> No binary for butterflypack-2.4.0-ixjqcywomaw5isqf6ygsaa7hxgjtfz6q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/12/12d04e7101b2c8292b5c62d9f42b5cd1e8a3c5af639d2665596e3e4255fd0804.tar.gz
==> No patches needed for butterflypack
==> butterflypack: Executing phase: 'cmake'
==> butterflypack: Executing phase: 'build'
==> butterflypack: Executing phase: 'install'
==> butterflypack: Successfully installed butterflypack-2.4.0-ixjqcywomaw5isqf6ygsaa7hxgjtfz6q
  Stage: 16.05s.  Cmake: 12.59s.  Build: 1m 39.90s.  Install: 0.38s.  Post-install: 0.08s.  Total: 2m 9.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/butterflypack-2.4.0-ixjqcywomaw5isqf6ygsaa7hxgjtfz6q
==> Installing slate-2023.08.25-xdbzv75s5spslbmylhhjl3j5xvhffdwg [73/77]
==> No binary for slate-2023.08.25-xdbzv75s5spslbmylhhjl3j5xvhffdwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0894d8669ed88358cc7c4cb7b77d8467336613245a7b843f3504e9224632ce0e.tar.gz
==> No patches needed for slate
==> slate: Executing phase: 'cmake'
==> slate: Executing phase: 'build'
==> slate: Executing phase: 'install'
==> slate: Successfully installed slate-2023.08.25-xdbzv75s5spslbmylhhjl3j5xvhffdwg
  Stage: 0.80s.  Cmake: 2.57s.  Build: 1m 9.85s.  Install: 0.45s.  Post-install: 0.07s.  Total: 1m 13.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/slate-2023.08.25-xdbzv75s5spslbmylhhjl3j5xvhffdwg
==> Installing strumpack-7.2.0-usld4xj3oez5w3adwbgghjjlqvibsjsg [74/77]
==> No binary for strumpack-7.2.0-usld4xj3oez5w3adwbgghjjlqvibsjsg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6988c00c3213f13e53d75fb474102358f4fecf07a4b4304b7123d86fdc784639.tar.gz
==> No patches needed for strumpack
==> strumpack: Executing phase: 'cmake'
==> strumpack: Executing phase: 'build'
==> strumpack: Executing phase: 'install'
==> strumpack: Successfully installed strumpack-7.2.0-usld4xj3oez5w3adwbgghjjlqvibsjsg
  Stage: 0.63s.  Cmake: 10.24s.  Build: 46.39s.  Install: 0.28s.  Post-install: 0.09s.  Total: 57.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/strumpack-7.2.0-usld4xj3oez5w3adwbgghjjlqvibsjsg
==> Installing trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f [75/77]
==> No binary for trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

9 errors found in build log:
     8789    [ 85%] Building CXX object packages/percept/CMakeFiles/percept.dir
             /src/percept/util/Loops.cpp.o
     8790    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/percept && /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpic++ -D
             STK_PERCEPT_LITE=0 -DSTK_PERCEPT_USE_INTREPID -Dpercept_EXPORTS -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-build-4vqtztf -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-
             build-4vqtztf/packages/percept -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/percept -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/percept/src -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/libraries/
             ioss/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/
             ioss/src/private_copy_fmt -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/
             seacas/libraries/ioss/src/exodus -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pa
             ckages/seacas/libraries/ioss/src/exodus/.. -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/sp
             ack-build-4vqtztf/packages/seacas/libraries/ioss/src/exodus/.. -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/libraries/io
             ss/src/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.
             0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libra
             ries/exodus/include -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packa
             ges/seacas/libraries/exodus -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtz
             tf/packages/pamgen/src -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/pam
             gen/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/pamgen/mesh_spec_l
             t -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/pamgen/extra_functions -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/pamgen/rtcompiler -I/tmp/ha
             nsen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6
             ivg6qlmad6f/spack-build-4vqtztf/packages/zoltan/src -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/
             spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/p
             ackages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/package
             s/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/
             src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/src/hier -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/src/hsfc -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6
             qlmad6f/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pa
             ckages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zo
             ltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/src/pa
             rams -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/src/tpls -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/zoltan/src/phg -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlm
             ad6f/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-
             src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pac
             kages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zo
             ltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0
             .0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/src/
             Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zo
             ltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packa
             ges/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pa
             ckages/zoltan/src/zz -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/kokkos/core/src -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokko
             s/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokko
             s -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos/core/src/../../tp
             ls/desul/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages
             /kokkos/containers/src -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kok
             kos/containers/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packag
             es/kokkos/algorithms/src -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/k
             okkos/algorithms/src -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/kokkos/simd/src -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokko
             s/simd/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/librarie
             s/ioss/src/pamgen -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/l
             ibraries/ioss/src/pamgen/.. -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtz
             tf/packages/seacas/libraries/ioss/src/pamgen/.. -I/tmp/hansen/spac
             k-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad
             6f/spack-build-4vqtztf/packages/seacas/libraries/ioss/src/pamgen -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/c
             gns -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/
             src/cgns/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seac
             as/libraries/ioss/src/cgns/.. -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vq
             tztf/packages/seacas/libraries/ioss/src/cgns -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/
             spack-src/packages/seacas/libraries/ioss/src/visualization -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/visuali
             zation/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4v
             qtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas
             /libraries/ioss/src/visualization/.. -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-bu
             ild-4vqtztf/packages/seacas/libraries/ioss/src/visualization -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/gener
             ated -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss
             /src/generated/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/seacas/libraries/ioss/src/generated/.. -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-build-4vqtztf/packages/seacas/libraries/ioss/src/generated -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/text_
             mesh -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss
             /src/text_mesh/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/seacas/libraries/ioss/src/text_mesh/.. -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-build-4vqtztf/packages/seacas/libraries/ioss/src/text_mesh -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/gen_s
             truc -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss
             /src/gen_struc/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/seacas/libraries/ioss/src/gen_struc/.. -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-build-4vqtztf/packages/seacas/libraries/ioss/src/gen_struc -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/heart
             beat -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss
             /src/heartbeat/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/seacas/libraries/ioss/src/heartbeat/.. -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-build-4vqtztf/packages/seacas/libraries/ioss/src/heartbeat -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/trans
             form -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss
             /src/transform/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/seacas/libraries/ioss/src/transform/.. -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-build-4vqtztf/packages/seacas/libraries/ioss/src/transform -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/init 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/
             init/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/l
             ibraries/ioss/src/init/.. -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             /packages/seacas/libraries/ioss/src/init -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-src/packages/seacas/libraries/ioss/src/main -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-src/packages/seacas/libraries/ioss/src/main/.. -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg
             6qlmad6f/spack-build-4vqtztf/packages/seacas/libraries/ioss/src/ma
             in/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtzt
             fdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/lib
             raries/ioss/src/main -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/stk -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk_util -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/aprepro_lib -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk_io/stk_io -I/tmp/ha
             nsen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6
             ivg6qlmad6f/spack-build-4vqtztf/packages/stk/stk_io/stk_io -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-src/packages/stk/stk_io -I/tmp/hansen/spack-st
             age/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/s
             pack-build-4vqtztf/packages/stk/stk_io/stk_io/util -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6ql
             mad6f/spack-src/packages/stk/stk_io/stk_io/util -I/tmp/hansen/spac
             k-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad
             6f/spack-build-4vqtztf/packages/teuchos/core/src -I/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlma
             d6f/spack-src/packages/teuchos/core/src -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack
             -src/packages/stk/stk_mesh -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtzt
             f/packages/shards/src -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/shar
             ds/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk_topology -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/stk/stk_expreval/s
             tk_expreval -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk_exprev
             al/stk_expreval/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk
             _expreval/stk_expreval -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk
             /stk_math -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4v
             qtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk_search -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/co
             mmon -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/
             batched -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/bat
             ched -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kern
             els/blas -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/bl
             as -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernel
             s/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/gra
             ph -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernel
             s -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/sr
             c -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/sr
             c/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/comm
             on/src/tpls -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels
             /common/unit_test -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-k
             ernels/batched/dense/src -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/k
             okkos-kernels/batched/dense/impl -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pa
             ckages/kokkos-kernels/batched/dense/unit_test -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-src/packages/kokkos-kernels/batched/sparse/src -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg
             6qlmad6f/spack-src/packages/kokkos-kernels/batched/sparse/impl -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/batched/sparse
             /unit_test -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/
             blas/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/bl
             as/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/bla
             s/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtzt
             fdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-ker
             nels/blas/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.
             0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kerne
             ls/blas/tpls -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernel
             s/graph/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels
             /graph/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels
             /graph/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokko
             s-kernels/graph/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos
             -kernels/sparse/src -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos
             -kernels/sparse/impl -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokko
             s-kernels/sparse/eti -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/kokkos-kernels/sparse/eti -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/kokkos-kernels/sparse/tpls -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pac
             kages/stk/stk_transfer -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pa
             ckages/intrepid/src -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/intrep
             id/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/intrepid/src/Shared
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-src/packages/intrepid/src/Discretizati
             on/Integration -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0
             .0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/intrepid/sr
             c/Discretization/FunctionSpaceTools -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src
             /packages/intrepid/src/Discretization/Basis -I/tmp/hansen/spack-st
             age/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/s
             pack-src/packages/intrepid/src/Discretization/TensorProductSpaceTo
             ols -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/intrepid/src/Cell -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-src/packages/teuchos/parser/src -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/teuchos/parameterlist/src -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/teuchos/comm/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-src/packages/teuchos/numerics/src -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-src/packages/teuchos/remainder/src -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-bu
             ild-4vqtztf/packages/teuchos/remainder/src -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/sp
             ack-build-4vqtztf/packages/teuchos/kokkoscompat/src -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-src/packages/teuchos/kokkoscompat/src -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6ql
             mad6f/spack-build-4vqtztf/packages/teuchos/kokkoscomm/src -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx
             6ivg6qlmad6f/spack-src/packages/teuchos/kokkoscomm/src -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-build-4vqtztf/packages/sacado/src -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlm
             ad6f/spack-src/packages/sacado/src -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/
             packages/sacado/src/new_design -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/sacado/src/template -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/s
             acado/src/parameter -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/sacado
             /src/mpl -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwue
             s2xpmu66n/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gf27t7
             zvosutzd7s3n4g6pdarl44v26i/include -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0
             -3c5yokg7rh3mzzuyznwuwsllzlex3zpf/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis
             -5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo/include -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /parmetis-4.0.3-qbrhf2uhsb74yupapedpn7b3sznuidz5/include -isystem 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/cgns-4.4.0-y5z7jlihrzwn2oaqoqkhdkhen7lz4vxk/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcs
             il/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulk
             jy3f52ykipqstlsm2/include -march=skylake-avx512 -mtune=skylake-avx
             512  -O3 -DNDEBUG -std=c++17 -fPIC -MD -MT packages/percept/CMakeF
             iles/percept.dir/src/percept/util/Loops.cpp.o -MF CMakeFiles/perce
             pt.dir/src/percept/util/Loops.cpp.o.d -o CMakeFiles/percept.dir/sr
             c/percept/util/Loops.cpp.o -c /tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/package
             s/percept/src/percept/util/Loops.cpp
     8791    [ 85%] Building CXX object packages/percept/CMakeFiles/percept.dir
             /src/percept/xfer/TransferHelper.cpp.o
     8792    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/percept && /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpic++ -D
             STK_PERCEPT_LITE=0 -DSTK_PERCEPT_USE_INTREPID -Dpercept_EXPORTS -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-build-4vqtztf -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-
             build-4vqtztf/packages/percept -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/percept -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/percept/src -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/libraries/
             ioss/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/
             ioss/src/private_copy_fmt -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/
             seacas/libraries/ioss/src/exodus -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pa
             ckages/seacas/libraries/ioss/src/exodus/.. -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/sp
             ack-build-4vqtztf/packages/seacas/libraries/ioss/src/exodus/.. -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/libraries/io
             ss/src/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.
             0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libra
             ries/exodus/include -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packa
             ges/seacas/libraries/exodus -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtz
             tf/packages/pamgen/src -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/pam
             gen/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/pamgen/mesh_spec_l
             t -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/pamgen/extra_functions -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/pamgen/rtcompiler -I/tmp/ha
             nsen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6
             ivg6qlmad6f/spack-build-4vqtztf/packages/zoltan/src -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/
             spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/p
             ackages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/package
             s/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/
             src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/src/hier -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/src/hsfc -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6
             qlmad6f/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pa
             ckages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zo
             ltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/src/pa
             rams -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/src/tpls -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/zoltan/src/phg -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlm
             ad6f/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/s
             pack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-
             src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pac
             kages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zo
             ltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0
             .0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zoltan/src/
             Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/zo
             ltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packa
             ges/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pa
             ckages/zoltan/src/zz -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/kokkos/core/src -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokko
             s/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokko
             s -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos/core/src/../../tp
             ls/desul/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages
             /kokkos/containers/src -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kok
             kos/containers/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packag
             es/kokkos/algorithms/src -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/k
             okkos/algorithms/src -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/kokkos/simd/src -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokko
             s/simd/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/librarie
             s/ioss/src/pamgen -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/l
             ibraries/ioss/src/pamgen/.. -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtz
             tf/packages/seacas/libraries/ioss/src/pamgen/.. -I/tmp/hansen/spac
             k-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad
             6f/spack-build-4vqtztf/packages/seacas/libraries/ioss/src/pamgen -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/c
             gns -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/
             src/cgns/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seac
             as/libraries/ioss/src/cgns/.. -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vq
             tztf/packages/seacas/libraries/ioss/src/cgns -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/
             spack-src/packages/seacas/libraries/ioss/src/visualization -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/visuali
             zation/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4v
             qtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas
             /libraries/ioss/src/visualization/.. -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-bu
             ild-4vqtztf/packages/seacas/libraries/ioss/src/visualization -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/gener
             ated -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss
             /src/generated/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/seacas/libraries/ioss/src/generated/.. -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-build-4vqtztf/packages/seacas/libraries/ioss/src/generated -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/text_
             mesh -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss
             /src/text_mesh/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/seacas/libraries/ioss/src/text_mesh/.. -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-build-4vqtztf/packages/seacas/libraries/ioss/src/text_mesh -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/gen_s
             truc -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss
             /src/gen_struc/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/seacas/libraries/ioss/src/gen_struc/.. -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-build-4vqtztf/packages/seacas/libraries/ioss/src/gen_struc -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/heart
             beat -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss
             /src/heartbeat/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/seacas/libraries/ioss/src/heartbeat/.. -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-build-4vqtztf/packages/seacas/libraries/ioss/src/heartbeat -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/trans
             form -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss
             /src/transform/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/seacas/libraries/ioss/src/transform/.. -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-build-4vqtztf/packages/seacas/libraries/ioss/src/transform -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/init 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/ioss/src/
             init/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/l
             ibraries/ioss/src/init/.. -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             /packages/seacas/libraries/ioss/src/init -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-src/packages/seacas/libraries/ioss/src/main -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-src/packages/seacas/libraries/ioss/src/main/.. -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg
             6qlmad6f/spack-build-4vqtztf/packages/seacas/libraries/ioss/src/ma
             in/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtzt
             fdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/lib
             raries/ioss/src/main -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/stk -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk_util -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-src/packages/seacas/libraries/aprepro_lib -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk_io/stk_io -I/tmp/ha
             nsen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6
             ivg6qlmad6f/spack-build-4vqtztf/packages/stk/stk_io/stk_io -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-src/packages/stk/stk_io -I/tmp/hansen/spack-st
             age/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/s
             pack-build-4vqtztf/packages/stk/stk_io/stk_io/util -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6ql
             mad6f/spack-src/packages/stk/stk_io/stk_io/util -I/tmp/hansen/spac
             k-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad
             6f/spack-build-4vqtztf/packages/teuchos/core/src -I/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlma
             d6f/spack-src/packages/teuchos/core/src -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack
             -src/packages/stk/stk_mesh -I/tmp/hansen/spack-stage/spack-stage-t
             rilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtzt
             f/packages/shards/src -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/shar
             ds/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk_topology -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/stk/stk_expreval/s
             tk_expreval -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk_exprev
             al/stk_expreval/.. -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk
             _expreval/stk_expreval -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk
             /stk_math -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4v
             qtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/stk/stk_search -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/co
             mmon -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/
             batched -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/bat
             ched -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kern
             els/blas -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/bl
             as -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernel
             s/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/gra
             ph -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernel
             s -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/sr
             c -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/sr
             c/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/comm
             on/src/tpls -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels
             /common/unit_test -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-k
             ernels/batched/dense/src -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/k
             okkos-kernels/batched/dense/impl -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pa
             ckages/kokkos-kernels/batched/dense/unit_test -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-src/packages/kokkos-kernels/batched/sparse/src -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg
             6qlmad6f/spack-src/packages/kokkos-kernels/batched/sparse/impl -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/batched/sparse
             /unit_test -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/
             blas/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/bl
             as/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/bla
             s/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtzt
             fdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-ker
             nels/blas/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.
             0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kerne
             ls/blas/tpls -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernel
             s/graph/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels
             /graph/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels
             /graph/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokko
             s-kernels/graph/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos
             -kernels/sparse/src -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos
             -kernels/sparse/impl -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokko
             s-kernels/sparse/eti -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/kokkos-kernels/sparse/eti -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/kokkos-kernels/sparse/tpls -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pac
             kages/stk/stk_transfer -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pa
             ckages/intrepid/src -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/intrep
             id/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/intrepid/src/Shared
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-src/packages/intrepid/src/Discretizati
             on/Integration -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0
             .0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/intrepid/sr
             c/Discretization/FunctionSpaceTools -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src
             /packages/intrepid/src/Discretization/Basis -I/tmp/hansen/spack-st
             age/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/s
             pack-src/packages/intrepid/src/Discretization/TensorProductSpaceTo
             ols -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/intrepid/src/Cell -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-src/packages/teuchos/parser/src -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/teuchos/parameterlist/src -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/teuchos/comm/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-src/packages/teuchos/numerics/src -I/tmp/hansen/spack-stage
             /spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spac
             k-src/packages/teuchos/remainder/src -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-bu
             ild-4vqtztf/packages/teuchos/remainder/src -I/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/sp
             ack-build-4vqtztf/packages/teuchos/kokkoscompat/src -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-src/packages/teuchos/kokkoscompat/src -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6ql
             mad6f/spack-build-4vqtztf/packages/teuchos/kokkoscomm/src -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx
             6ivg6qlmad6f/spack-src/packages/teuchos/kokkoscomm/src -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-build-4vqtztf/packages/sacado/src -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlm
             ad6f/spack-src/packages/sacado/src -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/
             packages/sacado/src/new_design -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/sacado/src/template -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/s
             acado/src/parameter -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/sacado
             /src/mpl -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwue
             s2xpmu66n/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gf27t7
             zvosutzd7s3n4g6pdarl44v26i/include -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0
             -3c5yokg7rh3mzzuyznwuwsllzlex3zpf/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis
             -5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo/include -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /parmetis-4.0.3-qbrhf2uhsb74yupapedpn7b3sznuidz5/include -isystem 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/cgns-4.4.0-y5z7jlihrzwn2oaqoqkhdkhen7lz4vxk/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcs
             il/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulk
             jy3f52ykipqstlsm2/include -march=skylake-avx512 -mtune=skylake-avx
             512  -O3 -DNDEBUG -std=c++17 -fPIC -MD -MT packages/percept/CMakeF
             iles/percept.dir/src/percept/xfer/TransferHelper.cpp.o -MF CMakeFi
             les/percept.dir/src/percept/xfer/TransferHelper.cpp.o.d -o CMakeFi
             les/percept.dir/src/percept/xfer/TransferHelper.cpp.o -c /tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/percept/src/percept/xfer/TransferHelp
             er.cpp
     8793    In file included from /tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/amesos
             2/src/Amesos2_STRUMPACK.cpp:52:
     8794    /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/amesos2/src/Amesos2_STRUMPAC
             K_def.hpp: In member function 'bool Amesos2::STRUMPACK<Matrix, Vec
             tor>::loadA_impl(Amesos2::EPhase)':
  >> 8795    /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/amesos2/src/Amesos2_STRUMPAC
             K_def.hpp:535:13: error: 'get_crs_helper' is not a member of 'Ames
             os2::Util'
     8796      535 |       Util::get_crs_helper<
     8797          |             ^~~~~~~~~~~~~~
  >> 8798    /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/amesos2/src/Amesos2_STRUMPAC
             K_def.hpp:536:28: error: expected primary-expression before ',' to
             ken
     8799      536 |       MatrixAdapter<Matrix>,
     8800          |                            ^
  >> 8801    /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/amesos2/src/Amesos2_STRUMPAC
             K_def.hpp:537:20: error: expected primary-expression before ',' to
             ken
     8802      537 |         scalar_type, GO, GO >::do_get(redist_mat.ptr(),
     8803          |                    ^
  >> 8804    /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/amesos2/src/Amesos2_STRUMPAC
             K_def.hpp:537:24: error: expected primary-expression before ',' to
             ken
     8805      537 |         scalar_type, GO, GO >::do_get(redist_mat.ptr(),
     8806          |                        ^
  >> 8807    /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/amesos2/src/Amesos2_STRUMPAC
             K_def.hpp:537:29: error: expected primary-expression before '>' to
             ken
     8808      537 |         scalar_type, GO, GO >::do_get(redist_mat.ptr(),
     8809          |                             ^
  >> 8810    /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/amesos2/src/Amesos2_STRUMPAC
             K_def.hpp:537:32: error: '::do_get' has not been declared
     8811      537 |         scalar_type, GO, GO >::do_get(redist_mat.ptr(),
     8812          |                                ^~~~~~
     8813    [ 85%] Linking CXX shared library libxpetra.so
     8814    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/xpetra/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -
             E cmake_link_script CMakeFiles/xpetra.dir/link.txt --verbose=1
     8815    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpic+
             + -fPIC  -march=skylake-avx512 -mtune=skylake-avx512  -O3 -DNDEBUG
              -shared -Wl,-soname,libxpetra.so.14 -o libxpetra.so.14.0 CMakeFil
             es/xpetra.dir/Utils/ExplicitInstantiation/Xpetra_BlockedMap.cpp.o 
             CMakeFiles/xpetra.dir/Utils/ExplicitInstantiation/Xpetra_Map.cpp.o
              CMakeFiles/xpetra.dir/Utils/ExplicitInstantiation/Xpetra_MapFacto
             ry.cpp.o CMakeFiles/xpetra.dir/Utils/ExplicitInstantiation/Xpetra_
             TpetraCrsGraph.cpp.o CMakeFiles/xpetra.dir/Utils/ExplicitInstantia
             tion/Xpetra_TpetraExport.cpp.o CMakeFiles/xpetra.dir/Utils/Explici
             tInstantiation/Xpetra_TpetraImport.cpp.o CMakeFiles/xpetra.dir/Uti
             ls/ExplicitInstantiation/Xpetra_TpetraMap.cpp.o CMakeFiles/xpetra.
             dir/Utils/ExplicitInstantiation/Xpetra_TpetraBlockCrsMatrix.cpp.o 
             CMakeFiles/xpetra.dir/Utils/ExplicitInstantiation/Xpetra_TpetraCrs
             Matrix.cpp.o CMakeFiles/xpetra.dir/Utils/ExplicitInstantiation/Xpe
             tra_VectorFactory.cpp.o CMakeFiles/xpetra.dir/Utils/ExplicitInstan
             tiation/Xpetra_MultiVector.cpp.o CMakeFiles/xpetra.dir/Utils/Expli
             citInstantiation/Xpetra_MapExtractor.cpp.o CMakeFiles/xpetra.dir/U
             tils/ExplicitInstantiation/Xpetra_BlockedMultiVector.cpp.o CMakeFi
             les/xpetra.dir/Utils/ExplicitInstantiation/Xpetra_MultiVectorFacto
             ry.cpp.o CMakeFiles/xpetra.dir/Utils/ExplicitInstantiation/Xpetra_
             TpetraMultiVector.cpp.o CMakeFiles/xpetra.dir/Utils/ExplicitInstan
             tiation/Xpetra_TpetraVector.cpp.o CMakeFiles/xpetra.dir/Utils/Expl
             icitInstantiation/Xpetra_BlockedVector.cpp.o CMakeFiles/xpetra.dir
             /Platform/Xpetra_DefaultPlatform.cpp.o CMakeFiles/xpetra.dir/Utils
             /Xpetra_EpetraUtils.cpp.o CMakeFiles/xpetra.dir/Utils/Xpetra_Utils
             .cpp.o CMakeFiles/xpetra.dir/CrsGraph/Xpetra_EpetraCrsGraph.cpp.o 
             CMakeFiles/xpetra.dir/CrsMatrix/Xpetra_EpetraCrsMatrix.cpp.o CMake
             Files/xpetra.dir/Export/Xpetra_EpetraExport.cpp.o CMakeFiles/xpetr
             a.dir/Import/Xpetra_EpetraImport.cpp.o CMakeFiles/xpetra.dir/Map/X
             petra_EpetraMap.cpp.o CMakeFiles/xpetra.dir/Map/Xpetra_EpetraMapFa
             ctory.cpp.o CMakeFiles/xpetra.dir/MultiVector/Xpetra_EpetraIntMult
             iVector.cpp.o CMakeFiles/xpetra.dir/MultiVector/Xpetra_EpetraMulti
             Vector.cpp.o CMakeFiles/xpetra.dir/MultiVector/Xpetra_EpetraMultiV
             ectorFactory.cpp.o CMakeFiles/xpetra.dir/Vector/Xpetra_EpetraIntVe
             ctor.cpp.o CMakeFiles/xpetra.dir/Vector/Xpetra_EpetraVector.cpp.o 
             CMakeFiles/xpetra.dir/Vector/Xpetra_EpetraVectorFactory.cpp.o CMak
             eFiles/xpetra.dir/BlockedCrsMatrix/Xpetra_BlockReorderManager.cpp.
             o  -Wl,-rpath,/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/epet
             raext/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/triutils
             /src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/e
             xt:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/ino
             ut:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/src
             :/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/compa
             t:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/epetra/src:/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/tsqr/src:/tmp/ha
             nsen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6
             ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/remainder/src:/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/kokkoscomm/sr
             c:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/kokkosco
             mpat/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-ke
             rnels:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/algor
             ithms/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/c
             ontainers/src:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2ecc
             oo/lib:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/num
             erics/src:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykip
             qstlsm2/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil
             /lib:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/comm/
             src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/parame
             terlist/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4v
             qtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teucho
             s/parser/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuch
             os/core/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4v
             qtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos
             /core/src:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/
             lib:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             :::::::::::::::::::::::::::::::::::::: ../../epetraext/src/libepet
             raext.so.14.0 ../../triutils/src/libtriutils.so.14.0 ../../tpetra/
             core/ext/libtpetraext.so.14.0 ../../tpetra/core/inout/libtpetraino
             ut.so.14.0 ../../tpetra/core/src/libtpetra.so.14.0 ../../tpetra/co
             re/compat/libtpetraclassic.so.14.0 ../../epetra/src/libepetra.so.1
             4.0 ../../tpetra/tsqr/src/libkokkostsqr.so.14.0 ../../teuchos/rema
             inder/src/libteuchosremainder.so.14.0 ../../teuchos/kokkoscomm/src
             /libteuchoskokkoscomm.so.14.0 ../../teuchos/kokkoscompat/src/libte
             uchoskokkoscompat.so.14.0 ../../kokkos-kernels/libkokkoskernels.so
             .14.0 ../../kokkos/algorithms/src/libkokkosalgorithms.so.14.0 ../.
             ./kokkos/containers/src/libkokkoscontainers.so.14.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meti
             s-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo/lib/libmetis.so ../../teu
             chos/numerics/src/libteuchosnumerics.so.14.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
             ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/liblapack.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil/lib/libblis.so ..
             /../teuchos/comm/src/libteuchoscomm.so.14.0 ../../teuchos/paramete
             rlist/src/libteuchosparameterlist.so.14.0 ../../teuchos/parser/src
             /libteuchosparser.so.14.0 ../../teuchos/core/src/libteuchoscore.so
             .14.0 ../../kokkos/core/src/libkokkoscore.so.14.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-
             2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk/lib/libhwloc.so /usr/lib/x8
             6_64-linux-gnu/libdl.a /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwu
             wsllzlex3zpf/lib/libboost_filesystem-mt.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-
             3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_filesystem.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_gra
             ph-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/l
             ib/libboost_graph.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuws
             llzlex3zpf/lib/libboost_program_options.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-
             3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_program_options-mt.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libb
             oost_regex.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3
             zpf/lib/libboost_regex-mt.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzz
             uyznwuwsllzlex3zpf/lib/libboost_wserialization.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
             1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_serialization
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/li
             bboost_serialization-mt.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuy
             znwuwsllzlex3zpf/lib/libboost_wserialization-mt.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_b
             asic.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/li
             b/libboost_stacktrace_addr2line-mt.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yo
             kg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_basic-mt.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost
             _stacktrace_noop.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsl
             lzlex3zpf/lib/libboost_stacktrace_noop-mt.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.
             0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_backtra
             ce-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/l
             ib/libboost_stacktrace_addr2line.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg
             7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_backtrace.so /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_
             system-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3z
             pf/lib/libboost_system.so
     8816    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/xpetra/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -
             E cmake_symlink_library libxpetra.so.14.0 libxpetra.so.14 libxpetr
             a.so

     ...

     8833    [ 85%] Building CXX object packages/xpetra/sup/CMakeFiles/xpetra-s
             up.dir/Utils/Xpetra_IteratorOps.cpp.o
     8834    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/xpetra/sup && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpic++
              -Dxpetra_sup_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/sup/Matrix -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/xpetra/sup/StridedMap -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6ql
             mad6f/spack-src/packages/xpetra/sup/Utils -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spa
             ck-build-4vqtztf/packages/xpetra/sup -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-sr
             c/packages/xpetra/src/CrsGraph -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/xpetra/src/CrsMatrix -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/
             xpetra/src/BlockedCrsMatrix -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/package
             s/xpetra/src/DistObject -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xp
             etra/src/Export -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.
             0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/src
             /Headers -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/src/Import
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/src/Map -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-src/packages/xpetra/src/BlockedMap -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-src/packages/xpetra/src/MultiVector -I/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlma
             d6f/spack-src/packages/xpetra/src/BlockedMultiVector -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6
             qlmad6f/spack-src/packages/xpetra/src/BlockedVector -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-src/packages/xpetra/src/Operator -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-src/packages/xpetra/src/Platform -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack
             -src/packages/xpetra/src/RowGraph -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/p
             ackages/xpetra/src/RowMatrix -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packag
             es/xpetra/src/Utils -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra
             /src/Utils/ForwardDeclaration -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packa
             ges/xpetra/src/Vector -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pac
             kages/xpetra/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages
             /teuchos/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/
             core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/
             core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos/core/src -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-src/packages/kokkos/core/src/../../tpls/desul/inc
             lude -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/parser/src -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/parameterlist/src -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/comm/src -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/teuchos/numerics/src -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlm
             ad6f/spack-src/packages/teuchos/remainder/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-build-4vqtztf/packages/teuchos/remainder/src -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-build-4vqtztf/packages/teuchos/kokkoscompat/src -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/teuchos/kokkoscompat/src -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxj
             vx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/kokkoscomm/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/kokkoscomm/src -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/containers/
             src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos/containers/src 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/epetra/src -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/epetra/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-build-4vqtztf/packages/epetraext/src -I/tmp/hansen/spack-st
             age/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/s
             pack-src/packages/epetraext/src -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pac
             kages/epetraext/src/transform -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packa
             ges/epetraext/src/inout -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/ep
             etraext/src/coloring -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/epetr
             aext/src/model_evaluator -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/e
             petraext/src/block -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/epetrae
             xt/src/restrict -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.
             0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/
             triutils/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/triutils/src 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/tsqr/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-build-4vqtztf/packages/tpetra/tsqr/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/common -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx
             6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/batched -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/batched -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/blas 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxj
             vx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/graph -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxj
             vx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/src/impl -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/src/tp
             ls -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/u
             nit_test -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/ba
             tched/dense/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.
             0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-ker
             nels/batched/dense/impl -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/ko
             kkos-kernels/batched/dense/unit_test -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-sr
             c/packages/kokkos-kernels/batched/sparse/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/
             spack-src/packages/kokkos-kernels/batched/sparse/impl -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg
             6qlmad6f/spack-src/packages/kokkos-kernels/batched/sparse/unit_tes
             t -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/src 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/impl -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/eti -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/blas
             /eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/t
             pls -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph/im
             pl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph/et
             i -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels
             /graph/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/
             sparse/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/
             sparse/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels
             /sparse/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokk
             os-kernels/sparse/eti -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokk
             os-kernels/sparse/tpls -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pa
             ckages/kokkos/algorithms/src -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packag
             es/kokkos/algorithms/src -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/t
             petra/core/compat -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/tpetra/core/compat -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetr
             a/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/core/src
             /kokkos_refactor -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages
             /tpetra/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/co
             re/inout -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/
             core/inout -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/core/ext
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/ext
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzle
             x3zpf/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekh
             s5nidrbcsil/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2u
             zuuibqulkjy3f52ykipqstlsm2/include -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
             u6jdfu576q6osm4jnqsd3ngg4q2eccoo/include -march=skylake-avx512 -mt
             une=skylake-avx512  -O3 -DNDEBUG -std=c++17 -fPIC -MD -MT packages
             /xpetra/sup/CMakeFiles/xpetra-sup.dir/Utils/Xpetra_IteratorOps.cpp
             .o -MF CMakeFiles/xpetra-sup.dir/Utils/Xpetra_IteratorOps.cpp.o.d 
             -o CMakeFiles/xpetra-sup.dir/Utils/Xpetra_IteratorOps.cpp.o -c /tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/xpetra/sup/Utils/Xpetra_Iterato
             rOps.cpp
     8835    [ 86%] Building CXX object packages/xpetra/sup/CMakeFiles/xpetra-s
             up.dir/Utils/Xpetra_ThyraUtils.cpp.o
     8836    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/xpetra/sup && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpic++
              -Dxpetra_sup_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/sup/Matrix -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/xpetra/sup/StridedMap -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6ql
             mad6f/spack-src/packages/xpetra/sup/Utils -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spa
             ck-build-4vqtztf/packages/xpetra/sup -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-sr
             c/packages/xpetra/src/CrsGraph -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/xpetra/src/CrsMatrix -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/
             xpetra/src/BlockedCrsMatrix -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/package
             s/xpetra/src/DistObject -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xp
             etra/src/Export -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.
             0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/src
             /Headers -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/src/Import
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/src/Map -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-src/packages/xpetra/src/BlockedMap -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-src/packages/xpetra/src/MultiVector -I/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlma
             d6f/spack-src/packages/xpetra/src/BlockedMultiVector -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6
             qlmad6f/spack-src/packages/xpetra/src/BlockedVector -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-src/packages/xpetra/src/Operator -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-src/packages/xpetra/src/Platform -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack
             -src/packages/xpetra/src/RowGraph -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/p
             ackages/xpetra/src/RowMatrix -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packag
             es/xpetra/src/Utils -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra
             /src/Utils/ForwardDeclaration -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packa
             ges/xpetra/src/Vector -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pac
             kages/xpetra/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages
             /teuchos/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/
             core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/
             core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos/core/src -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-src/packages/kokkos/core/src/../../tpls/desul/inc
             lude -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/parser/src -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/parameterlist/src -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/comm/src -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/teuchos/numerics/src -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlm
             ad6f/spack-src/packages/teuchos/remainder/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-build-4vqtztf/packages/teuchos/remainder/src -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-build-4vqtztf/packages/teuchos/kokkoscompat/src -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/teuchos/kokkoscompat/src -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxj
             vx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/kokkoscomm/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/kokkoscomm/src -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/containers/
             src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos/containers/src 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/epetra/src -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/epetra/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-build-4vqtztf/packages/epetraext/src -I/tmp/hansen/spack-st
             age/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/s
             pack-src/packages/epetraext/src -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pac
             kages/epetraext/src/transform -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packa
             ges/epetraext/src/inout -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/ep
             etraext/src/coloring -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/epetr
             aext/src/model_evaluator -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/e
             petraext/src/block -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/epetrae
             xt/src/restrict -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.
             0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/
             triutils/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/triutils/src 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/tsqr/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-build-4vqtztf/packages/tpetra/tsqr/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/common -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx
             6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/batched -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/batched -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/blas 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxj
             vx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/graph -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxj
             vx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/src/impl -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/src/tp
             ls -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/u
             nit_test -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/ba
             tched/dense/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.
             0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-ker
             nels/batched/dense/impl -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/ko
             kkos-kernels/batched/dense/unit_test -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-sr
             c/packages/kokkos-kernels/batched/sparse/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/
             spack-src/packages/kokkos-kernels/batched/sparse/impl -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg
             6qlmad6f/spack-src/packages/kokkos-kernels/batched/sparse/unit_tes
             t -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/src 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/impl -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/eti -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/blas
             /eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/t
             pls -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph/im
             pl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph/et
             i -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels
             /graph/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/
             sparse/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/
             sparse/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels
             /sparse/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokk
             os-kernels/sparse/eti -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokk
             os-kernels/sparse/tpls -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pa
             ckages/kokkos/algorithms/src -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packag
             es/kokkos/algorithms/src -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/t
             petra/core/compat -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/tpetra/core/compat -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetr
             a/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/core/src
             /kokkos_refactor -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages
             /tpetra/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/co
             re/inout -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/
             core/inout -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/core/ext
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/ext
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzle
             x3zpf/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekh
             s5nidrbcsil/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2u
             zuuibqulkjy3f52ykipqstlsm2/include -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
             u6jdfu576q6osm4jnqsd3ngg4q2eccoo/include -march=skylake-avx512 -mt
             une=skylake-avx512  -O3 -DNDEBUG -std=c++17 -fPIC -MD -MT packages
             /xpetra/sup/CMakeFiles/xpetra-sup.dir/Utils/Xpetra_ThyraUtils.cpp.
             o -MF CMakeFiles/xpetra-sup.dir/Utils/Xpetra_ThyraUtils.cpp.o.d -o
              CMakeFiles/xpetra-sup.dir/Utils/Xpetra_ThyraUtils.cpp.o -c /tmp/h
             ansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx
             6ivg6qlmad6f/spack-src/packages/xpetra/sup/Utils/Xpetra_ThyraUtils
             .cpp
     8837    [ 86%] Building CXX object packages/xpetra/sup/CMakeFiles/xpetra-s
             up.dir/mac.cpp.o
     8838    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/xpetra/sup && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpic++
              -Dxpetra_sup_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/sup/Matrix -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/xpetra/sup/StridedMap -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6ql
             mad6f/spack-src/packages/xpetra/sup/Utils -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spa
             ck-build-4vqtztf/packages/xpetra/sup -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-sr
             c/packages/xpetra/src/CrsGraph -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pack
             ages/xpetra/src/CrsMatrix -I/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/
             xpetra/src/BlockedCrsMatrix -I/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/package
             s/xpetra/src/DistObject -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xp
             etra/src/Export -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.
             0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/src
             /Headers -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/src/Import
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/src/Map -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-src/packages/xpetra/src/BlockedMap -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-src/packages/xpetra/src/MultiVector -I/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlma
             d6f/spack-src/packages/xpetra/src/BlockedMultiVector -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6
             qlmad6f/spack-src/packages/xpetra/src/BlockedVector -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-src/packages/xpetra/src/Operator -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-src/packages/xpetra/src/Platform -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack
             -src/packages/xpetra/src/RowGraph -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/p
             ackages/xpetra/src/RowMatrix -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packag
             es/xpetra/src/Utils -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra
             /src/Utils/ForwardDeclaration -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packa
             ges/xpetra/src/Vector -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pac
             kages/xpetra/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages
             /teuchos/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/
             core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/
             core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos/core/src -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-src/packages/kokkos/core/src/../../tpls/desul/inc
             lude -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/parser/src -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/parameterlist/src -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/comm/src -I/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-src/packages/teuchos/numerics/src -I/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlm
             ad6f/spack-src/packages/teuchos/remainder/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-build-4vqtztf/packages/teuchos/remainder/src -I/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-build-4vqtztf/packages/teuchos/kokkoscompat/src -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/teuchos/kokkoscompat/src -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxj
             vx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/kokkoscomm/src
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-src/packages/teuchos/kokkoscomm/src -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/containers/
             src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos/containers/src 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/epetra/src -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-src/packages/epetra/src -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f
             /spack-build-4vqtztf/packages/epetraext/src -I/tmp/hansen/spack-st
             age/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/s
             pack-src/packages/epetraext/src -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/pac
             kages/epetraext/src/transform -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packa
             ges/epetraext/src/inout -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/ep
             etraext/src/coloring -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/epetr
             aext/src/model_evaluator -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/e
             petraext/src/block -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/epetrae
             xt/src/restrict -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.
             0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/
             triutils/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/triutils/src 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/tsqr/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-build-4vqtztf/packages/tpetra/tsqr/src -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/common -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx
             6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/batched -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/batched -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/blas 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxj
             vx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/graph -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxj
             vx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/src -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/src/impl -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/src/tp
             ls -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/common/u
             nit_test -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/ba
             tched/dense/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.
             0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-ker
             nels/batched/dense/impl -I/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/ko
             kkos-kernels/batched/dense/unit_test -I/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-sr
             c/packages/kokkos-kernels/batched/sparse/src -I/tmp/hansen/spack-s
             tage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/
             spack-src/packages/kokkos-kernels/batched/sparse/impl -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg
             6qlmad6f/spack-src/packages/kokkos-kernels/batched/sparse/unit_tes
             t -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/src 
             -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbw
             oq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/impl -
             I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/eti -I/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels/blas
             /eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/blas/t
             pls -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph/s
             rc -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph/im
             pl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/graph/et
             i -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkx
             bwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-kernels
             /graph/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/
             sparse/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels/
             sparse/impl -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokkos-kernels
             /sparse/eti -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokk
             os-kernels/sparse/eti -I/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/kokk
             os-kernels/sparse/tpls -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pa
             ckages/kokkos/algorithms/src -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packag
             es/kokkos/algorithms/src -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/t
             petra/core/compat -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/tpetra/core/compat -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetr
             a/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/core/src
             /kokkos_refactor -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages
             /tpetra/core/src -I/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/co
             re/inout -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/
             core/inout -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-src/packages/tpetra/core/ext
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/ext
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzle
             x3zpf/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekh
             s5nidrbcsil/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2u
             zuuibqulkjy3f52ykipqstlsm2/include -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
             u6jdfu576q6osm4jnqsd3ngg4q2eccoo/include -march=skylake-avx512 -mt
             une=skylake-avx512  -O3 -DNDEBUG -std=c++17 -fPIC -MD -MT packages
             /xpetra/sup/CMakeFiles/xpetra-sup.dir/mac.cpp.o -MF CMakeFiles/xpe
             tra-sup.dir/mac.cpp.o.d -o CMakeFiles/xpetra-sup.dir/mac.cpp.o -c 
             /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq
             3mxjvx6ivg6qlmad6f/spack-src/packages/xpetra/sup/mac.cpp
  >> 8839    make[2]: *** [packages/amesos2/src/CMakeFiles/amesos2.dir/build.ma
             ke:359: packages/amesos2/src/CMakeFiles/amesos2.dir/Amesos2_STRUMP
             ACK.cpp.o] Error 1
     8840    make[2]: *** Waiting for unfinished jobs....
     8841    [ 86%] Linking CXX shared library libxpetra-sup.so
     8842    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/xpetra/sup && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -
             E cmake_link_script CMakeFiles/xpetra-sup.dir/link.txt --verbose=1
     8843    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpic+
             + -fPIC  -march=skylake-avx512 -mtune=skylake-avx512  -O3 -DNDEBUG
              -shared -Wl,-soname,libxpetra-sup.so.14 -o libxpetra-sup.so.14.0 
             "CMakeFiles/xpetra-sup.dir/Utils/ExplicitInstantiation/Xpetra_Stri
             dedMap.cpp.o" "CMakeFiles/xpetra-sup.dir/Utils/ExplicitInstantiati
             on/Xpetra_StridedMapFactory.cpp.o" "CMakeFiles/xpetra-sup.dir/Util
             s/ExplicitInstantiation/Xpetra_CrsMatrixWrap.cpp.o" "CMakeFiles/xp
             etra-sup.dir/Matrix/Xpetra_MatrixFactory.cpp.o" "CMakeFiles/xpetra
             -sup.dir/Utils/Xpetra_IteratorOps.cpp.o" "CMakeFiles/xpetra-sup.di
             r/Utils/Xpetra_ThyraUtils.cpp.o" "CMakeFiles/xpetra-sup.dir/mac.cp
             p.o"  -Wl,-rpath,/tmp/hansen/spack-stage/spack-stage-trilinos-14.0
             .0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/x
             petra/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/epetraex
             t/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/triutils/src
             :/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwo
             q3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/ext:/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/inout:/
             tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3
             mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/src:/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-build-4vqtztf/packages/tpetra/core/compat:/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/epetra/src:/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-build-4vqtztf/packages/tpetra/tsqr/src:/tmp/hansen
             /spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6
             qlmad6f/spack-build-4vqtztf/packages/teuchos/remainder/src:/tmp/ha
             nsen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6
             ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/kokkoscomm/src:/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/kokkoscompat
             /src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/numer
             ics/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtzt
             fdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/co
             mm/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/par
             ameterlist/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teu
             chos/parser/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.
             0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/te
             uchos/core/src:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex
             3zpf/lib:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos-ke
             rnels:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/algor
             ithms/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqt
             ztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/c
             ontainers/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-
             4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/kokk
             os/core/src:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo
             /lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstls
             m2/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil/lib:
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::: ../src/libxpetra.so.14.0
              ../../epetraext/src/libepetraext.so.14.0 ../../triutils/src/libtr
             iutils.so.14.0 ../../tpetra/core/ext/libtpetraext.so.14.0 ../../tp
             etra/core/inout/libtpetrainout.so.14.0 ../../tpetra/core/src/libtp
             etra.so.14.0 ../../tpetra/core/compat/libtpetraclassic.so.14.0 ../
             ../epetra/src/libepetra.so.14.0 ../../tpetra/tsqr/src/libkokkostsq
             r.so.14.0 ../../teuchos/remainder/src/libteuchosremainder.so.14.0 
             ../../teuchos/kokkoscomm/src/libteuchoskokkoscomm.so.14.0 ../../te
             uchos/kokkoscompat/src/libteuchoskokkoscompat.so.14.0 ../../teucho
             s/numerics/src/libteuchosnumerics.so.14.0 ../../teuchos/comm/src/l
             ibteuchoscomm.so.14.0 ../../teuchos/parameterlist/src/libteuchospa
             rameterlist.so.14.0 ../../teuchos/parser/src/libteuchosparser.so.1
             4.0 ../../teuchos/core/src/libteuchoscore.so.14.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
             1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_filesystem-mt
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/li
             bboost_filesystem.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuws
             llzlex3zpf/lib/libboost_graph-mt.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg
             7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_graph.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_program_options
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/li
             bboost_program_options-mt.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzz
             uyznwuwsllzlex3zpf/lib/libboost_regex.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c
             5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_regex-mt.so /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_wserial
             ization.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
             /lib/libboost_serialization.so /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3m
             zzuyznwuwsllzlex3zpf/lib/libboost_serialization-mt.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bo
             ost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_wserializ
             ation-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zp
             f/lib/libboost_stacktrace_basic.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7
             rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_addr2line-mt.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboos
             t_stacktrace_basic-mt.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyzn
             wuwsllzlex3zpf/lib/libboost_stacktrace_noop.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
             3.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_noop-
             mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/
             libboost_stacktrace_backtrace-mt.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg
             7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_addr2line.so /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_
             stacktrace_backtrace.so /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznw
             uwsllzlex3zpf/lib/libboost_system-mt.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5
             yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_system.so ../../kokkos-
             kernels/libkokkoskernels.so.14.0 ../../kokkos/algorithms/src/libko
             kkosalgorithms.so.14.0 ../../kokkos/containers/src/libkokkoscontai
             ners.so.14.0 ../../kokkos/core/src/libkokkoscore.so.14.0 /usr/lib/
             x86_64-linux-gnu/libdl.a /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2b
             wtil6vhxw24sk/lib/libhwloc.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm
             4jnqsd3ngg4q2eccoo/lib/libmetis.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-
             alep2uzuuibqulkjy3f52ykipqstlsm2/lib/liblapack.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdbli
             s-4.1-4mcljux4s2u3perm3iekhs5nidrbcsil/lib/libblis.so
     8844    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/xpetra/sup && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -
             E cmake_symlink_library libxpetra-sup.so.14.0 libxpetra-sup.so.14 
             libxpetra-sup.so
     8845    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             '

     ...

     9295    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/ml/src && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E cm
             ake_link_script CMakeFiles/ml.dir/link.txt --verbose=1
     9296    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpic+
             + -fPIC  -march=skylake-avx512 -mtune=skylake-avx512  -O3 -DNDEBUG
              -shared -Wl,-soname,libml.so.14 -o libml.so.14.0 CMakeFiles/ml.di
             r/Coarsen/ml_agg_uncoupled.c.o CMakeFiles/ml.dir/Coarsen/ml_amg.c.
             o CMakeFiles/ml.dir/Coarsen/ml_agg_coupled.c.o CMakeFiles/ml.dir/C
             oarsen/ml_amg_genP.c.o CMakeFiles/ml.dir/Coarsen/ml_check.c.o CMak
             eFiles/ml.dir/Coarsen/ml_agg_dd.c.o CMakeFiles/ml.dir/Coarsen/ml_a
             gg_genP.c.o CMakeFiles/ml.dir/Coarsen/ml_agg_min_energy.cpp.o CMak
             eFiles/ml.dir/Coarsen/ml_amg_MIS.c.o CMakeFiles/ml.dir/Coarsen/ml_
             agg_MIS.c.o CMakeFiles/ml.dir/Coarsen/ml_agg_METIS.c.o CMakeFiles/
             ml.dir/Coarsen/ml_agg_user.c.o CMakeFiles/ml.dir/Coarsen/ml_agg_VB
             METIS.c.o CMakeFiles/ml.dir/Coarsen/ml_agg_Zoltan.c.o CMakeFiles/m
             l.dir/Coarsen/ml_agg_ParMETIS.c.o CMakeFiles/ml.dir/Coarsen/ml_agg
             regate.c.o CMakeFiles/ml.dir/Coarsen/ml_ggraph.c.o CMakeFiles/ml.d
             ir/Coarsen/ml_agg_reitzinger.c.o CMakeFiles/ml.dir/Coarsen/ml_qr_f
             ix.cpp.o CMakeFiles/ml.dir/FEGrid/ml_gridagx.c.o CMakeFiles/ml.dir
             /FEGrid/ml_pde.c.o CMakeFiles/ml.dir/FEGrid/ml_bdrypts.c.o CMakeFi
             les/ml.dir/FEGrid/ml_grid.c.o CMakeFiles/ml.dir/FEGrid/ml_gridfunc
             .c.o CMakeFiles/ml.dir/FEGrid/ml_setup.c.o CMakeFiles/ml.dir/FEGri
             d/ml_elementagx.c.o CMakeFiles/ml.dir/FEGrid/ml_get_basis.c.o CMak
             eFiles/ml.dir/FEGrid/ml_mapper.c.o CMakeFiles/ml.dir/Main/ml_struc
             t.c.o CMakeFiles/ml.dir/Main/driver.c.o CMakeFiles/ml.dir/Main/mli
             _solver.c.o CMakeFiles/ml.dir/Main/ml_seg_precond.c.o CMakeFiles/m
             l.dir/Main/ml_ggb.c.o CMakeFiles/ml.dir/Comm/ml_comm.c.o CMakeFile
             s/ml.dir/Comm/ml_comminfoagx.c.o CMakeFiles/ml.dir/Comm/ml_comminf
             oop.c.o CMakeFiles/ml.dir/Comm/ml_exch_row.c.o CMakeFiles/ml.dir/S
             moother/ml_csolve.c.o CMakeFiles/ml.dir/Smoother/ml_smoother.c.o C
             MakeFiles/ml.dir/Smoother/ml_solver.c.o CMakeFiles/ml.dir/Smoother
             /ml_superlu.c.o CMakeFiles/ml.dir/Smoother/ml_xxt.c.o CMakeFiles/m
             l.dir/Smoother/ml_xyt.c.o CMakeFiles/ml.dir/Krylov/ml_bicgstabl.c.
             o CMakeFiles/ml.dir/Krylov/ml_cg.c.o CMakeFiles/ml.dir/Krylov/ml_g
             mres.c.o CMakeFiles/ml.dir/Krylov/ml_krylov.c.o CMakeFiles/ml.dir/
             Operator/ml_matmat_mult.c.o CMakeFiles/ml.dir/Operator/ml_operator
             agx.c.o CMakeFiles/ml.dir/Operator/ml_operator_blockmat.c.o CMakeF
             iles/ml.dir/Operator/ml_operator.c.o CMakeFiles/ml.dir/Operator/ml
             _op_utils.c.o CMakeFiles/ml.dir/Operator/ml_rap.c.o CMakeFiles/ml.
             dir/Operator/ml_mat_formats.c.o CMakeFiles/ml.dir/Operator/ml_rap_
             utils.c.o CMakeFiles/ml.dir/Utils/ml_rbm.c.o CMakeFiles/ml.dir/Uti
             ls/ml_aztec_utils.c.o CMakeFiles/ml.dir/Utils/ml_read_utils.c.o CM
             akeFiles/ml.dir/Utils/ml_twogrid_analysis.c.o CMakeFiles/ml.dir/Ut
             ils/ml_epetra_utils.cpp.o CMakeFiles/ml.dir/Utils/ml_utils.c.o CMa
             keFiles/ml.dir/Utils/ml_intlist.c.o CMakeFiles/ml.dir/Utils/ml_vec
             .c.o CMakeFiles/ml.dir/Utils/ml_memory.c.o CMakeFiles/ml.dir/Utils
             /ml_eigf2c.c.o CMakeFiles/ml.dir/Utils/ml_agg_info.c.o CMakeFiles/
             ml.dir/Utils/ml_viz_opendx.c.o CMakeFiles/ml.dir/Utils/ml_viz_xyz.
             c.o CMakeFiles/ml.dir/Utils/ml_viz_vtk.c.o CMakeFiles/ml.dir/Utils
             /ml_amesos.c.o CMakeFiles/ml.dir/Utils/ml_amesos_wrap.cpp.o CMakeF
             iles/ml.dir/Utils/ml_ifpack.c.o CMakeFiles/ml.dir/Utils/ml_ifpack_
             wrap.cpp.o CMakeFiles/ml.dir/Utils/ml_ifpack_epetra_wrap.cpp.o CMa
             keFiles/ml.dir/Utils/ml_self.c.o CMakeFiles/ml.dir/Utils/ml_self_w
             rap.cpp.o CMakeFiles/ml.dir/Utils/ml_MultiLevelPreconditioner.cpp.
             o CMakeFiles/ml.dir/Utils/ml_MultiLevelPreconditioner_Filtering.cp
             p.o CMakeFiles/ml.dir/Utils/ml_MultiLevelPreconditioner_NullSpace.
             cpp.o CMakeFiles/ml.dir/Utils/ml_MultiLevelPreconditioner_Defaults
             .cpp.o CMakeFiles/ml.dir/Utils/ml_MultiLevelPreconditioner_Smoothe
             rs.cpp.o CMakeFiles/ml.dir/Utils/ml_MultiLevelPreconditioner_Viz.c
             pp.o CMakeFiles/ml.dir/Utils/ml_MultiLevelPreconditioner_Adapt.cpp
             .o CMakeFiles/ml.dir/Utils/ml_MultiLevelPreconditioner_Analyze.cpp
             .o CMakeFiles/ml.dir/Utils/ml_MultiLevelPreconditioner_Test.cpp.o 
             CMakeFiles/ml.dir/Utils/ml_MultiLevelPreconditioner_Aux.cpp.o CMak
             eFiles/ml.dir/Utils/ml_MultiLevelPreconditioner_XML.cpp.o CMakeFil
             es/ml.dir/Utils/ml_anasazi.cpp.o CMakeFiles/ml.dir/Utils/ml_MultiL
             evelOperator.cpp.o CMakeFiles/ml.dir/Utils/ml_RowMatrix.cpp.o CMak
             eFiles/ml.dir/Utils/ml_DD_prec.cpp.o CMakeFiles/ml.dir/Utils/Epetr
             a_Multi_CrsMatrix.cpp.o CMakeFiles/ml.dir/Utils/ml_ValidateParamet
             ers.cpp.o CMakeFiles/ml.dir/RefMaxwell/ml_RefMaxwell_Utils.cpp.o C
             MakeFiles/ml.dir/RefMaxwell/ml_FaceMatrixFreePreconditioner.cpp.o 
             CMakeFiles/ml.dir/RefMaxwell/ml_EdgeMatrixFreePreconditioner.cpp.o
              CMakeFiles/ml.dir/RefMaxwell/ml_RefMaxwell_11_Operator.cpp.o CMak
             eFiles/ml.dir/RefMaxwell/ml_RefMaxwell.cpp.o CMakeFiles/ml.dir/Ref
             Maxwell/ml_GradDiv.cpp.o CMakeFiles/ml.dir/MatrixFree/ml_MatrixFre
             ePreconditioner.cpp.o CMakeFiles/ml.dir/MLAPI/MLAPI_Defaults.cpp.o
              CMakeFiles/ml.dir/MLAPI/MLAPI_Gallery.cpp.o CMakeFiles/ml.dir/MLA
             PI/MLAPI_InverseOperator.cpp.o CMakeFiles/ml.dir/MLAPI/MLAPI_LoadB
             alanceInverseOperator.cpp.o CMakeFiles/ml.dir/MLAPI/MLAPI_Operator
             _Utils.cpp.o CMakeFiles/ml.dir/MLAPI/MLAPI_Eig.cpp.o CMakeFiles/ml
             .dir/MLAPI/MLAPI_Krylov.cpp.o CMakeFiles/ml.dir/MLAPI/MLAPI_Worksp
             ace.cpp.o CMakeFiles/ml.dir/MLAPI/MLAPI_Expressions.cpp.o CMakeFil
             es/ml.dir/MLAPI/MLAPI_MultiVector_Utils.cpp.o CMakeFiles/ml.dir/ML
             API/MLAPI_BaseObject.cpp.o CMakeFiles/ml.dir/MLAPI/MLAPI_Aggregati
             on.cpp.o CMakeFiles/ml.dir/MLAPI/MLAPI_Error.cpp.o CMakeFiles/ml.d
             ir/MLAPI/MLAPI_DistributedMatrix.cpp.o CMakeFiles/ml.dir/MLAPI/MLA
             PI_SAMIS.cpp.o CMakeFiles/ml.dir/MLAPI/MLAPI_LinearCombinations.cp
             p.o CMakeFiles/ml.dir/LevelWrap/ml_LevelWrap.cpp.o  -Wl,-rpath,/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-build-4vqtztf/packages/zoltan/src:/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs/lib:/tmp/hansen/spack-st
             age/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/s
             pack-build-4vqtztf/packages/galeri/src-xpetra:/tmp/hansen/spack-st
             age/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/s
             pack-build-4vqtztf/packages/galeri/src-epetra:/tmp/hansen/spack-st
             age/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/s
             pack-build-4vqtztf/packages/xpetra/sup:/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-bu
             ild-4vqtztf/packages/xpetra/src:/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vq
             tztf/packages/tpetra/core/ext:/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtz
             tf/packages/tpetra/core/inout:/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtz
             tf/packages/tpetra/core/src:/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             /packages/tpetra/core/compat:/tmp/hansen/spack-stage/spack-stage-t
             rilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtzt
             f/packages/tpetra/tsqr/src:/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/
             packages/kokkos-kernels:/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pac
             kages/kokkos/algorithms/src:/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             /packages/kokkos/containers/src:/tmp/hansen/spack-stage/spack-stag
             e-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vq
             tztf/packages/ifpack/src:/tmp/hansen/spack-stage/spack-stage-trili
             nos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pa
             ckages/amesos/src:/projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-qbrhf2uhsb74yupapedpn7b
             3sznuidz5/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2ecc
             oo/lib:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztf
             dkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/common/auxi
             liarySoftware/SuiteSparse/src:/projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-scalapack-2.2.0-szs
             7xcf25uakh24fmcnt6uwy5jpxeau6/lib:/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4
             vqtztf/packages/aztecoo/src:/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             /packages/epetraext/src:/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pac
             kages/triutils/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages
             /epetra/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4v
             qtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teucho
             s/numerics/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teu
             chos/remainder/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14
             .0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages
             /teuchos/kokkoscomm/src:/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pac
             kages/teuchos/comm/src:/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/teuchos/kokkoscompat/src:/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtz
             tf/packages/teuchos/parameterlist/src:/tmp/hansen/spack-stage/spac
             k-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-bui
             ld-4vqtztf/packages/teuchos/parser/src:/projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.1
             1.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mc
             ljux4s2u3perm3iekhs5nidrbcsil/lib:/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4
             vqtztf/packages/teuchos/core/src:/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4v
             qtztf/packages/kokkos/core/src:/projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3m
             zzuyznwuwsllzlex3zpf/lib::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::: ../../zoltan/src/libzoltan.so.14.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs/lib/libz.so ../../galer
             i/src-xpetra/libgaleri-xpetra.so.14.0 ../../galeri/src-epetra/libg
             aleri-epetra.so.14.0 ../../xpetra/sup/libxpetra-sup.so.14.0 ../../
             xpetra/src/libxpetra.so.14.0 ../../tpetra/core/ext/libtpetraext.so
             .14.0 ../../tpetra/core/inout/libtpetrainout.so.14.0 ../../tpetra/
             core/src/libtpetra.so.14.0 ../../tpetra/core/compat/libtpetraclass
             ic.so.14.0 ../../tpetra/tsqr/src/libkokkostsqr.so.14.0 ../../kokko
             s-kernels/libkokkoskernels.so.14.0 ../../kokkos/algorithms/src/lib
             kokkosalgorithms.so.14.0 ../../kokkos/containers/src/libkokkoscont
             ainers.so.14.0 ../../ifpack/src/libifpack.so.14.0 ../../amesos/src
             /libamesos.so.14.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-qbrhf2uhsb74yupapedpn7
             b3sznuidz5/lib/libparmetis.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm
             4jnqsd3ngg4q2eccoo/lib/libmetis.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576
             q6osm4jnqsd3ngg4q2eccoo/lib/libmetis.so ../../common/auxiliarySoft
             ware/SuiteSparse/src/libtrilinosss.so.14.0 -lm /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-sc
             alapack-2.2.0-szs7xcf25uakh24fmcnt6uwy5jpxeau6/lib/libscalapack.so
              ../../aztecoo/src/libaztecoo.so.14.0 ../../epetraext/src/libepetr
             aext.so.14.0 ../../triutils/src/libtriutils.so.14.0 ../../epetra/s
             rc/libepetra.so.14.0 ../../teuchos/numerics/src/libteuchosnumerics
             .so.14.0 ../../teuchos/remainder/src/libteuchosremainder.so.14.0 .
             ./../teuchos/kokkoscomm/src/libteuchoskokkoscomm.so.14.0 ../../teu
             chos/comm/src/libteuchoscomm.so.14.0 ../../teuchos/kokkoscompat/sr
             c/libteuchoskokkoscompat.so.14.0 ../../teuchos/parameterlist/src/l
             ibteuchosparameterlist.so.14.0 ../../teuchos/parser/src/libteuchos
             parser.so.14.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f5
             2ykipqstlsm2/lib/liblapack.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3pe
             rm3iekhs5nidrbcsil/lib/libblis.so ../../teuchos/core/src/libteucho
             score.so.14.0 ../../kokkos/core/src/libkokkoscore.so.14.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk/lib/libhwloc.so /us
             r/lib/x86_64-linux-gnu/libdl.a /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3m
             zzuyznwuwsllzlex3zpf/lib/libboost_filesystem-mt.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_filesystem.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libb
             oost_graph-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzl
             ex3zpf/lib/libboost_graph.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzz
             uyznwuwsllzlex3zpf/lib/libboost_program_options.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_program_opti
             ons-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/
             lib/libboost_regex.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuw
             sllzlex3zpf/lib/libboost_regex-mt.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yok
             g7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_wserialization.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_seria
             lization.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zp
             f/lib/libboost_serialization-mt.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7
             rh3mzzuyznwuwsllzlex3zpf/lib/libboost_wserialization-mt.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stac
             ktrace_basic.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzle
             x3zpf/lib/libboost_stacktrace_addr2line-mt.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83
             .0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_basic-
             mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/
             libboost_stacktrace_noop.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzu
             yznwuwsllzlex3zpf/lib/libboost_stacktrace_noop-mt.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
             st-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace
             _backtrace-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzl
             ex3zpf/lib/libboost_stacktrace_addr2line.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0
             -3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_backtrac
             e.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/l
             ibboost_system-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuws
             llzlex3zpf/lib/libboost_system.so
     9297    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/ml/src && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E cm
             ake_symlink_library libml.so.14.0 libml.so.14 libml.so
     9298    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             '
     9299    [ 90%] Built target ml
     9300    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             '
  >> 9301    make[1]: *** [CMakeFiles/Makefile2:7965: packages/amesos2/src/CMak
             eFiles/amesos2.dir/all] Error 2
     9302    make[1]: *** Waiting for unfinished jobs....
     9303    [ 90%] Linking CXX executable perceptX
     9304    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/percept && /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E c
             make_link_script CMakeFiles/perceptX.dir/link.txt --verbose=1
     9305    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -O3 -DNDEBUG CMake
             Files/perceptX.dir/src/adapt/main/AdaptMain.cpp.o CMakeFiles/perce
             ptX.dir/src/adapt/main/MeshAdapt.cpp.o -o perceptX  -Wl,-rpath,/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-build-4vqtztf/packages/percept:/tmp/hansen/s
             pack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6ql
             mad6f/spack-build-4vqtztf/packages/stk/stk_io/stk_io/util:/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-build-4vqtztf/packages/stk/stk_io/stk_io:/tmp/han
             sen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6i
             vg6qlmad6f/spack-build-4vqtztf/packages/seacas/libraries/ioss/src/
             main:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdk
             xbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/librar
             ies/ioss/src/init:/tmp/hansen/spack-stage/spack-stage-trilinos-14.
             0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/
             seacas/libraries/ioss/src/transform:/tmp/hansen/spack-stage/spack-
             stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build
             -4vqtztf/packages/seacas/libraries/ioss/src/heartbeat:/tmp/hansen/
             spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6q
             lmad6f/spack-build-4vqtztf/packages/seacas/libraries/ioss/src/gen_
             struc:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/libra
             ries/ioss/src/text_mesh:/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pac
             kages/seacas/libraries/ioss/src/generated:/tmp/hansen/spack-stage/
             spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack
             -build-4vqtztf/packages/seacas/libraries/ioss/src/visualization:/t
             mp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3m
             xjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/libraries/ios
             s/src/cgns:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/
             libraries/ioss/src/pamgen:/tmp/hansen/spack-stage/spack-stage-tril
             inos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/p
             ackages/seacas/libraries/ioss/src/exodus:/tmp/hansen/spack-stage/s
             pack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-
             build-4vqtztf/packages/seacas/libraries/ioss/src:/tmp/hansen/spack
             -stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6
             f/spack-build-4vqtztf/packages/pamgen/src:/tmp/hansen/spack-stage/
             spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack
             -build-4vqtztf/packages/zoltan/src:/projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp
             3rghanen2hcellnm52zs/lib:/projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-y5z7jlihrzwn2oaqoqkh
             dkhen7lz4vxk/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/parmetis-4.0.3-qbrhf2uhsb74yupapedpn7b3
             sznuidz5/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2ecco
             o/lib:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/stk/stk_mesh
             /stk_mesh/base:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/stk
             /stk_topology/stk_topology:/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/
             packages/stk/stk_expreval/stk_expreval:/tmp/hansen/spack-stage/spa
             ck-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-bu
             ild-4vqtztf/packages/stk/stk_transfer/stk_transfer:/tmp/hansen/spa
             ck-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlma
             d6f/spack-build-4vqtztf/packages/stk/stk_search/stk_search:/tmp/ha
             nsen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6
             ivg6qlmad6f/spack-build-4vqtztf/packages/kokkos/simd/src:/tmp/hans
             en/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6iv
             g6qlmad6f/spack-build-4vqtztf/packages/stk/stk_math/stk_math:/tmp/
             hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjv
             x6ivg6qlmad6f/spack-build-4vqtztf/packages/stk/stk_util/stk_util/c
             ommand_line:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4v
             qtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/stk/st
             k_util/stk_util/diag:/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packag
             es/stk/stk_util/stk_util/registry:/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4
             vqtztf/packages/stk/stk_util/stk_util/environment:/tmp/hansen/spac
             k-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad
             6f/spack-build-4vqtztf/packages/stk/stk_util/stk_util/parallel:/tm
             p/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mx
             jvx6ivg6qlmad6f/spack-build-4vqtztf/packages/stk/stk_util/stk_util
             /util:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfd
             kxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/seacas/libra
             ries/aprepro_lib:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0
             .0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/s
             eacas/libraries/exodus:/projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2l
             dbwues2xpmu66n/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gf27t7zvosutzd
             7s3n4g6pdarl44v26i/lib:/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/kokkos-kernels:/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/kokkos/algorithms/src:/tmp/hansen/spack-stage/spack-stage-trilin
             os-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pac
             kages/kokkos/containers/src:/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             /packages/intrepid/src:/tmp/hansen/spack-stage/spack-stage-trilino
             s-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/pack
             ages/shards/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.
             0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/te
             uchos/remainder/src:/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/sacado/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4
             vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuch
             os/numerics/src:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f
             52ykipqstlsm2/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5nid
             rbcsil/lib:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vq
             tztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos
             /kokkoscomm/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.
             0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/te
             uchos/comm/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0
             -4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teu
             chos/kokkoscompat/src:/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packa
             ges/teuchos/parameterlist/src:/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtz
             tf/packages/teuchos/parser/src:/tmp/hansen/spack-stage/spack-stage
             -trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqt
             ztf/packages/teuchos/core/src:/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtz
             tf/packages/kokkos/core/src:/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzu
             yznwuwsllzlex3zpf/lib: libpercept.so.14.0 ../stk/stk_io/stk_io/uti
             l/libstk_io_util.so.14.0 ../stk/stk_io/stk_io/libstk_io.so.14.0 ..
             /seacas/libraries/ioss/src/main/libio_info_lib.so.14.0 ../seacas/l
             ibraries/ioss/src/init/libIonit.so.14.0 ../seacas/libraries/ioss/s
             rc/transform/libIotr.so.14.0 ../seacas/libraries/ioss/src/heartbea
             t/libIohb.so.14.0 ../seacas/libraries/ioss/src/gen_struc/libIogs.s
             o.14.0 ../seacas/libraries/ioss/src/text_mesh/libIotm.so.14.0 ../s
             eacas/libraries/ioss/src/generated/libIogn.so.14.0 ../seacas/libra
             ries/ioss/src/visualization/libIovs.so.14.0 ../seacas/libraries/io
             ss/src/cgns/libIocgns.so.14.0 ../seacas/libraries/ioss/src/pamgen/
             libIopg.so.14.0 ../seacas/libraries/ioss/src/exodus/libIoex.so.14.
             0 ../seacas/libraries/ioss/src/libIoss.so.14.0 ../pamgen/src/libpa
             mgen_extras.so.14.0 ../pamgen/src/libpamgen.so.14.0 ../zoltan/src/
             libzoltan.so.14.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm5
             2zs/lib/libz.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-y5z7jlihrzwn2oaqoqkhdkhen
             7lz4vxk/lib/libcgns.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-qbrhf2uhsb74yupape
             dpn7b3sznuidz5/lib/libparmetis.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q
             6osm4jnqsd3ngg4q2eccoo/lib/libmetis.so ../stk/stk_mesh/stk_mesh/ba
             se/libstk_mesh_base.so.14.0 ../stk/stk_topology/stk_topology/libst
             k_topology.so.14.0 ../stk/stk_expreval/stk_expreval/libstk_expreva
             l.so.14.0 ../stk/stk_transfer/stk_transfer/libstk_transfer_impl.so
             .14.0 ../stk/stk_search/stk_search/libstk_search.so.14.0 ../kokkos
             /simd/src/libkokkossimd.so.14.0 ../stk/stk_math/stk_math/libstk_ma
             th.so.14.0 ../stk/stk_util/stk_util/command_line/libstk_util_comma
             nd_line.so.14.0 ../stk/stk_util/stk_util/diag/libstk_util_diag.so.
             14.0 ../stk/stk_util/stk_util/registry/libstk_util_registry.so.14.
             0 ../stk/stk_util/stk_util/environment/libstk_util_env.so.14.0 ../
             stk/stk_util/stk_util/parallel/libstk_util_parallel.so.14.0 ../stk
             /stk_util/stk_util/util/libstk_util_util.so.14.0 ../seacas/librari
             es/aprepro_lib/libaprepro_lib.so.14.0 ../seacas/libraries/exodus/l
             ibexodus.so.14.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues
             2xpmu66n/lib/libnetcdf.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gf27t7z
             vosutzd7s3n4g6pdarl44v26i/lib/libpnetcdf.so ../kokkos-kernels/libk
             okkoskernels.so.14.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ng
             g4q2eccoo/lib/libmetis.so ../kokkos/algorithms/src/libkokkosalgori
             thms.so.14.0 ../kokkos/containers/src/libkokkoscontainers.so.14.0 
             ../intrepid/src/libintrepid.so.14.0 ../shards/src/libshards.so.14.
             0 ../teuchos/remainder/src/libteuchosremainder.so.14.0 ../sacado/s
             rc/libsacado.so.14.0 ../teuchos/numerics/src/libteuchosnumerics.so
             .14.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstl
             sm2/lib/liblapack.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3perm3iekhs5
             nidrbcsil/lib/libblis.so ../teuchos/kokkoscomm/src/libteuchoskokko
             scomm.so.14.0 ../teuchos/comm/src/libteuchoscomm.so.14.0 ../teucho
             s/kokkoscompat/src/libteuchoskokkoscompat.so.14.0 ../teuchos/param
             eterlist/src/libteuchosparameterlist.so.14.0 ../teuchos/parser/src
             /libteuchosparser.so.14.0 ../teuchos/core/src/libteuchoscore.so.14
             .0 ../kokkos/core/src/libkokkoscore.so.14.0 /usr/lib/x86_64-linux-
             gnu/libdl.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/hwloc-2.9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk
             /lib/libhwloc.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzl
             ex3zpf/lib/libboost_filesystem-mt.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yok
             g7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_filesystem.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bo
             ost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_graph-mt.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/lib
             boost_graph.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex
             3zpf/lib/libboost_program_options.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yok
             g7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_program_options-mt.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_r
             egex.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/li
             b/libboost_regex-mt.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwu
             wsllzlex3zpf/lib/libboost_wserialization.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0
             -3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_serialization.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost
             _serialization-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuws
             llzlex3zpf/lib/libboost_wserialization-mt.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.
             0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_basic.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libb
             oost_stacktrace_addr2line-mt.so /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3
             mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_basic-mt.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stack
             trace_noop.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3
             zpf/lib/libboost_stacktrace_noop-mt.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5y
             okg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_backtrace-mt.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/lib
             boost_stacktrace_addr2line.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mz
             zuyznwuwsllzlex3zpf/lib/libboost_stacktrace_backtrace.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_system
             -mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib
             /libboost_system.so
     9306    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             '
     9307    [ 90%] Built target perceptX

     ...

     9309    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/belos/src && /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
              cmake_link_script CMakeFiles/belos.dir/link.txt --verbose=1
     9310    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpic+
             + -fPIC  -march=skylake-avx512 -mtune=skylake-avx512  -O3 -DNDEBUG
              -shared -Wl,-soname,libbelos.so.14 -o libbelos.so.14.0 CMakeFiles
             /belos.dir/Belos_Details_EBelosSolverType.cpp.o CMakeFiles/belos.d
             ir/BelosTypes.cpp.o CMakeFiles/belos.dir/BelosVersion.cpp.o CMakeF
             iles/belos.dir/Belos_Details_registerLinearSolverFactory.cpp.o CMa
             keFiles/belos.dir/BelosSolverFactory.cpp.o CMakeFiles/belos.dir/Be
             los_Details_registerSolverFactory.cpp.o  -Wl,-rpath,/tmp/hansen/sp
             ack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlm
             ad6f/spack-build-4vqtztf/packages/xpetra/sup:/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/sp
             ack-build-4vqtztf/packages/xpetra/src:/tmp/hansen/spack-stage/spac
             k-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-bui
             ld-4vqtztf/packages/tpetra/core/ext:/tmp/hansen/spack-stage/spack-
             stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build
             -4vqtztf/packages/tpetra/core/inout:/tmp/hansen/spack-stage/spack-
             stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build
             -4vqtztf/packages/tpetra/core/src:/tmp/hansen/spack-stage/spack-st
             age-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4
             vqtztf/packages/tpetra/core/compat:/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-
             4vqtztf/packages/tpetra/tsqr/src:/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4v
             qtztf/packages/kokkos-kernels:/tmp/hansen/spack-stage/spack-stage-
             trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtz
             tf/packages/kokkos/algorithms/src:/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q
             6osm4jnqsd3ngg4q2eccoo/lib:/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/
             packages/kokkos/containers/src:/tmp/hansen/spack-stage/spack-stage
             -trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqt
             ztf/packages/epetraext/src:/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/
             packages/triutils/src:/tmp/hansen/spack-stage/spack-stage-trilinos
             -14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packa
             ges/aztecoo/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.
             0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/ep
             etra/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtz
             tfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teuchos/n
             umerics/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4v
             qtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/teucho
             s/remainder/src:/tmp/hansen/spack-stage/spack-stage-trilinos-14.0.
             0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/te
             uchos/kokkoscomm/src:/tmp/hansen/spack-stage/spack-stage-trilinos-
             14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packag
             es/teuchos/comm/src:/tmp/hansen/spack-stage/spack-stage-trilinos-1
             4.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/package
             s/teuchos/kokkoscompat/src:/tmp/hansen/spack-stage/spack-stage-tri
             linos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/
             packages/teuchos/parameterlist/src:/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-
             4vqtztf/packages/teuchos/parser/src:/tmp/hansen/spack-stage/spack-
             stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build
             -4vqtztf/packages/teuchos/core/src:/tmp/hansen/spack-stage/spack-s
             tage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-
             4vqtztf/packages/kokkos/core/src:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh
             3mzzuyznwuwsllzlex3zpf/lib:/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzu
             uibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mcljux4s2u3per
             m3iekhs5nidrbcsil/lib:::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             :::::::::: ../../xpetra/sup/libxpetra-sup.so.14.0 ../../xpetra/src
             /libxpetra.so.14.0 ../../tpetra/core/ext/libtpetraext.so.14.0 ../.
             ./tpetra/core/inout/libtpetrainout.so.14.0 ../../tpetra/core/src/l
             ibtpetra.so.14.0 ../../tpetra/core/compat/libtpetraclassic.so.14.0
              ../../tpetra/tsqr/src/libkokkostsqr.so.14.0 ../../kokkos-kernels/
             libkokkoskernels.so.14.0 ../../kokkos/algorithms/src/libkokkosalgo
             rithms.so.14.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2ec
             coo/lib/libmetis.so ../../kokkos/containers/src/libkokkoscontainer
             s.so.14.0 ../../epetraext/src/libepetraext.so.14.0 ../../triutils/
             src/libtriutils.so.14.0 ../../aztecoo/src/libaztecoo.so.14.0 ../..
             /epetra/src/libepetra.so.14.0 ../../teuchos/numerics/src/libteucho
             snumerics.so.14.0 ../../teuchos/remainder/src/libteuchosremainder.
             so.14.0 ../../teuchos/kokkoscomm/src/libteuchoskokkoscomm.so.14.0 
             ../../teuchos/comm/src/libteuchoscomm.so.14.0 ../../teuchos/kokkos
             compat/src/libteuchoskokkoscompat.so.14.0 ../../teuchos/parameterl
             ist/src/libteuchosparameterlist.so.14.0 ../../teuchos/parser/src/l
             ibteuchosparser.so.14.0 ../../teuchos/core/src/libteuchoscore.so.1
             4.0 ../../kokkos/core/src/libkokkoscore.so.14.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.
             9.1-mdqyp2n63bntba2qi2bwtil6vhxw24sk/lib/libhwloc.so /usr/lib/x86_
             64-linux-gnu/libdl.a /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuws
             llzlex3zpf/lib/libboost_filesystem-mt.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c
             5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_filesystem.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_graph
             -mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib
             /libboost_graph.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsll
             zlex3zpf/lib/libboost_program_options.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c
             5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_program_options-mt.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboo
             st_regex.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zp
             f/lib/libboost_regex-mt.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuy
             znwuwsllzlex3zpf/lib/libboost_wserialization.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_serialization.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libb
             oost_serialization-mt.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyzn
             wuwsllzlex3zpf/lib/libboost_wserialization-mt.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
             .83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_bas
             ic.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/
             libboost_stacktrace_addr2line-mt.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg
             7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_basic-mt.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_s
             tacktrace_noop.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllz
             lex3zpf/lib/libboost_stacktrace_noop-mt.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-
             3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_backtrace
             -mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib
             /libboost_stacktrace_addr2line.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7r
             h3mzzuyznwuwsllzlex3zpf/lib/libboost_stacktrace_backtrace.so /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf/lib/libboost_sy
             stem-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
             /lib/libboost_system.so /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuib
             qulkjy3f52ykipqstlsm2/lib/liblapack.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-4mclj
             ux4s2u3perm3iekhs5nidrbcsil/lib/libblis.so
     9311    cd /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxb
             woq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf/packages/belos/src && /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
              cmake_symlink_library libbelos.so.14.0 libbelos.so.14 libbelos.so
     9312    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             '
     9313    [ 90%] Built target belos
     9314    make[1]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-4vqtztf
             '
  >> 9315    make: *** [Makefile:169: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f/spack-build-out.txt

==> Warning: Skipping build of platoengine-develop-nahpnzvulxyd2qhx63soxva46jocfvys since trilinos-14.0.0-4vqtztfdkxbwoq3mxjvx6ivg6qlmad6f failed
==> Warning: Skipping build of platoanalyze-develop-sdlv5mlz3yambh67doximoc3x6wmhczg since platoengine-develop-nahpnzvulxyd2qhx63soxva46jocfvys failed
==> Error: platoanalyze-develop-sdlv5mlz3yambh67doximoc3x6wmhczg: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-nahpnzv

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-nahpnzv
Failed to change working directory to "/projects/NT_Morph/engine/spack-build-nahpnzv" : No such file or directory

Test location is /projects/NT_Morph/analyze/spack-build-sdlv5ml

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-sdlv5ml
Failed to change working directory to "/projects/NT_Morph/analyze/spack-build-sdlv5ml" : No such file or directory
cp: cannot stat '/projects/NT_Morph/engine/spack-build-nahpnzv/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/projects/NT_Morph/analyze/spack-build-sdlv5ml/Testing/Temporary/LastTest.log': No such file or directory
Building CUDA Plato!
==> Adding platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^cuda@11.8 ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^cuda@11.8 ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   fmc2vlv  platoanalyze@develop%gcc@11.4.0+amgx+cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   nnvtwvs      ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools patches=4e9ea3f threads=none arch=linux-ubuntu22.04-cascadelake
 -   4gp2mwf          ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  alep2uz          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   2u5uxez      ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
 -   4f5om4z          ^openmpi@4.1.6%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  ibosxtc              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  angyb47                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
[+]  c2zgvar                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ftrzsix                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4ee2q6m              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  izfyat2                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  y5tkebw                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cskwdeg                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  mrn3ci7                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rkvzxom              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  vr4eugi                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   5sjmobu              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  dzgr3sh                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6bbl3aj      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  zvucj22      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  d3ffha5          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  2q4ldyx              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ovybaif          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ntetlzg          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ditu6v5      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3rwmu55          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  43urn4r              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  gkbkzvl      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ev77m7t      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   df72252      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  zabzc5g          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   azslp4s          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   szwlhps              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ljiuhpv          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  tbdn3hd              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vf3nrf3                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6fod3w          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   szwbrp2          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  v7xsgnk              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  26f4n3s                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  m355xsp              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  sjsv6fp                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  dby275s              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  35diovv              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  kzixcwz                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  l3gyftl                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  2jv3ioy              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3hpn5h2      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  g2u76wx          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tfaf7zc              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xlcqgov          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6nc4rmw              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vku65h3                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pv5d4uh          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3bzafcq          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qomvdr7              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  b7xp56n                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  rror2o3          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  ulwt4cg          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  tsrdtcy          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  zyuulhw          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  d45kc52          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  x445t6p          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xzqtcht          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jzsfpfo          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   5hp6sx2      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos+strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   z2nz2ii          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   huibols              ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   5u25xiz          ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  f7ewj24              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2nxa5kc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dp6frq4          ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2byojqb          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  u6jdfu5          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   2vyzqww          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  mwkzbtx              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  srtgw3f                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  mtbmf3k                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  atc5zd6              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  nt5qsuq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   6nhlpiu          ^netlib-scalapack@2.2.0%gcc@11.4.0~ipo~pic+shared build_system=cmake build_type=Release generator=make patches=072b006,1c9ce5f,244a9aa arch=linux-ubuntu22.04-cascadelake
 -   ss6g4jh          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rs2rpcl              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  emkfssk                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jm4pp4w          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   gbdljw2          ^strumpack@7.2.0%gcc@11.4.0+butterflypack+c_interface~count_flops~cuda~ipo~magma+mpi+openmp+parmetis~rocm~scotch+shared+slate~task_timers+zfp build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   4r6jxri              ^butterflypack@2.4.0%gcc@11.4.0~ipo+openmp+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   rzcolw5                  ^arpack-ng@3.9.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xxoivxp                  ^sed@4.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uhn7ex7              ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=openmp arch=linux-ubuntu22.04-cascadelake
 -   xhs2hkq              ^slate@2023.08.25%gcc@11.4.0~cuda~ipo+mpi+openmp~rocm+shared~sycl build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   q7moohc                  ^blaspp@2023.08.25%gcc@11.4.0~cuda~ipo+openmp~rocm+shared~sycl build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   q357f4c                  ^lapackpp@2023.08.25%gcc@11.4.0~cuda~ipo~rocm+shared~sycl build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  qy2annx              ^zfp@1.0.0%gcc@11.4.0~aligned~c~cuda~daz~fasthash~fortran~ipo~openmp~profile~python+shared~strided~tight-error~twoway+utilities bsws=64 build_system=cmake build_type=Release generator=make round=never arch=linux-ubuntu22.04-cascadelake
[+]  badqdrb          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-ntetlzgjrkrtfzzgtp45pwgbjufrjtrg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-v7xsgnkrn7dnrm6bcuvhzqjendquu6es
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-atc5zd6h7ymydf3meuxuo7jx4kkzex3g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-6bbl3ajwmnqu47gd7y5qzddayv7xufbl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-zabzc5gymjo57z3fhg4vpyjiqtkuombm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zfp-1.0.0-qy2annx7l4jomv2vskryk3yuuuwlwfnn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ulwt4cgvelshqtr5e3sgkeoh5zmqwr4d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-tsrdtcyegjdaqnwemxk7xylptuiztcpz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-mtbmf3koxy7mogww2khxacctgdkm4hk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-uhn7ex7mgqhh74yndskkpruno2sfapzv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-ibosxtcgdpkir7iarqlw5ra7tugj4gv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sed-4.9-xxoivxpaslyvewisq4p7ry5fpotpmqow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-b7xp56njv7dzizlby35yirqemsmqhsyu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-dzgr3shpkafdcbkxe2ek5nghq2tkyicb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-tbdn3hddqumwfsgavsjltrrmeimehkt7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-d3ffha523fm7xialyhm6flmc6hnrbe7v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-mwkzbtx4fq7iw2ubjzgcmhzoaudp5uth
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3rwmu55mk5iku3mtjuevkuyh6laf54si
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-x445t6pp3zdroymzqn7bhx6czgp5ayey
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-qomvdr7fl3ms6kfpoblcnj475noggjoc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a
==> Installing cuda-11.8.0-ditu6v5mpecjyctstcqzywnzaphrlgca [48/88]
==> No binary for cuda-11.8.0-ditu6v5mpecjyctstcqzywnzaphrlgca found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-ditu6v5mpecjyctstcqzywnzaphrlgca
  Stage: 2m 31.58s.  Install: 1m 41.33s.  Post-install: 7.36s.  Total: 4m 20.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-ditu6v5mpecjyctstcqzywnzaphrlgca
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-rkvzxomugsub3nda4ceqcqwdv57vwuhf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-3bzafcqm5kswfkh6myolcn2gkhbj5qq4
==> Installing aocl-utils-4.1-4gp2mwfwnvocmwgnx3imcwbtjlggumlt [52/88]
==> No binary for aocl-utils-4.1-4gp2mwfwnvocmwgnx3imcwbtjlggumlt found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2f271f5eef07da366dae421af3c89286ebb6239047a31a46451758d4a06bc85.tar.gz
==> No patches needed for aocl-utils
==> aocl-utils: Executing phase: 'cmake'
==> aocl-utils: Executing phase: 'build'
==> aocl-utils: Executing phase: 'install'
==> aocl-utils: Successfully installed aocl-utils-4.1-4gp2mwfwnvocmwgnx3imcwbtjlggumlt
  Stage: 0.22s.  Cmake: 0.62s.  Build: 0.52s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/aocl-utils-4.1-4gp2mwfwnvocmwgnx3imcwbtjlggumlt
==> Installing blaspp-2023.08.25-q7moohchrfkrt6zieu3lcddiofpux3ng [53/88]
==> No binary for blaspp-2023.08.25-q7moohchrfkrt6zieu3lcddiofpux3ng found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1d/1d9c7227a6d8776944aa866592142b7b51c6e4ba5529d168eb8ae2b329c47401.tar.gz
==> No patches needed for blaspp
==> blaspp: Executing phase: 'cmake'
==> blaspp: Executing phase: 'build'
==> blaspp: Executing phase: 'install'
==> blaspp: Successfully installed blaspp-2023.08.25-q7moohchrfkrt6zieu3lcddiofpux3ng
  Stage: 0.05s.  Cmake: 3.43s.  Build: 2.61s.  Install: 0.16s.  Post-install: 0.04s.  Total: 6.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/blaspp-2023.08.25-q7moohchrfkrt6zieu3lcddiofpux3ng
==> Installing kokkos-nvcc-wrapper-4.1.00-dp6frq43gw7iqe5i3xz3rupwevtfvnqb [54/88]
==> No binary for kokkos-nvcc-wrapper-4.1.00-dp6frq43gw7iqe5i3xz3rupwevtfvnqb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-dp6frq43gw7iqe5i3xz3rupwevtfvnqb
  Stage: 0.60s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-dp6frq43gw7iqe5i3xz3rupwevtfvnqb
==> Installing hwloc-2.9.1-5u25xiz6efgojkmfxob6t6w5dtafnjrd [55/88]
==> No binary for hwloc-2.9.1-5u25xiz6efgojkmfxob6t6w5dtafnjrd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-5u25xiz6efgojkmfxob6t6w5dtafnjrd
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 24.19s.  Build: 6.19s.  Install: 1.43s.  Post-install: 0.10s.  Total: 32.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-5u25xiz6efgojkmfxob6t6w5dtafnjrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-3hpn5h2txaev4kg34gb7nutif3dfzjea
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-izfyat236usigdnvk5f2gsclit3xip2e
==> Installing pmix-5.0.1-5sjmobu5a45qat42uzbvep6mmc5mwlxf [58/88]
==> No binary for pmix-5.0.1-5sjmobu5a45qat42uzbvep6mmc5mwlxf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-5sjmobu5a45qat42uzbvep6mmc5mwlxf
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 38.00s.  Build: 1m 5.61s.  Install: 6.64s.  Post-install: 0.10s.  Total: 1m 51.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-5sjmobu5a45qat42uzbvep6mmc5mwlxf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-sjsv6fp45dxvjqftndvjik37nhkveozj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-kzixcwzje62hnh7hv7g63hskowimec4w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-2jv3ioybqjuvrsqxj5g2d5t2553sw3pp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-gkbkzvlotjj7vyio473kigg5mzlomcjj
==> Installing amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6 [63/88]
==> No binary for amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6 found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/8a/8aed69c60d11cc17e058cabcb8a931cee4f343064ade3e73d3392b7214624b61.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/amdlibflame/supermat.patch
==> amdlibflame: Executing phase: 'autoreconf'
==> amdlibflame: Executing phase: 'configure'
==> amdlibflame: Executing phase: 'build'
==> amdlibflame: Executing phase: 'install'
==> amdlibflame: Successfully installed amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6
  Stage: 1.55s.  Autoreconf: 0.00s.  Configure: 22.87s.  Build: 1m 35.62s.  Install: 0.88s.  Post-install: 0.11s.  Total: 2m 1.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-dby275ssi6dy5rcgi27krp5gpfrnc4th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-4ee2q6mu53v2shxm6t5q5gpv5tvohtyj
==> Installing lapackpp-2023.08.25-q357f4cpvviwndwxnrmhrltfp4twxwx3 [66/88]
==> No binary for lapackpp-2023.08.25-q357f4cpvviwndwxnrmhrltfp4twxwx3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9e/9effdd616a4a183a9b37c2ad33c85ddd3d6071b183e8c35e02243fbaa7333d4d.tar.gz
==> No patches needed for lapackpp
==> lapackpp: Executing phase: 'cmake'
==> Error: ProcessError: Command exited with status 1:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake' '-G' 'Unix Makefiles' '-DCMAKE_INSTALL_PREFIX:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lapackpp-2023.08.25-q357f4cpvviwndwxnrmhrltfp4twxwx3' '-DCMAKE_BUILD_TYPE:STRING=Release' '-DCMAKE_INTERPROCEDURAL_OPTIMIZATION:BOOL=OFF' '-DCMAKE_VERBOSE_MAKEFILE:BOOL=ON' '-DCMAKE_INSTALL_RPATH_USE_LINK_PATH:BOOL=ON' '-DCMAKE_INSTALL_RPATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lapackpp-2023.08.25-q357f4cpvviwndwxnrmhrltfp4twxwx3/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lapackpp-2023.08.25-q357f4cpvviwndwxnrmhrltfp4twxwx3/lib64;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/blaspp-2023.08.25-q7moohchrfkrt6zieu3lcddiofpux3ng/lib' '-DCMAKE_PREFIX_PATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/blaspp-2023.08.25-q7moohchrfkrt6zieu3lcddiofpux3ng;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al' '-DBUILD_SHARED_LIBS=True' '-Dbuild_tests=False' '-DLAPACK_LIBRARIES=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib/libflame.so' '-Dgpu_backend=none' '/tmp/hansen/spack-stage/spack-stage-lapackpp-2023.08.25-q357f4cpvviwndwxnrmhrltfp4twxwx3/spack-src'

1 error found in build log:
     21    -- Found OpenMP: TRUE (found version "4.5")
     22       Found BLAS++: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
           4-cascadelake/gcc-11.4.0/blaspp-2023.08.25-q7moohchrfkrt6zieu3lcddio
           fpux3ng/lib/cmake/blaspp
     23    
     24    -- Looking for LAPACK libraries and options
     25       /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
           gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib/libf
           lame.so  no (didn't link: routine not found)
     26       LAPACK library not found.
  >> 27    CMake Error at CMakeLists.txt:716 (message):
     28      LAPACK++ requires a LAPACK library and none was found.  Ensure tha
           t it is
     29      accessible in environment variables $CPATH, $LIBRARY_PATH, and
     30      $LD_LIBRARY_PATH.
     31    
     32    
     33    -- Configuring incomplete, errors occurred!

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-lapackpp-2023.08.25-q357f4cpvviwndwxnrmhrltfp4twxwx3/spack-build-out.txt

==> Warning: Skipping build of slate-2023.08.25-xhs2hkq6xp4h6pb6ba5zsixvsknaiiip since lapackpp-2023.08.25-q357f4cpvviwndwxnrmhrltfp4twxwx3 failed
==> Warning: Skipping build of strumpack-7.2.0-gbdljw2iefsbscxq5semsj5afi2pdx7y since slate-2023.08.25-xhs2hkq6xp4h6pb6ba5zsixvsknaiiip failed
==> Warning: Skipping build of trilinos-14.0.0-5hp6sx2c6k4mzvye72nc6k7mlfk57df7 since strumpack-7.2.0-gbdljw2iefsbscxq5semsj5afi2pdx7y failed
==> Warning: Skipping build of platoengine-develop-df72252sl2b7ma46c2wwy4rzxtfsak5u since trilinos-14.0.0-5hp6sx2c6k4mzvye72nc6k7mlfk57df7 failed
==> Warning: Skipping build of platoanalyze-develop-fmc2vlvmuk6hxtgax5vcdnodsu6yonfk since platoengine-develop-df72252sl2b7ma46c2wwy4rzxtfsak5u failed
==> Installing Tpmumps-3.0.4-szwlhpsufc2icwqxygsdgzoguodgqjgb [67/88]
==> No binary for Tpmumps-3.0.4-szwlhpsufc2icwqxygsdgzoguodgqjgb found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Error: ProcessError: Command exited with status 1:
    '/tmp/hansen/spack-stage/spack-stage-Tpmumps-3.0.4-szwlhpsufc2icwqxygsdgzoguodgqjgb/spack-src/configure' '--prefix=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-szwlhpsufc2icwqxygsdgzoguodgqjgb' '--prefix=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-szwlhpsufc2icwqxygsdgzoguodgqjgb' '--with-lapack-lflags=-L/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib -lflame -L/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib -lblas' '--with-metis' '--with-metis-cflags=-I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo/include' '--with-metis-lflags=-L/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6jdfu576q6osm4jnqsd3ngg4q2eccoo/libs -lmetis'

1 error found in build log:
     219    checking for Fortran name-mangling scheme... lower case, underscore
            , no extra underscore
     220    checking for pthread.h... yes
     221    checking for pthread_create in -lpthread... yes
     222    checking for pkgconf... pkgconf
     223    checking pkgconf is at least version 0.16.0... yes: 1.9.5
     224    configure: pkgconf path is "/projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-szwlhpsufc2icwqx
            ygsdgzoguodgqjgb/lib/pkgconfig:/projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7m
            mxb7yxlrxhhuwseii23/lib/pkgconfig:/projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-ale
            p2uzuuibqulkjy3f52ykipqstlsm2/lib/pkgconfig:/projects/NT_Morph/.spa
            ck-env/view/share/pkgconfig:/projects/NT_Morph/.spack-env/view/lib6
            4/pkgconfig:/projects/NT_Morph/.spack-env/view/lib/pkgconfig"
  >> 225    checking for LAPACK... configure: error: Cannot link to user-specif
            ied Lapack -L/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib -lflame -L/projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f
            52ykipqstlsm2/lib -lblas.

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-Tpmumps-3.0.4-szwlhpsufc2icwqxygsdgzoguodgqjgb/spack-build-out.txt

==> Warning: Skipping build of ipopt-3.14.5-azslp4snf2asd3j6tcjrjopx5ivpiztn since Tpmumps-3.0.4-szwlhpsufc2icwqxygsdgzoguodgqjgb failed
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-m355xspzgauraycceohja44v3gc2lst7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-35diovvkqphd3v2n6ovlvbvrxqzayghi
==> Installing openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3 [70/88]
==> No binary for openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f7/f740994485516deb63b5311af122c265179f5328a0d857a567b85db00b11e415.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3
  Stage: 2.04s.  Autoreconf: 0.00s.  Configure: 3m 36.49s.  Build: 3m 20.82s.  Install: 25.90s.  Post-install: 0.13s.  Total: 7m 25.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3
==> Installing py-numpy-1.26.2-szwbrp2lwl276v74ftoj42btb3ywnbbt [71/88]
==> No binary for py-numpy-1.26.2-szwbrp2lwl276v74ftoj42btb3ywnbbt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f6/f65738447676ab5777f11e6bbbdb8ce11b785e105f690bc45966574816b6d3ea.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.2-szwbrp2lwl276v74ftoj42btb3ywnbbt
  Stage: 0.38s.  Install: 57.32s.  Post-install: 0.21s.  Total: 58.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-szwbrp2lwl276v74ftoj42btb3ywnbbt
==> Installing parmetis-4.0.3-jm4pp4wrbshk5cqmplwnqc6ngw5zbw7m [72/88]
==> No binary for parmetis-4.0.3-jm4pp4wrbshk5cqmplwnqc6ngw5zbw7m found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-jm4pp4wrbshk5cqmplwnqc6ngw5zbw7m
  Stage: 0.15s.  Cmake: 0.88s.  Build: 1.57s.  Install: 0.18s.  Post-install: 0.05s.  Total: 2.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jm4pp4wrbshk5cqmplwnqc6ngw5zbw7m
==> Installing arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo [73/88]
==> No binary for arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/24/24f2a2b259992d3c797d80f626878aa8e2ed5009d549dad57854bbcfb95e1ed0.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

76 errors found in build log:
     413    [ 30%] Linking Fortran executable EXAMPLES/BAND/cnbdr4
     414    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/cnbdr4.dir/link.txt --verbose=1
     415    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/cnbdr4.dir/EXAMPLES/BAND/cnbdr4.f.o CMakeFiles/
            cnbdr4.dir/EXAMPLES/BAND/cnband.f.o -o EXAMPLES/BAND/cnbdr4  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
     416    [ 30%] Linking Fortran executable EXAMPLES/BAND/cnbdr3
     417    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/cnbdr3.dir/link.txt --verbose=1
     418    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/cnbdr3.dir/EXAMPLES/BAND/cnbdr3.f.o CMakeFiles/
            cnbdr3.dir/EXAMPLES/BAND/cnband.f.o -o EXAMPLES/BAND/cnbdr3  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
  >> 419    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 420    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 421    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 422    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 423    collect2: error: ld returned 1 exit status
  >> 424    make[2]: *** [CMakeFiles/dsbdr5.dir/build.make:117: EXAMPLES/BAND/d
            sbdr5] Error 1
     425    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 426    make[1]: *** [CMakeFiles/Makefile2:676: CMakeFiles/dsbdr5.dir/all] 
            Error 2
     427    make[1]: *** Waiting for unfinished jobs....
  >> 428    collect2: error: ld returned 1 exit status
  >> 429    make[2]: *** [CMakeFiles/dsbdr3.dir/build.make:117: EXAMPLES/BAND/d
            sbdr3] Error 1
     430    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 431    make[1]: *** [CMakeFiles/Makefile2:624: CMakeFiles/dsbdr3.dir/all] 
            Error 2
     432    [ 30%] Building Fortran object CMakeFiles/cnbdr2.dir/EXAMPLES/BAND/
            cnband.f.o
     433    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -I/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5l
            q7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/hansen/spack-stage
            /spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack
            -src -I/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5k
            u5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -cpp -O3 -DNDEBUG -O3 -fPIE 
            -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq
            7mtmmudzgjkivrap2ljo/spack-src/EXAMPLES/BAND/cnband.f -o CMakeFiles
            /cnbdr2.dir/EXAMPLES/BAND/cnband.f.o
  >> 434    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 435    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 436    collect2: error: ld returned 1 exit status
     437    [ 31%] Building Fortran object CMakeFiles/cnbdr1.dir/EXAMPLES/BAND/
            cnband.f.o
  >> 438    make[2]: *** [CMakeFiles/dsbdr4.dir/build.make:117: EXAMPLES/BAND/d
            sbdr4] Error 1
     439    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -I/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5l
            q7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/hansen/spack-stage
            /spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack
            -src -I/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5k
            u5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -cpp -O3 -DNDEBUG -O3 -fPIE 
            -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq
            7mtmmudzgjkivrap2ljo/spack-src/EXAMPLES/BAND/cnband.f -o CMakeFiles
            /cnbdr1.dir/EXAMPLES/BAND/cnband.f.o
     440    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 441    make[1]: *** [CMakeFiles/Makefile2:650: CMakeFiles/dsbdr4.dir/all] 
            Error 2
     442    [ 31%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pcnapps.f.o
     443    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pcnapps.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pcnapps.f.o
  >> 444    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 445    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
     446    [ 32%] Linking Fortran executable EXAMPLES/BAND/dsbdr1
  >> 447    collect2: error: ld returned 1 exit status
     448    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/dsbdr1.dir/link.txt --verbose=1
  >> 449    make[2]: *** [CMakeFiles/cnbdr4.dir/build.make:117: EXAMPLES/BAND/c
            nbdr4] Error 1
     450    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 451    make[1]: *** [CMakeFiles/Makefile2:390: CMakeFiles/cnbdr4.dir/all] 
            Error 2
     452    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/dsbdr1.dir/EXAMPLES/BAND/dsbdr1.f.o CMakeFiles/
            dsbdr1.dir/EXAMPLES/BAND/dsband.f.o -o EXAMPLES/BAND/dsbdr1  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
     453    [ 33%] Linking Fortran executable EXAMPLES/BAND/dsbdr2
     454    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/dsbdr2.dir/link.txt --verbose=1
     455    [ 34%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pcnaup2.f.o
     456    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pcnaup2.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pcnaup2.f.o
     457    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/dsbdr2.dir/EXAMPLES/BAND/dsbdr2.f.o CMakeFiles/
            dsbdr2.dir/EXAMPLES/BAND/dsband.f.o -o EXAMPLES/BAND/dsbdr2  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
  >> 458    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 459    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 460    collect2: error: ld returned 1 exit status
  >> 461    make[2]: *** [CMakeFiles/cnbdr3.dir/build.make:117: EXAMPLES/BAND/c
            nbdr3] Error 1
     462    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 463    make[1]: *** [CMakeFiles/Makefile2:364: CMakeFiles/cnbdr3.dir/all] 
            Error 2
     464    [ 34%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pcnaupd.f.o
     465    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pcnaupd.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pcnaupd.f.o
     466    [ 34%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pcneigh.f.o
     467    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pcneigh.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pcneigh.f.o
     468    [ 35%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pcneupd.f.o
     469    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pcneupd.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pcneupd.f.o

     ...

     473    [ 36%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pcontext.f.o
     474    [ 36%] Linking Fortran executable EXAMPLES/BAND/cnbdr1
     475    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/cnbdr2.dir/link.txt --verbose=1
     476    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/cnbdr1.dir/link.txt --verbose=1
     477    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pcontext
            .f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pcontext.f.o
     478    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/cnbdr2.dir/EXAMPLES/BAND/cnbdr2.f.o CMakeFiles/
            cnbdr2.dir/EXAMPLES/BAND/cnband.f.o -o EXAMPLES/BAND/cnbdr2  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
  >> 479    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
     480    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/cnbdr1.dir/EXAMPLES/BAND/cnbdr1.f.o CMakeFiles/
            cnbdr1.dir/EXAMPLES/BAND/cnband.f.o -o EXAMPLES/BAND/cnbdr1  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
  >> 481    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 482    collect2: error: ld returned 1 exit status
  >> 483    make[2]: *** [CMakeFiles/dsbdr1.dir/build.make:117: EXAMPLES/BAND/d
            sbdr1] Error 1
     484    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 485    make[1]: *** [CMakeFiles/Makefile2:572: CMakeFiles/dsbdr1.dir/all] 
            Error 2
     486    [ 36%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdgetv0.f.o
     487    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdgetv0.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdgetv0.f.o
     488    [ 37%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdlamch10.f.o
     489    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdlamch1
            0.f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdlamch10.f.o
  >> 490    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 491    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
     492    [ 37%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdlarnv.f.o
     493    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdlarnv.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdlarnv.f.o
  >> 494    collect2: error: ld returned 1 exit status
  >> 495    make[2]: *** [CMakeFiles/dsbdr2.dir/build.make:117: EXAMPLES/BAND/d
            sbdr2] Error 1
     496    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 497    make[1]: *** [CMakeFiles/Makefile2:598: CMakeFiles/dsbdr2.dir/all] 
            Error 2
     498    [ 37%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdnaitr.f.o
     499    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdnaitr.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdnaitr.f.o
     500    [ 37%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdnapps.f.o
     501    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdnapps.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdnapps.f.o
     502    [ 38%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdnaup2.f.o
     503    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdnaup2.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdnaup2.f.o
     504    [ 38%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdnaupd.f.o
     505    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdnaupd.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdnaupd.f.o
  >> 506    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 507    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
     508    [ 38%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdneigh.f.o
     509    [ 39%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdneupd.f.o
     510    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdneigh.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdneigh.f.o
     511    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdneupd.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdneupd.f.o
  >> 512    collect2: error: ld returned 1 exit status
  >> 513    make[2]: *** [CMakeFiles/cnbdr1.dir/build.make:117: EXAMPLES/BAND/c
            nbdr1] Error 1
     514    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 515    make[1]: *** [CMakeFiles/Makefile2:312: CMakeFiles/cnbdr1.dir/all] 
            Error 2
     516    [ 40%] Linking Fortran executable EXAMPLES/BAND/dnbdr3
     517    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/dnbdr3.dir/link.txt --verbose=1
     518    [ 40%] Linking Fortran executable EXAMPLES/BAND/dnbdr4
     519    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/dnbdr4.dir/link.txt --verbose=1
     520    [ 40%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdngets.f.o
     521    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdngets.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdngets.f.o
     522    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/dnbdr3.dir/EXAMPLES/BAND/dnbdr3.f.o CMakeFiles/
            dnbdr3.dir/EXAMPLES/BAND/dnband.f.o -o EXAMPLES/BAND/dnbdr3  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
     523    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/dnbdr4.dir/EXAMPLES/BAND/dnbdr4.f.o CMakeFiles/
            dnbdr4.dir/EXAMPLES/BAND/dnband.f.o -o EXAMPLES/BAND/dnbdr4  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
  >> 524    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 525    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 526    collect2: error: ld returned 1 exit status
  >> 527    make[2]: *** [CMakeFiles/cnbdr2.dir/build.make:117: EXAMPLES/BAND/c
            nbdr2] Error 1
     528    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 529    make[1]: *** [CMakeFiles/Makefile2:338: CMakeFiles/cnbdr2.dir/all] 
            Error 2
     530    [ 40%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdnorm2.f.o
     531    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdnorm2.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdnorm2.f.o
     532    [ 40%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdsaitr.f.o
     533    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdsaitr.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdsaitr.f.o
     534    [ 41%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdsapps.f.o
     535    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdsapps.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdsapps.f.o

     ...

     544    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdseupd.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdseupd.f.o
     545    [ 42%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdseigt.f.o
     546    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdseigt.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdseigt.f.o
     547    [ 42%] Linking Fortran executable EXAMPLES/BAND/dnbdr6
     548    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/dnbdr6.dir/link.txt --verbose=1
     549    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/dnbdr6.dir/EXAMPLES/BAND/dnbdr6.f.o CMakeFiles/
            dnbdr6.dir/EXAMPLES/BAND/dnband.f.o -o EXAMPLES/BAND/dnbdr6  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
  >> 550    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
     551    [ 42%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdsgets.f.o
  >> 552    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
     553    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdsgets.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdsgets.f.o
  >> 554    collect2: error: ld returned 1 exit status
     555    [ 42%] Linking Fortran executable EXAMPLES/BAND/dnbdr1
  >> 556    make[2]: *** [CMakeFiles/dnbdr4.dir/build.make:117: EXAMPLES/BAND/d
            nbdr4] Error 1
     557    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 558    make[1]: *** [CMakeFiles/Makefile2:494: CMakeFiles/dnbdr4.dir/all] 
            Error 2
     559    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/dnbdr1.dir/link.txt --verbose=1
     560    [ 42%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pdznorm2.f.o
     561    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pdznorm2
            .f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdznorm2.f.o
     562    [ 43%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pscnorm2.f.o
     563    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pscnorm2
            .f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pscnorm2.f.o
  >> 564    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
     565    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/dnbdr1.dir/EXAMPLES/BAND/dnbdr1.f.o CMakeFiles/
            dnbdr1.dir/EXAMPLES/BAND/dnband.f.o -o EXAMPLES/BAND/dnbdr1  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
  >> 566    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 567    collect2: error: ld returned 1 exit status
  >> 568    make[2]: *** [CMakeFiles/dnbdr3.dir/build.make:117: EXAMPLES/BAND/d
            nbdr3] Error 1
     569    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 570    make[1]: *** [CMakeFiles/Makefile2:468: CMakeFiles/dnbdr3.dir/all] 
            Error 2
     571    [ 43%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/psgetv0.f.o
     572    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/psgetv0.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psgetv0.f.o
     573    [ 44%] Linking Fortran executable EXAMPLES/BAND/dnbdr2
     574    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/dnbdr2.dir/link.txt --verbose=1
     575    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran   -cpp -O3 -DND
            EBUG -O3 CMakeFiles/dnbdr2.dir/EXAMPLES/BAND/dnbdr2.f.o CMakeFiles/
            dnbdr2.dir/EXAMPLES/BAND/dnband.f.o -o EXAMPLES/BAND/dnbdr2  -Wl,-r
            path,/tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5
            lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapa
            ck-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame
            -4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib lib/libarpack.so.2.1.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/li
            bblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/
            lib/libflame.so
     576    [ 44%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pslamch10.f.o

     ...

     582    [ 45%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/psnapps.f.o
     583    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/psnapps.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psnapps.f.o
     584    [ 45%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/psnaup2.f.o
     585    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/psnaup2.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psnaup2.f.o
     586    [ 46%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/psnaupd.f.o
     587    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/psnaupd.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psnaupd.f.o
  >> 588    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 589    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 590    collect2: error: ld returned 1 exit status
  >> 591    make[2]: *** [CMakeFiles/dnbdr5.dir/build.make:117: EXAMPLES/BAND/d
            nbdr5] Error 1
     592    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 593    make[1]: *** [CMakeFiles/Makefile2:520: CMakeFiles/dnbdr5.dir/all] 
            Error 2
     594    [ 46%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/psneigh.f.o
     595    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/psneigh.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psneigh.f.o
     596    [ 46%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/psneupd.f.o
     597    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/psneupd.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psneupd.f.o
     598    [ 46%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/psngets.f.o
     599    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/psngets.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psngets.f.o
  >> 600    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 601    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 602    collect2: error: ld returned 1 exit status
  >> 603    make[2]: *** [CMakeFiles/dnbdr6.dir/build.make:117: EXAMPLES/BAND/d
            nbdr6] Error 1
     604    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 605    make[1]: *** [CMakeFiles/Makefile2:546: CMakeFiles/dnbdr6.dir/all] 
            Error 2
  >> 606    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 607    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
     608    [ 47%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/psnorm2.f.o
     609    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/psnorm2.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psnorm2.f.o
  >> 610    collect2: error: ld returned 1 exit status
  >> 611    make[2]: *** [CMakeFiles/dnbdr1.dir/build.make:117: EXAMPLES/BAND/d
            nbdr1] Error 1
     612    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 613    make[1]: *** [CMakeFiles/Makefile2:416: CMakeFiles/dnbdr1.dir/all] 
            Error 2
     614    [ 47%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pssaitr.f.o
     615    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pssaitr.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pssaitr.f.o
     616    [ 47%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pssapps.f.o
     617    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pssapps.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pssapps.f.o
     618    [ 48%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pssaup2.f.o
     619    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pssaup2.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pssaup2.f.o
     620    [ 48%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pssaupd.f.o
     621    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pssaupd.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pssaupd.f.o
  >> 622    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 623    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac
            2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 624    collect2: error: ld returned 1 exit status
  >> 625    make[2]: *** [CMakeFiles/dnbdr2.dir/build.make:117: EXAMPLES/BAND/d
            nbdr2] Error 1
     626    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 627    make[1]: *** [CMakeFiles/Makefile2:442: CMakeFiles/dnbdr2.dir/all] 
            Error 2
     628    [ 48%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/psseupd.f.o
     629    [ 48%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/psseigt.f.o
     630    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/psseupd.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psseupd.f.o
     631    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/psseigt.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psseigt.f.o
     632    [ 49%] Building Fortran object CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pssgets.f.o
     633    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -DHAVE_MPI_ICB=
            1 -Dparpack_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-arpack-ng
            -3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5 -I/tmp/
            hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudz
            gjkivrap2ljo/spack-src -I/tmp/hansen/spack-stage/spack-stage-arpack
            -ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/ICB -I/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/include -I/projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib -cpp -O3 -DNDEBU
            G -O3 -fPIC -c /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-
            rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-src/PARPACK/SRC/MPI/pssgets.
            f -o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pssgets.f.o

     ...

     675    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_link_script CMakeFiles/parpack.dir/link.txt --verbose=1
     676    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran -fPIC   -cpp -O
            3 -DNDEBUG -O3 -Wl,-rpath -Wl,/projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmx
            szwcvmf7q32nzaoha3/lib -Wl,-rpath -Wl,/projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-5u25xiz6
            efgojkmfxob6t6w5dtafnjrd/lib -Wl,-rpath -Wl,/projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.1
            2-dzgr3shpkafdcbkxe2ek5nghq2tkyicb/lib -Wl,-rpath -Wl,/projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix
            -5.0.1-5sjmobu5a45qat42uzbvep6mmc5mwlxf/lib -L/projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-
            5u25xiz6efgojkmfxob6t6w5dtafnjrd/lib -L/projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-dzg
            r3shpkafdcbkxe2ek5nghq2tkyicb/lib -L/projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-5sjmobu5a45
            qat42uzbvep6mmc5mwlxf/lib -shared -Wl,-soname,libparpack.so.2 -o li
            b/libparpack.so.2.1.0 CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pcgetv
            0.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pclarnv.f.o CMakeFiles
            /parpack.dir/PARPACK/SRC/MPI/pcnaitr.f.o CMakeFiles/parpack.dir/PAR
            PACK/SRC/MPI/pcnapps.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pcn
            aup2.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pcnaupd.f.o CMakeFi
            les/parpack.dir/PARPACK/SRC/MPI/pcneigh.f.o CMakeFiles/parpack.dir/
            PARPACK/SRC/MPI/pcneupd.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/
            pcngets.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pcontext.f.o CMa
            keFiles/parpack.dir/PARPACK/SRC/MPI/pdgetv0.f.o CMakeFiles/parpack.
            dir/PARPACK/SRC/MPI/pdlamch10.f.o CMakeFiles/parpack.dir/PARPACK/SR
            C/MPI/pdlarnv.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdnaitr.f.
            o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdnapps.f.o CMakeFiles/par
            pack.dir/PARPACK/SRC/MPI/pdnaup2.f.o CMakeFiles/parpack.dir/PARPACK
            /SRC/MPI/pdnaupd.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdneigh
            .f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdneupd.f.o CMakeFiles/
            parpack.dir/PARPACK/SRC/MPI/pdngets.f.o CMakeFiles/parpack.dir/PARP
            ACK/SRC/MPI/pdnorm2.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdsa
            itr.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdsapps.f.o CMakeFil
            es/parpack.dir/PARPACK/SRC/MPI/pdsaup2.f.o CMakeFiles/parpack.dir/P
            ARPACK/SRC/MPI/pdsaupd.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/p
            dseigt.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pdseupd.f.o CMake
            Files/parpack.dir/PARPACK/SRC/MPI/pdsgets.f.o CMakeFiles/parpack.di
            r/PARPACK/SRC/MPI/pdznorm2.f.o CMakeFiles/parpack.dir/PARPACK/SRC/M
            PI/pscnorm2.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psgetv0.f.o 
            CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pslamch10.f.o CMakeFiles/par
            pack.dir/PARPACK/SRC/MPI/pslarnv.f.o CMakeFiles/parpack.dir/PARPACK
            /SRC/MPI/psnaitr.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psnapps
            .f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psnaup2.f.o CMakeFiles/
            parpack.dir/PARPACK/SRC/MPI/psnaupd.f.o CMakeFiles/parpack.dir/PARP
            ACK/SRC/MPI/psneigh.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psne
            upd.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/psngets.f.o CMakeFil
            es/parpack.dir/PARPACK/SRC/MPI/psnorm2.f.o CMakeFiles/parpack.dir/P
            ARPACK/SRC/MPI/pssaitr.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/p
            ssapps.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pssaup2.f.o CMake
            Files/parpack.dir/PARPACK/SRC/MPI/pssaupd.f.o CMakeFiles/parpack.di
            r/PARPACK/SRC/MPI/psseigt.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MP
            I/psseupd.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pssgets.f.o CM
            akeFiles/parpack.dir/PARPACK/SRC/MPI/pzgetv0.f.o CMakeFiles/parpack
            .dir/PARPACK/SRC/MPI/pzlarnv.f.o CMakeFiles/parpack.dir/PARPACK/SRC
            /MPI/pznaitr.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pznapps.f.o
             CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pznaup2.f.o CMakeFiles/parp
            ack.dir/PARPACK/SRC/MPI/pznaupd.f.o CMakeFiles/parpack.dir/PARPACK/
            SRC/MPI/pzneigh.f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pzneupd.
            f.o CMakeFiles/parpack.dir/PARPACK/SRC/MPI/pzngets.f.o CMakeFiles/p
            arpack.dir/dbgini.f.o CMakeFiles/parpack.dir/staini.f.o CMakeFiles/
            parpack.dir/PARPACK/UTIL/MPI/pcmout.f.o CMakeFiles/parpack.dir/PARP
            ACK/UTIL/MPI/pcvout.f.o CMakeFiles/parpack.dir/PARPACK/UTIL/MPI/pdm
            out.f.o CMakeFiles/parpack.dir/PARPACK/UTIL/MPI/pdvout.f.o CMakeFil
            es/parpack.dir/PARPACK/UTIL/MPI/pivout.f.o CMakeFiles/parpack.dir/P
            ARPACK/UTIL/MPI/psmout.f.o CMakeFiles/parpack.dir/PARPACK/UTIL/MPI/
            psvout.f.o CMakeFiles/parpack.dir/PARPACK/UTIL/MPI/pzmout.f.o CMake
            Files/parpack.dir/PARPACK/UTIL/MPI/pzvout.f.o  -Wl,-rpath,/tmp/hans
            en/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjki
            vrap2ljo/spack-build-rzcolw5/lib:/projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqi
            bkcezumd254pwzfee2ac2u6/lib:/projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuu
            ibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxsz
            wcvmf7q32nzaoha3/lib:::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::: lib/libarpack.so.2.1.0 /projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-
            nnvtwvsqibkcezumd254pwzfee2ac2u6/lib/libflame.so /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-la
            pack-3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib/libblas.so /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib/libmpi_usempif
            08.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib/l
            ibmpi_usempi_ignore_tkr.so /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszw
            cvmf7q32nzaoha3/lib/libmpi_mpifh.so /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zk
            vn6mmxszwcvmf7q32nzaoha3/lib/libmpi.so
     677    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
             cmake_symlink_library lib/libparpack.so.2.1.0 lib/libparpack.so.2 
            lib/libparpack.so
     678    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
     679    [ 55%] Built target parpack
     680    make[1]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-arp
            ack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-rzcolw5'
  >> 681    make: *** [Makefile:169: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo/spack-build-out.txt

==> Warning: Skipping build of butterflypack-2.4.0-4r6jxrikqd7vyx7ue7qkw7gu7qx3cbop since arpack-ng-3.9.0-rzcolw5ku5lq7mtmmudzgjkivrap2ljo failed
==> Installing amgx-2.3.0-2u5uxezqy77l3agpmprlnoqjrlcdpwlj [74/88]
==> No binary for amgx-2.3.0-2u5uxezqy77l3agpmprlnoqjrlcdpwlj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-2u5uxezqy77l3agpmprlnoqjrlcdpwlj
  Stage: 0.44s.  Cmake: 4.90s.  Build: 3m 33.16s.  Install: 1.40s.  Post-install: 0.69s.  Total: 3m 40.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-2u5uxezqy77l3agpmprlnoqjrlcdpwlj
==> Installing parallel-netcdf-1.12.3-ss6g4jhrs5ktaj4thhjikt5rw762opar [75/88]
==> No binary for parallel-netcdf-1.12.3-ss6g4jhrs5ktaj4thhjikt5rw762opar found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-ss6g4jhrs5ktaj4thhjikt5rw762opar
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 32.17s.  Build: 33.62s.  Install: 1.62s.  Post-install: 0.07s.  Total: 1m 7.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ss6g4jhrs5ktaj4thhjikt5rw762opar
==> Installing hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx [76/88]
==> No binary for hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx
  Stage: 0.33s.  Cmake: 21.44s.  Build: 22.66s.  Install: 0.68s.  Post-install: 0.17s.  Total: 45.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx
==> Installing netlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol [77/88]
==> No binary for netlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/40/40b9406c20735a9a3009d863318cb8d3e496fb073d201c5463df810e01ab2a57.tgz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/07/072b006e485f0ca4cba56096912a986e4d3da73aae51c2205928aa5eb842cefd
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/netlib-scalapack/gcc10-compatibility.patch
==> Applied patch https://github.com/Reference-ScaLAPACK/scalapack/commit/d4d0066c041cf19a23f8b3aa62fbcf5f0a33c166.patch?full_index=1
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/netlib-scalapack/fix-build-macos.patch
==> netlib-scalapack: Executing phase: 'cmake'
==> netlib-scalapack: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

81 errors found in build log:
     4338    [ 77%] Linking Fortran executable ../xclu
     4339    cd /tmp/hansen/spack-stage/spack-stage-netlib-scalapack-2.2.0-6nhl
             piudkmtvho3pzwda5lmkrvzqjqol/spack-build-6nhlpiu/TESTING/LIN && /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
              cmake_link_script CMakeFiles/xclu.dir/link.txt --verbose=1
     4340    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran  -fallow-argum
             ent-mismatch -fallow-argument-mismatch -std=legacy -O2 -DNDEBUG -O
             2 CMakeFiles/xclu.dir/pcludriver.f.o CMakeFiles/xclu.dir/pcluinfo.
             f.o CMakeFiles/xclu.dir/pcgetrrv.f.o CMakeFiles/xclu.dir/pcmatgen.
             f.o CMakeFiles/xclu.dir/pmatgeninc.f.o CMakeFiles/xclu.dir/pclasch
             k.f.o CMakeFiles/xclu.dir/pclafchk.f.o -o ../xclu  -Wl,-rpath,/tmp
             /hansen/spack-stage/spack-stage-netlib-scalapack-2.2.0-6nhlpiudkmt
             vho3pzwda5lmkrvzqjqol/spack-build-6nhlpiu/lib:/projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflam
             e-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib:/projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack
             -3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1
             .6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib ../../lib/libscalapack.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib/lib
             flame.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipq
             stlsm2/lib/libblas.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvm
             f7q32nzaoha3/lib/libmpi_usempif08.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om
             4zkvn6mmxszwcvmf7q32nzaoha3/lib/libmpi_usempi_ignore_tkr.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib/libmpi_mpif
             h.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib/
             libmpi.so
     4341    [ 77%] Linking Fortran executable ../xzlu
     4342    cd /tmp/hansen/spack-stage/spack-stage-netlib-scalapack-2.2.0-6nhl
             piudkmtvho3pzwda5lmkrvzqjqol/spack-build-6nhlpiu/TESTING/LIN && /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/cmake-3.27.9-zvucj22gmutzaokctyu3gn2kiby2bg5a/bin/cmake -E
              cmake_link_script CMakeFiles/xzlu.dir/link.txt --verbose=1
     4343    /projects/NT_Morph/spack/lib/spack/env/gcc/gfortran  -fallow-argum
             ent-mismatch -fallow-argument-mismatch -std=legacy -O2 -DNDEBUG -O
             2 CMakeFiles/xzlu.dir/pzludriver.f.o CMakeFiles/xzlu.dir/pzluinfo.
             f.o CMakeFiles/xzlu.dir/pzgetrrv.f.o CMakeFiles/xzlu.dir/pzmatgen.
             f.o CMakeFiles/xzlu.dir/pmatgeninc.f.o CMakeFiles/xzlu.dir/pzlasch
             k.f.o CMakeFiles/xzlu.dir/pzlafchk.f.o -o ../xzlu  -Wl,-rpath,/tmp
             /hansen/spack-stage/spack-stage-netlib-scalapack-2.2.0-6nhlpiudkmt
             vho3pzwda5lmkrvzqjqol/spack-build-6nhlpiu/lib:/projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflam
             e-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib:/projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack
             -3.11.0-alep2uzuuibqulkjy3f52ykipqstlsm2/lib:/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1
             .6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib ../../lib/libscalapack.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2ac2u6/lib/lib
             flame.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/netlib-lapack-3.11.0-alep2uzuuibqulkjy3f52ykipq
             stlsm2/lib/libblas.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvm
             f7q32nzaoha3/lib/libmpi_usempif08.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om
             4zkvn6mmxszwcvmf7q32nzaoha3/lib/libmpi_usempi_ignore_tkr.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib/libmpi_mpif
             h.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/lib/
             libmpi.so
  >> 4344    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4345    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4346    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4347    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4348    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4349    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4350    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4351    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4352    collect2: error: ld returned 1 exit status
  >> 4353    collect2: error: ld returned 1 exit status
  >> 4354    make[2]: *** [TESTING/LIN/CMakeFiles/xddblu.dir/build.make:196: TE
             STING/xddblu] Error 1
  >> 4355    collect2: error: ld returned 1 exit status
     4356    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4357    make[1]: *** [CMakeFiles/Makefile2:1393: TESTING/LIN/CMakeFiles/xd
             dblu.dir/all] Error 2
     4358    make[1]: *** Waiting for unfinished jobs....
  >> 4359    make[2]: *** [TESTING/LIN/CMakeFiles/xsgblu.dir/build.make:196: TE
             STING/xsgblu] Error 1
     4360    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4361    make[1]: *** [CMakeFiles/Makefile2:1575: TESTING/LIN/CMakeFiles/xs
             gblu.dir/all] Error 2
  >> 4362    make[2]: *** [TESTING/LIN/CMakeFiles/xsdblu.dir/build.make:196: TE
             STING/xsdblu] Error 1
     4363    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4364    make[1]: *** [CMakeFiles/Makefile2:1367: TESTING/LIN/CMakeFiles/xs
             dblu.dir/all] Error 2
  >> 4365    collect2: error: ld returned 1 exit status
  >> 4366    make[2]: *** [TESTING/LIN/CMakeFiles/xddtlu.dir/build.make:196: TE
             STING/xddtlu] Error 1
     4367    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4368    make[1]: *** [CMakeFiles/Makefile2:1497: TESTING/LIN/CMakeFiles/xd
             dtlu.dir/all] Error 2
  >> 4369    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4370    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4371    collect2: error: ld returned 1 exit status
  >> 4372    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4373    make[2]: *** [TESTING/LIN/CMakeFiles/xcdblu.dir/build.make:196: TE
             STING/xcdblu] Error 1
     4374    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4375    make[1]: *** [CMakeFiles/Makefile2:1419: TESTING/LIN/CMakeFiles/xc
             dblu.dir/all] Error 2
  >> 4376    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4377    collect2: error: ld returned 1 exit status
  >> 4378    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4379    make[2]: *** [TESTING/LIN/CMakeFiles/xzdblu.dir/build.make:196: TE
             STING/xzdblu] Error 1
     4380    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4381    make[1]: *** [CMakeFiles/Makefile2:1445: TESTING/LIN/CMakeFiles/xz
             dblu.dir/all] Error 2
  >> 4382    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4383    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4384    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4385    collect2: error: ld returned 1 exit status
  >> 4386    make[2]: *** [TESTING/LIN/CMakeFiles/xsdtlu.dir/build.make:196: TE
             STING/xsdtlu] Error 1
     4387    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4388    make[1]: *** [CMakeFiles/Makefile2:1471: TESTING/LIN/CMakeFiles/xs
             dtlu.dir/all] Error 2
  >> 4389    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4390    collect2: error: ld returned 1 exit status
  >> 4391    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4392    make[2]: *** [TESTING/LIN/CMakeFiles/xcdtlu.dir/build.make:196: TE
             STING/xcdtlu] Error 1
     4393    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4394    make[1]: *** [CMakeFiles/Makefile2:1523: TESTING/LIN/CMakeFiles/xc
             dtlu.dir/all] Error 2
  >> 4395    collect2: error: ld returned 1 exit status
  >> 4396    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4397    make[2]: *** [TESTING/LIN/CMakeFiles/xcgblu.dir/build.make:196: TE
             STING/xcgblu] Error 1
     4398    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4399    make[1]: *** [CMakeFiles/Makefile2:1627: TESTING/LIN/CMakeFiles/xc
             gblu.dir/all] Error 2
  >> 4400    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4401    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4402    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4403    collect2: error: ld returned 1 exit status
  >> 4404    collect2: error: ld returned 1 exit status
  >> 4405    make[2]: *** [TESTING/LIN/CMakeFiles/xzdtlu.dir/build.make:196: TE
             STING/xzdtlu] Error 1
     4406    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4407    make[1]: *** [CMakeFiles/Makefile2:1549: TESTING/LIN/CMakeFiles/xz
             dtlu.dir/all] Error 2
  >> 4408    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4409    make[2]: *** [TESTING/LIN/CMakeFiles/xdgblu.dir/build.make:196: TE
             STING/xdgblu] Error 1
     4410    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4411    make[1]: *** [CMakeFiles/Makefile2:1601: TESTING/LIN/CMakeFiles/xd
             gblu.dir/all] Error 2
  >> 4412    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4413    collect2: error: ld returned 1 exit status
  >> 4414    make[2]: *** [TESTING/LIN/CMakeFiles/xzgblu.dir/build.make:196: TE
             STING/xzgblu] Error 1
     4415    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4416    make[1]: *** [CMakeFiles/Makefile2:1653: TESTING/LIN/CMakeFiles/xz
             gblu.dir/all] Error 2
  >> 4417    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4418    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4419    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4420    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4421    collect2: error: ld returned 1 exit status
  >> 4422    collect2: error: ld returned 1 exit status
  >> 4423    make[2]: *** [TESTING/LIN/CMakeFiles/xslu.dir/build.make:196: TEST
             ING/xslu] Error 1
  >> 4424    make[2]: *** [TESTING/LIN/CMakeFiles/xdlu.dir/build.make:196: TEST
             ING/xdlu] Error 1
     4425    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
     4426    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4427    make[1]: *** [CMakeFiles/Makefile2:1289: TESTING/LIN/CMakeFiles/xd
             lu.dir/all] Error 2
  >> 4428    make[1]: *** [CMakeFiles/Makefile2:1263: TESTING/LIN/CMakeFiles/xs
             lu.dir/all] Error 2
  >> 4429    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4430    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `dgemmt_'
  >> 4431    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4432    /usr/bin/ld: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/amdlibflame-4.1-nnvtwvsqibkcezumd254pwzfee2
             ac2u6/lib/libflame.so: undefined reference to `zgemmt_'
  >> 4433    collect2: error: ld returned 1 exit status
  >> 4434    collect2: error: ld returned 1 exit status
  >> 4435    make[2]: *** [TESTING/LIN/CMakeFiles/xzlu.dir/build.make:196: TEST
             ING/xzlu] Error 1
     4436    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4437    make[1]: *** [CMakeFiles/Makefile2:1341: TESTING/LIN/CMakeFiles/xz
             lu.dir/all] Error 2
  >> 4438    make[2]: *** [TESTING/LIN/CMakeFiles/xclu.dir/build.make:196: TEST
             ING/xclu] Error 1
     4439    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4440    make[1]: *** [CMakeFiles/Makefile2:1315: TESTING/LIN/CMakeFiles/xc
             lu.dir/all] Error 2
     4441    make[1]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-ne
             tlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-
             6nhlpiu'
  >> 4442    make: *** [Makefile:169: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-netlib-scalapack-2.2.0-6nhlpiudkmtvho3pzwda5lmkrvzqjqol/spack-build-out.txt

==> Installing nlopt-2.7.0-ljiuhpvr5kamqpbg3gi6plcpovkhklhb [78/88]
==> No binary for nlopt-2.7.0-ljiuhpvr5kamqpbg3gi6plcpovkhklhb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-ljiuhpvr5kamqpbg3gi6plcpovkhklhb
  Stage: 0.06s.  Cmake: 5.72s.  Build: 7.84s.  Install: 0.17s.  Post-install: 0.05s.  Total: 13.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-ljiuhpvr5kamqpbg3gi6plcpovkhklhb
==> Installing matio-1.5.17-2byojqbwet7hmimks5uhafruri3hrsfv [79/88]
==> No binary for matio-1.5.17-2byojqbwet7hmimks5uhafruri3hrsfv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-2byojqbwet7hmimks5uhafruri3hrsfv
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 9.84s.  Build: 15.57s.  Install: 0.36s.  Post-install: 0.05s.  Total: 26.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-2byojqbwet7hmimks5uhafruri3hrsfv
==> Installing netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n [80/88]
==> No binary for netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 30.36s.  Build: 15.49s.  Install: 1.98s.  Post-install: 0.06s.  Total: 48.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n
==> Installing cgns-4.4.0-z2nz2iivvka5tsz7h34llksm2th7qdny [81/88]
==> No binary for cgns-4.4.0-z2nz2iivvka5tsz7h34llksm2th7qdny found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-z2nz2iivvka5tsz7h34llksm2th7qdny
  Stage: 0.07s.  Cmake: 2.69s.  Build: 26.89s.  Install: 0.31s.  Post-install: 0.05s.  Total: 30.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-z2nz2iivvka5tsz7h34llksm2th7qdny
==> Error: platoanalyze-develop-fmc2vlvmuk6hxtgax5vcdnodsu6yonfk: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-df72252

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-df72252
Failed to change working directory to "/projects/NT_Morph/engine/spack-build-df72252" : No such file or directory

Test location is /projects/NT_Morph/analyze/spack-build-fmc2vlv

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-fmc2vlv
Failed to change working directory to "/projects/NT_Morph/analyze/spack-build-fmc2vlv" : No such file or directory
cp: cannot stat '/projects/NT_Morph/engine/spack-build-df72252/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/projects/NT_Morph/analyze/spack-build-fmc2vlv/Testing/Temporary/LastTest.log': No such file or directory
