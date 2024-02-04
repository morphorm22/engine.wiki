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
 -   ueqobxt  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   l6kui6b      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   4i5e5ki          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   kgqyi4t          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   gmrtsfw          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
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
 -   wosajmb              ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   yp7lgup                  ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   jhtd3rh                  ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   xbjk4os                      ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   crbquji                      ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   atcylmy              ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   hj3oug7      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   gqee4bl          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   pjsegbj          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   hfknl4q          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x4idts6              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qmq4xef          ^moris@main%gcc@11.4.0~debug+default+examples~gcmma~ipo~lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   upphyt2              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   untcogv              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   73zd2hd              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   xlfnpxr              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   zoo5oj7          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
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
  Stage: 0.00s.  Install: 0.08s.  Post-install: 0.11s.  Total: 0.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [2/68]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.78s.  Install: 0.00s.  Post-install: 0.12s.  Total: 0.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [3/68]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.60s.  Install: 17.69s.  Post-install: 0.11s.  Total: 18.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq [4/68]
==> No binary for boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
  Stage: 19.07s.  Install: 1m 27.13s.  Post-install: 2.64s.  Total: 1m 48.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [5/68]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 1m 0.34s.  Build: 3.45s.  Install: 1.71s.  Post-install: 0.12s.  Total: 1m 6.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk [6/68]
==> No binary for xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 12.64s.  Build: 3.58s.  Install: 2.40s.  Post-install: 0.13s.  Total: 19.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
==> Installing autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc [7/68]
==> No binary for autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 1.58s.  Build: 0.04s.  Install: 0.21s.  Post-install: 0.12s.  Total: 2.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [8/68]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 2.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [9/68]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.76s.  Edit: 0.00s.  Build: 1.41s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [10/68]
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
  Stage: 1.28s.  Autoreconf: 0.00s.  Configure: 22.26s.  Build: 5.69s.  Install: 0.85s.  Post-install: 0.06s.  Total: 30.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 [11/68]
==> No binary for zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
  Stage: 1.87s.  Autoreconf: 0.00s.  Configure: 4.74s.  Build: 0.97s.  Install: 0.14s.  Post-install: 0.05s.  Total: 7.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [12/68]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 7.62s.  Build: 0.88s.  Install: 0.23s.  Post-install: 0.06s.  Total: 9.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [13/68]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 22.12s.  Build: 7.79s.  Install: 1.32s.  Post-install: 0.07s.  Total: 31.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [14/68]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.63s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.09s.  Post-install: 0.06s.  Total: 13.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [15/68]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.52s.  Edit: 0.71s.  Build: 0.51s.  Install: 0.16s.  Post-install: 0.05s.  Total: 2.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [16/68]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 5.17s.  Build: 1.25s.  Install: 0.41s.  Post-install: 0.05s.  Total: 7.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn [17/68]
==> No binary for pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
  Stage: 1.55s.  Edit: 0.00s.  Build: 1.21s.  Install: 0.00s.  Post-install: 0.06s.  Total: 2.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
==> Installing diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j [18/68]
==> No binary for diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 41.09s.  Build: 1.74s.  Install: 0.97s.  Post-install: 0.07s.  Total: 44.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
==> Installing nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz [19/68]
==> No binary for nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 15.52s.  Build: 3.03s.  Install: 0.56s.  Post-install: 0.05s.  Total: 19.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
==> Installing libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37 [20/68]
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
  Stage: 1.29s.  Autoreconf: 0.00s.  Configure: 9.30s.  Build: 5.27s.  Install: 0.54s.  Post-install: 0.08s.  Total: 16.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
==> Installing ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz [21/68]
==> No binary for ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 39.37s.  Build: 14.37s.  Install: 6.76s.  Post-install: 0.48s.  Total: 1m 1.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
==> Installing bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw [22/68]
==> No binary for bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
  Stage: 0.29s.  Install: 1.91s.  Post-install: 0.05s.  Total: 2.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
==> Installing m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd [23/68]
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
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 52.34s.  Build: 3.50s.  Install: 0.95s.  Post-install: 0.06s.  Total: 57.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
==> Installing readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb [24/68]
==> No binary for readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 9.89s.  Build: 1.15s.  Install: 0.20s.  Post-install: 0.06s.  Total: 11.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
==> Installing libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp [25/68]
==> No binary for libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 10.92s.  Build: 1.96s.  Install: 0.36s.  Post-install: 0.05s.  Total: 13.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
==> Installing tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf [26/68]
==> No binary for tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 48.32s.  Build: 3.88s.  Install: 0.95s.  Post-install: 0.07s.  Total: 53.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
==> Installing libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku [27/68]
==> No binary for libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 11.93s.  Build: 1.56s.  Install: 0.84s.  Post-install: 0.06s.  Total: 14.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
==> Installing gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx [28/68]
==> No binary for gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 8.61s.  Build: 2.24s.  Install: 1.04s.  Post-install: 0.06s.  Total: 12.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6 [29/68]
==> No binary for gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6 found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
  Stage: 22.35s.  Autoreconf: 0.00s.  Configure: 2m 47.96s.  Build: 1m 57.81s.  Install: 27.77s.  Post-install: 0.40s.  Total: 5m 36.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
==> Installing libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p [30/68]
==> No binary for libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 8.12s.  Build: 1.19s.  Install: 0.34s.  Post-install: 0.05s.  Total: 10.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
==> Installing perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a [31/68]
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
  Stage: 1.63s.  Configure: 1m 12.61s.  Build: 25.10s.  Install: 15.33s.  Post-install: 0.52s.  Total: 1m 55.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a
==> Installing hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg [32/68]
==> No binary for hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 23.38s.  Build: 6.13s.  Install: 1.46s.  Post-install: 0.14s.  Total: 31.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg
==> Installing openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq [33/68]
==> No binary for openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
  Stage: 2.65s.  Edit: 0.00s.  Build: 1m 15.30s.  Install: 2.86s.  Post-install: 0.09s.  Total: 1m 20.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
==> Installing libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze [34/68]
==> No binary for libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 9.58s.  Build: 1.86s.  Install: 0.34s.  Post-install: 0.05s.  Total: 12.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
==> Installing openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6 [35/68]
==> No binary for openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
  Stage: 1.10s.  Install: 29.26s.  Post-install: 0.09s.  Total: 30.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
==> Installing autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo [36/68]
==> No binary for autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
  Stage: 2.50s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.27s.  Install: 0.22s.  Post-install: 0.07s.  Total: 4.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
==> Installing texinfo-7.0.3-crbqujin2tw67kgj5fi3k6he4vbcpwuw [37/68]
==> No binary for texinfo-7.0.3-crbqujin2tw67kgj5fi3k6he4vbcpwuw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-crbqujin2tw67kgj5fi3k6he4vbcpwuw
  Stage: 1.58s.  Autoreconf: 0.00s.  Configure: 37.40s.  Build: 3.87s.  Install: 1.62s.  Post-install: 0.14s.  Total: 44.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-crbqujin2tw67kgj5fi3k6he4vbcpwuw
==> Installing bison-3.8.2-mfuugrtllusggddy4ly7whs5wdzqugyp [38/68]
==> No binary for bison-3.8.2-mfuugrtllusggddy4ly7whs5wdzqugyp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-mfuugrtllusggddy4ly7whs5wdzqugyp
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 43.91s.  Build: 1.91s.  Install: 1.61s.  Post-install: 0.11s.  Total: 48.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-mfuugrtllusggddy4ly7whs5wdzqugyp
==> Installing curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x [39/68]
==> No binary for curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
  Stage: 1.14s.  Autoreconf: 0.00s.  Configure: 35.28s.  Build: 6.83s.  Install: 1.02s.  Post-install: 0.12s.  Total: 44.49s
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
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 3.51s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.07s.  Total: 4.80s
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
  Stage: 1.00s.  Autoreconf: 0.00s.  Configure: 28.58s.  Build: 17.52s.  Install: 2.29s.  Post-install: 0.09s.  Total: 49.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
==> Installing cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq [42/68]
==> No binary for cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
  Stage: 2.20s.  Bootstrap: 1m 11.51s.  Build: 1m 9.93s.  Install: 1.62s.  Post-install: 0.61s.  Total: 2m 25.96s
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
  Stage: 0.63s.  Autoreconf: 4.80s.  Configure: 16.90s.  Build: 3.50s.  Install: 0.73s.  Post-install: 0.07s.  Total: 26.75s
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
  Stage: 0.45s.  Autoreconf: 4.15s.  Configure: 4.74s.  Build: 1.50s.  Install: 0.54s.  Post-install: 0.06s.  Total: 11.55s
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
  Stage: 0.99s.  Autoreconf: 5.87s.  Configure: 26.55s.  Build: 10.93s.  Install: 1.10s.  Post-install: 0.06s.  Total: 45.61s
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
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 52.01s.  Build: 3.08s.  Install: 0.49s.  Post-install: 0.07s.  Total: 56.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
==> Installing eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh [47/68]
==> No binary for eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh
  Stage: 0.65s.  Cmake: 9.48s.  Build: 0.17s.  Install: 0.41s.  Post-install: 0.14s.  Total: 10.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh
==> Installing metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3 [48/68]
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
  Stage: 0.75s.  Cmake: 1.09s.  Build: 1.53s.  Install: 0.20s.  Post-install: 0.06s.  Total: 3.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
==> Installing netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr [49/68]
==> No binary for netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
  Stage: 0.65s.  Cmake: 5.52s.  Build: 32.41s.  Install: 1.08s.  Post-install: 0.09s.  Total: 39.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
==> Installing snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m [50/68]
==> No binary for snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
  Stage: 0.28s.  Cmake: 4.01s.  Build: 1.22s.  Install: 0.09s.  Post-install: 0.05s.  Total: 5.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
==> Installing superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh [51/68]
==> No binary for superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh
  Stage: 0.66s.  Cmake: 1.24s.  Build: 1.51s.  Install: 0.18s.  Post-install: 0.06s.  Total: 3.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh
==> Installing libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt [52/68]
==> No binary for libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
  Stage: 0.62s.  Cmake: 0.82s.  Build: 0.85s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
==> Installing pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec [53/68]
==> No binary for pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec
  Stage: 0.86s.  Autoreconf: 0.00s.  Configure: 40.61s.  Build: 1m 3.46s.  Install: 5.30s.  Post-install: 0.09s.  Total: 1m 50.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec
==> Installing mpfr-4.2.0-jhtd3rh56etypwwcq5xelrn5pqdaerid [54/68]
==> No binary for mpfr-4.2.0-jhtd3rh56etypwwcq5xelrn5pqdaerid found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-jhtd3rh56etypwwcq5xelrn5pqdaerid
  Stage: 0.82s.  Autoreconf: 9.34s.  Configure: 14.56s.  Build: 5.64s.  Install: 0.54s.  Post-install: 0.07s.  Total: 31.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-jhtd3rh56etypwwcq5xelrn5pqdaerid
==> Installing c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh [55/68]
==> No binary for c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
  Stage: 0.62s.  Cmake: 0.57s.  Build: 0.88s.  Install: 0.13s.  Post-install: 0.08s.  Total: 2.38s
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
  Stage: 2.85s.  Autoreconf: 0.01s.  Configure: 3m 19.88s.  Build: 2m 21.02s.  Install: 56.61s.  Post-install: 0.17s.  Total: 6m 40.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj
==> Installing suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb [57/68]
==> No binary for suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb
  Stage: 2.43s.  Install: 18.47s.  Post-install: 0.11s.  Total: 21.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb
==> Installing hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k [58/68]
==> No binary for hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
  Stage: 1.21s.  Cmake: 28.67s.  Build: 22.06s.  Install: 0.74s.  Post-install: 0.19s.  Total: 53.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
==> Installing arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5 [59/68]
==> No binary for arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5
  Stage: 0.57s.  Cmake: 5.81s.  Build: 3.72s.  Install: 0.20s.  Post-install: 0.07s.  Total: 10.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5
==> Installing parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe [60/68]
==> No binary for parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 31.49s.  Build: 33.65s.  Install: 1.65s.  Post-install: 0.09s.  Total: 1m 7.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe
==> Installing parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib [61/68]
==> No binary for parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib
  Stage: 0.81s.  Cmake: 0.89s.  Build: 1.56s.  Install: 0.17s.  Post-install: 0.07s.  Total: 3.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib
==> Installing cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6 [62/68]
==> No binary for cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6
  Stage: 0.58s.  Cmake: 2.57s.  Build: 26.61s.  Install: 0.31s.  Post-install: 0.07s.  Total: 30.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6
==> Installing matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe [63/68]
==> No binary for matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe
  Stage: 0.86s.  Autoreconf: 0.00s.  Configure: 9.76s.  Build: 15.58s.  Install: 0.35s.  Post-install: 0.07s.  Total: 26.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe
==> Installing armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw [64/68]
==> No binary for armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw
  Stage: 0.88s.  Cmake: 0.81s.  Build: 0.70s.  Install: 0.15s.  Post-install: 0.15s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw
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
  Stage: 1.79s.  Autoreconf: 0.00s.  Configure: 29.62s.  Build: 15.19s.  Install: 2.03s.  Post-install: 0.08s.  Total: 48.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu
==> Installing superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2 [66/68]
==> No binary for superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2 found: installing from source
==> Fetching https://github.com/xiaoyeli/superlu_dist/archive/v8.2.1.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2
  Stage: 1.87s.  Cmake: 7.05s.  Build: 9.41s.  Install: 0.34s.  Post-install: 0.11s.  Total: 18.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2
==> Installing trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk [67/68]
==> No binary for trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk
  Stage: 31.93s.  Cmake: 21.45s.  Build: 11m 17.19s.  Install: 3.84s.  Post-install: 1.54s.  Total: 12m 16.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk
==> Installing moris-main-qmq4xefuul3kteegdbobcjb3m4zhens5 [68/68]
==> No binary for moris-main-qmq4xefuul3kteegdbobcjb3m4zhens5 found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

