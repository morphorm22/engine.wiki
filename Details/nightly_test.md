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
==> Adding morphormtests@main ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+xtk
 -   a5jca4d  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   4kyoie5      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   t5v6552          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6nj4vzc              ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   242bn3l          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5pwmol4      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   yv54vcz          ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qpvwsqw              ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   smhnojc              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2v6x3sn              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qvi65x                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   pritnae                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   spjyjm4                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   c5xhln4                      ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
 -   7npwavw              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   3zjioyy              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   n4ee3r6              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uvnxn77              ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mrkhzlh      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ndv5sqm          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~singularity~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   cewfdpk              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   3whvhgn                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hylevcp              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qk72fbv                  ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   p23xl2e                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   osr4uyn                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   diwpe2l              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cgwmpd6              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e4tvhus                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gubc4mc                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   thahrut                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   6sz6bom                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lfdt7jt              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   5alopfs              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   sjrxq2l      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   oddkmbz          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   3zrmi5h          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   5wut5sm          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   qiinyec              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ish3hyq              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ae4yi2c              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   udakkgo              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   7ba3vnv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   o5mghew                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   4s5q6d7                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   d5jaowx              ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   rpy43d6              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xjbhinp              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   mbzkyll              ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zuegacu                  ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   jbwnfzx                  ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   xbjk4os                      ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   g34yjjm                      ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dicx4l6              ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   g5ee5ub      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   gqee4bl          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   74psldm          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   yr4rj4q          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mc2mmgt              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   j2mpcyh          ^moris@main%gcc@11.4.0~debug+default~examples~gcmma~ipo~lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   4pb3lhc              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   7hm565w              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   zm22zo3              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   rfcyyq3              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   x4fvyg6          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jrmvivy          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   szeandf              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   isejfl3              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   e7ruqxc                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cqlgiuh              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rmfb66g              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   3jdk3uh                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   kgfwh4p                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   wvgvwg3              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th [1/68]
==> No binary for gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
  Stage: 0.00s.  Install: 0.10s.  Post-install: 0.06s.  Total: 0.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq [2/68]
==> No binary for boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
  Stage: 18.93s.  Install: 1m 24.46s.  Post-install: 1.86s.  Total: 1m 45.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [3/68]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.64s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [4/68]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.78s.  Install: 18.17s.  Post-install: 0.03s.  Total: 19.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [5/68]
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
  Stage: 1.71s.  Autoreconf: 0.00s.  Configure: 22.69s.  Build: 5.65s.  Install: 0.87s.  Post-install: 0.05s.  Total: 31.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 [6/68]
==> No binary for zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
  Stage: 2.04s.  Autoreconf: 0.00s.  Configure: 4.90s.  Build: 0.98s.  Install: 0.33s.  Post-install: 0.04s.  Total: 8.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
==> Installing xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk [7/68]
==> No binary for xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 13.00s.  Build: 3.65s.  Install: 2.47s.  Post-install: 0.06s.  Total: 20.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [8/68]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.87s.  Autoreconf: 0.00s.  Configure: 22.36s.  Build: 7.92s.  Install: 1.35s.  Post-install: 0.06s.  Total: 32.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [9/68]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 5.31s.  Build: 1.27s.  Install: 0.43s.  Post-install: 0.04s.  Total: 7.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [10/68]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.74s.  Autoreconf: 0.00s.  Configure: 1m 1.18s.  Build: 3.43s.  Install: 1.74s.  Post-install: 0.05s.  Total: 1m 7.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [11/68]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.51s.  Edit: 0.00s.  Build: 1.38s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc [12/68]
==> No binary for autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 1.56s.  Build: 0.04s.  Install: 0.22s.  Post-install: 0.09s.  Total: 2.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [13/68]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.48s.  Edit: 0.71s.  Build: 0.52s.  Install: 0.15s.  Post-install: 0.04s.  Total: 1.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [14/68]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 7.70s.  Build: 0.86s.  Install: 0.24s.  Post-install: 0.04s.  Total: 9.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [15/68]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.71s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.17s.  Post-install: 0.04s.  Total: 13.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [16/68]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.05s.  Total: 2.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7 [17/68]
==> No binary for pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
  Stage: 0.41s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
==> Installing diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j [18/68]
==> No binary for diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 41.46s.  Build: 1.76s.  Install: 0.95s.  Post-install: 0.05s.  Total: 44.94s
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
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 15.76s.  Build: 3.08s.  Install: 0.59s.  Post-install: 0.04s.  Total: 20.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
==> Installing ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4 [20/68]
==> No binary for ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 40.00s.  Build: 14.42s.  Install: 6.95s.  Post-install: 0.36s.  Total: 1m 2.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4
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
  Stage: 1.73s.  Autoreconf: 0.00s.  Configure: 9.36s.  Build: 5.16s.  Install: 0.53s.  Post-install: 0.11s.  Total: 16.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
==> Installing bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw [22/68]
==> No binary for bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
  Stage: 0.54s.  Install: 1.86s.  Post-install: 0.09s.  Total: 2.52s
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
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 52.89s.  Build: 3.46s.  Install: 1.04s.  Post-install: 0.10s.  Total: 58.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
==> Installing readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc [24/68]
==> No binary for readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc
  Stage: 0.98s.  Autoreconf: 0.00s.  Configure: 10.04s.  Build: 1.11s.  Install: 0.20s.  Post-install: 0.10s.  Total: 12.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc
==> Installing libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc [25/68]
==> No binary for libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 11.04s.  Build: 1.91s.  Install: 0.35s.  Post-install: 0.09s.  Total: 13.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc
==> Installing tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o [26/68]
==> No binary for tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 49.11s.  Build: 3.84s.  Install: 0.93s.  Post-install: 0.10s.  Total: 54.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
==> Installing libtool-2.4.7-osr4uynlrir2zeszz2lqggk26q2ilayf [27/68]
==> No binary for libtool-2.4.7-osr4uynlrir2zeszz2lqggk26q2ilayf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-osr4uynlrir2zeszz2lqggk26q2ilayf
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 12.14s.  Build: 1.58s.  Install: 0.86s.  Post-install: 0.10s.  Total: 15.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-osr4uynlrir2zeszz2lqggk26q2ilayf
==> Installing gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok [28/68]
==> No binary for gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 8.78s.  Build: 2.30s.  Install: 1.10s.  Post-install: 0.04s.  Total: 12.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
==> Installing gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj [29/68]
==> No binary for gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
  Stage: 3.31s.  Autoreconf: 0.00s.  Configure: 2m 49.96s.  Build: 1m 58.73s.  Install: 28.64s.  Post-install: 0.32s.  Total: 5m 21.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
==> Installing libpciaccess-0.17-3whvhgnp6xo3tfggwgl75etioo34ocbs [30/68]
==> No binary for libpciaccess-0.17-3whvhgnp6xo3tfggwgl75etioo34ocbs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-3whvhgnp6xo3tfggwgl75etioo34ocbs
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 8.29s.  Build: 1.19s.  Install: 0.35s.  Post-install: 0.03s.  Total: 10.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-3whvhgnp6xo3tfggwgl75etioo34ocbs
==> Installing perl-5.38.0-lfdt7jtuvuha5sijidbppoisv7diidc7 [31/68]
==> No binary for perl-5.38.0-lfdt7jtuvuha5sijidbppoisv7diidc7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-lfdt7jtuvuha5sijidbppoisv7diidc7/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-lfdt7jtuvuha5sijidbppoisv7diidc7/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-lfdt7jtuvuha5sijidbppoisv7diidc7
  Stage: 1.81s.  Configure: 1m 13.92s.  Build: 25.15s.  Install: 15.20s.  Post-install: 0.37s.  Total: 1m 56.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-lfdt7jtuvuha5sijidbppoisv7diidc7
