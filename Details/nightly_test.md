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
==> Spec moris@=main already configured for development
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /projects/NT_Morph
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
 -   ddkjiqn  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   xt4ziva      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   2ritigc      ^cmake@3.27.8%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   q2nwcbf          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   2q4ldyx              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ovybaif          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3c72u4u          ^zlib-ng@2.1.4%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fimvik6      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ev77m7t      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   sm34ybl      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ovhoc3a      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   q6alekf          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   pl2eypz          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   5tlrgwr          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4pnuozs              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2ah7vky          ^moris@main%gcc@11.4.0+default~examples~gcmma~ipo~lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   7vcwdgr              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   fwpvn2z              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   3xc2xwb              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   kzboaqu              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   xkbumct          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   sz6ae7p      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   idy7xd5          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ccg7mtv          ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   my2frcb          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   f7ewj24              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2nxa5kc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xuret5e          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vqwhg3e          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   gyvxutr          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   u3n6534              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   srtgw3f                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   jaqmdwk                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7aodtz2              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   nt5qsuq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   krvdqwa          ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   fq7cpo3          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rs2rpcl              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   emkfssk                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vnbujxs          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   b55fnaw          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   g6y7nnt              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   2j7ztpc              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   h75ajr6                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zfnz3wi                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   erxbc4q          ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   badqdrb          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al [1/66]
==> No binary for gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
  Stage: 0.56s.  Install: 17.62s.  Post-install: 0.03s.  Total: 18.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/66]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.31s.  Install: 0.00s.  Post-install: 0.05s.  Total: 0.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 [3/66]
==> No binary for boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
  Stage: 22.72s.  Install: 1m 14.89s.  Post-install: 1.78s.  Total: 1m 39.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
==> Installing libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh [4/66]
==> No binary for libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 22.06s.  Build: 7.86s.  Install: 1.30s.  Post-install: 0.06s.  Total: 32.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
==> Installing findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5 [5/66]
==> No binary for findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 1m 0.40s.  Build: 3.30s.  Install: 1.74s.  Post-install: 0.07s.  Total: 1m 6.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-cskwdegxrcoysr5cw46b2kique37kgv5
==> Installing xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk [6/66]
==> No binary for xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 12.76s.  Build: 3.72s.  Install: 2.34s.  Post-install: 0.06s.  Total: 19.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
==> Installing libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc [7/66]
==> No binary for libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 7.57s.  Build: 0.85s.  Install: 0.22s.  Post-install: 0.04s.  Total: 9.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
==> Installing lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx [8/66]
==> No binary for lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
  Stage: 0.35s.  Edit: 0.00s.  Build: 1.39s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
==> Installing zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg [9/66]
==> No binary for zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
  Stage: 0.34s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.26s.  Post-install: 0.04s.  Total: 13.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
==> Installing pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23 [10/66]
==> No binary for pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 5.13s.  Build: 1.30s.  Install: 0.43s.  Post-install: 0.04s.  Total: 7.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
==> Installing zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs [11/66]
==> No binary for zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
  Stage: 0.54s.  Edit: 0.73s.  Build: 0.54s.  Install: 0.17s.  Post-install: 0.03s.  Total: 2.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
==> Installing autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7 [12/66]
==> No binary for autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 1.57s.  Build: 0.04s.  Install: 0.22s.  Post-install: 0.10s.  Total: 2.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-h75ajr6wzvv3wv2bx6mxstm2ehdzrbt7
==> Installing zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl [13/66]
==> No binary for zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a0/a0293475e6a44a3f6c045229fe50f69dc0eebc62a42405a51f19d46a5541e77a.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 4.79s.  Build: 0.98s.  Install: 0.11s.  Post-install: 0.04s.  Total: 6.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl
==> Installing berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws [14/66]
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
  Stage: 1.29s.  Autoreconf: 0.00s.  Configure: 22.38s.  Build: 5.69s.  Install: 0.85s.  Post-install: 0.05s.  Total: 30.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws
==> Installing util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy [15/66]
==> No binary for util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 1.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-2nxa5kcpzdkklprnlt7hnqmswn44fkvy
==> Installing diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j [16/66]
==> No binary for diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 40.96s.  Build: 1.79s.  Install: 0.90s.  Post-install: 0.05s.  Total: 44.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-tfaf7zccn2l6fa2omhhd3yvucbrk2f5j
==> Installing ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64 [17/66]
==> No binary for ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 39.37s.  Build: 14.52s.  Install: 6.73s.  Post-install: 0.32s.  Total: 1m 1.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
==> Installing nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt [18/66]
==> No binary for nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 15.57s.  Build: 3.02s.  Install: 0.59s.  Post-install: 0.04s.  Total: 19.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
==> Installing libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd [19/66]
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
  Stage: 1.18s.  Autoreconf: 0.00s.  Configure: 9.36s.  Build: 5.21s.  Install: 0.51s.  Post-install: 0.06s.  Total: 16.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
==> Installing pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl [20/66]
==> No binary for pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
  Stage: 0.21s.  Edit: 0.00s.  Build: 1.19s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
==> Installing m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu [21/66]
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
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 51.91s.  Build: 3.50s.  Install: 0.92s.  Post-install: 0.05s.  Total: 56.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu
==> Installing bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq [22/66]
==> No binary for bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
  Stage: 0.33s.  Install: 1.89s.  Post-install: 0.04s.  Total: 2.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
==> Installing readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde [23/66]
==> No binary for readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 9.86s.  Build: 1.14s.  Install: 0.20s.  Post-install: 0.04s.  Total: 11.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
==> Installing libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus [24/66]
==> No binary for libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 10.82s.  Build: 1.95s.  Install: 0.35s.  Post-install: 0.04s.  Total: 13.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
==> Installing libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn [25/66]
==> No binary for libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 12.02s.  Build: 1.55s.  Install: 0.83s.  Post-install: 0.04s.  Total: 14.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ftrzsixcg5fkfa4lyz77gvb3jogf4hyn
==> Installing tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3 [26/66]
==> No binary for tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 48.41s.  Build: 3.80s.  Install: 0.89s.  Post-install: 0.05s.  Total: 53.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
==> Installing gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o [27/66]
==> No binary for gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 8.57s.  Build: 2.19s.  Install: 1.08s.  Post-install: 0.04s.  Total: 12.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
==> Installing libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6 [28/66]
==> No binary for libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 7.98s.  Build: 1.16s.  Install: 0.36s.  Post-install: 0.03s.  Total: 9.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
==> Installing gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k [29/66]
==> No binary for gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
  Stage: 4.49s.  Autoreconf: 0.00s.  Configure: 2m 47.41s.  Build: 1m 56.74s.  Install: 27.81s.  Post-install: 0.29s.  Total: 5m 16.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
==> Installing perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7 [30/66]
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
  Stage: 1.23s.  Configure: 1m 13.67s.  Build: 25.78s.  Install: 15.41s.  Post-install: 0.37s.  Total: 1m 56.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7
==> Installing hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm [31/66]
==> No binary for hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 23.26s.  Build: 6.04s.  Install: 1.42s.  Post-install: 0.10s.  Total: 31.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm
==> Installing openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge [32/66]
==> No binary for openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
  Stage: 0.82s.  Install: 29.27s.  Post-install: 0.08s.  Total: 30.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
