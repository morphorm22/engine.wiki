Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  91% (743/812)Updating files:  92% (748/812)Updating files:  93% (756/812)Updating files:  94% (764/812)Updating files:  95% (772/812)Updating files:  96% (780/812)Updating files:  97% (788/812)Updating files:  98% (796/812)Updating files:  99% (804/812)Updating files: 100% (812/812)Updating files: 100% (812/812), done.
Cloning into 'moris'...
==> Created environment in /projects/NT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/NT_Morph
==> Removing cached information on repositories
==> gcc@12.3.0 has been removed
==> clang@15.0.7 has been removed
==> Added repo with namespace 'plato'.
/projects/NT_Morph/nightly/engine.wiki /projects/NT_Morph
Already on 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
Already up to date.
error: branch 'working' not found.
Switched to a new branch 'working'
/projects/NT_Morph
==> Adding morphormtests@main ^moris+examples+tests ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^moris+examples+tests ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+xtk
 -   mfqeglk  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   rh56njn      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   63w7jcv          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bq3wjxo              ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b6m34oc      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   wbxmc5b          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qpvwsqw              ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6rycall              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qvi65x                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   pritnae                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ubd25kr                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   gbw7ves                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
 -   2qmgsby              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   idhpwvz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uvnxn77              ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ux5ibru      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   jaolxqp          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~singularity~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   sy65nol              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ahdhuhg              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s77qkqp                  ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ecvfgbx                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3qjg66e                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   thahrut                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   e44sgfz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2rlyiu4              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ya74ooh                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mfuugrt                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   i7dskm7              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   nzqpo2y              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   whuh4ge      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   4i5e5ki          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   kgqyi4t          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   dzesgap          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   c3ujgeu              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   hay6u47              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   abtgnbd              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   oxgbm3h              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   e4j5afx                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   u6up6sc                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   g42qg67                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   pjvjobi              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   msoynya              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tsxu254              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   qycmvqd              ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   yp7lgup                  ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   6ftlssk                  ^mpfr@4.2.1%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   xbjk4os                      ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   crbquji                      ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   atcylmy              ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   jkidvtf      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   gqee4bl          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   pjsegbj          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   hfknl4q          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x4idts6              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tlys2nk          ^moris@main%gcc@11.4.0~debug+default+examples~gcmma~ipo~lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   upphyt2              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   untcogv              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   73zd2hd              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   xlfnpxr              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   jicnvcz          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gkq3xaz          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   2oz6cuv              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   nu273ew              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   natsos5                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ypzu7jv              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   oe3fcme              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   wi7oy3c                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   svqsqvj                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   zvqsfwg              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th [1/68]
==> No binary for gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.13s.  Total: 0.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [2/68]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.71s.  Install: 17.76s.  Post-install: 0.10s.  Total: 18.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq [3/68]
==> No binary for boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
  Stage: 19.41s.  Install: 1m 24.07s.  Post-install: 2.62s.  Total: 1m 46.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [4/68]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.36s.  Install: 0.00s.  Post-install: 0.10s.  Total: 0.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc [5/68]
==> No binary for autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 1.59s.  Build: 0.04s.  Install: 0.22s.  Post-install: 0.18s.  Total: 2.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [6/68]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 5.10s.  Build: 1.23s.  Install: 0.43s.  Post-install: 0.04s.  Total: 7.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [7/68]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.35s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.19s.  Post-install: 0.07s.  Total: 13.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk [8/68]
==> No binary for xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 12.86s.  Build: 3.75s.  Install: 2.36s.  Post-install: 0.07s.  Total: 19.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [9/68]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 1m 0.39s.  Build: 3.26s.  Install: 1.70s.  Post-install: 0.09s.  Total: 1m 6.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [10/68]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 7.58s.  Build: 0.86s.  Install: 0.23s.  Post-install: 0.05s.  Total: 9.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [11/68]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.32s.  Edit: 0.71s.  Build: 0.54s.  Install: 0.16s.  Post-install: 0.07s.  Total: 1.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [12/68]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.05s.  Total: 1.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [13/68]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.36s.  Edit: 0.00s.  Build: 1.40s.  Install: 0.14s.  Post-install: 0.06s.  Total: 2.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [14/68]
==> No binary for berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
  Stage: 1.21s.  Autoreconf: 0.00s.  Configure: 22.55s.  Build: 5.63s.  Install: 0.83s.  Post-install: 0.06s.  Total: 30.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [15/68]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 22.08s.  Build: 7.86s.  Install: 1.32s.  Post-install: 0.07s.  Total: 32.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 [16/68]
==> No binary for zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
  Stage: 1.88s.  Autoreconf: 0.00s.  Configure: 4.85s.  Build: 0.96s.  Install: 0.12s.  Post-install: 0.05s.  Total: 7.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
==> Installing nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz [17/68]
==> No binary for nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 15.69s.  Build: 3.06s.  Install: 0.59s.  Post-install: 0.05s.  Total: 19.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
==> Installing ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz [18/68]
==> No binary for ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 39.31s.  Build: 14.44s.  Install: 6.79s.  Post-install: 0.47s.  Total: 1m 1.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
==> Installing diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j [19/68]
==> No binary for diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 40.83s.  Build: 1.69s.  Install: 0.95s.  Post-install: 0.07s.  Total: 44.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
==> Installing pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn [20/68]
==> No binary for pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
  Stage: 1.51s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.05s.  Total: 2.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
==> Installing libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37 [21/68]
==> No binary for libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-pritnaeqdbjqm6dl5jvdskf46zesat37/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
  Stage: 1.11s.  Autoreconf: 0.00s.  Configure: 9.23s.  Build: 5.18s.  Install: 0.53s.  Post-install: 0.08s.  Total: 16.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
==> Installing readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb [22/68]
==> No binary for readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 9.99s.  Build: 1.10s.  Install: 0.21s.  Post-install: 0.06s.  Total: 11.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
==> Installing libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp [23/68]
==> No binary for libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 10.94s.  Build: 1.94s.  Install: 0.32s.  Post-install: 0.05s.  Total: 13.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
==> Installing bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw [24/68]
==> No binary for bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
  Stage: 0.29s.  Install: 1.96s.  Post-install: 0.05s.  Total: 2.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
==> Installing m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd [25/68]
==> No binary for m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 52.11s.  Build: 3.54s.  Install: 0.95s.  Post-install: 0.06s.  Total: 57.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
==> Installing gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx [26/68]
==> No binary for gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 8.61s.  Build: 2.26s.  Install: 1.07s.  Post-install: 0.06s.  Total: 12.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf [27/68]
==> No binary for tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 48.39s.  Build: 3.83s.  Install: 0.90s.  Post-install: 0.07s.  Total: 53.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
==> Installing libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku [28/68]
==> No binary for libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 11.87s.  Build: 1.54s.  Install: 0.84s.  Post-install: 0.06s.  Total: 14.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
==> Installing perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a [29/68]
==> No binary for perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-i7dskm7opbg3uvxhoxr7mebuewbesj5a/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a
  Stage: 1.25s.  Configure: 1m 13.52s.  Build: 25.10s.  Install: 15.23s.  Post-install: 0.52s.  Total: 1m 55.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a
==> Installing gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6 [30/68]
==> No binary for gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6 found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
  Stage: 3.25s.  Autoreconf: 0.00s.  Configure: 2m 47.40s.  Build: 1m 56.87s.  Install: 27.98s.  Post-install: 0.40s.  Total: 5m 16.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
==> Installing libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p [31/68]
==> No binary for libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 8.09s.  Build: 1.15s.  Install: 0.37s.  Post-install: 0.05s.  Total: 10.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
==> Installing openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6 [32/68]
==> No binary for openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
  Stage: 1.01s.  Install: 29.29s.  Post-install: 0.09s.  Total: 30.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
==> Installing libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze [33/68]
==> No binary for libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 9.64s.  Build: 1.87s.  Install: 0.33s.  Post-install: 0.05s.  Total: 12.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
==> Installing autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo [34/68]
==> No binary for autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
  Stage: 2.42s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.29s.  Install: 0.22s.  Post-install: 0.07s.  Total: 4.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
==> Installing openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq [35/68]
==> No binary for openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
  Stage: 2.46s.  Edit: 0.00s.  Build: 1m 14.70s.  Install: 2.84s.  Post-install: 0.09s.  Total: 1m 20.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
==> Installing texinfo-7.0.3-crbqujin2tw67kgj5fi3k6he4vbcpwuw [36/68]
==> No binary for texinfo-7.0.3-crbqujin2tw67kgj5fi3k6he4vbcpwuw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-crbqujin2tw67kgj5fi3k6he4vbcpwuw
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 36.44s.  Build: 3.84s.  Install: 1.71s.  Post-install: 0.14s.  Total: 43.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-crbqujin2tw67kgj5fi3k6he4vbcpwuw
==> Installing bison-3.8.2-mfuugrtllusggddy4ly7whs5wdzqugyp [37/68]
==> No binary for bison-3.8.2-mfuugrtllusggddy4ly7whs5wdzqugyp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-mfuugrtllusggddy4ly7whs5wdzqugyp
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 43.48s.  Build: 2.00s.  Install: 1.63s.  Post-install: 0.10s.  Total: 47.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-mfuugrtllusggddy4ly7whs5wdzqugyp
==> Installing hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg [38/68]
==> No binary for hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 23.17s.  Build: 6.16s.  Install: 1.46s.  Post-install: 0.14s.  Total: 31.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg
==> Installing curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x [39/68]
==> No binary for curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 35.47s.  Build: 6.81s.  Install: 1.14s.  Post-install: 0.12s.  Total: 44.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
==> Installing automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6 [40/68]
==> No binary for automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 3.40s.  Build: 0.45s.  Install: 0.28s.  Post-install: 0.07s.  Total: 4.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6
==> Installing krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd [41/68]
==> No binary for krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 28.39s.  Build: 17.64s.  Install: 2.29s.  Post-install: 0.09s.  Total: 49.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
==> Installing cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq [42/68]
==> No binary for cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
  Stage: 2.21s.  Bootstrap: 1m 11.37s.  Build: 1m 9.97s.  Install: 1.61s.  Post-install: 0.59s.  Total: 2m 25.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
==> Installing libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf [43/68]
==> No binary for libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf
  Stage: 0.33s.  Autoreconf: 4.80s.  Configure: 16.82s.  Build: 3.52s.  Install: 0.77s.  Post-install: 0.07s.  Total: 26.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf
==> Installing numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb [44/68]
==> No binary for numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
  Stage: 0.23s.  Autoreconf: 4.13s.  Configure: 4.73s.  Build: 1.58s.  Install: 0.55s.  Post-install: 0.06s.  Total: 11.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
==> Installing gmp-6.2.1-yp7lguprymvy7wa53j5q2o6kcglgcjdr [45/68]
==> No binary for gmp-6.2.1-yp7lguprymvy7wa53j5q2o6kcglgcjdr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-yp7lguprymvy7wa53j5q2o6kcglgcjdr
  Stage: 0.91s.  Autoreconf: 5.69s.  Configure: 26.36s.  Build: 11.06s.  Install: 1.10s.  Post-install: 0.05s.  Total: 45.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-yp7lguprymvy7wa53j5q2o6kcglgcjdr
==> Installing openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme [46/68]
==> No binary for openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 52.36s.  Build: 3.08s.  Install: 0.59s.  Post-install: 0.07s.  Total: 56.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
==> Installing eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh [47/68]
==> No binary for eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh
  Stage: 0.37s.  Cmake: 9.62s.  Build: 0.21s.  Install: 0.37s.  Post-install: 0.17s.  Total: 10.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh
==> Installing libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt [48/68]
==> No binary for libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
  Stage: 0.37s.  Cmake: 0.80s.  Build: 0.87s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
==> Installing superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh [49/68]
==> No binary for superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh
  Stage: 0.36s.  Cmake: 1.22s.  Build: 1.50s.  Install: 0.19s.  Post-install: 0.06s.  Total: 3.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh
==> Installing snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m [50/68]
==> No binary for snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
  Stage: 0.27s.  Cmake: 4.04s.  Build: 1.21s.  Install: 0.09s.  Post-install: 0.05s.  Total: 5.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
==> Installing netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr [51/68]
==> No binary for netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
  Stage: 0.95s.  Cmake: 5.47s.  Build: 32.31s.  Install: 1.03s.  Post-install: 0.07s.  Total: 39.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
==> Installing metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3 [52/68]
==> No binary for metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
  Stage: 0.41s.  Cmake: 1.08s.  Build: 1.55s.  Install: 0.20s.  Post-install: 0.06s.  Total: 3.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
==> Installing pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec [53/68]
==> No binary for pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 40.42s.  Build: 1m 3.42s.  Install: 5.17s.  Post-install: 0.09s.  Total: 1m 50.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec
==> Installing mpfr-4.2.1-6ftlsskcl2dt4axznah2kw6hyliwyxmm [54/68]
==> No binary for mpfr-4.2.1-6ftlsskcl2dt4axznah2kw6hyliwyxmm found: installing from source
==> Fetching https://ftpmirror.gnu.org/mpfr/mpfr-4.2.1.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.1-6ftlsskcl2dt4axznah2kw6hyliwyxmm
  Stage: 2.38s.  Autoreconf: 9.22s.  Configure: 14.45s.  Build: 5.60s.  Install: 0.54s.  Post-install: 0.07s.  Total: 32.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.1-6ftlsskcl2dt4axznah2kw6hyliwyxmm
==> Installing c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh [55/68]
==> No binary for c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
  Stage: 0.37s.  Cmake: 0.60s.  Build: 0.87s.  Install: 0.13s.  Post-install: 0.05s.  Total: 2.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
==> Installing openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj [56/68]
==> No binary for openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj
  Stage: 2.83s.  Autoreconf: 0.00s.  Configure: 3m 19.62s.  Build: 2m 20.83s.  Install: 56.75s.  Post-install: 0.17s.  Total: 6m 40.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj
==> Installing suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx [57/68]
==> No binary for suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx
  Stage: 1.93s.  Install: 18.62s.  Post-install: 0.09s.  Total: 20.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx
==> Installing parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib [58/68]
==> No binary for parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib
  Stage: 0.50s.  Cmake: 0.88s.  Build: 1.54s.  Install: 0.16s.  Post-install: 0.07s.  Total: 3.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib
==> Installing hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k [59/68]
==> No binary for hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
  Stage: 1.08s.  Cmake: 28.51s.  Build: 22.07s.  Install: 0.72s.  Post-install: 0.19s.  Total: 52.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
==> Installing parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe [60/68]
==> No binary for parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 31.43s.  Build: 33.50s.  Install: 1.60s.  Post-install: 0.09s.  Total: 1m 7.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe
==> Installing arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5 [61/68]
==> No binary for arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5
  Stage: 0.55s.  Cmake: 5.89s.  Build: 3.82s.  Install: 0.23s.  Post-install: 0.07s.  Total: 10.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5
==> Installing superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2 [62/68]
==> No binary for superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2 found: installing from source
==> Fetching https://github.com/xiaoyeli/superlu_dist/archive/v8.2.1.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2
  Stage: 1.87s.  Cmake: 6.89s.  Build: 9.81s.  Install: 0.33s.  Post-install: 0.10s.  Total: 19.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2
==> Installing cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6 [63/68]
==> No binary for cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6
  Stage: 0.35s.  Cmake: 2.57s.  Build: 26.71s.  Install: 0.32s.  Post-install: 0.07s.  Total: 30.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6
==> Installing matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe [64/68]
==> No binary for matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 9.72s.  Build: 15.72s.  Install: 0.36s.  Post-install: 0.07s.  Total: 26.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe
==> Installing netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu [65/68]
==> No binary for netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu
  Stage: 1.09s.  Autoreconf: 0.00s.  Configure: 29.55s.  Build: 15.30s.  Install: 2.06s.  Post-install: 0.08s.  Total: 48.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu
==> Installing armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw [66/68]
==> No binary for armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw
  Stage: 0.89s.  Cmake: 0.80s.  Build: 0.69s.  Install: 0.16s.  Post-install: 0.15s.  Total: 2.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw
==> Installing trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj [67/68]
==> No binary for trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj
  Stage: 32.20s.  Cmake: 19.25s.  Build: 11m 13.88s.  Install: 3.82s.  Post-install: 1.53s.  Total: 12m 11.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj
==> Installing moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow [68/68]
==> No binary for moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow
  Stage: 0.00s.  Cmake: 8.27s.  Build: 9m 12.65s.  Install: 6.35s.  Post-install: 2.72s.  Total: 9m 30.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow
==> Updating view at /projects/NT_Morph/.spack-env/view
Building MORIS version of Plato!
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-yp7lguprymvy7wa53j5q2o6kcglgcjdr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [12/79]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.88s.  Configure: 8.43s.  Build: 6.74s.  Install: 0.18s.  Post-install: 0.08s.  Total: 16.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [18/79]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 6.76s.  Build: 0.75s.  Install: 0.33s.  Post-install: 0.05s.  Total: 8.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [19/79]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.58s.  Autoreconf: 0.00s.  Configure: 9.17s.  Build: 1.30s.  Install: 0.50s.  Post-install: 0.07s.  Total: 12.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [22/79]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 27.37s.  Build: 0.87s.  Install: 0.66s.  Post-install: 0.09s.  Total: 29.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [23/79]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 6.99s.  Build: 12.78s.  Install: 1.00s.  Post-install: 0.08s.  Total: 21.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.1-6ftlsskcl2dt4axznah2kw6hyliwyxmm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o [33/79]
==> No binary for libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 10.11s.  Build: 1.28s.  Install: 0.53s.  Post-install: 0.09s.  Total: 12.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf
==> Installing swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh [36/79]
==> No binary for swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 12.69s.  Build: 4.12s.  Install: 7.73s.  Post-install: 0.17s.  Total: 25.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
==> Installing Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm [40/79]
==> No binary for Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm
  Stage: 1.54s.  Autoreconf: 0.80s.  Configure: 7.01s.  Build: 13.86s.  Install: 0.29s.  Post-install: 0.06s.  Total: 23.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
==> Installing expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc [44/79]
==> No binary for expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 8.93s.  Build: 4.90s.  Install: 0.54s.  Post-install: 0.05s.  Total: 14.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7 [47/79]
==> No binary for sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 6.44s.  Build: 1m 0.29s.  Install: 0.29s.  Post-install: 0.07s.  Total: 1m 7.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
==> Installing ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp [48/79]
==> No binary for ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 14.05s.  Build: 1m 46.99s.  Install: 1.02s.  Post-install: 0.07s.  Total: 2m 2.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
==> Installing googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi [51/79]
==> No binary for googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi
  Stage: 0.37s.  Cmake: 1.41s.  Build: 8.64s.  Install: 0.16s.  Post-install: 0.06s.  Total: 10.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
==> Installing python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr [54/79]
==> No binary for python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr
  Stage: 1.41s.  Configure: 1m 2.26s.  Build: 18.87s.  Install: 10.31s.  Post-install: 1.46s.  Total: 1m 34.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