5 errors found in build log:
     3177    [ 77%] Linking CXX static library lib/libMIG.a
     3178    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/MIG/src &
             & /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq/bin/cmak
             e -P CMakeFiles/MIG-lib.dir/cmake_clean_target.cmake
     3179    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/MIG/src &
             & /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq/bin/cmak
             e -E cmake_link_script CMakeFiles/MIG-lib.dir/link.txt --verbose=1
     3180    /usr/bin/gcc-ar-11 qc lib/libMIG.a "CMakeFiles/MIG-lib.dir/cl_MIG_
             Periodic_2D.cpp.o" "CMakeFiles/MIG-lib.dir/cl_MIG_Periodic_3D.cpp.
             o" "CMakeFiles/MIG-lib.dir/cl_MIG_Mesh_Editor.cpp.o" "CMakeFiles/M
             IG-lib.dir/cl_MIG.cpp.o"
     3181    /usr/bin/gcc-ranlib-11 lib/libMIG.a
     3182    /projects/NT_Morph/moris/projects/GEN/test/ut_GEN_Intersection_Lev
             el_Set.cpp: In function 'void moris::gen::C_A_T_C_H_T_E_S_T_0()':
  >> 3183    /projects/NT_Morph/moris/projects/GEN/test/ut_GEN_Intersection_Lev
             el_Set.cpp:195:38: error: 'isnan' was not declared in this scope; 
             did you mean 'std::isnan'?
     3184      195 |                             if ( not isnan( tLocalCoordina
             te ) )
     3185          |                                      ^~~~~
     3186          |                                      std::isnan
     3187    In file included from /usr/include/c++/11/random:38,
     3188                     from /projects/NT_Morph/moris/include/catch.hpp:4
             597,
     3189                     from /projects/NT_Morph/moris/projects/GEN/test/u
             t_GEN_Intersection_Level_Set.cpp:11:
     3190    /usr/include/c++/11/cmath:632:5: note: 'std::isnan' declared here
     3191      632 |     isnan(_Tp __x)
     3192          |     ^~~~~
  >> 3193    /projects/NT_Morph/moris/projects/GEN/test/ut_GEN_Intersection_Lev
             el_Set.cpp:494:38: error: 'isnan' was not declared in this scope; 
             did you mean 'std::isnan'?
     3194      494 |                             if ( not isnan( tLocalCoordina
             te ) )
     3195          |                                      ^~~~~
     3196          |                                      std::isnan
     3197    In file included from /usr/include/c++/11/random:38,
     3198                     from /projects/NT_Morph/moris/include/catch.hpp:4
             597,
     3199                     from /projects/NT_Morph/moris/projects/GEN/test/u
             t_GEN_Intersection_Level_Set.cpp:11:

     ...

     3205    [ 77%] Building CXX object projects/GEN/test/CMakeFiles/GEN-test.d
             ir/cl_GEN_Geometry_Engine_Test.cpp.o
     3206    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/GEN/test 
             && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_N
             O_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESY
             STEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOO
             ST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB 
             -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOS
             T_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -D
             BOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -D
             F77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PAR
             ALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DU
             SE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/proj
             ects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/include -I
             /projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_Morph
             /moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/projects/MR
             S/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/proje
             cts/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/moris
             /projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/GEN/src/
             ADV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/fields -I/proj
             ects/NT_Morph/moris/projects/GEN/src/PDV -I/projects/NT_Morph/mori
             s/projects/WRK/src -I/projects/NT_Morph/moris/projects/LINALG/src 
             -I/projects/NT_Morph/moris/projects/LINALG/src/Arma_Impl -I/projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/include -I/p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib -I/projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/o
             penmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/projects/
             NT_Morph/moris/spack-build-qmq4xef/generated -I/projects/NT_Morph/
             moris/projects/COM/src -I/projects/NT_Morph/moris/projects/PRM/src
              -I/projects/NT_Morph/moris/projects/PRM/ENM/src -I/projects/NT_Mo
             rph/moris/projects/ALG/src -I/projects/NT_Morph/moris/projects/GEN
             /src -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields -I
             /projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields/PDV -I/pr
             ojects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields/PDV/geometry
              -I/projects/NT_Morph/moris/projects/MTK/MAP/src -I/projects/NT_Mo
             rph/moris/projects/MTK/src -I/projects/NT_Morph/moris/projects/MTK
             /src/IP -I/projects/NT_Morph/moris/projects/MTK/src/IG -I/projects
             /NT_Morph/moris/projects/MTK/src/stk_impl -I/projects/NT_Morph/mor
             is/projects/HMR/src -I/projects/NT_Morph/moris/projects/TOL/src -I
             /projects/NT_Morph/moris/projects/SOL/NLA/src -I/projects/NT_Morph
             /moris/projects/SOL/DLA/src -I/projects/NT_Morph/moris/projects/SO
             L/SOL_CORE/src -I/projects/NT_Morph/moris/projects/FEM/MSI/src -I/
             projects/NT_Morph/moris/projects/FEM/INT/src -I/projects/NT_Morph/
             moris/projects/FEM/INT/src/CORE -I/projects/NT_Morph/moris/project
             s/FEM/INT/src/ELEM -I/projects/NT_Morph/moris/projects/FEM/INT/src
             /IP -I/projects/NT_Morph/moris/projects/FEM/INT/src/MM -I/projects
             /NT_Morph/moris/projects/FEM/INT/src/CM -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/SP -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/IWG -I/projects/NT_Morph/moris/projects/FEM/INT/src/IQI -I/
             projects/NT_Morph/moris/projects/FEM/INT/src/MEA -I/projects/NT_Mo
             rph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/moris/projects
             /SOL/TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/src -I/pr
             ojects/NT_Morph/moris/projects/GEN/SDF/src -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/supe
             rlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/inclu
             de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe
             2ikk/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4
             z5fiqc5qpg/include -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrs
             ymn4aufifyhx42nynpiq/include -isystem /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnb
             d4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse
             -5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isystem /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j2
             6l2upqhkklhe/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a
             4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARALLEL  -std=c+
             +17 -m64 -fextended-identifiers -rdynamic -fPIC -g -march=skylake-
             avx512 -mtune=skylake-avx512 -MD -MT projects/GEN/test/CMakeFiles/
             GEN-test.dir/cl_GEN_Geometry_Engine_Test.cpp.o -MF CMakeFiles/GEN-
             test.dir/cl_GEN_Geometry_Engine_Test.cpp.o.d -o CMakeFiles/GEN-tes
             t.dir/cl_GEN_Geometry_Engine_Test.cpp.o -c /projects/NT_Morph/mori
             s/projects/GEN/test/cl_GEN_Geometry_Engine_Test.cpp
     3207    [ 77%] Building CXX object projects/XTK/src/CMakeFiles/XTK-lib.dir
             /cl_MTK_Vertex_Interpolation_XTK_Impl.cpp.o
     3208    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/XTK/src &
             & mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_NO
             _LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESYS
             TEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOOS
             T_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOST
             _SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -DB
             OOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -DF
             77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PARA
             LLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DUS
             E_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/proje
             cts/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/include -I/
             projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_Morph/
             moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/projects/MRS
             /CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/projec
             ts/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/moris/
             projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/include -
             I/projects/NT_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morp
             h/moris/projects/GEN/src/ADV/fields -I/projects/NT_Morph/moris/pro
             jects/GEN/src/PDV -I/projects/NT_Morph/moris/projects/WRK/src -I/p
             rojects/NT_Morph/moris/projects/XTK/src -I/projects/NT_Morph/moris
             /projects/GEN/src -I/projects/NT_Morph/moris/projects/GEN/src/ADV/
             ADV/fields -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fie
             lds/PDV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields
             /PDV/geometry -I/projects/NT_Morph/moris/projects/COM/src -I/proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/proj
             ects/NT_Morph/moris/projects/LINALG/src -I/projects/NT_Morph/moris
             /projects/LINALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphy
             t2qnuecjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibr
             uryos4hrtrzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s
             7jgebkmcnrockhduhl4djq/lib -I/projects/NT_Morph/moris/spack-build-
             qmq4xef/generated -I/projects/NT_Morph/moris/projects/PRM/src -I/p
             rojects/NT_Morph/moris/projects/PRM/ENM/src -I/projects/NT_Morph/m
             oris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/projects/MTK/
             src -I/projects/NT_Morph/moris/projects/MTK/src/IP -I/projects/NT_
             Morph/moris/projects/MTK/src/IG -I/projects/NT_Morph/moris/project
             s/MTK/src/stk_impl -I/projects/NT_Morph/moris/projects/HMR/src -I/
             projects/NT_Morph/moris/projects/ALG/src -I/projects/NT_Morph/mori
             s/projects/TOL/src -I/projects/NT_Morph/moris/projects/SOL/NLA/src
              -I/projects/NT_Morph/moris/projects/SOL/DLA/src -I/projects/NT_Mo
             rph/moris/projects/SOL/SOL_CORE/src -I/projects/NT_Morph/moris/pro
             jects/FEM/MSI/src -I/projects/NT_Morph/moris/projects/FEM/INT/src 
             -I/projects/NT_Morph/moris/projects/FEM/INT/src/CORE -I/projects/N
             T_Morph/moris/projects/FEM/INT/src/ELEM -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/IP -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/MM -I/projects/NT_Morph/moris/projects/FEM/INT/src/CM -I/pr
             ojects/NT_Morph/moris/projects/FEM/INT/src/SP -I/projects/NT_Morph
             /moris/projects/FEM/INT/src/IWG -I/projects/NT_Morph/moris/project
             s/FEM/INT/src/IQI -I/projects/NT_Morph/moris/projects/FEM/INT/src/
             MEA -I/projects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT
             _Morph/moris/projects/SOL/TSA/src -I/projects/NT_Morph/moris/proje
             cts/FEM/MDL/src -I/projects/NT_Morph/moris/projects/GEN/SDF/src -i
             system /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2ga
             x2/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffd
             bhec4o6k/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkm
             cnrockhduhl4djq/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfw
             baidzvmskgbm4pjgjutbe2ikk/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-s
             y65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openbla
             s-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqu
             jwib/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efs
             lhyoqwg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7fto
             q5argbyfgcgkiohu/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3
             -msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-
             4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_H
             AVE_PARALLEL  -std=c++17 -m64 -fextended-identifiers -rdynamic -fP
             IC -g -march=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects
             /XTK/src/CMakeFiles/XTK-lib.dir/cl_MTK_Vertex_Interpolation_XTK_Im
             pl.cpp.o -MF CMakeFiles/XTK-lib.dir/cl_MTK_Vertex_Interpolation_XT
             K_Impl.cpp.o.d -o CMakeFiles/XTK-lib.dir/cl_MTK_Vertex_Interpolati
             on_XTK_Impl.cpp.o -c /projects/NT_Morph/moris/projects/XTK/src/cl_
             MTK_Vertex_Interpolation_XTK_Impl.cpp
     3209    [ 77%] Building CXX object projects/XTK/src/CMakeFiles/XTK-lib.dir
             /cl_MTK_Vertex_XTK_Impl.cpp.o
     3210    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/XTK/src &
             & mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_NO
             _LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESYS
             TEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOOS
             T_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOST
             _SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -DB
             OOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -DF
             77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PARA
             LLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DUS
             E_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/proje
             cts/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/include -I/
             projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_Morph/
             moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/projects/MRS
             /CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/projec
             ts/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/moris/
             projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/include -
             I/projects/NT_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morp
             h/moris/projects/GEN/src/ADV/fields -I/projects/NT_Morph/moris/pro
             jects/GEN/src/PDV -I/projects/NT_Morph/moris/projects/WRK/src -I/p
             rojects/NT_Morph/moris/projects/XTK/src -I/projects/NT_Morph/moris
             /projects/GEN/src -I/projects/NT_Morph/moris/projects/GEN/src/ADV/
             ADV/fields -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fie
             lds/PDV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields
             /PDV/geometry -I/projects/NT_Morph/moris/projects/COM/src -I/proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/proj
             ects/NT_Morph/moris/projects/LINALG/src -I/projects/NT_Morph/moris
             /projects/LINALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphy
             t2qnuecjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibr
             uryos4hrtrzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s
             7jgebkmcnrockhduhl4djq/lib -I/projects/NT_Morph/moris/spack-build-
             qmq4xef/generated -I/projects/NT_Morph/moris/projects/PRM/src -I/p
             rojects/NT_Morph/moris/projects/PRM/ENM/src -I/projects/NT_Morph/m
             oris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/projects/MTK/
             src -I/projects/NT_Morph/moris/projects/MTK/src/IP -I/projects/NT_
             Morph/moris/projects/MTK/src/IG -I/projects/NT_Morph/moris/project
             s/MTK/src/stk_impl -I/projects/NT_Morph/moris/projects/HMR/src -I/
             projects/NT_Morph/moris/projects/ALG/src -I/projects/NT_Morph/mori
             s/projects/TOL/src -I/projects/NT_Morph/moris/projects/SOL/NLA/src
              -I/projects/NT_Morph/moris/projects/SOL/DLA/src -I/projects/NT_Mo
             rph/moris/projects/SOL/SOL_CORE/src -I/projects/NT_Morph/moris/pro
             jects/FEM/MSI/src -I/projects/NT_Morph/moris/projects/FEM/INT/src 
             -I/projects/NT_Morph/moris/projects/FEM/INT/src/CORE -I/projects/N
             T_Morph/moris/projects/FEM/INT/src/ELEM -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/IP -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/MM -I/projects/NT_Morph/moris/projects/FEM/INT/src/CM -I/pr
             ojects/NT_Morph/moris/projects/FEM/INT/src/SP -I/projects/NT_Morph
             /moris/projects/FEM/INT/src/IWG -I/projects/NT_Morph/moris/project
             s/FEM/INT/src/IQI -I/projects/NT_Morph/moris/projects/FEM/INT/src/
             MEA -I/projects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT
             _Morph/moris/projects/SOL/TSA/src -I/projects/NT_Morph/moris/proje
             cts/FEM/MDL/src -I/projects/NT_Morph/moris/projects/GEN/SDF/src -i
             system /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2ga
             x2/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffd
             bhec4o6k/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkm
             cnrockhduhl4djq/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfw
             baidzvmskgbm4pjgjutbe2ikk/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-s
             y65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openbla
             s-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqu
             jwib/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efs
             lhyoqwg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7fto
             q5argbyfgcgkiohu/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3
             -msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-
             4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_H
             AVE_PARALLEL  -std=c++17 -m64 -fextended-identifiers -rdynamic -fP
             IC -g -march=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects
             /XTK/src/CMakeFiles/XTK-lib.dir/cl_MTK_Vertex_XTK_Impl.cpp.o -MF C
             MakeFiles/XTK-lib.dir/cl_MTK_Vertex_XTK_Impl.cpp.o.d -o CMakeFiles
             /XTK-lib.dir/cl_MTK_Vertex_XTK_Impl.cpp.o -c /projects/NT_Morph/mo
             ris/projects/XTK/src/cl_MTK_Vertex_XTK_Impl.cpp
  >> 3211    make[2]: *** [projects/GEN/test/CMakeFiles/GEN-test.dir/build.make
             :135: projects/GEN/test/CMakeFiles/GEN-test.dir/ut_GEN_Intersectio
             n_Level_Set.cpp.o] Error 1
     3212    make[2]: *** Waiting for unfinished jobs....
     3213    [ 77%] Building CXX object projects/XTK/src/CMakeFiles/XTK-lib.dir
             /cl_XTK_Background_Mesh.cpp.o
     3214    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/XTK/src &
             & mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_NO
             _LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESYS
             TEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOOS
             T_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOST
             _SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -DB
             OOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -DF
             77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PARA
             LLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DUS
             E_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/proje
             cts/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/include -I/
             projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_Morph/
             moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/projects/MRS
             /CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/projec
             ts/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/moris/
             projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/include -
             I/projects/NT_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morp
             h/moris/projects/GEN/src/ADV/fields -I/projects/NT_Morph/moris/pro
             jects/GEN/src/PDV -I/projects/NT_Morph/moris/projects/WRK/src -I/p
             rojects/NT_Morph/moris/projects/XTK/src -I/projects/NT_Morph/moris
             /projects/GEN/src -I/projects/NT_Morph/moris/projects/GEN/src/ADV/
             ADV/fields -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fie
             lds/PDV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields
             /PDV/geometry -I/projects/NT_Morph/moris/projects/COM/src -I/proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/proj
             ects/NT_Morph/moris/projects/LINALG/src -I/projects/NT_Morph/moris
             /projects/LINALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphy
             t2qnuecjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibr
             uryos4hrtrzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s
             7jgebkmcnrockhduhl4djq/lib -I/projects/NT_Morph/moris/spack-build-
             qmq4xef/generated -I/projects/NT_Morph/moris/projects/PRM/src -I/p
             rojects/NT_Morph/moris/projects/PRM/ENM/src -I/projects/NT_Morph/m
             oris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/projects/MTK/
             src -I/projects/NT_Morph/moris/projects/MTK/src/IP -I/projects/NT_
             Morph/moris/projects/MTK/src/IG -I/projects/NT_Morph/moris/project
             s/MTK/src/stk_impl -I/projects/NT_Morph/moris/projects/HMR/src -I/
             projects/NT_Morph/moris/projects/ALG/src -I/projects/NT_Morph/mori
             s/projects/TOL/src -I/projects/NT_Morph/moris/projects/SOL/NLA/src
              -I/projects/NT_Morph/moris/projects/SOL/DLA/src -I/projects/NT_Mo
             rph/moris/projects/SOL/SOL_CORE/src -I/projects/NT_Morph/moris/pro
             jects/FEM/MSI/src -I/projects/NT_Morph/moris/projects/FEM/INT/src 
             -I/projects/NT_Morph/moris/projects/FEM/INT/src/CORE -I/projects/N
             T_Morph/moris/projects/FEM/INT/src/ELEM -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/IP -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/MM -I/projects/NT_Morph/moris/projects/FEM/INT/src/CM -I/pr
             ojects/NT_Morph/moris/projects/FEM/INT/src/SP -I/projects/NT_Morph
             /moris/projects/FEM/INT/src/IWG -I/projects/NT_Morph/moris/project
             s/FEM/INT/src/IQI -I/projects/NT_Morph/moris/projects/FEM/INT/src/
             MEA -I/projects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT
             _Morph/moris/projects/SOL/TSA/src -I/projects/NT_Morph/moris/proje
             cts/FEM/MDL/src -I/projects/NT_Morph/moris/projects/GEN/SDF/src -i
             system /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2ga
             x2/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffd
             bhec4o6k/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkm
             cnrockhduhl4djq/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfw
             baidzvmskgbm4pjgjutbe2ikk/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-s
             y65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openbla
             s-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqu
             jwib/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efs
             lhyoqwg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7fto
             q5argbyfgcgkiohu/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3
             -msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-
             4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_H
             AVE_PARALLEL  -std=c++17 -m64 -fextended-identifiers -rdynamic -fP
             IC -g -march=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects
             /XTK/src/CMakeFiles/XTK-lib.dir/cl_XTK_Background_Mesh.cpp.o -MF C
             MakeFiles/XTK-lib.dir/cl_XTK_Background_Mesh.cpp.o.d -o CMakeFiles
             /XTK-lib.dir/cl_XTK_Background_Mesh.cpp.o -c /projects/NT_Morph/mo
             ris/projects/XTK/src/cl_XTK_Background_Mesh.cpp
     3215    [ 77%] Building CXX object projects/FEM/INT/test/CMakeFiles/INT-te
             st.dir/UT_FEM_IWG_Compressible_NS_Bulk_Flux_Matrices.cpp.o
     3216    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/FEM/INT/t
             est && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOM
             IC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FI
             LESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -
             DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_
             LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -D
             BOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LIN
             K -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LI
             B -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE
             _PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA
              -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/
             projects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/includ
             e -I/projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_M
             orph/moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/project
             s/MRS/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/p
             rojects/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/m
             oris/projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/LINA
             LG/src -I/projects/NT_Morph/moris/projects/LINALG/src/Arma_Impl -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/inclu
             de -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/pr
             ojects/NT_Morph/moris/spack-build-qmq4xef/generated -I/projects/NT
             _Morph/moris/projects/COM/src -I/projects/NT_Morph/moris/projects/
             PRM/src -I/projects/NT_Morph/moris/projects/PRM/ENM/src -I/project
             s/NT_Morph/moris/projects/FEM/INT/src -I/projects/NT_Morph/moris/p
             rojects/FEM/INT/src/CORE -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/ELEM -I/projects/NT_Morph/moris/projects/FEM/INT/src/IP -I/
             projects/NT_Morph/moris/projects/FEM/INT/src/MM -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src/CM -I/projects/NT_Morph/moris/projec
             ts/FEM/INT/src/SP -I/projects/NT_Morph/moris/projects/FEM/INT/src/
             IWG -I/projects/NT_Morph/moris/projects/FEM/INT/src/IQI -I/project
             s/NT_Morph/moris/projects/FEM/INT/src/MEA -I/projects/NT_Morph/mor
             is/projects/MTK/src -I/projects/NT_Morph/moris/projects/MTK/src/IP
              -I/projects/NT_Morph/moris/projects/MTK/src/IG -I/projects/NT_Mor
             ph/moris/projects/MTK/src/stk_impl -I/projects/NT_Morph/moris/proj
             ects/HMR/src -I/projects/NT_Morph/moris/projects/ALG/src -I/projec
             ts/NT_Morph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/
             projects/SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA/s
             rc -I/projects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/project
             s/NT_Morph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris/p
             rojects/SOL/TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/sr
             c -I/projects/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_M
             orph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/moris/project
             s/TOL/src -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdw
             g35yewkyx2gax2/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4
             hrtrzmaodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4
             bly7s7jgebkmcnrockhduhl4djq/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyie
             qhbyhfb/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwa
             hsdi3wpz6lqujwib/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd
             5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgb
             m3h2vwns7ftoq5argbyfgcgkiohu/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-n
             etcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -gg
             db -DMORIS_HAVE_PARALLEL  -std=c++17 -m64 -fextended-identifiers -
             rdynamic -fPIC -g -march=skylake-avx512 -mtune=skylake-avx512 -MD 
             -MT projects/FEM/INT/test/CMakeFiles/INT-test.dir/UT_FEM_IWG_Compr
             essible_NS_Bulk_Flux_Matrices.cpp.o -MF CMakeFiles/INT-test.dir/UT
             _FEM_IWG_Compressible_NS_Bulk_Flux_Matrices.cpp.o.d -o CMakeFiles/
             INT-test.dir/UT_FEM_IWG_Compressible_NS_Bulk_Flux_Matrices.cpp.o -
             c /projects/NT_Morph/moris/projects/FEM/INT/test/UT_FEM_IWG_Compre
             ssible_NS_Bulk_Flux_Matrices.cpp
     3217    [ 77%] Building CXX object projects/FEM/INT/test/CMakeFiles/INT-te
             st.dir/UT_FEM_IWG_Compressible_NS_Boundary.cpp.o

     ...

     3232    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/FEM/INT/t
             est && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOM
             IC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FI
             LESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -
             DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_
             LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -D
             BOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LIN
             K -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LI
             B -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE
             _PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA
              -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/
             projects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/includ
             e -I/projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_M
             orph/moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/project
             s/MRS/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/p
             rojects/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/m
             oris/projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/LINA
             LG/src -I/projects/NT_Morph/moris/projects/LINALG/src/Arma_Impl -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/inclu
             de -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/pr
             ojects/NT_Morph/moris/spack-build-qmq4xef/generated -I/projects/NT
             _Morph/moris/projects/COM/src -I/projects/NT_Morph/moris/projects/
             PRM/src -I/projects/NT_Morph/moris/projects/PRM/ENM/src -I/project
             s/NT_Morph/moris/projects/FEM/INT/src -I/projects/NT_Morph/moris/p
             rojects/FEM/INT/src/CORE -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/ELEM -I/projects/NT_Morph/moris/projects/FEM/INT/src/IP -I/
             projects/NT_Morph/moris/projects/FEM/INT/src/MM -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src/CM -I/projects/NT_Morph/moris/projec
             ts/FEM/INT/src/SP -I/projects/NT_Morph/moris/projects/FEM/INT/src/
             IWG -I/projects/NT_Morph/moris/projects/FEM/INT/src/IQI -I/project
             s/NT_Morph/moris/projects/FEM/INT/src/MEA -I/projects/NT_Morph/mor
             is/projects/MTK/src -I/projects/NT_Morph/moris/projects/MTK/src/IP
              -I/projects/NT_Morph/moris/projects/MTK/src/IG -I/projects/NT_Mor
             ph/moris/projects/MTK/src/stk_impl -I/projects/NT_Morph/moris/proj
             ects/HMR/src -I/projects/NT_Morph/moris/projects/ALG/src -I/projec
             ts/NT_Morph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/
             projects/SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA/s
             rc -I/projects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/project
             s/NT_Morph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris/p
             rojects/SOL/TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/sr
             c -I/projects/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_M
             orph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/moris/project
             s/TOL/src -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdw
             g35yewkyx2gax2/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4
             hrtrzmaodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4
             bly7s7jgebkmcnrockhduhl4djq/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyie
             qhbyhfb/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwa
             hsdi3wpz6lqujwib/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd
             5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgb
             m3h2vwns7ftoq5argbyfgcgkiohu/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-n
             etcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -gg
             db -DMORIS_HAVE_PARALLEL  -std=c++17 -m64 -fextended-identifiers -
             rdynamic -fPIC -g -march=skylake-avx512 -mtune=skylake-avx512 -MD 
             -MT projects/FEM/INT/test/CMakeFiles/INT-test.dir/UT_FEM_IWG_Compr
             essible_NS_Velocity_Bulk.cpp.o -MF CMakeFiles/INT-test.dir/UT_FEM_
             IWG_Compressible_NS_Velocity_Bulk.cpp.o.d -o CMakeFiles/INT-test.d
             ir/UT_FEM_IWG_Compressible_NS_Velocity_Bulk.cpp.o -c /projects/NT_
             Morph/moris/projects/FEM/INT/test/UT_FEM_IWG_Compressible_NS_Veloc
             ity_Bulk.cpp
     3233    [ 78%] Building CXX object projects/XTK/src/CMakeFiles/XTK-lib.dir
             /cl_XTK_Cut_Integration_Mesh.cpp.o
     3234    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/XTK/src &
             & mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_NO
             _LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESYS
             TEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOOS
             T_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOST
             _SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -DB
             OOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -DF
             77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PARA
             LLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DUS
             E_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/proje
             cts/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/include -I/
             projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_Morph/
             moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/projects/MRS
             /CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/projec
             ts/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/moris/
             projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/include -
             I/projects/NT_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morp
             h/moris/projects/GEN/src/ADV/fields -I/projects/NT_Morph/moris/pro
             jects/GEN/src/PDV -I/projects/NT_Morph/moris/projects/WRK/src -I/p
             rojects/NT_Morph/moris/projects/XTK/src -I/projects/NT_Morph/moris
             /projects/GEN/src -I/projects/NT_Morph/moris/projects/GEN/src/ADV/
             ADV/fields -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fie
             lds/PDV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields
             /PDV/geometry -I/projects/NT_Morph/moris/projects/COM/src -I/proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/proj
             ects/NT_Morph/moris/projects/LINALG/src -I/projects/NT_Morph/moris
             /projects/LINALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphy
             t2qnuecjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibr
             uryos4hrtrzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s
             7jgebkmcnrockhduhl4djq/lib -I/projects/NT_Morph/moris/spack-build-
             qmq4xef/generated -I/projects/NT_Morph/moris/projects/PRM/src -I/p
             rojects/NT_Morph/moris/projects/PRM/ENM/src -I/projects/NT_Morph/m
             oris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/projects/MTK/
             src -I/projects/NT_Morph/moris/projects/MTK/src/IP -I/projects/NT_
             Morph/moris/projects/MTK/src/IG -I/projects/NT_Morph/moris/project
             s/MTK/src/stk_impl -I/projects/NT_Morph/moris/projects/HMR/src -I/
             projects/NT_Morph/moris/projects/ALG/src -I/projects/NT_Morph/mori
             s/projects/TOL/src -I/projects/NT_Morph/moris/projects/SOL/NLA/src
              -I/projects/NT_Morph/moris/projects/SOL/DLA/src -I/projects/NT_Mo
             rph/moris/projects/SOL/SOL_CORE/src -I/projects/NT_Morph/moris/pro
             jects/FEM/MSI/src -I/projects/NT_Morph/moris/projects/FEM/INT/src 
             -I/projects/NT_Morph/moris/projects/FEM/INT/src/CORE -I/projects/N
             T_Morph/moris/projects/FEM/INT/src/ELEM -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/IP -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/MM -I/projects/NT_Morph/moris/projects/FEM/INT/src/CM -I/pr
             ojects/NT_Morph/moris/projects/FEM/INT/src/SP -I/projects/NT_Morph
             /moris/projects/FEM/INT/src/IWG -I/projects/NT_Morph/moris/project
             s/FEM/INT/src/IQI -I/projects/NT_Morph/moris/projects/FEM/INT/src/
             MEA -I/projects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT
             _Morph/moris/projects/SOL/TSA/src -I/projects/NT_Morph/moris/proje
             cts/FEM/MDL/src -I/projects/NT_Morph/moris/projects/GEN/SDF/src -i
             system /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2ga
             x2/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffd
             bhec4o6k/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkm
             cnrockhduhl4djq/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfw
             baidzvmskgbm4pjgjutbe2ikk/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-s
             y65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openbla
             s-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqu
             jwib/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efs
             lhyoqwg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7fto
             q5argbyfgcgkiohu/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3
             -msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-
             4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_H
             AVE_PARALLEL  -std=c++17 -m64 -fextended-identifiers -rdynamic -fP
             IC -g -march=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects
             /XTK/src/CMakeFiles/XTK-lib.dir/cl_XTK_Cut_Integration_Mesh.cpp.o 
             -MF CMakeFiles/XTK-lib.dir/cl_XTK_Cut_Integration_Mesh.cpp.o.d -o 
             CMakeFiles/XTK-lib.dir/cl_XTK_Cut_Integration_Mesh.cpp.o -c /proje
             cts/NT_Morph/moris/projects/XTK/src/cl_XTK_Cut_Integration_Mesh.cp
             p
     3235    [ 78%] Building CXX object projects/FEM/INT/test/CMakeFiles/INT-te
             st.dir/UT_FEM_IWG_Compressible_NS_Velocity_Bulk_Analytical.cpp.o
     3236    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/FEM/INT/t
             est && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOM
             IC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FI
             LESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -
             DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_
             LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -D
             BOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LIN
             K -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LI
             B -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE
             _PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA
              -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/
             projects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/includ
             e -I/projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_M
             orph/moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/project
             s/MRS/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/p
             rojects/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/m
             oris/projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/LINA
             LG/src -I/projects/NT_Morph/moris/projects/LINALG/src/Arma_Impl -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/inclu
             de -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/pr
             ojects/NT_Morph/moris/spack-build-qmq4xef/generated -I/projects/NT
             _Morph/moris/projects/COM/src -I/projects/NT_Morph/moris/projects/
             PRM/src -I/projects/NT_Morph/moris/projects/PRM/ENM/src -I/project
             s/NT_Morph/moris/projects/FEM/INT/src -I/projects/NT_Morph/moris/p
             rojects/FEM/INT/src/CORE -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/ELEM -I/projects/NT_Morph/moris/projects/FEM/INT/src/IP -I/
             projects/NT_Morph/moris/projects/FEM/INT/src/MM -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src/CM -I/projects/NT_Morph/moris/projec
             ts/FEM/INT/src/SP -I/projects/NT_Morph/moris/projects/FEM/INT/src/
             IWG -I/projects/NT_Morph/moris/projects/FEM/INT/src/IQI -I/project
             s/NT_Morph/moris/projects/FEM/INT/src/MEA -I/projects/NT_Morph/mor
             is/projects/MTK/src -I/projects/NT_Morph/moris/projects/MTK/src/IP
              -I/projects/NT_Morph/moris/projects/MTK/src/IG -I/projects/NT_Mor
             ph/moris/projects/MTK/src/stk_impl -I/projects/NT_Morph/moris/proj
             ects/HMR/src -I/projects/NT_Morph/moris/projects/ALG/src -I/projec
             ts/NT_Morph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/
             projects/SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA/s
             rc -I/projects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/project
             s/NT_Morph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris/p
             rojects/SOL/TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/sr
             c -I/projects/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_M
             orph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/moris/project
             s/TOL/src -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdw
             g35yewkyx2gax2/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4
             hrtrzmaodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4
             bly7s7jgebkmcnrockhduhl4djq/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyie
             qhbyhfb/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwa
             hsdi3wpz6lqujwib/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd
             5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgb
             m3h2vwns7ftoq5argbyfgcgkiohu/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-n
             etcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -gg
             db -DMORIS_HAVE_PARALLEL  -std=c++17 -m64 -fextended-identifiers -
             rdynamic -fPIC -g -march=skylake-avx512 -mtune=skylake-avx512 -MD 
             -MT projects/FEM/INT/test/CMakeFiles/INT-test.dir/UT_FEM_IWG_Compr
             essible_NS_Velocity_Bulk_Analytical.cpp.o -MF CMakeFiles/INT-test.
             dir/UT_FEM_IWG_Compressible_NS_Velocity_Bulk_Analytical.cpp.o.d -o
              CMakeFiles/INT-test.dir/UT_FEM_IWG_Compressible_NS_Velocity_Bulk_
             Analytical.cpp.o -c /projects/NT_Morph/moris/projects/FEM/INT/test
             /UT_FEM_IWG_Compressible_NS_Velocity_Bulk_Analytical.cpp
     3237    make[2]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
  >> 3238    make[1]: *** [CMakeFiles/Makefile2:3577: projects/GEN/test/CMakeFi
             les/GEN-test.dir/all] Error 2
     3239    make[1]: *** Waiting for unfinished jobs....
     3240    [ 78%] Building CXX object projects/FEM/INT/test/CMakeFiles/INT-te
             st.dir/UT_FEM_IWG_Compressible_NS_Temperature_Bulk.cpp.o
     3241    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/FEM/INT/t
             est && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOM
             IC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FI
             LESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -
             DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_
             LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -D
             BOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LIN
             K -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LI
             B -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE
             _PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA
              -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/
             projects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/includ
             e -I/projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_M
             orph/moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/project
             s/MRS/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/p
             rojects/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/m
             oris/projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/LINA
             LG/src -I/projects/NT_Morph/moris/projects/LINALG/src/Arma_Impl -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/inclu
             de -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/pr
             ojects/NT_Morph/moris/spack-build-qmq4xef/generated -I/projects/NT
             _Morph/moris/projects/COM/src -I/projects/NT_Morph/moris/projects/
             PRM/src -I/projects/NT_Morph/moris/projects/PRM/ENM/src -I/project
             s/NT_Morph/moris/projects/FEM/INT/src -I/projects/NT_Morph/moris/p
             rojects/FEM/INT/src/CORE -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/ELEM -I/projects/NT_Morph/moris/projects/FEM/INT/src/IP -I/
             projects/NT_Morph/moris/projects/FEM/INT/src/MM -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src/CM -I/projects/NT_Morph/moris/projec
             ts/FEM/INT/src/SP -I/projects/NT_Morph/moris/projects/FEM/INT/src/
             IWG -I/projects/NT_Morph/moris/projects/FEM/INT/src/IQI -I/project
             s/NT_Morph/moris/projects/FEM/INT/src/MEA -I/projects/NT_Morph/mor
             is/projects/MTK/src -I/projects/NT_Morph/moris/projects/MTK/src/IP
              -I/projects/NT_Morph/moris/projects/MTK/src/IG -I/projects/NT_Mor
             ph/moris/projects/MTK/src/stk_impl -I/projects/NT_Morph/moris/proj
             ects/HMR/src -I/projects/NT_Morph/moris/projects/ALG/src -I/projec
             ts/NT_Morph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/
             projects/SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA/s
             rc -I/projects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/project
             s/NT_Morph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris/p
             rojects/SOL/TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/sr
             c -I/projects/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_M
             orph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/moris/project
             s/TOL/src -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdw
             g35yewkyx2gax2/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4
             hrtrzmaodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4
             bly7s7jgebkmcnrockhduhl4djq/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyie
             qhbyhfb/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwa
             hsdi3wpz6lqujwib/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd
             5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgb
             m3h2vwns7ftoq5argbyfgcgkiohu/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-n
             etcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -gg
             db -DMORIS_HAVE_PARALLEL  -std=c++17 -m64 -fextended-identifiers -
             rdynamic -fPIC -g -march=skylake-avx512 -mtune=skylake-avx512 -MD 
             -MT projects/FEM/INT/test/CMakeFiles/INT-test.dir/UT_FEM_IWG_Compr
             essible_NS_Temperature_Bulk.cpp.o -MF CMakeFiles/INT-test.dir/UT_F
             EM_IWG_Compressible_NS_Temperature_Bulk.cpp.o.d -o CMakeFiles/INT-
             test.dir/UT_FEM_IWG_Compressible_NS_Temperature_Bulk.cpp.o -c /pro
             jects/NT_Morph/moris/projects/FEM/INT/test/UT_FEM_IWG_Compressible
             _NS_Temperature_Bulk.cpp
     3242    [ 78%] Building CXX object projects/FEM/INT/test/CMakeFiles/INT-te
             st.dir/UT_FEM_IWG_Compressible_NS_Temperature_Bulk_Analytical.cpp.
             o
     3243    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/FEM/INT/t
             est && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOM
             IC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FI
             LESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -
             DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_
             LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -D
             BOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LIN
             K -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LI
             B -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE
             _PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA
              -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/
             projects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/includ
             e -I/projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_M
             orph/moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/project
             s/MRS/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/p
             rojects/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/m
             oris/projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/LINA
             LG/src -I/projects/NT_Morph/moris/projects/LINALG/src/Arma_Impl -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/inclu
             de -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/pr
             ojects/NT_Morph/moris/spack-build-qmq4xef/generated -I/projects/NT
             _Morph/moris/projects/COM/src -I/projects/NT_Morph/moris/projects/
             PRM/src -I/projects/NT_Morph/moris/projects/PRM/ENM/src -I/project
             s/NT_Morph/moris/projects/FEM/INT/src -I/projects/NT_Morph/moris/p
             rojects/FEM/INT/src/CORE -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/ELEM -I/projects/NT_Morph/moris/projects/FEM/INT/src/IP -I/
             projects/NT_Morph/moris/projects/FEM/INT/src/MM -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src/CM -I/projects/NT_Morph/moris/projec
             ts/FEM/INT/src/SP -I/projects/NT_Morph/moris/projects/FEM/INT/src/
             IWG -I/projects/NT_Morph/moris/projects/FEM/INT/src/IQI -I/project
             s/NT_Morph/moris/projects/FEM/INT/src/MEA -I/projects/NT_Morph/mor
             is/projects/MTK/src -I/projects/NT_Morph/moris/projects/MTK/src/IP
              -I/projects/NT_Morph/moris/projects/MTK/src/IG -I/projects/NT_Mor
             ph/moris/projects/MTK/src/stk_impl -I/projects/NT_Morph/moris/proj
             ects/HMR/src -I/projects/NT_Morph/moris/projects/ALG/src -I/projec
             ts/NT_Morph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/
             projects/SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA/s
             rc -I/projects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/project
             s/NT_Morph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris/p
             rojects/SOL/TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/sr
             c -I/projects/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_M
             orph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/moris/project
             s/TOL/src -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdw
             g35yewkyx2gax2/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4
             hrtrzmaodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4
             bly7s7jgebkmcnrockhduhl4djq/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/h
             wloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyie
             qhbyhfb/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwa
             hsdi3wpz6lqujwib/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd
             5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgb
             m3h2vwns7ftoq5argbyfgcgkiohu/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-n
             etcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -gg
             db -DMORIS_HAVE_PARALLEL  -std=c++17 -m64 -fextended-identifiers -
             rdynamic -fPIC -g -march=skylake-avx512 -mtune=skylake-avx512 -MD 
             -MT projects/FEM/INT/test/CMakeFiles/INT-test.dir/UT_FEM_IWG_Compr
             essible_NS_Temperature_Bulk_Analytical.cpp.o -MF CMakeFiles/INT-te
             st.dir/UT_FEM_IWG_Compressible_NS_Temperature_Bulk_Analytical.cpp.
             o.d -o CMakeFiles/INT-test.dir/UT_FEM_IWG_Compressible_NS_Temperat
             ure_Bulk_Analytical.cpp.o -c /projects/NT_Morph/moris/projects/FEM
             /INT/test/UT_FEM_IWG_Compressible_NS_Temperature_Bulk_Analytical.c
             pp
     3244    [ 78%] Building CXX object projects/FEM/INT/test/CMakeFiles/INT-te
             st.dir/UT_FEM_IWG_Compressible_NS_Advective_Momentum_Boundary.cpp.
             o

     ...

     3351    /usr/bin/gcc-ranlib-11 lib/libXTK.a
     3352    make[2]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
     3353    [ 82%] Built target XTK-lib
     3354    make[2]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
     3355    [ 82%] Built target INT-test
     3356    make[1]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
  >> 3357    make: *** [Makefile:149: all] Error 2