==> Installing autoconf-2.69-wpdw4lireicp2xnpmnbdhjymfpclpaod [33/66]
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
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 2.28s.  Build: 1.34s.  Install: 0.56s.  Post-install: 0.05s.  Total: 5.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-wpdw4lireicp2xnpmnbdhjymfpclpaod
==> Installing libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn [34/66]
==> No binary for libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 9.59s.  Build: 1.87s.  Install: 0.36s.  Post-install: 0.04s.  Total: 12.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
==> Installing texinfo-7.0.3-zfnz3wifbu2v7pojkyxini3ut6etzfnx [35/66]
==> No binary for texinfo-7.0.3-zfnz3wifbu2v7pojkyxini3ut6etzfnx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-zfnz3wifbu2v7pojkyxini3ut6etzfnx
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 36.30s.  Build: 3.88s.  Install: 1.68s.  Post-install: 0.12s.  Total: 42.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-zfnz3wifbu2v7pojkyxini3ut6etzfnx
==> Installing bison-3.8.2-tc2i5afo6fqyoywqkct7wtzkxlbm5jxu [36/66]
==> No binary for bison-3.8.2-tc2i5afo6fqyoywqkct7wtzkxlbm5jxu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-tc2i5afo6fqyoywqkct7wtzkxlbm5jxu
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 43.34s.  Build: 1.94s.  Install: 1.61s.  Post-install: 0.08s.  Total: 47.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-tc2i5afo6fqyoywqkct7wtzkxlbm5jxu
==> Installing openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2 [37/66]
==> No binary for openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.25/OpenBLAS-0.3.25.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
  Stage: 2.31s.  Edit: 0.00s.  Build: 1m 15.04s.  Install: 2.84s.  Post-install: 0.08s.  Total: 1m 20.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
==> Installing curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof [38/66]
==> No binary for curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 35.54s.  Build: 6.93s.  Install: 1.04s.  Post-install: 0.09s.  Total: 44.60s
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
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 3.48s.  Build: 0.45s.  Install: 0.29s.  Post-install: 0.05s.  Total: 4.79s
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
  Stage: 1.60s.  Autoreconf: 0.00s.  Configure: 28.53s.  Build: 17.47s.  Install: 2.27s.  Post-install: 0.07s.  Total: 50.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
==> Installing cmake-3.27.8-2ritigcnkzmlakzm3frgvvpviwastjq3 [41/66]
==> No binary for cmake-3.27.8-2ritigcnkzmlakzm3frgvvpviwastjq3 found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.8/cmake-3.27.8.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.8-2ritigcnkzmlakzm3frgvvpviwastjq3
  Stage: 3.65s.  Bootstrap: 1m 11.06s.  Build: 1m 10.35s.  Install: 1.72s.  Post-install: 0.41s.  Total: 2m 27.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.8-2ritigcnkzmlakzm3frgvvpviwastjq3
==> Installing libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty [42/66]
==> No binary for libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
  Stage: 0.37s.  Autoreconf: 5.44s.  Configure: 19.28s.  Build: 3.48s.  Install: 0.69s.  Post-install: 0.05s.  Total: 29.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
==> Installing gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw [43/66]
==> No binary for gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw
  Stage: 0.76s.  Autoreconf: 6.10s.  Configure: 28.34s.  Build: 10.90s.  Install: 1.10s.  Post-install: 0.04s.  Total: 47.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw
==> Installing numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn [44/66]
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
  Stage: 0.25s.  Autoreconf: 4.77s.  Configure: 5.20s.  Build: 1.48s.  Install: 0.54s.  Post-install: 0.04s.  Total: 12.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
==> Installing openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy [45/66]
==> No binary for openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 51.88s.  Build: 3.13s.  Install: 0.53s.  Post-install: 0.05s.  Total: 56.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
==> Installing metis-5.1.0-vqwhg3eiwyhazckojhmufsd43xdcm7pn [46/66]
==> No binary for metis-5.1.0-vqwhg3eiwyhazckojhmufsd43xdcm7pn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-vqwhg3eiwyhazckojhmufsd43xdcm7pn
  Stage: 0.49s.  Cmake: 1.13s.  Build: 1.59s.  Install: 0.18s.  Post-install: 0.04s.  Total: 3.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vqwhg3eiwyhazckojhmufsd43xdcm7pn
==> Installing snappy-1.1.10-jaqmdwkt7mjv2f7m4wfm2ilab3drrnsx [47/66]
==> No binary for snappy-1.1.10-jaqmdwkt7mjv2f7m4wfm2ilab3drrnsx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-jaqmdwkt7mjv2f7m4wfm2ilab3drrnsx
  Stage: 0.30s.  Cmake: 4.04s.  Build: 1.22s.  Install: 0.08s.  Post-install: 0.04s.  Total: 5.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-jaqmdwkt7mjv2f7m4wfm2ilab3drrnsx
==> Installing libaec-1.0.6-7aodtz2ii7nvke5yo2uyhlibl7sf3nt3 [48/66]
==> No binary for libaec-1.0.6-7aodtz2ii7nvke5yo2uyhlibl7sf3nt3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-7aodtz2ii7nvke5yo2uyhlibl7sf3nt3
  Stage: 0.35s.  Cmake: 0.76s.  Build: 0.82s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7aodtz2ii7nvke5yo2uyhlibl7sf3nt3
==> Installing eigen-3.4.0-3xc2xwb2zoseqilc2zhdvbkl77jrt7up [49/66]
==> No binary for eigen-3.4.0-3xc2xwb2zoseqilc2zhdvbkl77jrt7up found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-3xc2xwb2zoseqilc2zhdvbkl77jrt7up
  Stage: 0.70s.  Cmake: 9.48s.  Build: 0.20s.  Install: 0.40s.  Post-install: 0.10s.  Total: 10.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-3xc2xwb2zoseqilc2zhdvbkl77jrt7up
==> Installing superlu-5.3.0-kzboaquyybfqw236xjxfwmhzmqxnsahp [50/66]
==> No binary for superlu-5.3.0-kzboaquyybfqw236xjxfwmhzmqxnsahp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-kzboaquyybfqw236xjxfwmhzmqxnsahp
  Stage: 0.73s.  Cmake: 1.28s.  Build: 1.54s.  Install: 0.19s.  Post-install: 0.04s.  Total: 3.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-kzboaquyybfqw236xjxfwmhzmqxnsahp
==> Installing pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525 [51/66]
==> No binary for pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 40.45s.  Build: 1m 3.37s.  Install: 5.20s.  Post-install: 0.07s.  Total: 1m 49.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525
==> Installing mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7 [52/66]
==> No binary for mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7
  Stage: 0.68s.  Autoreconf: 9.66s.  Configure: 14.97s.  Build: 5.65s.  Install: 0.52s.  Post-install: 0.05s.  Total: 31.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7
==> Installing c-blosc-1.21.5-u3n6534ionx4pa7ctbv6lhbqihni23r7 [53/66]
==> No binary for c-blosc-1.21.5-u3n6534ionx4pa7ctbv6lhbqihni23r7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-u3n6534ionx4pa7ctbv6lhbqihni23r7
  Stage: 0.67s.  Cmake: 0.61s.  Build: 0.90s.  Install: 0.12s.  Post-install: 0.04s.  Total: 2.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-u3n6534ionx4pa7ctbv6lhbqihni23r7
