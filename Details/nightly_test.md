Building Plato Nightly Test Suite!
Branch 'working' set up to track remote branch 'working' from 'origin'.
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
==> Spec moris@=main already configured for development
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /projects/NT_Morph
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
 -   ryj45ch  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   zaoedqn      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   rkeqkhb      ^cmake@3.27.7%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   q2nwcbf          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   2q4ldyx              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ovybaif          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3c72u4u          ^zlib-ng@2.1.4%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fimvik6      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ev77m7t      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mmvnnmi      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   3zu3dor      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   q6alekf          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   w43xgkn          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   sjounkr          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qcoskmb              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vxxnnsy          ^moris@main%gcc@11.4.0+default~examples~gcmma~ipo~lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   ivknmun              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   xwvstxh              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   5qzg52b              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   mv4avfn              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   bd7hcgo          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   uwjmufp              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vf3nrf3                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x6fod3w          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   y4xyyca          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   inyabga              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   wpdw4li                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   4kh5ymm                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ftrzsix                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   27xso4t              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ryv7cqg                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tc2i5af                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cskwdeg                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   mrn3ci7                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jln5sfc              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   vr4eugi                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   mbfocab              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q2d5a2u                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   42gs73b          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   ogjcyub              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   26f4n3s                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ve37jgi              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   iuitb2g                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   snmvoid              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ghkxjjh              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   slbhh7f                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   miv54fy                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   kpvkpdo              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   xfr34zb      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   g2u76wx          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tfaf7zc              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xlcqgov          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6nc4rmw              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vku65h3                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pv5d4uh          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4iucyt3          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   43urn4r              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   l6rgner              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4ymiyp7              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   zl3ofoy                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   rror2o3          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
 -   anwi7xa          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   ivlesau          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zyuulhw          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d45kc52          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   7m7r6nx          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xzqtcht          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jzsfpfo          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   pb2tfvt      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   eato3vy          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   w5gzdgj          ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   my2frcb          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   f7ewj24              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2nxa5kc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tglj4ha          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mgifhwi          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   pvjr6ti          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   v565a3q              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   srtgw3f                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   gkplr3e                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   a22mlu6              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   nt5qsuq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   krvdqwa          ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   fq7cpo3          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rs2rpcl              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   emkfssk                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3odprwc          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   kpuz5od          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   g6y7nnt              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   2j7ztpc              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   h75ajr6                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zfnz3wi                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lnhpqvh          ^superlu-dist@8.2.0%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   badqdrb          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al [1/66]
==> No binary for gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
  Stage: 0.56s.  Install: 16.64s.  Post-install: 0.04s.  Total: 17.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/66]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.40s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 [3/66]
==> No binary for boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
  Stage: 19.10s.  Install: 1m 17.58s.  Post-install: 1.85s.  Total: 1m 38.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
==> Installing lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx [4/66]
==> No binary for lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
  Stage: 0.45s.  Edit: 0.00s.  Build: 1.48s.  Install: 0.13s.  Post-install: 0.04s.  Total: 2.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
==> Installing pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23 [5/66]
==> No binary for pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 4.65s.  Build: 1.22s.  Install: 0.36s.  Post-install: 0.04s.  Total: 6.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
==> Installing libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc [6/66]
==> No binary for libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 6.88s.  Build: 0.82s.  Install: 0.20s.  Post-install: 0.04s.  Total: 8.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
==> Installing xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk [7/66]
==> No binary for xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 11.72s.  Build: 3.48s.  Install: 2.11s.  Post-install: 0.06s.  Total: 18.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
==> Installing autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7 [8/66]
==> No binary for autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.04s.  Install: 0.20s.  Post-install: 0.10s.  Total: 2.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7
==> Installing zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs [9/66]
==> No binary for zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
  Stage: 0.34s.  Edit: 0.68s.  Build: 0.51s.  Install: 0.18s.  Post-install: 0.04s.  Total: 1.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
==> Installing libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh [10/66]
==> No binary for libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 20.55s.  Build: 7.93s.  Install: 1.16s.  Post-install: 0.06s.  Total: 30.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
==> Installing util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy [11/66]
==> No binary for util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 1.47s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 1.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy
==> Installing zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg [12/66]
==> No binary for zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
  Stage: 0.39s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.35s.  Post-install: 0.04s.  Total: 13.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
==> Installing findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5 [13/66]
==> No binary for findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 56.10s.  Build: 3.35s.  Install: 1.72s.  Post-install: 0.05s.  Total: 1m 1.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5
==> Installing zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl [14/66]
==> No binary for zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a0/a0293475e6a44a3f6c045229fe50f69dc0eebc62a42405a51f19d46a5541e77a.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 4.62s.  Build: 0.98s.  Install: 0.12s.  Post-install: 0.04s.  Total: 6.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl
==> Installing berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws [15/66]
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
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 20.06s.  Build: 5.49s.  Install: 0.77s.  Post-install: 0.05s.  Total: 27.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws
==> Installing nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt [16/66]
==> No binary for nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 14.13s.  Build: 3.00s.  Install: 0.52s.  Post-install: 0.04s.  Total: 18.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
==> Installing ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64 [17/66]
==> No binary for ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 36.23s.  Build: 14.10s.  Install: 6.12s.  Post-install: 0.33s.  Total: 57.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
==> Installing diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j [18/66]
==> No binary for diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 37.97s.  Build: 1.71s.  Install: 0.91s.  Post-install: 0.05s.  Total: 41.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j
==> Installing pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl [19/66]
==> No binary for pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
  Stage: 0.21s.  Edit: 0.00s.  Build: 1.20s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
==> Installing libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd [20/66]
==> No binary for libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
  Stage: 1.30s.  Autoreconf: 0.00s.  Configure: 8.56s.  Build: 5.16s.  Install: 0.50s.  Post-install: 0.06s.  Total: 15.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
==> Installing libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus [21/66]
==> No binary for libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 9.80s.  Build: 1.91s.  Install: 0.33s.  Post-install: 0.04s.  Total: 12.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
==> Installing readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde [22/66]
==> No binary for readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 8.85s.  Build: 1.17s.  Install: 0.19s.  Post-install: 0.04s.  Total: 10.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
==> Installing m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu [23/66]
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
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 48.22s.  Build: 3.48s.  Install: 0.89s.  Post-install: 0.04s.  Total: 53.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu
==> Installing bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq [24/66]
==> No binary for bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
  Stage: 0.31s.  Install: 1.94s.  Post-install: 0.04s.  Total: 2.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
==> Installing gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o [25/66]
==> No binary for gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 7.81s.  Build: 2.16s.  Install: 1.03s.  Post-install: 0.05s.  Total: 11.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
==> Installing libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn [26/66]
==> No binary for libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 10.75s.  Build: 1.50s.  Install: 0.75s.  Post-install: 0.04s.  Total: 13.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn
==> Installing tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3 [27/66]
==> No binary for tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 44.31s.  Build: 3.83s.  Install: 0.86s.  Post-install: 0.05s.  Total: 49.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
==> Installing perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7 [28/66]
==> No binary for perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-jln5sfcwbqinf2p3bid2mps3kgxyeav7/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7
  Stage: 1.23s.  Configure: 1m 8.65s.  Build: 25.73s.  Install: 15.58s.  Post-install: 0.38s.  Total: 1m 51.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7
==> Installing libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6 [29/66]
==> No binary for libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 7.48s.  Build: 1.13s.  Install: 0.32s.  Post-install: 0.03s.  Total: 9.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
==> Installing gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k [30/66]
==> No binary for gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
  Stage: 4.49s.  Autoreconf: 0.00s.  Configure: 2m 44.19s.  Build: 1m 58.86s.  Install: 28.17s.  Post-install: 0.32s.  Total: 5m 16.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