See build log for details:
  /projects/NT_Morph/moris/spack-build-out.txt

==> Error: moris-main-qmq4xefuul3kteegdbobcjb3m4zhens5: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view
Building MORIS version of Plato!
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [6/79]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.94s.  Configure: 8.18s.  Build: 6.80s.  Install: 0.18s.  Post-install: 0.08s.  Total: 16.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-yp7lguprymvy7wa53j5q2o6kcglgcjdr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [19/79]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 1.00s.  Autoreconf: 0.00s.  Configure: 7.20s.  Build: 12.78s.  Install: 0.98s.  Post-install: 0.09s.  Total: 22.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [20/79]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 6.70s.  Build: 0.74s.  Install: 0.35s.  Post-install: 0.05s.  Total: 8.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [21/79]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.50s.  Autoreconf: 0.00s.  Configure: 9.12s.  Build: 1.26s.  Install: 0.45s.  Post-install: 0.07s.  Total: 12.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [22/79]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 1.19s.  Autoreconf: 0.00s.  Configure: 27.54s.  Build: 0.87s.  Install: 0.68s.  Post-install: 0.07s.  Total: 30.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-jhtd3rh56etypwwcq5xelrn5pqdaerid
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
==> Installing libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o [31/79]
==> No binary for libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 10.28s.  Build: 1.32s.  Install: 0.54s.  Post-install: 0.09s.  Total: 12.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
==> Installing Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm [34/79]
==> No binary for Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm
  Stage: 1.39s.  Autoreconf: 0.54s.  Configure: 7.13s.  Build: 13.78s.  Install: 0.24s.  Post-install: 0.09s.  Total: 23.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
==> Installing swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh [40/79]
==> No binary for swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 12.70s.  Build: 4.18s.  Install: 7.77s.  Post-install: 0.17s.  Total: 25.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
==> Installing expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc [41/79]
==> No binary for expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 9.06s.  Build: 4.94s.  Install: 0.50s.  Post-install: 0.05s.  Total: 14.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
==> Installing sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7 [42/79]
==> No binary for sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 6.41s.  Build: 1m 0.51s.  Install: 0.36s.  Post-install: 0.08s.  Total: 1m 8.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp [44/79]
==> No binary for ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 14.16s.  Build: 1m 46.79s.  Install: 1.03s.  Post-install: 0.07s.  Total: 2m 2.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
==> Installing googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi [52/79]
==> No binary for googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi
  Stage: 0.54s.  Cmake: 1.34s.  Build: 8.67s.  Install: 0.16s.  Post-install: 0.06s.  Total: 10.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi
==> Installing python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr [53/79]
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
  Stage: 1.43s.  Configure: 1m 2.80s.  Build: 19.14s.  Install: 10.37s.  Post-install: 1.48s.  Total: 1m 35.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
==> Installing py-pip-23.1.2-ypzu7jvg34oyf6dyp27thdf3jru47lhx [55/79]
==> No binary for py-pip-23.1.2-ypzu7jvg34oyf6dyp27thdf3jru47lhx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-ypzu7jvg34oyf6dyp27thdf3jru47lhx
  Stage: 0.30s.  Install: 2.26s.  Post-install: 0.23s.  Total: 2.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-ypzu7jvg34oyf6dyp27thdf3jru47lhx
==> Installing esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj [56/79]
==> No binary for esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj
  Stage: 12.10s.  Install: 0.44s.  Post-install: 0.98s.  Total: 13.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj
==> Installing ninja-1.11.1-2oz6cuvdd7iwv3pjjosfjtmouottot3z [57/79]
==> No binary for ninja-1.11.1-2oz6cuvdd7iwv3pjjosfjtmouottot3z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-2oz6cuvdd7iwv3pjjosfjtmouottot3z
  Stage: 0.45s.  Configure: 19.88s.  Install: 0.01s.  Post-install: 0.07s.  Total: 20.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-2oz6cuvdd7iwv3pjjosfjtmouottot3z
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
==> Installing py-setuptools-68.0.0-natsos5hip6azzrjsricdmt7txbq7d5a [59/79]
==> No binary for py-setuptools-68.0.0-natsos5hip6azzrjsricdmt7txbq7d5a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-natsos5hip6azzrjsricdmt7txbq7d5a
  Stage: 0.47s.  Install: 0.85s.  Post-install: 0.13s.  Total: 1.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-natsos5hip6azzrjsricdmt7txbq7d5a
==> Installing py-wheel-0.41.2-zvqsfwgwqkhnlfs3b2durooassvfxbn5 [60/79]
==> No binary for py-wheel-0.41.2-zvqsfwgwqkhnlfs3b2durooassvfxbn5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-zvqsfwgwqkhnlfs3b2durooassvfxbn5
  Stage: 0.37s.  Install: 0.51s.  Post-install: 0.07s.  Total: 1.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-zvqsfwgwqkhnlfs3b2durooassvfxbn5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj
==> Installing py-cython-3.0.8-nu273ewpdlo773zhpb7xfebaifkhj2ta [62/79]
==> No binary for py-cython-3.0.8-nu273ewpdlo773zhpb7xfebaifkhj2ta found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-nu273ewpdlo773zhpb7xfebaifkhj2ta
  Stage: 1.03s.  Install: 2m 35.68s.  Post-install: 0.17s.  Total: 2m 36.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-nu273ewpdlo773zhpb7xfebaifkhj2ta
==> Installing py-flit-core-3.9.0-svqsqvjomy5pi4xcbcrz57jvhefect5d [63/79]
==> No binary for py-flit-core-3.9.0-svqsqvjomy5pi4xcbcrz57jvhefect5d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-svqsqvjomy5pi4xcbcrz57jvhefect5d
  Stage: 0.60s.  Install: 0.68s.  Post-install: 0.08s.  Total: 1.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-svqsqvjomy5pi4xcbcrz57jvhefect5d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib
==> Installing py-packaging-23.1-wi7oy3cithb7gxbijhu6rduskbxn6rem [68/79]
==> No binary for py-packaging-23.1-wi7oy3cithb7gxbijhu6rduskbxn6rem found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-wi7oy3cithb7gxbijhu6rduskbxn6rem
  Stage: 0.44s.  Install: 0.64s.  Post-install: 0.06s.  Total: 1.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-wi7oy3cithb7gxbijhu6rduskbxn6rem
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2
==> Installing py-pyproject-metadata-0.7.1-oe3fcme443sjpzgo4dy4pxps7wtak3p5 [74/79]
==> No binary for py-pyproject-metadata-0.7.1-oe3fcme443sjpzgo4dy4pxps7wtak3p5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-oe3fcme443sjpzgo4dy4pxps7wtak3p5
  Stage: 0.57s.  Install: 0.78s.  Post-install: 0.06s.  Total: 1.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-oe3fcme443sjpzgo4dy4pxps7wtak3p5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk
==> Installing py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s [76/79]
==> No binary for py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.3.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s
  Stage: 1.18s.  Install: 51.37s.  Post-install: 0.33s.  Total: 52.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s
==> Installing moris-main-qmq4xefuul3kteegdbobcjb3m4zhens5 [77/79]
==> No binary for moris-main-qmq4xefuul3kteegdbobcjb3m4zhens5 found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