==> Installing openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj [54/66]
==> No binary for openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj
  Stage: 2.86s.  Autoreconf: 0.00s.  Configure: 3m 36.15s.  Build: 3m 21.19s.  Install: 26.19s.  Post-install: 0.13s.  Total: 7m 26.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj
==> Installing suite-sparse-5.13.0-b55fnawkrzhihrczcilvjhkkedho2aja [55/66]
==> No binary for suite-sparse-5.13.0-b55fnawkrzhihrczcilvjhkkedho2aja found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-b55fnawkrzhihrczcilvjhkkedho2aja
  Stage: 2.03s.  Install: 18.50s.  Post-install: 0.06s.  Total: 20.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-b55fnawkrzhihrczcilvjhkkedho2aja
==> Installing parmetis-4.0.3-vnbujxsokiekksbwmc5ssjz3zpfc3ktj [56/66]
==> No binary for parmetis-4.0.3-vnbujxsokiekksbwmc5ssjz3zpfc3ktj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-vnbujxsokiekksbwmc5ssjz3zpfc3ktj
  Stage: 0.52s.  Cmake: 0.99s.  Build: 1.55s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-vnbujxsokiekksbwmc5ssjz3zpfc3ktj
==> Installing hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc [57/66]
==> No binary for hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc
  Stage: 1.14s.  Cmake: 21.26s.  Build: 22.63s.  Install: 0.67s.  Post-install: 0.17s.  Total: 46.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc
==> Installing parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz [58/66]
==> No binary for parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 31.89s.  Build: 33.51s.  Install: 1.57s.  Post-install: 0.11s.  Total: 1m 7.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz
==> Installing arpack-ng-3.8.0-fwpvn2z5y2nif5pfp6iqgn52l3divkhn [59/66]
==> No binary for arpack-ng-3.8.0-fwpvn2z5y2nif5pfp6iqgn52l3divkhn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-fwpvn2z5y2nif5pfp6iqgn52l3divkhn
  Stage: 0.35s.  Cmake: 5.90s.  Build: 3.79s.  Install: 0.20s.  Post-install: 0.05s.  Total: 10.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-fwpvn2z5y2nif5pfp6iqgn52l3divkhn
==> Installing superlu-dist-8.2.1-erxbc4qvyxiyopspdveksfsinte7beky [60/66]
==> No binary for superlu-dist-8.2.1-erxbc4qvyxiyopspdveksfsinte7beky found: installing from source
==> Fetching https://github.com/xiaoyeli/superlu_dist/archive/v8.2.1.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-erxbc4qvyxiyopspdveksfsinte7beky
  Stage: 1.88s.  Cmake: 7.09s.  Build: 9.63s.  Install: 0.32s.  Post-install: 0.08s.  Total: 19.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-erxbc4qvyxiyopspdveksfsinte7beky
==> Installing matio-1.5.17-xuret5ewlcouuu5wnemqjeyc67mrnnjl [61/66]
==> No binary for matio-1.5.17-xuret5ewlcouuu5wnemqjeyc67mrnnjl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-xuret5ewlcouuu5wnemqjeyc67mrnnjl
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 9.78s.  Build: 15.85s.  Install: 0.35s.  Post-install: 0.05s.  Total: 27.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-xuret5ewlcouuu5wnemqjeyc67mrnnjl
==> Installing cgns-4.4.0-idy7xd5y6uywpnpdk73j7h56gczijk7u [62/66]
==> No binary for cgns-4.4.0-idy7xd5y6uywpnpdk73j7h56gczijk7u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-idy7xd5y6uywpnpdk73j7h56gczijk7u
  Stage: 0.40s.  Cmake: 2.58s.  Build: 26.65s.  Install: 0.31s.  Post-install: 0.05s.  Total: 30.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-idy7xd5y6uywpnpdk73j7h56gczijk7u
==> Installing netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a [63/66]
==> No binary for netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 29.93s.  Build: 15.31s.  Install: 1.98s.  Post-install: 0.06s.  Total: 48.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a
==> Installing armadillo-9.800.3-7vcwdgrqs3ggkqcltjjehcttrbq5l6hs [64/66]
==> No binary for armadillo-9.800.3-7vcwdgrqs3ggkqcltjjehcttrbq5l6hs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-7vcwdgrqs3ggkqcltjjehcttrbq5l6hs
  Stage: 0.90s.  Cmake: 0.78s.  Build: 0.69s.  Install: 0.14s.  Post-install: 0.10s.  Total: 2.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-7vcwdgrqs3ggkqcltjjehcttrbq5l6hs
==> Installing trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7 [65/66]
==> No binary for trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7
  Stage: 11.82s.  Cmake: 18.98s.  Build: 10m 47.97s.  Install: 3.74s.  Post-install: 1.09s.  Total: 11m 24.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7
==> Installing moris-main-2ah7vkyenxcnmp3ekqk7tawybzbdafjh [66/66]
==> No binary for moris-main-2ah7vkyenxcnmp3ekqk7tawybzbdafjh found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-2ah7vkyenxcnmp3ekqk7tawybzbdafjh
  Stage: 0.00s.  Cmake: 6.65s.  Build: 4m 1.78s.  Install: 5.82s.  Post-install: 2.21s.  Total: 4m 16.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-2ah7vkyenxcnmp3ekqk7tawybzbdafjh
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
  Stage: 0.57s.  Configure: 8.26s.  Build: 6.83s.  Install: 0.19s.  Post-install: 0.09s.  Total: 15.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-26f4n3snf7v2tyuwypuj4rirbhhpee7o
==> Installing pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx [8/79]
==> No binary for pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 6.98s.  Build: 12.79s.  Install: 0.98s.  Post-install: 0.06s.  Total: 21.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7aodtz2ii7nvke5yo2uyhlibl7sf3nt3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-jaqmdwkt7mjv2f7m4wfm2ilab3drrnsx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-3xc2xwb2zoseqilc2zhdvbkl77jrt7up
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vqwhg3eiwyhazckojhmufsd43xdcm7pn
==> Installing libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5 [18/79]
==> No binary for libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
  Stage: 1.31s.  Autoreconf: 0.00s.  Configure: 9.11s.  Build: 1.26s.  Install: 0.47s.  Post-install: 0.04s.  Total: 12.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
==> Installing numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h [25/79]
==> No binary for numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 7.97s.  Build: 0.18s.  Install: 1.12s.  Post-install: 0.04s.  Total: 9.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
==> Installing libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm [28/79]
==> No binary for libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 6.80s.  Build: 0.73s.  Install: 0.33s.  Post-install: 0.04s.  Total: 8.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
==> Installing sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4 [29/79]
==> No binary for sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 6.40s.  Build: 1m 0.07s.  Install: 0.32s.  Post-install: 0.06s.  Total: 1m 7.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
==> Installing util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4 [33/79]
==> No binary for util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 27.75s.  Build: 0.90s.  Install: 0.69s.  Post-install: 0.05s.  Total: 30.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
==> Installing swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq [34/79]
==> No binary for swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 12.75s.  Build: 4.16s.  Install: 7.72s.  Post-install: 0.12s.  Total: 25.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-u3n6534ionx4pa7ctbv6lhbqihni23r7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-kzboaquyybfqw236xjxfwmhzmqxnsahp
==> Installing libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5 [42/79]
==> No binary for libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 10.20s.  Build: 1.27s.  Install: 0.52s.  Post-install: 0.06s.  Total: 12.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.8-2ritigcnkzmlakzm3frgvvpviwastjq3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-b55fnawkrzhihrczcilvjhkkedho2aja
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
==> Installing expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi [47/79]
==> No binary for expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 9.12s.  Build: 4.93s.  Install: 0.54s.  Post-install: 0.04s.  Total: 15.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
==> Installing netlib-lapack-3.11.0-sm34yblnqrfnli3rwgpedieo7xdpldhp [48/79]
==> No binary for netlib-lapack-3.11.0-sm34yblnqrfnli3rwgpedieo7xdpldhp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-sm34yblnqrfnli3rwgpedieo7xdpldhp
  Stage: 1.00s.  Cmake: 5.45s.  Build: 32.17s.  Install: 1.03s.  Post-install: 0.06s.  Total: 39.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-sm34yblnqrfnli3rwgpedieo7xdpldhp