==> Installing openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2 [31/66]
==> No binary for openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.25/OpenBLAS-0.3.25.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
  Stage: 2.45s.  Edit: 0.00s.  Build: 1m 16.06s.  Install: 2.88s.  Post-install: 0.08s.  Total: 1m 21.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
==> Installing openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge [32/66]
==> No binary for openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
  Stage: 0.81s.  Install: 29.55s.  Post-install: 0.08s.  Total: 30.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
==> Installing libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn [33/66]
==> No binary for libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 10.07s.  Build: 1.87s.  Install: 0.37s.  Post-install: 0.04s.  Total: 12.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
==> Installing autoconf-2.69-wpdw4lireicp2xnpmnbdhjymfpclpaod [34/66]
==> No binary for autoconf-2.69-wpdw4lireicp2xnpmnbdhjymfpclpaod found: installing from source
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
==> autoconf: Successfully installed autoconf-2.69-wpdw4lireicp2xnpmnbdhjymfpclpaod
  Stage: 1.00s.  Autoreconf: 0.00s.  Configure: 2.28s.  Build: 1.30s.  Install: 0.57s.  Post-install: 0.05s.  Total: 5.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-wpdw4lireicp2xnpmnbdhjymfpclpaod
==> Installing hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm [35/66]
==> No binary for hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 24.04s.  Build: 6.11s.  Install: 1.46s.  Post-install: 0.10s.  Total: 32.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm
==> Installing bison-3.8.2-tc2i5afo6fqyoywqkct7wtzkxlbm5jxu [36/66]
==> No binary for bison-3.8.2-tc2i5afo6fqyoywqkct7wtzkxlbm5jxu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-tc2i5afo6fqyoywqkct7wtzkxlbm5jxu
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 43.92s.  Build: 2.01s.  Install: 1.68s.  Post-install: 0.08s.  Total: 48.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-tc2i5afo6fqyoywqkct7wtzkxlbm5jxu
==> Installing texinfo-7.0.3-zfnz3wifbu2v7pojkyxini3ut6etzfnx [37/66]
==> No binary for texinfo-7.0.3-zfnz3wifbu2v7pojkyxini3ut6etzfnx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-zfnz3wifbu2v7pojkyxini3ut6etzfnx
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 36.48s.  Build: 3.91s.  Install: 1.70s.  Post-install: 0.10s.  Total: 43.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-zfnz3wifbu2v7pojkyxini3ut6etzfnx
==> Installing curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof [38/66]
==> No binary for curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 36.24s.  Build: 6.96s.  Install: 1.00s.  Post-install: 0.09s.  Total: 45.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
==> Installing automake-1.16.5-4kh5ymmfhfa744qbcy3u5mvas4c3hfzd [39/66]
==> No binary for automake-1.16.5-4kh5ymmfhfa744qbcy3u5mvas4c3hfzd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-4kh5ymmfhfa744qbcy3u5mvas4c3hfzd
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 3.55s.  Build: 0.44s.  Install: 0.29s.  Post-install: 0.05s.  Total: 5.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-4kh5ymmfhfa744qbcy3u5mvas4c3hfzd
==> Installing krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu [40/66]
==> No binary for krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 28.67s.  Build: 17.42s.  Install: 2.32s.  Post-install: 0.07s.  Total: 49.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
==> Installing cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh [41/66]
==> No binary for cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/08f71a106036bf051f692760ef9558c0577c42ac39e96ba097e7662bd4158d8e.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh
  Stage: 0.92s.  Bootstrap: 1m 12.01s.  Build: 1m 9.81s.  Install: 1.66s.  Post-install: 0.42s.  Total: 2m 24.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh
==> Installing numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn [42/66]
==> No binary for numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
  Stage: 0.27s.  Autoreconf: 4.71s.  Configure: 5.21s.  Build: 1.50s.  Install: 0.55s.  Post-install: 0.04s.  Total: 12.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
==> Installing gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw [43/66]
==> No binary for gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw
  Stage: 0.78s.  Autoreconf: 6.22s.  Configure: 28.73s.  Build: 10.89s.  Install: 1.08s.  Post-install: 0.04s.  Total: 47.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw
==> Installing libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty [44/66]
==> No binary for libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
  Stage: 0.32s.  Autoreconf: 5.36s.  Configure: 19.48s.  Build: 3.57s.  Install: 0.78s.  Post-install: 0.05s.  Total: 29.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
==> Installing openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy [45/66]
==> No binary for openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 52.28s.  Build: 3.08s.  Install: 0.37s.  Post-install: 0.05s.  Total: 56.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
==> Installing superlu-5.3.0-mv4avfnbxyzshxaqo7x4dslinplz3vlf [46/66]
==> No binary for superlu-5.3.0-mv4avfnbxyzshxaqo7x4dslinplz3vlf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-mv4avfnbxyzshxaqo7x4dslinplz3vlf
  Stage: 0.40s.  Cmake: 1.24s.  Build: 1.49s.  Install: 0.18s.  Post-install: 0.05s.  Total: 3.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-mv4avfnbxyzshxaqo7x4dslinplz3vlf
==> Installing metis-5.1.0-mgifhwipnsitz6mwjch3nwfnm32ebqev [47/66]
==> No binary for metis-5.1.0-mgifhwipnsitz6mwjch3nwfnm32ebqev found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-mgifhwipnsitz6mwjch3nwfnm32ebqev
  Stage: 0.43s.  Cmake: 1.06s.  Build: 1.58s.  Install: 0.21s.  Post-install: 0.04s.  Total: 3.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-mgifhwipnsitz6mwjch3nwfnm32ebqev
==> Installing eigen-3.4.0-5qzg52busmbej5ib2lctyiohvsbldpea [48/66]
==> No binary for eigen-3.4.0-5qzg52busmbej5ib2lctyiohvsbldpea found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-5qzg52busmbej5ib2lctyiohvsbldpea
  Stage: 0.68s.  Cmake: 9.78s.  Build: 0.20s.  Install: 0.40s.  Post-install: 0.10s.  Total: 11.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-5qzg52busmbej5ib2lctyiohvsbldpea
==> Installing snappy-1.1.10-gkplr3e5xtrdbwyr65fmjgjiuudeiben [49/66]
==> No binary for snappy-1.1.10-gkplr3e5xtrdbwyr65fmjgjiuudeiben found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-gkplr3e5xtrdbwyr65fmjgjiuudeiben
  Stage: 0.30s.  Cmake: 4.05s.  Build: 1.22s.  Install: 0.09s.  Post-install: 0.04s.  Total: 5.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-gkplr3e5xtrdbwyr65fmjgjiuudeiben
==> Installing libaec-1.0.6-a22mlu6wibqxhxzobg6icmh75xohufmg [50/66]
==> No binary for libaec-1.0.6-a22mlu6wibqxhxzobg6icmh75xohufmg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-a22mlu6wibqxhxzobg6icmh75xohufmg
  Stage: 0.67s.  Cmake: 0.79s.  Build: 0.91s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-a22mlu6wibqxhxzobg6icmh75xohufmg
==> Installing mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7 [51/66]
==> No binary for mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7
  Stage: 0.62s.  Autoreconf: 9.79s.  Configure: 15.32s.  Build: 5.74s.  Install: 0.56s.  Post-install: 0.05s.  Total: 32.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7
==> Installing pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525 [52/66]
==> No binary for pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 40.92s.  Build: 1m 3.64s.  Install: 5.29s.  Post-install: 0.07s.  Total: 1m 50.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525
==> Installing c-blosc-1.21.5-v565a3q4p7pkocftrtishmoj6qqspc6l [53/66]
==> No binary for c-blosc-1.21.5-v565a3q4p7pkocftrtishmoj6qqspc6l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-v565a3q4p7pkocftrtishmoj6qqspc6l
  Stage: 0.38s.  Cmake: 0.61s.  Build: 0.79s.  Install: 0.13s.  Post-install: 0.04s.  Total: 2.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-v565a3q4p7pkocftrtishmoj6qqspc6l