==> Installing hwloc-2.9.1-cewfdpksqmmkzerwpjig3cjd3xle66lo [32/68]
==> No binary for hwloc-2.9.1-cewfdpksqmmkzerwpjig3cjd3xle66lo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-cewfdpksqmmkzerwpjig3cjd3xle66lo
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 23.86s.  Build: 6.13s.  Install: 1.44s.  Post-install: 0.10s.  Total: 32.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-cewfdpksqmmkzerwpjig3cjd3xle66lo
==> Installing texinfo-7.0.3-g34yjjmtwl6iyy45juvhgqcqdoj266w3 [33/68]
==> No binary for texinfo-7.0.3-g34yjjmtwl6iyy45juvhgqcqdoj266w3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-g34yjjmtwl6iyy45juvhgqcqdoj266w3
  Stage: 1.06s.  Autoreconf: 0.00s.  Configure: 36.63s.  Build: 3.93s.  Install: 1.72s.  Post-install: 0.10s.  Total: 43.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-g34yjjmtwl6iyy45juvhgqcqdoj266w3
==> Installing openblas-0.3.25-d5jaowx2hiunx7j4xdesljrrzebpujll [34/68]
==> No binary for openblas-0.3.25-d5jaowx2hiunx7j4xdesljrrzebpujll found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.25/OpenBLAS-0.3.25.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.25-d5jaowx2hiunx7j4xdesljrrzebpujll
  Stage: 2.60s.  Edit: 0.00s.  Build: 1m 15.47s.  Install: 2.95s.  Post-install: 0.08s.  Total: 1m 21.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-d5jaowx2hiunx7j4xdesljrrzebpujll
==> Installing autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz [35/68]
==> No binary for autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz
  Stage: 2.44s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.29s.  Install: 0.22s.  Post-install: 0.05s.  Total: 4.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz
==> Installing libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf [36/68]
==> No binary for libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 9.79s.  Build: 1.84s.  Install: 0.31s.  Post-install: 0.04s.  Total: 12.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
==> Installing openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef [37/68]
==> No binary for openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
  Stage: 1.17s.  Install: 29.62s.  Post-install: 0.08s.  Total: 30.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
==> Installing bison-3.8.2-gubc4mc3abbbsmf7pdfn3cyx76dzeouq [38/68]
==> No binary for bison-3.8.2-gubc4mc3abbbsmf7pdfn3cyx76dzeouq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-gubc4mc3abbbsmf7pdfn3cyx76dzeouq
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 43.95s.  Build: 1.98s.  Install: 1.65s.  Post-install: 0.07s.  Total: 48.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-gubc4mc3abbbsmf7pdfn3cyx76dzeouq
==> Installing automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne [39/68]
==> No binary for automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 3.49s.  Build: 0.43s.  Install: 0.29s.  Post-install: 0.05s.  Total: 4.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne
==> Installing curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4 [40/68]
==> No binary for curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 36.24s.  Build: 7.01s.  Install: 1.03s.  Post-install: 0.09s.  Total: 45.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
==> Installing krb5-1.20.1-e4tvhusleqyehn5dx5kgtfaymhmcex7o [41/68]
==> No binary for krb5-1.20.1-e4tvhusleqyehn5dx5kgtfaymhmcex7o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-e4tvhusleqyehn5dx5kgtfaymhmcex7o
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 28.63s.  Build: 17.43s.  Install: 2.36s.  Post-install: 0.07s.  Total: 49.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-e4tvhusleqyehn5dx5kgtfaymhmcex7o
==> Installing libevent-2.1.12-hylevcprnw5gjtrevi23z37d4s3pgsyc [42/68]
==> No binary for libevent-2.1.12-hylevcprnw5gjtrevi23z37d4s3pgsyc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-hylevcprnw5gjtrevi23z37d4s3pgsyc
  Stage: 0.55s.  Autoreconf: 4.77s.  Configure: 16.92s.  Build: 3.54s.  Install: 0.77s.  Post-install: 0.05s.  Total: 26.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-hylevcprnw5gjtrevi23z37d4s3pgsyc
==> Installing gmp-6.2.1-zuegacu7f62nahjdhbab5s6uihglwqfk [43/68]
==> No binary for gmp-6.2.1-zuegacu7f62nahjdhbab5s6uihglwqfk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-zuegacu7f62nahjdhbab5s6uihglwqfk
  Stage: 0.67s.  Autoreconf: 5.99s.  Configure: 26.90s.  Build: 11.10s.  Install: 1.05s.  Post-install: 0.04s.  Total: 45.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-zuegacu7f62nahjdhbab5s6uihglwqfk
==> Installing numactl-2.0.14-diwpe2l33itq4ms5wbyrdoqf7ochqlzl [44/68]
==> No binary for numactl-2.0.14-diwpe2l33itq4ms5wbyrdoqf7ochqlzl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-diwpe2l33itq4ms5wbyrdoqf7ochqlzl
  Stage: 0.52s.  Autoreconf: 4.20s.  Configure: 4.85s.  Build: 1.56s.  Install: 0.56s.  Post-install: 0.04s.  Total: 11.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-diwpe2l33itq4ms5wbyrdoqf7ochqlzl
==> Installing cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba [45/68]
==> No binary for cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
  Stage: 3.19s.  Bootstrap: 1m 12.16s.  Build: 1m 10.58s.  Install: 1.71s.  Post-install: 0.41s.  Total: 2m 28.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
==> Installing openssh-9.5p1-cgwmpd6fx6kwbvc5egmmgeyoc6c4q7lj [46/68]
==> No binary for openssh-9.5p1-cgwmpd6fx6kwbvc5egmmgeyoc6c4q7lj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-cgwmpd6fx6kwbvc5egmmgeyoc6c4q7lj
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 52.52s.  Build: 3.12s.  Install: 0.42s.  Post-install: 0.05s.  Total: 56.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-cgwmpd6fx6kwbvc5egmmgeyoc6c4q7lj
==> Installing pmix-4.2.2-5alopfslgueznvk2omom6ofb675kaq2l [47/68]
==> No binary for pmix-4.2.2-5alopfslgueznvk2omom6ofb675kaq2l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-5alopfslgueznvk2omom6ofb675kaq2l
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 40.81s.  Build: 1m 3.87s.  Install: 5.33s.  Post-install: 0.07s.  Total: 1m 51.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-5alopfslgueznvk2omom6ofb675kaq2l
==> Installing mpfr-4.2.0-jbwnfzxr4dp7dhmr6tvuftirwd6eykdz [48/68]
==> No binary for mpfr-4.2.0-jbwnfzxr4dp7dhmr6tvuftirwd6eykdz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-jbwnfzxr4dp7dhmr6tvuftirwd6eykdz
  Stage: 0.81s.  Autoreconf: 9.33s.  Configure: 14.68s.  Build: 5.72s.  Install: 0.59s.  Post-install: 0.05s.  Total: 31.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-jbwnfzxr4dp7dhmr6tvuftirwd6eykdz
==> Installing metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj [49/68]
==> No binary for metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
  Stage: 0.69s.  Cmake: 1.09s.  Build: 1.57s.  Install: 0.19s.  Post-install: 0.04s.  Total: 3.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
==> Installing netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd [50/68]
==> No binary for netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
  Stage: 0.87s.  Cmake: 5.62s.  Build: 32.61s.  Install: 1.09s.  Post-install: 0.06s.  Total: 40.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
==> Installing eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325 [51/68]
==> No binary for eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325
  Stage: 0.78s.  Cmake: 9.69s.  Build: 0.17s.  Install: 0.39s.  Post-install: 0.12s.  Total: 11.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325
==> Installing libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4 [52/68]
==> No binary for libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
  Stage: 0.64s.  Cmake: 0.81s.  Build: 0.90s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
==> Installing superlu-5.3.0-rfcyyq35s24fwghdjzkacyysfw5gc6m5 [53/68]
==> No binary for superlu-5.3.0-rfcyyq35s24fwghdjzkacyysfw5gc6m5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-rfcyyq35s24fwghdjzkacyysfw5gc6m5
  Stage: 0.62s.  Cmake: 1.27s.  Build: 1.53s.  Install: 0.20s.  Post-install: 0.05s.  Total: 3.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-rfcyyq35s24fwghdjzkacyysfw5gc6m5
==> Installing snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u [54/68]
==> No binary for snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
  Stage: 0.29s.  Cmake: 4.12s.  Build: 1.19s.  Install: 0.09s.  Post-install: 0.04s.  Total: 5.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