==> Installing googletest-1.12.1-pl2eypzsy6xiquux6sjolfbsqzxmq2dn [49/79]
==> No binary for googletest-1.12.1-pl2eypzsy6xiquux6sjolfbsqzxmq2dn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-pl2eypzsy6xiquux6sjolfbsqzxmq2dn
  Stage: 0.51s.  Cmake: 1.35s.  Build: 8.66s.  Install: 0.16s.  Post-install: 0.04s.  Total: 10.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pl2eypzsy6xiquux6sjolfbsqzxmq2dn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
==> Installing python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b [52/79]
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
  Stage: 1.02s.  Configure: 1m 1.72s.  Build: 19.00s.  Install: 10.31s.  Post-install: 1.07s.  Total: 1m 33.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b
==> Installing Tpmumps-3.0.4-4pnuozsnxh5cgap4qsjsrpa4mtajrg7o [53/79]
==> No binary for Tpmumps-3.0.4-4pnuozsnxh5cgap4qsjsrpa4mtajrg7o found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-4pnuozsnxh5cgap4qsjsrpa4mtajrg7o
  Stage: 1.22s.  Autoreconf: 1.00s.  Configure: 7.12s.  Build: 13.71s.  Install: 0.28s.  Post-install: 0.04s.  Total: 23.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-4pnuozsnxh5cgap4qsjsrpa4mtajrg7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
==> Installing esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk [55/79]
==> No binary for esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk
  Stage: 31.51s.  Install: 0.42s.  Post-install: 0.84s.  Total: 32.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk
==> Installing py-pip-23.1.2-snmvoidh6lcvuo3l7o2x4imggcti2rvt [56/79]
==> No binary for py-pip-23.1.2-snmvoidh6lcvuo3l7o2x4imggcti2rvt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-snmvoidh6lcvuo3l7o2x4imggcti2rvt
  Stage: 0.54s.  Install: 2.27s.  Post-install: 0.15s.  Total: 3.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-snmvoidh6lcvuo3l7o2x4imggcti2rvt
==> Installing ninja-1.11.1-ogjcyubelnde4be4otaybl36rz2jo3xg [57/79]
==> No binary for ninja-1.11.1-ogjcyubelnde4be4otaybl36rz2jo3xg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-ogjcyubelnde4be4otaybl36rz2jo3xg
  Stage: 0.59s.  Configure: 19.84s.  Install: 0.02s.  Post-install: 0.09s.  Total: 20.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-ogjcyubelnde4be4otaybl36rz2jo3xg
==> Installing ipopt-3.14.5-5tlrgwrgz2dfggdnz762n26w5kopfpv2 [58/79]
==> No binary for ipopt-3.14.5-5tlrgwrgz2dfggdnz762n26w5kopfpv2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-5tlrgwrgz2dfggdnz762n26w5kopfpv2
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 14.89s.  Build: 1m 46.98s.  Install: 1.05s.  Post-install: 0.10s.  Total: 2m 3.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-5tlrgwrgz2dfggdnz762n26w5kopfpv2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj
==> Installing py-wheel-0.41.2-kpvkpdocyetxfcbpll2jrvuc2qp5tdvl [60/79]
==> No binary for py-wheel-0.41.2-kpvkpdocyetxfcbpll2jrvuc2qp5tdvl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-kpvkpdocyetxfcbpll2jrvuc2qp5tdvl
  Stage: 0.56s.  Install: 0.46s.  Post-install: 0.04s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-kpvkpdocyetxfcbpll2jrvuc2qp5tdvl
==> Installing py-setuptools-68.0.0-iuitb2gkk4yts27c7urgw2pnqmtj2k6t [61/79]
==> No binary for py-setuptools-68.0.0-iuitb2gkk4yts27c7urgw2pnqmtj2k6t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-iuitb2gkk4yts27c7urgw2pnqmtj2k6t
  Stage: 0.53s.  Install: 0.80s.  Post-install: 0.09s.  Total: 1.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-iuitb2gkk4yts27c7urgw2pnqmtj2k6t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-vnbujxsokiekksbwmc5ssjz3zpfc3ktj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-fwpvn2z5y2nif5pfp6iqgn52l3divkhn
==> Installing py-flit-core-3.9.0-miv54fy2vpcunsmfkmwaxk77r6ak3xal [66/79]
==> No binary for py-flit-core-3.9.0-miv54fy2vpcunsmfkmwaxk77r6ak3xal found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-miv54fy2vpcunsmfkmwaxk77r6ak3xal
  Stage: 0.30s.  Install: 0.70s.  Post-install: 0.06s.  Total: 1.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-miv54fy2vpcunsmfkmwaxk77r6ak3xal
==> Installing py-cython-3.0.4-ve37jgisctcwthmts6znzdnvvtpbmhxn [67/79]
==> No binary for py-cython-3.0.4-ve37jgisctcwthmts6znzdnvvtpbmhxn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-ve37jgisctcwthmts6znzdnvvtpbmhxn
  Stage: 0.76s.  Install: 2m 34.70s.  Post-install: 0.13s.  Total: 2m 35.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-ve37jgisctcwthmts6znzdnvvtpbmhxn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-erxbc4qvyxiyopspdveksfsinte7beky
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-idy7xd5y6uywpnpdk73j7h56gczijk7u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-xuret5ewlcouuu5wnemqjeyc67mrnnjl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-7vcwdgrqs3ggkqcltjjehcttrbq5l6hs
==> Installing py-packaging-23.1-slbhh7ff2qo3erzdn7rghghynmiz7z5c [73/79]
==> No binary for py-packaging-23.1-slbhh7ff2qo3erzdn7rghghynmiz7z5c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-slbhh7ff2qo3erzdn7rghghynmiz7z5c
  Stage: 0.47s.  Install: 0.61s.  Post-install: 0.04s.  Total: 1.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-slbhh7ff2qo3erzdn7rghghynmiz7z5c
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7
==> Installing py-pyproject-metadata-0.7.1-ghkxjjh36bv5r2qd6tb7nb5waed4kb3r [75/79]
==> No binary for py-pyproject-metadata-0.7.1-ghkxjjh36bv5r2qd6tb7nb5waed4kb3r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-ghkxjjh36bv5r2qd6tb7nb5waed4kb3r
  Stage: 0.17s.  Install: 0.77s.  Post-install: 0.06s.  Total: 1.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-ghkxjjh36bv5r2qd6tb7nb5waed4kb3r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-2ah7vkyenxcnmp3ekqk7tawybzbdafjh