==> Installing ninja-1.11.1-2oz6cuvdd7iwv3pjjosfjtmouottot3z [56/79]
==> No binary for ninja-1.11.1-2oz6cuvdd7iwv3pjjosfjtmouottot3z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-2oz6cuvdd7iwv3pjjosfjtmouottot3z
  Stage: 0.60s.  Configure: 20.00s.  Install: 0.01s.  Post-install: 0.07s.  Total: 20.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-2oz6cuvdd7iwv3pjjosfjtmouottot3z
==> Installing py-pip-23.1.2-ypzu7jvg34oyf6dyp27thdf3jru47lhx [57/79]
==> No binary for py-pip-23.1.2-ypzu7jvg34oyf6dyp27thdf3jru47lhx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-ypzu7jvg34oyf6dyp27thdf3jru47lhx
  Stage: 0.37s.  Install: 2.24s.  Post-install: 0.23s.  Total: 2.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-ypzu7jvg34oyf6dyp27thdf3jru47lhx
==> Installing esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj [58/79]
==> No binary for esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj
  Stage: 12.27s.  Install: 0.42s.  Post-install: 0.99s.  Total: 13.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj
==> Installing py-setuptools-68.0.0-natsos5hip6azzrjsricdmt7txbq7d5a [60/79]
==> No binary for py-setuptools-68.0.0-natsos5hip6azzrjsricdmt7txbq7d5a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-natsos5hip6azzrjsricdmt7txbq7d5a
  Stage: 0.36s.  Install: 0.79s.  Post-install: 0.13s.  Total: 1.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-natsos5hip6azzrjsricdmt7txbq7d5a
==> Installing py-wheel-0.41.2-zvqsfwgwqkhnlfs3b2durooassvfxbn5 [61/79]
==> No binary for py-wheel-0.41.2-zvqsfwgwqkhnlfs3b2durooassvfxbn5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-zvqsfwgwqkhnlfs3b2durooassvfxbn5
  Stage: 0.29s.  Install: 0.48s.  Post-install: 0.07s.  Total: 0.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-zvqsfwgwqkhnlfs3b2durooassvfxbn5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5
==> Installing py-cython-3.0.8-nu273ewpdlo773zhpb7xfebaifkhj2ta [66/79]
==> No binary for py-cython-3.0.8-nu273ewpdlo773zhpb7xfebaifkhj2ta found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-nu273ewpdlo773zhpb7xfebaifkhj2ta
  Stage: 0.87s.  Install: 2m 34.25s.  Post-install: 0.17s.  Total: 2m 35.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-nu273ewpdlo773zhpb7xfebaifkhj2ta
==> Installing py-flit-core-3.9.0-svqsqvjomy5pi4xcbcrz57jvhefect5d [67/79]
==> No binary for py-flit-core-3.9.0-svqsqvjomy5pi4xcbcrz57jvhefect5d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-svqsqvjomy5pi4xcbcrz57jvhefect5d
  Stage: 0.31s.  Install: 0.69s.  Post-install: 0.08s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-svqsqvjomy5pi4xcbcrz57jvhefect5d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw
==> Installing py-packaging-23.1-wi7oy3cithb7gxbijhu6rduskbxn6rem [73/79]
==> No binary for py-packaging-23.1-wi7oy3cithb7gxbijhu6rduskbxn6rem found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-wi7oy3cithb7gxbijhu6rduskbxn6rem
  Stage: 0.32s.  Install: 0.65s.  Post-install: 0.06s.  Total: 1.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-wi7oy3cithb7gxbijhu6rduskbxn6rem
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj
==> Installing py-pyproject-metadata-0.7.1-oe3fcme443sjpzgo4dy4pxps7wtak3p5 [75/79]
==> No binary for py-pyproject-metadata-0.7.1-oe3fcme443sjpzgo4dy4pxps7wtak3p5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-oe3fcme443sjpzgo4dy4pxps7wtak3p5
  Stage: 0.29s.  Install: 0.74s.  Post-install: 0.06s.  Total: 1.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-oe3fcme443sjpzgo4dy4pxps7wtak3p5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow
==> Installing py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s [77/79]
==> No binary for py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.3.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s
  Stage: 2.71s.  Install: 51.48s.  Post-install: 0.32s.  Total: 54.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s
==> Installing nlopt-2.7.1-jicnvcz7zwadkiq4bbjkekbsqasuzaix [78/79]
==> No binary for nlopt-2.7.1-jicnvcz7zwadkiq4bbjkekbsqasuzaix found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-jicnvcz7zwadkiq4bbjkekbsqasuzaix
  Stage: 1.78s.  Cmake: 4.69s.  Build: 7.80s.  Install: 0.19s.  Post-install: 0.07s.  Total: 14.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-jicnvcz7zwadkiq4bbjkekbsqasuzaix
==> Installing platoengine-develop-jkidvtfxkzao454kwq25cp2btehhxdyg [79/79]
==> No binary for platoengine-develop-jkidvtfxkzao454kwq25cp2btehhxdyg found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