==> Installing suite-sparse-5.13.0-kpuz5odic3tznxlwybaelaunpq6lkdpe [54/66]
==> No binary for suite-sparse-5.13.0-kpuz5odic3tznxlwybaelaunpq6lkdpe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-kpuz5odic3tznxlwybaelaunpq6lkdpe
  Stage: 2.15s.  Install: 18.69s.  Post-install: 0.06s.  Total: 21.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-kpuz5odic3tznxlwybaelaunpq6lkdpe
==> Installing openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj [55/66]
==> No binary for openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj
  Stage: 2.47s.  Autoreconf: 0.00s.  Configure: 3m 40.08s.  Build: 3m 21.37s.  Install: 25.90s.  Post-install: 0.13s.  Total: 7m 30.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj
==> Installing hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e [56/66]
==> No binary for hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e
  Stage: 1.90s.  Cmake: 21.52s.  Build: 22.89s.  Install: 0.66s.  Post-install: 0.18s.  Total: 47.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e
==> Installing parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz [57/66]
==> No binary for parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 32.13s.  Build: 33.76s.  Install: 1.65s.  Post-install: 0.07s.  Total: 1m 8.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz
==> Installing parmetis-4.0.3-3odprwc4eklbfuxp4mxoblhryvwhgm6p [58/66]
==> No binary for parmetis-4.0.3-3odprwc4eklbfuxp4mxoblhryvwhgm6p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-3odprwc4eklbfuxp4mxoblhryvwhgm6p
  Stage: 0.48s.  Cmake: 0.88s.  Build: 1.57s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-3odprwc4eklbfuxp4mxoblhryvwhgm6p
==> Installing arpack-ng-3.8.0-xwvstxhxipvs22noajvgg64gld733ks7 [59/66]
==> No binary for arpack-ng-3.8.0-xwvstxhxipvs22noajvgg64gld733ks7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-xwvstxhxipvs22noajvgg64gld733ks7
  Stage: 0.32s.  Cmake: 5.88s.  Build: 3.80s.  Install: 0.22s.  Post-install: 0.05s.  Total: 10.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-xwvstxhxipvs22noajvgg64gld733ks7
==> Installing cgns-4.4.0-eato3vyx5k4oxnzwxyl5uc7uxbqymoqi [60/66]
==> No binary for cgns-4.4.0-eato3vyx5k4oxnzwxyl5uc7uxbqymoqi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-eato3vyx5k4oxnzwxyl5uc7uxbqymoqi
  Stage: 0.36s.  Cmake: 2.62s.  Build: 26.70s.  Install: 0.31s.  Post-install: 0.09s.  Total: 30.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-eato3vyx5k4oxnzwxyl5uc7uxbqymoqi
==> Installing matio-1.5.17-tglj4ha4s7otowa7ovbrk7pbtmnawamp [61/66]
==> No binary for matio-1.5.17-tglj4ha4s7otowa7ovbrk7pbtmnawamp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-tglj4ha4s7otowa7ovbrk7pbtmnawamp
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 9.84s.  Build: 15.61s.  Install: 0.37s.  Post-install: 0.05s.  Total: 26.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-tglj4ha4s7otowa7ovbrk7pbtmnawamp
==> Installing netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d [62/66]
==> No binary for netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 30.41s.  Build: 15.43s.  Install: 2.05s.  Post-install: 0.06s.  Total: 49.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d
==> Installing superlu-dist-8.2.0-lnhpqvhlc4no7gzn7y7zox6742bnfg2y [63/66]
==> No binary for superlu-dist-8.2.0-lnhpqvhlc4no7gzn7y7zox6742bnfg2y found: installing from source
==> Fetching https://github.com/xiaoyeli/superlu_dist/archive/v8.2.0.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.0-lnhpqvhlc4no7gzn7y7zox6742bnfg2y
  Stage: 1.92s.  Cmake: 7.08s.  Build: 9.82s.  Install: 0.36s.  Post-install: 0.08s.  Total: 19.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.0-lnhpqvhlc4no7gzn7y7zox6742bnfg2y
==> Installing armadillo-9.800.3-ivknmunnwea2s56uwx7sb2ivl5txk7sl [64/66]
==> No binary for armadillo-9.800.3-ivknmunnwea2s56uwx7sb2ivl5txk7sl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-ivknmunnwea2s56uwx7sb2ivl5txk7sl
  Stage: 0.67s.  Cmake: 0.77s.  Build: 0.70s.  Install: 0.14s.  Post-install: 0.10s.  Total: 2.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-ivknmunnwea2s56uwx7sb2ivl5txk7sl
==> Installing trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy [65/66]
==> No binary for trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy
  Stage: 6.46s.  Cmake: 19.17s.  Build: 10m 49.56s.  Install: 3.72s.  Post-install: 1.12s.  Total: 11m 20.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy
==> Installing moris-main-vxxnnsywsjk5ytwkzkbcrtxr6xaddj3c [66/66]
==> No binary for moris-main-vxxnnsywsjk5ytwkzkbcrtxr6xaddj3c found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-vxxnnsywsjk5ytwkzkbcrtxr6xaddj3c
  Stage: 0.00s.  Cmake: 6.67s.  Build: 4m 18.21s.  Install: 5.65s.  Post-install: 2.22s.  Total: 4m 32.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-vxxnnsywsjk5ytwkzkbcrtxr6xaddj3c
==> Updating view at /projects/NT_Morph/.spack-env/view
Building MORIS version of Plato!
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
==> Installing re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o [7/79]
==> No binary for re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
  Stage: 0.52s.  Configure: 8.77s.  Build: 8.33s.  Install: 0.19s.  Post-install: 0.07s.  Total: 17.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-5qzg52busmbej5ib2lctyiohvsbldpea
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
==> Installing numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h [12/79]
==> No binary for numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 31.40s.  Build: 2.52s.  Install: 2.28s.  Post-install: 0.05s.  Total: 36.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
==> Installing libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm [13/79]
==> No binary for libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 6.84s.  Build: 0.78s.  Install: 0.35s.  Post-install: 0.04s.  Total: 8.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
==> Installing pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx [14/79]
==> No binary for pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 7.04s.  Build: 12.71s.  Install: 0.98s.  Post-install: 0.07s.  Total: 21.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
==> Installing libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5 [19/79]
==> No binary for libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
  Stage: 1.18s.  Autoreconf: 0.00s.  Configure: 9.28s.  Build: 1.28s.  Install: 0.47s.  Post-install: 0.04s.  Total: 12.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-mgifhwipnsitz6mwjch3nwfnm32ebqev
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-gkplr3e5xtrdbwyr65fmjgjiuudeiben
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-a22mlu6wibqxhxzobg6icmh75xohufmg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-mv4avfnbxyzshxaqo7x4dslinplz3vlf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
==> Installing libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5 [32/79]
==> No binary for libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 10.15s.  Build: 1.28s.  Install: 0.57s.  Post-install: 0.06s.  Total: 12.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
==> Installing sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4 [34/79]
==> No binary for sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 6.40s.  Build: 1m 0.17s.  Install: 0.29s.  Post-install: 0.06s.  Total: 1m 7.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7
==> Installing util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4 [36/79]
==> No binary for util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 27.93s.  Build: 0.91s.  Install: 0.72s.  Post-install: 0.05s.  Total: 30.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
==> Installing swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq [37/79]
==> No binary for swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 13.00s.  Build: 4.18s.  Install: 7.99s.  Post-install: 0.12s.  Total: 26.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-v565a3q4p7pkocftrtishmoj6qqspc6l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
==> Installing expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi [43/79]
==> No binary for expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 9.09s.  Build: 4.94s.  Install: 0.54s.  Post-install: 0.05s.  Total: 15.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-kpuz5odic3tznxlwybaelaunpq6lkdpe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
==> Installing netlib-lapack-3.11.0-mmvnnmifcgktbmqjzddsoecrr2krpssc [48/79]
==> No binary for netlib-lapack-3.11.0-mmvnnmifcgktbmqjzddsoecrr2krpssc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-mmvnnmifcgktbmqjzddsoecrr2krpssc
  Stage: 0.97s.  Cmake: 5.68s.  Build: 32.39s.  Install: 1.04s.  Post-install: 0.06s.  Total: 40.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-mmvnnmifcgktbmqjzddsoecrr2krpssc