==> Installing py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn [77/79]
==> No binary for py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn
  Stage: 1.22s.  Install: 51.55s.  Post-install: 0.23s.  Total: 53.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn
==> Installing nlopt-2.7.0-xkbumctwcpos2ee2mp5h2kuappopalhb [78/79]
==> No binary for nlopt-2.7.0-xkbumctwcpos2ee2mp5h2kuappopalhb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-xkbumctwcpos2ee2mp5h2kuappopalhb
  Stage: 0.32s.  Cmake: 5.69s.  Build: 7.77s.  Install: 0.19s.  Post-install: 0.05s.  Total: 14.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-xkbumctwcpos2ee2mp5h2kuappopalhb
==> Installing platoengine-develop-ovhoc3atwhkhmqzygamtdy4t7zaplnrz [79/79]
==> No binary for platoengine-develop-ovhoc3atwhkhmqzygamtdy4t7zaplnrz found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-ovhoc3atwhkhmqzygamtdy4t7zaplnrz
  Stage: 0.00s.  Cmake: 7.01s.  Build: 2m 7.59s.  Install: 1.38s.  Post-install: 1.22s.  Total: 2m 17.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-ovhoc3atwhkhmqzygamtdy4t7zaplnrz
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-sm34yblnqrfnli3rwgpedieo7xdpldhp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-jaqmdwkt7mjv2f7m4wfm2ilab3drrnsx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7aodtz2ii7nvke5yo2uyhlibl7sf3nt3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-3xc2xwb2zoseqilc2zhdvbkl77jrt7up
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vqwhg3eiwyhazckojhmufsd43xdcm7pn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-g6y7nntvschlm3gw5b2kpnffedaetvuw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pl2eypzsy6xiquux6sjolfbsqzxmq2dn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-2j7ztpc7cqzo5qmjlvjvoxgnbebczri7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-u3n6534ionx4pa7ctbv6lhbqihni23r7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-4pnuozsnxh5cgap4qsjsrpa4mtajrg7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-kzboaquyybfqw236xjxfwmhzmqxnsahp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-b55fnawkrzhihrczcilvjhkkedho2aja
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.8-2ritigcnkzmlakzm3frgvvpviwastjq3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-5tlrgwrgz2dfggdnz762n26w5kopfpv2
==> Installing arborx-v1.1-xt4zivatje3bk6j55snk2mt23cnrlwmj [51/72]
==> No binary for arborx-v1.1-xt4zivatje3bk6j55snk2mt23cnrlwmj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-xt4zivatje3bk6j55snk2mt23cnrlwmj
  Stage: 0.60s.  Cmake: 0.37s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-xt4zivatje3bk6j55snk2mt23cnrlwmj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-mbfocabpiyjqv2nr5x4ddrub4z5dl525
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-xkbumctwcpos2ee2mp5h2kuappopalhb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-fwpvn2z5y2nif5pfp6iqgn52l3divkhn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-fq7cpo3yx2vjmupqvjz5ep7tupjvvdgz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-vnbujxsokiekksbwmc5ssjz3zpfc3ktj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-7vcwdgrqs3ggkqcltjjehcttrbq5l6hs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-xuret5ewlcouuu5wnemqjeyc67mrnnjl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-idy7xd5y6uywpnpdk73j7h56gczijk7u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-erxbc4qvyxiyopspdveksfsinte7beky
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-2ah7vkyenxcnmp3ekqk7tawybzbdafjh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-ovhoc3atwhkhmqzygamtdy4t7zaplnrz
==> Installing platoanalyze-develop-ddkjiqnusbhbnk6b4ebxhiwlipshma2k [72/72]
==> No binary for platoanalyze-develop-ddkjiqnusbhbnk6b4ebxhiwlipshma2k found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-ddkjiqnusbhbnk6b4ebxhiwlipshma2k
  Stage: 0.00s.  Cmake: 3.78s.  Build: 7m 1.80s.  Install: 0.82s.  Post-install: 0.29s.  Total: 7m 6.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ddkjiqnusbhbnk6b4ebxhiwlipshma2k
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-ovhoc3a

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-ovhoc3a
Test project /projects/NT_Morph/engine/spack-build-ovhoc3a
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.20 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.92 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.22 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.03 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   14.53 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    0.21 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed    8.03 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  140.47 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.06 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed   38.54 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.78 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.16 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  113.97 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.02 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed   83.22 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  126.82 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  126.80 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.52 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.61 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.57 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    1.54 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   34.13 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  352.52 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  352.10 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    6.28 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   80.71 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.32 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 499.01 sec*proc (4 tests)
medium    = 484.52 sec*proc (8 tests)
small     =  21.45 sec*proc (7 tests)

Total Test time (real) = 1554.31 sec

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
Output from these tests are in: /projects/NT_Morph/engine/spack-build-ovhoc3a/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/analyze/spack-build-ddkjiqn

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn
Test project /projects/NT_Morph/analyze/spack-build-ddkjiqn
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.19 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    2.20 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    2.19 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................***Failed    2.20 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.25 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.25 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.18 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................***Failed    2.20 sec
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
14/31 Test #14: runThermostaticUnitTests ........................***Failed    2.20 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    2.19 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    2.20 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    2.20 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    2.20 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    2.20 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    2.18 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    2.20 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    2.20 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    2.19 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    2.18 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.31 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    2.20 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    2.20 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    2.20 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.24 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   10.64 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

29% tests passed, 22 tests failed out of 31

Total Test time (real) =  58.64 sec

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
Output from these tests are in: /projects/NT_Morph/analyze/spack-build-ddkjiqn/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building MORIS-Free Plato!
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk
 -   csbkduo  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xt4ziva      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  2ritigc      ^cmake@3.27.8%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  q2nwcbf          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  2q4ldyx              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ovybaif          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3c72u4u          ^zlib-ng@2.1.4%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fimvik6      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ev77m7t      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  sm34ybl      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   p3fhgro      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  pl2eypz          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  5tlrgwr          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4pnuozs              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xkbumct          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   dtvgbq6      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   htovqyo          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   2sjhlzn              ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  my2frcb          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  f7ewj24              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2nxa5kc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ysofse5          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vqwhg3e          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   6ubxpsq          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  u3n6534              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  srtgw3f                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  jaqmdwk                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  7aodtz2              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  nt5qsuq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  krvdqwa          ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   pcnr6kq          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rs2rpcl              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  emkfssk                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pgvxy75          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  badqdrb          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-xt4zivatje3bk6j55snk2mt23cnrlwmj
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
  Stage: 15.49s.  Install: 45.60s.  Post-install: 1.75s.  Total: 1m 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pl2eypzsy6xiquux6sjolfbsqzxmq2dn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7aodtz2ii7nvke5yo2uyhlibl7sf3nt3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vqwhg3eiwyhazckojhmufsd43xdcm7pn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-sm34yblnqrfnli3rwgpedieo7xdpldhp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-jaqmdwkt7mjv2f7m4wfm2ilab3drrnsx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-4pnuozsnxh5cgap4qsjsrpa4mtajrg7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-u3n6534ionx4pa7ctbv6lhbqihni23r7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-my2frcbomvlwcsesgmemyhp4yfg34jpm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.8-2ritigcnkzmlakzm3frgvvpviwastjq3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-5tlrgwrgz2dfggdnz762n26w5kopfpv2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