7 errors found in build log:
     1185                     from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqx
             ffvfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     1186                     from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqx
             ffvfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     1187                     from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqx
             ffvfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     1188                     from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqx
             ffvfyblow/include/XTK/cl_XTK_Model.hpp:31,
     1189                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK
             _Application.hpp:47,
     1190                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK
             _Application.cpp:50:
  >> 1191    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/
             SDF/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such 
             file or directory
     1192       18 | #include "SDF_Tools.hpp"
     1193          |          ^~~~~~~~~~~~~~~
     1194    compilation terminated.
  >> 1195    make[2]: *** [apps/xtk/CMakeFiles/PlatoXTK.dir/build.make:79: apps
             /xtk/CMakeFiles/PlatoXTK.dir/Plato_XTK_Application.cpp.o] Error 1
     1196    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             jkidvtf'
  >> 1197    make[1]: *** [CMakeFiles/Makefile2:2485: apps/xtk/CMakeFiles/Plato
             XTK.dir/all] Error 2
     1198    make[1]: *** Waiting for unfinished jobs....
     1199    [ 37%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/parse_unit_test.cpp.o
     1200    cd /projects/NT_Morph/engine/spack-build-jkidvtf/apps/services/uni
             ttest && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/
             bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO
             _LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_
             PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DE
             PENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7n
             yfajbzsiuywpyhqrcsltj/include -I/projects/NT_Morph/engine/apps -I/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp/include -I/
             projects/NT_Morph/engine/base/src/dakota -I/projects/NT_Morph/engi
             ne/base/src/analyze -I/projects/NT_Morph/engine/base/src/optimize 
             -I/projects/NT_Morph/engine/base/src/operations -I/projects/NT_Mor
             ph/engine/base/src/tools -I/projects/NT_Morph/engine/base/src/prox
             y -I/projects/NT_Morph/engine/base/src/models -I/projects/NT_Morph
             /engine/base/src/data_layer -I/projects/NT_Morph/engine/base/src/i
             nput_generator -I/projects/NT_Morph/engine/base/src/Filters -I/pro
             jects/NT_Morph/engine/base/src/interface -I/projects/NT_Morph/engi
             ne/base/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/Engi
             neInterfaceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/BoundedSupportFunction -I/projects/N
             T_Morph/engine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptim
             ization -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrar
             y/Example -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibr
             ary/Filter -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLib
             rary/Geometry -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/Helper -I/projects/NT_Morph/engine/base/src/PlatoSubproble
             mLibrary/ParameterData -I/projects/NT_Morph/engine/base/src/PlatoS
             ubproblemLibrary/SpatialSearching -I/projects/NT_Morph/engine/base
             /src/xtk -I/projects/NT_Morph/engine/apps/services/unittest -I/pro
             jects/NT_Morph/engine/base/src/prune/main -I/projects/NT_Morph/eng
             ine/base/src/support_structure/main -I/projects/NT_Morph/engine/ba
             se/src/DecomposeMesh -I/projects/NT_Morph/engine/apps/services -I/
             projects/NT_Morph/engine/apps/services/proxy -I/projects/NT_Morph/
             engine/base/src/PlatoSubproblemLibraryInterface -I/projects/NT_Mor
             ph/engine/base/src/PlatoSubproblemLibrary/AbstractInterface -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/ActivationFu
             nction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
             /DataLossFunction -I/projects/NT_Morph/engine/base/src/PlatoSubpro
             blemLibrary/DataOrganizer -I/projects/NT_Morph/engine/base/src/Pla
             toSubproblemLibrary/DecisionMetric -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/DistanceVoting -I/projects/NT_Morph/e
             ngine/base/src/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/e
             ngine/base/src/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/e
             ngine/base/src/PlatoSubproblemLibrary/InputOutput -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/InvertibleUnitRange -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Learning
             Preprocessor -I/projects/NT_Morph/engine/base/src/PlatoSubproblemL
             ibrary/NeighborsSearching -I/projects/NT_Morph/engine/base/src/Pla
             toSubproblemLibrary/NodeSetMatching -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/SupervisedLearning -I/projects/NT_Mo
             rph/engine/base/src/PlatoSubproblemLibrary/VectorKernel -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfg
             cgkiohu/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqm
             xx4z5fiqc5qpg/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixe
             yrsymn4aufifyhx42nynpiq/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abt
             gnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12
             .2-ux5ibruryos4hrtrzmaodffdbhec4o6k/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sui
             te-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lq
             ujwib/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365ef
             slhyoqwg/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynya
             rmhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3
             ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googlete
             st-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi/include -march=skylake-
             avx512 -mtune=skylake-avx512   -fPIC -fpermissive -lgfortran -O3 -
             DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -MD -MT apps/s
             ervices/unittest/CMakeFiles/PlatoMainUnitTester.dir/parse_unit_tes
             t.cpp.o -MF CMakeFiles/PlatoMainUnitTester.dir/parse_unit_test.cpp
             .o.d -o CMakeFiles/PlatoMainUnitTester.dir/parse_unit_test.cpp.o -
             c /projects/NT_Morph/engine/apps/services/unittest/parse_unit_test
             .cpp
     1201    [ 38%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGenerator.cpp.o
     1202    cd /projects/NT_Morph/engine/spack-build-jkidvtf/base/src/input_ge
             nerator && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vq
             j/bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_
             NO_LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABL
             E_PRUNE -DESP_ENABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -
             DUSING_OPEN_MPI -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqr
             csltj/include -I/projects/NT_Morph/engine/apps -I/projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3
             .14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp/include -I/projects/NT_Morp
             h/engine/base/src/dakota -I/projects/NT_Morph/engine/base/src/anal
             yze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT_M
             orph/engine/base/src/operations -I/projects/NT_Morph/engine/base/s
             rc/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT
             _Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/src
             /data_layer -I/projects/NT_Morph/engine/base/src/input_generator -
             I/projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/e
             ngine/base/src/interface -I/projects/NT_Morph/engine/base/src/geom
             etry/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPla
             toSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubp
             roblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubp
             roblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/proje
             cts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/pr
             ojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -
             I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramet
             erData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
             /SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/proj
             ects/NT_Morph/engine/apps/services/unittest -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qp
             g/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufif
             yhx42nynpiq/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6w
             b7gjydf4x53idpxd3/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibrury
             os4hrtrzmaodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.
             13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/s
             uperlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j
             26l2upqhkklhe/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4
             a4zpt6lbvjsepog4t6/include -march=skylake-avx512 -mtune=skylake-av
             x512   -fPIC -fpermissive -lgfortran -O3 -DNDEBUG -march=skylake-a
             vx512 -mtune=skylake-avx512 -MD -MT base/src/input_generator/CMake
             Files/XMLGenerator.dir/XMLGenerator.cpp.o -MF CMakeFiles/XMLGenera
             tor.dir/XMLGenerator.cpp.o.d -o CMakeFiles/XMLGenerator.dir/XMLGen
             erator.cpp.o -c /projects/NT_Morph/engine/base/src/input_generator
             /XMLGenerator.cpp
     1203    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqx
             ffvfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,

     ...

     1205                     from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqx
             ffvfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     1206                     from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqx
             ffvfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     1207                     from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqx
             ffvfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     1208                     from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqx
             ffvfyblow/include/XTK/cl_XTK_Model.hpp:31,
     1209                     from /projects/NT_Morph/engine/apps/hmr/Morph_HMR
             .hpp:19,
     1210                     from /projects/NT_Morph/engine/apps/hmr/Morph_App
             .cpp:1:
  >> 1211    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/
             SDF/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such 
             file or directory
     1212       18 | #include "SDF_Tools.hpp"
     1213          |          ^~~~~~~~~~~~~~~
     1214    compilation terminated.
  >> 1215    make[2]: *** [apps/hmr/CMakeFiles/MorphApp.dir/build.make:79: apps
             /hmr/CMakeFiles/MorphApp.dir/Morph_App.cpp.o] Error 1
     1216    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             jkidvtf'
  >> 1217    make[1]: *** [CMakeFiles/Makefile2:2624: apps/hmr/CMakeFiles/Morph
             App.dir/all] Error 2
     1218    [ 38%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/Plato_StkMeshUtils.cpp.o
     1219    cd /projects/NT_Morph/engine/spack-build-jkidvtf/apps/services/uni
             ttest && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/
             bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO
             _LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_
             PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DE
             PENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7n
             yfajbzsiuywpyhqrcsltj/include -I/projects/NT_Morph/engine/apps -I/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp/include -I/
             projects/NT_Morph/engine/base/src/dakota -I/projects/NT_Morph/engi
             ne/base/src/analyze -I/projects/NT_Morph/engine/base/src/optimize 
             -I/projects/NT_Morph/engine/base/src/operations -I/projects/NT_Mor
             ph/engine/base/src/tools -I/projects/NT_Morph/engine/base/src/prox
             y -I/projects/NT_Morph/engine/base/src/models -I/projects/NT_Morph
             /engine/base/src/data_layer -I/projects/NT_Morph/engine/base/src/i
             nput_generator -I/projects/NT_Morph/engine/base/src/Filters -I/pro
             jects/NT_Morph/engine/base/src/interface -I/projects/NT_Morph/engi
             ne/base/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/Engi
             neInterfaceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/BoundedSupportFunction -I/projects/N
             T_Morph/engine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptim
             ization -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrar
             y/Example -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibr
             ary/Filter -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLib
             rary/Geometry -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/Helper -I/projects/NT_Morph/engine/base/src/PlatoSubproble
             mLibrary/ParameterData -I/projects/NT_Morph/engine/base/src/PlatoS
             ubproblemLibrary/SpatialSearching -I/projects/NT_Morph/engine/base
             /src/xtk -I/projects/NT_Morph/engine/apps/services/unittest -I/pro
             jects/NT_Morph/engine/base/src/prune/main -I/projects/NT_Morph/eng
             ine/base/src/support_structure/main -I/projects/NT_Morph/engine/ba
             se/src/DecomposeMesh -I/projects/NT_Morph/engine/apps/services -I/
             projects/NT_Morph/engine/apps/services/proxy -I/projects/NT_Morph/
             engine/base/src/PlatoSubproblemLibraryInterface -I/projects/NT_Mor
             ph/engine/base/src/PlatoSubproblemLibrary/AbstractInterface -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/ActivationFu
             nction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
             /DataLossFunction -I/projects/NT_Morph/engine/base/src/PlatoSubpro
             blemLibrary/DataOrganizer -I/projects/NT_Morph/engine/base/src/Pla
             toSubproblemLibrary/DecisionMetric -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/DistanceVoting -I/projects/NT_Morph/e
             ngine/base/src/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/e
             ngine/base/src/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/e
             ngine/base/src/PlatoSubproblemLibrary/InputOutput -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/InvertibleUnitRange -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Learning
             Preprocessor -I/projects/NT_Morph/engine/base/src/PlatoSubproblemL
             ibrary/NeighborsSearching -I/projects/NT_Morph/engine/base/src/Pla
             toSubproblemLibrary/NodeSetMatching -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/SupervisedLearning -I/projects/NT_Mo
             rph/engine/base/src/PlatoSubproblemLibrary/VectorKernel -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfg
             cgkiohu/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqm
             xx4z5fiqc5qpg/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixe
             yrsymn4aufifyhx42nynpiq/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abt
             gnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12
             .2-ux5ibruryos4hrtrzmaodffdbhec4o6k/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sui
             te-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lq
             ujwib/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365ef
             slhyoqwg/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynya
             rmhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3
             ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googlete
             st-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi/include -march=skylake-
             avx512 -mtune=skylake-avx512   -fPIC -fpermissive -lgfortran -O3 -
             DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -MD -MT apps/s
             ervices/unittest/CMakeFiles/PlatoMainUnitTester.dir/Plato_StkMeshU
             tils.cpp.o -MF CMakeFiles/PlatoMainUnitTester.dir/Plato_StkMeshUti
             ls.cpp.o.d -o CMakeFiles/PlatoMainUnitTester.dir/Plato_StkMeshUtil
             s.cpp.o -c /projects/NT_Morph/engine/apps/services/unittest/Plato_
             StkMeshUtils.cpp
     1220    [ 38%] Building CXX object apps/esp/CMakeFiles/PlatoESP.dir/PlatoE
             SPApp.cpp.o
     1221    cd /projects/NT_Morph/engine/spack-build-jkidvtf/apps/esp && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-1
             21Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj/include -I/projects/NT_Morp
             h/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrco
             gaofp/include -I/projects/NT_Morph/engine/base/src/dakota -I/proje
             cts/NT_Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/b
             ase/src/optimize -I/projects/NT_Morph/engine/base/src/operations -
             I/projects/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/eng
             ine/base/src/proxy -I/projects/NT_Morph/engine/base/src/models -I/
             projects/NT_Morph/engine/base/src/data_layer -I/projects/NT_Morph/
             engine/base/src/input_generator -I/projects/NT_Morph/engine/base/s
             rc/Filters -I/projects/NT_Morph/engine/base/src/interface -I/proje
             cts/NT_Morph/engine/base/src/geometry/ESP -I/projects/NT_Morph/eng
             ine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I/projects/N
             T_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I/projects/N
             T_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedSupportFunct
             ion -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Di
             screteGlobalOptimization -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/Example -I/projects/NT_Morph/engine/base/src/Pl
             atoSubproblemLibrary/Filter -I/projects/NT_Morph/engine/base/src/P
             latoSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/base/sr
             c/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/base/s
             rc/PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/engin
             e/base/src/PlatoSubproblemLibrary/SpatialSearching -I/projects/NT_
             Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/service
             s/unittest -I/projects/NT_Morph/engine/base/src/prune/main -I/proj
             ects/NT_Morph/engine/apps/services -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ne
             tcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/include -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynp
             iq/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x
             53idpxd3/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzm
             aodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycm
             vqdhxrm7hxpja43z4vndafknlzzx/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-di
             st-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhk
             klhe/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbv
             jsepog4t6/include -march=skylake-avx512 -mtune=skylake-avx512   -f
             PIC -fpermissive -lgfortran -O3 -DNDEBUG -march=skylake-avx512 -mt
             une=skylake-avx512 -MD -MT apps/esp/CMakeFiles/PlatoESP.dir/PlatoE
             SPApp.cpp.o -MF CMakeFiles/PlatoESP.dir/PlatoESPApp.cpp.o.d -o CMa
             keFiles/PlatoESP.dir/PlatoESPApp.cpp.o -c /projects/NT_Morph/engin
             e/apps/esp/PlatoESPApp.cpp
     1222    [ 38%] Building CXX object apps/esp/CMakeFiles/PythonPlatoESP.dir/
             PlatoESPPythonModule.cpp.o
     1223    cd /projects/NT_Morph/engine/spack-build-jkidvtf/apps/esp && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DPythonPlatoESP_EXPORTS -DSTK_
             ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj/in
             clude -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hf
             knl4qtl3x6uohoyhz4yibvrcogaofp/include -I/projects/NT_Morph/engine
             /base/src/dakota -I/projects/NT_Morph/engine/base/src/analyze -I/p
             rojects/NT_Morph/engine/base/src/optimize -I/projects/NT_Morph/eng
             ine/base/src/operations -I/projects/NT_Morph/engine/base/src/tools
              -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_Morph/e
             ngine/base/src/models -I/projects/NT_Morph/engine/base/src/data_la
             yer -I/projects/NT_Morph/engine/base/src/input_generator -I/projec
             ts/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/engine/ba
             se/src/interface -I/projects/NT_Morph/engine/base/src/geometry/ESP
              -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlatoSubpro
             blemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/BoundedSupportFunction -I/projects/NT_Morph/engine/base/src/
             PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/Example -I/projects/NT
             _Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/projects/N
             T_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/project
             s/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I/projec
             ts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/ParameterData -
             I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Spatial
             Searching -I/projects/NT_Morph/engine/base/src/xtk -I/projects/NT_
             Morph/engine/apps/services/unittest -I/projects/NT_Morph/engine/ba
             se/src/prune/main -I/projects/NT_Morph/engine/apps/services -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7b
             brr/include/python3.11 -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2v
             wns7ftoq5argbyfgcgkiohu/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gq
             ee4bly7s7jgebkmcnrockhduhl4djq/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.
             9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/op
             enblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndaf
             knlzzx/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvq
             wsqdwg35yewkyx2gax2/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu
             254qk462jcwahsdi3wpz6lqujwib/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-p
             yb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/paralle
             l-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -mar
             ch=skylake-avx512 -mtune=skylake-avx512   -fPIC -fpermissive -lgfo
             rtran -O3 -DNDEBUG -fPIC -lmpi -march=skylake-avx512 -mtune=skylak
             e-avx512 -MD -MT apps/esp/CMakeFiles/PythonPlatoESP.dir/PlatoESPPy
             thonModule.cpp.o -MF CMakeFiles/PythonPlatoESP.dir/PlatoESPPythonM
             odule.cpp.o.d -o CMakeFiles/PythonPlatoESP.dir/PlatoESPPythonModul
             e.cpp.o -c /projects/NT_Morph/engine/apps/esp/PlatoESPPythonModule
             .cpp

     ...

     1982    [ 93%] Linking CXX executable PlatoXMLGenerator_UnitTester
     1983    cd /projects/NT_Morph/engine/spack-build-jkidvtf/base/src/input_ge
             nerator/unittest && /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfiblt
             wg7kqm7tq/bin/cmake -E cmake_link_script CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/link.txt --verbose=1
     1984    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512   -fPIC -fpermissiv
             e -lgfortran -O3 -DNDEBUG -Wno-unused-variable -Wno-write-strings 
             -DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGenerator_UnitMain.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGenerator_UnitT
             ester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/UnitTester
             Tools_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /Plato_Test_XMLGenerator.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/XMLGeneratorSrom_UnitTester.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/XMLGeneratorLaunch_UnitTester.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorDefineFile_UnitTest
             er.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorD
             akotaDriver_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/XMLGeneratorLaunchScript_UnitTester.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/XMLGeneratorParseMetaData_UnitTester.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorInterf
             aceFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/XMLGeneratorAugLagCriterion_UnitTester.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/XMLGeneratorRandomInterfaceFile_UnitTest
             er.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorP
             latoMainInputDeckFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/XMLGeneratorPlatoMainOperationFile_UnitTester.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorPlatoAn
             alyzeInputFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/XMLGeneratorPlatoAnalyzeOperationsFile_UnitTester.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorXTKInputDe
             ck_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XM
             LGeneratorXTKOperationFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/XMLGeneratorAnalyzeInputDeckDefinitions_Unit
             Tester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGen
             erator.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGen
             eratorProblem.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /XMLGeneratorParseRun.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/XMLGeneratorUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/XMLGeneratorParseBlock.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorParseLoads.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseOutput.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorRunMe
             tadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGen
             eratorDakotaProblem.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/__/XMLGeneratorParseAssembly.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/XMLGeneratorParseScenario.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/XMLGeneratorParseServices.cpp.o C
             MakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseMat
             erial.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGene
             ratorParseCriteria.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/XMLGeneratorOutputMetadata.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/XMLGeneratorParseObjective.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/XMLGeneratorOutputUtilities.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorStage
             sUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XM
             LGeneratorParserUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/XMLGeneratorParseConstraint.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorServiceMetadata.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorProblemUtil
             ities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGene
             ratorServiceUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/XMLGeneratorParseUncertainty.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/XMLGeneratorScenarioMetadata.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoXTKInput
             File.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGener
             atorConstraintMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/XMLGeneratorSharedDataUtilities.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/__/XMLGeneratorPerformersUtilities.cpp.o
              CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorUncert
             aintyMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /XMLGeneratorDefinesFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/XMLGeneratorPlatoXTKOperationFile.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoAnalyze
             Utilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorLaunchUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/XMLGeneratorInterfaceFileUtilities.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/XMLGeneratorGradBasedOptimizerOp
             tions.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGene
             ratorStagesOperationsUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/XMLGeneratorMaterialFunctionInterface.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoESPInp
             utFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/XMLGeneratorPlatoMainInputFileUtilities.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/__/XMLGeneratorParseOptimizationParamet
             ers.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torAnalyzeLoadFunctionInterface.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/XMLGeneratorRandomInterfaceFileUtilities.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorDakotaI
             nterfaceFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/XMLGeneratorAnalyzeMaterialModelUtilities.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorDakotaDriverInpu
             tFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/XMLGeneratorOptimizationParametersMetadata.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoESPOperationsFile
             Utilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorPlatoMainOperationFileUtilities.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorParseEssentialBoundaryCond
             ition.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGene
             ratorAnalyzeLoadTagFunctionInterface.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/XMLGeneratorParseMethodInputOptionsUtiliti
             es.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenerat
             orPlatoAnalyzeOperationsFileUtilities.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/XMLGeneratorLaunchScriptUtilities.cpp.o C
             MakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoMai
             nConstraintValueOperationInterface.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/XMLGeneratorPlatoMainConstraintGradientOpera
             tionInterface.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /analyze/XMLGeneratorSupportedCriteria.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/analyze/XMLGeneratorFactoryCriterion.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGener
             atorCriterionEvaluatorEnsemble.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/analyze/XMLGeneratorCriterionEvaluatorObjective.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGe
             neratorCriterionEvaluatorConstraint.cpp.o CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/__/analyze/XMLGeneratorCriterionEvaluatorSingl
             eConstraint.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/a
             nalyze/XMLGeneratorCriterionEvaluatorWeightedSumObjective.cpp.o CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorC
             riterionBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorCriterionMass.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/analyze/XMLGeneratorCriterionPnorm.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCri
             terionVolume.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorCriterionStateMisfit.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/analyze/XMLGeneratorCriterionDisplacem
             ent.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/X
             MLGeneratorCriterionStateResponse.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/analyze/XMLGeneratorCriterionVolumeAverage.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGene
             ratorCriterionScalarFunction.cpp.o CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/analyze/XMLGeneratorCriterionMassProperties.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerato
             rCriterionLocalConstraint.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/analyze/XMLGeneratorCriterionPowerSurfaceDensity.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenera
             torCriterionElasticEnergyPotential.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/analyze/XMLGeneratorCriterionThermoMechanica
             lCompliance.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/a
             nalyze/XMLGeneratorCriterionTwoPhasePowerSurfaceDensity.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCri
             terionStressConstraintMassMinimization.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/analyze/XMLGeneratorSupportedMaterials.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGen
             eratorFactoryMaterialModel.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/__/analyze/XMLGeneratorMaterialBase.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialIsot
             ropicThermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorMaterialIsotropicElastic.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialOrthot
             ropicElastic.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorMaterialIsotropicElectrical.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialIso
             tropicHyperElastic.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/analyze/XMLGeneratorMaterialIsotropicThermoElastic.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMa
             terialIsotropicElectroThermal.cpp.o CMakeFiles/PlatoXMLGenerator_U
             nitTester.dir/__/analyze/XMLGeneratorMaterialTwoPhaseIsotropicTher
             mal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/X
             MLGeneratorMaterialIsotropicThermoHyperElastic.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialTwoP
             haseIsotropicElectrical.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/analyze/XMLGeneratorMaterialTwoPhaseIsotropicElectroThe
             rmal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/
             XMLGeneratorSupportedProcedures.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/analyze/XMLGeneratorFactoryResidual.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorResi
             dualBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/anal
             yze/XMLGeneratorResidualMonolithic.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/analyze/XMLGeneratorResidualElectroThermal.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGen
             eratorResidualLinearThermoMechanical.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/analyze/XMLGeneratorResidualNonlinearTherm
             oMechanical.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/a
             nalyze/XMLGeneratorSupportedNeumannBoundaryConditions.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFacto
             ryNeumannBCs.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorNeumannScalarValued.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/analyze/XMLGeneratorNeumannVectorValued
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLG
             eneratorNeumannConvectiveThermalFlux.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/analyze/XMLGeneratorNeumannInterfaceAnalyz
             e.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XML
             GeneratorSupportedDirichletBoundaryConditions.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFactoryDirich
             letBCs.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyz
             e/XMLGeneratorDirichletBase.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/analyze/XMLGeneratorDirichletFixedValue.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorDiri
             chletTimeFunction.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.di
             r/__/analyze/XMLGeneratorDirichletInterfaceAnalyze.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSupporte
             dVolumeForces.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /analyze/XMLGeneratorFactoryVolumeForce.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceBase.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGener
             atorVolumeForceJouleHeating.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/analyze/XMLGeneratorVolumeForceCurrentSource.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerato
             rVolumeForceTwoPhaseCurrentSource.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/analyze/XMLGeneratorSupportedVolumeForceEvalu
             ators.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze
             /XMLGeneratorVolumeForceEvaluatorBase.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceEvaluatorA
             nalyze.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyz
             e/XMLGeneratorVolumeForceEvaluatorWeightedSum.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSupportedOutp
             utQoIs.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyz
             e/XMLGeneratorSimulatorBase.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/analyze/XMLGeneratorSimulatorAnalyze.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFactory
             Solver.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyz
             e/XMLGeneratorSolverBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/analyze/XMLGeneratorSolverNewtonRaphson.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorConcent
             ratedLoad.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/par
             ser/XMLGeneratorMetaData.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/parser/XMLGeneratorReadMetaData.cpp.o -o PlatoXMLGener
             ator_UnitTester  -Wl,-rpath,/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uoh
             oyhz4yibvrcogaofp/lib:/projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pjsegbjr7uxaljjo
             bftu4ucpahbimmhi/lib:/projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnroc
             khduhl4djq/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq
             2xbuysj/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewk
             yx2gax2/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vnd
             afknlzzx/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/l
             ib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/lib:/proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/lib:/projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parall
             el-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/lib:/projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ne
             tcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1
             .12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib:/projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.
             26-pjvjobixeyrsymn4aufifyhx42nynpiq/lib:::::::::::::::::::::::::::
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
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             :::::::::::::::::::: /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yi
             bvrcogaofp/lib/libipopt.so ../../tools/libPlatoParser.a ../../tool
             s/libPlatoExceptions.a ../../tools/libPlatoConsole.a ../../analyze
             /libPlatoAnalyze.a ../../data_layer/libPlatoDataLayer.a ../../Filt
             ers/libPlatoFilters.a ../../interface/libPlatoInterface.a ../../mo
             dels/libPlatoPenaltyModels.a ../../optimize/libPlatoOptimizer.a ..
             /../proxy/libPlatoProxy.a ../../PlatoSubproblemLibrary/Agent/libPl
             atoPSLAgent.a ../../PlatoSubproblemLibraryInterface/libPlatoPlatoK
             ernelLibraryInterface.a ../../PlatoSubproblemLibrary/SpatialSearch
             ing/libPlatoPSLSpatialSearching.a ../../PlatoSubproblemLibrary/Abs
             tractInterface/libPlatoPSLAbstractInterface.a ../../PlatoSubproble
             mLibrary/BoundedSupportFunction/libPlatoPSLBoundedSupportFunction.
             a ../../PlatoSubproblemLibrary/DiscreteGlobalOptimization/libPlato
             PSLDiscreteGlobalOptimization.a ../../PlatoSubproblemLibrary/Examp
             le/libPlatoPSLExample.a ../../PlatoSubproblemLibrary/Filter/libPla
             toPSLFilter.a ../../PlatoSubproblemLibrary/Geometry/libPlatoPSLGeo
             metry.a ../../PlatoSubproblemLibrary/Helper/libPlatoPSLHelper.a ..
             /../PlatoSubproblemLibrary/ParameterData/libPlatoPSLParameterData.
             a ../../tools/libPlatoParser.a /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pjsegbj
             r7uxaljjobftu4ucpahbimmhi/lib/libgtest.so.1.12.1 ../../Filters/lib
             PlatoFilters.a ../../data_layer/libPlatoDataLayer.a ../../tools/li
             bPlatoParser.a ../../tools/libPlatoExceptions.a ../../tools/libPla
             toConsole.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaof
             p/lib/libipopt.so ../../analyze/libPlatoAnalyze.a /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
             1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_serialization
             .so.1.84.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbu
             ysj/lib/librol.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvth
             gthfxrtq2xbuysj/lib/libmuelu-adapters.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libmuelu.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libintrep
             id2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xb
             uysj/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvth
             gthfxrtq2xbuysj/lib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libgaleri-epetra.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/li
             bifpack.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrt
             q2xbuysj/lib/libifpack2.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaph
             bi5e2qvthgthfxrtq2xbuysj/lib/libamesos2.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libamesos.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libtri
             linosss.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35
             yewkyx2gax2/lib/libsuperlu_dist.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesg
             aphbi5e2qvthgthfxrtq2xbuysj/lib/libminitensor.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libpercept.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib
             /libintrepid.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgt
             hfxrtq2xbuysj/lib/libsacado.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzes
             gaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_expreval.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_emend
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuys
             j/lib/libstk_balance_lib.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgap
             hbi5e2qvthgthfxrtq2xbuysj/lib/libstk_tools_lib.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_transfe
             r_utils_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgth
             fxrtq2xbuysj/lib/libstk_transfer.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_io_util.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_i
             o.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuy
             sj/lib/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaph
             bi5e2qvthgthfxrtq2xbuysj/lib/libshards.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_search.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/lib
             stk_math.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxr
             tq2xbuysj/lib/libstk_topology.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dz
             esgaphbi5e2qvthgthfxrtq2xbuysj/lib/libzoltan2.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_coupling
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuys
             j/lib/libstk_util_command_line.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-d
             zesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_util_diag.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_u
             til_registry.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgt
             hfxrtq2xbuysj/lib/libstk_util_env.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_util_parallel.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/l
             ibstk_util_util.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvt
             hgthfxrtq2xbuysj/lib/libanasazitpetra.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libModeLaplace.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/lib
             anasaziepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthg
             thfxrtq2xbuysj/lib/libanasazi.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dz
             esgaphbi5e2qvthgthfxrtq2xbuysj/lib/libbelosxpetra.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libbelostpe
             tra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xb
             uysj/lib/libbelosepetra.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaph
             bi5e2qvthgthfxrtq2xbuysj/lib/libbelos.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libaztecoo.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libxpet
             ra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq
             2xbuysj/lib/libxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi
             5e2qvthgthfxrtq2xbuysj/lib/libepetraext.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libtriutils.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/
             libklu.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndaf
             knlzzx/lib/libbtf.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxp
             ja43z4vndafknlzzx/lib/libumfpack.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-
             qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libcholmod.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite
             -sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libcolamd.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/
             libamd.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndaf
             knlzzx/lib/libcamd.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hx
             pja43z4vndafknlzzx/lib/libccolamd.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0
             -qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libcxsparse.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sui
             te-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libldl.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/l
             ibrbio.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndaf
             knlzzx/lib/libspqr.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hx
             pja43z4vndafknlzzx/lib/libsuitesparseconfig.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libnemesis.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libio_
             info_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxr
             tq2xbuysj/lib/libIonit.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphb
             i5e2qvthgthfxrtq2xbuysj/lib/libIotr.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIohb.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIogs.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib
             /libIotm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxr
             tq2xbuysj/lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi
             5e2qvthgthfxrtq2xbuysj/lib/libIovs.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIonull.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIocgns.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/
             lib/libIopg.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgth
             fxrtq2xbuysj/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesg
             aphbi5e2qvthgthfxrtq2xbuysj/lib/libIoex.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIoss.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libpamge
             n_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxr
             tq2xbuysj/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaph
             bi5e2qvthgthfxrtq2xbuysj/lib/libzoltan.so.15.0 -lm /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-
             1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/lib/libz.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.
             4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/lib/libcgns.so /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parm
             etis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/lib/libparmetis.so /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/lib/libmetis.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/l
             ibaprepro_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthg
             thfxrtq2xbuysj/lib/libmapvarlib.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libsuplib.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libsupes.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/
             libexodus_for.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthg
             thfxrtq2xbuysj/lib/libsuplib_cpp.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libsuplib_c.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libchaco.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/l
             ib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2
             qvthgthfxrtq2xbuysj/lib/libexodus.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcd
             f-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/lib/libpnetcdf.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/lib/libnetcdf.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib/libh
             df5.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/
             lib/libtacho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgt
             hfxrtq2xbuysj/lib/libtpetraext.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-d
             zesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libtpetrainout.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libtpetra.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj
             /lib/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi
             5e2qvthgthfxrtq2xbuysj/lib/libkokkostsqr.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libepetra.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libko
             kkoskernels.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x
             53idpxd3/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qv
             thgthfxrtq2xbuysj/lib/libteuchoskokkoscomm.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libteuchoskokkosco
             mpat.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2x
             buysj/lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dze
             sgaphbi5e2qvthgthfxrtq2xbuysj/lib/libteuchoscomm.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libteuchospa
             rameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgth
             fxrtq2xbuysj/lib/libteuchosparser.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.2
             6-pjvjobixeyrsymn4aufifyhx42nynpiq/lib/libopenblas.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/op
             enblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/lib/libopenblas.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/lib
             teuchosremainder.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qv
             thgthfxrtq2xbuysj/lib/libteuchoscore.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libkokkossimd.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libko
             kkosalgorithms.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvth
             gthfxrtq2xbuysj/lib/libkokkoscontainers.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libkokkoscore.so.15.0
              /usr/lib/x86_64-linux-gnu/libdl.a /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmv
             egfb4piqqmxx4z5fiqc5qpg/lib/libhwloc.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqe
             e4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_filesystem-mt.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_fil
             esystem.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
             /lib/libboost_graph-mt.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkm
             cnrockhduhl4djq/lib/libboost_graph.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4
             bly7s7jgebkmcnrockhduhl4djq/lib/libboost_log-mt.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_log_setup-mt
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/li
             bboost_log_setup.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrock
             hduhl4djq/lib/libboost_log.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jg
             ebkmcnrockhduhl4djq/lib/libboost_math_tr1.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.
             0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_tr1f-mt.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost
             _math_tr1f.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4
             djq/lib/libboost_math_tr1-mt.so /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7
             jgebkmcnrockhduhl4djq/lib/libboost_math_c99.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
             4.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_c99f-mt.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboo
             st_math_tr1l.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduh
             l4djq/lib/libboost_math_c99l.so /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7
             jgebkmcnrockhduhl4djq/lib/libboost_math_c99f.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_c99-mt.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboo
             st_math_tr1l-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockh
             duhl4djq/lib/libboost_math_c99l-mt.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4
             bly7s7jgebkmcnrockhduhl4djq/lib/libboost_program_options.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_pro
             gram_options-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockh
             duhl4djq/lib/libboost_regex.so /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7j
             gebkmcnrockhduhl4djq/lib/libboost_regex-mt.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84
             .0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_wserialization.so
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libbo
             ost_serialization.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnroc
             khduhl4djq/lib/libboost_serialization-mt.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0
             -gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_wserialization-mt.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libb
             oost_stacktrace_basic.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmc
             nrockhduhl4djq/lib/libboost_stacktrace_addr2line-mt.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/b
             oost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktra
             ce_basic-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl
             4djq/lib/libboost_stacktrace_noop.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4b
             ly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_noop-mt.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_s
             tacktrace_backtrace-mt.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkm
             cnrockhduhl4djq/lib/libboost_stacktrace_addr2line.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
             st-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace
             _backtrace.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4
             djq/lib/libboost_system-mt.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jg
             ebkmcnrockhduhl4djq/lib/libboost_system.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-
             gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_thread-mt.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_thre
             ad.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/
             libboost_timer.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhd
             uhl4djq/lib/libboost_timer-mt.so
     1985    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             jkidvtf'
     1986    [ 93%] Built target PlatoXMLGenerator_UnitTester
     1987    make[1]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             jkidvtf'
  >> 1988    make: *** [Makefile:149: all] Error 2

See build log for details:
  /projects/NT_Morph/engine/spack-build-out.txt

==> Error: platoengine-develop-jkidvtfxkzao454kwq25cp2btehhxdyg: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-yp7lguprymvy7wa53j5q2o6kcglgcjdr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.1-6ftlsskcl2dt4axznah2kw6hyliwyxmm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg
==> Installing arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem [51/73]
==> No binary for arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem
  Stage: 0.40s.  Cmake: 0.38s.  Build: 0.06s.  Install: 0.10s.  Post-install: 0.06s.  Total: 1.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-jicnvcz7zwadkiq4bbjkekbsqasuzaix
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow
==> Installing platoengine-develop-jkidvtfxkzao454kwq25cp2btehhxdyg [71/73]
==> No binary for platoengine-develop-jkidvtfxkzao454kwq25cp2btehhxdyg found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

25 errors found in build log:
     662                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     663                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     664                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     665                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     666                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Application.hpp:47,
     667                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Application.cpp:50:
  >> 668    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     669       18 | #include "SDF_Tools.hpp"
     670          |          ^~~~~~~~~~~~~~~
     671    compilation terminated.
     672    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,
     673                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/st_GEN_Geometry_Engine_Parameters.hpp:16,
     674                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     675                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     676                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     677                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     678                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Application.hpp:47,
     679                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Local_Op_Save_To_Hdf5.hpp:13,
     680                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Local_Op_Save_To_Hdf5.cpp:8:
  >> 681    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     682       18 | #include "SDF_Tools.hpp"
     683          |          ^~~~~~~~~~~~~~~
     684    compilation terminated.
     685    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,
     686                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/st_GEN_Geometry_Engine_Parameters.hpp:16,
     687                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     688                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     689                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     690                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     691                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Application.hpp:47,
     692                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Local_Op_Sensitivity.hpp:12,
     693                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Local_Op_Sensitivity.cpp:9:
  >> 694    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     695       18 | #include "SDF_Tools.hpp"
     696          |          ^~~~~~~~~~~~~~~
     697    compilation terminated.
     698    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,
     699                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/st_GEN_Geometry_Engine_Parameters.hpp:16,
     700                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     701                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     702                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     703                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     704                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Application.hpp:47,
     705                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Local_Op_Generate_Model.hpp:47,
     706                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Local_Op_Generate_Model.cpp:8:
  >> 707    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     708       18 | #include "SDF_Tools.hpp"
     709          |          ^~~~~~~~~~~~~~~
     710    compilation terminated.
  >> 711    make[2]: *** [apps/xtk/CMakeFiles/PlatoXTK.dir/build.make:79: apps/
            xtk/CMakeFiles/PlatoXTK.dir/Plato_XTK_Application.cpp.o] Error 1
     712    make[2]: *** Waiting for unfinished jobs....
     713    make  -f apps/bcpso_proxy/CMakeFiles/ProxyBCPSO.dir/build.make apps
            /bcpso_proxy/CMakeFiles/ProxyBCPSO.dir/depend
     714    make[2]: Entering directory '/projects/NT_Morph/engine/spack-build-
            jkidvtf'
     715    cd /projects/NT_Morph/engine/spack-build-jkidvtf && /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
            3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq/bin/cmake -E cmake_depends 
            "Unix Makefiles" /projects/NT_Morph/engine /projects/NT_Morph/engin
            e/apps/bcpso_proxy /projects/NT_Morph/engine/spack-build-jkidvtf /p
            rojects/NT_Morph/engine/spack-build-jkidvtf/apps/bcpso_proxy /proje
            cts/NT_Morph/engine/spack-build-jkidvtf/apps/bcpso_proxy/CMakeFiles
            /ProxyBCPSO.dir/DependInfo.cmake "--color="
     716    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-j
            kidvtf'
     717    make  -f apps/bcpso_proxy/CMakeFiles/ProxyBCPSO.dir/build.make apps
            /bcpso_proxy/CMakeFiles/ProxyBCPSO.dir/build
  >> 718    make[2]: *** [apps/xtk/CMakeFiles/PlatoXTK.dir/build.make:149: apps
            /xtk/CMakeFiles/PlatoXTK.dir/Plato_XTK_Local_Op_Save_To_Hdf5.cpp.o]
             Error 1
     719    make  -f apps/statics/CMakeFiles/PlatoStatics.dir/build.make apps/s
            tatics/CMakeFiles/PlatoStatics.dir/depend
  >> 720    make[2]: *** [apps/xtk/CMakeFiles/PlatoXTK.dir/build.make:121: apps
            /xtk/CMakeFiles/PlatoXTK.dir/Plato_XTK_Local_Op_Sensitivity.cpp.o] 
            Error 1
     721    make[2]: Entering directory '/projects/NT_Morph/engine/spack-build-
            jkidvtf'
     722    cd /projects/NT_Morph/engine/spack-build-jkidvtf && /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-
            3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq/bin/cmake -E cmake_depends 
            "Unix Makefiles" /projects/NT_Morph/engine /projects/NT_Morph/engin
            e/apps/statics /projects/NT_Morph/engine/spack-build-jkidvtf /proje
            cts/NT_Morph/engine/spack-build-jkidvtf/apps/statics /projects/NT_M
            orph/engine/spack-build-jkidvtf/apps/statics/CMakeFiles/PlatoStatic
            s.dir/DependInfo.cmake "--color="
     723    make[2]: Entering directory '/projects/NT_Morph/engine/spack-build-
            jkidvtf'
  >> 724    make[2]: *** [apps/xtk/CMakeFiles/PlatoXTK.dir/build.make:107: apps
            /xtk/CMakeFiles/PlatoXTK.dir/Plato_XTK_Local_Op_Generate_Model.cpp.
            o] Error 1
     725    [ 94%] Building CXX object apps/bcpso_proxy/CMakeFiles/ProxyBCPSO.d
            ir/ProxyMainBCPSO.cpp.o
     726    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-j
            kidvtf'
     727    make  -f apps/statics/CMakeFiles/PlatoStatics.dir/build.make apps/s
            tatics/CMakeFiles/PlatoStatics.dir/build
     728    cd /projects/NT_Morph/engine/spack-build-jkidvtf/apps/bcpso_proxy &
            & /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/bin/mpic+
            + -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUI
            LD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP
            _ENABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-
            121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj/include -I/projects/NT_Morp
            h/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcoga
            ofp/include -I/projects/NT_Morph/engine/base/src/dakota -I/projects
            /NT_Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base/
            src/optimize -I/projects/NT_Morph/engine/base/src/operations -I/pro
            jects/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine/ba
            se/src/proxy -I/projects/NT_Morph/engine/base/src/models -I/project
            s/NT_Morph/engine/base/src/data_layer -I/projects/NT_Morph/engine/b
            ase/src/input_generator -I/projects/NT_Morph/engine/base/src/Filter
            s -I/projects/NT_Morph/engine/base/src/interface -I/projects/NT_Mor
            ph/engine/base/src/geometry/ESP -I/projects/NT_Morph/engine/base/sr
            c/EngineInterfaceToPlatoSubproblemLibrary -I/projects/NT_Morph/engi
            ne/base/src/PlatoSubproblemLibrary/Agent -I/projects/NT_Morph/engin
            e/base/src/PlatoSubproblemLibrary/BoundedSupportFunction -I/project
            s/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOpt
            imization -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/Example -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibr
            ary/Filter -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibr
            ary/Geometry -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
            brary/Helper -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
            brary/ParameterData -I/projects/NT_Morph/engine/base/src/PlatoSubpr
            oblemLibrary/SpatialSearching -I/projects/NT_Morph/engine/base/src/
            xtk -I/projects/NT_Morph/engine/apps/services/unittest -I/projects/
            NT_Morph/engine/base/src/prune/main -I/projects/NT_Morph/engine/bas
            e/src/support_structure/main -I/projects/NT_Morph/engine/base/src/D
            ecomposeMesh -I/projects/NT_Morph/engine/apps/services -isystem /pr
            ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
            1.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/include -isy
            stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/inclu
            de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/
            include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
            04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5
            qpg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufif
            yhx42nynpiq/include -isystem /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7
            gjydf4x53idpxd3/include -isystem /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4h
            rtrzmaodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/opt/s
            pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-q
            ycmvqdhxrm7hxpja43z4vndafknlzzx/include -isystem /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-d
            ist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/include -isystem /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/include -isystem 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/i
            nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t
            6/include -march=skylake-avx512 -mtune=skylake-avx512   -fPIC -fper
            missive -lgfortran -O3 -DNDEBUG -march=skylake-avx512 -mtune=skylak
            e-avx512 -MD -MT apps/bcpso_proxy/CMakeFiles/ProxyBCPSO.dir/ProxyMa
            inBCPSO.cpp.o -MF CMakeFiles/ProxyBCPSO.dir/ProxyMainBCPSO.cpp.o.d 
            -o CMakeFiles/ProxyBCPSO.dir/ProxyMainBCPSO.cpp.o -c /projects/NT_M
            orph/engine/apps/bcpso_proxy/ProxyMainBCPSO.cpp
     729    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,
     730                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/st_GEN_Geometry_Engine_Parameters.hpp:16,

     ...

     732                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     733                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     734                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     735                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Application.hpp:47,
     736                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Local_Op_Load_From_Hdf5.hpp:13,
     737                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Local_Op_Load_From_Hdf5.cpp:8:
  >> 738    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     739       18 | #include "SDF_Tools.hpp"
     740          |          ^~~~~~~~~~~~~~~
     741    compilation terminated.
     742    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,
     743                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/st_GEN_Geometry_Engine_Parameters.hpp:16,
     744                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     745                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     746                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     747                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     748                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Application.hpp:47,
     749                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Local_Op_Compute_Bounds.hpp:47,
     750                     from /projects/NT_Morph/engine/apps/xtk/Plato_XTK_
            Local_Op_Compute_Bounds.cpp:8:
  >> 751    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     752       18 | #include "SDF_Tools.hpp"
     753          |          ^~~~~~~~~~~~~~~
     754    compilation terminated.
     755    make[2]: Entering directory '/projects/NT_Morph/engine/spack-build-
            jkidvtf'
     756    [ 94%] Building CXX object apps/statics/CMakeFiles/PlatoStatics.dir
            /main.cpp.o
     757    cd /projects/NT_Morph/engine/spack-build-jkidvtf/apps/statics && /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/bin/mpic++ -D
            BOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
            N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_ENA
            BLED -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121L
            in-b6m34ocoj7nyfajbzsiuywpyhqrcsltj/include -I/projects/NT_Morph/en
            gine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp/
            include -I/projects/NT_Morph/engine/base/src/dakota -I/projects/NT_
            Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base/src/
            optimize -I/projects/NT_Morph/engine/base/src/operations -I/project
            s/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine/base/s
            rc/proxy -I/projects/NT_Morph/engine/base/src/models -I/projects/NT
            _Morph/engine/base/src/data_layer -I/projects/NT_Morph/engine/base/
            src/input_generator -I/projects/NT_Morph/engine/base/src/Filters -I
            /projects/NT_Morph/engine/base/src/interface -I/projects/NT_Morph/e
            ngine/base/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/En
            gineInterfaceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/b
            ase/src/PlatoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/ba
            se/src/PlatoSubproblemLibrary/BoundedSupportFunction -I/projects/NT
            _Morph/engine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimiz
            ation -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/E
            xample -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
            Filter -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
            Geometry -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrar
            y/Helper -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrar
            y/ParameterData -I/projects/NT_Morph/engine/base/src/PlatoSubproble
            mLibrary/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk 
            -I/projects/NT_Morph/engine/apps/services/unittest -I/projects/NT_M
            orph/engine/base/src/prune/main -I/projects/NT_Morph/engine/base/sr
            c/support_structure/main -I/projects/NT_Morph/engine/base/src/Decom
            poseMesh -I/projects/NT_Morph/engine/apps/services -isystem /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/include -isystem
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/include -
            isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/incl
            ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/
            include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
            04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx4
            2nynpiq/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
            buntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjyd
            f4x53idpxd3/include -isystem /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrz
            maodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmv
            qdhxrm7hxpja43z4vndafknlzzx/include -isystem /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-
            8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/include -isystem /projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pa
            rmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/include -isystem /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /pr
            ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
            1.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/inclu
            de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/in
            clude -march=skylake-avx512 -mtune=skylake-avx512   -fPIC -fpermiss
            ive -lgfortran -O3 -DNDEBUG -march=skylake-avx512 -mtune=skylake-av
            x512 -MD -MT apps/statics/CMakeFiles/PlatoStatics.dir/main.cpp.o -M
            F CMakeFiles/PlatoStatics.dir/main.cpp.o.d -o CMakeFiles/PlatoStati
            cs.dir/main.cpp.o -c /projects/NT_Morph/engine/apps/statics/main.cp
            p
  >> 758    make[2]: *** [apps/xtk/CMakeFiles/PlatoXTK.dir/build.make:135: apps
            /xtk/CMakeFiles/PlatoXTK.dir/Plato_XTK_Local_Op_Load_From_Hdf5.cpp.
            o] Error 1
  >> 759    make[2]: *** [apps/xtk/CMakeFiles/PlatoXTK.dir/build.make:93: apps/
            xtk/CMakeFiles/PlatoXTK.dir/Plato_XTK_Local_Op_Compute_Bounds.cpp.o
            ] Error 1
     760    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-j
            kidvtf'
  >> 761    make[1]: *** [CMakeFiles/Makefile2:2485: apps/xtk/CMakeFiles/PlatoX
            TK.dir/all] Error 2
     762    make[1]: *** Waiting for unfinished jobs....
     763    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,
     764                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/st_GEN_Geometry_Engine_Parameters.hpp:16,
     765                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     766                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     767                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     768                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     769                     from /projects/NT_Morph/engine/apps/hmr/Morph_HMR.
            hpp:19,
     770                     from /projects/NT_Morph/engine/apps/hmr/Morph_App.
            cpp:1:
  >> 771    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     772       18 | #include "SDF_Tools.hpp"
     773          |          ^~~~~~~~~~~~~~~
     774    compilation terminated.
     775    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,
     776                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/st_GEN_Geometry_Engine_Parameters.hpp:16,
     777                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     778                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     779                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     780                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     781                     from /projects/NT_Morph/engine/apps/hmr/Morph_HMR.
            hpp:19,
     782                     from /projects/NT_Morph/engine/apps/hmr/Morph_Para
            meters.hpp:4,
     783                     from /projects/NT_Morph/engine/apps/hmr/Morph_Para
            meters.cpp:1:
  >> 784    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     785       18 | #include "SDF_Tools.hpp"
     786          |          ^~~~~~~~~~~~~~~
     787    compilation terminated.
     788    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,
     789                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/st_GEN_Geometry_Engine_Parameters.hpp:16,
     790                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     791                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     792                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     793                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     794                     from /projects/NT_Morph/engine/apps/hmr/Morph_HMR.
            hpp:19,
     795                     from /projects/NT_Morph/engine/apps/hmr/Morph_Mesh
            .hpp:4,
     796                     from /projects/NT_Morph/engine/apps/hmr/Morph_Mesh
            .cpp:1:
  >> 797    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     798       18 | #include "SDF_Tools.hpp"
     799          |          ^~~~~~~~~~~~~~~
     800    compilation terminated.
     801    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,
     802                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/st_GEN_Geometry_Engine_Parameters.hpp:16,
     803                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     804                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     805                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     806                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     807                     from /projects/NT_Morph/engine/apps/hmr/Morph_HMR.
            hpp:19,
     808                     from /projects/NT_Morph/engine/apps/hmr/Morph_Geom
            etry.hpp:4,
     809                     from /projects/NT_Morph/engine/apps/hmr/Morph_Geom
            etry.cpp:1:
  >> 810    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     811       18 | #include "SDF_Tools.hpp"
     812          |          ^~~~~~~~~~~~~~~
     813    compilation terminated.
  >> 814    make[2]: *** [apps/hmr/CMakeFiles/MorphApp.dir/build.make:79: apps/
            hmr/CMakeFiles/MorphApp.dir/Morph_App.cpp.o] Error 1
     815    make[2]: *** Waiting for unfinished jobs....
  >> 816    make[2]: *** [apps/hmr/CMakeFiles/MorphApp.dir/build.make:121: apps
            /hmr/CMakeFiles/MorphApp.dir/Morph_Parameters.cpp.o] Error 1
  >> 817    make[2]: *** [apps/hmr/CMakeFiles/MorphApp.dir/build.make:107: apps
            /hmr/CMakeFiles/MorphApp.dir/Morph_Mesh.cpp.o] Error 1
  >> 818    make[2]: *** [apps/hmr/CMakeFiles/MorphApp.dir/build.make:93: apps/
            hmr/CMakeFiles/MorphApp.dir/Morph_Geometry.cpp.o] Error 1
     819    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Surface_Mesh_Geometry.hpp:13,
     820                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/st_GEN_Geometry_Engine_Parameters.hpp:16,
     821                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/GEN/cl_GEN_Geometry_Engine.hpp:14,
     822                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Background_Mesh.hpp:44,
     823                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Enrichment.hpp:39,
     824                     from /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxff
            vfyblow/include/XTK/cl_XTK_Model.hpp:31,
     825                     from /projects/NT_Morph/engine/apps/hmr/Morph_HMR.
            hpp:19,
     826                     from /projects/NT_Morph/engine/apps/hmr/Morph_Work
            flow.hpp:4,
     827                     from /projects/NT_Morph/engine/apps/hmr/Morph_Work
            flow.cpp:1:
  >> 828    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/moris-main-tlys2nkfe5gj6mxfg6dksqxffvfyblow/include/GEN/SD
            F/fn_SDF_Raycast.hpp:18:10: fatal error: SDF_Tools.hpp: No such fil
            e or directory
     829       18 | #include "SDF_Tools.hpp"
     830          |          ^~~~~~~~~~~~~~~
     831    compilation terminated.
  >> 832    make[2]: *** [apps/hmr/CMakeFiles/MorphApp.dir/build.make:135: apps
            /hmr/CMakeFiles/MorphApp.dir/Morph_Workflow.cpp.o] Error 1
     833    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-j
            kidvtf'
  >> 834    make[1]: *** [CMakeFiles/Makefile2:2624: apps/hmr/CMakeFiles/MorphA
            pp.dir/all] Error 2
     835    [ 94%] Linking CXX executable KsalProxy
     836    cd /projects/NT_Morph/engine/spack-build-jkidvtf/apps/ksal_proxy &&
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq/bin/cmake -
            E cmake_link_script CMakeFiles/KsalProxy.dir/link.txt --verbose=1
     837    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/bin/mpic++ 
             -march=skylake-avx512 -mtune=skylake-avx512   -fPIC -fpermissive -
            lgfortran -O3 -DNDEBUG -DKOKKOS_DEPENDENCE -march=skylake-avx512 -m
            tune=skylake-avx512 CMakeFiles/KsalProxy.dir/KsalProxyMain.cpp.o -o
             KsalProxy  -Wl,-rpath,/projects/NT_Morph/spack/opt/spack/linux-ubu
            ntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yi
            bvrcogaofp/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4d
            jq/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
            lake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/li
            b:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/lib:/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/lib:/projects/NT_M
            orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/paral
            lel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/lib:/projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sup
            erlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/lib:/projects/NT_M
            orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-
            1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib:/projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5
            .13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib:/projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
            tsxu254qk462jcwahsdi3wpz6lqujwib/lib:/projects/NT_Morph/spack/opt/s
            pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4o
            ufpb6wb7gjydf4x53idpxd3/lib:/projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa36
            5efslhyoqwg/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42
            nynpiq/lib:::::::::::::::::::::::::::::::::::::::::::::::::::::::::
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
            ::::::::::::::::::::::::::::::::::: /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl
            3x6uohoyhz4yibvrcogaofp/lib/libipopt.so ../../base/src/tools/libPla
            toParser.a ../../base/src/tools/libPlatoExceptions.a ../../base/src
            /tools/libPlatoConsole.a ../../base/src/analyze/libPlatoAnalyze.a .
            ./../base/src/data_layer/libPlatoDataLayer.a ../../base/src/Filters
            /libPlatoFilters.a ../../base/src/interface/libPlatoInterface.a ../
            ../base/src/models/libPlatoPenaltyModels.a ../../base/src/optimize/
            libPlatoOptimizer.a ../../base/src/proxy/libPlatoProxy.a ../../base
            /src/PlatoSubproblemLibrary/Agent/libPlatoPSLAgent.a ../../base/src
            /PlatoSubproblemLibraryInterface/libPlatoPlatoKernelLibraryInterfac
            e.a ../../base/src/PlatoSubproblemLibrary/SpatialSearching/libPlato
            PSLSpatialSearching.a ../../base/src/PlatoSubproblemLibrary/Abstrac
            tInterface/libPlatoPSLAbstractInterface.a ../../base/src/PlatoSubpr
            oblemLibrary/BoundedSupportFunction/libPlatoPSLBoundedSupportFuncti
            on.a ../../base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimizati
            on/libPlatoPSLDiscreteGlobalOptimization.a ../../base/src/PlatoSubp
            roblemLibrary/Example/libPlatoPSLExample.a ../../base/src/PlatoSubp
            roblemLibrary/Filter/libPlatoPSLFilter.a ../../base/src/PlatoSubpro
            blemLibrary/Geometry/libPlatoPSLGeometry.a ../../base/src/PlatoSubp
            roblemLibrary/Helper/libPlatoPSLHelper.a ../../base/src/PlatoSubpro
            blemLibrary/ParameterData/libPlatoPSLParameterData.a ../../base/src
            /operations/libPlatoOperations.a ../../base/src/operations/libPlato
            Operations.a ../../base/src/prune/main/libPrune.a ../../base/src/ge
            ometry/ESP/libPlatoGeometryESP.a ../../base/src/geometry/ESP/libPla
            toGeometryESP.a ../../base/src/support_structure/main/libSupportStr
            uctureLib.a ../../base/src/DecomposeMesh/libPlatoDecomposeMesh.a ..
            /../base/src/DecomposeMesh/libPlatoDecomposeMesh.a /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3
            .14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp/lib/libipopt.so ../../base/s
            rc/tools/libPlatoParser.a ../../base/src/tools/libPlatoExceptions.a
             ../../base/src/tools/libPlatoConsole.a ../../base/src/analyze/libP
            latoAnalyze.a ../../base/src/data_layer/libPlatoDataLayer.a ../../b
            ase/src/Filters/libPlatoFilters.a ../../base/src/interface/libPlato
            Interface.a ../../base/src/models/libPlatoPenaltyModels.a ../../bas
            e/src/optimize/libPlatoOptimizer.a ../../base/src/proxy/libPlatoPro
            xy.a ../../base/src/PlatoSubproblemLibrary/Agent/libPlatoPSLAgent.a
             ../../base/src/PlatoSubproblemLibraryInterface/libPlatoPlatoKernel
            LibraryInterface.a ../../base/src/PlatoSubproblemLibrary/SpatialSea
            rching/libPlatoPSLSpatialSearching.a ../../base/src/PlatoSubproblem
            Library/AbstractInterface/libPlatoPSLAbstractInterface.a ../../base
            /src/PlatoSubproblemLibrary/BoundedSupportFunction/libPlatoPSLBound
            edSupportFunction.a ../../base/src/PlatoSubproblemLibrary/DiscreteG
            lobalOptimization/libPlatoPSLDiscreteGlobalOptimization.a ../../bas
            e/src/PlatoSubproblemLibrary/Example/libPlatoPSLExample.a ../../bas
            e/src/PlatoSubproblemLibrary/Filter/libPlatoPSLFilter.a ../../base/
            src/PlatoSubproblemLibrary/Geometry/libPlatoPSLGeometry.a ../../bas
            e/src/PlatoSubproblemLibrary/Helper/libPlatoPSLHelper.a ../../base/
            src/PlatoSubproblemLibrary/ParameterData/libPlatoPSLParameterData.a
             ../../base/src/operations/libPlatoOperations.a ../../base/src/oper
            ations/libPlatoOperations.a ../../base/src/prune/main/libPrune.a ..
            /../base/src/geometry/ESP/libPlatoGeometryESP.a ../../base/src/geom
            etry/ESP/libPlatoGeometryESP.a ../../base/src/support_structure/mai
            n/libSupportStructureLib.a ../../base/src/DecomposeMesh/libPlatoDec
            omposeMesh.a ../../base/src/DecomposeMesh/libPlatoDecomposeMesh.a .
            ./../base/src/Filters/libPlatoFilters.a ../../base/src/data_layer/l
            ibPlatoDataLayer.a ../../base/src/tools/libPlatoParser.a ../../base
            /src/tools/libPlatoExceptions.a ../../base/src/tools/libPlatoConsol
            e.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp/lib/libi
            popt.so ../../base/src/analyze/libPlatoAnalyze.a ../services/libPla
            toApp.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/
            libboost_serialization.so.1.84.0 /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphb
            i5e2qvthgthfxrtq2xbuysj/lib/librol.so.15.0 /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
            -dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libmuelu-adapters.so.15.0 /pr
            ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
            1.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libmuelu
            .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/
            lib/libpercept.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
            ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgt
            hfxrtq2xbuysj/lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dze
            sgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_balance_lib.so.15.0 /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_tool
            s_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
            cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xb
            uysj/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
            -dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_io_util.so.15.0 /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_io.s
            o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
            lake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/li
            b/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qv
            thgthfxrtq2xbuysj/lib/libstk_transfer.so.15.0 /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_search.so.15.0 /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_to
            pology.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2x
            buysj/lib/libstk_expreval.so.15.0 /projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaph
            bi5e2qvthgthfxrtq2xbuysj/lib/libstk_math.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
            15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_coupling.so.15.0
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libs
            tk_util_command_line.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2
            qvthgthfxrtq2xbuysj/lib/libstk_util_diag.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
            15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_util_registry.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib
            /libstk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
            buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvth
            gthfxrtq2xbuysj/lib/libstk_util_parallel.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
            15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_util_util.so.15.
            0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/lib
            intrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrt
            q2xbuysj/lib/libintrepid.so.15.0 /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphb
            i5e2qvthgthfxrtq2xbuysj/lib/libifpack2.so.15.0 /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
            .0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libanasazitpetra.so.15.0 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libMo
            deLaplace.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrt
            q2xbuysj/lib/libanasaziepetra.so.15.0 /projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzes
            gaphbi5e2qvthgthfxrtq2xbuysj/lib/libanasazi.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
            os-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libmapvarlib.so.15.0
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libs
            uplib_cpp.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrt
            q2xbuysj/lib/libsuplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphb
            i5e2qvthgthfxrtq2xbuysj/lib/libsuplib.so.15.0 /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libsupes.so.15.0 /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libaprepro_lib
            .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/
            lib/libchaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthf
            xrtq2xbuysj/lib/libio_info_lib.so.15.0 /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dze
            sgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIonit.so.15.0 /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
            s-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIotr.so.15.0 /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIohb.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib
            /libIogs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
            04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq
            2xbuysj/lib/libIotm.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2q
            vthgthfxrtq2xbuysj/lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dze
            sgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIovs.so.15.0 /projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
            -15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIonull.so.15.0 /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIocgns
            .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/
            lib/libIopg.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
            22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfx
            rtq2xbuysj/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphb
            i5e2qvthgthfxrtq2xbuysj/lib/libIoex.so.15.0 /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIoss.so.15.0 /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgn
            s-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/lib/libcgns.so /projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
            ilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libnemesis.so.15
            .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/li
            bexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgth
            fxrtq2xbuysj/lib/libexodus_for.so.15.0 /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dze
            sgaphbi5e2qvthgthfxrtq2xbuysj/lib/libexodus.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf
            -c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/lib/libnetcdf.so /project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/lib/libpne
            tcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/l
            ib/libamesos2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgth
            fxrtq2xbuysj/lib/libtacho.so.15.0 /projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaph
            bi5e2qvthgthfxrtq2xbuysj/lib/libbelosxpetra.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
            os-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libbelostpetra.so.15
            .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/li
            bbelosepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthf
            xrtq2xbuysj/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphb
            i5e2qvthgthfxrtq2xbuysj/lib/libml.so.15.0 /projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
            dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libifpack.so.15.0 /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
            linos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libzoltan2.so.15.
            0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/lib
            pamgen_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgth
            fxrtq2xbuysj/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/spa
            ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgap
            hbi5e2qvthgthfxrtq2xbuysj/lib/libamesos.so.15.0 /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-di
            st-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/lib/libsuperlu_dist.so /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libgale
            ri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrt
            q2xbuysj/lib/libgaleri-epetra.so.15.0 /projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzes
            gaphbi5e2qvthgthfxrtq2xbuysj/lib/libaztecoo.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
            os-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libxpetra-sup.so.15.
            0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/lib
            xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2x
            buysj/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/opt/spack/
            linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi
            5e2qvthgthfxrtq2xbuysj/lib/libtpetraext.so.15.0 /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
            5.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libtpetrainout.so.15.0 /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libtpe
            tra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuy
            sj/lib/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/opt/spack/
            linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi
            5e2qvthgthfxrtq2xbuysj/lib/libkokkostsqr.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
            15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libepetraext.so.15.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib/libhdf5.so 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/l
            ibklu.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknl
            zzx/lib/libbtf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z
            4vndafknlzzx/lib/libumfpack.so /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqd
            hxrm7hxpja43z4vndafknlzzx/lib/libcholmod.so /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5
            .13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libcolamd.so /projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/su
            ite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libamd.so /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/lib
            camd.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlz
            zx/lib/libccolamd.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja
            43z4vndafknlzzx/lib/libcxsparse.so /projects/NT_Morph/spack/opt/spa
            ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qyc
            mvqdhxrm7hxpja43z4vndafknlzzx/lib/libldl.so /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5
            .13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/librbio.so /projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suit
            e-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libspqr.so /pr
            ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
            1.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libs
            uitesparseconfig.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
            22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfx
            rtq2xbuysj/lib/libtriutils.so.15.0 /projects/NT_Morph/spack/opt/spa
            ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgap
            hbi5e2qvthgthfxrtq2xbuysj/lib/libshards.so.15.0 /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
            5.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libzoltan.so.15.0 /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/lib/libparmetis.
            so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/lib/libmet
            is.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
            adelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/lib/li
            bz.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib
            /libepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
            2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxr
            tq2xbuysj/lib/libminitensor.so.15.0 /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesga
            phbi5e2qvthgthfxrtq2xbuysj/lib/libsacado.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
            15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libkokkoskernels.so.15.
            0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/lib/libmeti
            s.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/
            libteuchoskokkoscomm.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2
            qvthgthfxrtq2xbuysj/lib/libteuchoskokkoscompat.so.15.0 /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
            linos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libteuchosremaind
            er.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
            cadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuys
            j/lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixe
            yrsymn4aufifyhx42nynpiq/lib/libopenblas.so /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26
            -pjvjobixeyrsymn4aufifyhx42nynpiq/lib/libopenblas.so /projects/NT_M
            orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
            nos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libteuchoscomm.so.1
            5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/l
            ibteuchosparameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5
            e2qvthgthfxrtq2xbuysj/lib/libteuchosparser.so.15.0 /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
            s-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libteuchoscore.so.15.
            0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboo
            st_filesystem-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
            22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhd
            uhl4djq/lib/libboost_filesystem.so /projects/NT_Morph/spack/opt/spa
            ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s
            7jgebkmcnrockhduhl4djq/lib/libboost_graph-mt.so /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84
            .0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_graph.so /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_log-mt.s
            o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboo
            st_log_setup-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
            2.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhdu
            hl4djq/lib/libboost_log_setup.so /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7j
            gebkmcnrockhduhl4djq/lib/libboost_log.so /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee
            4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_tr1.so /projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boos
            t-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_tr1f-mt
            .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libb
            oost_math_tr1f.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduh
            l4djq/lib/libboost_math_tr1-mt.so /projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7
            jgebkmcnrockhduhl4djq/lib/libboost_math_c99.so /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.
            0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_c99f-mt.so /pr
            ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
            1.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_ma
            th_tr1l.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
            cadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/l
            ib/libboost_math_c99l.so /projects/NT_Morph/spack/opt/spack/linux-u
            buntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnr
            ockhduhl4djq/lib/libboost_math_c99f.so /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4b
            ly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_c99-mt.so /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
            st-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_tr1l-m
            t.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/lib
            boost_math_c99l-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrock
            hduhl4djq/lib/libboost_program_options.so /projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqe
            e4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_program_options-mt.so /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_r
            egex.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/
            libboost_regex-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockh
            duhl4djq/lib/libboost_wserialization.so /projects/NT_Morph/spack/op
            t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4
            bly7s7jgebkmcnrockhduhl4djq/lib/libboost_serialization.so /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_serializ
            ation-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/
            lib/libboost_wserialization-mt.so /projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7
            jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_basic.so /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
            st-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_
            addr2line-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4
            djq/lib/libboost_stacktrace_basic-mt.so /projects/NT_Morph/spack/op
            t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4
            bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_noop.so /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stackt
            race_noop-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4
            djq/lib/libboost_stacktrace_backtrace-mt.so /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-g
            qee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_addr2line.s
            o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboo
            st_stacktrace_backtrace.so /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmc
            nrockhduhl4djq/lib/libboost_system-mt.so /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee
            4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_system.so /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
            1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_thread-mt.so /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_
            thread.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
            adelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/li
            b/libboost_timer.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
            22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhd
            uhl4djq/lib/libboost_timer-mt.so /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphb
            i5e2qvthgthfxrtq2xbuysj/lib/libkokkossimd.so.15.0 /projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
            -15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libkokkosalgorithms.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib
            /libkokkoscontainers.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2
            qvthgthfxrtq2xbuysj/lib/libkokkoscore.so.15.0 /usr/lib/x86_64-linux
            -gnu/libdl.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/
            lib/libhwloc.so
     838    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-j
            kidvtf'
     839    [ 94%] Built target TopoProxy
     840    [ 94%] Linking CXX executable RosenbrockProxy

     ...

     862    [ 95%] Linking CXX executable PlatoStatics
     863    cd /projects/NT_Morph/engine/spack-build-jkidvtf/apps/statics && /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq/bin/cmake -E c
            make_link_script CMakeFiles/PlatoStatics.dir/link.txt --verbose=1
     864    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/bin/mpic++ 
             -march=skylake-avx512 -mtune=skylake-avx512   -fPIC -fpermissive -
            lgfortran -O3 -DNDEBUG -DKOKKOS_DEPENDENCE -march=skylake-avx512 -m
            tune=skylake-avx512 CMakeFiles/PlatoStatics.dir/main.cpp.o -o Plato
            Statics  -Wl,-rpath,/projects/NT_Morph/spack/opt/spack/linux-ubuntu
            22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvr
            cogaofp/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/
            lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib:/
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/lib:/projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ne
            tcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/lib:/projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel
            -netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/lib:/projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superl
            u-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/lib:/projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.1
            2.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib:/projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13
            .0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib:/projects/NT_Morph/spack/op
            t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsx
            u254qk462jcwahsdi3wpz6lqujwib/lib:/projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufp
            b6wb7gjydf4x53idpxd3/lib:/projects/NT_Morph/spack/opt/spack/linux-u
            buntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365ef
            slhyoqwg/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nyn
            piq/lib::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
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
            :::::::::::::::::::::::::::::::: /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6
            uohoyhz4yibvrcogaofp/lib/libipopt.so ../../base/src/tools/libPlatoP
            arser.a ../../base/src/tools/libPlatoExceptions.a ../../base/src/to
            ols/libPlatoConsole.a ../../base/src/analyze/libPlatoAnalyze.a ../.
            ./base/src/data_layer/libPlatoDataLayer.a ../../base/src/Filters/li
            bPlatoFilters.a ../../base/src/interface/libPlatoInterface.a ../../
            base/src/models/libPlatoPenaltyModels.a ../../base/src/optimize/lib
            PlatoOptimizer.a ../../base/src/proxy/libPlatoProxy.a ../../base/sr
            c/PlatoSubproblemLibrary/Agent/libPlatoPSLAgent.a ../../base/src/Pl
            atoSubproblemLibraryInterface/libPlatoPlatoKernelLibraryInterface.a
             ../../base/src/PlatoSubproblemLibrary/SpatialSearching/libPlatoPSL
            SpatialSearching.a ../../base/src/PlatoSubproblemLibrary/AbstractIn
            terface/libPlatoPSLAbstractInterface.a ../../base/src/PlatoSubprobl
            emLibrary/BoundedSupportFunction/libPlatoPSLBoundedSupportFunction.
            a ../../base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization/
            libPlatoPSLDiscreteGlobalOptimization.a ../../base/src/PlatoSubprob
            lemLibrary/Example/libPlatoPSLExample.a ../../base/src/PlatoSubprob
            lemLibrary/Filter/libPlatoPSLFilter.a ../../base/src/PlatoSubproble
            mLibrary/Geometry/libPlatoPSLGeometry.a ../../base/src/PlatoSubprob
            lemLibrary/Helper/libPlatoPSLHelper.a ../../base/src/PlatoSubproble
            mLibrary/ParameterData/libPlatoPSLParameterData.a ../../base/src/op
            erations/libPlatoOperations.a ../../base/src/operations/libPlatoOpe
            rations.a ../../base/src/prune/main/libPrune.a ../../base/src/geome
            try/ESP/libPlatoGeometryESP.a ../../base/src/geometry/ESP/libPlatoG
            eometryESP.a ../../base/src/support_structure/main/libSupportStruct
            ureLib.a ../../base/src/DecomposeMesh/libPlatoDecomposeMesh.a ../..
            /base/src/DecomposeMesh/libPlatoDecomposeMesh.a /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14
            .5-hfknl4qtl3x6uohoyhz4yibvrcogaofp/lib/libipopt.so ../../base/src/
            tools/libPlatoParser.a ../../base/src/tools/libPlatoExceptions.a ..
            /../base/src/tools/libPlatoConsole.a ../../base/src/analyze/libPlat
            oAnalyze.a ../../base/src/data_layer/libPlatoDataLayer.a ../../base
            /src/Filters/libPlatoFilters.a ../../base/src/interface/libPlatoInt
            erface.a ../../base/src/models/libPlatoPenaltyModels.a ../../base/s
            rc/optimize/libPlatoOptimizer.a ../../base/src/proxy/libPlatoProxy.
            a ../../base/src/PlatoSubproblemLibrary/Agent/libPlatoPSLAgent.a ..
            /../base/src/PlatoSubproblemLibraryInterface/libPlatoPlatoKernelLib
            raryInterface.a ../../base/src/PlatoSubproblemLibrary/SpatialSearch
            ing/libPlatoPSLSpatialSearching.a ../../base/src/PlatoSubproblemLib
            rary/AbstractInterface/libPlatoPSLAbstractInterface.a ../../base/sr
            c/PlatoSubproblemLibrary/BoundedSupportFunction/libPlatoPSLBoundedS
            upportFunction.a ../../base/src/PlatoSubproblemLibrary/DiscreteGlob
            alOptimization/libPlatoPSLDiscreteGlobalOptimization.a ../../base/s
            rc/PlatoSubproblemLibrary/Example/libPlatoPSLExample.a ../../base/s
            rc/PlatoSubproblemLibrary/Filter/libPlatoPSLFilter.a ../../base/src
            /PlatoSubproblemLibrary/Geometry/libPlatoPSLGeometry.a ../../base/s
            rc/PlatoSubproblemLibrary/Helper/libPlatoPSLHelper.a ../../base/src
            /PlatoSubproblemLibrary/ParameterData/libPlatoPSLParameterData.a ..
            /../base/src/operations/libPlatoOperations.a ../../base/src/operati
            ons/libPlatoOperations.a ../../base/src/prune/main/libPrune.a ../..
            /base/src/geometry/ESP/libPlatoGeometryESP.a ../../base/src/geometr
            y/ESP/libPlatoGeometryESP.a ../../base/src/support_structure/main/l
            ibSupportStructureLib.a ../../base/src/DecomposeMesh/libPlatoDecomp
            oseMesh.a ../../base/src/DecomposeMesh/libPlatoDecomposeMesh.a ../.
            ./base/src/Filters/libPlatoFilters.a ../../base/src/data_layer/libP
            latoDataLayer.a ../../base/src/tools/libPlatoParser.a ../../base/sr
            c/tools/libPlatoExceptions.a ../../base/src/tools/libPlatoConsole.a
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp/lib/libipop
            t.so ../../base/src/analyze/libPlatoAnalyze.a ../services/libPlatoA
            pp.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/lib
            boost_serialization.so.1.84.0 /projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e
            2qvthgthfxrtq2xbuysj/lib/librol.so.15.0 /projects/NT_Morph/spack/op
            t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dz
            esgaphbi5e2qvthgthfxrtq2xbuysj/lib/libmuelu-adapters.so.15.0 /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libmuelu.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib
            /libpercept.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
            22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfx
            rtq2xbuysj/lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesga
            phbi5e2qvthgthfxrtq2xbuysj/lib/libstk_balance_lib.so.15.0 /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_tools_l
            ib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
            cadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuys
            j/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spack/op
            t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dz
            esgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_io_util.so.15.0 /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_io.so.1
            5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/l
            ibstk_mesh_base.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
            untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthg
            thfxrtq2xbuysj/lib/libstk_transfer.so.15.0 /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
            -dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_search.so.15.0 /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_topol
            ogy.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuy
            sj/lib/libstk_expreval.so.15.0 /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5
            e2qvthgthfxrtq2xbuysj/lib/libstk_math.so.15.0 /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_coupling.so.15.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_
            util_command_line.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
            ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvt
            hgthfxrtq2xbuysj/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_util_registry.so.15
            .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/li
            bstk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgth
            fxrtq2xbuysj/lib/libstk_util_parallel.so.15.0 /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libstk_util_util.so.15.0 /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libint
            repid2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2x
            buysj/lib/libintrepid.so.15.0 /projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e
            2qvthgthfxrtq2xbuysj/lib/libifpack2.so.15.0 /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libanasazitpetra.so.15.0 /pr
            ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
            1.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libModeL
            aplace.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2x
            buysj/lib/libanasaziepetra.so.15.0 /projects/NT_Morph/spack/opt/spa
            ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgap
            hbi5e2qvthgthfxrtq2xbuysj/lib/libanasazi.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
            15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libmapvarlib.so.15.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libsupl
            ib_cpp.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2x
            buysj/lib/libsuplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e
            2qvthgthfxrtq2xbuysj/lib/libsuplib.so.15.0 /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
            -dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libsupes.so.15.0 /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
            linos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libaprepro_lib.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib
            /libchaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrt
            q2xbuysj/lib/libio_info_lib.so.15.0 /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesga
            phbi5e2qvthgthfxrtq2xbuysj/lib/libIonit.so.15.0 /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
            5.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIotr.so.15.0 /project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIohb.so.15
            .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/li
            bIogs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
            cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xb
            uysj/lib/libIotm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
            buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvth
            gthfxrtq2xbuysj/lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesga
            phbi5e2qvthgthfxrtq2xbuysj/lib/libIovs.so.15.0 /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
            .0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIonull.so.15.0 /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIocgns.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib
            /libIopg.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
            04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq
            2xbuysj/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e
            2qvthgthfxrtq2xbuysj/lib/libIoex.so.15.0 /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-d
            zesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libIoss.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4
            .4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/lib/libcgns.so /projects/NT_M
            orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
            nos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libnemesis.so.15.0 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libex
            oIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
            2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxr
            tq2xbuysj/lib/libexodus_for.so.15.0 /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesga
            phbi5e2qvthgthfxrtq2xbuysj/lib/libexodus.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-
            4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/lib/libnetcdf.so /projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pa
            rallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/lib/libpnetcd
            f.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/
            libamesos2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
            2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxr
            tq2xbuysj/lib/libtacho.so.15.0 /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5
            e2qvthgthfxrtq2xbuysj/lib/libbelosxpetra.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
            15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libbelostpetra.so.15.0 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libbe
            losepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrt
            q2xbuysj/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e
            2qvthgthfxrtq2xbuysj/lib/libml.so.15.0 /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dze
            sgaphbi5e2qvthgthfxrtq2xbuysj/lib/libifpack.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
            os-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libzoltan2.so.15.0 /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libpam
            gen_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
            2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxr
            tq2xbuysj/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/spack/
            linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi
            5e2qvthgthfxrtq2xbuysj/lib/libamesos.so.15.0 /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-
            8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/lib/libsuperlu_dist.so /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libgaleri-
            xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2x
            buysj/lib/libgaleri-epetra.so.15.0 /projects/NT_Morph/spack/opt/spa
            ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgap
            hbi5e2qvthgthfxrtq2xbuysj/lib/libaztecoo.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
            15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libxpetra-sup.so.15.0 /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libxpe
            tra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuy
            sj/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2
            qvthgthfxrtq2xbuysj/lib/libtpetraext.so.15.0 /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
            .0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libtpetrainout.so.15.0 /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libtpetra
            .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/
            lib/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2
            qvthgthfxrtq2xbuysj/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libepetraext.so.15.0 /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib/libhdf5.so /pr
            ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
            1.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libk
            lu.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx
            /lib/libbtf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vn
            dafknlzzx/lib/libumfpack.so /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxr
            m7hxpja43z4vndafknlzzx/lib/libcholmod.so /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13
            .0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libcolamd.so /projects/NT_M
            orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite
            -sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libamd.so /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libcam
            d.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/
            lib/libccolamd.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z
            4vndafknlzzx/lib/libcxsparse.so /projects/NT_Morph/spack/opt/spack/
            linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-qycmvq
            dhxrm7hxpja43z4vndafknlzzx/lib/libldl.so /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13
            .0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/librbio.so /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-s
            parse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libspqr.so /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/suite-sparse-5.13.0-qycmvqdhxrm7hxpja43z4vndafknlzzx/lib/libsuit
            esparseconfig.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
            04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq
            2xbuysj/lib/libtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/
            linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi
            5e2qvthgthfxrtq2xbuysj/lib/libshards.so.15.0 /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
            .0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libzoltan.so.15.0 /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/lib/libparmetis.so 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/lib/libmetis.
            so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
            lake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/lib/libz.
            so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/li
            bepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2
            xbuysj/lib/libminitensor.so.15.0 /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphb
            i5e2qvthgthfxrtq2xbuysj/lib/libsacado.so.15.0 /projects/NT_Morph/sp
            ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
            0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libkokkoskernels.so.15.0 /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/lib/libmetis.s
            o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/lib
            teuchoskokkoscomm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
            ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvt
            hgthfxrtq2xbuysj/lib/libteuchoskokkoscompat.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
            os-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libteuchosremainder.
            so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/l
            ib/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrs
            ymn4aufifyhx42nynpiq/lib/libopenblas.so /projects/NT_Morph/spack/op
            t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pj
            vjobixeyrsymn4aufifyhx42nynpiq/lib/libopenblas.so /projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
            -15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libteuchoscomm.so.15.0
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libt
            euchosparameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2q
            vthgthfxrtq2xbuysj/lib/libteuchosparser.so.15.0 /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
            5.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libteuchoscore.so.15.0 /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_
            filesystem-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
            04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl
            4djq/lib/libboost_filesystem.so /projects/NT_Morph/spack/opt/spack/
            linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jg
            ebkmcnrockhduhl4djq/lib/libboost_graph-mt.so /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-
            gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_graph.so /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
            st-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_log-mt.so /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_
            log_setup-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4
            djq/lib/libboost_log_setup.so /projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgeb
            kmcnrockhduhl4djq/lib/libboost_log.so /projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bl
            y7s7jgebkmcnrockhduhl4djq/lib/libboost_math_tr1.so /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
            .84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_tr1f-mt.so
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboos
            t_math_tr1f.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4d
            jq/lib/libboost_math_tr1-mt.so /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jge
            bkmcnrockhduhl4djq/lib/libboost_math_c99.so /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-g
            qee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_c99f-mt.so /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_
            tr1l.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/
            libboost_math_c99l.so /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrock
            hduhl4djq/lib/libboost_math_c99f.so /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7
            s7jgebkmcnrockhduhl4djq/lib/libboost_math_c99-mt.so /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
            1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_tr1l-mt.s
            o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboo
            st_math_c99l-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
            2.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhdu
            hl4djq/lib/libboost_program_options.so /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4b
            ly7s7jgebkmcnrockhduhl4djq/lib/libboost_program_options-mt.so /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_rege
            x.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/lib
            boost_regex-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduh
            l4djq/lib/libboost_wserialization.so /projects/NT_Morph/spack/opt/s
            pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly
            7s7jgebkmcnrockhduhl4djq/lib/libboost_serialization.so /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
            st-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_serializati
            on-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib
            /libboost_wserialization-mt.so /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jge
            bkmcnrockhduhl4djq/lib/libboost_stacktrace_basic.so /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
            1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_add
            r2line-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
            /lib/libboost_stacktrace_basic-mt.so /projects/NT_Morph/spack/opt/s
            pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly
            7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_noop.so /projects/
            NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/b
            oost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrac
            e_noop-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
            /lib/libboost_stacktrace_backtrace-mt.so /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee
            4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_addr2line.so /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_
            stacktrace_backtrace.so /projects/NT_Morph/spack/opt/spack/linux-ub
            untu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnro
            ckhduhl4djq/lib/libboost_system-mt.so /projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bl
            y7s7jgebkmcnrockhduhl4djq/lib/libboost_system.so /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
            4.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_thread-mt.so /pro
            jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
            .4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_thr
            ead.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
            lake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/l
            ibboost_timer.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
            04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl
            4djq/lib/libboost_timer-mt.so /projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e
            2qvthgthfxrtq2xbuysj/lib/libkokkossimd.so.15.0 /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
            .0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/libkokkosalgorithms.so.15
            .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvthgthfxrtq2xbuysj/lib/li
            bkokkoscontainers.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
            ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dzesgaphbi5e2qvt
            hgthfxrtq2xbuysj/lib/libkokkoscore.so.15.0 /usr/lib/x86_64-linux-gn
            u/libdl.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
            adelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/lib
            /libhwloc.so
     865    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-j
            kidvtf'
     866    [ 95%] Built target PlatoStatics
     867    make[1]: Leaving directory '/projects/NT_Morph/engine/spack-build-j
            kidvtf'
  >> 868    make: *** [Makefile:149: all] Error 2

See build log for details:
  /projects/NT_Morph/engine/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-mfqeglkk23z5chgdeyrsvkpajtfqerip since platoengine-develop-jkidvtfxkzao454kwq25cp2btehhxdyg failed
==> Warning: Skipping build of platoanalyze-develop-whuh4gezxlotzdnivapxbz7o2ypt7dz6 since platoengine-develop-jkidvtfxkzao454kwq25cp2btehhxdyg failed
==> Error: morphormtests-main-mfqeglkk23z5chgdeyrsvkpajtfqerip: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Moris test location is /projects/NT_Morph/moris/spack-build-tlys2nk

Internal ctest changing into directory: /projects/NT_Morph/moris/spack-build-tlys2nk
Test project /projects/NT_Morph/moris/spack-build-tlys2nk
        Start   1: ASR-test-1-procs
  1/128 Test   #1: ASR-test-1-procs .................................................   Passed    0.18 sec
        Start   2: ASR-test-2-procs
  2/128 Test   #2: ASR-test-2-procs .................................................   Passed    0.19 sec
        Start   3: ASR-test-4-procs
  3/128 Test   #3: ASR-test-4-procs .................................................   Passed    0.19 sec
        Start   4: CHR-test-1-procs
  4/128 Test   #4: CHR-test-1-procs .................................................   Passed    1.36 sec
        Start   5: CHR-test-2-procs
  5/128 Test   #5: CHR-test-2-procs .................................................   Passed    1.37 sec
        Start   6: CHR-test-4-procs
  6/128 Test   #6: CHR-test-4-procs .................................................   Passed    1.38 sec
        Start   7: CNT-test-1-procs
  7/128 Test   #7: CNT-test-1-procs .................................................   Passed    0.18 sec
        Start   8: CNT-test-2-procs
  8/128 Test   #8: CNT-test-2-procs .................................................   Passed    0.18 sec
        Start   9: CNT-test-4-procs
  9/128 Test   #9: CNT-test-4-procs .................................................   Passed    0.19 sec
        Start  10: EXC-test-1-procs
 10/128 Test  #10: EXC-test-1-procs .................................................   Passed    0.18 sec
        Start  11: EXC-test-2-procs
 11/128 Test  #11: EXC-test-2-procs .................................................   Passed    0.19 sec
        Start  12: EXC-test-4-procs
 12/128 Test  #12: EXC-test-4-procs .................................................   Passed    0.19 sec
        Start  13: IOS-test-1-procs
 13/128 Test  #13: IOS-test-1-procs .................................................   Passed    0.17 sec
        Start  14: IOS-test-2-procs
 14/128 Test  #14: IOS-test-2-procs .................................................   Passed    0.18 sec
        Start  15: IOS-test-4-procs
 15/128 Test  #15: IOS-test-4-procs .................................................   Passed    0.18 sec
        Start  16: ALG-test-1-procs
 16/128 Test  #16: ALG-test-1-procs .................................................   Passed    0.18 sec
        Start  17: ALG-test-2-procs
 17/128 Test  #17: ALG-test-2-procs .................................................   Passed    0.18 sec
        Start  18: ALG-test-4-procs
 18/128 Test  #18: ALG-test-4-procs .................................................   Passed    0.19 sec
        Start  19: LINALG-test-1-procs
 19/128 Test  #19: LINALG-test-1-procs ..............................................   Passed   54.87 sec
        Start  20: LINALG-test-2-procs
 20/128 Test  #20: LINALG-test-2-procs ..............................................   Passed   47.94 sec
        Start  21: LINALG-test-4-procs
 21/128 Test  #21: LINALG-test-4-procs ..............................................   Passed   48.05 sec
        Start  22: COM-test-1-procs
 22/128 Test  #22: COM-test-1-procs .................................................   Passed    0.16 sec
        Start  23: COM-test-2-procs
 23/128 Test  #23: COM-test-2-procs .................................................   Passed    0.19 sec
        Start  24: COM-test-4-procs
 24/128 Test  #24: COM-test-4-procs .................................................   Passed    0.19 sec
        Start  25: DLA-test-1-procs
 25/128 Test  #25: DLA-test-1-procs .................................................   Passed    0.21 sec
        Start  26: DLA-test-2-procs
 26/128 Test  #26: DLA-test-2-procs .................................................   Passed    0.20 sec
        Start  27: DLA-test-4-procs
 27/128 Test  #27: DLA-test-4-procs .................................................   Passed    0.22 sec
        Start  28: MTK-test-1-procs
 28/128 Test  #28: MTK-test-1-procs .................................................   Passed    0.49 sec
        Start  29: MTK-test-2-procs
 29/128 Test  #29: MTK-test-2-procs .................................................   Passed    0.22 sec
        Start  30: MTK-test-4-procs
 30/128 Test  #30: MTK-test-4-procs .................................................   Passed    0.27 sec
        Start  31: HMR-test-1-procs
 31/128 Test  #31: HMR-test-1-procs .................................................   Passed   13.47 sec
        Start  32: HMR-test-2-procs
 32/128 Test  #32: HMR-test-2-procs .................................................   Passed   42.14 sec
        Start  33: HMR-test-4-procs
 33/128 Test  #33: HMR-test-4-procs .................................................   Passed   47.79 sec
        Start  34: HMR-test-12-procs
 34/128 Test  #34: HMR-test-12-procs ................................................   Passed    0.33 sec
        Start  35: GEN-test-1-procs
 35/128 Test  #35: GEN-test-1-procs .................................................   Passed    3.67 sec
        Start  36: GEN-test-2-procs
 36/128 Test  #36: GEN-test-2-procs .................................................   Passed    3.03 sec
        Start  37: GEN-test-4-procs
 37/128 Test  #37: GEN-test-4-procs .................................................   Passed    2.64 sec
        Start  38: MSI-test-1-procs
 38/128 Test  #38: MSI-test-1-procs .................................................   Passed    0.30 sec
        Start  39: MSI-test-2-procs
 39/128 Test  #39: MSI-test-2-procs .................................................   Passed    0.21 sec
        Start  40: MSI-test-4-procs
 40/128 Test  #40: MSI-test-4-procs .................................................   Passed    0.23 sec
        Start  41: NLA-test-1-procs
 41/128 Test  #41: NLA-test-1-procs .................................................   Passed    0.21 sec
        Start  42: NLA-test-2-procs
 42/128 Test  #42: NLA-test-2-procs .................................................   Passed    0.20 sec
        Start  43: NLA-test-4-procs
 43/128 Test  #43: NLA-test-4-procs .................................................   Passed   22.75 sec
        Start  44: WRK-test-1-procs
 44/128 Test  #44: WRK-test-1-procs .................................................***Failed    2.28 sec
        Start  45: WRK-test-2-procs
 45/128 Test  #45: WRK-test-2-procs .................................................   Passed    0.22 sec
        Start  46: WRK-test-4-procs
 46/128 Test  #46: WRK-test-4-procs .................................................   Passed    0.22 sec
        Start  47: XTK-test-1-procs
 47/128 Test  #47: XTK-test-1-procs .................................................   Passed    0.70 sec
        Start  48: XTK-test-2-procs
 48/128 Test  #48: XTK-test-2-procs .................................................   Passed    0.44 sec
        Start  49: XTK-test-4-procs
 49/128 Test  #49: XTK-test-4-procs .................................................   Passed    0.36 sec
        Start  50: TOL-test-1-procs
 50/128 Test  #50: TOL-test-1-procs .................................................   Passed    0.18 sec
        Start  51: TOL-test-2-procs
 51/128 Test  #51: TOL-test-2-procs .................................................   Passed    0.18 sec
        Start  52: TOL-test-4-procs
 52/128 Test  #52: TOL-test-4-procs .................................................   Passed    0.19 sec
        Start  53: MDL-test-1-procs
 53/128 Test  #53: MDL-test-1-procs .................................................   Passed   86.33 sec
        Start  54: MDL-test-2-procs
 54/128 Test  #54: MDL-test-2-procs .................................................   Passed    1.23 sec
        Start  55: MDL-test-4-procs
 55/128 Test  #55: MDL-test-4-procs .................................................   Passed    0.22 sec
        Start  56: INT-test-1-procs
 56/128 Test  #56: INT-test-1-procs .................................................   Passed  274.09 sec
        Start  57: INT-test-2-procs
 57/128 Test  #57: INT-test-2-procs .................................................   Passed  279.03 sec
        Start  58: INT-test-4-procs
 58/128 Test  #58: INT-test-4-procs .................................................   Passed  292.98 sec
        Start  59: TSA-test-1-procs
 59/128 Test  #59: TSA-test-1-procs .................................................   Passed    0.61 sec
        Start  60: TSA-test-2-procs
 60/128 Test  #60: TSA-test-2-procs .................................................   Passed    0.19 sec
        Start  61: TSA-test-4-procs
 61/128 Test  #61: TSA-test-4-procs .................................................   Passed    0.22 sec
        Start  62: SDF-test-1-procs
 62/128 Test  #62: SDF-test-1-procs .................................................   Passed    0.22 sec
        Start  63: SDF-test-2-procs
 63/128 Test  #63: SDF-test-2-procs .................................................   Passed    0.20 sec
        Start  64: SDF-test-4-procs
 64/128 Test  #64: SDF-test-4-procs .................................................   Passed    0.19 sec
        Start  65: VIS-test-1-procs
 65/128 Test  #65: VIS-test-1-procs .................................................***Failed    2.35 sec
        Start  66: VIS-test-2-procs
 66/128 Test  #66: VIS-test-2-procs .................................................   Passed    0.21 sec
        Start  67: VIS-test-4-procs
 67/128 Test  #67: VIS-test-4-procs .................................................   Passed    0.22 sec
        Start  68: OPT-test-1-procs
 68/128 Test  #68: OPT-test-1-procs .................................................***Failed    2.17 sec
        Start  69: OPT-test-2-procs
 69/128 Test  #69: OPT-test-2-procs .................................................***Failed    1.19 sec
        Start  70: OPT-test-4-procs
 70/128 Test  #70: OPT-test-4-procs .................................................***Failed    1.19 sec
        Start  71: Channel_with_Four_Cylinders_Static-1-procs
 71/128 Test  #71: Channel_with_Four_Cylinders_Static-1-procs .......................   Passed  145.68 sec
        Start  72: Channel_with_Four_Cylinders_Static-4-procs
 72/128 Test  #72: Channel_with_Four_Cylinders_Static-4-procs .......................   Passed   63.06 sec
        Start  73: Channel_with_Four_Cylinders_Static_Temp_Only-1-procs
 73/128 Test  #73: Channel_with_Four_Cylinders_Static_Temp_Only-1-procs .............   Passed   15.83 sec
        Start  74: Channel_with_Four_Cylinders_Static_Temp_Only-2-procs
 74/128 Test  #74: Channel_with_Four_Cylinders_Static_Temp_Only-2-procs .............   Passed    9.10 sec
        Start  75: Heated_Sphere-1-procs
 75/128 Test  #75: Heated_Sphere-1-procs ............................................   Passed   12.42 sec
        Start  76: Heated_Sphere-4-procs
 76/128 Test  #76: Heated_Sphere-4-procs ............................................   Passed    4.03 sec
        Start  77: Two_Material_Bar-1-procs
 77/128 Test  #77: Two_Material_Bar-1-procs .........................................   Passed    1.43 sec
        Start  78: Single_Phase_Hollow_Cylinder_Static-1-procs
 78/128 Test  #78: Single_Phase_Hollow_Cylinder_Static-1-procs ......................   Passed    0.49 sec
        Start  79: Fick_Problem
 79/128 Test  #79: Fick_Problem .....................................................   Passed   13.71 sec
        Start  80: Comsol_conform
 80/128 Test  #80: Comsol_conform ...................................................   Passed    5.14 sec
        Start  81: Comsol_cut
 81/128 Test  #81: Comsol_cut .......................................................   Passed   25.91 sec
        Start  82: Grain_Structure-1-procs
 82/128 Test  #82: Grain_Structure-1-procs ..........................................   Passed    0.77 sec
        Start  83: Voxel_Grain_Structure-1-procs
 83/128 Test  #83: Voxel_Grain_Structure-1-procs ....................................   Passed  189.99 sec
        Start  84: Field_Example-1-procs
 84/128 Test  #84: Field_Example-1-procs ............................................   Passed    3.56 sec
        Start  85: HeatConduction-1-procs
 85/128 Test  #85: HeatConduction-1-procs ...........................................   Passed    1.34 sec
        Start  86: STK_XTK_HeatConduction-1-procs
 86/128 Test  #86: STK_XTK_HeatConduction-1-procs ...................................   Passed    0.60 sec
        Start  87: Laplace-1-procs
 87/128 Test  #87: Laplace-1-procs ..................................................   Passed    0.33 sec
        Start  88: Laplace-4-procs
 88/128 Test  #88: Laplace-4-procs ..................................................   Passed    0.35 sec
        Start  89: Thick_Pressure_Vessel-1-procs
 89/128 Test  #89: Thick_Pressure_Vessel-1-procs ....................................   Passed   86.84 sec
        Start  90: Thick_Pressure_Vessel-4-procs
 90/128 Test  #90: Thick_Pressure_Vessel-4-procs ....................................   Passed  153.55 sec
        Start  91: Two_Bar_Truss-1-procs
 91/128 Test  #91: Two_Bar_Truss-1-procs ............................................   Passed   10.28 sec
        Start  92: Bar_Lin_Disp_Quad_Diff-1-procs
 92/128 Test  #92: Bar_Lin_Disp_Quad_Diff-1-procs ...................................   Passed    3.15 sec
        Start  93: Beam_Temperature_Field-1-procs
 93/128 Test  #93: Beam_Temperature_Field-1-procs ...................................   Passed    1.20 sec
        Start  94: Axisymmetric_Problem-1-procs
 94/128 Test  #94: Axisymmetric_Problem-1-procs .....................................   Passed    0.26 sec
        Start  95: Zienkiewicz_Zhu_Elemental_Field-1-procs
 95/128 Test  #95: Zienkiewicz_Zhu_Elemental_Field-1-procs ..........................   Passed    0.35 sec
        Start  96: single_element
 96/128 Test  #96: single_element ...................................................   Passed    0.27 sec
        Start  97: AxisymmetricProblem-1-procs
 97/128 Test  #97: AxisymmetricProblem-1-procs ......................................   Passed    6.55 sec
        Start  98: Cantilever_Eigen-1-procs
 98/128 Test  #98: Cantilever_Eigen-1-procs .........................................   Passed   51.32 sec
        Start  99: Heated_Channel_2D-1-procs
 99/128 Test  #99: Heated_Channel_2D-1-procs ........................................   Passed   41.20 sec
        Start 100: Channel_2D_Static-1-procs
100/128 Test #100: Channel_2D_Static-1-procs ........................................   Passed   17.37 sec
        Start 101: Channel_2D_Static-2-procs
101/128 Test #101: Channel_2D_Static-2-procs ........................................   Passed    9.79 sec
        Start 102: Couette_Flow_Static-1-procs
102/128 Test #102: Couette_Flow_Static-1-procs ......................................   Passed    6.78 sec
        Start 103: Couette_Flow_Static-2-procs
103/128 Test #103: Couette_Flow_Static-2-procs ......................................   Passed    3.71 sec
        Start 104: Oscillator-1-procs
104/128 Test #104: Oscillator-1-procs ...............................................   Passed  123.44 sec
        Start 105: Shape_Sensitivity_Sweep-1-procs
105/128 Test #105: Shape_Sensitivity_Sweep-1-procs ..................................   Passed    0.49 sec
        Start 106: Shape_Sensitivity_Bspline-1-procs
106/128 Test #106: Shape_Sensitivity_Bspline-1-procs ................................   Passed   39.70 sec
        Start 107: Shape_Sensitivity_Circle_Sweep_Transient-1-procs
107/128 Test #107: Shape_Sensitivity_Circle_Sweep_Transient-1-procs .................   Passed    4.43 sec
        Start 108: Shape_Sensitivity_Circle_Sweep_Thermoelastic_Transient-1-procs
108/128 Test #108: Shape_Sensitivity_Circle_Sweep_Thermoelastic_Transient-1-procs ...   Passed    9.96 sec
        Start 109: Shape_Sensitivity_Circle_Sweep_Thermoelastic-1-procs
109/128 Test #109: Shape_Sensitivity_Circle_Sweep_Thermoelastic-1-procs .............   Passed    2.30 sec
        Start 110: Shape_Sensitivity_Circle_Sweep_Thermoelastic-2-procs
110/128 Test #110: Shape_Sensitivity_Circle_Sweep_Thermoelastic-2-procs .............   Passed    0.21 sec
        Start 111: Shape_Sensitivity_Two_Material_Sweep_Thermoelastic-1-procs
111/128 Test #111: Shape_Sensitivity_Two_Material_Sweep_Thermoelastic-1-procs .......   Passed    6.43 sec
        Start 112: SA_Cut_Bar_Static-1-procs
112/128 Test #112: SA_Cut_Bar_Static-1-procs ........................................   Passed    0.39 sec
        Start 113: SA_Cut_PCBar_Transient-1-procs
113/128 Test #113: SA_Cut_PCBar_Transient-1-procs ...................................   Passed    8.25 sec
        Start 114: HeatMethod-1-procs
114/128 Test #114: HeatMethod-1-procs ...............................................   Passed  155.17 sec
        Start 115: SA_Cluster_Measure-1-procs
115/128 Test #115: SA_Cluster_Measure-1-procs .......................................   Passed    1.67 sec
        Start 116: Channel2D-1-procs
116/128 Test #116: Channel2D-1-procs ................................................   Passed   23.08 sec
        Start 117: Channel2D-3-procs
117/128 Test #117: Channel2D-3-procs ................................................   Passed   11.03 sec
        Start 118: ChannelTurbulent2D-1-procs
118/128 Test #118: ChannelTurbulent2D-1-procs .......................................   Passed  279.58 sec
        Start 119: ChannelTurbulent2D-3-procs
119/128 Test #119: ChannelTurbulent2D-3-procs .......................................   Passed  120.32 sec
        Start 120: Contact_Sensitivity_Test-1-procs
120/128 Test #120: Contact_Sensitivity_Test-1-procs .................................   Passed  202.71 sec
        Start 121: Bedding_Sensitivity_Test-1-procs
121/128 Test #121: Bedding_Sensitivity_Test-1-procs .................................   Passed   33.90 sec
        Start 122: Bedding_Sensitivity_Test-4-procs
122/128 Test #122: Bedding_Sensitivity_Test-4-procs .................................   Passed   11.33 sec
        Start 123: One_Element_Mat_Geo_Pdv_sweep-1-procs
123/128 Test #123: One_Element_Mat_Geo_Pdv_sweep-1-procs ............................   Passed    0.34 sec
        Start 124: uBend_2D_Optimization-1-procs
124/128 Test #124: uBend_2D_Optimization-1-procs ....................................   Passed  369.49 sec
        Start 125: uBend_2D_Optimization-4-procs
125/128 Test #125: uBend_2D_Optimization-4-procs ....................................   Passed  123.32 sec
        Start 126: Image_Bear-1-procs
126/128 Test #126: Image_Bear-1-procs ...............................................   Passed    5.58 sec
        Start 127: OBJ_Sphere-1-procs
127/128 Test #127: OBJ_Sphere-1-procs ...............................................   Passed    6.89 sec
        Start 128: Pre_Defined_Diamond-1-procs
128/128 Test #128: Pre_Defined_Diamond-1-procs ......................................   Passed    1.06 sec

96% tests passed, 5 tests failed out of 128

Total Test time (real) = 3672.14 sec

The following tests FAILED:
	 44 - WRK-test-1-procs (Failed)
	 65 - VIS-test-1-procs (Failed)
	 68 - OPT-test-1-procs (Failed)
	 69 - OPT-test-2-procs (Failed)
	 70 - OPT-test-4-procs (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/moris/spack-build-tlys2nk/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Engine test location is /projects/NT_Morph/engine/spack-build-jkidvtf

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-jkidvtf
Test project /projects/NT_Morph/engine/spack-build-jkidvtf
    Start 1: PlatoTools_UnitTester
1/6 Test #1: PlatoTools_UnitTester ............   Passed    0.20 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/6 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.09 sec
    Start 3: Plato_Operations_UnitTester
3/6 Test #3: Plato_Operations_UnitTester ......   Passed    0.25 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/6 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/6 Test #5: PlatoMainUnitTester ..............   Passed   14.20 sec
    Start 6: PlatoXTK_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/PlatoXTK_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Release/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Release/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Debug/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Debug/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/MinSizeRel/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/MinSizeRel/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/RelWithDebInfo/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/RelWithDebInfo/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Deployment/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Deployment/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Development/PlatoXTK_UnitTester
/projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Development/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Release/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Release/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Debug/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Debug/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/MinSizeRel/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/MinSizeRel/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/RelWithDebInfo/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/RelWithDebInfo/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Deployment/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Deployment/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Development/PlatoXTK_UnitTester
projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/Development/PlatoXTK_UnitTester
Unable to find executable: /projects/NT_Morph/engine/spack-build-jkidvtf/apps/xtk/unittest/PlatoXTK_UnitTester
6/6 Test #6: PlatoXTK_UnitTester ..............***Not Run   0.00 sec

83% tests passed, 1 tests failed out of 6

Label Time Summary:
large    =  14.20 sec*proc (1 test)
small    =   1.56 sec*proc (4 tests)

Total Test time (real) =  15.76 sec

The following tests FAILED:
	  6 - PlatoXTK_UnitTester (Not Run)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-jkidvtf/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/spack-build-mfqeglk

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-mfqeglk
Failed to change working directory to "/projects/NT_Morph/morphormtests/spack-build-mfqeglk" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/spack-build-mfqeglk/Testing/Temporary/LastTest.log': No such file or directory
Building MORIS-Free Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk
 -   4itaerv  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  rh56njn      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  63w7jcv          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bq3wjxo              ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b6m34oc      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  wbxmc5b          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qpvwsqw              ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6rycall              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qvi65x                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  pritnae                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ubd25kr                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  gbw7ves                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  2qmgsby              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  idhpwvz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uvnxn77              ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   fr3byub      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   t5iy5il          ^openmpi@5.0.1%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none patches=0a26bba schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  s77qkqp              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ecvfgbx              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  sy65nol              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ahdhuhg              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  e44sgfz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  2rlyiu4              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ya74ooh                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mfuugrt                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  i7dskm7              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   mi5ukvv              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7crj7gt      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
[+]  4i5e5ki          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  kgqyi4t          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   oibn5kh          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   a5o267c              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mxdfvok              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  abtgnbd              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   fe64s6r              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  e4j5afx                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  u6up6sc                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  g42qg67                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  pjvjobi              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   wmff4xl              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pbr75kn              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   hrfixu4      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  pjsegbj          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  hfknl4q          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x4idts6              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jicnvcz          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gkq3xaz          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  2oz6cuv              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  nu273ew              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  natsos5                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ypzu7jv              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  oe3fcme              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  wi7oy3c                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  svqsqvj                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  zvqsfwg              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [14/72]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cc/cc4b893acf645c9d4b698e9a0f08ca8846aa5d6c68275c14c3e7949c24109454.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 15.65s.  Install: 56.90s.  Post-install: 2.64s.  Total: 1m 15.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
==> Installing pmix-5.0.1-mi5ukvv4ownibc75c46xq2qmofmnlfmb [53/72]
==> No binary for pmix-5.0.1-mi5ukvv4ownibc75c46xq2qmofmnlfmb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-mi5ukvv4ownibc75c46xq2qmofmnlfmb
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 38.14s.  Build: 1m 5.79s.  Install: 6.62s.  Post-install: 0.17s.  Total: 1m 52.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-mi5ukvv4ownibc75c46xq2qmofmnlfmb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-jicnvcz7zwadkiq4bbjkekbsqasuzaix
==> Installing openmpi-5.0.1-t5iy5ilz56aovy3b6aoannklyp2r4iqu [62/72]
==> No binary for openmpi-5.0.1-t5iy5ilz56aovy3b6aoannklyp2r4iqu found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.1.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openmpi/accelerator-build-components-as-dso-s-by-default.patch
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.1-t5iy5ilz56aovy3b6aoannklyp2r4iqu
  Stage: 5.61s.  Autoreconf: 1m 29.00s.  Configure: 2m 28.22s.  Build: 2m 24.48s.  Install: 26.05s.  Post-install: 0.50s.  Total: 6m 54.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.1-t5iy5ilz56aovy3b6aoannklyp2r4iqu
==> Installing hdf5-1.12.2-fr3byub3ngejzmyr34kttnnejzdoiocr [63/72]
==> No binary for hdf5-1.12.2-fr3byub3ngejzmyr34kttnnejzdoiocr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-fr3byub3ngejzmyr34kttnnejzdoiocr
  Stage: 0.34s.  Cmake: 28.61s.  Build: 22.10s.  Install: 0.76s.  Post-install: 0.19s.  Total: 52.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-fr3byub3ngejzmyr34kttnnejzdoiocr
==> Installing parmetis-4.0.3-pbr75knr4eczmjsueqfgv7qstkjfjup5 [64/72]
==> No binary for parmetis-4.0.3-pbr75knr4eczmjsueqfgv7qstkjfjup5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-pbr75knr4eczmjsueqfgv7qstkjfjup5
  Stage: 0.11s.  Cmake: 0.83s.  Build: 1.57s.  Install: 0.15s.  Post-install: 0.07s.  Total: 2.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-pbr75knr4eczmjsueqfgv7qstkjfjup5
==> Installing parallel-netcdf-1.12.3-wmff4xligi5ogebpii7twxrg7tlf6p6p [65/72]
==> No binary for parallel-netcdf-1.12.3-wmff4xligi5ogebpii7twxrg7tlf6p6p found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-wmff4xligi5ogebpii7twxrg7tlf6p6p
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 30.87s.  Build: 34.98s.  Install: 1.61s.  Post-install: 0.09s.  Total: 1m 7.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-wmff4xligi5ogebpii7twxrg7tlf6p6p
==> Installing cgns-4.4.0-a5o267cwfiyiefzr4ehyeuoquluzoslg [66/72]
==> No binary for cgns-4.4.0-a5o267cwfiyiefzr4ehyeuoquluzoslg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-a5o267cwfiyiefzr4ehyeuoquluzoslg
  Stage: 0.08s.  Cmake: 2.52s.  Build: 26.50s.  Install: 0.32s.  Post-install: 0.07s.  Total: 29.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-a5o267cwfiyiefzr4ehyeuoquluzoslg
==> Installing matio-1.5.17-mxdfvok2rzinph6drppzw2uriuasugfs [67/72]
==> No binary for matio-1.5.17-mxdfvok2rzinph6drppzw2uriuasugfs found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-mxdfvok2rzinph6drppzw2uriuasugfs
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 9.89s.  Build: 15.60s.  Install: 0.38s.  Post-install: 0.07s.  Total: 26.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-mxdfvok2rzinph6drppzw2uriuasugfs
==> Installing netcdf-c-4.9.2-fe64s6r7e7cirb7xmza24znxhcydwp6b [68/72]
==> No binary for netcdf-c-4.9.2-fe64s6r7e7cirb7xmza24znxhcydwp6b found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-fe64s6r7e7cirb7xmza24znxhcydwp6b
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 29.31s.  Build: 15.24s.  Install: 1.99s.  Post-install: 0.08s.  Total: 47.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-fe64s6r7e7cirb7xmza24znxhcydwp6b
==> Installing trilinos-15.0.0-oibn5kht6ors3roafz6uabwdv3yb76px [69/72]
==> No binary for trilinos-15.0.0-oibn5kht6ors3roafz6uabwdv3yb76px found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-oibn5kht6ors3roafz6uabwdv3yb76px
  Stage: 2.83s.  Cmake: 18.05s.  Build: 11m 9.13s.  Install: 3.63s.  Post-install: 1.39s.  Total: 11m 35.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-oibn5kht6ors3roafz6uabwdv3yb76px
==> Installing platoengine-develop-hrfixu4vs4ncbm4om3sdcho3lkrd4phi [70/72]
==> No binary for platoengine-develop-hrfixu4vs4ncbm4om3sdcho3lkrd4phi found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-hrfixu4vs4ncbm4om3sdcho3lkrd4phi
  Stage: 0.00s.  Cmake: 3.94s.  Build: 1m 41.70s.  Install: 0.60s.  Post-install: 0.25s.  Total: 1m 46.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hrfixu4vs4ncbm4om3sdcho3lkrd4phi
==> Installing platoanalyze-develop-7crj7gt5cvx4wxdnfltn6wltdp7tbtcm [71/72]
==> No binary for platoanalyze-develop-7crj7gt5cvx4wxdnfltn6wltdp7tbtcm found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-7crj7gt5cvx4wxdnfltn6wltdp7tbtcm
  Stage: 0.00s.  Cmake: 3.28s.  Build: 7m 19.79s.  Install: 0.88s.  Post-install: 0.28s.  Total: 7m 24.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-7crj7gt5cvx4wxdnfltn6wltdp7tbtcm
==> Installing morphormtests-main-4itaervrilv35v5v6shg5wpq4vetv63n [72/72]
==> No binary for morphormtests-main-4itaervrilv35v5v6shg5wpq4vetv63n found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-4itaervrilv35v5v6shg5wpq4vetv63n
  Stage: 0.00s.  Cmake: 2.94s.  Build: 2m 24.37s.  Install: 0.30s.  Post-install: 0.11s.  Total: 2m 27.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-4itaervrilv35v5v6shg5wpq4vetv63n
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-hrfixu4

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-hrfixu4
Test project /projects/NT_Morph/engine/spack-build-hrfixu4
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.85 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.05 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.05 sec*proc (1 test)
small    =   1.06 sec*proc (4 tests)

Total Test time (real) =  15.12 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-4itaerv

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-4itaerv
Test project /projects/NT_Morph/morphormtests/spack-build-4itaerv
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.02 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    8.17 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................   Passed    8.09 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  142.81 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    4.87 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   39.29 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.80 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   50.19 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  117.43 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.06 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  274.77 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  129.87 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  129.53 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    0.62 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    0.92 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    0.88 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    0.37 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   34.02 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................   Passed  854.48 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  1687.33 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    6.38 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   79.05 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    0.92 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    0.26 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    0.22 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    0.23 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    0.26 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    0.20 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    0.20 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.13 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    0.22 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    0.24 sec
      Start 33: runElementUnitTests
33/37 Test #33: runElementUnitTests ...................................   Passed    0.21 sec
      Start 34: runPlatoMathTypesUnitTests
34/37 Test #34: runPlatoMathTypesUnitTests ............................   Passed    0.13 sec
      Start 35: runTensorNormUnitTests
35/37 Test #35: runTensorNormUnitTests ................................   Passed    0.14 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/37 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.13 sec
      Start 37: BamG_UnitTester
37/37 Test #37: BamG_UnitTester .......................................   Passed    0.02 sec

81% tests passed, 7 tests failed out of 37

Label Time Summary:
large     = 2012.29 sec*proc (3 tests)
medium    = 488.04 sec*proc (8 tests)
small     =  20.24 sec*proc (3 tests)

Total Test time (real) = 3586.49 sec

The following tests FAILED:
	 11 - Analyze_DisplacementCriterion_MMA (Failed)
	 14 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 15 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 16 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 17 - Analyze_Uncertain_Load_OC (Failed)
	 23 - Analyze_ParallelESP_MMA (Failed)
	 24 - runPlatoMathHelpersUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-4itaerv/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   ad7sj5v  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  rh56njn      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  63w7jcv          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bq3wjxo              ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   56vmsas      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  pritnae          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qvi65x              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  uvnxn77              ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  b6m34oc      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  wbxmc5b          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qpvwsqw              ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6rycall              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ubd25kr                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  gbw7ves                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  2qmgsby              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  idhpwvz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   kerbvnu      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ezilhyi          ^openmpi@5.0.1%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none patches=0a26bba schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  s77qkqp              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ecvfgbx              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qczzogw              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ahdhuhg              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  e44sgfz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  2rlyiu4              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ya74ooh                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mfuugrt                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  i7dskm7              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   pgoenvq              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l57hzt6      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   o6y5qba          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  4i5e5ki          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  kgqyi4t          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7iuos6u          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   xdfkxep              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   znxe44e              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   w3uxv36              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  abtgnbd              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   x3rkllx              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  e4j5afx                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  u6up6sc                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  g42qg67                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  pjvjobi              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   edug7ea              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mjfa4ua              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   46xqsne      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  pjsegbj          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  hfknl4q          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x4idts6              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jicnvcz          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gkq3xaz          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  2oz6cuv              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  nu273ew              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  natsos5                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ypzu7jv              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  oe3fcme              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  wi7oy3c                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  svqsqvj                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  zvqsfwg              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf
==> Installing cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4 [42/75]
==> No binary for cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4
  Stage: 59.60s.  Install: 1m 41.39s.  Post-install: 7.55s.  Total: 2m 48.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
==> Installing kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy [51/75]
==> No binary for kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy
  Stage: 0.89s.  Install: 0.00s.  Post-install: 0.09s.  Total: 1.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy
==> Installing hwloc-2.9.1-qczzogw4ntabfw3yxceyh6265sr4244f [52/75]
==> No binary for hwloc-2.9.1-qczzogw4ntabfw3yxceyh6265sr4244f found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-qczzogw4ntabfw3yxceyh6265sr4244f
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 24.42s.  Build: 6.31s.  Install: 1.45s.  Post-install: 0.14s.  Total: 32.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-qczzogw4ntabfw3yxceyh6265sr4244f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
==> Installing pmix-5.0.1-pgoenvq5zhddidrt2o57zuasjxb7k2tv [55/75]
==> No binary for pmix-5.0.1-pgoenvq5zhddidrt2o57zuasjxb7k2tv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-pgoenvq5zhddidrt2o57zuasjxb7k2tv
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 38.17s.  Build: 1m 5.88s.  Install: 6.58s.  Post-install: 0.13s.  Total: 1m 51.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-pgoenvq5zhddidrt2o57zuasjxb7k2tv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-jicnvcz7zwadkiq4bbjkekbsqasuzaix
==> Installing openmpi-5.0.1-ezilhyi52mgwqpkychsqjpeurwq5jx4a [64/75]
==> No binary for openmpi-5.0.1-ezilhyi52mgwqpkychsqjpeurwq5jx4a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e3/e357043e65fd1b956a47d0dae6156a90cf0e378df759364936c1781f1a25ef80.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openmpi/accelerator-build-components-as-dso-s-by-default.patch
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.1-ezilhyi52mgwqpkychsqjpeurwq5jx4a
  Stage: 4.12s.  Autoreconf: 1m 30.32s.  Configure: 2m 28.72s.  Build: 2m 24.65s.  Install: 25.87s.  Post-install: 0.50s.  Total: 6m 54.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.1-ezilhyi52mgwqpkychsqjpeurwq5jx4a
==> Installing parmetis-4.0.3-mjfa4uao7lzltmnte5q3mqfg77tb5mot [65/75]
==> No binary for parmetis-4.0.3-mjfa4uao7lzltmnte5q3mqfg77tb5mot found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-mjfa4uao7lzltmnte5q3mqfg77tb5mot
  Stage: 0.11s.  Cmake: 0.88s.  Build: 1.57s.  Install: 0.16s.  Post-install: 0.07s.  Total: 2.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-mjfa4uao7lzltmnte5q3mqfg77tb5mot
==> Installing amgx-2.3.0-o6y5qba4iehmbdjqkjxpklsx6n2rt47v [66/75]
==> No binary for amgx-2.3.0-o6y5qba4iehmbdjqkjxpklsx6n2rt47v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-o6y5qba4iehmbdjqkjxpklsx6n2rt47v
  Stage: 0.71s.  Cmake: 4.65s.  Build: 3m 32.86s.  Install: 1.46s.  Post-install: 0.71s.  Total: 3m 40.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-o6y5qba4iehmbdjqkjxpklsx6n2rt47v
==> Installing parallel-netcdf-1.12.3-edug7eaqilb3lsdtut2djxvf7qrc6ds3 [67/75]
==> No binary for parallel-netcdf-1.12.3-edug7eaqilb3lsdtut2djxvf7qrc6ds3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-edug7eaqilb3lsdtut2djxvf7qrc6ds3
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 31.34s.  Build: 35.25s.  Install: 1.63s.  Post-install: 0.09s.  Total: 1m 8.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-edug7eaqilb3lsdtut2djxvf7qrc6ds3
==> Installing hdf5-1.12.2-kerbvnu3rfo7ysg6jx6jb4rxsxs6wxvc [68/75]
==> No binary for hdf5-1.12.2-kerbvnu3rfo7ysg6jx6jb4rxsxs6wxvc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-kerbvnu3rfo7ysg6jx6jb4rxsxs6wxvc
  Stage: 0.30s.  Cmake: 28.92s.  Build: 22.21s.  Install: 0.72s.  Post-install: 0.20s.  Total: 52.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-kerbvnu3rfo7ysg6jx6jb4rxsxs6wxvc
==> Installing netcdf-c-4.9.2-x3rkllxelvxliad6y7pbhjrcfnbvgkd2 [69/75]
==> No binary for netcdf-c-4.9.2-x3rkllxelvxliad6y7pbhjrcfnbvgkd2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-x3rkllxelvxliad6y7pbhjrcfnbvgkd2
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 29.66s.  Build: 15.40s.  Install: 2.01s.  Post-install: 0.08s.  Total: 47.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-x3rkllxelvxliad6y7pbhjrcfnbvgkd2
==> Installing matio-1.5.17-w3uxv36fexpcsk4gvpefdc5vnigqcwsu [70/75]
==> No binary for matio-1.5.17-w3uxv36fexpcsk4gvpefdc5vnigqcwsu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-w3uxv36fexpcsk4gvpefdc5vnigqcwsu
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 9.86s.  Build: 15.61s.  Install: 0.38s.  Post-install: 0.07s.  Total: 26.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-w3uxv36fexpcsk4gvpefdc5vnigqcwsu
==> Installing cgns-4.4.0-xdfkxepoah7ln2fxfmzr5rdfugzzedkf [71/75]
==> No binary for cgns-4.4.0-xdfkxepoah7ln2fxfmzr5rdfugzzedkf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-xdfkxepoah7ln2fxfmzr5rdfugzzedkf
  Stage: 0.08s.  Cmake: 2.54s.  Build: 26.71s.  Install: 0.31s.  Post-install: 0.07s.  Total: 29.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xdfkxepoah7ln2fxfmzr5rdfugzzedkf
==> Installing trilinos-15.0.0-7iuos6uemgkjtpfrndywd3uoda6onywk [72/75]
==> No binary for trilinos-15.0.0-7iuos6uemgkjtpfrndywd3uoda6onywk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-7iuos6uemgkjtpfrndywd3uoda6onywk
  Stage: 2.96s.  Cmake: 44.24s.  Build: 29m 56.37s.  Install: 4.69s.  Post-install: 1.69s.  Total: 30m 50.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-7iuos6uemgkjtpfrndywd3uoda6onywk
==> Installing platoengine-develop-46xqsneyhc7crqqgocjit75vxym7gice [73/75]
==> No binary for platoengine-develop-46xqsneyhc7crqqgocjit75vxym7gice found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-46xqsneyhc7crqqgocjit75vxym7gice
  Stage: 0.00s.  Cmake: 10.61s.  Build: 3m 40.36s.  Install: 0.75s.  Post-install: 0.32s.  Total: 3m 52.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-46xqsneyhc7crqqgocjit75vxym7gice
==> Installing platoanalyze-develop-l57hzt6gfu26yqxy56e4lk4fty2irmy4 [74/75]
==> No binary for platoanalyze-develop-l57hzt6gfu26yqxy56e4lk4fty2irmy4 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-l57hzt6gfu26yqxy56e4lk4fty2irmy4
  Stage: 0.00s.  Cmake: 3.96s.  Build: 19m 53.66s.  Install: 1.29s.  Post-install: 0.73s.  Total: 19m 59.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-l57hzt6gfu26yqxy56e4lk4fty2irmy4
==> Installing morphormtests-main-ad7sj5vsb2wdj4f46ca3af3mdocd3uk3 [75/75]
==> No binary for morphormtests-main-ad7sj5vsb2wdj4f46ca3af3mdocd3uk3 found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-ad7sj5vsb2wdj4f46ca3af3mdocd3uk3
  Stage: 0.00s.  Cmake: 10.58s.  Build: 5m 27.67s.  Install: 0.36s.  Post-install: 0.11s.  Total: 5m 39.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-ad7sj5vsb2wdj4f46ca3af3mdocd3uk3
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-46xqsne

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-46xqsne
Test project /projects/NT_Morph/engine/spack-build-46xqsne
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.21 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.10 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.25 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   21.69 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  21.69 sec*proc (1 test)
small    =   1.59 sec*proc (4 tests)

Total Test time (real) =  23.31 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-ad7sj5v

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-ad7sj5v
Test project /projects/NT_Morph/morphormtests/spack-build-ad7sj5v
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.01 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    4.98 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................***Failed    1.59 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  100.44 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    7.15 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   33.87 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.91 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   31.68 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed   58.28 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.17 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  930.82 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   73.23 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   73.27 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.95 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    2.91 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    2.70 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    1.68 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   63.69 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................   Passed  403.00 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  787.72 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    7.25 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   41.88 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    2.01 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    1.28 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    1.91 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    1.21 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    1.24 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    1.15 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    1.15 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.26 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    1.19 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    1.21 sec
      Start 33: runElementUnitTests
33/37 Test #33: runElementUnitTests ...................................   Passed    1.17 sec
      Start 34: runPlatoMathTypesUnitTests
34/37 Test #34: runPlatoMathTypesUnitTests ............................   Passed    0.24 sec
      Start 35: runTensorNormUnitTests
35/37 Test #35: runTensorNormUnitTests ................................   Passed    0.27 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/37 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.26 sec
      Start 37: BamG_UnitTester
37/37 Test #37: BamG_UnitTester .......................................   Passed    0.02 sec

78% tests passed, 8 tests failed out of 37

Label Time Summary:
large     = 1750.21 sec*proc (3 tests)
medium    = 302.50 sec*proc (8 tests)
small     =  21.33 sec*proc (3 tests)

Total Test time (real) = 2656.78 sec

The following tests FAILED:
	  3 - Analyze_CompMin3D_Restart_OC (Failed)
	 11 - Analyze_DisplacementCriterion_MMA (Failed)
	 14 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 15 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 16 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 17 - Analyze_Uncertain_Load_OC (Failed)
	 23 - Analyze_ParallelESP_MMA (Failed)
	 24 - runPlatoMathHelpersUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-ad7sj5v/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
