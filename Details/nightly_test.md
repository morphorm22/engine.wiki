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
 -   c4v6ps4  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   4kyoie5      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   t5v6552          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6nj4vzc              ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   242bn3l          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   szcrfob      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4wlrppa          ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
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
 -   dwdkcn5              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uvnxn77              ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   geaxdf6      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   btctm5j          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~singularity~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   exgtncp              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lxolto5              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qk72fbv                  ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   p23xl2e                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3qjg66e                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   thahrut                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   lameyqy              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3ohfq2k              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   45l4zfm                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gubc4mc                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6sz6bom                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lfdt7jt              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   sisslwg              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cr2heh2      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   oddkmbz          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   3zrmi5h          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   wmw4rgk          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   wnuhxma              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   qfgzehq              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ae4yi2c              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   vu4ows4              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   7ba3vnv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   o5mghew                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   4s5q6d7                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2gxud2z              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   jfb2gdw              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lus5ri2              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   gqoj7gk              ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p2myekj                  ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   kpczl4s                  ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   xbjk4os                      ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   g34yjjm                      ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fdf2flw              ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   46acujb      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   gqee4bl          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   d4omlek          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   roxxqqk          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlxovpz              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uuhmkzs          ^moris@main%gcc@11.4.0~debug+default+examples~gcmma~ipo~lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   fqywqqh              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   wgyrz3v              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   zm22zo3              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   4w6r452              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vzznhqp          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   sd7xy3o          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   7gvjliq              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   wx4ttil              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   kc7cgpy                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   byt2gzn              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   gp3nywh              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   wkksdi7                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   whhrskn                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   t6hbzfs              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th [1/68]
==> No binary for gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.06s.  Total: 0.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [2/68]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.49s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq [3/68]
==> No binary for boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
  Stage: 18.70s.  Install: 1m 25.00s.  Post-install: 2.75s.  Total: 1m 46.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [4/68]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.47s.  Install: 17.72s.  Post-install: 0.04s.  Total: 18.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 [5/68]
==> No binary for zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
  Stage: 1.88s.  Autoreconf: 0.00s.  Configure: 4.84s.  Build: 0.99s.  Install: 0.14s.  Post-install: 0.04s.  Total: 7.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
==> Installing autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc [6/68]
==> No binary for autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 1.56s.  Build: 0.04s.  Install: 0.22s.  Post-install: 0.12s.  Total: 2.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-xbjk4ospqv3uderqbsvbgvetefbk4stc
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [7/68]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 7.63s.  Build: 0.86s.  Install: 0.24s.  Post-install: 0.05s.  Total: 9.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [8/68]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.35s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.94s.  Post-install: 0.04s.  Total: 13.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [9/68]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.38s.  Edit: 0.00s.  Build: 1.40s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [10/68]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 22.02s.  Build: 7.76s.  Install: 1.31s.  Post-install: 0.06s.  Total: 31.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [11/68]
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
  Stage: 1.29s.  Autoreconf: 0.00s.  Configure: 22.20s.  Build: 5.64s.  Install: 0.82s.  Post-install: 0.05s.  Total: 30.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk [12/68]
==> No binary for xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 12.80s.  Build: 3.62s.  Install: 2.35s.  Post-install: 0.07s.  Total: 19.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [13/68]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.59s.  Edit: 0.67s.  Build: 0.53s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [14/68]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 5.08s.  Build: 1.21s.  Install: 0.43s.  Post-install: 0.04s.  Total: 7.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [15/68]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.05s.  Total: 1.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [16/68]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 1m 0.04s.  Build: 3.45s.  Install: 1.65s.  Post-install: 0.06s.  Total: 1m 5.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7 [17/68]
==> No binary for pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
  Stage: 0.22s.  Edit: 0.00s.  Build: 1.21s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.52s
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
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 40.99s.  Build: 1.75s.  Install: 0.91s.  Post-install: 0.06s.  Total: 44.29s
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
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 15.23s.  Build: 3.05s.  Install: 0.58s.  Post-install: 0.09s.  Total: 19.66s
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
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 39.28s.  Build: 14.31s.  Install: 6.67s.  Post-install: 0.52s.  Total: 1m 1.40s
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
  Stage: 1.61s.  Autoreconf: 0.00s.  Configure: 9.22s.  Build: 5.17s.  Install: 0.53s.  Post-install: 0.12s.  Total: 16.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
==> Installing bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw [22/68]
==> No binary for bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
  Stage: 0.29s.  Install: 1.94s.  Post-install: 0.09s.  Total: 2.36s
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
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 51.77s.  Build: 3.49s.  Install: 0.97s.  Post-install: 0.09s.  Total: 56.82s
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
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 9.81s.  Build: 1.13s.  Install: 0.20s.  Post-install: 0.10s.  Total: 12.15s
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
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 10.86s.  Build: 1.96s.  Install: 0.36s.  Post-install: 0.04s.  Total: 13.74s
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
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 48.03s.  Build: 3.84s.  Install: 0.86s.  Post-install: 0.06s.  Total: 53.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
==> Installing libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku [27/68]
==> No binary for libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 11.71s.  Build: 1.60s.  Install: 0.83s.  Post-install: 0.07s.  Total: 14.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
==> Installing gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok [28/68]
==> No binary for gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 8.55s.  Build: 2.20s.  Install: 1.05s.  Post-install: 0.05s.  Total: 12.22s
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
  Stage: 2.94s.  Autoreconf: 0.00s.  Configure: 2m 47.48s.  Build: 1m 56.25s.  Install: 27.77s.  Post-install: 0.40s.  Total: 5m 14.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
==> Installing libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p [30/68]
==> No binary for libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 8.02s.  Build: 1.18s.  Install: 0.33s.  Post-install: 0.06s.  Total: 9.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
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
  Stage: 1.49s.  Configure: 1m 12.90s.  Build: 25.20s.  Install: 15.29s.  Post-install: 0.51s.  Total: 1m 55.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-lfdt7jtuvuha5sijidbppoisv7diidc7
==> Installing hwloc-2.9.1-exgtncp3nifs4k3fuu24a3djhtkos47p [32/68]
==> No binary for hwloc-2.9.1-exgtncp3nifs4k3fuu24a3djhtkos47p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-exgtncp3nifs4k3fuu24a3djhtkos47p
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 23.18s.  Build: 6.13s.  Install: 1.43s.  Post-install: 0.13s.  Total: 31.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-exgtncp3nifs4k3fuu24a3djhtkos47p
==> Installing texinfo-7.0.3-g34yjjmtwl6iyy45juvhgqcqdoj266w3 [33/68]
==> No binary for texinfo-7.0.3-g34yjjmtwl6iyy45juvhgqcqdoj266w3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-g34yjjmtwl6iyy45juvhgqcqdoj266w3
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 35.90s.  Build: 3.86s.  Install: 1.66s.  Post-install: 0.13s.  Total: 42.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-g34yjjmtwl6iyy45juvhgqcqdoj266w3
==> Installing openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef [34/68]
==> No binary for openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
  Stage: 0.87s.  Install: 29.12s.  Post-install: 0.08s.  Total: 30.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
==> Installing bison-3.8.2-gubc4mc3abbbsmf7pdfn3cyx76dzeouq [35/68]
==> No binary for bison-3.8.2-gubc4mc3abbbsmf7pdfn3cyx76dzeouq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-gubc4mc3abbbsmf7pdfn3cyx76dzeouq
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 43.04s.  Build: 1.94s.  Install: 1.64s.  Post-install: 0.10s.  Total: 47.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-gubc4mc3abbbsmf7pdfn3cyx76dzeouq
==> Installing openblas-0.3.26-2gxud2z3q6fxsjzbmar5ut6fc6r34k55 [36/68]
==> No binary for openblas-0.3.26-2gxud2z3q6fxsjzbmar5ut6fc6r34k55 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-2gxud2z3q6fxsjzbmar5ut6fc6r34k55
  Stage: 2.54s.  Edit: 0.00s.  Build: 1m 14.86s.  Install: 2.81s.  Post-install: 0.08s.  Total: 1m 20.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-2gxud2z3q6fxsjzbmar5ut6fc6r34k55
==> Installing libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf [37/68]
==> No binary for libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 9.50s.  Build: 1.88s.  Install: 0.38s.  Post-install: 0.04s.  Total: 12.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
==> Installing autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz [38/68]
==> No binary for autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz
  Stage: 2.58s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.28s.  Install: 0.22s.  Post-install: 0.05s.  Total: 4.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz
==> Installing curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4 [39/68]
==> No binary for curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 35.45s.  Build: 6.94s.  Install: 1.01s.  Post-install: 0.12s.  Total: 44.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
==> Installing krb5-1.20.1-45l4zfmjqkid4u6kfilkirdpqduposoq [40/68]
==> No binary for krb5-1.20.1-45l4zfmjqkid4u6kfilkirdpqduposoq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-45l4zfmjqkid4u6kfilkirdpqduposoq
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 28.18s.  Build: 17.27s.  Install: 2.29s.  Post-install: 0.08s.  Total: 48.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-45l4zfmjqkid4u6kfilkirdpqduposoq
==> Installing automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne [41/68]
==> No binary for automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 3.41s.  Build: 0.48s.  Install: 0.28s.  Post-install: 0.06s.  Total: 4.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne
==> Installing cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba [42/68]
==> No binary for cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
  Stage: 2.30s.  Bootstrap: 1m 11.39s.  Build: 1m 9.94s.  Install: 1.70s.  Post-install: 0.58s.  Total: 2m 26.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
==> Installing openssh-9.5p1-3ohfq2koell2cyvuxlsubjixo5muhedi [43/68]
==> No binary for openssh-9.5p1-3ohfq2koell2cyvuxlsubjixo5muhedi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-3ohfq2koell2cyvuxlsubjixo5muhedi
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 52.07s.  Build: 3.06s.  Install: 0.47s.  Post-install: 0.06s.  Total: 56.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-3ohfq2koell2cyvuxlsubjixo5muhedi
==> Installing libevent-2.1.12-lxolto5zakx6kcnhglsdl57l6owr5mow [44/68]
==> No binary for libevent-2.1.12-lxolto5zakx6kcnhglsdl57l6owr5mow found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-lxolto5zakx6kcnhglsdl57l6owr5mow
  Stage: 0.54s.  Autoreconf: 4.85s.  Configure: 17.00s.  Build: 3.58s.  Install: 0.80s.  Post-install: 0.06s.  Total: 26.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-lxolto5zakx6kcnhglsdl57l6owr5mow