==> Installing pmix-5.0.1-c3ctxxglqlrrf5pc3mm2exbg6qwf7pfu [51/67]
==> No binary for pmix-5.0.1-c3ctxxglqlrrf5pc3mm2exbg6qwf7pfu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-c3ctxxglqlrrf5pc3mm2exbg6qwf7pfu
  Stage: 1.40s.  Autoreconf: 0.00s.  Configure: 37.95s.  Build: 1m 5.56s.  Install: 6.61s.  Post-install: 0.11s.  Total: 1m 51.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-c3ctxxglqlrrf5pc3mm2exbg6qwf7pfu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b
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
  Stage: 2.92s.  Autoreconf: 0.01s.  Configure: 3m 35.72s.  Build: 3m 20.93s.  Install: 26.07s.  Post-install: 0.13s.  Total: 7m 26.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-xkbumctwcpos2ee2mp5h2kuappopalhb
==> Installing hdf5-1.14.3-2sjhlznk6xfsnu6ylh6jqukmdqzocjgf [59/67]
==> No binary for hdf5-1.14.3-2sjhlznk6xfsnu6ylh6jqukmdqzocjgf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-2sjhlznk6xfsnu6ylh6jqukmdqzocjgf
  Stage: 0.37s.  Cmake: 21.18s.  Build: 22.64s.  Install: 0.66s.  Post-install: 0.17s.  Total: 45.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2sjhlznk6xfsnu6ylh6jqukmdqzocjgf
==> Installing parallel-netcdf-1.12.3-pcnr6kqhu7nww5tsbsvzf7hgs4xcyv4k [60/67]
==> No binary for parallel-netcdf-1.12.3-pcnr6kqhu7nww5tsbsvzf7hgs4xcyv4k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-pcnr6kqhu7nww5tsbsvzf7hgs4xcyv4k
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 32.02s.  Build: 33.60s.  Install: 1.59s.  Post-install: 0.07s.  Total: 1m 7.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-pcnr6kqhu7nww5tsbsvzf7hgs4xcyv4k
==> Installing parmetis-4.0.3-pgvxy75gndhufrn625j4hphxfhopjusk [61/67]
==> No binary for parmetis-4.0.3-pgvxy75gndhufrn625j4hphxfhopjusk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-pgvxy75gndhufrn625j4hphxfhopjusk
  Stage: 0.09s.  Cmake: 0.82s.  Build: 1.55s.  Install: 0.17s.  Post-install: 0.05s.  Total: 2.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-pgvxy75gndhufrn625j4hphxfhopjusk
==> Installing cgns-4.4.0-htovqyopx7xddzsrndapmyzhpbr2sb25 [62/67]
==> No binary for cgns-4.4.0-htovqyopx7xddzsrndapmyzhpbr2sb25 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-htovqyopx7xddzsrndapmyzhpbr2sb25
  Stage: 0.05s.  Cmake: 2.53s.  Build: 26.61s.  Install: 0.31s.  Post-install: 0.05s.  Total: 29.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-htovqyopx7xddzsrndapmyzhpbr2sb25
==> Installing matio-1.5.17-ysofse5smi6ouq2acgetnzntbbgt4iro [63/67]
==> No binary for matio-1.5.17-ysofse5smi6ouq2acgetnzntbbgt4iro found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-ysofse5smi6ouq2acgetnzntbbgt4iro
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 9.78s.  Build: 15.80s.  Install: 0.37s.  Post-install: 0.05s.  Total: 26.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-ysofse5smi6ouq2acgetnzntbbgt4iro
==> Installing netcdf-c-4.9.2-6ubxpsq4klovi7y4nl6uhr7232uanvag [64/67]
==> No binary for netcdf-c-4.9.2-6ubxpsq4klovi7y4nl6uhr7232uanvag found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-6ubxpsq4klovi7y4nl6uhr7232uanvag
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 29.68s.  Build: 15.34s.  Install: 2.00s.  Post-install: 0.06s.  Total: 47.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-6ubxpsq4klovi7y4nl6uhr7232uanvag
==> Installing trilinos-14.0.0-dtvgbq65z7f2muqnmy2r3c2bf6cpuxvp [65/67]
==> No binary for trilinos-14.0.0-dtvgbq65z7f2muqnmy2r3c2bf6cpuxvp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-dtvgbq65z7f2muqnmy2r3c2bf6cpuxvp
  Stage: 2.81s.  Cmake: 18.03s.  Build: 10m 41.69s.  Install: 3.55s.  Post-install: 1.03s.  Total: 11m 7.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dtvgbq65z7f2muqnmy2r3c2bf6cpuxvp
==> Installing platoengine-develop-p3fhgrol6oytjkqmtwmfwpsswrlz6xcb [66/67]
==> No binary for platoengine-develop-p3fhgrol6oytjkqmtwmfwpsswrlz6xcb found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-p3fhgrol6oytjkqmtwmfwpsswrlz6xcb
  Stage: 0.00s.  Cmake: 5.68s.  Build: 1m 40.37s.  Install: 0.66s.  Post-install: 0.21s.  Total: 1m 47.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-p3fhgrol6oytjkqmtwmfwpsswrlz6xcb
==> Installing platoanalyze-develop-csbkduoylchxawj36rftrr3eibi3l435 [67/67]
==> No binary for platoanalyze-develop-csbkduoylchxawj36rftrr3eibi3l435 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-csbkduoylchxawj36rftrr3eibi3l435
  Stage: 0.00s.  Cmake: 3.59s.  Build: 7m 0.44s.  Install: 0.89s.  Post-install: 0.24s.  Total: 7m 5.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-csbkduoylchxawj36rftrr3eibi3l435
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-p3fhgro

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-p3fhgro
Test project /projects/NT_Morph/engine/spack-build-p3fhgro
      Start  1: PlatoTools_UnitTester
 1/26 Test  #1: PlatoTools_UnitTester .................................   Passed    0.22 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/26 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.92 sec
      Start  3: Plato_Operations_UnitTester
 3/26 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.26 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/26 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/26 Test  #5: PlatoMainUnitTester ...................................   Passed   14.56 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/26 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    8.02 sec
      Start  7: Analyze_MassProp3D_MMA
 7/26 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  141.72 sec
      Start  8: Analyze_CompMin2D_OC
 8/26 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    5.07 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/26 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   38.72 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/26 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.78 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/26 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.10 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/26 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  114.24 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/26 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.02 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/26 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed   83.65 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/26 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  126.71 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/26 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  126.68 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/26 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.53 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/26 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.60 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/26 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.58 sec
      Start 20: Analyze_Uncertain_Load_OC
20/26 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    0.59 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/26 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   34.40 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/26 Test #22: Analyze_Tmech_Opt_MMA .................................***Failed  353.63 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/26 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  353.40 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/26 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    6.33 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/26 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   80.67 sec
      Start 26: Analyze_ParallelESP_MMA
26/26 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.30 sec

65% tests passed, 9 tests failed out of 26

Label Time Summary:
large     = 500.71 sec*proc (4 tests)
medium    = 484.57 sec*proc (8 tests)
small     =  21.55 sec*proc (7 tests)