5 errors found in build log:
     1373    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/FEM/VIS/t
             est && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOM
             IC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FI
             LESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -
             DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_
             LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -D
             BOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LIN
             K -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LI
             B -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE
             _PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA
              -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/
             projects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/includ
             e -I/projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_M
             orph/moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/project
             s/MRS/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/p
             rojects/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/m
             oris/projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/XTK/
             src/assert -I/projects/NT_Morph/moris/projects/XTK/src/containers 
             -I/projects/NT_Morph/moris/projects/XTK/src/core -I/projects/NT_Mo
             rph/moris/projects/XTK/src/geomeng -I/projects/NT_Morph/moris/proj
             ects/XTK/src/geometry -I/projects/NT_Morph/moris/projects/XTK/src/
             ios -I/projects/NT_Morph/moris/projects/XTK/src/linalg -I/projects
             /NT_Morph/moris/projects/XTK/src/mesh -I/projects/NT_Morph/moris/p
             rojects/XTK/src/tools -I/projects/NT_Morph/moris/projects/XTK/src/
             topology -I/projects/NT_Morph/moris/projects/XTK/src/xtk -I/projec
             ts/NT_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morph/moris/
             projects/GEN/src/ADV/fields -I/projects/NT_Morph/moris/projects/GE
             N/src/PDV -I/projects/NT_Morph/moris/projects/WRK/src -I/projects/
             NT_Morph/moris/projects/LINALG/src -I/projects/NT_Morph/moris/proj
             ects/LINALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnu
             ecjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos
             4hrtrzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgeb
             kmcnrockhduhl4djq/lib -I/projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou
             6s2mob77732vqj/include -I/projects/NT_Morph/moris/spack-build-qmq4
             xef/generated -I/projects/NT_Morph/moris/projects/COM/src -I/proje
             cts/NT_Morph/moris/projects/PRM/src -I/projects/NT_Morph/moris/pro
             jects/PRM/ENM/src -I/projects/NT_Morph/moris/projects/ALG/src -I/p
             rojects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/m
             oris/projects/HMR/src -I/projects/NT_Morph/moris/projects/MTK/src 
             -I/projects/NT_Morph/moris/projects/MTK/src/IP -I/projects/NT_Morp
             h/moris/projects/MTK/src/IG -I/projects/NT_Morph/moris/projects/MT
             K/src/stk_impl -I/projects/NT_Morph/moris/projects/TOL/src -I/proj
             ects/NT_Morph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/mori
             s/projects/SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA
             /src -I/projects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/proje
             cts/NT_Morph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris
             /projects/FEM/INT/src -I/projects/NT_Morph/moris/projects/FEM/INT/
             src/CORE -I/projects/NT_Morph/moris/projects/FEM/INT/src/ELEM -I/p
             rojects/NT_Morph/moris/projects/FEM/INT/src/IP -I/projects/NT_Morp
             h/moris/projects/FEM/INT/src/MM -I/projects/NT_Morph/moris/project
             s/FEM/INT/src/CM -I/projects/NT_Morph/moris/projects/FEM/INT/src/S
             P -I/projects/NT_Morph/moris/projects/FEM/INT/src/IWG -I/projects/
             NT_Morph/moris/projects/FEM/INT/src/IQI -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/MEA -I/projects/NT_Morph/moris/projects/SOL/
             TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/src -I/project
             s/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_Morph/moris/p
             rojects/XTK/src -I/projects/NT_Morph/moris/projects/GEN/src -I/pro
             jects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields -I/projects/N
             T_Morph/moris/projects/GEN/src/ADV/ADV/fields/PDV -I/projects/NT_M
             orph/moris/projects/GEN/src/ADV/ADV/fields/PDV/geometry -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/inclu
             de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
             /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhd
             uhl4djq/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvms
             kgbm4pjgjutbe2ikk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmv
             egfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26
             -pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis
             -5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyf
             gcgkiohu/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynya
             rmhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3
             ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARA
             LLEL  -std=c++17 -m64 -fextended-identifiers -rdynamic -fPIC -g -m
             arch=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects/FEM/VIS
             /test/CMakeFiles/VIS-test.dir/UT_VIS_Visualization_Mesh.cpp.o -MF 
             CMakeFiles/VIS-test.dir/UT_VIS_Visualization_Mesh.cpp.o.d -o CMake
             Files/VIS-test.dir/UT_VIS_Visualization_Mesh.cpp.o -c /projects/NT
             _Morph/moris/projects/FEM/VIS/test/UT_VIS_Visualization_Mesh.cpp
     1374    [ 83%] Building CXX object projects/FEM/MDL/test/CMakeFiles/MDL-te
             st.dir/cl_MDL_DiffusionElement_Cut_Mesh.cpp.o
     1375    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/FEM/MDL/t
             est && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOM
             IC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FI
             LESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -
             DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_
             LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -D
             BOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LIN
             K -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LI
             B -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE
             _PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA
              -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/
             projects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/includ
             e -I/projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_M
             orph/moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/project
             s/MRS/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/p
             rojects/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/m
             oris/projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/FEM/
             MDL/test/DLA_Test_Proxys -I/projects/NT_Morph/moris/projects/GEN/s
             rc/ADV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/fields -I/p
             rojects/NT_Morph/moris/projects/GEN/src/PDV -I/projects/NT_Morph/m
             oris/projects/WRK/src -I/projects/NT_Morph/moris/projects/LINALG/s
             rc -I/projects/NT_Morph/moris/projects/LINALG/src/Arma_Impl -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/include -
             I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/projec
             ts/NT_Morph/moris/spack-build-qmq4xef/generated -I/projects/NT_Mor
             ph/moris/projects/COM/src -I/projects/NT_Morph/moris/projects/PRM/
             src -I/projects/NT_Morph/moris/projects/PRM/ENM/src -I/projects/NT
             _Morph/moris/projects/MTK/src -I/projects/NT_Morph/moris/projects/
             MTK/src/IP -I/projects/NT_Morph/moris/projects/MTK/src/IG -I/proje
             cts/NT_Morph/moris/projects/MTK/src/stk_impl -I/projects/NT_Morph/
             moris/projects/HMR/src -I/projects/NT_Morph/moris/projects/ALG/src
              -I/projects/NT_Morph/moris/projects/MTK/MAP/src -I/projects/NT_Mo
             rph/moris/projects/SOL/NLA/src -I/projects/NT_Morph/moris/projects
             /SOL/DLA/src -I/projects/NT_Morph/moris/projects/SOL/SOL_CORE/src 
             -I/projects/NT_Morph/moris/projects/FEM/MSI/src -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src -I/projects/NT_Morph/moris/projects/
             FEM/INT/src/CORE -I/projects/NT_Morph/moris/projects/FEM/INT/src/E
             LEM -I/projects/NT_Morph/moris/projects/FEM/INT/src/IP -I/projects
             /NT_Morph/moris/projects/FEM/INT/src/MM -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/CM -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/SP -I/projects/NT_Morph/moris/projects/FEM/INT/src/IWG -I/p
             rojects/NT_Morph/moris/projects/FEM/INT/src/IQI -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src/MEA -I/projects/NT_Morph/moris/proje
             cts/FEM/VIS/src -I/projects/NT_Morph/moris/projects/SOL/TSA/src -I
             /projects/NT_Morph/moris/projects/FEM/MDL/src -I/projects/NT_Morph
             /moris/projects/GEN/SDF/src -I/projects/NT_Morph/moris/projects/TO
             L/src -I/projects/NT_Morph/moris/projects/XTK/src -I/projects/NT_M
             orph/moris/projects/GEN/src -I/projects/NT_Morph/moris/projects/GE
             N/src/ADV/ADV/fields -I/projects/NT_Morph/moris/projects/GEN/src/A
             DV/ADV/fields/PDV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/
             ADV/fields/PDV/geometry -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcy
             lmyjs5mvqwsqdwg35yewkyx2gax2/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.
             2-ux5ibruryos4hrtrzmaodffdbhec4o6k/include -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boos
             t-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpi
             q/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x5
             3idpxd3/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxs
             i7kwes4lacpyieqhbyhfb/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-ts
             xu254qk462jcwahsdi3wpz6lqujwib/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3
             -pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcd
             f-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/i
             nclude -g3 -ggdb -DMORIS_HAVE_PARALLEL  -std=c++17 -m64 -fextended
             -identifiers -rdynamic -fPIC -g -march=skylake-avx512 -mtune=skyla
             ke-avx512 -MD -MT projects/FEM/MDL/test/CMakeFiles/MDL-test.dir/cl
             _MDL_DiffusionElement_Cut_Mesh.cpp.o -MF CMakeFiles/MDL-test.dir/c
             l_MDL_DiffusionElement_Cut_Mesh.cpp.o.d -o CMakeFiles/MDL-test.dir
             /cl_MDL_DiffusionElement_Cut_Mesh.cpp.o -c /projects/NT_Morph/mori
             s/projects/FEM/MDL/test/cl_MDL_DiffusionElement_Cut_Mesh.cpp
     1376    [ 83%] Building CXX object projects/FEM/VIS/test/CMakeFiles/VIS-te
             st.dir/UT_VIS_Output_Manager.cpp.o
     1377    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/FEM/VIS/t
             est && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOM
             IC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FI
             LESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -
             DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_
             LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -D
             BOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LIN
             K -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LI
             B -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE
             _PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA
              -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/
             projects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/includ
             e -I/projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_M
             orph/moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/project
             s/MRS/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/p
             rojects/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/m
             oris/projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/XTK/
             src/assert -I/projects/NT_Morph/moris/projects/XTK/src/containers 
             -I/projects/NT_Morph/moris/projects/XTK/src/core -I/projects/NT_Mo
             rph/moris/projects/XTK/src/geomeng -I/projects/NT_Morph/moris/proj
             ects/XTK/src/geometry -I/projects/NT_Morph/moris/projects/XTK/src/
             ios -I/projects/NT_Morph/moris/projects/XTK/src/linalg -I/projects
             /NT_Morph/moris/projects/XTK/src/mesh -I/projects/NT_Morph/moris/p
             rojects/XTK/src/tools -I/projects/NT_Morph/moris/projects/XTK/src/
             topology -I/projects/NT_Morph/moris/projects/XTK/src/xtk -I/projec
             ts/NT_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morph/moris/
             projects/GEN/src/ADV/fields -I/projects/NT_Morph/moris/projects/GE
             N/src/PDV -I/projects/NT_Morph/moris/projects/WRK/src -I/projects/
             NT_Morph/moris/projects/LINALG/src -I/projects/NT_Morph/moris/proj
             ects/LINALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnu
             ecjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos
             4hrtrzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgeb
             kmcnrockhduhl4djq/lib -I/projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou
             6s2mob77732vqj/include -I/projects/NT_Morph/moris/spack-build-qmq4
             xef/generated -I/projects/NT_Morph/moris/projects/COM/src -I/proje
             cts/NT_Morph/moris/projects/PRM/src -I/projects/NT_Morph/moris/pro
             jects/PRM/ENM/src -I/projects/NT_Morph/moris/projects/ALG/src -I/p
             rojects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/m
             oris/projects/HMR/src -I/projects/NT_Morph/moris/projects/MTK/src 
             -I/projects/NT_Morph/moris/projects/MTK/src/IP -I/projects/NT_Morp
             h/moris/projects/MTK/src/IG -I/projects/NT_Morph/moris/projects/MT
             K/src/stk_impl -I/projects/NT_Morph/moris/projects/TOL/src -I/proj
             ects/NT_Morph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/mori
             s/projects/SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA
             /src -I/projects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/proje
             cts/NT_Morph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris
             /projects/FEM/INT/src -I/projects/NT_Morph/moris/projects/FEM/INT/
             src/CORE -I/projects/NT_Morph/moris/projects/FEM/INT/src/ELEM -I/p
             rojects/NT_Morph/moris/projects/FEM/INT/src/IP -I/projects/NT_Morp
             h/moris/projects/FEM/INT/src/MM -I/projects/NT_Morph/moris/project
             s/FEM/INT/src/CM -I/projects/NT_Morph/moris/projects/FEM/INT/src/S
             P -I/projects/NT_Morph/moris/projects/FEM/INT/src/IWG -I/projects/
             NT_Morph/moris/projects/FEM/INT/src/IQI -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/MEA -I/projects/NT_Morph/moris/projects/SOL/
             TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/src -I/project
             s/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_Morph/moris/p
             rojects/XTK/src -I/projects/NT_Morph/moris/projects/GEN/src -I/pro
             jects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields -I/projects/N
             T_Morph/moris/projects/GEN/src/ADV/ADV/fields/PDV -I/projects/NT_M
             orph/moris/projects/GEN/src/ADV/ADV/fields/PDV/geometry -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/inclu
             de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
             /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhd
             uhl4djq/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvms
             kgbm4pjgjutbe2ikk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmv
             egfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26
             -pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis
             -5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyf
             gcgkiohu/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynya
             rmhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3
             ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARA
             LLEL  -std=c++17 -m64 -fextended-identifiers -rdynamic -fPIC -g -m
             arch=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects/FEM/VIS
             /test/CMakeFiles/VIS-test.dir/UT_VIS_Output_Manager.cpp.o -MF CMak
             eFiles/VIS-test.dir/UT_VIS_Output_Manager.cpp.o.d -o CMakeFiles/VI
             S-test.dir/UT_VIS_Output_Manager.cpp.o -c /projects/NT_Morph/moris
             /projects/FEM/VIS/test/UT_VIS_Output_Manager.cpp
     1378    /projects/NT_Morph/moris/projects/GEN/test/ut_GEN_Intersection_Lev
             el_Set.cpp: In function 'void moris::gen::C_A_T_C_H_T_E_S_T_0()':
  >> 1379    /projects/NT_Morph/moris/projects/GEN/test/ut_GEN_Intersection_Lev
             el_Set.cpp:195:38: error: 'isnan' was not declared in this scope; 
             did you mean 'std::isnan'?
     1380      195 |                             if ( not isnan( tLocalCoordina
             te ) )
     1381          |                                      ^~~~~
     1382          |                                      std::isnan
     1383    In file included from /usr/include/c++/11/random:38,
     1384                     from /projects/NT_Morph/moris/include/catch.hpp:4
             597,
     1385                     from /projects/NT_Morph/moris/projects/GEN/test/u
             t_GEN_Intersection_Level_Set.cpp:11:
     1386    /usr/include/c++/11/cmath:632:5: note: 'std::isnan' declared here
     1387      632 |     isnan(_Tp __x)
     1388          |     ^~~~~
  >> 1389    /projects/NT_Morph/moris/projects/GEN/test/ut_GEN_Intersection_Lev
             el_Set.cpp:494:38: error: 'isnan' was not declared in this scope; 
             did you mean 'std::isnan'?
     1390      494 |                             if ( not isnan( tLocalCoordina
             te ) )
     1391          |                                      ^~~~~
     1392          |                                      std::isnan
     1393    In file included from /usr/include/c++/11/random:38,
     1394                     from /projects/NT_Morph/moris/include/catch.hpp:4
             597,
     1395                     from /projects/NT_Morph/moris/projects/GEN/test/u
             t_GEN_Intersection_Level_Set.cpp:11:
     1396    /usr/include/c++/11/cmath:632:5: note: 'std::isnan' declared here
     1397      632 |     isnan(_Tp __x)
     1398          |     ^~~~~
  >> 1399    make[2]: *** [projects/GEN/test/CMakeFiles/GEN-test.dir/build.make
             :135: projects/GEN/test/CMakeFiles/GEN-test.dir/ut_GEN_Intersectio
             n_Level_Set.cpp.o] Error 1
     1400    make[2]: *** Waiting for unfinished jobs....
     1401    [ 83%] Building CXX object projects/WRK/src/CMakeFiles/WRK-lib.dir
             /cl_WRK_DataBase_Performer.cpp.o
     1402    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/WRK/src &
             & mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_NO
             _LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESYS
             TEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOOS
             T_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOST
             _SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -DB
             OOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -DF
             77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PARA
             LLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DUS
             E_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/proje
             cts/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/include -I/
             projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_Morph/
             moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/projects/MRS
             /CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/projec
             ts/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/moris/
             projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/GEN/src/A
             DV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/fields -I/proje
             cts/NT_Morph/moris/projects/GEN/src/PDV -I/projects/NT_Morph/moris
             /projects/WRK/src -I/projects/NT_Morph/moris/projects/LINALG/src -
             I/projects/NT_Morph/moris/projects/LINALG/src/Arma_Impl -I/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/include -I/pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib -I/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/op
             enmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/projects/N
             T_Morph/moris/spack-build-qmq4xef/generated -I/projects/NT_Morph/m
             oris/projects/COM/src -I/projects/NT_Morph/moris/projects/PRM/src 
             -I/projects/NT_Morph/moris/projects/PRM/ENM/src -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src -I/projects/NT_Morph/moris/projects/
             FEM/INT/src/CORE -I/projects/NT_Morph/moris/projects/FEM/INT/src/E
             LEM -I/projects/NT_Morph/moris/projects/FEM/INT/src/IP -I/projects
             /NT_Morph/moris/projects/FEM/INT/src/MM -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/CM -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/SP -I/projects/NT_Morph/moris/projects/FEM/INT/src/IWG -I/p
             rojects/NT_Morph/moris/projects/FEM/INT/src/IQI -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src/MEA -I/projects/NT_Morph/moris/proje
             cts/MTK/src -I/projects/NT_Morph/moris/projects/MTK/src/IP -I/proj
             ects/NT_Morph/moris/projects/MTK/src/IG -I/projects/NT_Morph/moris
             /projects/MTK/src/stk_impl -I/projects/NT_Morph/moris/projects/HMR
             /src -I/projects/NT_Morph/moris/projects/ALG/src -I/projects/NT_Mo
             rph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/projects
             /SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA/src -I/pr
             ojects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/projects/NT_Mor
             ph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris/projects/
             SOL/TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/src -I/pro
             jects/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_Morph/mor
             is/projects/FEM/VIS/src -I/projects/NT_Morph/moris/projects/TOL/sr
             c -I/projects/NT_Morph/moris/projects/XTK/src -I/projects/NT_Morph
             /moris/projects/GEN/src -I/projects/NT_Morph/moris/projects/GEN/sr
             c/ADV/ADV/fields -I/projects/NT_Morph/moris/projects/GEN/src/ADV/A
             DV/fields/PDV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/
             fields/PDV/geometry -I/projects/NT_Morph/moris/projects/OPT/src -I
             /projects/NT_Morph/moris/projects/MIG/src -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/super
             lu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/include -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/include -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2
             ikk/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z
             5fiqc5qpg/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsy
             mn4aufifyhx42nynpiq/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd
             4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-
             5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/include -isystem 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/inclu
             de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26
             l2upqhkklhe/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4
             zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARALLEL  -std=c++
             17 -m64 -fextended-identifiers -rdynamic -fPIC -g -march=skylake-a
             vx512 -mtune=skylake-avx512 -MD -MT projects/WRK/src/CMakeFiles/WR
             K-lib.dir/cl_WRK_DataBase_Performer.cpp.o -MF CMakeFiles/WRK-lib.d
             ir/cl_WRK_DataBase_Performer.cpp.o.d -o CMakeFiles/WRK-lib.dir/cl_
             WRK_DataBase_Performer.cpp.o -c /projects/NT_Morph/moris/projects/
             WRK/src/cl_WRK_DataBase_Performer.cpp
     1403    [ 84%] Building CXX object projects/XTK/test/CMakeFiles/XTK-test.d
             ir/xtk/UT_MTK_Cell_Cluster_XTK_Impl.cpp.o
     1404    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/XTK/test 
             && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_N
             O_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESY
             STEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOO
             ST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB 
             -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOS
             T_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -D
             BOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -D
             F77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PAR
             ALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DU
             SE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/proj
             ects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/include -I
             /projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_Morph
             /moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/projects/MR
             S/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/proje
             cts/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/moris
             /projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/XTK/test
             /../src -I/projects/NT_Morph/moris/projects/XTK/test/../include -I
             /projects/NT_Morph/moris/projects/XTK/src/assert -I/projects/NT_Mo
             rph/moris/projects/XTK/src/containers -I/projects/NT_Morph/moris/p
             rojects/XTK/src/core -I/projects/NT_Morph/moris/projects/XTK/src/i
             os -I/projects/NT_Morph/moris/projects/XTK/src/linalg -I/projects/
             NT_Morph/moris/projects/XTK/src/mesh -I/projects/NT_Morph/moris/pr
             ojects/XTK/src/tools -I/projects/NT_Morph/moris/projects/XTK/src/t
             opology -I/projects/NT_Morph/moris/projects/XTK/src/xtk -I/project
             s/NT_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morph/moris/p
             rojects/GEN/src/ADV/fields -I/projects/NT_Morph/moris/projects/GEN
             /src/PDV -I/projects/NT_Morph/moris/projects/WRK/src -I/projects/N
             T_Morph/moris/projects/LINALG/src -I/projects/NT_Morph/moris/proje
             cts/LINALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnue
             cjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4
             hrtrzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebk
             mcnrockhduhl4djq/lib -I/projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6
             s2mob77732vqj/include -I/projects/NT_Morph/moris/spack-build-qmq4x
             ef/generated -I/projects/NT_Morph/moris/projects/COM/src -I/projec
             ts/NT_Morph/moris/projects/PRM/src -I/projects/NT_Morph/moris/proj
             ects/PRM/ENM/src -I/projects/NT_Morph/moris/projects/ALG/src -I/pr
             ojects/NT_Morph/moris/projects/MTK/src -I/projects/NT_Morph/moris/
             projects/MTK/src/IP -I/projects/NT_Morph/moris/projects/MTK/src/IG
              -I/projects/NT_Morph/moris/projects/MTK/src/stk_impl -I/projects/
             NT_Morph/moris/projects/HMR/src -I/projects/NT_Morph/moris/project
             s/MTK/MAP/src -I/projects/NT_Morph/moris/projects/SOL/NLA/src -I/p
             rojects/NT_Morph/moris/projects/SOL/DLA/src -I/projects/NT_Morph/m
             oris/projects/SOL/SOL_CORE/src -I/projects/NT_Morph/moris/projects
             /FEM/MSI/src -I/projects/NT_Morph/moris/projects/FEM/INT/src -I/pr
             ojects/NT_Morph/moris/projects/FEM/INT/src/CORE -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src/ELEM -I/projects/NT_Morph/moris/proj
             ects/FEM/INT/src/IP -I/projects/NT_Morph/moris/projects/FEM/INT/sr
             c/MM -I/projects/NT_Morph/moris/projects/FEM/INT/src/CM -I/project
             s/NT_Morph/moris/projects/FEM/INT/src/SP -I/projects/NT_Morph/mori
             s/projects/FEM/INT/src/IWG -I/projects/NT_Morph/moris/projects/FEM
             /INT/src/IQI -I/projects/NT_Morph/moris/projects/FEM/INT/src/MEA -
             I/projects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT_Morp
             h/moris/projects/SOL/TSA/src -I/projects/NT_Morph/moris/projects/F
             EM/MDL/src -I/projects/NT_Morph/moris/projects/GEN/SDF/src -I/proj
             ects/NT_Morph/moris/projects/TOL/src -I/projects/NT_Morph/moris/pr
             ojects/XTK/src -I/projects/NT_Morph/moris/projects/GEN/src -I/proj
             ects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields -I/projects/NT
             _Morph/moris/projects/GEN/src/ADV/ADV/fields/PDV -I/projects/NT_Mo
             rph/moris/projects/GEN/src/ADV/ADV/fields/PDV/geometry -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhdu
             hl4djq/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmsk
             gbm4pjgjutbe2ikk/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmve
             gfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-
             pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-
             5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfg
             cgkiohu/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyar
             mhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3u
             jgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARAL
             LEL  -std=c++17 -m64 -fextended-identifiers -rdynamic -fPIC -g -ma
             rch=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects/XTK/test
             /CMakeFiles/XTK-test.dir/xtk/UT_MTK_Cell_Cluster_XTK_Impl.cpp.o -M
             F CMakeFiles/XTK-test.dir/xtk/UT_MTK_Cell_Cluster_XTK_Impl.cpp.o.d
              -o CMakeFiles/XTK-test.dir/xtk/UT_MTK_Cell_Cluster_XTK_Impl.cpp.o
              -c /projects/NT_Morph/moris/projects/XTK/test/xtk/UT_MTK_Cell_Clu
             ster_XTK_Impl.cpp
     1405    [ 85%] Building CXX object projects/WRK/src/CMakeFiles/WRK-lib.dir
             /cl_WRK_Reinitialize_Performer.cpp.o
     1406    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/WRK/src &
             & mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_NO
             _LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESYS
             TEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOOS
             T_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOST
             _SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -DB
             OOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -DF
             77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PARA
             LLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DUS
             E_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/proje
             cts/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/include -I/
             projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_Morph/
             moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/projects/MRS
             /CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/projec
             ts/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/moris/
             projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/GEN/src/A
             DV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/fields -I/proje
             cts/NT_Morph/moris/projects/GEN/src/PDV -I/projects/NT_Morph/moris
             /projects/WRK/src -I/projects/NT_Morph/moris/projects/LINALG/src -
             I/projects/NT_Morph/moris/projects/LINALG/src/Arma_Impl -I/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/include -I/pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib -I/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/op
             enmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include -I/projects/N
             T_Morph/moris/spack-build-qmq4xef/generated -I/projects/NT_Morph/m
             oris/projects/COM/src -I/projects/NT_Morph/moris/projects/PRM/src 
             -I/projects/NT_Morph/moris/projects/PRM/ENM/src -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src -I/projects/NT_Morph/moris/projects/
             FEM/INT/src/CORE -I/projects/NT_Morph/moris/projects/FEM/INT/src/E
             LEM -I/projects/NT_Morph/moris/projects/FEM/INT/src/IP -I/projects
             /NT_Morph/moris/projects/FEM/INT/src/MM -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/CM -I/projects/NT_Morph/moris/projects/FEM/I
             NT/src/SP -I/projects/NT_Morph/moris/projects/FEM/INT/src/IWG -I/p
             rojects/NT_Morph/moris/projects/FEM/INT/src/IQI -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src/MEA -I/projects/NT_Morph/moris/proje
             cts/MTK/src -I/projects/NT_Morph/moris/projects/MTK/src/IP -I/proj
             ects/NT_Morph/moris/projects/MTK/src/IG -I/projects/NT_Morph/moris
             /projects/MTK/src/stk_impl -I/projects/NT_Morph/moris/projects/HMR
             /src -I/projects/NT_Morph/moris/projects/ALG/src -I/projects/NT_Mo
             rph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/projects
             /SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA/src -I/pr
             ojects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/projects/NT_Mor
             ph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris/projects/
             SOL/TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/src -I/pro
             jects/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_Morph/mor
             is/projects/FEM/VIS/src -I/projects/NT_Morph/moris/projects/TOL/sr
             c -I/projects/NT_Morph/moris/projects/XTK/src -I/projects/NT_Morph
             /moris/projects/GEN/src -I/projects/NT_Morph/moris/projects/GEN/sr
             c/ADV/ADV/fields -I/projects/NT_Morph/moris/projects/GEN/src/ADV/A
             DV/fields/PDV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/
             fields/PDV/geometry -I/projects/NT_Morph/moris/projects/OPT/src -I
             /projects/NT_Morph/moris/projects/MIG/src -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/super
             lu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/include -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/include -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2
             ikk/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z
             5fiqc5qpg/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsy
             mn4aufifyhx42nynpiq/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd
             4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-
             5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/include -isystem 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/inclu
             de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26
             l2upqhkklhe/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4
             zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARALLEL  -std=c++
             17 -m64 -fextended-identifiers -rdynamic -fPIC -g -march=skylake-a
             vx512 -mtune=skylake-avx512 -MD -MT projects/WRK/src/CMakeFiles/WR
             K-lib.dir/cl_WRK_Reinitialize_Performer.cpp.o -MF CMakeFiles/WRK-l
             ib.dir/cl_WRK_Reinitialize_Performer.cpp.o.d -o CMakeFiles/WRK-lib
             .dir/cl_WRK_Reinitialize_Performer.cpp.o -c /projects/NT_Morph/mor
             is/projects/WRK/src/cl_WRK_Reinitialize_Performer.cpp
     1407    make[2]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
  >> 1408    make[1]: *** [CMakeFiles/Makefile2:3577: projects/GEN/test/CMakeFi
             les/GEN-test.dir/all] Error 2
     1409    make[1]: *** Waiting for unfinished jobs....
     1410    [ 85%] Building CXX object projects/XTK/test/CMakeFiles/XTK-test.d
             ir/xtk/UT_Snapping.cpp.o
     1411    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/XTK/test 
             && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_N
             O_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESY
             STEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOO
             ST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB 
             -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOS
             T_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -D
             BOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -D
             F77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PAR
             ALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DU
             SE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/proj
             ects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/include -I
             /projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_Morph
             /moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/projects/MR
             S/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/proje
             cts/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/moris
             /projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/XTK/test
             /../src -I/projects/NT_Morph/moris/projects/XTK/test/../include -I
             /projects/NT_Morph/moris/projects/XTK/src/assert -I/projects/NT_Mo
             rph/moris/projects/XTK/src/containers -I/projects/NT_Morph/moris/p
             rojects/XTK/src/core -I/projects/NT_Morph/moris/projects/XTK/src/i
             os -I/projects/NT_Morph/moris/projects/XTK/src/linalg -I/projects/
             NT_Morph/moris/projects/XTK/src/mesh -I/projects/NT_Morph/moris/pr
             ojects/XTK/src/tools -I/projects/NT_Morph/moris/projects/XTK/src/t
             opology -I/projects/NT_Morph/moris/projects/XTK/src/xtk -I/project
             s/NT_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morph/moris/p
             rojects/GEN/src/ADV/fields -I/projects/NT_Morph/moris/projects/GEN
             /src/PDV -I/projects/NT_Morph/moris/projects/WRK/src -I/projects/N
             T_Morph/moris/projects/LINALG/src -I/projects/NT_Morph/moris/proje
             cts/LINALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnue
             cjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4
             hrtrzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebk
             mcnrockhduhl4djq/lib -I/projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6
             s2mob77732vqj/include -I/projects/NT_Morph/moris/spack-build-qmq4x
             ef/generated -I/projects/NT_Morph/moris/projects/COM/src -I/projec
             ts/NT_Morph/moris/projects/PRM/src -I/projects/NT_Morph/moris/proj
             ects/PRM/ENM/src -I/projects/NT_Morph/moris/projects/ALG/src -I/pr
             ojects/NT_Morph/moris/projects/MTK/src -I/projects/NT_Morph/moris/
             projects/MTK/src/IP -I/projects/NT_Morph/moris/projects/MTK/src/IG
              -I/projects/NT_Morph/moris/projects/MTK/src/stk_impl -I/projects/
             NT_Morph/moris/projects/HMR/src -I/projects/NT_Morph/moris/project
             s/MTK/MAP/src -I/projects/NT_Morph/moris/projects/SOL/NLA/src -I/p
             rojects/NT_Morph/moris/projects/SOL/DLA/src -I/projects/NT_Morph/m
             oris/projects/SOL/SOL_CORE/src -I/projects/NT_Morph/moris/projects
             /FEM/MSI/src -I/projects/NT_Morph/moris/projects/FEM/INT/src -I/pr
             ojects/NT_Morph/moris/projects/FEM/INT/src/CORE -I/projects/NT_Mor
             ph/moris/projects/FEM/INT/src/ELEM -I/projects/NT_Morph/moris/proj
             ects/FEM/INT/src/IP -I/projects/NT_Morph/moris/projects/FEM/INT/sr
             c/MM -I/projects/NT_Morph/moris/projects/FEM/INT/src/CM -I/project
             s/NT_Morph/moris/projects/FEM/INT/src/SP -I/projects/NT_Morph/mori
             s/projects/FEM/INT/src/IWG -I/projects/NT_Morph/moris/projects/FEM
             /INT/src/IQI -I/projects/NT_Morph/moris/projects/FEM/INT/src/MEA -
             I/projects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT_Morp
             h/moris/projects/SOL/TSA/src -I/projects/NT_Morph/moris/projects/F
             EM/MDL/src -I/projects/NT_Morph/moris/projects/GEN/SDF/src -I/proj
             ects/NT_Morph/moris/projects/TOL/src -I/projects/NT_Morph/moris/pr
             ojects/XTK/src -I/projects/NT_Morph/moris/projects/GEN/src -I/proj
             ects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields -I/projects/NT
             _Morph/moris/projects/GEN/src/ADV/ADV/fields/PDV -I/projects/NT_Mo
             rph/moris/projects/GEN/src/ADV/ADV/fields/PDV/geometry -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhdu
             hl4djq/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmsk
             gbm4pjgjutbe2ikk/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmve
             gfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-
             pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-
             5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfg
             cgkiohu/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyar
             mhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3u
             jgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARAL
             LEL  -std=c++17 -m64 -fextended-identifiers -rdynamic -fPIC -g -ma
             rch=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects/XTK/test
             /CMakeFiles/XTK-test.dir/xtk/UT_Snapping.cpp.o -MF CMakeFiles/XTK-
             test.dir/xtk/UT_Snapping.cpp.o.d -o CMakeFiles/XTK-test.dir/xtk/UT
             _Snapping.cpp.o -c /projects/NT_Morph/moris/projects/XTK/test/xtk/
             UT_Snapping.cpp
     1412    [ 85%] Building CXX object projects/FEM/VIS/test/CMakeFiles/VIS-te
             st.dir/UT_VIS_Output_Dof.cpp.o
     1413    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/FEM/VIS/t
             est && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOM
             IC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FI
             LESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -
             DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_
             LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -D
             BOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LIN
             K -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LI
             B -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE
             _PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA
              -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/
             projects/NT_Morph/moris/snippets -I/projects/NT_Morph/moris/includ
             e -I/projects/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_M
             orph/moris/projects/MRS/CHR/src -I/projects/NT_Morph/moris/project
             s/MRS/CNT/src -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/p
             rojects/NT_Morph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/m
             oris/projects/MRS/IOS/src -I/projects/NT_Morph/moris/projects/XTK/
             src/assert -I/projects/NT_Morph/moris/projects/XTK/src/containers 
             -I/projects/NT_Morph/moris/projects/XTK/src/core -I/projects/NT_Mo
             rph/moris/projects/XTK/src/geomeng -I/projects/NT_Morph/moris/proj
             ects/XTK/src/geometry -I/projects/NT_Morph/moris/projects/XTK/src/
             ios -I/projects/NT_Morph/moris/projects/XTK/src/linalg -I/projects
             /NT_Morph/moris/projects/XTK/src/mesh -I/projects/NT_Morph/moris/p
             rojects/XTK/src/tools -I/projects/NT_Morph/moris/projects/XTK/src/
             topology -I/projects/NT_Morph/moris/projects/XTK/src/xtk -I/projec
             ts/NT_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morph/moris/
             projects/GEN/src/ADV/fields -I/projects/NT_Morph/moris/projects/GE
             N/src/PDV -I/projects/NT_Morph/moris/projects/WRK/src -I/projects/
             NT_Morph/moris/projects/LINALG/src -I/projects/NT_Morph/moris/proj
             ects/LINALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnu
             ecjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos
             4hrtrzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgeb
             kmcnrockhduhl4djq/lib -I/projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou
             6s2mob77732vqj/include -I/projects/NT_Morph/moris/spack-build-qmq4
             xef/generated -I/projects/NT_Morph/moris/projects/COM/src -I/proje
             cts/NT_Morph/moris/projects/PRM/src -I/projects/NT_Morph/moris/pro
             jects/PRM/ENM/src -I/projects/NT_Morph/moris/projects/ALG/src -I/p
             rojects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/m
             oris/projects/HMR/src -I/projects/NT_Morph/moris/projects/MTK/src 
             -I/projects/NT_Morph/moris/projects/MTK/src/IP -I/projects/NT_Morp
             h/moris/projects/MTK/src/IG -I/projects/NT_Morph/moris/projects/MT
             K/src/stk_impl -I/projects/NT_Morph/moris/projects/TOL/src -I/proj
             ects/NT_Morph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/mori
             s/projects/SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA
             /src -I/projects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/proje
             cts/NT_Morph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris
             /projects/FEM/INT/src -I/projects/NT_Morph/moris/projects/FEM/INT/
             src/CORE -I/projects/NT_Morph/moris/projects/FEM/INT/src/ELEM -I/p
             rojects/NT_Morph/moris/projects/FEM/INT/src/IP -I/projects/NT_Morp
             h/moris/projects/FEM/INT/src/MM -I/projects/NT_Morph/moris/project
             s/FEM/INT/src/CM -I/projects/NT_Morph/moris/projects/FEM/INT/src/S
             P -I/projects/NT_Morph/moris/projects/FEM/INT/src/IWG -I/projects/
             NT_Morph/moris/projects/FEM/INT/src/IQI -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/MEA -I/projects/NT_Morph/moris/projects/SOL/
             TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/src -I/project
             s/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_Morph/moris/p
             rojects/XTK/src -I/projects/NT_Morph/moris/projects/GEN/src -I/pro
             jects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields -I/projects/N
             T_Morph/moris/projects/GEN/src/ADV/ADV/fields/PDV -I/projects/NT_M
             orph/moris/projects/GEN/src/ADV/ADV/fields/PDV/geometry -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/inclu
             de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
             /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhd
             uhl4djq/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvms
             kgbm4pjgjutbe2ikk/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmv
             egfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26
             -pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis
             -5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyf
             gcgkiohu/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynya
             rmhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3
             ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARA
             LLEL  -std=c++17 -m64 -fextended-identifiers -rdynamic -fPIC -g -m
             arch=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects/FEM/VIS
             /test/CMakeFiles/VIS-test.dir/UT_VIS_Output_Dof.cpp.o -MF CMakeFil
             es/VIS-test.dir/UT_VIS_Output_Dof.cpp.o.d -o CMakeFiles/VIS-test.d
             ir/UT_VIS_Output_Dof.cpp.o -c /projects/NT_Morph/moris/projects/FE
             M/VIS/test/UT_VIS_Output_Dof.cpp
     1414    [ 85%] Building CXX object projects/XTK/test/CMakeFiles/XTK-test.d
             ir/xtk/UT_XTK_Child_Mesh_Conform_2D.cpp.o

     ...

     1505    [ 87%] Built target VIS-test
     1506    make[2]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
     1507    [ 87%] Built target MDL-test
     1508    make[2]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
     1509    [ 87%] Built target XTK-test
     1510    make[1]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
  >> 1511    make: *** [Makefile:149: all] Error 2