==> Installing gmp-6.2.1-p2myekjlkt2efxjh2z5zmwzotsnhyolx [45/68]
==> No binary for gmp-6.2.1-p2myekjlkt2efxjh2z5zmwzotsnhyolx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-p2myekjlkt2efxjh2z5zmwzotsnhyolx
  Stage: 0.88s.  Autoreconf: 5.89s.  Configure: 26.49s.  Build: 10.51s.  Install: 1.10s.  Post-install: 0.05s.  Total: 45.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-p2myekjlkt2efxjh2z5zmwzotsnhyolx
==> Installing numactl-2.0.14-lameyqy36zcysqsf27ilkn4sc2f4ejab [46/68]
==> No binary for numactl-2.0.14-lameyqy36zcysqsf27ilkn4sc2f4ejab found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-lameyqy36zcysqsf27ilkn4sc2f4ejab
  Stage: 0.33s.  Autoreconf: 4.24s.  Configure: 4.76s.  Build: 1.49s.  Install: 0.52s.  Post-install: 0.08s.  Total: 11.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-lameyqy36zcysqsf27ilkn4sc2f4ejab
==> Installing netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd [47/68]
==> No binary for netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
  Stage: 0.95s.  Cmake: 5.57s.  Build: 32.13s.  Install: 1.05s.  Post-install: 0.06s.  Total: 39.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
==> Installing metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj [48/68]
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
  Stage: 0.56s.  Cmake: 1.08s.  Build: 1.54s.  Install: 0.21s.  Post-install: 0.05s.  Total: 3.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
==> Installing libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4 [49/68]
==> No binary for libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
  Stage: 0.44s.  Cmake: 0.79s.  Build: 0.89s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
==> Installing eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325 [50/68]
==> No binary for eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325
  Stage: 0.72s.  Cmake: 9.54s.  Build: 0.18s.  Install: 0.40s.  Post-install: 0.13s.  Total: 11.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325
==> Installing snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u [51/68]
==> No binary for snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
  Stage: 0.29s.  Cmake: 3.99s.  Build: 1.20s.  Install: 0.09s.  Post-install: 0.04s.  Total: 5.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
==> Installing superlu-5.3.0-4w6r452o732iajnewedwgkpocw7zxbqb [52/68]
==> No binary for superlu-5.3.0-4w6r452o732iajnewedwgkpocw7zxbqb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-4w6r452o732iajnewedwgkpocw7zxbqb
  Stage: 0.66s.  Cmake: 1.17s.  Build: 1.50s.  Install: 0.21s.  Post-install: 0.05s.  Total: 3.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-4w6r452o732iajnewedwgkpocw7zxbqb
==> Installing pmix-4.2.2-sisslwgqwtx77kgiswen4nmjnbblntxb [53/68]
==> No binary for pmix-4.2.2-sisslwgqwtx77kgiswen4nmjnbblntxb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-sisslwgqwtx77kgiswen4nmjnbblntxb
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 40.44s.  Build: 1m 3.02s.  Install: 5.22s.  Post-install: 0.09s.  Total: 1m 49.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-sisslwgqwtx77kgiswen4nmjnbblntxb
==> Installing mpfr-4.2.0-kpczl4sl5itq2dwrcasunlyex2yng2z3 [54/68]
==> No binary for mpfr-4.2.0-kpczl4sl5itq2dwrcasunlyex2yng2z3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-kpczl4sl5itq2dwrcasunlyex2yng2z3
  Stage: 0.66s.  Autoreconf: 9.29s.  Configure: 14.32s.  Build: 5.58s.  Install: 0.54s.  Post-install: 0.06s.  Total: 30.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-kpczl4sl5itq2dwrcasunlyex2yng2z3
==> Installing c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk [55/68]
==> No binary for c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
  Stage: 0.42s.  Cmake: 0.56s.  Build: 0.76s.  Install: 0.13s.  Post-install: 0.04s.  Total: 2.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
==> Installing openmpi-4.1.3-btctm5jjetoeoxfdel2mcurk3j63dmpi [56/68]
==> No binary for openmpi-4.1.3-btctm5jjetoeoxfdel2mcurk3j63dmpi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-btctm5jjetoeoxfdel2mcurk3j63dmpi
  Stage: 2.90s.  Autoreconf: 0.01s.  Configure: 3m 18.89s.  Build: 2m 20.13s.  Install: 56.41s.  Post-install: 0.16s.  Total: 6m 38.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-btctm5jjetoeoxfdel2mcurk3j63dmpi
==> Installing suite-sparse-5.13.0-gqoj7gki2zvrmyzqdek3u3isxteh4hg7 [57/68]
==> No binary for suite-sparse-5.13.0-gqoj7gki2zvrmyzqdek3u3isxteh4hg7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-gqoj7gki2zvrmyzqdek3u3isxteh4hg7
  Stage: 3.27s.  Install: 18.47s.  Post-install: 0.08s.  Total: 21.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-gqoj7gki2zvrmyzqdek3u3isxteh4hg7
==> Installing arpack-ng-3.8.0-wgyrz3vdqwss5bnfsfxoclkbcjcg4ii3 [58/68]
==> No binary for arpack-ng-3.8.0-wgyrz3vdqwss5bnfsfxoclkbcjcg4ii3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-wgyrz3vdqwss5bnfsfxoclkbcjcg4ii3
  Stage: 0.55s.  Cmake: 5.89s.  Build: 3.84s.  Install: 0.20s.  Post-install: 0.06s.  Total: 10.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-wgyrz3vdqwss5bnfsfxoclkbcjcg4ii3
==> Installing parmetis-4.0.3-lus5ri2vnrlxkjdoy6xwdhsdajgnu5cf [59/68]
==> No binary for parmetis-4.0.3-lus5ri2vnrlxkjdoy6xwdhsdajgnu5cf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-lus5ri2vnrlxkjdoy6xwdhsdajgnu5cf
  Stage: 0.79s.  Cmake: 0.88s.  Build: 1.59s.  Install: 0.17s.  Post-install: 0.06s.  Total: 3.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-lus5ri2vnrlxkjdoy6xwdhsdajgnu5cf
==> Installing hdf5-1.12.2-geaxdf6rjnjcjxzahpcz3k2iijemgvvz [60/68]
==> No binary for hdf5-1.12.2-geaxdf6rjnjcjxzahpcz3k2iijemgvvz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-geaxdf6rjnjcjxzahpcz3k2iijemgvvz
  Stage: 1.20s.  Cmake: 28.67s.  Build: 22.74s.  Install: 0.74s.  Post-install: 0.18s.  Total: 53.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-geaxdf6rjnjcjxzahpcz3k2iijemgvvz
==> Installing parallel-netcdf-1.12.3-jfb2gdwcq665v2wg6oaieegp2uj3ee6k [61/68]
==> No binary for parallel-netcdf-1.12.3-jfb2gdwcq665v2wg6oaieegp2uj3ee6k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-jfb2gdwcq665v2wg6oaieegp2uj3ee6k
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 31.25s.  Build: 33.62s.  Install: 1.59s.  Post-install: 0.08s.  Total: 1m 7.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-jfb2gdwcq665v2wg6oaieegp2uj3ee6k
==> Installing armadillo-9.800.3-fqywqqhhelrokfka7fwjceydrzxn4id4 [62/68]
==> No binary for armadillo-9.800.3-fqywqqhhelrokfka7fwjceydrzxn4id4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-fqywqqhhelrokfka7fwjceydrzxn4id4
  Stage: 0.97s.  Cmake: 0.77s.  Build: 0.69s.  Install: 0.14s.  Post-install: 0.15s.  Total: 2.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-fqywqqhhelrokfka7fwjceydrzxn4id4
==> Installing superlu-dist-8.2.1-fdf2flwuxdrfkn6trttvvhusajkifykn [63/68]
==> No binary for superlu-dist-8.2.1-fdf2flwuxdrfkn6trttvvhusajkifykn found: installing from source
==> Fetching https://github.com/xiaoyeli/superlu_dist/archive/v8.2.1.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-fdf2flwuxdrfkn6trttvvhusajkifykn
  Stage: 1.86s.  Cmake: 7.00s.  Build: 9.36s.  Install: 0.34s.  Post-install: 0.09s.  Total: 18.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-fdf2flwuxdrfkn6trttvvhusajkifykn
==> Installing cgns-4.4.0-wnuhxmaxhbqms6sb6qbuj4yavsw4k7fo [64/68]
==> No binary for cgns-4.4.0-wnuhxmaxhbqms6sb6qbuj4yavsw4k7fo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-wnuhxmaxhbqms6sb6qbuj4yavsw4k7fo
  Stage: 0.55s.  Cmake: 2.54s.  Build: 26.60s.  Install: 0.31s.  Post-install: 0.06s.  Total: 30.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-wnuhxmaxhbqms6sb6qbuj4yavsw4k7fo
==> Installing matio-1.5.17-qfgzehqxnyfglmxmh64me3ajdwkkds5x [65/68]
==> No binary for matio-1.5.17-qfgzehqxnyfglmxmh64me3ajdwkkds5x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-qfgzehqxnyfglmxmh64me3ajdwkkds5x
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 9.69s.  Build: 15.67s.  Install: 0.38s.  Post-install: 0.06s.  Total: 26.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-qfgzehqxnyfglmxmh64me3ajdwkkds5x
==> Installing netcdf-c-4.9.2-vu4ows4sei6ck2wezkqnsvvhlwrm2hse [66/68]
==> No binary for netcdf-c-4.9.2-vu4ows4sei6ck2wezkqnsvvhlwrm2hse found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-vu4ows4sei6ck2wezkqnsvvhlwrm2hse
  Stage: 1.35s.  Autoreconf: 0.00s.  Configure: 30.15s.  Build: 15.35s.  Install: 2.00s.  Post-install: 0.07s.  Total: 49.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-vu4ows4sei6ck2wezkqnsvvhlwrm2hse