==> Installing googletest-1.12.1-w43xgkniccgsbk7sjzhkp2a3venpgca7 [49/79]
==> No binary for googletest-1.12.1-w43xgkniccgsbk7sjzhkp2a3venpgca7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-w43xgkniccgsbk7sjzhkp2a3venpgca7
  Stage: 0.28s.  Cmake: 1.42s.  Build: 8.66s.  Install: 0.16s.  Post-install: 0.04s.  Total: 10.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w43xgkniccgsbk7sjzhkp2a3venpgca7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525
==> Installing python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b [51/79]
==> No binary for python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b
  Stage: 0.92s.  Configure: 1m 2.43s.  Build: 19.01s.  Install: 10.51s.  Post-install: 1.08s.  Total: 1m 34.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
==> Installing Tpmumps-3.0.4-qcoskmbrw2jcqdo5fobssiu6uts6oizz [53/79]
==> No binary for Tpmumps-3.0.4-qcoskmbrw2jcqdo5fobssiu6uts6oizz found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-qcoskmbrw2jcqdo5fobssiu6uts6oizz
  Stage: 1.28s.  Autoreconf: 0.74s.  Configure: 7.35s.  Build: 13.95s.  Install: 0.29s.  Post-install: 0.04s.  Total: 23.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qcoskmbrw2jcqdo5fobssiu6uts6oizz
==> Installing py-pip-23.1.2-snmvoidh6lcvuo3l7o2x4imggcti2rvt [54/79]
==> No binary for py-pip-23.1.2-snmvoidh6lcvuo3l7o2x4imggcti2rvt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-snmvoidh6lcvuo3l7o2x4imggcti2rvt
  Stage: 0.63s.  Install: 2.26s.  Post-install: 0.15s.  Total: 3.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-snmvoidh6lcvuo3l7o2x4imggcti2rvt
==> Installing ninja-1.11.1-ogjcyubelnde4be4otaybl36rz2jo3xg [55/79]
==> No binary for ninja-1.11.1-ogjcyubelnde4be4otaybl36rz2jo3xg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-ogjcyubelnde4be4otaybl36rz2jo3xg
  Stage: 0.26s.  Configure: 19.85s.  Install: 0.01s.  Post-install: 0.05s.  Total: 20.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-ogjcyubelnde4be4otaybl36rz2jo3xg
==> Installing esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk [56/79]
==> No binary for esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk
  Stage: 12.37s.  Install: 0.41s.  Post-install: 0.88s.  Total: 13.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
==> Installing ipopt-3.14.5-sjounkrfhtotqfonfp7fqeqpstvhkwsk [58/79]
==> No binary for ipopt-3.14.5-sjounkrfhtotqfonfp7fqeqpstvhkwsk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-sjounkrfhtotqfonfp7fqeqpstvhkwsk
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 20.45s.  Build: 1m 47.10s.  Install: 1.09s.  Post-install: 0.10s.  Total: 2m 9.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sjounkrfhtotqfonfp7fqeqpstvhkwsk
==> Installing py-wheel-0.41.2-kpvkpdocyetxfcbpll2jrvuc2qp5tdvl [59/79]
==> No binary for py-wheel-0.41.2-kpvkpdocyetxfcbpll2jrvuc2qp5tdvl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-kpvkpdocyetxfcbpll2jrvuc2qp5tdvl
  Stage: 0.29s.  Install: 0.50s.  Post-install: 0.04s.  Total: 0.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-kpvkpdocyetxfcbpll2jrvuc2qp5tdvl
==> Installing py-setuptools-68.0.0-iuitb2gkk4yts27c7urgw2pnqmtj2k6t [60/79]
==> No binary for py-setuptools-68.0.0-iuitb2gkk4yts27c7urgw2pnqmtj2k6t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-iuitb2gkk4yts27c7urgw2pnqmtj2k6t
  Stage: 0.26s.  Install: 0.82s.  Post-install: 0.13s.  Total: 1.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-iuitb2gkk4yts27c7urgw2pnqmtj2k6t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj
==> Installing py-flit-core-3.9.0-miv54fy2vpcunsmfkmwaxk77r6ak3xal [62/79]
==> No binary for py-flit-core-3.9.0-miv54fy2vpcunsmfkmwaxk77r6ak3xal found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-miv54fy2vpcunsmfkmwaxk77r6ak3xal
  Stage: 0.38s.  Install: 0.72s.  Post-install: 0.06s.  Total: 1.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-miv54fy2vpcunsmfkmwaxk77r6ak3xal
==> Installing py-cython-3.0.4-ve37jgisctcwthmts6znzdnvvtpbmhxn [63/79]
==> No binary for py-cython-3.0.4-ve37jgisctcwthmts6znzdnvvtpbmhxn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-ve37jgisctcwthmts6znzdnvvtpbmhxn
  Stage: 0.39s.  Install: 2m 35.05s.  Post-install: 0.13s.  Total: 2m 35.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-ve37jgisctcwthmts6znzdnvvtpbmhxn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-3odprwc4eklbfuxp4mxoblhryvwhgm6p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-xwvstxhxipvs22noajvgg64gld733ks7
==> Installing py-packaging-23.1-slbhh7ff2qo3erzdn7rghghynmiz7z5c [68/79]
==> No binary for py-packaging-23.1-slbhh7ff2qo3erzdn7rghghynmiz7z5c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-slbhh7ff2qo3erzdn7rghghynmiz7z5c
  Stage: 0.49s.  Install: 0.70s.  Post-install: 0.04s.  Total: 1.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-slbhh7ff2qo3erzdn7rghghynmiz7z5c
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-eato3vyx5k4oxnzwxyl5uc7uxbqymoqi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-tglj4ha4s7otowa7ovbrk7pbtmnawamp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.0-lnhpqvhlc4no7gzn7y7zox6742bnfg2y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-ivknmunnwea2s56uwx7sb2ivl5txk7sl
==> Installing py-pyproject-metadata-0.7.1-ghkxjjh36bv5r2qd6tb7nb5waed4kb3r [74/79]
==> No binary for py-pyproject-metadata-0.7.1-ghkxjjh36bv5r2qd6tb7nb5waed4kb3r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-ghkxjjh36bv5r2qd6tb7nb5waed4kb3r
  Stage: 0.24s.  Install: 0.81s.  Post-install: 0.04s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-ghkxjjh36bv5r2qd6tb7nb5waed4kb3r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy
==> Installing py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn [76/79]
==> No binary for py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn
  Stage: 1.38s.  Install: 51.65s.  Post-install: 0.23s.  Total: 53.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-vxxnnsywsjk5ytwkzkbcrtxr6xaddj3c
==> Installing nlopt-2.7.0-bd7hcgo2qid4hv6bz3ssx44ui3hcpgdu [78/79]
==> No binary for nlopt-2.7.0-bd7hcgo2qid4hv6bz3ssx44ui3hcpgdu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-bd7hcgo2qid4hv6bz3ssx44ui3hcpgdu
  Stage: 0.32s.  Cmake: 5.82s.  Build: 7.76s.  Install: 0.19s.  Post-install: 0.05s.  Total: 14.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-bd7hcgo2qid4hv6bz3ssx44ui3hcpgdu