See build log for details:
  /projects/NT_Morph/moris/spack-build-out.txt

==> Warning: Skipping build of platoengine-develop-hj3oug7xkjcrpamu4lvoct6diwxnf2mh since moris-main-qmq4xefuul3kteegdbobcjb3m4zhens5 failed
==> Installing nlopt-2.7.0-zoo5oj765l5d26uo5544x4k3jmwzmpki [78/79]
==> No binary for nlopt-2.7.0-zoo5oj765l5d26uo5544x4k3jmwzmpki found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-zoo5oj765l5d26uo5544x4k3jmwzmpki
  Stage: 0.57s.  Cmake: 5.77s.  Build: 7.78s.  Install: 0.18s.  Post-install: 0.07s.  Total: 14.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-zoo5oj765l5d26uo5544x4k3jmwzmpki
==> Error: platoengine-develop-hj3oug7xkjcrpamu4lvoct6diwxnf2mh: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-yp7lguprymvy7wa53j5q2o6kcglgcjdr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-73zd2hdw3rt3r5qmvjsaixwdgdioyykh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2arh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-jhtd3rh56etypwwcq5xelrn5pqdaerid
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-nzqpo2yvcb65bh5p5t7iofy2l3qintec
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
==> Installing arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem [54/73]
==> No binary for arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem
  Stage: 3.36s.  Cmake: 0.35s.  Build: 0.06s.  Install: 0.10s.  Post-install: 0.06s.  Total: 4.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-zoo5oj765l5d26uo5544x4k3jmwzmpki
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-untcogvpjfqgm3yzlnujvwemm2crwti5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-hay6u476kqc6zifhpq4wkyrmhtxldihe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk
==> Installing moris-main-qmq4xefuul3kteegdbobcjb3m4zhens5 [70/73]
==> No binary for moris-main-qmq4xefuul3kteegdbobcjb3m4zhens5 found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