==> Installing trilinos-15.0.0-wmw4rgkakpwqmbo3nnjt5lse7bdwp2zn [67/68]
==> No binary for trilinos-15.0.0-wmw4rgkakpwqmbo3nnjt5lse7bdwp2zn found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-wmw4rgkakpwqmbo3nnjt5lse7bdwp2zn
  Stage: 31.89s.  Cmake: 19.33s.  Build: 11m 12.49s.  Install: 3.79s.  Post-install: 1.52s.  Total: 12m 9.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wmw4rgkakpwqmbo3nnjt5lse7bdwp2zn
==> Installing moris-main-uuhmkzs5qqnqegnyqn5li3626yeodxve [68/68]
==> No binary for moris-main-uuhmkzs5qqnqegnyqn5li3626yeodxve found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-uuhmkzs5qqnqegnyqn5li3626yeodxve
  Stage: 0.00s.  Cmake: 8.20s.  Build: 9m 23.10s.  Install: 34.22s.  Post-install: 2.64s.  Total: 10m 8.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-uuhmkzs5qqnqegnyqn5li3626yeodxve
==> Updating view at /projects/NT_Morph/.spack-env/view
Building MORIS version of Plato!
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [3/79]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.59s.  Configure: 17.53s.  Build: 16.63s.  Install: 0.17s.  Post-install: 0.07s.  Total: 35.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [5/79]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 14.81s.  Build: 12.64s.  Install: 0.98s.  Post-install: 0.13s.  Total: 29.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-p2myekjlkt2efxjh2z5zmwzotsnhyolx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-2gxud2z3q6fxsjzbmar5ut6fc6r34k55
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [14/79]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.33s.  Autoreconf: 0.01s.  Configure: 9.08s.  Build: 1.27s.  Install: 0.49s.  Post-install: 0.09s.  Total: 12.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-lameyqy36zcysqsf27ilkn4sc2f4ejab
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [19/79]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 6.73s.  Build: 0.76s.  Install: 0.34s.  Post-install: 0.04s.  Total: 8.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [25/79]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 27.83s.  Build: 0.91s.  Install: 0.69s.  Post-install: 0.06s.  Total: 30.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-kpczl4sl5itq2dwrcasunlyex2yng2z3
==> Installing Tpmumps-3.0.4-zlxovpzdcmfkq4lxxurmje2k2qdv2rot [30/79]
==> No binary for Tpmumps-3.0.4-zlxovpzdcmfkq4lxxurmje2k2qdv2rot found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-zlxovpzdcmfkq4lxxurmje2k2qdv2rot
  Stage: 1.18s.  Autoreconf: 0.77s.  Configure: 7.03s.  Build: 13.79s.  Install: 0.28s.  Post-install: 0.05s.  Total: 23.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-zlxovpzdcmfkq4lxxurmje2k2qdv2rot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-4w6r452o732iajnewedwgkpocw7zxbqb
==> Installing libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o [32/79]
==> No binary for libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 10.06s.  Build: 1.30s.  Install: 0.52s.  Post-install: 0.07s.  Total: 12.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
==> Installing swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh [35/79]
==> No binary for swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 12.83s.  Build: 4.14s.  Install: 7.73s.  Post-install: 0.18s.  Total: 25.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-gqoj7gki2zvrmyzqdek3u3isxteh4hg7
==> Installing ipopt-3.14.5-roxxqqkk2rownsyfphkk2r34jgltemfm [41/79]
==> No binary for ipopt-3.14.5-roxxqqkk2rownsyfphkk2r34jgltemfm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-roxxqqkk2rownsyfphkk2r34jgltemfm
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 14.19s.  Build: 1m 46.43s.  Install: 1.02s.  Post-install: 0.08s.  Total: 2m 2.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-roxxqqkk2rownsyfphkk2r34jgltemfm
==> Installing expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc [42/79]
==> No binary for expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 8.96s.  Build: 4.93s.  Install: 0.52s.  Post-install: 0.04s.  Total: 14.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-lxolto5zakx6kcnhglsdl57l6owr5mow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-exgtncp3nifs4k3fuu24a3djhtkos47p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
==> Installing sqlite-3.43.2-dwdkcn5nop6cikpkspuwg4idlekwfjms [48/79]
==> No binary for sqlite-3.43.2-dwdkcn5nop6cikpkspuwg4idlekwfjms found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-dwdkcn5nop6cikpkspuwg4idlekwfjms
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 6.33s.  Build: 1m 0.11s.  Install: 0.33s.  Post-install: 0.06s.  Total: 1m 7.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-dwdkcn5nop6cikpkspuwg4idlekwfjms
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-sisslwgqwtx77kgiswen4nmjnbblntxb
==> Installing python-3.11.6-4wlrppauo2ogodmasyrohiskzigmb5r5 [52/79]
==> No binary for python-3.11.6-4wlrppauo2ogodmasyrohiskzigmb5r5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-4wlrppauo2ogodmasyrohiskzigmb5r5
  Stage: 1.35s.  Configure: 1m 2.42s.  Build: 19.04s.  Install: 10.38s.  Post-install: 1.46s.  Total: 1m 34.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-4wlrppauo2ogodmasyrohiskzigmb5r5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-45l4zfmjqkid4u6kfilkirdpqduposoq
==> Installing googletest-1.12.1-d4omlekj2sewavtyy2jvbxqikmpxybjp [54/79]
==> No binary for googletest-1.12.1-d4omlekj2sewavtyy2jvbxqikmpxybjp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-d4omlekj2sewavtyy2jvbxqikmpxybjp
  Stage: 0.52s.  Cmake: 1.39s.  Build: 8.58s.  Install: 0.16s.  Post-install: 0.05s.  Total: 10.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-d4omlekj2sewavtyy2jvbxqikmpxybjp
==> Installing esp-121Lin-szcrfobffqs65b6bobnbs3jhb3ktna5m [55/79]
==> No binary for esp-121Lin-szcrfobffqs65b6bobnbs3jhb3ktna5m found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-szcrfobffqs65b6bobnbs3jhb3ktna5m
  Stage: 12.95s.  Install: 0.41s.  Post-install: 0.94s.  Total: 14.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-szcrfobffqs65b6bobnbs3jhb3ktna5m
==> Installing ninja-1.11.1-7gvjliqdp4l5yv6cafsk5gla36cux4qj [56/79]
==> No binary for ninja-1.11.1-7gvjliqdp4l5yv6cafsk5gla36cux4qj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-7gvjliqdp4l5yv6cafsk5gla36cux4qj
  Stage: 0.25s.  Configure: 19.90s.  Install: 0.01s.  Post-install: 0.06s.  Total: 20.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-7gvjliqdp4l5yv6cafsk5gla36cux4qj
==> Installing py-pip-23.1.2-byt2gznxftjxyvd6q34ysqeytob4rit5 [57/79]
==> No binary for py-pip-23.1.2-byt2gznxftjxyvd6q34ysqeytob4rit5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-byt2gznxftjxyvd6q34ysqeytob4rit5
  Stage: 0.40s.  Install: 2.24s.  Post-install: 0.21s.  Total: 2.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-byt2gznxftjxyvd6q34ysqeytob4rit5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-3ohfq2koell2cyvuxlsubjixo5muhedi
==> Installing py-wheel-0.41.2-t6hbzfssznw377tphnjay5vdbgojmngu [59/79]
==> No binary for py-wheel-0.41.2-t6hbzfssznw377tphnjay5vdbgojmngu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-t6hbzfssznw377tphnjay5vdbgojmngu
  Stage: 0.21s.  Install: 0.49s.  Post-install: 0.06s.  Total: 0.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-t6hbzfssznw377tphnjay5vdbgojmngu
==> Installing py-setuptools-68.0.0-kc7cgpyulmht6gw2vlmr5ldemdonefqh [60/79]
==> No binary for py-setuptools-68.0.0-kc7cgpyulmht6gw2vlmr5ldemdonefqh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-kc7cgpyulmht6gw2vlmr5ldemdonefqh
  Stage: 0.36s.  Install: 0.80s.  Post-install: 0.12s.  Total: 1.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-kc7cgpyulmht6gw2vlmr5ldemdonefqh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-btctm5jjetoeoxfdel2mcurk3j63dmpi
==> Installing py-flit-core-3.9.0-whhrsknct2obtda6ixrp6ao3fsju2qqh [62/79]
==> No binary for py-flit-core-3.9.0-whhrsknct2obtda6ixrp6ao3fsju2qqh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-whhrsknct2obtda6ixrp6ao3fsju2qqh
  Stage: 0.30s.  Install: 0.69s.  Post-install: 0.07s.  Total: 1.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-whhrsknct2obtda6ixrp6ao3fsju2qqh
==> Installing py-cython-3.0.4-wx4ttilg74d24ngu5issg6ncjno54xu4 [63/79]
==> No binary for py-cython-3.0.4-wx4ttilg74d24ngu5issg6ncjno54xu4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-wx4ttilg74d24ngu5issg6ncjno54xu4
  Stage: 0.36s.  Install: 2m 33.62s.  Post-install: 0.16s.  Total: 2m 34.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.4-wx4ttilg74d24ngu5issg6ncjno54xu4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-wgyrz3vdqwss5bnfsfxoclkbcjcg4ii3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-jfb2gdwcq665v2wg6oaieegp2uj3ee6k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-lus5ri2vnrlxkjdoy6xwdhsdajgnu5cf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-geaxdf6rjnjcjxzahpcz3k2iijemgvvz
==> Installing py-packaging-23.1-wkksdi7ft222u3lghx3vtmss2gcvdgg7 [68/79]
==> No binary for py-packaging-23.1-wkksdi7ft222u3lghx3vtmss2gcvdgg7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-wkksdi7ft222u3lghx3vtmss2gcvdgg7
  Stage: 0.32s.  Install: 0.66s.  Post-install: 0.05s.  Total: 1.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-wkksdi7ft222u3lghx3vtmss2gcvdgg7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-fqywqqhhelrokfka7fwjceydrzxn4id4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-fdf2flwuxdrfkn6trttvvhusajkifykn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-wnuhxmaxhbqms6sb6qbuj4yavsw4k7fo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-vu4ows4sei6ck2wezkqnsvvhlwrm2hse
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-qfgzehqxnyfglmxmh64me3ajdwkkds5x
==> Installing py-pyproject-metadata-0.7.1-gp3nywhvhd6wgwje444olaoc2pgebjo6 [74/79]
==> No binary for py-pyproject-metadata-0.7.1-gp3nywhvhd6wgwje444olaoc2pgebjo6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-gp3nywhvhd6wgwje444olaoc2pgebjo6
  Stage: 0.28s.  Install: 0.78s.  Post-install: 0.05s.  Total: 1.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-gp3nywhvhd6wgwje444olaoc2pgebjo6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wmw4rgkakpwqmbo3nnjt5lse7bdwp2zn