Total Test time (real) = 1557.76 sec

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
Output from these tests are in: /projects/NT_Morph/engine/spack-build-p3fhgro/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/analyze/spack-build-csbkduo

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-csbkduo
Test project /projects/NT_Morph/analyze/spack-build-csbkduo
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.18 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    2.21 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    2.20 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................***Failed    2.20 sec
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
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.18 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.17 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.24 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................***Failed    2.19 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    2.19 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    2.19 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    2.18 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    2.19 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    2.19 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    2.18 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    2.19 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    2.21 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    2.20 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    2.19 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.32 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    2.19 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    2.19 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    2.19 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.24 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   10.63 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

29% tests passed, 22 tests failed out of 31

Total Test time (real) =  58.53 sec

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
Output from these tests are in: /projects/NT_Morph/analyze/spack-build-csbkduo/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Adding platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^cuda@11.8 ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^cuda@11.8 ^netlib-lapack ^openblas ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   uk3dh5w  platoanalyze@develop%gcc@11.4.0+amgx+cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   qh6bjjd      ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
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
[+]  xt4ziva      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  2ritigc      ^cmake@3.27.8%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  q2nwcbf          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  2q4ldyx              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ovybaif          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3c72u4u          ^zlib-ng@2.1.4%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6vjwveg      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  l6rgner          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  43urn4r              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  fimvik6      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ev77m7t      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  sm34ybl      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   esd43f3      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  pl2eypz          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  5tlrgwr          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4pnuozs              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xkbumct          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   vo2zmfh      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   xr3a3sj          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mkhzdfu              ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   omoefkb          ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  f7ewj24              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2nxa5kc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ihx2srv          ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   b65whdn          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vqwhg3e          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   r5axxnv          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  u3n6534              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  srtgw3f                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  jaqmdwk                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  7aodtz2              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  nt5qsuq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  krvdqwa          ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   inpkr44          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rs2rpcl              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  emkfssk                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fnndurh          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  badqdrb          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-2q4ldyx3sca2dcooxnkzgjonquvuu6yt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.4-3c72u4uc4nqg7tyvlguzhfnychxdebzl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-ovybaifkfnakfwzthzdw5h7ioshj7m64
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-43urn4rn4pgd5jchpbilermrozu3hhsh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-jzsfpfopekifssnsf6kigccep3r2wesk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-ev77m7t4yvbfjc6uwam7uaoktru2v4al
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-7aodtz2ii7nvke5yo2uyhlibl7sf3nt3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-emkfsskmdldfrpu7qrgh2bntsxgxzrkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vku65h36rhxrfzy5pqzyhuvw2buwl7nm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-x6fod3wubh2hflfc76w3xhi42in5ld3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-inyabga4zs6hjoetfwggeil3ezvc7hmn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-vf3nrf3eq5qc4pofywikddr5ku76sobx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-ivlesaurrfjw2lfg7ypl43bua7d6w5ge
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pl2eypzsy6xiquux6sjolfbsqzxmq2dn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-g2u76wx63js2phhu72g76mdk36clhzcq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-srtgw3fiikfdxefcn424fdd22om7diwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-vr4eugiw57ogcux4pbyauebcaisw24ws
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-krvdqwaqkxigsewxv6fkr6h4obitw3r2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-nt5qsuqrgvnax3rwyoe5p4mr6n6rcpfg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-vqwhg3eiwyhazckojhmufsd43xdcm7pn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-f7ewj24z3zpfqk3m5oj7g5xowwxqkma6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-zl3ofoyel6neuz3xuq5aou6cggb4dgpl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-mrn3ci7zg2b6gzkp6275z2bebfoimzus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-d45kc52yt3krzxjylziwumqatopuxyde
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-xt4zivatje3bk6j55snk2mt23cnrlwmj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-rror2o33rhcihoiphqg3gfmiamurusu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-sm34yblnqrfnli3rwgpedieo7xdpldhp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-l6rgnergcoitu6qmwd6ngnsqxm5vr3cd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-jaqmdwkt7mjv2f7m4wfm2ilab3drrnsx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-badqdrbnaipp3rghanen2hcellnm52zs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-zyuulhwpo6z7mmxb7yxlrxhhuwseii23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-anwi7xazdbt5nq74uacnkpe7szykfojn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-rs2rpclsvlbxkcnluyg4x5sp7afwsruu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-6nc4rmwaxmfnjfy7e33uwxavfe3446j5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-q2d5a2urusn3zgvatrbm4i5qqa757lty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-4ymiyp7qr2y6jyspmpnhrwkehlnoziv3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-7m7r6nxsbepkz5ij364ygn4pov6w4yj4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-pv5d4uhiwgnzbhe4smfwkbmuo3zv2q2o
==> Installing cuda-11.8.0-6vjwvegiiuejqhoscp4qdprk4fdkmzj2 [40/70]
==> No binary for cuda-11.8.0-6vjwvegiiuejqhoscp4qdprk4fdkmzj2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-6vjwvegiiuejqhoscp4qdprk4fdkmzj2
  Stage: 59.68s.  Install: 1m 41.28s.  Post-install: 7.26s.  Total: 2m 48.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-6vjwvegiiuejqhoscp4qdprk4fdkmzj2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-u3n6534ionx4pa7ctbv6lhbqihni23r7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-4pnuozsnxh5cgap4qsjsrpa4mtajrg7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-uwjmufpjdzcb33igkmyldilits6yugrq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-xzqtchtnj5r4st2ou246cmz47irwxlf4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-q2nwcbfyifcjvpxdqc7wx7osirlxdhof
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-xlcqgovenhq67v7dlweruzj6jgnnbvbi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-4iucyt3brle3nthgeiwyvj5duhzyun2k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-jln5sfcwbqinf2p3bid2mps3kgxyeav7
==> Installing hwloc-2.9.1-omoefkbdciavr2pxacaogbhjvkpah2j2 [49/70]
==> No binary for hwloc-2.9.1-omoefkbdciavr2pxacaogbhjvkpah2j2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-omoefkbdciavr2pxacaogbhjvkpah2j2
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 24.65s.  Build: 6.18s.  Install: 1.44s.  Post-install: 0.10s.  Total: 32.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-omoefkbdciavr2pxacaogbhjvkpah2j2
==> Installing kokkos-nvcc-wrapper-4.1.00-ihx2srvsn6jk7fgg4p4xjmf2iuzev7u5 [50/70]
==> No binary for kokkos-nvcc-wrapper-4.1.00-ihx2srvsn6jk7fgg4p4xjmf2iuzev7u5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-ihx2srvsn6jk7fgg4p4xjmf2iuzev7u5
  Stage: 0.66s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-ihx2srvsn6jk7fgg4p4xjmf2iuzev7u5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-5tlrgwrgz2dfggdnz762n26w5kopfpv2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.8-2ritigcnkzmlakzm3frgvvpviwastjq3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-xfr34zbbcnhd6ndelfycd7ikldnxrx4b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ryv7cqgmyzq57nfqtxh6m3lpij5vujvu