5 errors found in build log:
     1461    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/EXA/therm
             al/diffusion/Fickian_Problem && mpic++ -DARMA_NO_DEBUG -DBOOST_ATO
             MIC_DYN_LINK -DBOOST_ATOMIC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST
             _CHRONO_NO_LIB -DBOOST_FILESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_L
             IB -DBOOST_LOG_DYN_LINK -DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_L
             INK -DBOOST_LOG_SETUP_NO_LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOS
             T_SERIALIZATION_NO_LIB -DBOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_L
             IB -DBOOST_THREAD_DYN_LINK -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN
             _LINK -DBOOST_TIMER_NO_LIB -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_H
             AVE_OPENBLAS -DMORIS_HAVE_PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_U
             SE_32BIT -DMORIS_USE_ARMA -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT
             _Morph/moris/projects -I/projects/NT_Morph/moris/snippets -I/proje
             cts/NT_Morph/moris/include -I/projects/NT_Morph/moris/projects/MRS
             /ASR/src -I/projects/NT_Morph/moris/projects/MRS/CHR/src -I/projec
             ts/NT_Morph/moris/projects/MRS/CNT/src -I/projects/NT_Morph/moris/
             projects/MRS/COR/src -I/projects/NT_Morph/moris/projects/MRS/EXC/s
             rc -I/projects/NT_Morph/moris/projects/MRS/IOS/src -I/projects/NT_
             Morph/moris/projects/EXA/thermal/diffusion/Fickian_Problem/../COM/
             src -I/projects/NT_Morph/moris/projects/EXA/thermal/diffusion/Fick
             ian_Problem/../IOS/src -I/projects/NT_Morph/moris/projects/EXA/the
             rmal/diffusion/Fickian_Problem/../WRK/src -I/projects/NT_Morph/mor
             is/projects/EXA/thermal/diffusion/Fickian_Problem/../LINALG/src -I
             /projects/NT_Morph/moris/projects/HMR/src -I/projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0
             -gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.
             3-upphyt2qnuecjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/mo
             ris/projects/LINALG/src -I/projects/NT_Morph/moris/projects/LINALG
             /src/Arma_Impl -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhe
             c4o6k/lib -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732v
             qj/include -I/projects/NT_Morph/moris/spack-build-qmq4xef/generate
             d -I/projects/NT_Morph/moris/projects/COM/src -I/projects/NT_Morph
             /moris/projects/PRM/src -I/projects/NT_Morph/moris/projects/PRM/EN
             M/src -I/projects/NT_Morph/moris/projects/ALG/src -I/projects/NT_M
             orph/moris/projects/MTK/src -I/projects/NT_Morph/moris/projects/MT
             K/src/IP -I/projects/NT_Morph/moris/projects/MTK/src/IG -I/project
             s/NT_Morph/moris/projects/MTK/src/stk_impl -I/projects/NT_Morph/mo
             ris/projects/TOL/src -I/projects/NT_Morph/moris/projects/MTK/MAP/s
             rc -I/projects/NT_Morph/moris/projects/SOL/NLA/src -I/projects/NT_
             Morph/moris/projects/SOL/DLA/src -I/projects/NT_Morph/moris/projec
             ts/SOL/SOL_CORE/src -I/projects/NT_Morph/moris/projects/FEM/MSI/sr
             c -I/projects/NT_Morph/moris/projects/FEM/INT/src -I/projects/NT_M
             orph/moris/projects/FEM/INT/src/CORE -I/projects/NT_Morph/moris/pr
             ojects/FEM/INT/src/ELEM -I/projects/NT_Morph/moris/projects/FEM/IN
             T/src/IP -I/projects/NT_Morph/moris/projects/FEM/INT/src/MM -I/pro
             jects/NT_Morph/moris/projects/FEM/INT/src/CM -I/projects/NT_Morph/
             moris/projects/FEM/INT/src/SP -I/projects/NT_Morph/moris/projects/
             FEM/INT/src/IWG -I/projects/NT_Morph/moris/projects/FEM/INT/src/IQ
             I -I/projects/NT_Morph/moris/projects/FEM/INT/src/MEA -I/projects/
             NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/moris/pro
             jects/SOL/TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/src 
             -I/projects/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_Mor
             ph/moris/projects/WRK/src -I/projects/NT_Morph/moris/projects/XTK/
             src -I/projects/NT_Morph/moris/projects/GEN/src -I/projects/NT_Mor
             ph/moris/projects/GEN/src/ADV -I/projects/NT_Morph/moris/projects/
             GEN/src/ADV/ADV/fields -I/projects/NT_Morph/moris/projects/GEN/src
             /ADV/ADV/fields/PDV -I/projects/NT_Morph/moris/projects/GEN/src/AD
             V/ADV/fields/PDV/geometry -I/projects/NT_Morph/moris/projects/OPT/
             src -I/projects/NT_Morph/moris/projects/MIG/src -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/include -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2
             ikk/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodff
             dbhec4o6k/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piq
             qmxx4z5fiqc5qpg/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobi
             xeyrsymn4aufifyhx42nynpiq/include -isystem /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-a
             btgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-s
             parse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu
             /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx
             4q4j26l2upqhkklhe/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4
             d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARALLEL  -s
             td=c++17 -m64 -fextended-identifiers -rdynamic -fPIC -g -march=sky
             lake-avx512 -mtune=skylake-avx512 -MD -MT projects/EXA/thermal/dif
             fusion/Fickian_Problem/CMakeFiles/Main_Fick_Problem.dir/example_te
             st_case.cpp.o -MF CMakeFiles/Main_Fick_Problem.dir/example_test_ca
             se.cpp.o.d -o CMakeFiles/Main_Fick_Problem.dir/example_test_case.c
             pp.o -c /projects/NT_Morph/moris/projects/EXA/thermal/diffusion/Fi
             ckian_Problem/example_test_case.cpp
     1462    [ 90%] Building CXX object projects/EXA/thermal/diffusion/Two_Mate
             rial_Bar/CMakeFiles/Main_Two_Material_Bar.dir/example_test_case.cp
             p.o
     1463    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/EXA/therm
             al/diffusion/Two_Material_Bar && mpic++ -DARMA_NO_DEBUG -DBOOST_AT
             OMIC_DYN_LINK -DBOOST_ATOMIC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOS
             T_CHRONO_NO_LIB -DBOOST_FILESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_
             LIB -DBOOST_LOG_DYN_LINK -DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_
             LINK -DBOOST_LOG_SETUP_NO_LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOO
             ST_SERIALIZATION_NO_LIB -DBOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_
             LIB -DBOOST_THREAD_DYN_LINK -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DY
             N_LINK -DBOOST_TIMER_NO_LIB -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_
             HAVE_OPENBLAS -DMORIS_HAVE_PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_
             USE_32BIT -DMORIS_USE_ARMA -DUSE_XTK -DXTK_USE_MORIS -I/projects/N
             T_Morph/moris/projects -I/projects/NT_Morph/moris/snippets -I/proj
             ects/NT_Morph/moris/include -I/projects/NT_Morph/moris/projects/MR
             S/ASR/src -I/projects/NT_Morph/moris/projects/MRS/CHR/src -I/proje
             cts/NT_Morph/moris/projects/MRS/CNT/src -I/projects/NT_Morph/moris
             /projects/MRS/COR/src -I/projects/NT_Morph/moris/projects/MRS/EXC/
             src -I/projects/NT_Morph/moris/projects/MRS/IOS/src -I/projects/NT
             _Morph/moris/projects/EXA/thermal/diffusion/Two_Material_Bar/../CO
             M/src -I/projects/NT_Morph/moris/projects/EXA/thermal/diffusion/Tw
             o_Material_Bar/../IOS/src -I/projects/NT_Morph/moris/projects/EXA/
             thermal/diffusion/Two_Material_Bar/../WRK/src -I/projects/NT_Morph
             /moris/projects/EXA/thermal/diffusion/Two_Material_Bar/../LINALG/s
             rc -I/projects/NT_Morph/moris/projects/HMR/src -I/projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
             .84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9
             .800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/include -I/projects/NT_Mor
             ph/moris/projects/LINALG/src -I/projects/NT_Morph/moris/projects/L
             INALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodf
             fdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob7
             7732vqj/include -I/projects/NT_Morph/moris/spack-build-qmq4xef/gen
             erated -I/projects/NT_Morph/moris/projects/COM/src -I/projects/NT_
             Morph/moris/projects/PRM/src -I/projects/NT_Morph/moris/projects/P
             RM/ENM/src -I/projects/NT_Morph/moris/projects/ALG/src -I/projects
             /NT_Morph/moris/projects/MTK/src -I/projects/NT_Morph/moris/projec
             ts/MTK/src/IP -I/projects/NT_Morph/moris/projects/MTK/src/IG -I/pr
             ojects/NT_Morph/moris/projects/MTK/src/stk_impl -I/projects/NT_Mor
             ph/moris/projects/TOL/src -I/projects/NT_Morph/moris/projects/MTK/
             MAP/src -I/projects/NT_Morph/moris/projects/SOL/NLA/src -I/project
             s/NT_Morph/moris/projects/SOL/DLA/src -I/projects/NT_Morph/moris/p
             rojects/SOL/SOL_CORE/src -I/projects/NT_Morph/moris/projects/FEM/M
             SI/src -I/projects/NT_Morph/moris/projects/FEM/INT/src -I/projects
             /NT_Morph/moris/projects/FEM/INT/src/CORE -I/projects/NT_Morph/mor
             is/projects/FEM/INT/src/ELEM -I/projects/NT_Morph/moris/projects/F
             EM/INT/src/IP -I/projects/NT_Morph/moris/projects/FEM/INT/src/MM -
             I/projects/NT_Morph/moris/projects/FEM/INT/src/CM -I/projects/NT_M
             orph/moris/projects/FEM/INT/src/SP -I/projects/NT_Morph/moris/proj
             ects/FEM/INT/src/IWG -I/projects/NT_Morph/moris/projects/FEM/INT/s
             rc/IQI -I/projects/NT_Morph/moris/projects/FEM/INT/src/MEA -I/proj
             ects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT_Morph/mori
             s/projects/SOL/TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL
             /src -I/projects/NT_Morph/moris/projects/GEN/SDF/src -I/projects/N
             T_Morph/moris/projects/WRK/src -I/projects/NT_Morph/moris/projects
             /XTK/src -I/projects/NT_Morph/moris/projects/GEN/src -I/projects/N
             T_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morph/moris/proj
             ects/GEN/src/ADV/ADV/fields -I/projects/NT_Morph/moris/projects/GE
             N/src/ADV/ADV/fields/PDV -I/projects/NT_Morph/moris/projects/GEN/s
             rc/ADV/ADV/fields/PDV/geometry -I/projects/NT_Morph/moris/projects
             /OPT/src -I/projects/NT_Morph/moris/projects/MIG/src -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgj
             utbe2ikk/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzm
             aodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegf
             b4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pj
             vjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.
             1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/su
             ite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcg
             kiohu/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmh
             l3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujg
             euol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARALLE
             L  -std=c++17 -m64 -fextended-identifiers -rdynamic -fPIC -g -marc
             h=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects/EXA/therma
             l/diffusion/Two_Material_Bar/CMakeFiles/Main_Two_Material_Bar.dir/
             example_test_case.cpp.o -MF CMakeFiles/Main_Two_Material_Bar.dir/e
             xample_test_case.cpp.o.d -o CMakeFiles/Main_Two_Material_Bar.dir/e
             xample_test_case.cpp.o -c /projects/NT_Morph/moris/projects/EXA/th
             ermal/diffusion/Two_Material_Bar/example_test_case.cpp
     1464    [ 90%] Building CXX object projects/EXA/thermal/advection/Channel_
             with_Four_Cylinders_Static/CMakeFiles/Main_Channel_with_Four_Cylin
             ders_Static.dir/example_test_case.cpp.o
     1465    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/EXA/therm
             al/advection/Channel_with_Four_Cylinders_Static && mpic++ -DARMA_N
             O_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_NO_LIB -DBOOST_CHRO
             NO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESYSTEM_DYN_LINK -DBO
             OST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOOST_LOG_NO_LIB -DBO
             OST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB -DBOOST_SERIALIZAT
             ION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOST_SYSTEM_DYN_LINK 
             -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -DBOOST_THREAD_NO_LI
             B -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -DF77ADD_ -DKOKKOS_D
             EPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PARALLEL -DMORIS_PERF
             ORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DUSE_XTK -DXTK_USE_M
             ORIS -I/projects/NT_Morph/moris/projects -I/projects/NT_Morph/mori
             s/snippets -I/projects/NT_Morph/moris/include -I/projects/NT_Morph
             /moris/projects/MRS/ASR/src -I/projects/NT_Morph/moris/projects/MR
             S/CHR/src -I/projects/NT_Morph/moris/projects/MRS/CNT/src -I/proje
             cts/NT_Morph/moris/projects/MRS/COR/src -I/projects/NT_Morph/moris
             /projects/MRS/EXC/src -I/projects/NT_Morph/moris/projects/MRS/IOS/
             src -I/projects/NT_Morph/moris/projects/EXA/thermal/advection/Chan
             nel_with_Four_Cylinders_Static/../COM/src -I/projects/NT_Morph/mor
             is/projects/EXA/thermal/advection/Channel_with_Four_Cylinders_Stat
             ic/../IOS/src -I/projects/NT_Morph/moris/projects/EXA/thermal/adve
             ction/Channel_with_Four_Cylinders_Static/../WRK/src -I/projects/NT
             _Morph/moris/projects/EXA/thermal/advection/Channel_with_Four_Cyli
             nders_Static/../LINALG/src -I/projects/NT_Morph/moris/projects/HMR
             /src -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib
              -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/in
             clude -I/projects/NT_Morph/moris/projects/LINALG/src -I/projects/N
             T_Morph/moris/projects/LINALG/src/Arma_Impl -I/projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.
             2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-j
             aolxqphmbe3pvqxou6s2mob77732vqj/include -I/projects/NT_Morph/moris
             /spack-build-qmq4xef/generated -I/projects/NT_Morph/moris/projects
             /COM/src -I/projects/NT_Morph/moris/projects/PRM/src -I/projects/N
             T_Morph/moris/projects/PRM/ENM/src -I/projects/NT_Morph/moris/proj
             ects/ALG/src -I/projects/NT_Morph/moris/projects/MTK/src -I/projec
             ts/NT_Morph/moris/projects/MTK/src/IP -I/projects/NT_Morph/moris/p
             rojects/MTK/src/IG -I/projects/NT_Morph/moris/projects/MTK/src/stk
             _impl -I/projects/NT_Morph/moris/projects/TOL/src -I/projects/NT_M
             orph/moris/projects/MTK/MAP/src -I/projects/NT_Morph/moris/project
             s/SOL/NLA/src -I/projects/NT_Morph/moris/projects/SOL/DLA/src -I/p
             rojects/NT_Morph/moris/projects/SOL/SOL_CORE/src -I/projects/NT_Mo
             rph/moris/projects/FEM/MSI/src -I/projects/NT_Morph/moris/projects
             /FEM/INT/src -I/projects/NT_Morph/moris/projects/FEM/INT/src/CORE 
             -I/projects/NT_Morph/moris/projects/FEM/INT/src/ELEM -I/projects/N
             T_Morph/moris/projects/FEM/INT/src/IP -I/projects/NT_Morph/moris/p
             rojects/FEM/INT/src/MM -I/projects/NT_Morph/moris/projects/FEM/INT
             /src/CM -I/projects/NT_Morph/moris/projects/FEM/INT/src/SP -I/proj
             ects/NT_Morph/moris/projects/FEM/INT/src/IWG -I/projects/NT_Morph/
             moris/projects/FEM/INT/src/IQI -I/projects/NT_Morph/moris/projects
             /FEM/INT/src/MEA -I/projects/NT_Morph/moris/projects/FEM/VIS/src -
             I/projects/NT_Morph/moris/projects/SOL/TSA/src -I/projects/NT_Morp
             h/moris/projects/FEM/MDL/src -I/projects/NT_Morph/moris/projects/G
             EN/SDF/src -I/projects/NT_Morph/moris/projects/WRK/src -I/projects
             /NT_Morph/moris/projects/XTK/src -I/projects/NT_Morph/moris/projec
             ts/GEN/src -I/projects/NT_Morph/moris/projects/GEN/src/ADV -I/proj
             ects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fields -I/projects/NT
             _Morph/moris/projects/GEN/src/ADV/ADV/fields/PDV -I/projects/NT_Mo
             rph/moris/projects/GEN/src/ADV/ADV/fields/PDV/geometry -I/projects
             /NT_Morph/moris/projects/OPT/src -I/projects/NT_Morph/moris/projec
             ts/MIG/src -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrock
             hduhl4djq/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5
             mvqwsqdwg35yewkyx2gax2/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/include -isystem /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1
             .12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/inclu
             de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyi
             eqhbyhfb/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcw
             ahsdi3wpz6lqujwib/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugs
             d5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxg
             bm3h2vwns7ftoq5argbyfgcgkiohu/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-
             netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -g
             gdb -DMORIS_HAVE_PARALLEL  -std=c++17 -m64 -fextended-identifiers 
             -rdynamic -fPIC -g -march=skylake-avx512 -mtune=skylake-avx512 -MD
              -MT projects/EXA/thermal/advection/Channel_with_Four_Cylinders_St
             atic/CMakeFiles/Main_Channel_with_Four_Cylinders_Static.dir/exampl
             e_test_case.cpp.o -MF CMakeFiles/Main_Channel_with_Four_Cylinders_
             Static.dir/example_test_case.cpp.o.d -o CMakeFiles/Main_Channel_wi
             th_Four_Cylinders_Static.dir/example_test_case.cpp.o -c /projects/
             NT_Morph/moris/projects/EXA/thermal/advection/Channel_with_Four_Cy
             linders_Static/example_test_case.cpp
     1466    /projects/NT_Morph/moris/projects/GEN/test/ut_GEN_Intersection_Lev
             el_Set.cpp: In function 'void moris::gen::C_A_T_C_H_T_E_S_T_0()':
  >> 1467    /projects/NT_Morph/moris/projects/GEN/test/ut_GEN_Intersection_Lev
             el_Set.cpp:195:38: error: 'isnan' was not declared in this scope; 
             did you mean 'std::isnan'?
     1468      195 |                             if ( not isnan( tLocalCoordina
             te ) )
     1469          |                                      ^~~~~
     1470          |                                      std::isnan
     1471    In file included from /usr/include/c++/11/random:38,
     1472                     from /projects/NT_Morph/moris/include/catch.hpp:4
             597,
     1473                     from /projects/NT_Morph/moris/projects/GEN/test/u
             t_GEN_Intersection_Level_Set.cpp:11:
     1474    /usr/include/c++/11/cmath:632:5: note: 'std::isnan' declared here
     1475      632 |     isnan(_Tp __x)
     1476          |     ^~~~~
  >> 1477    /projects/NT_Morph/moris/projects/GEN/test/ut_GEN_Intersection_Lev
             el_Set.cpp:494:38: error: 'isnan' was not declared in this scope; 
             did you mean 'std::isnan'?
     1478      494 |                             if ( not isnan( tLocalCoordina
             te ) )
     1479          |                                      ^~~~~
     1480          |                                      std::isnan
     1481    In file included from /usr/include/c++/11/random:38,
     1482                     from /projects/NT_Morph/moris/include/catch.hpp:4
             597,
     1483                     from /projects/NT_Morph/moris/projects/GEN/test/u
             t_GEN_Intersection_Level_Set.cpp:11:
     1484    /usr/include/c++/11/cmath:632:5: note: 'std::isnan' declared here
     1485      632 |     isnan(_Tp __x)
     1486          |     ^~~~~
     1487    [ 90%] Linking CXX executable moris
     1488    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/mains && 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq/bin/cmake 
             -E cmake_link_script CMakeFiles/moris.dir/link.txt --verbose=1
     1489    mpic++  -g3 -ggdb -DMORIS_HAVE_PARALLEL  -std=c++17 -m64 -fextende
             d-identifiers -rdynamic -fPIC -g -DKOKKOS_DEPENDENCE -march=skylak
             e-avx512 -mtune=skylake-avx512 CMakeFiles/moris.dir/main.cpp.o -o 
             moris  -Wl,-rpath,/projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd32
             7vjxs7x6/lib64:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
             /lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/li
             b:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/lib:/proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/lib:/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/lib:/proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/lib:/proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib:/projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sui
             te-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/lib:/projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pa
             rmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-
             5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/lib:/projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.
             26-pjvjobixeyrsymn4aufifyhx42nynpiq/lib:/projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqe
             e4bly7s7jgebkmcnrockhduhl4djq/lib:/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmve
             gfb4piqqmxx4z5fiqc5qpg/lib:/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvq
             xou6s2mob77732vqj/lib:::::::::::::::::::::::::::::::::::::::::::::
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
             ::::::::::::::::::::::: /usr/lib/gcc/x86_64-linux-gnu/11/libgfortr
             an.so /usr/lib/x86_64-linux-gnu/libdl.a /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq
             3wjxofd46mpm3yrhszmd327vjxs7x6/lib64/libssl.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3
             .1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6/lib64/libcrypto.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/lib/libz.so ../HMR/src/
             lib/libHMR.a ../COM/src/lib/libCOM.a ../MRS/IOS/src/lib/libIOS.a .
             ./GEN/src/lib/libGEN.a ../WRK/src/lib/libWRK.a ../XTK/src/lib/libX
             TK.a ../OPT/src/lib/libOPT.a ../MIG/src/lib/libMIG.a ../GEN/src/li
             b/libGEN.a ../HMR/src/lib/libHMR.a ../MTK/src/lib/libMTK.a ../MTK/
             MAP/src/lib/libMAP.a ../GEN/SDF/src/lib/libSDF.a ../FEM/INT/src/li
             b/libINT.a ../FEM/MDL/src/lib/libMDL.a ../SOL/NLA/src/lib/libNLA.a
              ../SOL/TSA/src/lib/libTSA.a ../FEM/MSI/src/lib/libMSI.a ../FEM/VI
             S/src/lib/libVIS.a ../SOL/DLA/src/lib/libDLA.a ../SOL/SOL_CORE/src
             /lib/libSOL_CORE.a ../HMR/src/lib/libHMR.a ../MTK/src/lib/libMTK.a
              ../MTK/MAP/src/lib/libMAP.a ../GEN/SDF/src/lib/libSDF.a ../FEM/IN
             T/src/lib/libINT.a ../FEM/MDL/src/lib/libMDL.a ../SOL/NLA/src/lib/
             libNLA.a ../SOL/TSA/src/lib/libTSA.a ../FEM/MSI/src/lib/libMSI.a .
             ./FEM/VIS/src/lib/libVIS.a ../SOL/DLA/src/lib/libDLA.a ../SOL/SOL_
             CORE/src/lib/libSOL_CORE.a /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzv
             mskgbm4pjgjutbe2ikk/lib/librol.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-g
             mrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libmuelu-adapters.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libmuel
             u.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2i
             kk/lib/libpercept.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvm
             skgbm4pjgjutbe2ikk/lib/libstk_emend.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libstk_balance_lib.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/l
             ibstk_tools_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmsk
             gbm4pjgjutbe2ikk/lib/libstk_transfer_utils_lib.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libstk_io_util
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ik
             k/lib/libstk_io.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmsk
             gbm4pjgjutbe2ikk/lib/libstk_mesh_base.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libstk_transfer.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/li
             bstk_search.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4
             pjgjutbe2ikk/lib/libstk_topology.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libstk_expreval.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libstk_
             math.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutb
             e2ikk/lib/libstk_coupling.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsf
             wbaidzvmskgbm4pjgjutbe2ikk/lib/libstk_util_command_line.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libst
             k_util_diag.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4
             pjgjutbe2ikk/lib/libstk_util_registry.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libstk_util_env.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/li
             bstk_util_parallel.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzv
             mskgbm4pjgjutbe2ikk/lib/libstk_util_util.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libintrepid2.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/li
             bintrepid.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pj
             gjutbe2ikk/lib/libifpack2.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsf
             wbaidzvmskgbm4pjgjutbe2ikk/lib/libanasazitpetra.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libModeLaplac
             e.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2i
             kk/lib/libanasaziepetra.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwb
             aidzvmskgbm4pjgjutbe2ikk/lib/libanasazi.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libmapvarlib.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/lib
             suplib_cpp.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4p
             jgjutbe2ikk/lib/libsuplib_c.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrt
             sfwbaidzvmskgbm4pjgjutbe2ikk/lib/libsuplib.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libsupes.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/liba
             prepro_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4p
             jgjutbe2ikk/lib/libchaco.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfw
             baidzvmskgbm4pjgjutbe2ikk/lib/libio_info_lib.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libIonit.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/li
             bIotr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjut
             be2ikk/lib/libIohb.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzv
             mskgbm4pjgjutbe2ikk/lib/libIogs.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libIotm.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libIogn.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/lib
             Iovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutb
             e2ikk/lib/libIonull.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidz
             vmskgbm4pjgjutbe2ikk/lib/libIocgns.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libIopg.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libIoexnl.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/li
             b/libIoex.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pj
             gjutbe2ikk/lib/libIoss.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4
             a4zpt6lbvjsepog4t6/lib/libcgns.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsf
             wbaidzvmskgbm4pjgjutbe2ikk/lib/libnemesis.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libexoIIv2for32.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/li
             b/libexodus_for.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmsk
             gbm4pjgjutbe2ikk/lib/libexodus.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ox
             gbm3h2vwns7ftoq5argbyfgcgkiohu/lib/libnetcdf.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel
             -netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2upqhkklhe/lib/libpnetcdf.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/lib
             amesos2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgj
             utbe2ikk/lib/libtacho.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbai
             dzvmskgbm4pjgjutbe2ikk/lib/libbelosxpetra.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libbelostpetra.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib
             /libbelosepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmsk
             gbm4pjgjutbe2ikk/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gm
             rtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libml.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libifpack.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libzo
             ltan2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjut
             be2ikk/lib/libpamgen_extras.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrt
             sfwbaidzvmskgbm4pjgjutbe2ikk/lib/libpamgen.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libamesos.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/lib/
             libsuperlu_dist.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4p
             jgjutbe2ikk/lib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libgaleri-epetra.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libazt
             ecoo.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutb
             e2ikk/lib/libxpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwb
             aidzvmskgbm4pjgjutbe2ikk/lib/libxpetra.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libtrilinosss.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/lib
             tpetraext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pj
             gjutbe2ikk/lib/libtpetrainout.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gm
             rtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libtpetra.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libtpetraclassic
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ik
             k/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidz
             vmskgbm4pjgjutbe2ikk/lib/libepetraext.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.
             2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib/libhdf5.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-
             sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/lib/libklu.so /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/lib/libb
             tf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyh
             fb/lib/libumfpack.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kw
             es4lacpyieqhbyhfb/lib/libcholmod.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-
             wosajmbdxxsi7kwes4lacpyieqhbyhfb/lib/libcolamd.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-
             sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/lib/libamd.so /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/lib/libc
             amd.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhby
             hfb/lib/libccolamd.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7k
             wes4lacpyieqhbyhfb/lib/libcxsparse.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.
             0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/lib/libldl.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-s
             parse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/lib/librbio.so /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/lib/libs
             pqr.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhby
             hfb/lib/libsuitesparseconfig.so /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwb
             aidzvmskgbm4pjgjutbe2ikk/lib/libtriutils.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libshards.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libzo
             ltan.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqu
             jwib/lib/libparmetis.so /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjy
             df4x53idpxd3/lib/libmetis.so -lm /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5
             ntuaa365efslhyoqwg/lib/libz.so /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwba
             idzvmskgbm4pjgjutbe2ikk/lib/libepetra.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libminitensor.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libs
             acado.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjut
             be2ikk/lib/libkokkoskernels.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4
             oufpb6wb7gjydf4x53idpxd3/lib/libmetis.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libteuchoskokkoscomm.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/li
             bteuchoskokkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaid
             zvmskgbm4pjgjutbe2ikk/lib/libteuchosremainder.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libteuchosnumer
             ics.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42ny
             npiq/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4
             aufifyhx42nynpiq/lib/libopenblas.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrt
             sfwbaidzvmskgbm4pjgjutbe2ikk/lib/libteuchoscomm.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libteuchospar
             ameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4p
             jgjutbe2ikk/lib/libteuchosparser.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libteuchoscore.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_fi
             lesystem-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl
             4djq/lib/libboost_filesystem.so /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7
             jgebkmcnrockhduhl4djq/lib/libboost_graph-mt.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
             4.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_graph.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_log-
             mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/
             libboost_log_setup-mt.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmc
             nrockhduhl4djq/lib/libboost_log_setup.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gq
             ee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_log.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_tr1.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboo
             st_math_tr1f-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockh
             duhl4djq/lib/libboost_math_tr1f.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly
             7s7jgebkmcnrockhduhl4djq/lib/libboost_math_tr1-mt.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
             st-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_c99.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libb
             oost_math_c99f-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnroc
             khduhl4djq/lib/libboost_math_tr1l.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4b
             ly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_c99l.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
             st-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_c99f.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/lib
             boost_math_c99-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnroc
             khduhl4djq/lib/libboost_math_tr1l-mt.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqe
             e4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_math_c99l-mt.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_prog
             ram_options.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl
             4djq/lib/libboost_program_options-mt.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqe
             e4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_regex.so /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boos
             t-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_regex-mt.so
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libbo
             ost_wserialization.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnro
             ckhduhl4djq/lib/libboost_serialization.so /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-g
             qee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_serialization-mt.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboos
             t_wserialization-mt.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnr
             ockhduhl4djq/lib/libboost_stacktrace_basic.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84
             .0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_addr2l
             ine-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/
             lib/libboost_stacktrace_basic-mt.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bl
             y7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_noop.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stack
             trace_noop-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhdu
             hl4djq/lib/libboost_stacktrace_backtrace-mt.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
             4.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_stacktrace_addr2
             line.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/li
             b/libboost_stacktrace_backtrace.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly
             7s7jgebkmcnrockhduhl4djq/lib/libboost_system-mt.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_system.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost
             _thread-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4
             djq/lib/libboost_thread.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebk
             mcnrockhduhl4djq/lib/libboost_timer.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee
             4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_timer-mt.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libkokkossimd.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/
             lib/libkokkosalgorithms.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwb
             aidzvmskgbm4pjgjutbe2ikk/lib/libkokkoscontainers.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/lib/libkokkoscor
             e.so.15.0 /usr/lib/x86_64-linux-gnu/libdl.a /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-
             sy65nolmvegfb4piqqmxx4z5fiqc5qpg/lib/libhwloc.so ../TOL/src/lib/li
             bTOL.a ../ALG/src/lib/libALG.a ../COM/src/lib/libCOM.a ../MRS/IOS/
             src/lib/libIOS.a ../PRM/src/lib/libPRM.a ../PRM/ENM/src/lib/libENM
             .a ../COM/src/lib/libCOM.a ../MRS/IOS/src/lib/libIOS.a ../PRM/src/
             lib/libPRM.a ../PRM/ENM/src/lib/libENM.a /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5
             ibruryos4hrtrzmaodffdbhec4o6k/lib/libhdf5.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2
             -ux5ibruryos4hrtrzmaodffdbhec4o6k/lib/libhdf5_hl.so /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/open
             blas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/lib/libopenblas.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/armadillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/lib/lib
             armadillo.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/superlu-5.3.0-xlfnpxrtpnce4raykpqek2szckug2
             arh/lib/libsuperlu.a /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsq
             dwg35yewkyx2gax2/lib/libsuperlu_dist.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-
             untcogvpjfqgm3yzlnujvwemm2crwti5/lib/libarpack.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmp
             i-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/lib/libmpi.so ../../lib/l
             ibCNT-lib.a /usr/lib/gcc/x86_64-linux-gnu/11/libgfortran.so /usr/l
             ib/x86_64-linux-gnu/libdl.a /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm
             3yrhszmd327vjxs7x6/lib64/libssl.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxo
             fd46mpm3yrhszmd327vjxs7x6/lib64/libcrypto.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-py
             b4km26cugsd5ntuaa365efslhyoqwg/lib/libz.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-
             gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_system.so.1.84.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_
             log_setup.so.1.84.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrock
             hduhl4djq/lib/libboost_log.so.1.84.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4b
             ly7s7jgebkmcnrockhduhl4djq/lib/libboost_filesystem.so.1.84.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_at
             omic.so.1.84.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl
             4djq/lib/libboost_chrono.so.1.84.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly
             7s7jgebkmcnrockhduhl4djq/lib/libboost_thread.so.1.84.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/b
             oost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib/libboost_serializ
             ation.so.1.84.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduh
             l4djq/lib/libboost_timer.so.1.84.0
  >> 1490    make[2]: *** [projects/GEN/test/CMakeFiles/GEN-test.dir/build.make
             :135: projects/GEN/test/CMakeFiles/GEN-test.dir/ut_GEN_Intersectio
             n_Level_Set.cpp.o] Error 1
     1491    make[2]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
  >> 1492    make[1]: *** [CMakeFiles/Makefile2:3577: projects/GEN/test/CMakeFi
             les/GEN-test.dir/all] Error 2
     1493    make[1]: *** Waiting for unfinished jobs....
     1494    [ 90%] Building CXX object projects/EXA/thermal/diffusion/Channel_
             with_Four_Cylinders_Static_Temp_Only/CMakeFiles/Main_Channel_with_
             Four_Cylinders_Static_Temp_Only.dir/example_test_case.cpp.o
     1495    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/EXA/therm
             al/diffusion/Channel_with_Four_Cylinders_Static_Temp_Only && mpic+
             + -DARMA_NO_DEBUG -DBOOST_ATOMIC_DYN_LINK -DBOOST_ATOMIC_NO_LIB -D
             BOOST_CHRONO_DYN_LINK -DBOOST_CHRONO_NO_LIB -DBOOST_FILESYSTEM_DYN
             _LINK -DBOOST_FILESYSTEM_NO_LIB -DBOOST_LOG_DYN_LINK -DBOOST_LOG_N
             O_LIB -DBOOST_LOG_SETUP_DYN_LINK -DBOOST_LOG_SETUP_NO_LIB -DBOOST_
             SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBOOST_SYSTEM
             _DYN_LINK -DBOOST_SYSTEM_NO_LIB -DBOOST_THREAD_DYN_LINK -DBOOST_TH
             READ_NO_LIB -DBOOST_TIMER_DYN_LINK -DBOOST_TIMER_NO_LIB -DF77ADD_ 
             -DKOKKOS_DEPENDENCE -DMORIS_HAVE_OPENBLAS -DMORIS_HAVE_PARALLEL -D
             MORIS_PERFORM_CHECK -DMORIS_USE_32BIT -DMORIS_USE_ARMA -DUSE_XTK -
             DXTK_USE_MORIS -I/projects/NT_Morph/moris/projects -I/projects/NT_
             Morph/moris/snippets -I/projects/NT_Morph/moris/include -I/project
             s/NT_Morph/moris/projects/MRS/ASR/src -I/projects/NT_Morph/moris/p
             rojects/MRS/CHR/src -I/projects/NT_Morph/moris/projects/MRS/CNT/sr
             c -I/projects/NT_Morph/moris/projects/MRS/COR/src -I/projects/NT_M
             orph/moris/projects/MRS/EXC/src -I/projects/NT_Morph/moris/project
             s/MRS/IOS/src -I/projects/NT_Morph/moris/projects/EXA/thermal/diff
             usion/Channel_with_Four_Cylinders_Static_Temp_Only/../COM/src -I/p
             rojects/NT_Morph/moris/projects/EXA/thermal/diffusion/Channel_with
             _Four_Cylinders_Static_Temp_Only/../IOS/src -I/projects/NT_Morph/m
             oris/projects/EXA/thermal/diffusion/Channel_with_Four_Cylinders_St
             atic_Temp_Only/../WRK/src -I/projects/NT_Morph/moris/projects/EXA/
             thermal/diffusion/Channel_with_Four_Cylinders_Static_Temp_Only/../
             LINALG/src -I/projects/NT_Morph/moris/projects/HMR/src -I/projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/lib -I/projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arm
             adillo-9.800.3-upphyt2qnuecjbu4o7jc645bmxaw35dw/include -I/project
             s/NT_Morph/moris/projects/LINALG/src -I/projects/NT_Morph/moris/pr
             ojects/LINALG/src/Arma_Impl -I/projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hr
             trzmaodffdbhec4o6k/lib -I/projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxo
             u6s2mob77732vqj/include -I/projects/NT_Morph/moris/spack-build-qmq
             4xef/generated -I/projects/NT_Morph/moris/projects/COM/src -I/proj
             ects/NT_Morph/moris/projects/PRM/src -I/projects/NT_Morph/moris/pr
             ojects/PRM/ENM/src -I/projects/NT_Morph/moris/projects/ALG/src -I/
             projects/NT_Morph/moris/projects/MTK/src -I/projects/NT_Morph/mori
             s/projects/MTK/src/IP -I/projects/NT_Morph/moris/projects/MTK/src/
             IG -I/projects/NT_Morph/moris/projects/MTK/src/stk_impl -I/project
             s/NT_Morph/moris/projects/TOL/src -I/projects/NT_Morph/moris/proje
             cts/MTK/MAP/src -I/projects/NT_Morph/moris/projects/SOL/NLA/src -I
             /projects/NT_Morph/moris/projects/SOL/DLA/src -I/projects/NT_Morph
             /moris/projects/SOL/SOL_CORE/src -I/projects/NT_Morph/moris/projec
             ts/FEM/MSI/src -I/projects/NT_Morph/moris/projects/FEM/INT/src -I/
             projects/NT_Morph/moris/projects/FEM/INT/src/CORE -I/projects/NT_M
             orph/moris/projects/FEM/INT/src/ELEM -I/projects/NT_Morph/moris/pr
             ojects/FEM/INT/src/IP -I/projects/NT_Morph/moris/projects/FEM/INT/
             src/MM -I/projects/NT_Morph/moris/projects/FEM/INT/src/CM -I/proje
             cts/NT_Morph/moris/projects/FEM/INT/src/SP -I/projects/NT_Morph/mo
             ris/projects/FEM/INT/src/IWG -I/projects/NT_Morph/moris/projects/F
             EM/INT/src/IQI -I/projects/NT_Morph/moris/projects/FEM/INT/src/MEA
              -I/projects/NT_Morph/moris/projects/FEM/VIS/src -I/projects/NT_Mo
             rph/moris/projects/SOL/TSA/src -I/projects/NT_Morph/moris/projects
             /FEM/MDL/src -I/projects/NT_Morph/moris/projects/GEN/SDF/src -I/pr
             ojects/NT_Morph/moris/projects/WRK/src -I/projects/NT_Morph/moris/
             projects/XTK/src -I/projects/NT_Morph/moris/projects/GEN/src -I/pr
             ojects/NT_Morph/moris/projects/GEN/src/ADV -I/projects/NT_Morph/mo
             ris/projects/GEN/src/ADV/ADV/fields -I/projects/NT_Morph/moris/pro
             jects/GEN/src/ADV/ADV/fields/PDV -I/projects/NT_Morph/moris/projec
             ts/GEN/src/ADV/ADV/fields/PDV/geometry -I/projects/NT_Morph/moris/
             projects/OPT/src -I/projects/NT_Morph/moris/projects/MIG/src -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/superlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewky
             x2gax2/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmsk
             gbm4pjgjutbe2ikk/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryo
             s4hrtrzmaodffdbhec4o6k/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65
             nolmvegfb4piqqmxx4z5fiqc5qpg/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0
             .3.26-pjvjobixeyrsymn4aufifyhx42nynpiq/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/suite-sparse-5.13.0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/parmetis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwi
             b/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhy
             oqwg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5a
             rgbyfgcgkiohu/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ms
             oynyarmhl3bzx4q4j26l2upqhkklhe/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4
             .0-c3ujgeuol4d7p4a4zpt6lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE
             _PARALLEL  -std=c++17 -m64 -fextended-identifiers -rdynamic -fPIC 
             -g -march=skylake-avx512 -mtune=skylake-avx512 -MD -MT projects/EX
             A/thermal/diffusion/Channel_with_Four_Cylinders_Static_Temp_Only/C
             MakeFiles/Main_Channel_with_Four_Cylinders_Static_Temp_Only.dir/ex
             ample_test_case.cpp.o -MF CMakeFiles/Main_Channel_with_Four_Cylind
             ers_Static_Temp_Only.dir/example_test_case.cpp.o.d -o CMakeFiles/M
             ain_Channel_with_Four_Cylinders_Static_Temp_Only.dir/example_test_
             case.cpp.o -c /projects/NT_Morph/moris/projects/EXA/thermal/diffus
             ion/Channel_with_Four_Cylinders_Static_Temp_Only/example_test_case
             .cpp
     1496    [ 90%] Building CXX object projects/EXA/thermal/diffusion/Heated_S
             phere/CMakeFiles/Main_Heated_Sphere.dir/example_test_case.cpp.o
     1497    cd /projects/NT_Morph/moris/spack-build-qmq4xef/projects/EXA/therm
             al/diffusion/Heated_Sphere && mpic++ -DARMA_NO_DEBUG -DBOOST_ATOMI
             C_DYN_LINK -DBOOST_ATOMIC_NO_LIB -DBOOST_CHRONO_DYN_LINK -DBOOST_C
             HRONO_NO_LIB -DBOOST_FILESYSTEM_DYN_LINK -DBOOST_FILESYSTEM_NO_LIB
              -DBOOST_LOG_DYN_LINK -DBOOST_LOG_NO_LIB -DBOOST_LOG_SETUP_DYN_LIN
             K -DBOOST_LOG_SETUP_NO_LIB -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_
             SERIALIZATION_NO_LIB -DBOOST_SYSTEM_DYN_LINK -DBOOST_SYSTEM_NO_LIB
              -DBOOST_THREAD_DYN_LINK -DBOOST_THREAD_NO_LIB -DBOOST_TIMER_DYN_L
             INK -DBOOST_TIMER_NO_LIB -DF77ADD_ -DKOKKOS_DEPENDENCE -DMORIS_HAV
             E_OPENBLAS -DMORIS_HAVE_PARALLEL -DMORIS_PERFORM_CHECK -DMORIS_USE
             _32BIT -DMORIS_USE_ARMA -DUSE_XTK -DXTK_USE_MORIS -I/projects/NT_M
             orph/moris/projects -I/projects/NT_Morph/moris/snippets -I/project
             s/NT_Morph/moris/include -I/projects/NT_Morph/moris/projects/MRS/A
             SR/src -I/projects/NT_Morph/moris/projects/MRS/CHR/src -I/projects
             /NT_Morph/moris/projects/MRS/CNT/src -I/projects/NT_Morph/moris/pr
             ojects/MRS/COR/src -I/projects/NT_Morph/moris/projects/MRS/EXC/src
              -I/projects/NT_Morph/moris/projects/MRS/IOS/src -I/projects/NT_Mo
             rph/moris/projects/EXA/thermal/diffusion/Heated_Sphere/../COM/src 
             -I/projects/NT_Morph/moris/projects/EXA/thermal/diffusion/Heated_S
             phere/../IOS/src -I/projects/NT_Morph/moris/projects/EXA/thermal/d
             iffusion/Heated_Sphere/../WRK/src -I/projects/NT_Morph/moris/proje
             cts/EXA/thermal/diffusion/Heated_Sphere/../LINALG/src -I/projects/
             NT_Morph/moris/projects/HMR/src -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7
             s7jgebkmcnrockhduhl4djq/lib -I/projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-upphyt2q
             nuecjbu4o7jc645bmxaw35dw/include -I/projects/NT_Morph/moris/projec
             ts/LINALG/src -I/projects/NT_Morph/moris/projects/LINALG/src/Arma_
             Impl -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/lib 
             -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/openmpi-4.1.3-jaolxqphmbe3pvqxou6s2mob77732vqj/include
              -I/projects/NT_Morph/moris/spack-build-qmq4xef/generated -I/proje
             cts/NT_Morph/moris/projects/COM/src -I/projects/NT_Morph/moris/pro
             jects/PRM/src -I/projects/NT_Morph/moris/projects/PRM/ENM/src -I/p
             rojects/NT_Morph/moris/projects/ALG/src -I/projects/NT_Morph/moris
             /projects/MTK/src -I/projects/NT_Morph/moris/projects/MTK/src/IP -
             I/projects/NT_Morph/moris/projects/MTK/src/IG -I/projects/NT_Morph
             /moris/projects/MTK/src/stk_impl -I/projects/NT_Morph/moris/projec
             ts/TOL/src -I/projects/NT_Morph/moris/projects/MTK/MAP/src -I/proj
             ects/NT_Morph/moris/projects/SOL/NLA/src -I/projects/NT_Morph/mori
             s/projects/SOL/DLA/src -I/projects/NT_Morph/moris/projects/SOL/SOL
             _CORE/src -I/projects/NT_Morph/moris/projects/FEM/MSI/src -I/proje
             cts/NT_Morph/moris/projects/FEM/INT/src -I/projects/NT_Morph/moris
             /projects/FEM/INT/src/CORE -I/projects/NT_Morph/moris/projects/FEM
             /INT/src/ELEM -I/projects/NT_Morph/moris/projects/FEM/INT/src/IP -
             I/projects/NT_Morph/moris/projects/FEM/INT/src/MM -I/projects/NT_M
             orph/moris/projects/FEM/INT/src/CM -I/projects/NT_Morph/moris/proj
             ects/FEM/INT/src/SP -I/projects/NT_Morph/moris/projects/FEM/INT/sr
             c/IWG -I/projects/NT_Morph/moris/projects/FEM/INT/src/IQI -I/proje
             cts/NT_Morph/moris/projects/FEM/INT/src/MEA -I/projects/NT_Morph/m
             oris/projects/FEM/VIS/src -I/projects/NT_Morph/moris/projects/SOL/
             TSA/src -I/projects/NT_Morph/moris/projects/FEM/MDL/src -I/project
             s/NT_Morph/moris/projects/GEN/SDF/src -I/projects/NT_Morph/moris/p
             rojects/WRK/src -I/projects/NT_Morph/moris/projects/XTK/src -I/pro
             jects/NT_Morph/moris/projects/GEN/src -I/projects/NT_Morph/moris/p
             rojects/GEN/src/ADV -I/projects/NT_Morph/moris/projects/GEN/src/AD
             V/ADV/fields -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/f
             ields/PDV -I/projects/NT_Morph/moris/projects/GEN/src/ADV/ADV/fiel
             ds/PDV/geometry -I/projects/NT_Morph/moris/projects/OPT/src -I/pro
             jects/NT_Morph/moris/projects/MIG/src -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
             4.0-gqee4bly7s7jgebkmcnrockhduhl4djq/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/su
             perlu-dist-8.2.1-atcylmyjs5mvqwsqdwg35yewkyx2gax2/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-gmrtsfwbaidzvmskgbm4pjgjutbe2ikk/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/hdf5-1.12.2-ux5ibruryos4hrtrzmaodffdbhec4o6k/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiq
             c5qpg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4a
             ufifyhx42nynpiq/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4ouf
             pb6wb7gjydf4x53idpxd3/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13
             .0-wosajmbdxxsi7kwes4lacpyieqhbyhfb/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/par
             metis-4.0.3-tsxu254qk462jcwahsdi3wpz6lqujwib/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/netcdf-c-4.9.2-oxgbm3h2vwns7ftoq5argbyfgcgkiohu/include -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/parallel-netcdf-1.12.3-msoynyarmhl3bzx4q4j26l2up
             qhkklhe/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-c3ujgeuol4d7p4a4zpt6
             lbvjsepog4t6/include -g3 -ggdb -DMORIS_HAVE_PARALLEL  -std=c++17 -
             m64 -fextended-identifiers -rdynamic -fPIC -g -march=skylake-avx51
             2 -mtune=skylake-avx512 -MD -MT projects/EXA/thermal/diffusion/Hea
             ted_Sphere/CMakeFiles/Main_Heated_Sphere.dir/example_test_case.cpp
             .o -MF CMakeFiles/Main_Heated_Sphere.dir/example_test_case.cpp.o.d
              -o CMakeFiles/Main_Heated_Sphere.dir/example_test_case.cpp.o -c /
             projects/NT_Morph/moris/projects/EXA/thermal/diffusion/Heated_Sphe
             re/example_test_case.cpp
     1498    [ 90%] Building CXX object projects/EXA/thermal/diffusion/Voxel_Gr
             ain_Structure/CMakeFiles/Main_Voxel_Grain_Structure.dir/example_te
             st_case.cpp.o

     ...

     1569    [ 90%] Built target Main_Voxel_Grain_Structure
     1570    make[2]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
     1571    [ 90%] Built target Main_Two_Material_Bar
     1572    make[2]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
     1573    [ 90%] Built target Main_Field_example
     1574    make[1]: Leaving directory '/projects/NT_Morph/moris/spack-build-q
             mq4xef'
  >> 1575    make: *** [Makefile:149: all] Error 2