==> Installing platoengine-develop-3zu3dornxdnkkkl3kdyzm5m7umbicbrk [79/79]
==> No binary for platoengine-develop-3zu3dornxdnkkkl3kdyzm5m7umbicbrk found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w43xgkniccgsbk7sjzhkp2a3venpgca7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-mmvnnmifcgktbmqjzddsoecrr2krpssc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-gkplr3e5xtrdbwyr65fmjgjiuudeiben
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-mgifhwipnsitz6mwjch3nwfnm32ebqev
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-5qzg52busmbej5ib2lctyiohvsbldpea
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-a22mlu6wibqxhxzobg6icmh75xohufmg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-v565a3q4p7pkocftrtishmoj6qqspc6l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qcoskmbrw2jcqdo5fobssiu6uts6oizz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-mv4avfnbxyzshxaqo7x4dslinplz3vlf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sjounkrfhtotqfonfp7fqeqpstvhkwsk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-kpuz5odic3tznxlwybaelaunpq6lkdpe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
==> Installing arborx-v1.1-zaoedqn7jkkjayzmwkxgzsocpredusff [51/72]
==> No binary for arborx-v1.1-zaoedqn7jkkjayzmwkxgzsocpredusff found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-zaoedqn7jkkjayzmwkxgzsocpredusff
  Stage: 0.36s.  Cmake: 0.37s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-zaoedqn7jkkjayzmwkxgzsocpredusff
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-bd7hcgo2qid4hv6bz3ssx44ui3hcpgdu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-xwvstxhxipvs22noajvgg64gld733ks7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-3odprwc4eklbfuxp4mxoblhryvwhgm6p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-ivknmunnwea2s56uwx7sb2ivl5txk7sl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-eato3vyx5k4oxnzwxyl5uc7uxbqymoqi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-tglj4ha4s7otowa7ovbrk7pbtmnawamp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.0-lnhpqvhlc4no7gzn7y7zox6742bnfg2y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-vxxnnsywsjk5ytwkzkbcrtxr6xaddj3c
==> Installing platoengine-develop-3zu3dornxdnkkkl3kdyzm5m7umbicbrk [71/72]
==> No binary for platoengine-develop-3zu3dornxdnkkkl3kdyzm5m7umbicbrk found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-3zu3dor

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-3zu3dor
Test project /projects/NT_Morph/engine/spack-build-3zu3dor
      Start  1: PlatoTools_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/PlatoTools_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Release/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Release/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Debug/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Debug/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/MinSizeRel/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/MinSizeRel/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/RelWithDebInfo/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/RelWithDebInfo/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Deployment/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Deployment/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Development/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Development/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Release/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Release/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Debug/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Debug/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/MinSizeRel/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/MinSizeRel/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/RelWithDebInfo/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/RelWithDebInfo/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Deployment/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Deployment/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Development/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/tools/unittest/Development/PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................***Not Run   0.00 sec
      Start  2: PlatoXMLGenerator_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................***Not Run   0.00 sec
      Start  3: Plato_Operations_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Plato_Operations_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Release/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Release/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Development/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Development/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Release/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Release/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Development/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/operations/unittest/Development/Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................***Not Run   0.00 sec
      Start  4: PlatoSu2ToExodus_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Release/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Release/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Debug/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Debug/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/MinSizeRel/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/MinSizeRel/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/RelWithDebInfo/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/RelWithDebInfo/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Deployment/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Deployment/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Development/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Development/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Release/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Release/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Debug/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Debug/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/MinSizeRel/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/MinSizeRel/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/RelWithDebInfo/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/RelWithDebInfo/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Deployment/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Deployment/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Development/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/base/src/Su2ToExodus/unittest/Development/PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................***Not Run   0.00 sec
      Start  5: PlatoMainUnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/PlatoMainUnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Development/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/services/unittest/Development/PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................***Not Run   0.00 sec
      Start  6: PlatoXTK_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/PlatoXTK_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Release/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Release/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Debug/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Debug/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/MinSizeRel/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/MinSizeRel/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/RelWithDebInfo/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/RelWithDebInfo/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Deployment/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Deployment/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Development/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Development/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Release/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Release/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Debug/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Debug/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/MinSizeRel/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/MinSizeRel/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/RelWithDebInfo/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/RelWithDebInfo/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Deployment/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Deployment/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Development/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-3zu3dor/apps/xtk/unittest/Development/PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Not Run   0.00 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................***Failed    0.02 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................***Failed    0.02 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................***Failed    0.02 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................***Failed    0.02 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................***Failed    0.02 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................***Failed    0.02 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................***Failed    0.02 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................***Failed    0.02 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed    0.02 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................***Failed    0.02 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........***Failed    0.02 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    0.02 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    0.02 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    0.02 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    0.02 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................***Failed    0.02 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed    0.02 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed    0.02 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................***Failed    0.02 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed    0.02 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.02 sec

0% tests passed, 27 tests failed out of 27

Label Time Summary:
large     =   0.06 sec*proc (4 tests)
medium    =   0.17 sec*proc (8 tests)
small     =   0.06 sec*proc (7 tests)

Total Test time (real) =   0.46 sec

The following tests FAILED:
	  1 - PlatoTools_UnitTester (Not Run)
	  2 - PlatoXMLGenerator_UnitTester (Not Run)
	  3 - Plato_Operations_UnitTester (Not Run)
	  4 - PlatoSu2ToExodus_UnitTester (Not Run)
	  5 - PlatoMainUnitTester (Not Run)
	  6 - PlatoXTK_UnitTester (Not Run)
	  7 - Analyze_CompMin3D_Restart_OC (Failed)
	  8 - Analyze_MassProp3D_MMA (Failed)
	  9 - Analyze_CompMin2D_OC (Failed)
	 10 - Analyze_CompMin3D_2Load_OC (Failed)
	 11 - Analyze_CompMin3D_MultiBlock_OC (Failed)
	 12 - Analyze_CompMin3D_Orthotropic_OC (Failed)
	 13 - Analyze_CompMin3D_2_constraints_KSAL (Failed)
	 14 - Analyze_CompMin3D_2Loads_1Performer_OC (Failed)
	 15 - Analyze_DisplacementCriterion_MMA (Failed)
	 16 - Analyze_FixedBlocks_NoEnforceBounds_OC (Failed)
	 17 - Analyze_FixedBlocks_DefaultEnforceBounds_OC (Failed)
	 18 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 19 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 20 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 21 - Analyze_Uncertain_Load_OC (Failed)
	 22 - Analyze_Thermal_Opt_MMA (Failed)
	 23 - Analyze_Tmech_Opt_MMA (Failed)
	 24 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 25 - Analyze_VolAvgTensile_MMA (Failed)
	 26 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 27 - Analyze_ParallelESP_MMA (Failed)

Test location is /projects/NT_Morph/analyze/spack-build-ryj45ch

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-ryj45ch
Building MORIS-Free Plato!
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk
 -   hxtncb4  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