==> Installing openmpi-4.1.3-ndv5sqmvm4pc6ffq2vqfyyjwzun4z54b [55/68]
==> No binary for openmpi-4.1.3-ndv5sqmvm4pc6ffq2vqfyyjwzun4z54b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-ndv5sqmvm4pc6ffq2vqfyyjwzun4z54b
  Stage: 2.69s.  Autoreconf: 0.00s.  Configure: 3m 22.37s.  Build: 2m 22.08s.  Install: 57.20s.  Post-install: 0.13s.  Total: 6m 44.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ndv5sqmvm4pc6ffq2vqfyyjwzun4z54b
==> Installing suite-sparse-5.13.0-mbzkyll2f73quskjmva5rqjphjowrkqp [56/68]
==> No binary for suite-sparse-5.13.0-mbzkyll2f73quskjmva5rqjphjowrkqp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-mbzkyll2f73quskjmva5rqjphjowrkqp
  Stage: 2.60s.  Install: 18.62s.  Post-install: 0.06s.  Total: 21.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-mbzkyll2f73quskjmva5rqjphjowrkqp
==> Installing c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk [57/68]
==> No binary for c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
  Stage: 0.36s.  Cmake: 0.61s.  Build: 0.86s.  Install: 0.13s.  Post-install: 0.04s.  Total: 2.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
==> Installing hdf5-1.12.2-mrkhzlhq3cxdxqhcqww6s2uqzciinosv [58/68]
==> No binary for hdf5-1.12.2-mrkhzlhq3cxdxqhcqww6s2uqzciinosv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-mrkhzlhq3cxdxqhcqww6s2uqzciinosv
  Stage: 1.26s.  Cmake: 29.13s.  Build: 22.25s.  Install: 0.76s.  Post-install: 0.17s.  Total: 53.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-mrkhzlhq3cxdxqhcqww6s2uqzciinosv
==> Installing parmetis-4.0.3-xjbhinpkbi6dh265dax43ka6pl3wgodr [59/68]
==> No binary for parmetis-4.0.3-xjbhinpkbi6dh265dax43ka6pl3wgodr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-xjbhinpkbi6dh265dax43ka6pl3wgodr
  Stage: 0.79s.  Cmake: 0.85s.  Build: 1.56s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-xjbhinpkbi6dh265dax43ka6pl3wgodr
==> Installing arpack-ng-3.8.0-7hm565wm7zc32svyr6dxgefb32tz6oub [60/68]
==> No binary for arpack-ng-3.8.0-7hm565wm7zc32svyr6dxgefb32tz6oub found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-7hm565wm7zc32svyr6dxgefb32tz6oub
  Stage: 0.54s.  Cmake: 5.95s.  Build: 3.84s.  Install: 0.20s.  Post-install: 0.05s.  Total: 10.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-7hm565wm7zc32svyr6dxgefb32tz6oub
==> Installing parallel-netcdf-1.12.3-rpy43d6gs5tffim7xirrnpbeyw6wppjy [61/68]
==> No binary for parallel-netcdf-1.12.3-rpy43d6gs5tffim7xirrnpbeyw6wppjy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-rpy43d6gs5tffim7xirrnpbeyw6wppjy
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 31.81s.  Build: 33.53s.  Install: 1.67s.  Post-install: 0.07s.  Total: 1m 7.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-rpy43d6gs5tffim7xirrnpbeyw6wppjy
==> Installing matio-1.5.17-ish3hyqfl5523qxgt3fu6rucmzarxw47 [62/68]
==> No binary for matio-1.5.17-ish3hyqfl5523qxgt3fu6rucmzarxw47 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-ish3hyqfl5523qxgt3fu6rucmzarxw47
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 10.01s.  Build: 15.58s.  Install: 0.39s.  Post-install: 0.05s.  Total: 27.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-ish3hyqfl5523qxgt3fu6rucmzarxw47
==> Installing cgns-4.4.0-qiinyecprv2t2t4j2ovzbv5vihzvzbiq [63/68]
==> No binary for cgns-4.4.0-qiinyecprv2t2t4j2ovzbv5vihzvzbiq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-qiinyecprv2t2t4j2ovzbv5vihzvzbiq
  Stage: 0.59s.  Cmake: 2.57s.  Build: 26.71s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qiinyecprv2t2t4j2ovzbv5vihzvzbiq
==> Installing superlu-dist-8.2.1-dicx4l65kd7qqxbo7s4kdzrh2envp7gy [64/68]
==> No binary for superlu-dist-8.2.1-dicx4l65kd7qqxbo7s4kdzrh2envp7gy found: installing from source
==> Fetching https://github.com/xiaoyeli/superlu_dist/archive/v8.2.1.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-dicx4l65kd7qqxbo7s4kdzrh2envp7gy
  Stage: 1.97s.  Cmake: 7.06s.  Build: 9.44s.  Install: 0.37s.  Post-install: 0.08s.  Total: 19.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-dicx4l65kd7qqxbo7s4kdzrh2envp7gy
==> Installing armadillo-9.800.3-4pb3lhcujjnlqbwjb2voqfegdeoksc4o [65/68]
==> No binary for armadillo-9.800.3-4pb3lhcujjnlqbwjb2voqfegdeoksc4o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-4pb3lhcujjnlqbwjb2voqfegdeoksc4o
  Stage: 0.95s.  Cmake: 0.79s.  Build: 0.71s.  Install: 0.14s.  Post-install: 0.10s.  Total: 2.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-4pb3lhcujjnlqbwjb2voqfegdeoksc4o
==> Installing netcdf-c-4.9.2-udakkgouomtec3usgp6bxmklpj75ymij [66/68]
==> No binary for netcdf-c-4.9.2-udakkgouomtec3usgp6bxmklpj75ymij found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-udakkgouomtec3usgp6bxmklpj75ymij
  Stage: 1.71s.  Autoreconf: 0.00s.  Configure: 30.28s.  Build: 15.51s.  Install: 2.03s.  Post-install: 0.06s.  Total: 49.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-udakkgouomtec3usgp6bxmklpj75ymij
==> Installing trilinos-15.0.0-5wut5smnfbjrmx57sn6qboqiw2swnkki [67/68]
==> No binary for trilinos-15.0.0-5wut5smnfbjrmx57sn6qboqiw2swnkki found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-5wut5smnfbjrmx57sn6qboqiw2swnkki
  Stage: 35.81s.  Cmake: 19.07s.  Build: 11m 14.15s.  Install: 3.78s.  Post-install: 1.13s.  Total: 12m 14.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5wut5smnfbjrmx57sn6qboqiw2swnkki
==> Installing moris-main-j2mpcyhyxra5q4oxrk66qj7j7dpsy65e [68/68]
==> No binary for moris-main-j2mpcyhyxra5q4oxrk66qj7j7dpsy65e found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-j2mpcyhyxra5q4oxrk66qj7j7dpsy65e
  Stage: 0.00s.  Cmake: 7.03s.  Build: 4m 25.28s.  Install: 6.13s.  Post-install: 2.60s.  Total: 4m 41.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-j2mpcyhyxra5q4oxrk66qj7j7dpsy65e