See build log for details:
  /projects/NT_Morph/moris/spack-build-out.txt

==> Warning: Skipping build of platoengine-develop-hj3oug7xkjcrpamu4lvoct6diwxnf2mh since moris-main-qmq4xefuul3kteegdbobcjb3m4zhens5 failed
==> Warning: Skipping build of platoanalyze-develop-l6kui6bw7qpfzyuw7tjgfbwzfv6k4k7o since platoengine-develop-hj3oug7xkjcrpamu4lvoct6diwxnf2mh failed
==> Warning: Skipping build of morphormtests-main-ueqobxtr6wwvzb44whsyu67ofjcianrn since platoanalyze-develop-l6kui6bw7qpfzyuw7tjgfbwzfv6k4k7o failed
==> Error: morphormtests-main-ueqobxtr6wwvzb44whsyu67ofjcianrn: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Moris test location is /projects/NT_Morph/moris/spack-build-qmq4xef

Internal ctest changing into directory: /projects/NT_Morph/moris/spack-build-qmq4xef
Test project /projects/NT_Morph/moris/spack-build-qmq4xef
        Start   1: ASR-test-1-procs
  1/128 Test   #1: ASR-test-1-procs .................................................   Passed    0.18 sec
        Start   2: ASR-test-2-procs
  2/128 Test   #2: ASR-test-2-procs .................................................   Passed    0.18 sec
        Start   3: ASR-test-4-procs
  3/128 Test   #3: ASR-test-4-procs .................................................   Passed    0.19 sec
        Start   4: CHR-test-1-procs
  4/128 Test   #4: CHR-test-1-procs .................................................   Passed    1.37 sec
        Start   5: CHR-test-2-procs
  5/128 Test   #5: CHR-test-2-procs .................................................   Passed    1.37 sec
        Start   6: CHR-test-4-procs
  6/128 Test   #6: CHR-test-4-procs .................................................   Passed    1.37 sec
        Start   7: CNT-test-1-procs
  7/128 Test   #7: CNT-test-1-procs .................................................   Passed    0.17 sec
        Start   8: CNT-test-2-procs
  8/128 Test   #8: CNT-test-2-procs .................................................   Passed    0.18 sec
        Start   9: CNT-test-4-procs
  9/128 Test   #9: CNT-test-4-procs .................................................   Passed    0.18 sec
        Start  10: EXC-test-1-procs
 10/128 Test  #10: EXC-test-1-procs .................................................   Passed    0.19 sec
        Start  11: EXC-test-2-procs
 11/128 Test  #11: EXC-test-2-procs .................................................   Passed    0.18 sec
        Start  12: EXC-test-4-procs
 12/128 Test  #12: EXC-test-4-procs .................................................   Passed    0.19 sec
        Start  13: IOS-test-1-procs
 13/128 Test  #13: IOS-test-1-procs .................................................   Passed    0.18 sec
        Start  14: IOS-test-2-procs
 14/128 Test  #14: IOS-test-2-procs .................................................   Passed    0.18 sec
        Start  15: IOS-test-4-procs
 15/128 Test  #15: IOS-test-4-procs .................................................   Passed    0.19 sec
        Start  16: ALG-test-1-procs
 16/128 Test  #16: ALG-test-1-procs .................................................   Passed    0.19 sec
        Start  17: ALG-test-2-procs
 17/128 Test  #17: ALG-test-2-procs .................................................   Passed    0.18 sec
        Start  18: ALG-test-4-procs
 18/128 Test  #18: ALG-test-4-procs .................................................   Passed    0.19 sec
        Start  19: LINALG-test-1-procs
 19/128 Test  #19: LINALG-test-1-procs ..............................................   Passed   53.85 sec
        Start  20: LINALG-test-2-procs
 20/128 Test  #20: LINALG-test-2-procs ..............................................   Passed   42.50 sec
        Start  21: LINALG-test-4-procs
 21/128 Test  #21: LINALG-test-4-procs ..............................................   Passed   48.37 sec
        Start  22: COM-test-1-procs
 22/128 Test  #22: COM-test-1-procs .................................................   Passed    0.19 sec
        Start  23: COM-test-2-procs
 23/128 Test  #23: COM-test-2-procs .................................................   Passed    0.18 sec
        Start  24: COM-test-4-procs
 24/128 Test  #24: COM-test-4-procs .................................................   Passed    0.19 sec
        Start  25: DLA-test-1-procs
 25/128 Test  #25: DLA-test-1-procs .................................................   Passed    0.21 sec
        Start  26: DLA-test-2-procs
 26/128 Test  #26: DLA-test-2-procs .................................................   Passed    0.23 sec
        Start  27: DLA-test-4-procs
 27/128 Test  #27: DLA-test-4-procs .................................................   Passed    0.22 sec
        Start  28: MTK-test-1-procs
 28/128 Test  #28: MTK-test-1-procs .................................................   Passed    0.49 sec
        Start  29: MTK-test-2-procs
 29/128 Test  #29: MTK-test-2-procs .................................................   Passed    0.26 sec
        Start  30: MTK-test-4-procs
 30/128 Test  #30: MTK-test-4-procs .................................................   Passed    0.25 sec
        Start  31: HMR-test-1-procs
 31/128 Test  #31: HMR-test-1-procs .................................................   Passed   13.52 sec
        Start  32: HMR-test-2-procs
 32/128 Test  #32: HMR-test-2-procs .................................................   Passed   42.19 sec
        Start  33: HMR-test-4-procs
 33/128 Test  #33: HMR-test-4-procs .................................................   Passed   47.82 sec
        Start  34: HMR-test-12-procs
 34/128 Test  #34: HMR-test-12-procs ................................................   Passed    0.33 sec
        Start  35: GEN-test-1-procs
 35/128 Test  #35: GEN-test-1-procs .................................................***Failed    0.08 sec
        Start  36: GEN-test-2-procs
 36/128 Test  #36: GEN-test-2-procs .................................................***Failed    0.07 sec
        Start  37: GEN-test-4-procs
 37/128 Test  #37: GEN-test-4-procs .................................................***Failed    0.08 sec
        Start  38: MSI-test-1-procs
 38/128 Test  #38: MSI-test-1-procs .................................................   Passed    0.31 sec
        Start  39: MSI-test-2-procs
 39/128 Test  #39: MSI-test-2-procs .................................................   Passed    0.22 sec
        Start  40: MSI-test-4-procs
 40/128 Test  #40: MSI-test-4-procs .................................................   Passed    0.24 sec
        Start  41: NLA-test-1-procs
 41/128 Test  #41: NLA-test-1-procs .................................................   Passed    0.21 sec
        Start  42: NLA-test-2-procs
 42/128 Test  #42: NLA-test-2-procs .................................................   Passed    0.22 sec
        Start  43: NLA-test-4-procs
 43/128 Test  #43: NLA-test-4-procs .................................................   Passed   22.64 sec
        Start  44: WRK-test-1-procs
 44/128 Test  #44: WRK-test-1-procs .................................................***Failed    2.26 sec
        Start  45: WRK-test-2-procs
 45/128 Test  #45: WRK-test-2-procs .................................................   Passed    0.24 sec
        Start  46: WRK-test-4-procs
 46/128 Test  #46: WRK-test-4-procs .................................................   Passed    0.22 sec
        Start  47: XTK-test-1-procs
 47/128 Test  #47: XTK-test-1-procs .................................................   Passed    0.70 sec
        Start  48: XTK-test-2-procs
 48/128 Test  #48: XTK-test-2-procs .................................................   Passed    0.42 sec
        Start  49: XTK-test-4-procs
 49/128 Test  #49: XTK-test-4-procs .................................................   Passed    0.38 sec
        Start  50: TOL-test-1-procs
 50/128 Test  #50: TOL-test-1-procs .................................................   Passed    0.18 sec
        Start  51: TOL-test-2-procs
 51/128 Test  #51: TOL-test-2-procs .................................................   Passed    0.18 sec
        Start  52: TOL-test-4-procs
 52/128 Test  #52: TOL-test-4-procs .................................................   Passed    0.18 sec
        Start  53: MDL-test-1-procs
 53/128 Test  #53: MDL-test-1-procs .................................................   Passed   86.29 sec
        Start  54: MDL-test-2-procs
 54/128 Test  #54: MDL-test-2-procs .................................................   Passed    1.23 sec
        Start  55: MDL-test-4-procs
 55/128 Test  #55: MDL-test-4-procs .................................................   Passed    0.21 sec
        Start  56: INT-test-1-procs
 56/128 Test  #56: INT-test-1-procs .................................................   Passed  273.44 sec
        Start  57: INT-test-2-procs
 57/128 Test  #57: INT-test-2-procs .................................................   Passed  280.62 sec
        Start  58: INT-test-4-procs
 58/128 Test  #58: INT-test-4-procs .................................................   Passed  292.85 sec
        Start  59: TSA-test-1-procs
 59/128 Test  #59: TSA-test-1-procs .................................................   Passed    0.62 sec
        Start  60: TSA-test-2-procs
 60/128 Test  #60: TSA-test-2-procs .................................................   Passed    0.20 sec
        Start  61: TSA-test-4-procs
 61/128 Test  #61: TSA-test-4-procs .................................................   Passed    0.21 sec
        Start  62: SDF-test-1-procs
 62/128 Test  #62: SDF-test-1-procs .................................................   Passed    0.23 sec
        Start  63: SDF-test-2-procs
 63/128 Test  #63: SDF-test-2-procs .................................................   Passed    0.22 sec
        Start  64: SDF-test-4-procs
 64/128 Test  #64: SDF-test-4-procs .................................................   Passed    0.20 sec
        Start  65: VIS-test-1-procs
 65/128 Test  #65: VIS-test-1-procs .................................................***Failed    2.38 sec
        Start  66: VIS-test-2-procs
 66/128 Test  #66: VIS-test-2-procs .................................................   Passed    0.22 sec
        Start  67: VIS-test-4-procs
 67/128 Test  #67: VIS-test-4-procs .................................................   Passed    0.24 sec
        Start  68: OPT-test-1-procs
 68/128 Test  #68: OPT-test-1-procs .................................................***Failed    2.17 sec
        Start  69: OPT-test-2-procs
 69/128 Test  #69: OPT-test-2-procs .................................................***Failed    1.18 sec
        Start  70: OPT-test-4-procs
 70/128 Test  #70: OPT-test-4-procs .................................................***Failed    2.21 sec
        Start  71: Channel_with_Four_Cylinders_Static-1-procs
 71/128 Test  #71: Channel_with_Four_Cylinders_Static-1-procs .......................   Passed  145.29 sec
        Start  72: Channel_with_Four_Cylinders_Static-4-procs
 72/128 Test  #72: Channel_with_Four_Cylinders_Static-4-procs .......................   Passed   63.70 sec
        Start  73: Channel_with_Four_Cylinders_Static_Temp_Only-1-procs
 73/128 Test  #73: Channel_with_Four_Cylinders_Static_Temp_Only-1-procs .............   Passed   15.99 sec
        Start  74: Channel_with_Four_Cylinders_Static_Temp_Only-2-procs
 74/128 Test  #74: Channel_with_Four_Cylinders_Static_Temp_Only-2-procs .............   Passed    9.17 sec
        Start  75: Heated_Sphere-1-procs
 75/128 Test  #75: Heated_Sphere-1-procs ............................................   Passed   12.34 sec
        Start  76: Heated_Sphere-4-procs
 76/128 Test  #76: Heated_Sphere-4-procs ............................................   Passed    4.04 sec
        Start  77: Two_Material_Bar-1-procs
 77/128 Test  #77: Two_Material_Bar-1-procs .........................................   Passed    1.43 sec
        Start  78: Single_Phase_Hollow_Cylinder_Static-1-procs
 78/128 Test  #78: Single_Phase_Hollow_Cylinder_Static-1-procs ......................   Passed    0.48 sec
        Start  79: Fick_Problem
 79/128 Test  #79: Fick_Problem .....................................................   Passed   13.71 sec
        Start  80: Comsol_conform
 80/128 Test  #80: Comsol_conform ...................................................   Passed    5.19 sec
        Start  81: Comsol_cut
 81/128 Test  #81: Comsol_cut .......................................................   Passed   25.98 sec
        Start  82: Grain_Structure-1-procs
 82/128 Test  #82: Grain_Structure-1-procs ..........................................   Passed    0.78 sec
        Start  83: Voxel_Grain_Structure-1-procs
 83/128 Test  #83: Voxel_Grain_Structure-1-procs ....................................   Passed  191.47 sec
        Start  84: Field_Example-1-procs
 84/128 Test  #84: Field_Example-1-procs ............................................   Passed    3.60 sec
        Start  85: HeatConduction-1-procs
 85/128 Test  #85: HeatConduction-1-procs ...........................................***Failed    0.07 sec
        Start  86: STK_XTK_HeatConduction-1-procs
 86/128 Test  #86: STK_XTK_HeatConduction-1-procs ...................................***Failed    0.08 sec
        Start  87: Laplace-1-procs
 87/128 Test  #87: Laplace-1-procs ..................................................***Failed    0.08 sec
        Start  88: Laplace-4-procs
 88/128 Test  #88: Laplace-4-procs ..................................................***Failed    0.07 sec
        Start  89: Thick_Pressure_Vessel-1-procs
 89/128 Test  #89: Thick_Pressure_Vessel-1-procs ....................................***Failed    0.07 sec
        Start  90: Thick_Pressure_Vessel-4-procs
 90/128 Test  #90: Thick_Pressure_Vessel-4-procs ....................................***Failed    0.08 sec
        Start  91: Two_Bar_Truss-1-procs
 91/128 Test  #91: Two_Bar_Truss-1-procs ............................................***Failed    0.07 sec
        Start  92: Bar_Lin_Disp_Quad_Diff-1-procs
 92/128 Test  #92: Bar_Lin_Disp_Quad_Diff-1-procs ...................................***Failed    0.07 sec
        Start  93: Beam_Temperature_Field-1-procs
 93/128 Test  #93: Beam_Temperature_Field-1-procs ...................................***Failed    0.08 sec
        Start  94: Axisymmetric_Problem-1-procs
 94/128 Test  #94: Axisymmetric_Problem-1-procs .....................................***Failed    0.07 sec
        Start  95: Zienkiewicz_Zhu_Elemental_Field-1-procs
 95/128 Test  #95: Zienkiewicz_Zhu_Elemental_Field-1-procs ..........................***Failed    0.09 sec
        Start  96: single_element
 96/128 Test  #96: single_element ...................................................***Failed    0.07 sec
        Start  97: AxisymmetricProblem-1-procs
 97/128 Test  #97: AxisymmetricProblem-1-procs ......................................***Failed    0.08 sec
        Start  98: Cantilever_Eigen-1-procs
 98/128 Test  #98: Cantilever_Eigen-1-procs .........................................***Failed    0.09 sec
        Start  99: Heated_Channel_2D-1-procs
 99/128 Test  #99: Heated_Channel_2D-1-procs ........................................***Failed    0.08 sec
        Start 100: Channel_2D_Static-1-procs
100/128 Test #100: Channel_2D_Static-1-procs ........................................***Failed    0.06 sec
        Start 101: Channel_2D_Static-2-procs
101/128 Test #101: Channel_2D_Static-2-procs ........................................***Failed    0.07 sec
        Start 102: Couette_Flow_Static-1-procs
102/128 Test #102: Couette_Flow_Static-1-procs ......................................***Failed    0.07 sec
        Start 103: Couette_Flow_Static-2-procs
103/128 Test #103: Couette_Flow_Static-2-procs ......................................***Failed    0.09 sec
        Start 104: Oscillator-1-procs
104/128 Test #104: Oscillator-1-procs ...............................................***Failed    0.07 sec
        Start 105: Shape_Sensitivity_Sweep-1-procs
105/128 Test #105: Shape_Sensitivity_Sweep-1-procs ..................................***Failed    0.08 sec
        Start 106: Shape_Sensitivity_Bspline-1-procs
106/128 Test #106: Shape_Sensitivity_Bspline-1-procs ................................***Failed    0.07 sec
        Start 107: Shape_Sensitivity_Circle_Sweep_Transient-1-procs
107/128 Test #107: Shape_Sensitivity_Circle_Sweep_Transient-1-procs .................***Failed    0.08 sec
        Start 108: Shape_Sensitivity_Circle_Sweep_Thermoelastic_Transient-1-procs
108/128 Test #108: Shape_Sensitivity_Circle_Sweep_Thermoelastic_Transient-1-procs ...***Failed    0.07 sec
        Start 109: Shape_Sensitivity_Circle_Sweep_Thermoelastic-1-procs
109/128 Test #109: Shape_Sensitivity_Circle_Sweep_Thermoelastic-1-procs .............***Failed    0.08 sec
        Start 110: Shape_Sensitivity_Circle_Sweep_Thermoelastic-2-procs
110/128 Test #110: Shape_Sensitivity_Circle_Sweep_Thermoelastic-2-procs .............***Failed    0.07 sec
        Start 111: Shape_Sensitivity_Two_Material_Sweep_Thermoelastic-1-procs
111/128 Test #111: Shape_Sensitivity_Two_Material_Sweep_Thermoelastic-1-procs .......***Failed    0.08 sec
        Start 112: SA_Cut_Bar_Static-1-procs
112/128 Test #112: SA_Cut_Bar_Static-1-procs ........................................***Failed    0.08 sec
        Start 113: SA_Cut_PCBar_Transient-1-procs
113/128 Test #113: SA_Cut_PCBar_Transient-1-procs ...................................***Failed    0.08 sec
        Start 114: HeatMethod-1-procs
114/128 Test #114: HeatMethod-1-procs ...............................................***Failed    0.07 sec
        Start 115: SA_Cluster_Measure-1-procs
115/128 Test #115: SA_Cluster_Measure-1-procs .......................................***Failed    0.08 sec
        Start 116: Channel2D-1-procs
116/128 Test #116: Channel2D-1-procs ................................................***Failed    0.07 sec
        Start 117: Channel2D-3-procs
117/128 Test #117: Channel2D-3-procs ................................................***Failed    0.08 sec
        Start 118: ChannelTurbulent2D-1-procs
118/128 Test #118: ChannelTurbulent2D-1-procs .......................................***Failed    0.08 sec
        Start 119: ChannelTurbulent2D-3-procs
119/128 Test #119: ChannelTurbulent2D-3-procs .......................................***Failed    0.08 sec
        Start 120: Contact_Sensitivity_Test-1-procs
120/128 Test #120: Contact_Sensitivity_Test-1-procs .................................***Failed    0.08 sec
        Start 121: Bedding_Sensitivity_Test-1-procs