[+]  zaoedqn      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  rkeqkhb      ^cmake@3.27.7%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  q2nwcbf          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  2q4ldyx              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ovybaif          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3c72u4u          ^zlib-ng@2.1.4%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fimvik6      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ev77m7t      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  mmvnnmi      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   3irf4nu      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  w43xgkn          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sjounkr          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qcoskmb              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bd7hcgo          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  uwjmufp              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vf3nrf3                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6fod3w          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   deyakld          ^openmpi@4.1.6%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  inyabga              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  wpdw4li                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
[+]  4kh5ymm                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ftrzsix                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  27xso4t              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ryv7cqg                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tc2i5af                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cskwdeg                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  mrn3ci7                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jln5sfc              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  vr4eugi                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   c3ctxxg              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  q2d5a2u                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  42gs73b          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  ogjcyub              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  26f4n3s                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ve37jgi              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  iuitb2g                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  snmvoid              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ghkxjjh              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  slbhh7f                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  miv54fy                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  kpvkpdo              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  xfr34zb      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  g2u76wx          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tfaf7zc              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xlcqgov          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6nc4rmw              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vku65h3                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pv5d4uh          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4iucyt3          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  43urn4r              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  l6rgner              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4ymiyp7              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  zl3ofoy                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  rror2o3          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  anwi7xa          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  ivlesau          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  zyuulhw          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  d45kc52          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  7m7r6nx          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xzqtcht          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jzsfpfo          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   p3d37j3      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   iivdlui          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   zdziee3              ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  my2frcb          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  f7ewj24              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2nxa5kc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   manenrq          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mgifhwi          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   lkkznl3          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  v565a3q              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  srtgw3f                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  gkplr3e                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  a22mlu6              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  nt5qsuq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  krvdqwa          ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   pcnr6kq          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rs2rpcl              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  emkfssk                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   frz3lfi          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  badqdrb          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-zaoedqn7jkkjayzmwkxgzsocpredusff
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
==> Installing boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf [14/67]
==> No binary for boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
  Stage: 16.33s.  Install: 47.49s.  Post-install: 1.76s.  Total: 1m 5.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-mgifhwipnsitz6mwjch3nwfnm32ebqev
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-mmvnnmifcgktbmqjzddsoecrr2krpssc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-gkplr3e5xtrdbwyr65fmjgjiuudeiben
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w43xgkniccgsbk7sjzhkp2a3venpgca7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-a22mlu6wibqxhxzobg6icmh75xohufmg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qcoskmbrw2jcqdo5fobssiu6uts6oizz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-v565a3q4p7pkocftrtishmoj6qqspc6l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sjounkrfhtotqfonfp7fqeqpstvhkwsk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b
==> Installing pmix-5.0.1-c3ctxxglqlrrf5pc3mm2exbg6qwf7pfu [53/67]
==> No binary for pmix-5.0.1-c3ctxxglqlrrf5pc3mm2exbg6qwf7pfu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-c3ctxxglqlrrf5pc3mm2exbg6qwf7pfu
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 38.51s.  Build: 1m 5.83s.  Install: 6.66s.  Post-install: 0.10s.  Total: 1m 52.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-c3ctxxglqlrrf5pc3mm2exbg6qwf7pfu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk
==> Installing openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4 [57/67]
==> No binary for openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f7/f740994485516deb63b5311af122c265179f5328a0d857a567b85db00b11e415.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4
  Stage: 2.40s.  Autoreconf: 0.00s.  Configure: 3m 37.51s.  Build: 3m 21.47s.  Install: 26.50s.  Post-install: 0.13s.  Total: 7m 28.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-bd7hcgo2qid4hv6bz3ssx44ui3hcpgdu
==> Installing hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po [59/67]
==> No binary for hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po
  Stage: 0.36s.  Cmake: 21.58s.  Build: 22.76s.  Install: 0.67s.  Post-install: 0.17s.  Total: 45.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po
==> Installing parmetis-4.0.3-frz3lfivimzxjuam5vsunw36odzd3s5i [60/67]
==> No binary for parmetis-4.0.3-frz3lfivimzxjuam5vsunw36odzd3s5i found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-frz3lfivimzxjuam5vsunw36odzd3s5i
  Stage: 0.13s.  Cmake: 0.88s.  Build: 1.55s.  Install: 0.16s.  Post-install: 0.05s.  Total: 2.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-frz3lfivimzxjuam5vsunw36odzd3s5i
==> Installing parallel-netcdf-1.12.3-pcnr6kqhu7nww5tsbsvzf7hgs4xcyv4k [61/67]
==> No binary for parallel-netcdf-1.12.3-pcnr6kqhu7nww5tsbsvzf7hgs4xcyv4k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-pcnr6kqhu7nww5tsbsvzf7hgs4xcyv4k
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 32.23s.  Build: 33.63s.  Install: 1.62s.  Post-install: 0.07s.  Total: 1m 7.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-pcnr6kqhu7nww5tsbsvzf7hgs4xcyv4k
==> Installing matio-1.5.17-manenrq5r2pskb74yhgrdt2l6z36sznv [62/67]
==> No binary for matio-1.5.17-manenrq5r2pskb74yhgrdt2l6z36sznv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-manenrq5r2pskb74yhgrdt2l6z36sznv
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 9.93s.  Build: 15.56s.  Install: 0.34s.  Post-install: 0.05s.  Total: 26.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-manenrq5r2pskb74yhgrdt2l6z36sznv
==> Installing cgns-4.4.0-iivdluiom5wukc54vl5khen7axq7isuy [63/67]
==> No binary for cgns-4.4.0-iivdluiom5wukc54vl5khen7axq7isuy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-iivdluiom5wukc54vl5khen7axq7isuy
  Stage: 0.07s.  Cmake: 2.64s.  Build: 26.46s.  Install: 0.32s.  Post-install: 0.05s.  Total: 29.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-iivdluiom5wukc54vl5khen7axq7isuy
==> Installing netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk [64/67]
==> No binary for netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 30.35s.  Build: 15.40s.  Install: 2.02s.  Post-install: 0.06s.  Total: 48.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk
==> Installing trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn [65/67]
==> No binary for trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn
  Stage: 2.72s.  Cmake: 18.15s.  Build: 10m 39.39s.  Install: 3.68s.  Post-install: 1.01s.  Total: 11m 5.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn
==> Installing platoengine-develop-3irf4nu2ryoyxrbztwzgwl3okdydxdfr [66/67]
==> No binary for platoengine-develop-3irf4nu2ryoyxrbztwzgwl3okdydxdfr found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-3irf4nu

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-3irf4nu
Test project /projects/NT_Morph/engine/spack-build-3irf4nu
      Start  1: PlatoTools_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/PlatoTools_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Release/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Release/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Debug/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Debug/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/MinSizeRel/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/MinSizeRel/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/RelWithDebInfo/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/RelWithDebInfo/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Deployment/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Deployment/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Development/PlatoTools_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Development/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Release/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Release/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Debug/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Debug/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/MinSizeRel/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/MinSizeRel/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/RelWithDebInfo/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/RelWithDebInfo/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Deployment/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Deployment/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Development/PlatoTools_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/tools/unittest/Development/PlatoTools_UnitTester
 1/26 Test  #1: PlatoTools_UnitTester .................................***Not Run   0.00 sec
      Start  2: PlatoXMLGenerator_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
 2/26 Test  #2: PlatoXMLGenerator_UnitTester ..........................***Not Run   0.00 sec
      Start  3: Plato_Operations_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Plato_Operations_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Release/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Release/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Development/Plato_Operations_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Development/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Release/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Release/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Development/Plato_Operations_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/operations/unittest/Development/Plato_Operations_UnitTester
 3/26 Test  #3: Plato_Operations_UnitTester ...........................***Not Run   0.00 sec
      Start  4: PlatoSu2ToExodus_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Release/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Release/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Debug/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Debug/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/MinSizeRel/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/MinSizeRel/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/RelWithDebInfo/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/RelWithDebInfo/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Deployment/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Deployment/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Development/PlatoSu2ToExodus_UnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Development/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Release/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Release/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Debug/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Debug/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/MinSizeRel/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/MinSizeRel/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/RelWithDebInfo/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/RelWithDebInfo/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Deployment/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Deployment/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Development/PlatoSu2ToExodus_UnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/base/src/Su2ToExodus/unittest/Development/PlatoSu2ToExodus_UnitTester
 4/26 Test  #4: PlatoSu2ToExodus_UnitTester ...........................***Not Run   0.00 sec
      Start  5: PlatoMainUnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/PlatoMainUnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Development/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-3irf4nu/apps/services/unittest/Development/PlatoMainUnitTester
 5/26 Test  #5: PlatoMainUnitTester ...................................***Not Run   0.00 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/26 Test  #6: Analyze_CompMin3D_Restart_OC ..........................***Failed    0.02 sec
      Start  7: Analyze_MassProp3D_MMA
 7/26 Test  #7: Analyze_MassProp3D_MMA ................................***Failed    0.02 sec
      Start  8: Analyze_CompMin2D_OC
 8/26 Test  #8: Analyze_CompMin2D_OC ..................................***Failed    0.02 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/26 Test  #9: Analyze_CompMin3D_2Load_OC ............................***Failed    0.02 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/26 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................***Failed    0.02 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/26 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................***Failed    0.02 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/26 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................***Failed    0.02 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/26 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................***Failed    0.02 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/26 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed    0.02 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/26 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................***Failed    0.02 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/26 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........***Failed    0.02 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/26 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    0.02 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/26 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    0.02 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/26 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    0.02 sec
      Start 20: Analyze_Uncertain_Load_OC