==> Updating view at /projects/NT_Morph/.spack-env/view
Building MORIS version of Plato!
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-zuegacu7f62nahjdhbab5s6uihglwqfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-d5jaowx2hiunx7j4xdesljrrzebpujll
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-3whvhgnp6xo3tfggwgl75etioo34ocbs
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [9/79]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.75s.  Configure: 8.36s.  Build: 6.73s.  Install: 0.18s.  Post-install: 0.07s.  Total: 16.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-diwpe2l33itq4ms5wbyrdoqf7ochqlzl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [20/79]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 9.31s.  Build: 1.32s.  Install: 0.49s.  Post-install: 0.10s.  Total: 12.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [22/79]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 6.83s.  Build: 0.78s.  Install: 0.36s.  Post-install: 0.10s.  Total: 8.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-jbwnfzxr4dp7dhmr6tvuftirwd6eykdz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-rfcyyq35s24fwghdjzkacyysfw5gc6m5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [28/79]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 7.03s.  Build: 12.74s.  Install: 1.01s.  Post-install: 0.12s.  Total: 21.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
==> Installing libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o [33/79]
==> No binary for libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 10.32s.  Build: 1.31s.  Install: 0.55s.  Post-install: 0.06s.  Total: 12.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
==> Installing sqlite-3.43.2-n4ee3r6iwfmwpghquswolptoa4wzy36e [36/79]
==> No binary for sqlite-3.43.2-n4ee3r6iwfmwpghquswolptoa4wzy36e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-n4ee3r6iwfmwpghquswolptoa4wzy36e
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 6.47s.  Build: 1m 0.40s.  Install: 0.32s.  Post-install: 0.06s.  Total: 1m 7.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-n4ee3r6iwfmwpghquswolptoa4wzy36e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-mbzkyll2f73quskjmva5rqjphjowrkqp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
==> Installing Tpmumps-3.0.4-mc2mmgtwsspgxywirg3khqport7awlu6 [39/79]
==> No binary for Tpmumps-3.0.4-mc2mmgtwsspgxywirg3khqport7awlu6 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-mc2mmgtwsspgxywirg3khqport7awlu6
  Stage: 1.29s.  Autoreconf: 0.78s.  Configure: 7.23s.  Build: 13.94s.  Install: 0.30s.  Post-install: 0.04s.  Total: 23.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-mc2mmgtwsspgxywirg3khqport7awlu6
==> Installing swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh [40/79]
==> No binary for swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 12.95s.  Build: 4.15s.  Install: 8.03s.  Post-install: 0.12s.  Total: 26.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [42/79]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 28.00s.  Build: 0.92s.  Install: 0.69s.  Post-install: 0.06s.  Total: 30.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
==> Installing expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc [43/79]
==> No binary for expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 9.13s.  Build: 4.99s.  Install: 0.55s.  Post-install: 0.04s.  Total: 15.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-hylevcprnw5gjtrevi23z37d4s3pgsyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
==> Installing ipopt-3.14.5-yr4rj4q3z5dlq3enzr5aso2z3rcdui4r [47/79]
==> No binary for ipopt-3.14.5-yr4rj4q3z5dlq3enzr5aso2z3rcdui4r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-yr4rj4q3z5dlq3enzr5aso2z3rcdui4r
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 14.71s.  Build: 1m 47.18s.  Install: 1.05s.  Post-install: 0.05s.  Total: 2m 3.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-yr4rj4q3z5dlq3enzr5aso2z3rcdui4r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-cewfdpksqmmkzerwpjig3cjd3xle66lo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-5alopfslgueznvk2omom6ofb675kaq2l
==> Installing googletest-1.12.1-74psldmx7rwk2i27yllrb7dc3lqidxwl [52/79]
==> No binary for googletest-1.12.1-74psldmx7rwk2i27yllrb7dc3lqidxwl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-74psldmx7rwk2i27yllrb7dc3lqidxwl
  Stage: 0.65s.  Cmake: 1.40s.  Build: 8.65s.  Install: 0.16s.  Post-install: 0.04s.  Total: 11.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-74psldmx7rwk2i27yllrb7dc3lqidxwl
==> Installing python-3.11.6-yv54vczq3eppr3jyptphooiisucg6ljt [53/79]
==> No binary for python-3.11.6-yv54vczq3eppr3jyptphooiisucg6ljt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-yv54vczq3eppr3jyptphooiisucg6ljt
  Stage: 0.84s.  Configure: 1m 3.27s.  Build: 19.11s.  Install: 10.58s.  Post-install: 1.07s.  Total: 1m 34.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-yv54vczq3eppr3jyptphooiisucg6ljt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-e4tvhusleqyehn5dx5kgtfaymhmcex7o
==> Installing ninja-1.11.1-szeandfqixvvwihmd56nnsjmufqth5cd [55/79]
==> No binary for ninja-1.11.1-szeandfqixvvwihmd56nnsjmufqth5cd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-szeandfqixvvwihmd56nnsjmufqth5cd
  Stage: 0.46s.  Configure: 19.75s.  Install: 0.01s.  Post-install: 0.05s.  Total: 20.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-szeandfqixvvwihmd56nnsjmufqth5cd
==> Installing py-pip-23.1.2-cqlgiuh4fxwh3pe2pmhnrie65kwyfdlh [56/79]
==> No binary for py-pip-23.1.2-cqlgiuh4fxwh3pe2pmhnrie65kwyfdlh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-cqlgiuh4fxwh3pe2pmhnrie65kwyfdlh
  Stage: 0.28s.  Install: 2.20s.  Post-install: 0.16s.  Total: 2.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-cqlgiuh4fxwh3pe2pmhnrie65kwyfdlh
==> Installing esp-121Lin-5pwmol44pifoudounheczgvv36swm2pi [57/79]
==> No binary for esp-121Lin-5pwmol44pifoudounheczgvv36swm2pi found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-5pwmol44pifoudounheczgvv36swm2pi
  Stage: 12.19s.  Install: 0.43s.  Post-install: 0.85s.  Total: 13.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-5pwmol44pifoudounheczgvv36swm2pi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-cgwmpd6fx6kwbvc5egmmgeyoc6c4q7lj
==> Installing py-wheel-0.41.2-wvgvwg3u4l23ekzs7gulji7ujqg7grvu [59/79]
==> No binary for py-wheel-0.41.2-wvgvwg3u4l23ekzs7gulji7ujqg7grvu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-wvgvwg3u4l23ekzs7gulji7ujqg7grvu
  Stage: 0.20s.  Install: 0.54s.  Post-install: 0.04s.  Total: 0.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-wvgvwg3u4l23ekzs7gulji7ujqg7grvu
==> Installing py-setuptools-68.0.0-e7ruqxctjluiju2l62rue6ff6lurtjqr [60/79]
==> No binary for py-setuptools-68.0.0-e7ruqxctjluiju2l62rue6ff6lurtjqr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-e7ruqxctjluiju2l62rue6ff6lurtjqr
  Stage: 0.25s.  Install: 0.82s.  Post-install: 0.09s.  Total: 1.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-e7ruqxctjluiju2l62rue6ff6lurtjqr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ndv5sqmvm4pc6ffq2vqfyyjwzun4z54b
==> Installing py-flit-core-3.9.0-kgfwh4p4m4y65ze6s6it3flnpoubw3zo [62/79]
==> No binary for py-flit-core-3.9.0-kgfwh4p4m4y65ze6s6it3flnpoubw3zo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-kgfwh4p4m4y65ze6s6it3flnpoubw3zo
  Stage: 0.21s.  Install: 0.67s.  Post-install: 0.06s.  Total: 1.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-kgfwh4p4m4y65ze6s6it3flnpoubw3zo
==> Installing py-cython-3.0.4-isejfl3nqkdyojoxyk5jls4ez7fhspbn [63/79]
==> No binary for py-cython-3.0.4-isejfl3nqkdyojoxyk5jls4ez7fhspbn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-isejfl3nqkdyojoxyk5jls4ez7fhspbn
  Stage: 0.64s.  Install: 2m 34.88s.  Post-install: 0.13s.  Total: 2m 35.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-isejfl3nqkdyojoxyk5jls4ez7fhspbn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-7hm565wm7zc32svyr6dxgefb32tz6oub
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-mrkhzlhq3cxdxqhcqww6s2uqzciinosv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-rpy43d6gs5tffim7xirrnpbeyw6wppjy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-xjbhinpkbi6dh265dax43ka6pl3wgodr
==> Installing py-packaging-23.1-3jdk3uhl5sz7ynlqhgbvk4j7odudmt65 [68/79]
==> No binary for py-packaging-23.1-3jdk3uhl5sz7ynlqhgbvk4j7odudmt65 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-3jdk3uhl5sz7ynlqhgbvk4j7odudmt65
  Stage: 0.24s.  Install: 0.65s.  Post-install: 0.04s.  Total: 1.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-3jdk3uhl5sz7ynlqhgbvk4j7odudmt65
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-4pb3lhcujjnlqbwjb2voqfegdeoksc4o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-ish3hyqfl5523qxgt3fu6rucmzarxw47
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qiinyecprv2t2t4j2ovzbv5vihzvzbiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-udakkgouomtec3usgp6bxmklpj75ymij
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-dicx4l65kd7qqxbo7s4kdzrh2envp7gy
==> Installing py-pyproject-metadata-0.7.1-rmfb66glphrdpoqbvqar2ajtxzcj23za [74/79]
==> No binary for py-pyproject-metadata-0.7.1-rmfb66glphrdpoqbvqar2ajtxzcj23za found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-rmfb66glphrdpoqbvqar2ajtxzcj23za
  Stage: 0.34s.  Install: 0.74s.  Post-install: 0.04s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-rmfb66glphrdpoqbvqar2ajtxzcj23za
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5wut5smnfbjrmx57sn6qboqiw2swnkki
==> Installing py-numpy-1.26.3-jrmvivyy3upoygacqumwd2uimx4zn7qu [76/79]
==> No binary for py-numpy-1.26.3-jrmvivyy3upoygacqumwd2uimx4zn7qu found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.3.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.3-jrmvivyy3upoygacqumwd2uimx4zn7qu
  Stage: 1.15s.  Install: 51.68s.  Post-install: 0.23s.  Total: 53.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-jrmvivyy3upoygacqumwd2uimx4zn7qu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-j2mpcyhyxra5q4oxrk66qj7j7dpsy65e