==> Installing py-numpy-1.26.3-sd7xy3or7wpgtog4vzzymelc7sbx6jec [76/79]
==> No binary for py-numpy-1.26.3-sd7xy3or7wpgtog4vzzymelc7sbx6jec found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.3.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.3-sd7xy3or7wpgtog4vzzymelc7sbx6jec
  Stage: 1.15s.  Install: 51.28s.  Post-install: 0.31s.  Total: 52.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-sd7xy3or7wpgtog4vzzymelc7sbx6jec
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-uuhmkzs5qqnqegnyqn5li3626yeodxve
==> Installing nlopt-2.7.0-vzznhqp52lmeussojmo66kmeofyhev5s [78/79]
==> No binary for nlopt-2.7.0-vzznhqp52lmeussojmo66kmeofyhev5s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-vzznhqp52lmeussojmo66kmeofyhev5s
  Stage: 0.52s.  Cmake: 5.78s.  Build: 7.78s.  Install: 0.18s.  Post-install: 0.06s.  Total: 14.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-vzznhqp52lmeussojmo66kmeofyhev5s
==> Installing platoengine-develop-46acujbwmxszrdncspchx7if7r67fqo3 [79/79]
==> No binary for platoengine-develop-46acujbwmxszrdncspchx7if7r67fqo3 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-46acujbwmxszrdncspchx7if7r67fqo3
  Stage: 0.00s.  Cmake: 6.67s.  Build: 2m 10.19s.  Install: 1.41s.  Post-install: 1.25s.  Total: 2m 19.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-46acujbwmxszrdncspchx7if7r67fqo3
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-lameyqy36zcysqsf27ilkn4sc2f4ejab
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-2gxud2z3q6fxsjzbmar5ut6fc6r34k55
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-d4omlekj2sewavtyy2jvbxqikmpxybjp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-p2myekjlkt2efxjh2z5zmwzotsnhyolx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-gqee4bly7s7jgebkmcnrockhduhl4djq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-zm22zo3gkqpfmgtv6od6o6bh7fdg2325
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-4w6r452o732iajnewedwgkpocw7zxbqb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-kpczl4sl5itq2dwrcasunlyex2yng2z3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-zlxovpzdcmfkq4lxxurmje2k2qdv2rot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-gqoj7gki2zvrmyzqdek3u3isxteh4hg7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-roxxqqkk2rownsyfphkk2r34jgltemfm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-lxolto5zakx6kcnhglsdl57l6owr5mow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-exgtncp3nifs4k3fuu24a3djhtkos47p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-dwdkcn5nop6cikpkspuwg4idlekwfjms
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-4.2.2-sisslwgqwtx77kgiswen4nmjnbblntxb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
==> Installing arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot [52/73]
==> No binary for arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot
  Stage: 4.86s.  Cmake: 0.37s.  Build: 0.06s.  Install: 0.10s.  Post-install: 0.05s.  Total: 5.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-4wlrppauo2ogodmasyrohiskzigmb5r5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-45l4zfmjqkid4u6kfilkirdpqduposoq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-szcrfobffqs65b6bobnbs3jhb3ktna5m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-sd7xy3or7wpgtog4vzzymelc7sbx6jec
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-3ohfq2koell2cyvuxlsubjixo5muhedi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-vzznhqp52lmeussojmo66kmeofyhev5s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-btctm5jjetoeoxfdel2mcurk3j63dmpi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-geaxdf6rjnjcjxzahpcz3k2iijemgvvz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-lus5ri2vnrlxkjdoy6xwdhsdajgnu5cf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-wgyrz3vdqwss5bnfsfxoclkbcjcg4ii3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-jfb2gdwcq665v2wg6oaieegp2uj3ee6k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-wnuhxmaxhbqms6sb6qbuj4yavsw4k7fo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-qfgzehqxnyfglmxmh64me3ajdwkkds5x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.2.1-fdf2flwuxdrfkn6trttvvhusajkifykn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-fqywqqhhelrokfka7fwjceydrzxn4id4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-vu4ows4sei6ck2wezkqnsvvhlwrm2hse
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-wmw4rgkakpwqmbo3nnjt5lse7bdwp2zn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-uuhmkzs5qqnqegnyqn5li3626yeodxve
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-46acujbwmxszrdncspchx7if7r67fqo3
==> Installing platoanalyze-develop-cr2heh27m665gr32uped3n3u7xl4l3t3 [72/73]
==> No binary for platoanalyze-develop-cr2heh27m665gr32uped3n3u7xl4l3t3 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-cr2heh27m665gr32uped3n3u7xl4l3t3
  Stage: 0.00s.  Cmake: 3.31s.  Build: 7m 21.07s.  Install: 0.81s.  Post-install: 0.27s.  Total: 7m 25.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-cr2heh27m665gr32uped3n3u7xl4l3t3
==> Installing morphormtests-main-c4v6ps4ycenxafaqvhvqng6lefakujba [73/73]
==> No binary for morphormtests-main-c4v6ps4ycenxafaqvhvqng6lefakujba found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-c4v6ps4ycenxafaqvhvqng6lefakujba
  Stage: 0.00s.  Cmake: 2.91s.  Build: 2m 22.72s.  Install: 0.29s.  Post-install: 0.10s.  Total: 2m 26.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-c4v6ps4ycenxafaqvhvqng6lefakujba
==> Updating view at /projects/NT_Morph/.spack-env/view

Moris test location is /projects/NT_Morph/moris/spack-build-uuhmkzs