20/26 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    0.02 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/26 Test #21: Analyze_Thermal_Opt_MMA ...............................***Failed    0.02 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/26 Test #22: Analyze_Tmech_Opt_MMA .................................***Failed    0.02 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/26 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed    0.02 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/26 Test #24: Analyze_VolAvgTensile_MMA .............................***Failed    0.02 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/26 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed    0.02 sec
      Start 26: Analyze_ParallelESP_MMA
26/26 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.02 sec

0% tests passed, 26 tests failed out of 26

Label Time Summary:
large     =   0.06 sec*proc (4 tests)
medium    =   0.17 sec*proc (8 tests)
small     =   0.06 sec*proc (7 tests)

Total Test time (real) =   0.47 sec

The following tests FAILED:
	  1 - PlatoTools_UnitTester (Not Run)
	  2 - PlatoXMLGenerator_UnitTester (Not Run)
	  3 - Plato_Operations_UnitTester (Not Run)
	  4 - PlatoSu2ToExodus_UnitTester (Not Run)
	  5 - PlatoMainUnitTester (Not Run)
	  6 - Analyze_CompMin3D_Restart_OC (Failed)
	  7 - Analyze_MassProp3D_MMA (Failed)
	  8 - Analyze_CompMin2D_OC (Failed)
	  9 - Analyze_CompMin3D_2Load_OC (Failed)
	 10 - Analyze_CompMin3D_MultiBlock_OC (Failed)
	 11 - Analyze_CompMin3D_Orthotropic_OC (Failed)
	 12 - Analyze_CompMin3D_2_constraints_KSAL (Failed)
	 13 - Analyze_CompMin3D_2Loads_1Performer_OC (Failed)
	 14 - Analyze_DisplacementCriterion_MMA (Failed)
	 15 - Analyze_FixedBlocks_NoEnforceBounds_OC (Failed)
	 16 - Analyze_FixedBlocks_DefaultEnforceBounds_OC (Failed)
	 17 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 18 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 19 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 20 - Analyze_Uncertain_Load_OC (Failed)
	 21 - Analyze_Thermal_Opt_MMA (Failed)
	 22 - Analyze_Tmech_Opt_MMA (Failed)
	 23 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 24 - Analyze_VolAvgTensile_MMA (Failed)
	 25 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 26 - Analyze_ParallelESP_MMA (Failed)

Test location is /projects/NT_Morph/analyze/spack-build-hxtncb4

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-hxtncb4
Building CUDA Plato!
==> Adding platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^cuda@11.8 ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^cuda@11.8 ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   yeb5vr3  platoanalyze@develop%gcc@11.4.0+amgx+cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   kr4ihvd      ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
 -   vk5vcjb          ^openmpi@4.1.6%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  inyabga              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  wpdw4li                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
[+]  4kh5ymm                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ftrzsix                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  27xso4t              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ryv7cqg                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tc2i5af                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cskwdeg                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  mrn3ci7                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jln5sfc              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  vr4eugi                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   r47f3ng              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  q2d5a2u                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zaoedqn      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  rkeqkhb      ^cmake@3.27.7%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  q2nwcbf          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  2q4ldyx              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ovybaif          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3c72u4u          ^zlib-ng@2.1.4%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6vjwveg      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  l6rgner          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  43urn4r              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  fimvik6      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ev77m7t      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  mmvnnmi      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   2ure6n3      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  w43xgkn          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sjounkr          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qcoskmb              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bd7hcgo          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  uwjmufp              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vf3nrf3                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6fod3w          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  42gs73b          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  ogjcyub              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  26f4n3s                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ve37jgi              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  iuitb2g                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  snmvoid              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ghkxjjh              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  slbhh7f                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  miv54fy                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  kpvkpdo              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  xfr34zb      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  g2u76wx          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tfaf7zc              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xlcqgov          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6nc4rmw              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vku65h3                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pv5d4uh          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4iucyt3          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4ymiyp7              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  zl3ofoy                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  rror2o3          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  anwi7xa          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  ivlesau          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  zyuulhw          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  d45kc52          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  7m7r6nx          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xzqtcht          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jzsfpfo          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2wfzpkl      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   ptbw466          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   nbtor4l              ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   omoefkb          ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  f7ewj24              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2nxa5kc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ihx2srv          ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   274pw3o          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mgifhwi          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   grxnp4q          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  v565a3q              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  srtgw3f                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  gkplr3e                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  a22mlu6              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  nt5qsuq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  krvdqwa          ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   inpkr44          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rs2rpcl              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  emkfssk                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vt25lb2          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  badqdrb          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-gkplr3e5xtrdbwyr65fmjgjiuudeiben
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-zaoedqn7jkkjayzmwkxgzsocpredusff
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w43xgkniccgsbk7sjzhkp2a3venpgca7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-a22mlu6wibqxhxzobg6icmh75xohufmg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-mmvnnmifcgktbmqjzddsoecrr2krpssc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-mgifhwipnsitz6mwjch3nwfnm32ebqev
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qcoskmbrw2jcqdo5fobssiu6uts6oizz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-v565a3q4p7pkocftrtishmoj6qqspc6l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
==> Installing cuda-11.8.0-6vjwvegiiuejqhoscp4qdprk4fdkmzj2 [45/70]
==> No binary for cuda-11.8.0-6vjwvegiiuejqhoscp4qdprk4fdkmzj2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-6vjwvegiiuejqhoscp4qdprk4fdkmzj2
  Stage: 1m 6.81s.  Install: 1m 58.60s.  Post-install: 10.83s.  Total: 3m 16.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-6vjwvegiiuejqhoscp4qdprk4fdkmzj2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sjounkrfhtotqfonfp7fqeqpstvhkwsk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.7-rkeqkhb6plqdpfe3qn5jn4w7ny3mcfuh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
==> Installing hwloc-2.9.1-omoefkbdciavr2pxacaogbhjvkpah2j2 [51/70]
==> No binary for hwloc-2.9.1-omoefkbdciavr2pxacaogbhjvkpah2j2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-omoefkbdciavr2pxacaogbhjvkpah2j2
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 1m 23.18s.  Build: 6.13s.  Install: 1.46s.  Post-install: 0.10s.  Total: 1m 31.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-omoefkbdciavr2pxacaogbhjvkpah2j2
==> Installing kokkos-nvcc-wrapper-4.1.00-ihx2srvsn6jk7fgg4p4xjmf2iuzev7u5 [52/70]
==> No binary for kokkos-nvcc-wrapper-4.1.00-ihx2srvsn6jk7fgg4p4xjmf2iuzev7u5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-ihx2srvsn6jk7fgg4p4xjmf2iuzev7u5
  Stage: 0.47s.  Install: 0.00s.  Post-install: 0.05s.  Total: 0.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-ihx2srvsn6jk7fgg4p4xjmf2iuzev7u5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b