==> Installing pmix-5.0.1-r47f3ngz3alxeixd32a43zgndch2q33u [55/70]
==> No binary for pmix-5.0.1-r47f3ngz3alxeixd32a43zgndch2q33u found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-r47f3ngz3alxeixd32a43zgndch2q33u
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 38.43s.  Build: 1m 5.72s.  Install: 6.54s.  Post-install: 0.10s.  Total: 1m 51.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-r47f3ngz3alxeixd32a43zgndch2q33u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.2-42gs73bvm7cgk6ljr57u2kularjjj6rn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-fimvik6dstp33yaltjtckyzqvs57s7hk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-27xso4thmt5t7xxzfr3mpuj2zo4zi2oy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-xkbumctwcpos2ee2mp5h2kuappopalhb
==> Installing openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i [60/70]
==> No binary for openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f7/f740994485516deb63b5311af122c265179f5328a0d857a567b85db00b11e415.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i
  Stage: 2.01s.  Autoreconf: 0.00s.  Configure: 3m 36.19s.  Build: 3m 21.70s.  Install: 25.91s.  Post-install: 0.13s.  Total: 7m 26.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i
==> Installing hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo [61/70]
==> No binary for hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo
  Stage: 0.41s.  Cmake: 21.46s.  Build: 22.69s.  Install: 0.68s.  Post-install: 0.17s.  Total: 45.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo
==> Installing parallel-netcdf-1.12.3-inpkr44agbjkp72iqywpqesesmv4pe3n [62/70]
==> No binary for parallel-netcdf-1.12.3-inpkr44agbjkp72iqywpqesesmv4pe3n found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-inpkr44agbjkp72iqywpqesesmv4pe3n
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 32.13s.  Build: 33.87s.  Install: 1.60s.  Post-install: 0.07s.  Total: 1m 7.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-inpkr44agbjkp72iqywpqesesmv4pe3n
==> Installing parmetis-4.0.3-fnndurhafynhefah3iru5cykwugzt6wl [63/70]
==> No binary for parmetis-4.0.3-fnndurhafynhefah3iru5cykwugzt6wl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-fnndurhafynhefah3iru5cykwugzt6wl
  Stage: 0.12s.  Cmake: 0.88s.  Build: 1.57s.  Install: 0.17s.  Post-install: 0.05s.  Total: 2.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-fnndurhafynhefah3iru5cykwugzt6wl
==> Installing amgx-2.3.0-qh6bjjdxdkypnw24dremtgsbqiky3cnm [64/70]
==> No binary for amgx-2.3.0-qh6bjjdxdkypnw24dremtgsbqiky3cnm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-qh6bjjdxdkypnw24dremtgsbqiky3cnm
  Stage: 0.77s.  Cmake: 4.63s.  Build: 3m 33.63s.  Install: 1.39s.  Post-install: 0.69s.  Total: 3m 41.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-qh6bjjdxdkypnw24dremtgsbqiky3cnm
==> Installing matio-1.5.17-b65whdn5ven73lvvf7g6tdefmlyn5bnv [65/70]
==> No binary for matio-1.5.17-b65whdn5ven73lvvf7g6tdefmlyn5bnv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-b65whdn5ven73lvvf7g6tdefmlyn5bnv
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 9.87s.  Build: 15.68s.  Install: 0.39s.  Post-install: 0.05s.  Total: 26.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-b65whdn5ven73lvvf7g6tdefmlyn5bnv
==> Installing cgns-4.4.0-xr3a3sjxj3sac42pdn23tkj5muggqqxx [66/70]
==> No binary for cgns-4.4.0-xr3a3sjxj3sac42pdn23tkj5muggqqxx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-xr3a3sjxj3sac42pdn23tkj5muggqqxx
  Stage: 0.08s.  Cmake: 2.64s.  Build: 26.68s.  Install: 0.31s.  Post-install: 0.05s.  Total: 29.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xr3a3sjxj3sac42pdn23tkj5muggqqxx
==> Installing netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz [67/70]
==> No binary for netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 30.27s.  Build: 15.39s.  Install: 2.01s.  Post-install: 0.06s.  Total: 48.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz
==> Installing trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j [68/70]
==> No binary for trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j
  Stage: 2.86s.  Cmake: 44.80s.  Build: 27m 20.74s.  Install: 4.42s.  Post-install: 1.24s.  Total: 28m 14.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j
==> Installing platoengine-develop-esd43f3qe2tmwsqawwkvy52n7z2wytai [69/70]
==> No binary for platoengine-develop-esd43f3qe2tmwsqawwkvy52n7z2wytai found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-esd43f3qe2tmwsqawwkvy52n7z2wytai
  Stage: 0.00s.  Cmake: 12.54s.  Build: 3m 34.17s.  Install: 0.73s.  Post-install: 0.28s.  Total: 3m 47.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-esd43f3qe2tmwsqawwkvy52n7z2wytai
==> Installing platoanalyze-develop-uk3dh5wks6yhac2735w2kreaxh327oqs [70/70]
==> No binary for platoanalyze-develop-uk3dh5wks6yhac2735w2kreaxh327oqs found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-uk3dh5wks6yhac2735w2kreaxh327oqs
  Stage: 0.00s.  Cmake: 4.20s.  Build: 18m 59.11s.  Install: 1.26s.  Post-install: 0.70s.  Total: 19m 5.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-uk3dh5wks6yhac2735w2kreaxh327oqs
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-esd43f3

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-esd43f3
Test project /projects/NT_Morph/engine/spack-build-esd43f3
      Start  1: PlatoTools_UnitTester
 1/26 Test  #1: PlatoTools_UnitTester .................................   Passed    0.33 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/26 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    1.08 sec
      Start  3: Plato_Operations_UnitTester
 3/26 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.40 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/26 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/26 Test  #5: PlatoMainUnitTester ...................................   Passed   21.98 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/26 Test  #6: Analyze_CompMin3D_Restart_OC ..........................***Failed    5.72 sec
      Start  7: Analyze_MassProp3D_MMA
 7/26 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  102.32 sec
      Start  8: Analyze_CompMin2D_OC
 8/26 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    7.30 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/26 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   34.44 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/26 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.06 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/26 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   32.08 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/26 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed   59.00 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/26 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.29 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/26 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed   75.50 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/26 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   74.42 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/26 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   75.11 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/26 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    2.65 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/26 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    2.67 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/26 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    2.66 sec
      Start 20: Analyze_Uncertain_Load_OC
20/26 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    1.89 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/26 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   64.69 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/26 Test #22: Analyze_Tmech_Opt_MMA .................................***Failed  171.65 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/26 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  171.88 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/26 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    7.33 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/26 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   42.50 sec
      Start 26: Analyze_ParallelESP_MMA
26/26 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.46 sec

62% tests passed, 10 tests failed out of 26

Label Time Summary:
large     = 301.44 sec*proc (4 tests)
medium    = 308.86 sec*proc (8 tests)
small     =  23.52 sec*proc (7 tests)

Total Test time (real) = 972.45 sec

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
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-esd43f3/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/analyze/spack-build-uk3dh5w

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w
Test project /projects/NT_Morph/analyze/spack-build-uk3dh5w
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    3.02 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    3.79 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    3.06 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................***Failed    3.03 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    1.13 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    1.11 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.28 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................***Failed    3.03 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................***Failed    3.08 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................***Failed    3.07 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.31 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.29 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    1.11 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................***Failed    3.02 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    3.07 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    3.07 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    3.06 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    3.04 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    3.04 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    3.04 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    3.04 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    3.05 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    3.06 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    3.03 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    2.48 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    3.03 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    3.05 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    3.05 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    1.15 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................   Passed    9.55 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

32% tests passed, 21 tests failed out of 31

Total Test time (real) =  82.17 sec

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
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/analyze/spack-build-uk3dh5w/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