Internal ctest changing into directory: /projects/NT_Morph/moris/spack-build-uuhmkzs
Test project /projects/NT_Morph/moris/spack-build-uuhmkzs
        Start   1: ASR-test-1-procs
  1/130 Test   #1: ASR-test-1-procs .................................................   Passed    0.18 sec
        Start   2: ASR-test-2-procs
  2/130 Test   #2: ASR-test-2-procs .................................................   Passed    0.18 sec
        Start   3: ASR-test-4-procs
  3/130 Test   #3: ASR-test-4-procs .................................................   Passed    0.19 sec
        Start   4: CHR-test-1-procs
  4/130 Test   #4: CHR-test-1-procs .................................................   Passed    1.37 sec
        Start   5: CHR-test-2-procs
  5/130 Test   #5: CHR-test-2-procs .................................................   Passed    1.40 sec
        Start   6: CHR-test-4-procs
  6/130 Test   #6: CHR-test-4-procs .................................................   Passed    1.37 sec
        Start   7: CNT-test-1-procs
  7/130 Test   #7: CNT-test-1-procs .................................................   Passed    0.17 sec
        Start   8: CNT-test-2-procs
  8/130 Test   #8: CNT-test-2-procs .................................................   Passed    0.19 sec
        Start   9: CNT-test-4-procs
  9/130 Test   #9: CNT-test-4-procs .................................................   Passed    0.18 sec
        Start  10: EXC-test-1-procs
 10/130 Test  #10: EXC-test-1-procs .................................................   Passed    0.19 sec
        Start  11: EXC-test-2-procs
 11/130 Test  #11: EXC-test-2-procs .................................................   Passed    0.19 sec
        Start  12: EXC-test-4-procs
 12/130 Test  #12: EXC-test-4-procs .................................................   Passed    0.19 sec
        Start  13: IOS-test-1-procs
 13/130 Test  #13: IOS-test-1-procs .................................................   Passed    0.17 sec
        Start  14: IOS-test-2-procs
 14/130 Test  #14: IOS-test-2-procs .................................................   Passed    0.17 sec
        Start  15: IOS-test-4-procs
 15/130 Test  #15: IOS-test-4-procs .................................................   Passed    0.18 sec
        Start  16: ALG-test-1-procs
 16/130 Test  #16: ALG-test-1-procs .................................................   Passed    0.17 sec
        Start  17: ALG-test-2-procs
 17/130 Test  #17: ALG-test-2-procs .................................................   Passed    0.18 sec
        Start  18: ALG-test-4-procs
 18/130 Test  #18: ALG-test-4-procs .................................................   Passed    0.18 sec
        Start  19: LINALG-test-1-procs
 19/130 Test  #19: LINALG-test-1-procs ..............................................   Passed   45.49 sec
        Start  20: LINALG-test-2-procs
 20/130 Test  #20: LINALG-test-2-procs ..............................................   Passed   50.20 sec
        Start  21: LINALG-test-4-procs
 21/130 Test  #21: LINALG-test-4-procs ..............................................   Passed   56.87 sec
        Start  22: COM-test-1-procs
 22/130 Test  #22: COM-test-1-procs .................................................   Passed    0.19 sec
        Start  23: COM-test-2-procs
 23/130 Test  #23: COM-test-2-procs .................................................   Passed    0.18 sec
        Start  24: COM-test-4-procs
 24/130 Test  #24: COM-test-4-procs .................................................   Passed    0.19 sec
        Start  25: DLA-test-1-procs
 25/130 Test  #25: DLA-test-1-procs .................................................   Passed    0.21 sec
        Start  26: DLA-test-2-procs
 26/130 Test  #26: DLA-test-2-procs .................................................   Passed    0.19 sec
        Start  27: DLA-test-4-procs
 27/130 Test  #27: DLA-test-4-procs .................................................   Passed    0.21 sec
        Start  28: MTK-test-1-procs
 28/130 Test  #28: MTK-test-1-procs .................................................   Passed    0.49 sec
        Start  29: MTK-test-2-procs
 29/130 Test  #29: MTK-test-2-procs .................................................   Passed    0.24 sec
        Start  30: MTK-test-4-procs
 30/130 Test  #30: MTK-test-4-procs .................................................   Passed    0.26 sec
        Start  31: HMR-test-1-procs
 31/130 Test  #31: HMR-test-1-procs .................................................   Passed   13.40 sec
        Start  32: HMR-test-2-procs
 32/130 Test  #32: HMR-test-2-procs .................................................   Passed   41.77 sec
        Start  33: HMR-test-4-procs
 33/130 Test  #33: HMR-test-4-procs .................................................   Passed   47.48 sec
        Start  34: HMR-test-12-procs
 34/130 Test  #34: HMR-test-12-procs ................................................   Passed    0.36 sec
        Start  35: GEN-test-1-procs
 35/130 Test  #35: GEN-test-1-procs .................................................   Passed    6.28 sec
        Start  36: GEN-test-2-procs
 36/130 Test  #36: GEN-test-2-procs .................................................   Passed    4.83 sec
        Start  37: GEN-test-4-procs
 37/130 Test  #37: GEN-test-4-procs .................................................   Passed    3.67 sec
        Start  38: MSI-test-1-procs
 38/130 Test  #38: MSI-test-1-procs .................................................   Passed    0.27 sec
        Start  39: MSI-test-2-procs
 39/130 Test  #39: MSI-test-2-procs .................................................   Passed    0.21 sec
        Start  40: MSI-test-4-procs
 40/130 Test  #40: MSI-test-4-procs .................................................   Passed    0.22 sec
        Start  41: NLA-test-1-procs
 41/130 Test  #41: NLA-test-1-procs .................................................   Passed    0.20 sec
        Start  42: NLA-test-2-procs
 42/130 Test  #42: NLA-test-2-procs .................................................   Passed    0.20 sec
        Start  43: NLA-test-4-procs
 43/130 Test  #43: NLA-test-4-procs .................................................   Passed   22.24 sec
        Start  44: WRK-test-1-procs
 44/130 Test  #44: WRK-test-1-procs .................................................***Failed    2.29 sec
        Start  45: WRK-test-2-procs
 45/130 Test  #45: WRK-test-2-procs .................................................   Passed    0.21 sec
        Start  46: WRK-test-4-procs
 46/130 Test  #46: WRK-test-4-procs .................................................   Passed    0.22 sec
        Start  47: XTK-test-1-procs
 47/130 Test  #47: XTK-test-1-procs .................................................   Passed    0.72 sec
        Start  48: XTK-test-2-procs
 48/130 Test  #48: XTK-test-2-procs .................................................   Passed    0.42 sec
        Start  49: XTK-test-4-procs
 49/130 Test  #49: XTK-test-4-procs .................................................   Passed    0.40 sec
        Start  50: TOL-test-1-procs
 50/130 Test  #50: TOL-test-1-procs .................................................   Passed    0.16 sec
        Start  51: TOL-test-2-procs
 51/130 Test  #51: TOL-test-2-procs .................................................   Passed    0.18 sec
        Start  52: TOL-test-4-procs
 52/130 Test  #52: TOL-test-4-procs .................................................   Passed    0.19 sec
        Start  53: MDL-test-1-procs
 53/130 Test  #53: MDL-test-1-procs .................................................   Passed   87.00 sec
        Start  54: MDL-test-2-procs
 54/130 Test  #54: MDL-test-2-procs .................................................   Passed    1.22 sec
        Start  55: MDL-test-4-procs
 55/130 Test  #55: MDL-test-4-procs .................................................   Passed    0.23 sec
        Start  56: INT-test-1-procs
 56/130 Test  #56: INT-test-1-procs .................................................   Passed  272.15 sec
        Start  57: INT-test-2-procs
 57/130 Test  #57: INT-test-2-procs .................................................   Passed  278.52 sec
        Start  58: INT-test-4-procs
 58/130 Test  #58: INT-test-4-procs .................................................   Passed  291.26 sec
        Start  59: TSA-test-1-procs
 59/130 Test  #59: TSA-test-1-procs .................................................   Passed    0.59 sec
        Start  60: TSA-test-2-procs
 60/130 Test  #60: TSA-test-2-procs .................................................   Passed    0.20 sec
        Start  61: TSA-test-4-procs
 61/130 Test  #61: TSA-test-4-procs .................................................   Passed    0.21 sec
        Start  62: SDF-test-1-procs
 62/130 Test  #62: SDF-test-1-procs .................................................   Passed    0.23 sec
        Start  63: SDF-test-2-procs
 63/130 Test  #63: SDF-test-2-procs .................................................   Passed    0.20 sec
        Start  64: SDF-test-4-procs
 64/130 Test  #64: SDF-test-4-procs .................................................   Passed    0.20 sec
        Start  65: VIS-test-1-procs
 65/130 Test  #65: VIS-test-1-procs .................................................***Failed    2.35 sec
        Start  66: VIS-test-2-procs
 66/130 Test  #66: VIS-test-2-procs .................................................   Passed    0.22 sec
        Start  67: VIS-test-4-procs
 67/130 Test  #67: VIS-test-4-procs .................................................   Passed    0.22 sec
        Start  68: OPT-test-1-procs
 68/130 Test  #68: OPT-test-1-procs .................................................***Failed    2.17 sec
        Start  69: OPT-test-2-procs
 69/130 Test  #69: OPT-test-2-procs .................................................***Failed    1.18 sec
        Start  70: OPT-test-4-procs
 70/130 Test  #70: OPT-test-4-procs .................................................***Failed    1.18 sec
        Start  71: Channel_with_Four_Cylinders_Static-1-procs
 71/130 Test  #71: Channel_with_Four_Cylinders_Static-1-procs .......................   Passed  144.76 sec
        Start  72: Channel_with_Four_Cylinders_Static-4-procs
 72/130 Test  #72: Channel_with_Four_Cylinders_Static-4-procs .......................   Passed   62.71 sec
        Start  73: Channel_with_Four_Cylinders_Static_Temp_Only-1-procs
 73/130 Test  #73: Channel_with_Four_Cylinders_Static_Temp_Only-1-procs .............   Passed   15.74 sec
        Start  74: Channel_with_Four_Cylinders_Static_Temp_Only-2-procs
 74/130 Test  #74: Channel_with_Four_Cylinders_Static_Temp_Only-2-procs .............   Passed    9.06 sec
        Start  75: Heated_Sphere-1-procs
 75/130 Test  #75: Heated_Sphere-1-procs ............................................   Passed   12.33 sec
        Start  76: Heated_Sphere-4-procs
 76/130 Test  #76: Heated_Sphere-4-procs ............................................   Passed    4.00 sec
        Start  77: Two_Material_Bar-1-procs
 77/130 Test  #77: Two_Material_Bar-1-procs .........................................   Passed    1.43 sec
        Start  78: Single_Phase_Hollow_Cylinder_Static-1-procs
 78/130 Test  #78: Single_Phase_Hollow_Cylinder_Static-1-procs ......................   Passed    0.48 sec
        Start  79: Fick_Problem
 79/130 Test  #79: Fick_Problem .....................................................   Passed   13.54 sec
        Start  80: Comsol_conform
 80/130 Test  #80: Comsol_conform ...................................................   Passed    5.04 sec
        Start  81: Comsol_cut
 81/130 Test  #81: Comsol_cut .......................................................   Passed   25.58 sec
        Start  82: Grain_Structure-1-procs
 82/130 Test  #82: Grain_Structure-1-procs ..........................................   Passed    0.77 sec
        Start  83: Voxel_Grain_Structure-1-procs
 83/130 Test  #83: Voxel_Grain_Structure-1-procs ....................................   Passed  223.04 sec
        Start  84: Field_Example-1-procs
 84/130 Test  #84: Field_Example-1-procs ............................................   Passed    3.54 sec
        Start  85: HeatConduction-1-procs
 85/130 Test  #85: HeatConduction-1-procs ...........................................   Passed    1.34 sec
        Start  86: STK_XTK_HeatConduction-1-procs
 86/130 Test  #86: STK_XTK_HeatConduction-1-procs ...................................   Passed    0.59 sec
        Start  87: Laplace-1-procs
 87/130 Test  #87: Laplace-1-procs ..................................................   Passed    0.33 sec
        Start  88: Laplace-4-procs
 88/130 Test  #88: Laplace-4-procs ..................................................   Passed    0.35 sec
        Start  89: Thick_Pressure_Vessel-1-procs
 89/130 Test  #89: Thick_Pressure_Vessel-1-procs ....................................   Passed   87.08 sec
        Start  90: Thick_Pressure_Vessel-4-procs
 90/130 Test  #90: Thick_Pressure_Vessel-4-procs ....................................   Passed  154.27 sec
        Start  91: Two_Bar_Truss-1-procs
 91/130 Test  #91: Two_Bar_Truss-1-procs ............................................   Passed   10.17 sec
        Start  92: Bar_Lin_Disp_Quad_Diff-1-procs
 92/130 Test  #92: Bar_Lin_Disp_Quad_Diff-1-procs ...................................   Passed    3.13 sec
        Start  93: Beam_Temperature_Field-1-procs
 93/130 Test  #93: Beam_Temperature_Field-1-procs ...................................   Passed    1.19 sec
        Start  94: Axisymmetric_Problem-1-procs
 94/130 Test  #94: Axisymmetric_Problem-1-procs .....................................   Passed    0.26 sec
        Start  95: Homogenization_2D
 95/130 Test  #95: Homogenization_2D ................................................   Passed    0.42 sec
        Start  96: Homogenization_3D
 96/130 Test  #96: Homogenization_3D ................................................   Passed    3.22 sec
        Start  97: Zienkiewicz_Zhu_Elemental_Field-1-procs
 97/130 Test  #97: Zienkiewicz_Zhu_Elemental_Field-1-procs ..........................   Passed    0.34 sec
        Start  98: single_element
 98/130 Test  #98: single_element ...................................................   Passed    0.26 sec
        Start  99: AxisymmetricProblem-1-procs
 99/130 Test  #99: AxisymmetricProblem-1-procs ......................................   Passed    6.40 sec
        Start 100: Cantilever_Eigen-1-procs
100/130 Test #100: Cantilever_Eigen-1-procs .........................................   Passed   51.05 sec
        Start 101: Heated_Channel_2D-1-procs
101/130 Test #101: Heated_Channel_2D-1-procs ........................................   Passed   41.18 sec
        Start 102: Channel_2D_Static-1-procs
102/130 Test #102: Channel_2D_Static-1-procs ........................................   Passed   17.38 sec
        Start 103: Channel_2D_Static-2-procs