==> Installing pmix-5.0.1-r47f3ngz3alxeixd32a43zgndch2q33u [55/70]
==> No binary for pmix-5.0.1-r47f3ngz3alxeixd32a43zgndch2q33u found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-r47f3ngz3alxeixd32a43zgndch2q33u
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 38.63s.  Build: 1m 5.59s.  Install: 6.63s.  Post-install: 0.10s.  Total: 1m 51.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-r47f3ngz3alxeixd32a43zgndch2q33u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn
==> Installing openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i [59/70]
==> No binary for openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f7/f740994485516deb63b5311af122c265179f5328a0d857a567b85db00b11e415.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i
  Stage: 2.05s.  Autoreconf: 0.00s.  Configure: 3m 37.87s.  Build: 3m 22.44s.  Install: 26.45s.  Post-install: 0.13s.  Total: 7m 29.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-bd7hcgo2qid4hv6bz3ssx44ui3hcpgdu
==> Installing amgx-2.3.0-kr4ihvduoxasaeg6ptorpewnzilhbs5g [61/70]
==> No binary for amgx-2.3.0-kr4ihvduoxasaeg6ptorpewnzilhbs5g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-kr4ihvduoxasaeg6ptorpewnzilhbs5g
  Stage: 0.51s.  Cmake: 4.73s.  Build: 3m 33.75s.  Install: 1.44s.  Post-install: 0.68s.  Total: 3m 41.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-kr4ihvduoxasaeg6ptorpewnzilhbs5g
==> Installing parallel-netcdf-1.12.3-inpkr44agbjkp72iqywpqesesmv4pe3n [62/70]
==> No binary for parallel-netcdf-1.12.3-inpkr44agbjkp72iqywpqesesmv4pe3n found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-inpkr44agbjkp72iqywpqesesmv4pe3n
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 32.55s.  Build: 33.61s.  Install: 1.63s.  Post-install: 0.07s.  Total: 1m 8.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-inpkr44agbjkp72iqywpqesesmv4pe3n
==> Installing hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk [63/70]
==> No binary for hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk
  Stage: 0.34s.  Cmake: 21.63s.  Build: 22.77s.  Install: 0.67s.  Post-install: 0.17s.  Total: 45.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk
==> Installing parmetis-4.0.3-vt25lb2hchlyccxol72dhosglznlydjf [64/70]
==> No binary for parmetis-4.0.3-vt25lb2hchlyccxol72dhosglznlydjf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-vt25lb2hchlyccxol72dhosglznlydjf
  Stage: 0.12s.  Cmake: 0.91s.  Build: 1.56s.  Install: 0.15s.  Post-install: 0.05s.  Total: 2.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-vt25lb2hchlyccxol72dhosglznlydjf
==> Installing cgns-4.4.0-ptbw466olenlrtp55k3766ywmbn4ab36 [65/70]
==> No binary for cgns-4.4.0-ptbw466olenlrtp55k3766ywmbn4ab36 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-ptbw466olenlrtp55k3766ywmbn4ab36
  Stage: 0.08s.  Cmake: 2.58s.  Build: 26.85s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ptbw466olenlrtp55k3766ywmbn4ab36
==> Installing netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj [66/70]
==> No binary for netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 30.74s.  Build: 15.58s.  Install: 2.05s.  Post-install: 0.06s.  Total: 48.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj
==> Installing matio-1.5.17-274pw3o2dtx2xg7hracd2qjuobvp2pqa [67/70]
==> No binary for matio-1.5.17-274pw3o2dtx2xg7hracd2qjuobvp2pqa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-274pw3o2dtx2xg7hracd2qjuobvp2pqa
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 9.98s.  Build: 15.68s.  Install: 0.36s.  Post-install: 0.05s.  Total: 26.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-274pw3o2dtx2xg7hracd2qjuobvp2pqa
==> Installing trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i [68/70]
==> No binary for trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i
  Stage: 2.94s.  Cmake: 44.85s.  Build: 28m 11.83s.  Install: 4.42s.  Post-install: 1.25s.  Total: 29m 5.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i
==> Installing platoengine-develop-2ure6n3gbdo3bxs3froomxuccdv6aqdv [69/70]
==> No binary for platoengine-develop-2ure6n3gbdo3bxs3froomxuccdv6aqdv found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-2ure6n3gbdo3bxs3froomxuccdv6aqdv
  Stage: 0.00s.  Cmake: 12.29s.  Build: 3m 35.06s.  Install: 0.71s.  Post-install: 0.28s.  Total: 3m 48.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-2ure6n3gbdo3bxs3froomxuccdv6aqdv
==> Installing platoanalyze-develop-yeb5vr3ksnv5m55eszfsefdimpifv3jr [70/70]
==> No binary for platoanalyze-develop-yeb5vr3ksnv5m55eszfsefdimpifv3jr found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-yeb5vr3ksnv5m55eszfsefdimpifv3jr
  Stage: 0.00s.  Cmake: 4.24s.  Build: 19m 4.91s.  Install: 1.24s.  Post-install: 0.70s.  Total: 19m 11.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-yeb5vr3ksnv5m55eszfsefdimpifv3jr
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-2ure6n3

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-2ure6n3
Test project /projects/NT_Morph/engine/spack-build-2ure6n3
      Start  1: PlatoTools_UnitTester
 1/26 Test  #1: PlatoTools_UnitTester .................................   Passed    0.33 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/26 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    1.22 sec
      Start  3: Plato_Operations_UnitTester
 3/26 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.39 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/26 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.03 sec
      Start  5: PlatoMainUnitTester
 5/26 Test  #5: PlatoMainUnitTester ...................................   Passed   21.62 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/26 Test  #6: Analyze_CompMin3D_Restart_OC ..........................***Failed    5.67 sec
      Start  7: Analyze_MassProp3D_MMA
 7/26 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  102.45 sec
      Start  8: Analyze_CompMin2D_OC
 8/26 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    7.27 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/26 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   34.46 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/26 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.10 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/26 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   32.04 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/26 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed   58.91 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/26 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.35 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/26 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed   74.52 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/26 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   74.07 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/26 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   74.27 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/26 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    2.66 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/26 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    2.68 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/26 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    2.70 sec
      Start 20: Analyze_Uncertain_Load_OC
20/26 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    1.89 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/26 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   64.70 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/26 Test #22: Analyze_Tmech_Opt_MMA .................................***Failed  169.82 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/26 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  171.45 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/26 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    7.30 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/26 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   42.64 sec
      Start 26: Analyze_ParallelESP_MMA
26/26 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.45 sec

62% tests passed, 10 tests failed out of 26

Label Time Summary:
large     = 299.63 sec*proc (4 tests)
medium    = 307.93 sec*proc (8 tests)
small     =  23.72 sec*proc (7 tests)

Total Test time (real) = 968.03 sec

The following tests FAILED:
	  6 - Analyze_CompMin3D_Restart_OC (Failed)
	 14 - Analyze_DisplacementCriterion_MMA (Failed)
	 17 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 18 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 19 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 20 - Analyze_Uncertain_Load_OC (Failed)
	 22 - Analyze_Tmech_Opt_MMA (Failed)
	 23 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 25 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 26 - Analyze_ParallelESP_MMA (Failed)

Test location is /projects/NT_Morph/analyze/spack-build-yeb5vr3

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3
Test project /projects/NT_Morph/analyze/spack-build-yeb5vr3
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    3.02 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    3.82 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    3.06 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................***Failed    3.02 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    1.14 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    1.13 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.31 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................***Failed    3.03 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................***Failed    3.05 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................***Failed    3.07 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.30 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.29 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    1.10 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................***Failed    3.03 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    3.03 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    3.05 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    3.05 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    3.05 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    3.02 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    3.05 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    3.04 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    3.05 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    3.04 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    3.02 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    2.46 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    3.04 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    3.04 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    3.06 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    1.13 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................   Passed    9.52 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

32% tests passed, 21 tests failed out of 31

Total Test time (real) =  82.08 sec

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