121/128 Test #121: Bedding_Sensitivity_Test-1-procs .................................***Failed    0.08 sec
        Start 122: Bedding_Sensitivity_Test-4-procs
122/128 Test #122: Bedding_Sensitivity_Test-4-procs .................................***Failed    0.07 sec
        Start 123: One_Element_Mat_Geo_Pdv_sweep-1-procs
123/128 Test #123: One_Element_Mat_Geo_Pdv_sweep-1-procs ............................***Failed    0.07 sec
        Start 124: uBend_2D_Optimization-1-procs
124/128 Test #124: uBend_2D_Optimization-1-procs ....................................***Failed    0.08 sec
        Start 125: uBend_2D_Optimization-4-procs
125/128 Test #125: uBend_2D_Optimization-4-procs ....................................***Failed    0.07 sec
        Start 126: Image_Bear-1-procs
126/128 Test #126: Image_Bear-1-procs ...............................................***Failed    0.08 sec
        Start 127: OBJ_Sphere-1-procs
127/128 Test #127: OBJ_Sphere-1-procs ...............................................***Failed    0.07 sec
        Start 128: Pre_Defined_Diamond-1-procs
128/128 Test #128: Pre_Defined_Diamond-1-procs ......................................***Failed    0.08 sec

59% tests passed, 52 tests failed out of 128

Total Test time (real) = 1727.92 sec

The following tests FAILED:
	 35 - GEN-test-1-procs (Failed)
	 36 - GEN-test-2-procs (Failed)
	 37 - GEN-test-4-procs (Failed)
	 44 - WRK-test-1-procs (Failed)
	 65 - VIS-test-1-procs (Failed)
	 68 - OPT-test-1-procs (Failed)
	 69 - OPT-test-2-procs (Failed)
	 70 - OPT-test-4-procs (Failed)
	 85 - HeatConduction-1-procs (Failed)
	 86 - STK_XTK_HeatConduction-1-procs (Failed)
	 87 - Laplace-1-procs (Failed)
	 88 - Laplace-4-procs (Failed)
	 89 - Thick_Pressure_Vessel-1-procs (Failed)
	 90 - Thick_Pressure_Vessel-4-procs (Failed)
	 91 - Two_Bar_Truss-1-procs (Failed)
	 92 - Bar_Lin_Disp_Quad_Diff-1-procs (Failed)
	 93 - Beam_Temperature_Field-1-procs (Failed)
	 94 - Axisymmetric_Problem-1-procs (Failed)
	 95 - Zienkiewicz_Zhu_Elemental_Field-1-procs (Failed)
	 96 - single_element (Failed)
	 97 - AxisymmetricProblem-1-procs (Failed)
	 98 - Cantilever_Eigen-1-procs (Failed)
	 99 - Heated_Channel_2D-1-procs (Failed)
	100 - Channel_2D_Static-1-procs (Failed)
	101 - Channel_2D_Static-2-procs (Failed)
	102 - Couette_Flow_Static-1-procs (Failed)
	103 - Couette_Flow_Static-2-procs (Failed)
	104 - Oscillator-1-procs (Failed)
	105 - Shape_Sensitivity_Sweep-1-procs (Failed)
	106 - Shape_Sensitivity_Bspline-1-procs (Failed)
	107 - Shape_Sensitivity_Circle_Sweep_Transient-1-procs (Failed)
	108 - Shape_Sensitivity_Circle_Sweep_Thermoelastic_Transient-1-procs (Failed)
	109 - Shape_Sensitivity_Circle_Sweep_Thermoelastic-1-procs (Failed)
	110 - Shape_Sensitivity_Circle_Sweep_Thermoelastic-2-procs (Failed)
	111 - Shape_Sensitivity_Two_Material_Sweep_Thermoelastic-1-procs (Failed)
	112 - SA_Cut_Bar_Static-1-procs (Failed)
	113 - SA_Cut_PCBar_Transient-1-procs (Failed)
	114 - HeatMethod-1-procs (Failed)
	115 - SA_Cluster_Measure-1-procs (Failed)
	116 - Channel2D-1-procs (Failed)
	117 - Channel2D-3-procs (Failed)
	118 - ChannelTurbulent2D-1-procs (Failed)
	119 - ChannelTurbulent2D-3-procs (Failed)
	120 - Contact_Sensitivity_Test-1-procs (Failed)
	121 - Bedding_Sensitivity_Test-1-procs (Failed)
	122 - Bedding_Sensitivity_Test-4-procs (Failed)
	123 - One_Element_Mat_Geo_Pdv_sweep-1-procs (Failed)
	124 - uBend_2D_Optimization-1-procs (Failed)
	125 - uBend_2D_Optimization-4-procs (Failed)
	126 - Image_Bear-1-procs (Failed)
	127 - OBJ_Sphere-1-procs (Failed)
	128 - Pre_Defined_Diamond-1-procs (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/moris/spack-build-qmq4xef/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Engine test location is /projects/NT_Morph/engine/spack-build-hj3oug7

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-hj3oug7
Failed to change working directory to "/projects/NT_Morph/engine/spack-build-hj3oug7" : No such file or directory

Test location is /projects/NT_Morph/morphormtests/spack-build-ueqobxt

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-ueqobxt
Failed to change working directory to "/projects/NT_Morph/morphormtests/spack-build-ueqobxt" : No such file or directory
cp: cannot stat '/projects/NT_Morph/engine/spack-build-hj3oug7/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/spack-build-ueqobxt/Testing/Temporary/LastTest.log': No such file or directory
Building MORIS-Free Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk
 -   uabuvft  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   gfy5iif      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   q3nisg2      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  pjsegbj          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  hfknl4q          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x4idts6              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zoo5oj7          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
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
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [6/72]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cc/cc4b893acf645c9d4b698e9a0f08ca8846aa5d6c68275c14c3e7949c24109454.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 16.17s.  Install: 56.40s.  Post-install: 2.65s.  Total: 1m 15.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-sy65nolmvegfb4piqqmxx4z5fiqc5qpg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
==> Installing pmix-5.0.1-mi5ukvv4ownibc75c46xq2qmofmnlfmb [55/72]
==> No binary for pmix-5.0.1-mi5ukvv4ownibc75c46xq2qmofmnlfmb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-mi5ukvv4ownibc75c46xq2qmofmnlfmb
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 38.24s.  Build: 1m 5.54s.  Install: 6.59s.  Post-install: 0.19s.  Total: 1m 51.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-mi5ukvv4ownibc75c46xq2qmofmnlfmb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-zoo5oj765l5d26uo5544x4k3jmwzmpki
==> Installing openmpi-5.0.1-t5iy5ilz56aovy3b6aoannklyp2r4iqu [62/72]
==> No binary for openmpi-5.0.1-t5iy5ilz56aovy3b6aoannklyp2r4iqu found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.1.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openmpi/accelerator-build-components-as-dso-s-by-default.patch
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.1-t5iy5ilz56aovy3b6aoannklyp2r4iqu
  Stage: 5.71s.  Autoreconf: 1m 29.41s.  Configure: 2m 28.48s.  Build: 2m 24.99s.  Install: 25.92s.  Post-install: 0.50s.  Total: 6m 55.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.1-t5iy5ilz56aovy3b6aoannklyp2r4iqu
==> Installing parmetis-4.0.3-pbr75knr4eczmjsueqfgv7qstkjfjup5 [63/72]
==> No binary for parmetis-4.0.3-pbr75knr4eczmjsueqfgv7qstkjfjup5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-pbr75knr4eczmjsueqfgv7qstkjfjup5
  Stage: 0.12s.  Cmake: 0.84s.  Build: 1.56s.  Install: 0.17s.  Post-install: 0.07s.  Total: 2.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-pbr75knr4eczmjsueqfgv7qstkjfjup5
==> Installing parallel-netcdf-1.12.3-wmff4xligi5ogebpii7twxrg7tlf6p6p [64/72]
==> No binary for parallel-netcdf-1.12.3-wmff4xligi5ogebpii7twxrg7tlf6p6p found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-wmff4xligi5ogebpii7twxrg7tlf6p6p
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 30.98s.  Build: 35.07s.  Install: 1.60s.  Post-install: 0.09s.  Total: 1m 7.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-wmff4xligi5ogebpii7twxrg7tlf6p6p
==> Installing hdf5-1.12.2-fr3byub3ngejzmyr34kttnnejzdoiocr [65/72]
==> No binary for hdf5-1.12.2-fr3byub3ngejzmyr34kttnnejzdoiocr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-fr3byub3ngejzmyr34kttnnejzdoiocr
  Stage: 0.29s.  Cmake: 28.75s.  Build: 22.05s.  Install: 0.69s.  Post-install: 0.19s.  Total: 52.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-fr3byub3ngejzmyr34kttnnejzdoiocr
==> Installing matio-1.5.17-mxdfvok2rzinph6drppzw2uriuasugfs [66/72]
==> No binary for matio-1.5.17-mxdfvok2rzinph6drppzw2uriuasugfs found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-mxdfvok2rzinph6drppzw2uriuasugfs
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 9.84s.  Build: 15.60s.  Install: 0.37s.  Post-install: 0.07s.  Total: 26.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-mxdfvok2rzinph6drppzw2uriuasugfs
==> Installing netcdf-c-4.9.2-fe64s6r7e7cirb7xmza24znxhcydwp6b [67/72]
==> No binary for netcdf-c-4.9.2-fe64s6r7e7cirb7xmza24znxhcydwp6b found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-fe64s6r7e7cirb7xmza24znxhcydwp6b
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 29.25s.  Build: 15.25s.  Install: 2.02s.  Post-install: 0.08s.  Total: 47.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-fe64s6r7e7cirb7xmza24znxhcydwp6b
==> Installing cgns-4.4.0-a5o267cwfiyiefzr4ehyeuoquluzoslg [68/72]
==> No binary for cgns-4.4.0-a5o267cwfiyiefzr4ehyeuoquluzoslg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-a5o267cwfiyiefzr4ehyeuoquluzoslg
  Stage: 0.06s.  Cmake: 2.44s.  Build: 26.51s.  Install: 0.31s.  Post-install: 0.07s.  Total: 29.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-a5o267cwfiyiefzr4ehyeuoquluzoslg
==> Installing trilinos-15.0.0-oibn5kht6ors3roafz6uabwdv3yb76px [69/72]
==> No binary for trilinos-15.0.0-oibn5kht6ors3roafz6uabwdv3yb76px found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-oibn5kht6ors3roafz6uabwdv3yb76px
  Stage: 3.08s.  Cmake: 18.24s.  Build: 11m 7.89s.  Install: 3.66s.  Post-install: 1.41s.  Total: 11m 35.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-oibn5kht6ors3roafz6uabwdv3yb76px
==> Installing platoengine-develop-q3nisg2uplzfrkj373sipypuo3du2vpp [70/72]
==> No binary for platoengine-develop-q3nisg2uplzfrkj373sipypuo3du2vpp found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-q3nisg2uplzfrkj373sipypuo3du2vpp
  Stage: 0.00s.  Cmake: 3.96s.  Build: 1m 39.92s.  Install: 0.64s.  Post-install: 0.25s.  Total: 1m 45.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-q3nisg2uplzfrkj373sipypuo3du2vpp
==> Installing platoanalyze-develop-gfy5iif3i4d3xvhx3nnssm4gaw3imlso [71/72]
==> No binary for platoanalyze-develop-gfy5iif3i4d3xvhx3nnssm4gaw3imlso found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-gfy5iif3i4d3xvhx3nnssm4gaw3imlso
  Stage: 0.00s.  Cmake: 3.17s.  Build: 7m 17.60s.  Install: 0.84s.  Post-install: 0.28s.  Total: 7m 22.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-gfy5iif3i4d3xvhx3nnssm4gaw3imlso
==> Installing morphormtests-main-uabuvftcsflbcrs5jcdgybjjfqz2zrm5 [72/72]
==> No binary for morphormtests-main-uabuvftcsflbcrs5jcdgybjjfqz2zrm5 found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-uabuvftcsflbcrs5jcdgybjjfqz2zrm5
  Stage: 0.00s.  Cmake: 2.79s.  Build: 2m 22.60s.  Install: 0.30s.  Post-install: 0.11s.  Total: 2m 26.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-uabuvftcsflbcrs5jcdgybjjfqz2zrm5
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-q3nisg2

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-q3nisg2
Test project /projects/NT_Morph/engine/spack-build-q3nisg2
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.84 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.11 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.11 sec*proc (1 test)
small    =   1.07 sec*proc (4 tests)

Total Test time (real) =  15.19 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-uabuvft

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-uabuvft
Test project /projects/NT_Morph/morphormtests/spack-build-uabuvft
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.01 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    8.10 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................   Passed    8.01 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  141.63 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    4.80 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   38.66 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.80 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   50.46 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  115.27 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.04 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  276.97 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  128.05 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  128.28 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    0.66 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    0.91 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    0.88 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    0.66 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   34.20 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................   Passed  848.83 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  1675.05 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    6.33 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   78.59 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    0.88 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    0.26 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    0.22 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    0.24 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    0.26 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    0.21 sec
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
large     = 2002.47 sec*proc (3 tests)
medium    = 483.57 sec*proc (8 tests)
small     =  20.18 sec*proc (3 tests)

Total Test time (real) = 3563.71 sec

The following tests FAILED:
	 11 - Analyze_DisplacementCriterion_MMA (Failed)
	 14 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 15 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 16 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 17 - Analyze_Uncertain_Load_OC (Failed)
	 23 - Analyze_ParallelESP_MMA (Failed)
	 24 - runPlatoMathHelpersUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-uabuvft/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   y5cqiaa  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   qwrq4my      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   5o36tni      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  pjsegbj          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  hfknl4q          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x4idts6              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zoo5oj7          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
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
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kgqyi4t26y7rv4boq6xqgdp2jsqqblqr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-g42qg67xlizky26gmv43kxvvgbkq6fdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-4i5e5kinke52zsuv7iqy4ya5ivb4htem
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-abtgnbd4oufpb6wb7gjydf4x53idpxd3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-u6up6scafg2lpxdf2yppwwcrl476fc6m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-pjsegbjr7uxaljjobftu4ucpahbimmhi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-bq3wjxofd46mpm3yrhszmd327vjxs7x6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-x4idts6mqkjaas4iwp65x2nf5d7gvskm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-e4j5afxikgw2y6lxhyzqjyjnadfsajeh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ubd25kr5pqfjnhsxw7jz6dspfvflmwdf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-63w7jcvcrsopi56dm7vecfyayjpcwo6x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ahdhuhgrlqcopj7ka3qxnpojtqss7aaf
==> Installing cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4 [45/75]
==> No binary for cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4
  Stage: 1m 25.06s.  Install: 2m 5.79s.  Post-install: 7.98s.  Total: 3m 38.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hfknl4qtl3x6uohoyhz4yibvrcogaofp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-6rycallhfst7vxglsapbfiilmevocmp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rh56njnno3nt3f3reqfibltwg7kqm7tq
==> Installing hwloc-2.9.1-qczzogw4ntabfw3yxceyh6265sr4244f [52/75]
==> No binary for hwloc-2.9.1-qczzogw4ntabfw3yxceyh6265sr4244f found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-qczzogw4ntabfw3yxceyh6265sr4244f
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 2m 7.54s.  Build: 6.27s.  Install: 1.45s.  Post-install: 0.14s.  Total: 2m 15.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-qczzogw4ntabfw3yxceyh6265sr4244f
==> Installing kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy [53/75]
==> No binary for kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy
  Stage: 1.06s.  Install: 0.00s.  Post-install: 0.04s.  Total: 1.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ya74ooh4jpctup33a6lkj6ogxtp4l3dd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-wbxmc5bxoyfr27ekuzs5pjsau5s7bbrr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a
==> Installing pmix-5.0.1-pgoenvq5zhddidrt2o57zuasjxb7k2tv [57/75]
==> No binary for pmix-5.0.1-pgoenvq5zhddidrt2o57zuasjxb7k2tv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-pgoenvq5zhddidrt2o57zuasjxb7k2tv
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 38.76s.  Build: 1m 5.66s.  Install: 6.61s.  Post-install: 0.13s.  Total: 1m 51.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-pgoenvq5zhddidrt2o57zuasjxb7k2tv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-2rlyiu4pj2ryzwpbtbtrxb3cpwjlacme
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-gkq3xazr5e25aktqjzld3sxrfapd4m3s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-b6m34ocoj7nyfajbzsiuywpyhqrcsltj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-zoo5oj765l5d26uo5544x4k3jmwzmpki
==> Installing openmpi-5.0.1-ezilhyi52mgwqpkychsqjpeurwq5jx4a [64/75]
==> No binary for openmpi-5.0.1-ezilhyi52mgwqpkychsqjpeurwq5jx4a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e3/e357043e65fd1b956a47d0dae6156a90cf0e378df759364936c1781f1a25ef80.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openmpi/accelerator-build-components-as-dso-s-by-default.patch
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.1-ezilhyi52mgwqpkychsqjpeurwq5jx4a
  Stage: 4.09s.  Autoreconf: 1m 29.82s.  Configure: 2m 28.91s.  Build: 2m 25.02s.  Install: 26.12s.  Post-install: 0.50s.  Total: 6m 54.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.1-ezilhyi52mgwqpkychsqjpeurwq5jx4a
==> Installing parallel-netcdf-1.12.3-edug7eaqilb3lsdtut2djxvf7qrc6ds3 [65/75]
==> No binary for parallel-netcdf-1.12.3-edug7eaqilb3lsdtut2djxvf7qrc6ds3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-edug7eaqilb3lsdtut2djxvf7qrc6ds3
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.53s.  Build: 35.12s.  Install: 1.59s.  Post-install: 0.09s.  Total: 1m 8.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-edug7eaqilb3lsdtut2djxvf7qrc6ds3
==> Installing hdf5-1.12.2-kerbvnu3rfo7ysg6jx6jb4rxsxs6wxvc [66/75]
==> No binary for hdf5-1.12.2-kerbvnu3rfo7ysg6jx6jb4rxsxs6wxvc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-kerbvnu3rfo7ysg6jx6jb4rxsxs6wxvc
  Stage: 0.30s.  Cmake: 30.59s.  Build: 22.13s.  Install: 0.71s.  Post-install: 0.19s.  Total: 54.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-kerbvnu3rfo7ysg6jx6jb4rxsxs6wxvc
==> Installing parmetis-4.0.3-mjfa4uao7lzltmnte5q3mqfg77tb5mot [67/75]
==> No binary for parmetis-4.0.3-mjfa4uao7lzltmnte5q3mqfg77tb5mot found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-mjfa4uao7lzltmnte5q3mqfg77tb5mot
  Stage: 0.10s.  Cmake: 0.88s.  Build: 1.61s.  Install: 0.16s.  Post-install: 0.07s.  Total: 2.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-mjfa4uao7lzltmnte5q3mqfg77tb5mot
==> Installing amgx-2.3.0-o6y5qba4iehmbdjqkjxpklsx6n2rt47v [68/75]
==> No binary for amgx-2.3.0-o6y5qba4iehmbdjqkjxpklsx6n2rt47v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-o6y5qba4iehmbdjqkjxpklsx6n2rt47v
  Stage: 0.81s.  Cmake: 4.72s.  Build: 3m 35.70s.  Install: 1.42s.  Post-install: 0.71s.  Total: 3m 43.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-o6y5qba4iehmbdjqkjxpklsx6n2rt47v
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
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 29.84s.  Build: 23.09s.  Install: 2.03s.  Post-install: 0.08s.  Total: 55.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-x3rkllxelvxliad6y7pbhjrcfnbvgkd2
==> Installing cgns-4.4.0-xdfkxepoah7ln2fxfmzr5rdfugzzedkf [70/75]
==> No binary for cgns-4.4.0-xdfkxepoah7ln2fxfmzr5rdfugzzedkf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-xdfkxepoah7ln2fxfmzr5rdfugzzedkf
  Stage: 0.06s.  Cmake: 2.59s.  Build: 26.61s.  Install: 0.31s.  Post-install: 0.07s.  Total: 29.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xdfkxepoah7ln2fxfmzr5rdfugzzedkf
==> Installing matio-1.5.17-w3uxv36fexpcsk4gvpefdc5vnigqcwsu [71/75]
==> No binary for matio-1.5.17-w3uxv36fexpcsk4gvpefdc5vnigqcwsu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-w3uxv36fexpcsk4gvpefdc5vnigqcwsu
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 10.15s.  Build: 15.69s.  Install: 0.36s.  Post-install: 0.07s.  Total: 26.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-w3uxv36fexpcsk4gvpefdc5vnigqcwsu
==> Installing trilinos-15.0.0-7iuos6uemgkjtpfrndywd3uoda6onywk [72/75]
==> No binary for trilinos-15.0.0-7iuos6uemgkjtpfrndywd3uoda6onywk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-7iuos6uemgkjtpfrndywd3uoda6onywk
  Stage: 2.73s.  Cmake: 50.00s.  Build: 29m 34.01s.  Install: 4.78s.  Post-install: 1.68s.  Total: 30m 33.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-7iuos6uemgkjtpfrndywd3uoda6onywk
==> Installing platoengine-develop-5o36tniofb44erwmnh6q3cgxs74wkrrl [73/75]
==> No binary for platoengine-develop-5o36tniofb44erwmnh6q3cgxs74wkrrl found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-5o36tniofb44erwmnh6q3cgxs74wkrrl
  Stage: 0.00s.  Cmake: 10.61s.  Build: 3m 43.76s.  Install: 0.72s.  Post-install: 0.33s.  Total: 3m 55.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5o36tniofb44erwmnh6q3cgxs74wkrrl
==> Installing platoanalyze-develop-qwrq4my7o3l4pqyq3ym6xfxv4j55jxok [74/75]
==> No binary for platoanalyze-develop-qwrq4my7o3l4pqyq3ym6xfxv4j55jxok found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-qwrq4my7o3l4pqyq3ym6xfxv4j55jxok
  Stage: 0.00s.  Cmake: 3.82s.  Build: 19m 54.29s.  Install: 1.30s.  Post-install: 0.73s.  Total: 20m 0.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-qwrq4my7o3l4pqyq3ym6xfxv4j55jxok
==> Installing morphormtests-main-y5cqiaabj6ihalx4osawk727c47mxxis [75/75]
==> No binary for morphormtests-main-y5cqiaabj6ihalx4osawk727c47mxxis found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-y5cqiaabj6ihalx4osawk727c47mxxis
  Stage: 0.00s.  Cmake: 10.54s.  Build: 5m 26.85s.  Install: 0.36s.  Post-install: 0.11s.  Total: 5m 38.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-y5cqiaabj6ihalx4osawk727c47mxxis
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-5o36tni

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-5o36tni
Test project /projects/NT_Morph/engine/spack-build-5o36tni
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.20 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.25 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.26 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   21.64 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  21.64 sec*proc (1 test)
small    =   1.71 sec*proc (4 tests)

Total Test time (real) =  23.36 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-y5cqiaa

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-y5cqiaa
Test project /projects/NT_Morph/morphormtests/spack-build-y5cqiaa
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.02 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    5.00 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................***Failed    1.60 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  101.34 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    7.14 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   33.85 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.01 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   31.80 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed   58.23 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.21 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  797.78 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   73.16 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   73.35 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.93 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    2.89 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    2.71 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    1.73 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   63.75 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................   Passed  402.33 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  783.42 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    7.25 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   42.03 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    2.00 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    1.25 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    1.89 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    1.18 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    1.22 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    1.14 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    1.15 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.26 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    1.18 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    1.20 sec
      Start 33: runElementUnitTests
33/37 Test #33: runElementUnitTests ...................................   Passed    1.15 sec
      Start 34: runPlatoMathTypesUnitTests
34/37 Test #34: runPlatoMathTypesUnitTests ............................   Passed    0.25 sec
      Start 35: runTensorNormUnitTests
35/37 Test #35: runTensorNormUnitTests ................................   Passed    0.26 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/37 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.26 sec
      Start 37: BamG_UnitTester
37/37 Test #37: BamG_UnitTester .......................................   Passed    0.02 sec

78% tests passed, 8 tests failed out of 37

Label Time Summary:
large     = 1612.99 sec*proc (3 tests)
medium    = 303.58 sec*proc (8 tests)
small     =  21.47 sec*proc (3 tests)

Total Test time (real) = 2519.97 sec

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
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-y5cqiaa/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