103/130 Test #103: Channel_2D_Static-2-procs ........................................   Passed    9.87 sec
        Start 104: Couette_Flow_Static-1-procs
104/130 Test #104: Couette_Flow_Static-1-procs ......................................   Passed    6.72 sec
        Start 105: Couette_Flow_Static-2-procs
105/130 Test #105: Couette_Flow_Static-2-procs ......................................   Passed    3.68 sec
        Start 106: Oscillator-1-procs
106/130 Test #106: Oscillator-1-procs ...............................................   Passed  122.04 sec
        Start 107: Shape_Sensitivity_Sweep-1-procs
107/130 Test #107: Shape_Sensitivity_Sweep-1-procs ..................................   Passed    0.51 sec
        Start 108: Shape_Sensitivity_Bspline-1-procs
108/130 Test #108: Shape_Sensitivity_Bspline-1-procs ................................   Passed   40.02 sec
        Start 109: Shape_Sensitivity_Circle_Sweep_Transient-1-procs
109/130 Test #109: Shape_Sensitivity_Circle_Sweep_Transient-1-procs .................   Passed    4.29 sec
        Start 110: Shape_Sensitivity_Circle_Sweep_Thermoelastic_Transient-1-procs
110/130 Test #110: Shape_Sensitivity_Circle_Sweep_Thermoelastic_Transient-1-procs ...   Passed    9.83 sec
        Start 111: Shape_Sensitivity_Circle_Sweep_Thermoelastic-1-procs
111/130 Test #111: Shape_Sensitivity_Circle_Sweep_Thermoelastic-1-procs .............   Passed    2.28 sec
        Start 112: Shape_Sensitivity_Circle_Sweep_Thermoelastic-2-procs
112/130 Test #112: Shape_Sensitivity_Circle_Sweep_Thermoelastic-2-procs .............   Passed    0.20 sec
        Start 113: Shape_Sensitivity_Two_Material_Sweep_Thermoelastic-1-procs
113/130 Test #113: Shape_Sensitivity_Two_Material_Sweep_Thermoelastic-1-procs .......   Passed    6.30 sec
        Start 114: SA_Cut_Bar_Static-1-procs
114/130 Test #114: SA_Cut_Bar_Static-1-procs ........................................   Passed    0.39 sec
        Start 115: SA_Cut_PCBar_Transient-1-procs
115/130 Test #115: SA_Cut_PCBar_Transient-1-procs ...................................   Passed    8.12 sec
        Start 116: HeatMethod-1-procs
116/130 Test #116: HeatMethod-1-procs ...............................................   Passed  154.57 sec
        Start 117: SA_Cluster_Measure-1-procs
117/130 Test #117: SA_Cluster_Measure-1-procs .......................................   Passed    1.42 sec
        Start 118: Channel2D-1-procs
118/130 Test #118: Channel2D-1-procs ................................................   Passed   22.87 sec
        Start 119: Channel2D-3-procs
119/130 Test #119: Channel2D-3-procs ................................................   Passed   11.01 sec
        Start 120: ChannelTurbulent2D-1-procs
120/130 Test #120: ChannelTurbulent2D-1-procs .......................................   Passed  277.26 sec
        Start 121: ChannelTurbulent2D-3-procs
121/130 Test #121: ChannelTurbulent2D-3-procs .......................................   Passed  119.72 sec
        Start 122: Contact_Sensitivity_Test-1-procs
122/130 Test #122: Contact_Sensitivity_Test-1-procs .................................   Passed  203.04 sec
        Start 123: Bedding_Sensitivity_Test-1-procs
123/130 Test #123: Bedding_Sensitivity_Test-1-procs .................................   Passed   33.40 sec
        Start 124: Bedding_Sensitivity_Test-4-procs
124/130 Test #124: Bedding_Sensitivity_Test-4-procs .................................   Passed   11.34 sec
        Start 125: One_Element_Mat_Geo_Pdv_sweep-1-procs
125/130 Test #125: One_Element_Mat_Geo_Pdv_sweep-1-procs ............................   Passed    0.34 sec
        Start 126: uBend_2D_Optimization-1-procs
126/130 Test #126: uBend_2D_Optimization-1-procs ....................................   Passed  364.66 sec
        Start 127: uBend_2D_Optimization-4-procs
127/130 Test #127: uBend_2D_Optimization-4-procs ....................................   Passed  121.50 sec
        Start 128: Image_Bear-1-procs
128/130 Test #128: Image_Bear-1-procs ...............................................   Passed    5.64 sec
        Start 129: OBJ_Sphere-1-procs
129/130 Test #129: OBJ_Sphere-1-procs ...............................................   Passed    6.50 sec
        Start 130: Pre_Defined_Diamond-1-procs
130/130 Test #130: Pre_Defined_Diamond-1-procs ......................................   Passed    1.07 sec

96% tests passed, 5 tests failed out of 130

Total Test time (real) = 3696.70 sec