==> Installing nlopt-2.7.0-x4fvyg6zjqtl7lhofnmpuv7zeok2sfsd [78/79]
==> No binary for nlopt-2.7.0-x4fvyg6zjqtl7lhofnmpuv7zeok2sfsd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-x4fvyg6zjqtl7lhofnmpuv7zeok2sfsd
  Stage: 0.56s.  Cmake: 5.76s.  Build: 7.82s.  Install: 0.20s.  Post-install: 0.05s.  Total: 14.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-x4fvyg6zjqtl7lhofnmpuv7zeok2sfsd
==> Installing platoengine-develop-g5ee5ubkdaudiw7lovegetn5xq6ckvzp [79/79]
==> No binary for platoengine-develop-g5ee5ubkdaudiw7lovegetn5xq6ckvzp found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-g5ee5ubkdaudiw7lovegetn5xq6ckvzp
  Stage: 0.00s.  Cmake: 6.82s.  Build: 2m 6.03s.  Install: 1.42s.  Post-install: 1.23s.  Total: 2m 15.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-g5ee5ubkdaudiw7lovegetn5xq6ckvzp
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-d5jaowx2hiunx7j4xdesljrrzebpujll
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-3whvhgnp6xo3tfggwgl75etioo34ocbs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-diwpe2l33itq4ms5wbyrdoqf7ochqlzl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-zuegacu7f62nahjdhbab5s6uihglwqfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-rfcyyq35s24fwghdjzkacyysfw5gc6m5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-74psldmx7rwk2i27yllrb7dc3lqidxwl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-jbwnfzxr4dp7dhmr6tvuftirwd6eykdz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-hylevcprnw5gjtrevi23z37d4s3pgsyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-n4ee3r6iwfmwpghquswolptoa4wzy36e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-mc2mmgtwsspgxywirg3khqport7awlu6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-mbzkyll2f73quskjmva5rqjphjowrkqp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-cewfdpksqmmkzerwpjig3cjd3xle66lo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-yr4rj4q3z5dlq3enzr5aso2z3rcdui4r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-5alopfslgueznvk2omom6ofb675kaq2l
==> Installing arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot [52/73]
==> No binary for arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot
  Stage: 0.56s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.10s.  Post-install: 0.04s.  Total: 1.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-e4tvhusleqyehn5dx5kgtfaymhmcex7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-yv54vczq3eppr3jyptphooiisucg6ljt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-cgwmpd6fx6kwbvc5egmmgeyoc6c4q7lj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-jrmvivyy3upoygacqumwd2uimx4zn7qu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-5pwmol44pifoudounheczgvv36swm2pi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ndv5sqmvm4pc6ffq2vqfyyjwzun4z54b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-x4fvyg6zjqtl7lhofnmpuv7zeok2sfsd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-rpy43d6gs5tffim7xirrnpbeyw6wppjy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-7hm565wm7zc32svyr6dxgefb32tz6oub
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-xjbhinpkbi6dh265dax43ka6pl3wgodr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-mrkhzlhq3cxdxqhcqww6s2uqzciinosv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-4pb3lhcujjnlqbwjb2voqfegdeoksc4o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-dicx4l65kd7qqxbo7s4kdzrh2envp7gy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-udakkgouomtec3usgp6bxmklpj75ymij
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qiinyecprv2t2t4j2ovzbv5vihzvzbiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-ish3hyqfl5523qxgt3fu6rucmzarxw47
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5wut5smnfbjrmx57sn6qboqiw2swnkki
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-j2mpcyhyxra5q4oxrk66qj7j7dpsy65e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-g5ee5ubkdaudiw7lovegetn5xq6ckvzp
==> Installing platoanalyze-develop-sjrxq2lyfxkktakzbzo45uzrsyy24t7t [72/73]
==> No binary for platoanalyze-develop-sjrxq2lyfxkktakzbzo45uzrsyy24t7t found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-sjrxq2lyfxkktakzbzo45uzrsyy24t7t
  Stage: 0.00s.  Cmake: 3.55s.  Build: 7m 14.03s.  Install: 0.84s.  Post-install: 0.27s.  Total: 7m 18.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-sjrxq2lyfxkktakzbzo45uzrsyy24t7t
==> Installing morphormtests-main-a5jca4dwshn7lmzucxqeeuwfcjafskgu [73/73]
==> No binary for morphormtests-main-a5jca4dwshn7lmzucxqeeuwfcjafskgu found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-a5jca4dwshn7lmzucxqeeuwfcjafskgu
  Stage: 0.00s.  Cmake: 2.79s.  Build: 2m 20.66s.  Install: 0.29s.  Post-install: 0.09s.  Total: 2m 24.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-a5jca4dwshn7lmzucxqeeuwfcjafskgu
==> Updating view at /projects/NT_Morph/.spack-env/view

Moris test location is /projects/NT_Morph/moris/spack-build-j2mpcyh

Internal ctest changing into directory: /projects/NT_Morph/moris/spack-build-j2mpcyh
Test project /projects/NT_Morph/moris/spack-build-j2mpcyh
No tests were found!!!

Engine test location is /projects/NT_Morph/engine/spack-build-g5ee5ub

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-g5ee5ub
Test project /projects/NT_Morph/engine/spack-build-g5ee5ub
    Start 1: PlatoTools_UnitTester
1/6 Test #1: PlatoTools_UnitTester ............   Passed    0.22 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/6 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.01 sec
    Start 3: Plato_Operations_UnitTester
3/6 Test #3: Plato_Operations_UnitTester ......   Passed    0.26 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/6 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/6 Test #5: PlatoMainUnitTester ..............   Passed   14.43 sec
    Start 6: PlatoXTK_UnitTester
6/6 Test #6: PlatoXTK_UnitTester ..............***Failed    0.26 sec

83% tests passed, 1 tests failed out of 6

Label Time Summary:
large    =  14.43 sec*proc (1 test)
small    =   1.51 sec*proc (4 tests)

Total Test time (real) =  16.21 sec