The following tests FAILED:
	 44 - WRK-test-1-procs (Failed)
	 65 - VIS-test-1-procs (Failed)
	 68 - OPT-test-1-procs (Failed)
	 69 - OPT-test-2-procs (Failed)
	 70 - OPT-test-4-procs (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/moris/spack-build-uuhmkzs/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Engine test location is /projects/NT_Morph/engine/spack-build-46acujb

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-46acujb
Test project /projects/NT_Morph/engine/spack-build-46acujb
    Start 1: PlatoTools_UnitTester
1/6 Test #1: PlatoTools_UnitTester ............   Passed    0.21 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/6 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.00 sec
    Start 3: Plato_Operations_UnitTester
3/6 Test #3: Plato_Operations_UnitTester ......   Passed    0.25 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/6 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/6 Test #5: PlatoMainUnitTester ..............   Passed   14.26 sec
    Start 6: PlatoXTK_UnitTester
6/6 Test #6: PlatoXTK_UnitTester ..............***Failed    0.23 sec

83% tests passed, 1 tests failed out of 6

Label Time Summary:
large    =  14.26 sec*proc (1 test)
small    =   1.47 sec*proc (4 tests)

Total Test time (real) =  15.98 sec

The following tests FAILED:
	  6 - PlatoXTK_UnitTester (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-46acujb/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/spack-build-c4v6ps4

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-c4v6ps4
Test project /projects/NT_Morph/morphormtests/spack-build-c4v6ps4
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.01 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    8.10 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................   Passed    8.14 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  142.66 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    4.95 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   38.72 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.86 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.55 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  114.97 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.09 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  274.14 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  126.32 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  126.38 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.58 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.82 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.82 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    0.55 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   33.74 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................***Failed  344.09 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  344.08 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    6.44 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   76.62 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    3.03 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    2.33 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    0.27 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    0.28 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    0.31 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    0.26 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    0.26 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.18 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    0.28 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    0.30 sec
      Start 33: runElementUnitTests
33/37 Test #33: runElementUnitTests ...................................   Passed    0.25 sec
      Start 34: runPlatoMathTypesUnitTests
34/37 Test #34: runPlatoMathTypesUnitTests ............................   Passed    0.18 sec
      Start 35: runTensorNormUnitTests
35/37 Test #35: runTensorNormUnitTests ................................   Passed    0.20 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/37 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.18 sec
      Start 37: BamG_UnitTester
37/37 Test #37: BamG_UnitTester .......................................   Passed    0.02 sec

73% tests passed, 10 tests failed out of 37

Label Time Summary:
large     = 667.77 sec*proc (3 tests)
medium    = 480.88 sec*proc (8 tests)
small     =  20.39 sec*proc (3 tests)

Total Test time (real) = 1726.99 sec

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
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-c4v6ps4/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building MORIS-Free Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk
 -   orm37n4  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  4kyoie5      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  t5v6552          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6nj4vzc              ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  242bn3l          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  szcrfob      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  4wlrppa          ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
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
[+]  dwdkcn5              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uvnxn77              ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   hfzjawb      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   glqwfvq          ^openmpi@5.0.1%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none patches=0a26bba schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  qk72fbv              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  p23xl2e              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  exgtncp              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lxolto5              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  lameyqy              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  3ohfq2k              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  45l4zfm                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gubc4mc                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6sz6bom                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lfdt7jt              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   7f3mgvb              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hkea6f4      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
[+]  oddkmbz          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  3zrmi5h          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   5fahmrj          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   74r777h              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   6oaswuy              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ae4yi2c              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   ryubehu              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  7ba3vnv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  o5mghew                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  4s5q6d7                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2gxud2z              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   wst3yyt              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jdsuxxw              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   rvklu5y      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  d4omlek          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  roxxqqk          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlxovpz              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vzznhqp          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  sd7xy3o          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  7gvjliq              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  wx4ttil              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  kc7cgpy                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  byt2gzn              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  gp3nywh              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  wkksdi7                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  whhrskn                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  t6hbzfs              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-lameyqy36zcysqsf27ilkn4sc2f4ejab
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-d4omlekj2sewavtyy2jvbxqikmpxybjp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [17/72]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cc/cc4b893acf645c9d4b698e9a0f08ca8846aa5d6c68275c14c3e7949c24109454.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 15.92s.  Install: 57.10s.  Post-install: 2.63s.  Total: 1m 15.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-2gxud2z3q6fxsjzbmar5ut6fc6r34k55
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-lxolto5zakx6kcnhglsdl57l6owr5mow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-zlxovpzdcmfkq4lxxurmje2k2qdv2rot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-dwdkcn5nop6cikpkspuwg4idlekwfjms
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-exgtncp3nifs4k3fuu24a3djhtkos47p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-roxxqqkk2rownsyfphkk2r34jgltemfm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-lfdt7jtuvuha5sijidbppoisv7diidc7
==> Installing pmix-5.0.1-7f3mgvbafexlfsmenoubaajyqae6mb4j [53/72]
==> No binary for pmix-5.0.1-7f3mgvbafexlfsmenoubaajyqae6mb4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-7f3mgvbafexlfsmenoubaajyqae6mb4j
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 37.90s.  Build: 1m 5.27s.  Install: 6.60s.  Post-install: 0.12s.  Total: 1m 51.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-7f3mgvbafexlfsmenoubaajyqae6mb4j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-4wlrppauo2ogodmasyrohiskzigmb5r5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-45l4zfmjqkid4u6kfilkirdpqduposoq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-szcrfobffqs65b6bobnbs3jhb3ktna5m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-sd7xy3or7wpgtog4vzzymelc7sbx6jec
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-3ohfq2koell2cyvuxlsubjixo5muhedi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-vzznhqp52lmeussojmo66kmeofyhev5s
==> Installing openmpi-5.0.1-glqwfvqn54p4vugyqhvzxnudlntoqxz6 [62/72]
==> No binary for openmpi-5.0.1-glqwfvqn54p4vugyqhvzxnudlntoqxz6 found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.1.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openmpi/accelerator-build-components-as-dso-s-by-default.patch
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.1-glqwfvqn54p4vugyqhvzxnudlntoqxz6
  Stage: 5.63s.  Autoreconf: 1m 30.15s.  Configure: 2m 27.60s.  Build: 2m 23.29s.  Install: 26.15s.  Post-install: 0.49s.  Total: 6m 53.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.1-glqwfvqn54p4vugyqhvzxnudlntoqxz6
==> Installing parallel-netcdf-1.12.3-wst3yytqd7n2tliikjexu3zz65t36m65 [63/72]
==> No binary for parallel-netcdf-1.12.3-wst3yytqd7n2tliikjexu3zz65t36m65 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-wst3yytqd7n2tliikjexu3zz65t36m65
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 30.93s.  Build: 34.82s.  Install: 1.59s.  Post-install: 0.08s.  Total: 1m 7.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-wst3yytqd7n2tliikjexu3zz65t36m65
==> Installing parmetis-4.0.3-jdsuxxwskitgsre3n7bjdlxwomzqxrkr [64/72]
==> No binary for parmetis-4.0.3-jdsuxxwskitgsre3n7bjdlxwomzqxrkr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-jdsuxxwskitgsre3n7bjdlxwomzqxrkr
  Stage: 0.10s.  Cmake: 0.87s.  Build: 1.56s.  Install: 0.17s.  Post-install: 0.06s.  Total: 2.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jdsuxxwskitgsre3n7bjdlxwomzqxrkr
==> Installing hdf5-1.12.2-hfzjawbiwkn7s4hnsgngm5zcfr2ikube [65/72]
==> No binary for hdf5-1.12.2-hfzjawbiwkn7s4hnsgngm5zcfr2ikube found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-hfzjawbiwkn7s4hnsgngm5zcfr2ikube
  Stage: 0.27s.  Cmake: 29.09s.  Build: 21.81s.  Install: 0.71s.  Post-install: 0.18s.  Total: 52.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-hfzjawbiwkn7s4hnsgngm5zcfr2ikube
==> Installing cgns-4.4.0-74r777hemerjzrniyovt67qipsiw3muk [66/72]
==> No binary for cgns-4.4.0-74r777hemerjzrniyovt67qipsiw3muk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-74r777hemerjzrniyovt67qipsiw3muk
  Stage: 0.06s.  Cmake: 2.55s.  Build: 26.52s.  Install: 0.31s.  Post-install: 0.06s.  Total: 29.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-74r777hemerjzrniyovt67qipsiw3muk
==> Installing netcdf-c-4.9.2-ryubehutkl75xju7766mquqlezg4otg7 [67/72]
==> No binary for netcdf-c-4.9.2-ryubehutkl75xju7766mquqlezg4otg7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-ryubehutkl75xju7766mquqlezg4otg7
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 29.01s.  Build: 15.19s.  Install: 2.03s.  Post-install: 0.07s.  Total: 46.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ryubehutkl75xju7766mquqlezg4otg7
==> Installing matio-1.5.17-6oaswuyasmrm4k6to6q4y3osh7iiz3hz [68/72]
==> No binary for matio-1.5.17-6oaswuyasmrm4k6to6q4y3osh7iiz3hz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-6oaswuyasmrm4k6to6q4y3osh7iiz3hz
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 9.82s.  Build: 15.57s.  Install: 0.37s.  Post-install: 0.06s.  Total: 26.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-6oaswuyasmrm4k6to6q4y3osh7iiz3hz
==> Installing trilinos-15.0.0-5fahmrjwgxzokg5jelkpl5pwom2daro5 [69/72]
==> No binary for trilinos-15.0.0-5fahmrjwgxzokg5jelkpl5pwom2daro5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-5fahmrjwgxzokg5jelkpl5pwom2daro5
  Stage: 2.94s.  Cmake: 18.11s.  Build: 11m 3.97s.  Install: 3.60s.  Post-install: 1.37s.  Total: 11m 30.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5fahmrjwgxzokg5jelkpl5pwom2daro5
==> Installing platoengine-develop-rvklu5ybu4emsb7qgxfzean7uzsydvvp [70/72]
==> No binary for platoengine-develop-rvklu5ybu4emsb7qgxfzean7uzsydvvp found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-rvklu5ybu4emsb7qgxfzean7uzsydvvp
  Stage: 0.00s.  Cmake: 5.22s.  Build: 1m 43.64s.  Install: 0.61s.  Post-install: 0.24s.  Total: 1m 49.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-rvklu5ybu4emsb7qgxfzean7uzsydvvp
==> Installing platoanalyze-develop-hkea6f4k4cpilmtjcfagqi5bxosr52s4 [71/72]
==> No binary for platoanalyze-develop-hkea6f4k4cpilmtjcfagqi5bxosr52s4 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-hkea6f4k4cpilmtjcfagqi5bxosr52s4
  Stage: 0.00s.  Cmake: 3.27s.  Build: 7m 15.70s.  Install: 0.84s.  Post-install: 0.26s.  Total: 7m 20.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-hkea6f4k4cpilmtjcfagqi5bxosr52s4
==> Installing morphormtests-main-orm37n4cvbvl32hfgwes476mwzrp7xp5 [72/72]
==> No binary for morphormtests-main-orm37n4cvbvl32hfgwes476mwzrp7xp5 found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-orm37n4cvbvl32hfgwes476mwzrp7xp5
  Stage: 0.00s.  Cmake: 2.61s.  Build: 2m 22.80s.  Install: 0.31s.  Post-install: 0.10s.  Total: 2m 26.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-orm37n4cvbvl32hfgwes476mwzrp7xp5
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-rvklu5y

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-rvklu5y
Test project /projects/NT_Morph/engine/spack-build-rvklu5y
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.87 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.11 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.02 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.02 sec*proc (1 test)
small    =   1.07 sec*proc (4 tests)

Total Test time (real) =  15.10 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-orm37n4

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-orm37n4
Test project /projects/NT_Morph/morphormtests/spack-build-orm37n4
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.01 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    7.96 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................   Passed    8.04 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  142.57 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    4.84 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   38.93 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.79 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.49 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  114.90 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.00 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  275.55 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  128.12 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  128.25 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    0.64 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    0.92 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    0.89 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    0.37 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   33.84 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................***Failed  348.25 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  347.93 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    6.35 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   77.31 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    0.80 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    0.27 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    0.22 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    0.24 sec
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

73% tests passed, 10 tests failed out of 37

Label Time Summary:
large     = 672.97 sec*proc (3 tests)
medium    = 483.02 sec*proc (8 tests)
small     =  20.13 sec*proc (3 tests)

Total Test time (real) = 1732.38 sec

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
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-orm37n4/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   o4ldeld  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
[+]  szcrfob      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  4wlrppa          ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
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
[+]  dwdkcn5              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   dhs2b37      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7ah3fep          ^openmpi@5.0.1%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none patches=0a26bba schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  qk72fbv              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  p23xl2e              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mr274it              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lxolto5              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  lameyqy              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  3ohfq2k              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  45l4zfm                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gubc4mc                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6sz6bom                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lfdt7jt              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   fcivbrv              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   exzbwzr      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   hv5vv53          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  oddkmbz          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  3zrmi5h          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   dpyac6p          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   fvd6www              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   znxe44e              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   zrzmyay              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ae4yi2c              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   lmm2rqg              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  7ba3vnv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  o5mghew                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  4s5q6d7                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2gxud2z              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   vbgzh7f              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cxxtbig              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   gcvxcr3      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  d4omlek          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  roxxqqk          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlxovpz              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vzznhqp          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  sd7xy3o          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  7gvjliq              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  wx4ttil              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  kc7cgpy                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  byt2gzn              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  gp3nywh              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  wkksdi7                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  whhrskn                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  t6hbzfs              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-2gxud2z3q6fxsjzbmar5ut6fc6r34k55
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-lameyqy36zcysqsf27ilkn4sc2f4ejab
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-uvnxn773denttbvuohythzwve2utijqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-o5mghewbjmsia7crktq2mm3zipld633u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-d4omlekj2sewavtyy2jvbxqikmpxybjp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-242bn3lzxqwiczxh46obdc3zpnc4hdk4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-oddkmbzce75ageah3okl6mknto73jkot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-3zrmi5hkr36h4zmqho3y2fsigd4bfuvd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-7npwavwgudb6txomutrboexpnjcq7rlf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-4s5q6d77o3f23knfjgyufqha5cjzavi4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-ae4yi2c5f3rb5hsnnim4rghsesjhhytj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-qpvwsqw7sij4qms2dynspel4sxnglmyc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-6nj4vzczmwc2oll7ttxtqfk63wd25aef
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-c5xhln46ly3mc7hsj6a6ynmir5ptv5y7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3zjioyyo4qarjhhuyftcxzttarwtjipc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-6sz6bomx7q3b75lem3f7tbbp6gwbsdkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-pritnaeqdbjqm6dl5jvdskf46zesat37
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-7ba3vnvhteau4bj7ak7xief7tluxk4yk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-zlxovpzdcmfkq4lxxurmje2k2qdv2rot
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.4.0-t5v6552p6sdjetfqdpvuijpgmajyzbc4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-spjyjm4fs54i5iqq56vzvonxqqrfet2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-smhnojcjf3dlpu4y3djo2gzzcajs4sok
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-dwdkcn5nop6cikpkspuwg4idlekwfjms
==> Installing cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4 [47/75]
==> No binary for cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4
  Stage: 1m 2.86s.  Install: 1m 51.46s.  Post-install: 7.55s.  Total: 3m 1.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-56vmsaswlnb4ksk5cfjivvfsp6mjcdz4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-roxxqqkk2rownsyfphkk2r34jgltemfm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-lxolto5zakx6kcnhglsdl57l6owr5mow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-4kyoie5o2nsb3gswiu3qch2px3ze4fba
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-2v6x3snlkxynyppsx7qrsvg6psqp6sxj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-lfdt7jtuvuha5sijidbppoisv7diidc7
==> Installing kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy [53/75]
==> No binary for kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy
  Stage: 0.65s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-znxe44er26fb3un5xgli6v4bb2ene5zy
==> Installing hwloc-2.9.1-mr274itdu4veclagg5rpvy7y2dk5cafp [54/75]
==> No binary for hwloc-2.9.1-mr274itdu4veclagg5rpvy7y2dk5cafp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-mr274itdu4veclagg5rpvy7y2dk5cafp
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 37.71s.  Build: 6.27s.  Install: 1.45s.  Post-install: 0.18s.  Total: 45.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mr274itdu4veclagg5rpvy7y2dk5cafp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-4wlrppauo2ogodmasyrohiskzigmb5r5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-qk72fbvzbivpcbuwkyzzy5ew5sg3r5kz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-45l4zfmjqkid4u6kfilkirdpqduposoq
==> Installing pmix-5.0.1-fcivbrvhs5g7gn3j4bqibrhxujwgjov6 [58/75]
==> No binary for pmix-5.0.1-fcivbrvhs5g7gn3j4bqibrhxujwgjov6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-fcivbrvhs5g7gn3j4bqibrhxujwgjov6
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 38.25s.  Build: 1m 5.53s.  Install: 6.56s.  Post-install: 0.12s.  Total: 1m 51.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-fcivbrvhs5g7gn3j4bqibrhxujwgjov6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-szcrfobffqs65b6bobnbs3jhb3ktna5m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-sd7xy3or7wpgtog4vzzymelc7sbx6jec
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-p23xl2essxnc7pg7wostrgurcojhtjne
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-3ohfq2koell2cyvuxlsubjixo5muhedi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-vzznhqp52lmeussojmo66kmeofyhev5s
==> Installing openmpi-5.0.1-7ah3fepq2vigmm2p5kl3id3rsx6o4hfp [64/75]
==> No binary for openmpi-5.0.1-7ah3fepq2vigmm2p5kl3id3rsx6o4hfp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e3/e357043e65fd1b956a47d0dae6156a90cf0e378df759364936c1781f1a25ef80.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openmpi/accelerator-build-components-as-dso-s-by-default.patch
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.1-7ah3fepq2vigmm2p5kl3id3rsx6o4hfp
  Stage: 4.12s.  Autoreconf: 1m 28.86s.  Configure: 2m 28.87s.  Build: 2m 23.55s.  Install: 25.94s.  Post-install: 0.49s.  Total: 6m 52.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.1-7ah3fepq2vigmm2p5kl3id3rsx6o4hfp
==> Installing parmetis-4.0.3-cxxtbigv7t2rynardbtiilbifxeowy7g [65/75]
==> No binary for parmetis-4.0.3-cxxtbigv7t2rynardbtiilbifxeowy7g found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-cxxtbigv7t2rynardbtiilbifxeowy7g
  Stage: 0.13s.  Cmake: 0.85s.  Build: 1.65s.  Install: 0.15s.  Post-install: 0.06s.  Total: 2.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cxxtbigv7t2rynardbtiilbifxeowy7g
==> Installing hdf5-1.12.2-dhs2b37ffoo3rd4oqblvyydcye722dzy [66/75]
==> No binary for hdf5-1.12.2-dhs2b37ffoo3rd4oqblvyydcye722dzy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-dhs2b37ffoo3rd4oqblvyydcye722dzy
  Stage: 0.30s.  Cmake: 29.02s.  Build: 21.99s.  Install: 0.72s.  Post-install: 0.19s.  Total: 52.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-dhs2b37ffoo3rd4oqblvyydcye722dzy
==> Installing amgx-2.3.0-hv5vv53ocwf432anyytiauufeilr6z6p [67/75]
==> No binary for amgx-2.3.0-hv5vv53ocwf432anyytiauufeilr6z6p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-hv5vv53ocwf432anyytiauufeilr6z6p
  Stage: 0.66s.  Cmake: 4.69s.  Build: 3m 32.56s.  Install: 1.37s.  Post-install: 0.69s.  Total: 3m 40.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-hv5vv53ocwf432anyytiauufeilr6z6p
==> Installing parallel-netcdf-1.12.3-vbgzh7f5gtlm23xkksrjrwulc4vyctk4 [68/75]
==> No binary for parallel-netcdf-1.12.3-vbgzh7f5gtlm23xkksrjrwulc4vyctk4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-vbgzh7f5gtlm23xkksrjrwulc4vyctk4
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 31.16s.  Build: 35.10s.  Install: 1.60s.  Post-install: 0.08s.  Total: 1m 8.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-vbgzh7f5gtlm23xkksrjrwulc4vyctk4
==> Installing cgns-4.4.0-fvd6wwwj2pt527fw5blhvw3e5tfaoi7y [69/75]
==> No binary for cgns-4.4.0-fvd6wwwj2pt527fw5blhvw3e5tfaoi7y found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-fvd6wwwj2pt527fw5blhvw3e5tfaoi7y
  Stage: 0.07s.  Cmake: 2.54s.  Build: 26.60s.  Install: 0.31s.  Post-install: 0.06s.  Total: 29.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-fvd6wwwj2pt527fw5blhvw3e5tfaoi7y
==> Installing matio-1.5.17-zrzmyayn4qo3iyltczyfufp3tt7rq4lc [70/75]
==> No binary for matio-1.5.17-zrzmyayn4qo3iyltczyfufp3tt7rq4lc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-zrzmyayn4qo3iyltczyfufp3tt7rq4lc
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 9.89s.  Build: 15.51s.  Install: 0.35s.  Post-install: 0.07s.  Total: 26.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-zrzmyayn4qo3iyltczyfufp3tt7rq4lc
==> Installing netcdf-c-4.9.2-lmm2rqgwuhjs2shybcpkg5x3u3bv44so [71/75]
==> No binary for netcdf-c-4.9.2-lmm2rqgwuhjs2shybcpkg5x3u3bv44so found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-lmm2rqgwuhjs2shybcpkg5x3u3bv44so
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 30.00s.  Build: 15.32s.  Install: 2.03s.  Post-install: 0.07s.  Total: 47.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lmm2rqgwuhjs2shybcpkg5x3u3bv44so
==> Installing trilinos-15.0.0-dpyac6p6kqhuhfi44vqmoha4ga322yr6 [72/75]
==> No binary for trilinos-15.0.0-dpyac6p6kqhuhfi44vqmoha4ga322yr6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-dpyac6p6kqhuhfi44vqmoha4ga322yr6
  Stage: 2.84s.  Cmake: 43.92s.  Build: 29m 56.29s.  Install: 4.54s.  Post-install: 1.69s.  Total: 30m 50.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpyac6p6kqhuhfi44vqmoha4ga322yr6
==> Installing platoengine-develop-gcvxcr32vssg6epq2hwhpndwquenfzsw [73/75]
==> No binary for platoengine-develop-gcvxcr32vssg6epq2hwhpndwquenfzsw found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-gcvxcr32vssg6epq2hwhpndwquenfzsw
  Stage: 0.00s.  Cmake: 11.98s.  Build: 3m 36.01s.  Install: 0.75s.  Post-install: 0.32s.  Total: 3m 49.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-gcvxcr32vssg6epq2hwhpndwquenfzsw
==> Installing platoanalyze-develop-exzbwzrj7cdbljz6jn54nw6r5lyghtya [74/75]
==> No binary for platoanalyze-develop-exzbwzrj7cdbljz6jn54nw6r5lyghtya found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-exzbwzrj7cdbljz6jn54nw6r5lyghtya
  Stage: 0.00s.  Cmake: 3.77s.  Build: 19m 48.41s.  Install: 1.30s.  Post-install: 0.72s.  Total: 19m 54.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-exzbwzrj7cdbljz6jn54nw6r5lyghtya
==> Installing morphormtests-main-o4ldeld45oq5mvezmxwmofdfnvfzox7j [75/75]
==> No binary for morphormtests-main-o4ldeld45oq5mvezmxwmofdfnvfzox7j found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-o4ldeld45oq5mvezmxwmofdfnvfzox7j
  Stage: 0.00s.  Cmake: 10.60s.  Build: 5m 24.98s.  Install: 0.33s.  Post-install: 0.15s.  Total: 5m 36.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-o4ldeld45oq5mvezmxwmofdfnvfzox7j
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-gcvxcr3

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-gcvxcr3
Test project /projects/NT_Morph/engine/spack-build-gcvxcr3
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.20 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.22 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.29 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.03 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   21.41 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  21.41 sec*proc (1 test)
small    =   1.74 sec*proc (4 tests)

Total Test time (real) =  23.16 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-o4ldeld

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-o4ldeld
Test project /projects/NT_Morph/morphormtests/spack-build-o4ldeld
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.01 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    4.99 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................***Failed    1.54 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  100.48 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    7.14 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   33.93 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.01 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   31.63 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed   58.46 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.11 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  813.33 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   73.33 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   73.22 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.96 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    2.89 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    2.76 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    1.68 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   63.65 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................***Failed  166.30 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  166.10 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    7.20 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   41.95 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    1.97 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    1.27 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    1.91 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    1.18 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    1.23 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    1.14 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    1.14 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.25 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    1.17 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    1.19 sec
      Start 33: runElementUnitTests
33/37 Test #33: runElementUnitTests ...................................   Passed    1.16 sec
      Start 34: runPlatoMathTypesUnitTests
34/37 Test #34: runPlatoMathTypesUnitTests ............................   Passed    0.24 sec
      Start 35: runTensorNormUnitTests
35/37 Test #35: runTensorNormUnitTests ................................   Passed    0.26 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/37 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.26 sec
      Start 37: BamG_UnitTester
37/37 Test #37: BamG_UnitTester .......................................   Passed    0.02 sec

70% tests passed, 11 tests failed out of 37

Label Time Summary:
large     = 1011.06 sec*proc (3 tests)
medium    = 302.65 sec*proc (8 tests)
small     =  21.32 sec*proc (3 tests)

Total Test time (real) = 1681.10 sec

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
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-o4ldeld/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