The following tests FAILED:
	  6 - PlatoXTK_UnitTester (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-g5ee5ub/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/spack-build-a5jca4d

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-a5jca4d
Test project /projects/NT_Morph/morphormtests/spack-build-a5jca4d
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.01 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    8.14 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................   Passed    8.09 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  141.97 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    5.03 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   38.64 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.80 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.35 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  114.73 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.05 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  275.05 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  127.22 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  127.29 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.57 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.91 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.85 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    0.59 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   34.23 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................***Failed  352.03 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  351.75 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    6.40 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   80.55 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    3.08 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    2.35 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    0.30 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    0.30 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    0.33 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    0.30 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    0.26 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.21 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    0.30 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    0.31 sec
      Start 33: runElementUnitTests
33/37 Test #33: runElementUnitTests ...................................   Passed    0.28 sec
      Start 34: runPlatoMathTypesUnitTests
34/37 Test #34: runPlatoMathTypesUnitTests ............................   Passed    0.21 sec
      Start 35: runTensorNormUnitTests
35/37 Test #35: runTensorNormUnitTests ................................   Passed    0.20 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/37 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.19 sec
      Start 37: BamG_UnitTester
37/37 Test #37: BamG_UnitTester .......................................   Passed    0.02 sec

73% tests passed, 10 tests failed out of 37

Label Time Summary:
large     = 676.16 sec*proc (3 tests)
medium    = 486.12 sec*proc (8 tests)
small     =  20.25 sec*proc (3 tests)

Total Test time (real) = 1748.92 sec

The following tests FAILED:
	 11 - Analyze_DisplacementCriterion_MMA (Failed)
	 14 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 15 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 16 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 17 - Analyze_Uncertain_Load_OC (Failed)
	 19 - Analyze_Tmech_Opt_MMA (Failed)
	 20 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 22 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 23 - Analyze_ParallelESP_MMA (Failed)
	 24 - runPlatoMathHelpersUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-a5jca4d/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building MORIS-Free Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk
 -   3uvnarw  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  4kyoie5      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  t5v6552          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6nj4vzc              ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  242bn3l          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5pwmol4      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  yv54vcz          ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qpvwsqw              ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  smhnojc              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2v6x3sn              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qvi65x                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  pritnae                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  spjyjm4                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  c5xhln4                      ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  7npwavw              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  3zjioyy              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  n4ee3r6              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uvnxn77              ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rlnh3ve      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   exqedsh          ^openmpi@5.0.1%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none patches=0a26bba schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  qk72fbv              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  p23xl2e              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cewfdpk              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  3whvhgn                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hylevcp              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  osr4uyn              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  diwpe2l              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  cgwmpd6              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e4tvhus                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gubc4mc                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  6sz6bom                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lfdt7jt              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   c3siz6m              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rp5o7bq      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
[+]  oddkmbz          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  3zrmi5h          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   kysjh64          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   pbapb4j              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   zgxougf              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ae4yi2c              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   4d7zthk              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  7ba3vnv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  o5mghew                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  4s5q6d7                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  d5jaowx              ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   lrmknbt              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w37qzlp              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   rj37cx7      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  74psldm          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  yr4rj4q          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mc2mmgt              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x4fvyg6          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jrmvivy          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  szeandf              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  isejfl3              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  e7ruqxc                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  cqlgiuh              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rmfb66g              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  3jdk3uh                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  kgfwh4p                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  wvgvwg3              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [8/71]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cc/cc4b893acf645c9d4b698e9a0f08ca8846aa5d6c68275c14c3e7949c24109454.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 16.15s.  Install: 56.51s.  Post-install: 1.75s.  Total: 1m 14.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-3whvhgnp6xo3tfggwgl75etioo34ocbs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-diwpe2l33itq4ms5wbyrdoqf7ochqlzl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-74psldmx7rwk2i27yllrb7dc3lqidxwl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-osr4uynlrir2zeszz2lqggk26q2ilayf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-d5jaowx2hiunx7j4xdesljrrzebpujll
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-mc2mmgtwsspgxywirg3khqport7awlu6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-n4ee3r6iwfmwpghquswolptoa4wzy36e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-hylevcprnw5gjtrevi23z37d4s3pgsyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-yr4rj4q3z5dlq3enzr5aso2z3rcdui4r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-cewfdpksqmmkzerwpjig3cjd3xle66lo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-lfdt7jtuvuha5sijidbppoisv7diidc7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
==> Installing pmix-5.0.1-c3siz6mpl6l2tyru6un2lsizickogygx [51/71]
==> No binary for pmix-5.0.1-c3siz6mpl6l2tyru6un2lsizickogygx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-c3siz6mpl6l2tyru6un2lsizickogygx
  Stage: 0.99s.  Autoreconf: 0.00s.  Configure: 38.51s.  Build: 1m 6.04s.  Install: 6.74s.  Post-install: 0.10s.  Total: 1m 52.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-c3siz6mpl6l2tyru6un2lsizickogygx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-e4tvhusleqyehn5dx5kgtfaymhmcex7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-yv54vczq3eppr3jyptphooiisucg6ljt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-cgwmpd6fx6kwbvc5egmmgeyoc6c4q7lj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-jrmvivyy3upoygacqumwd2uimx4zn7qu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-5pwmol44pifoudounheczgvv36swm2pi
==> Installing openmpi-5.0.1-exqedshdvjj4v6ojc3yq4nauv4epat3z [60/71]
==> No binary for openmpi-5.0.1-exqedshdvjj4v6ojc3yq4nauv4epat3z found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.1.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openmpi/accelerator-build-components-as-dso-s-by-default.patch
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.1-exqedshdvjj4v6ojc3yq4nauv4epat3z
  Stage: 5.22s.  Autoreconf: 1m 29.95s.  Configure: 2m 30.42s.  Build: 2m 26.28s.  Install: 26.30s.  Post-install: 0.37s.  Total: 6m 58.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.1-exqedshdvjj4v6ojc3yq4nauv4epat3z
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-x4fvyg6zjqtl7lhofnmpuv7zeok2sfsd
==> Installing hdf5-1.12.2-rlnh3ve77kiuwryp5grzdkymdn243hs3 [62/71]
==> No binary for hdf5-1.12.2-rlnh3ve77kiuwryp5grzdkymdn243hs3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-rlnh3ve77kiuwryp5grzdkymdn243hs3
  Stage: 0.31s.  Cmake: 28.89s.  Build: 22.25s.  Install: 0.70s.  Post-install: 0.18s.  Total: 52.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-rlnh3ve77kiuwryp5grzdkymdn243hs3
==> Installing parallel-netcdf-1.12.3-lrmknbtdkpq2q3bupwqqsvcm6x2xg37v [63/71]
==> No binary for parallel-netcdf-1.12.3-lrmknbtdkpq2q3bupwqqsvcm6x2xg37v found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-lrmknbtdkpq2q3bupwqqsvcm6x2xg37v
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 31.41s.  Build: 35.30s.  Install: 1.66s.  Post-install: 0.07s.  Total: 1m 8.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-lrmknbtdkpq2q3bupwqqsvcm6x2xg37v
==> Installing parmetis-4.0.3-w37qzlpl5g5b3wygjas4iyjfeskhpi2a [64/71]
==> No binary for parmetis-4.0.3-w37qzlpl5g5b3wygjas4iyjfeskhpi2a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-w37qzlpl5g5b3wygjas4iyjfeskhpi2a
  Stage: 0.13s.  Cmake: 0.82s.  Build: 1.58s.  Install: 0.16s.  Post-install: 0.05s.  Total: 2.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-w37qzlpl5g5b3wygjas4iyjfeskhpi2a
==> Installing cgns-4.4.0-pbapb4jblqda3cyvilbd4cdvqvanbr3c [65/71]
==> No binary for cgns-4.4.0-pbapb4jblqda3cyvilbd4cdvqvanbr3c found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-pbapb4jblqda3cyvilbd4cdvqvanbr3c
  Stage: 0.07s.  Cmake: 2.53s.  Build: 26.57s.  Install: 0.32s.  Post-install: 0.05s.  Total: 29.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-pbapb4jblqda3cyvilbd4cdvqvanbr3c
==> Installing matio-1.5.17-zgxougf3gjrfe6ocnd2k4p24sk6nxeok [66/71]
==> No binary for matio-1.5.17-zgxougf3gjrfe6ocnd2k4p24sk6nxeok found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-zgxougf3gjrfe6ocnd2k4p24sk6nxeok
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 9.90s.  Build: 15.68s.  Install: 0.38s.  Post-install: 0.05s.  Total: 26.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-zgxougf3gjrfe6ocnd2k4p24sk6nxeok
==> Installing netcdf-c-4.9.2-4d7zthkkbgiletgoxgyfdd73wnoqfa7v [67/71]
==> No binary for netcdf-c-4.9.2-4d7zthkkbgiletgoxgyfdd73wnoqfa7v found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-4d7zthkkbgiletgoxgyfdd73wnoqfa7v
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 29.70s.  Build: 15.43s.  Install: 2.02s.  Post-install: 0.06s.  Total: 47.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-4d7zthkkbgiletgoxgyfdd73wnoqfa7v
==> Installing trilinos-15.0.0-kysjh64ujgygcvob3l67grmlmtljkwhv [68/71]
==> No binary for trilinos-15.0.0-kysjh64ujgygcvob3l67grmlmtljkwhv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-kysjh64ujgygcvob3l67grmlmtljkwhv
  Stage: 2.78s.  Cmake: 18.06s.  Build: 11m 10.50s.  Install: 3.62s.  Post-install: 1.05s.  Total: 11m 36.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-kysjh64ujgygcvob3l67grmlmtljkwhv
==> Installing platoengine-develop-rj37cx7gxyncbjj37uxg4nsivowu2lla [69/71]
==> No binary for platoengine-develop-rj37cx7gxyncbjj37uxg4nsivowu2lla found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-rj37cx7gxyncbjj37uxg4nsivowu2lla
  Stage: 0.00s.  Cmake: 5.15s.  Build: 1m 42.14s.  Install: 0.61s.  Post-install: 0.21s.  Total: 1m 48.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-rj37cx7gxyncbjj37uxg4nsivowu2lla
==> Installing platoanalyze-develop-rp5o7bq6lhizqgamwfhmaasna4da5do6 [70/71]
==> No binary for platoanalyze-develop-rp5o7bq6lhizqgamwfhmaasna4da5do6 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-rp5o7bq6lhizqgamwfhmaasna4da5do6
  Stage: 0.00s.  Cmake: 3.26s.  Build: 7m 10.74s.  Install: 0.82s.  Post-install: 0.24s.  Total: 7m 15.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-rp5o7bq6lhizqgamwfhmaasna4da5do6
==> Installing morphormtests-main-3uvnarwuuonu4fxck5d3fnohljw4euzb [71/71]
==> No binary for morphormtests-main-3uvnarwuuonu4fxck5d3fnohljw4euzb found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-3uvnarwuuonu4fxck5d3fnohljw4euzb
  Stage: 0.00s.  Cmake: 2.73s.  Build: 2m 21.12s.  Install: 0.34s.  Post-install: 0.08s.  Total: 2m 24.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-3uvnarwuuonu4fxck5d3fnohljw4euzb
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-rj37cx7

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-rj37cx7
Test project /projects/NT_Morph/engine/spack-build-rj37cx7
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.85 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.11 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.02 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.02 sec*proc (1 test)
small    =   1.06 sec*proc (4 tests)

Total Test time (real) =  15.09 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-3uvnarw

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-3uvnarw
Test project /projects/NT_Morph/morphormtests/spack-build-3uvnarw
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.01 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    8.03 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.81 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  140.34 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    4.83 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   38.59 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.61 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.44 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  114.64 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.86 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  276.79 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  127.62 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  128.70 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    0.64 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    0.91 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    0.90 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    0.39 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   33.83 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................***Failed  353.40 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  353.42 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    6.18 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   80.75 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    0.91 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    0.26 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    0.22 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    0.24 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    0.24 sec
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

73% tests passed, 10 tests failed out of 37

Label Time Summary:
large     = 679.64 sec*proc (3 tests)
medium    = 484.19 sec*proc (8 tests)
small     =  19.65 sec*proc (3 tests)

Total Test time (real) = 1744.21 sec

The following tests FAILED:
	 11 - Analyze_DisplacementCriterion_MMA (Failed)
	 14 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 15 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 16 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 17 - Analyze_Uncertain_Load_OC (Failed)
	 19 - Analyze_Tmech_Opt_MMA (Failed)
	 20 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 22 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 23 - Analyze_ParallelESP_MMA (Failed)
	 24 - runPlatoMathHelpersUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-3uvnarw/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   bvwwlot  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  4kyoie5      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  t5v6552          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6nj4vzc              ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  242bn3l          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   56vmsas      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  pritnae          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qvi65x              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  uvnxn77              ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  5pwmol4      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  yv54vcz          ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qpvwsqw              ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  smhnojc              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2v6x3sn              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  spjyjm4                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  c5xhln4                      ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  7npwavw              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  3zjioyy              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  n4ee3r6              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   gi7apoy      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vqfvjaf          ^openmpi@5.0.1%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none patches=0a26bba schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  qk72fbv              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  p23xl2e              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kdjhgtq              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  3whvhgn                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hylevcp              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  osr4uyn              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  diwpe2l              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  cgwmpd6              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e4tvhus                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gubc4mc                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  6sz6bom                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lfdt7jt              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   vsdtbyo              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ux5w64u      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   ckuf56e          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  oddkmbz          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  3zrmi5h          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   goxaqed          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   6oqcgwn              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   znxe44e              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ierf44d              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ae4yi2c              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   36xll2p              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  7ba3vnv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  o5mghew                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  4s5q6d7                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  d5jaowx              ^openblas@0.3.25%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   a5gonjm              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   r4s5cj7              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   d7ssqoi      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  74psldm          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  yr4rj4q          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mc2mmgt              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x4fvyg6          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jrmvivy          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  szeandf              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  isejfl3              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  e7ruqxc                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  cqlgiuh              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rmfb66g              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  3jdk3uh                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  kgfwh4p                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  wvgvwg3              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-osr4uynlrir2zeszz2lqggk26q2ilayf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-74psldmx7rwk2i27yllrb7dc3lqidxwl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.25-d5jaowx2hiunx7j4xdesljrrzebpujll
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-mc2mmgtwsspgxywirg3khqport7awlu6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-3whvhgnp6xo3tfggwgl75etioo34ocbs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-yr4rj4q3z5dlq3enzr5aso2z3rcdui4r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-diwpe2l33itq4ms5wbyrdoqf7ochqlzl
==> Installing cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4 [40/74]
==> No binary for cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4
  Stage: 1m 34.52s.  Install: 1m 41.40s.  Post-install: 7.31s.  Total: 3m 23.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-hylevcprnw5gjtrevi23z37d4s3pgsyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc
==> Installing hwloc-2.9.1-kdjhgtq5vw77vmxx22jsfqw2t7lmo6jy [47/74]
==> No binary for hwloc-2.9.1-kdjhgtq5vw77vmxx22jsfqw2t7lmo6jy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-kdjhgtq5vw77vmxx22jsfqw2t7lmo6jy
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 24.58s.  Build: 6.29s.  Install: 1.47s.  Post-install: 0.10s.  Total: 32.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-kdjhgtq5vw77vmxx22jsfqw2t7lmo6jy
==> Installing kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy [48/74]
==> No binary for kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy
  Stage: 0.72s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-n4ee3r6iwfmwpghquswolptoa4wzy36e
==> Installing pmix-5.0.1-vsdtbyounf62ujsd4ienkyx2oueygek2 [53/74]
==> No binary for pmix-5.0.1-vsdtbyounf62ujsd4ienkyx2oueygek2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-vsdtbyounf62ujsd4ienkyx2oueygek2
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 38.63s.  Build: 1m 6.34s.  Install: 6.71s.  Post-install: 0.14s.  Total: 1m 52.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-vsdtbyounf62ujsd4ienkyx2oueygek2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-e4tvhusleqyehn5dx5kgtfaymhmcex7o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-lfdt7jtuvuha5sijidbppoisv7diidc7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-yv54vczq3eppr3jyptphooiisucg6ljt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-cgwmpd6fx6kwbvc5egmmgeyoc6c4q7lj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-5pwmol44pifoudounheczgvv36swm2pi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-jrmvivyy3upoygacqumwd2uimx4zn7qu
==> Installing openmpi-5.0.1-vqfvjafliviu6xy32szeikpp35skw2sw [62/74]
==> No binary for openmpi-5.0.1-vqfvjafliviu6xy32szeikpp35skw2sw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e3/e357043e65fd1b956a47d0dae6156a90cf0e378df759364936c1781f1a25ef80.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openmpi/accelerator-build-components-as-dso-s-by-default.patch
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.1-vqfvjafliviu6xy32szeikpp35skw2sw
  Stage: 4.11s.  Autoreconf: 1m 29.75s.  Configure: 2m 30.79s.  Build: 2m 26.25s.  Install: 26.39s.  Post-install: 0.37s.  Total: 6m 57.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.1-vqfvjafliviu6xy32szeikpp35skw2sw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-x4fvyg6zjqtl7lhofnmpuv7zeok2sfsd
==> Installing amgx-2.3.0-ckuf56ey2kxuu4j3r2nvgjbgurdskt5f [64/74]
==> No binary for amgx-2.3.0-ckuf56ey2kxuu4j3r2nvgjbgurdskt5f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-ckuf56ey2kxuu4j3r2nvgjbgurdskt5f
  Stage: 0.65s.  Cmake: 4.74s.  Build: 3m 33.37s.  Install: 1.40s.  Post-install: 0.69s.  Total: 3m 40.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-ckuf56ey2kxuu4j3r2nvgjbgurdskt5f
==> Installing parmetis-4.0.3-r4s5cj7tc3mjfq46pu6xghuhiektaa33 [65/74]
==> No binary for parmetis-4.0.3-r4s5cj7tc3mjfq46pu6xghuhiektaa33 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-r4s5cj7tc3mjfq46pu6xghuhiektaa33
  Stage: 0.11s.  Cmake: 0.83s.  Build: 1.57s.  Install: 0.16s.  Post-install: 0.05s.  Total: 2.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-r4s5cj7tc3mjfq46pu6xghuhiektaa33
==> Installing parallel-netcdf-1.12.3-a5gonjm45moc5q65mq5wbw3wnff2g3ll [66/74]
==> No binary for parallel-netcdf-1.12.3-a5gonjm45moc5q65mq5wbw3wnff2g3ll found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-a5gonjm45moc5q65mq5wbw3wnff2g3ll
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 31.94s.  Build: 35.16s.  Install: 1.64s.  Post-install: 0.07s.  Total: 1m 9.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-a5gonjm45moc5q65mq5wbw3wnff2g3ll
==> Installing hdf5-1.12.2-gi7apoygwnbkxn275tfyc3cufcfswpci [67/74]
==> No binary for hdf5-1.12.2-gi7apoygwnbkxn275tfyc3cufcfswpci found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-gi7apoygwnbkxn275tfyc3cufcfswpci
  Stage: 0.26s.  Cmake: 29.47s.  Build: 22.16s.  Install: 0.70s.  Post-install: 0.18s.  Total: 52.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-gi7apoygwnbkxn275tfyc3cufcfswpci
==> Installing cgns-4.4.0-6oqcgwndywpnarbfinwgmje3p4xt6irx [68/74]
==> No binary for cgns-4.4.0-6oqcgwndywpnarbfinwgmje3p4xt6irx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-6oqcgwndywpnarbfinwgmje3p4xt6irx
  Stage: 0.08s.  Cmake: 2.55s.  Build: 26.75s.  Install: 0.32s.  Post-install: 0.05s.  Total: 29.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-6oqcgwndywpnarbfinwgmje3p4xt6irx
==> Installing netcdf-c-4.9.2-36xll2pmvbmf3lyfaqimptcjxmjiiq5m [69/74]
==> No binary for netcdf-c-4.9.2-36xll2pmvbmf3lyfaqimptcjxmjiiq5m found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-36xll2pmvbmf3lyfaqimptcjxmjiiq5m
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 30.13s.  Build: 15.41s.  Install: 2.01s.  Post-install: 0.06s.  Total: 48.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-36xll2pmvbmf3lyfaqimptcjxmjiiq5m
==> Installing matio-1.5.17-ierf44dzoho2dtdxn5gbuxpfh6wmu2wf [70/74]
==> No binary for matio-1.5.17-ierf44dzoho2dtdxn5gbuxpfh6wmu2wf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-ierf44dzoho2dtdxn5gbuxpfh6wmu2wf
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 9.97s.  Build: 15.70s.  Install: 0.38s.  Post-install: 0.05s.  Total: 26.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-ierf44dzoho2dtdxn5gbuxpfh6wmu2wf
==> Installing trilinos-15.0.0-goxaqed7gyrgcmfelja7yiz3gpxof6qj [71/74]
==> No binary for trilinos-15.0.0-goxaqed7gyrgcmfelja7yiz3gpxof6qj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-goxaqed7gyrgcmfelja7yiz3gpxof6qj
  Stage: 2.82s.  Cmake: 45.17s.  Build: 30m 34.24s.  Install: 4.67s.  Post-install: 1.37s.  Total: 31m 28.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-goxaqed7gyrgcmfelja7yiz3gpxof6qj
==> Installing platoengine-develop-d7ssqoito7tgbndohc56nbhhaxt66wqv [72/74]
==> No binary for platoengine-develop-d7ssqoito7tgbndohc56nbhhaxt66wqv found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-d7ssqoito7tgbndohc56nbhhaxt66wqv
  Stage: 0.00s.  Cmake: 11.89s.  Build: 3m 40.97s.  Install: 0.76s.  Post-install: 0.28s.  Total: 3m 54.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-d7ssqoito7tgbndohc56nbhhaxt66wqv
==> Installing platoanalyze-develop-ux5w64uqxpsn342zsl3fkrpkwcpqnyyi [73/74]
==> No binary for platoanalyze-develop-ux5w64uqxpsn342zsl3fkrpkwcpqnyyi found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-ux5w64uqxpsn342zsl3fkrpkwcpqnyyi
  Stage: 0.00s.  Cmake: 3.92s.  Build: 19m 35.82s.  Install: 1.24s.  Post-install: 0.71s.  Total: 19m 41.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ux5w64uqxpsn342zsl3fkrpkwcpqnyyi
==> Installing morphormtests-main-bvwwlotjv4wicoyupezaswlalbg3ufso [74/74]
==> No binary for morphormtests-main-bvwwlotjv4wicoyupezaswlalbg3ufso found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-bvwwlotjv4wicoyupezaswlalbg3ufso
  Stage: 0.00s.  Cmake: 10.58s.  Build: 5m 18.33s.  Install: 0.35s.  Post-install: 0.08s.  Total: 5m 29.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bvwwlotjv4wicoyupezaswlalbg3ufso
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-d7ssqoi

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-d7ssqoi
Test project /projects/NT_Morph/engine/spack-build-d7ssqoi
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.21 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.13 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.28 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   21.19 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  21.19 sec*proc (1 test)
small    =   1.65 sec*proc (4 tests)

Total Test time (real) =  22.85 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-bvwwlot

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-bvwwlot
Test project /projects/NT_Morph/morphormtests/spack-build-bvwwlot
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.01 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    5.03 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................***Failed    1.60 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  100.53 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    7.16 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   34.03 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.96 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   31.76 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed   58.32 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.18 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  804.36 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   73.38 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   74.14 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.95 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    2.90 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    2.70 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    1.66 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   63.70 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................***Failed  170.79 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  171.32 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    7.21 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   41.93 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    2.02 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    1.27 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    1.90 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    1.19 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    1.24 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    1.14 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    1.14 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.25 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    1.17 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    1.18 sec
      Start 33: runElementUnitTests
33/37 Test #33: runElementUnitTests ...................................   Passed    1.15 sec
      Start 34: runPlatoMathTypesUnitTests
34/37 Test #34: runPlatoMathTypesUnitTests ............................   Passed    0.24 sec
      Start 35: runTensorNormUnitTests
35/37 Test #35: runTensorNormUnitTests ................................   Passed    0.27 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/37 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.26 sec
      Start 37: BamG_UnitTester
37/37 Test #37: BamG_UnitTester .......................................   Passed    0.02 sec

70% tests passed, 11 tests failed out of 37

Label Time Summary:
large     = 1007.43 sec*proc (3 tests)
medium    = 303.65 sec*proc (8 tests)
small     =  21.34 sec*proc (3 tests)

Total Test time (real) = 1683.04 sec

The following tests FAILED:
	  3 - Analyze_CompMin3D_Restart_OC (Failed)
	 11 - Analyze_DisplacementCriterion_MMA (Failed)
	 14 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 15 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 16 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 17 - Analyze_Uncertain_Load_OC (Failed)
	 19 - Analyze_Tmech_Opt_MMA (Failed)
	 20 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 22 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 23 - Analyze_ParallelESP_MMA (Failed)
	 24 - runPlatoMathHelpersUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-bvwwlot/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
