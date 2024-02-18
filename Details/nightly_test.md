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
Building MORIS-Free Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk
 -   vucowk3  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   6p4fia5      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   bnssj4v          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wiauzon              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   yk3mfwa      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   nqaymso          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e3xadzz              ^expat@2.6.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   latxjyf              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qvi65x                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   i5j7kz4                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jnnjptd                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   gbw7ves                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
 -   2qmgsby              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   idhpwvz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   45uyut3      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   qbaru23          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   s77qkqp              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ecvfgbx              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   a6mx4ru              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mpojqpk              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   e44sgfz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   ewt7db3              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   djyebec                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kh22zv7                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   i7dskm7              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   b4wc6kh              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7yw3wcf      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   vunnivo          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   ckoddwo          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7n5snbz          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   llqx4mb              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   gmo66lb              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jwhj3zn              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   74duwvf              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   v6gy45n                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   io4jnmw                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   teecnnv                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   pjvjobi              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   lq6zdfe              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2ptkn32              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   bxubpt6      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   smaklop          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   6nd5o2c          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   azp2lex              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nphk5cs          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   atxcld5          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   oi3kz43              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3ln423a              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   cfjcby4                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3cjvwwg              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cs2x7ph              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   cp5ucwm                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   rc4c2e2                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   nhmhrbv              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th [1/85]
==> No binary for gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.08s.  Total: 0.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [2/85]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.70s.  Install: 17.83s.  Post-install: 0.05s.  Total: 18.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [3/85]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 26.68s.  Install: 56.07s.  Post-install: 2.62s.  Total: 1m 25.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [4/85]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.55s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [5/85]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.94s.  Configure: 8.18s.  Build: 6.73s.  Install: 0.17s.  Post-install: 0.08s.  Total: 16.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [6/85]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 5.00s.  Build: 1.29s.  Install: 0.43s.  Post-install: 0.06s.  Total: 7.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [7/85]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 7.57s.  Build: 0.86s.  Install: 0.22s.  Post-install: 0.05s.  Total: 9.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [8/85]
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
  Stage: 1.63s.  Autoreconf: 0.00s.  Configure: 22.48s.  Build: 5.64s.  Install: 0.86s.  Post-install: 0.06s.  Total: 30.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [9/85]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 6.71s.  Build: 0.77s.  Install: 0.34s.  Post-install: 0.05s.  Total: 8.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [10/85]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.06s.  Total: 2.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n [11/85]
==> No binary for xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
  Stage: 9.08s.  Autoreconf: 0.00s.  Configure: 13.78s.  Build: 3.66s.  Install: 2.59s.  Post-install: 0.09s.  Total: 29.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [12/85]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.56s.  Edit: 0.70s.  Build: 0.52s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [13/85]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 21.96s.  Build: 7.87s.  Install: 1.31s.  Post-install: 0.09s.  Total: 31.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [14/85]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.64s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.32s.  Post-install: 0.05s.  Total: 14.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [15/85]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 6.95s.  Build: 12.80s.  Install: 0.98s.  Post-install: 0.08s.  Total: 21.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [16/85]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.36s.  Edit: 0.00s.  Build: 1.39s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [17/85]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 1m 0.44s.  Build: 3.37s.  Install: 1.69s.  Post-install: 0.07s.  Total: 1m 6.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [18/85]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.44s.  Autoreconf: 0.00s.  Configure: 9.16s.  Build: 1.27s.  Install: 0.48s.  Post-install: 0.05s.  Total: 12.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
==> Installing zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 [19/85]
==> No binary for zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
  Stage: 1.87s.  Autoreconf: 0.00s.  Configure: 4.80s.  Build: 0.99s.  Install: 0.13s.  Post-install: 0.05s.  Total: 7.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
==> Installing nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz [20/85]
==> No binary for nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 15.62s.  Build: 3.03s.  Install: 0.57s.  Post-install: 0.05s.  Total: 20.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [21/85]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 27.75s.  Build: 0.91s.  Install: 0.68s.  Post-install: 0.07s.  Total: 30.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
==> Installing ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz [22/85]
==> No binary for ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 39.40s.  Build: 14.41s.  Install: 6.78s.  Post-install: 0.51s.  Total: 1m 1.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
==> Installing libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o [23/85]
==> No binary for libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 10.26s.  Build: 1.32s.  Install: 0.51s.  Post-install: 0.09s.  Total: 12.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
==> Installing diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j [24/85]
==> No binary for diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 40.65s.  Build: 1.73s.  Install: 0.95s.  Post-install: 0.07s.  Total: 44.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
==> Installing pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn [25/85]
==> No binary for pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
  Stage: 1.58s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.06s.  Total: 2.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
==> Installing libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b [26/85]
==> No binary for libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-i5j7kz4hqyatsv77yaklfjt2egcckb3b/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b
  Stage: 1.82s.  Autoreconf: 0.00s.  Configure: 9.20s.  Build: 5.19s.  Install: 0.55s.  Post-install: 0.08s.  Total: 16.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b
==> Installing swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh [27/85]
==> No binary for swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
  Stage: 0.95s.  Autoreconf: 0.00s.  Configure: 12.99s.  Build: 4.54s.  Install: 7.72s.  Post-install: 0.17s.  Total: 26.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
==> Installing readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb [28/85]
==> No binary for readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
  Stage: 0.99s.  Autoreconf: 0.00s.  Configure: 9.84s.  Build: 1.17s.  Install: 0.19s.  Post-install: 0.06s.  Total: 12.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
==> Installing libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp [29/85]
==> No binary for libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 10.84s.  Build: 2.01s.  Install: 0.36s.  Post-install: 0.05s.  Total: 13.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
==> Installing expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3 [30/85]
==> No binary for expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3 found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_0/expat-2.6.0.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
  Stage: 1.67s.  Autoreconf: 0.00s.  Configure: 9.31s.  Build: 4.83s.  Install: 0.54s.  Post-install: 0.05s.  Total: 16.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
==> Installing m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd [31/85]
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
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 52.27s.  Build: 3.52s.  Install: 0.95s.  Post-install: 0.10s.  Total: 57.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
==> Installing bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw [32/85]
==> No binary for bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
  Stage: 0.44s.  Install: 1.92s.  Post-install: 0.10s.  Total: 2.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
==> Installing gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx [33/85]
==> No binary for gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 8.56s.  Build: 2.23s.  Install: 1.07s.  Post-install: 0.11s.  Total: 12.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7 [34/85]
==> No binary for sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 6.50s.  Build: 1m 0.14s.  Install: 0.35s.  Post-install: 0.12s.  Total: 1m 7.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
==> Installing libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku [35/85]
==> No binary for libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 11.95s.  Build: 1.58s.  Install: 0.84s.  Post-install: 0.11s.  Total: 15.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
==> Installing tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e [36/85]
==> No binary for tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e
  Stage: 0.74s.  Autoreconf: 0.00s.  Configure: 48.64s.  Build: 3.76s.  Install: 0.88s.  Post-install: 0.12s.  Total: 54.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e
==> Installing perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a [37/85]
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
  Stage: 1.89s.  Configure: 1m 13.71s.  Build: 25.25s.  Install: 15.37s.  Post-install: 0.52s.  Total: 1m 56.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a
==> Installing libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p [38/85]
==> No binary for libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 8.13s.  Build: 1.25s.  Install: 0.36s.  Post-install: 0.05s.  Total: 10.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
==> Installing gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw [39/85]
==> No binary for gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw found: installing from source
==> Warning: The contents of /tmp/hansen/spack-stage/spack-stage-gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw/gettext-0.22.4.tar.xz look like HTML.  Either the URL you are trying to use does not exist or you have an internet gateway issue.  You can remove the bad archive using 'spack clean <package>', then try again using the correct URL.
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> Error: ChecksumError: sha256 checksum failed for /tmp/hansen/spack-stage/spack-stage-gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw/gettext-0.22.4.tar.xz
    Expected 29217f1816ee2e777fa9a01f9956a14139c0c23cc1b20368f06b2888e8a34116 but got e537b685f026b1432f6ea4cce2e97ab59eed906c1a8fe0a246fb90c690ebca98. File size = 5281 bytes. Contents = b'\x1f\x8b\x08\x00\x00\x00\x00\x00\x04\x03\xed\\is\xdb\xb6...\xb6\x13\x06\xaa\x8c\xe9\xfc\xff\xbf%\xc9k\xe4Y\x00\x00'
==> Warning: Skipping build of python-3.11.7-nqaymsohd6i5kvzrormyruamcdehmxyq since gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw failed
==> Warning: Skipping build of py-flit-core-3.9.0-rc4c2e2zo5rjgzj4ko3rk3we33rfhmu2 since python-3.11.7-nqaymsohd6i5kvzrormyruamcdehmxyq failed
==> Warning: Skipping build of py-packaging-23.1-cp5ucwmzaoweccvbfqfinu3dmt7gsvhq since py-flit-core-3.9.0-rc4c2e2zo5rjgzj4ko3rk3we33rfhmu2 failed
==> Warning: Skipping build of py-pyproject-metadata-0.7.1-cs2x7phgwftp4f3ausammzlkda4dqhey since py-packaging-23.1-cp5ucwmzaoweccvbfqfinu3dmt7gsvhq failed
==> Warning: Skipping build of py-numpy-1.26.3-atxcld5tzykkvtfiowipywlwtvejougp since py-pyproject-metadata-0.7.1-cs2x7phgwftp4f3ausammzlkda4dqhey failed
==> Warning: Skipping build of nlopt-2.7.1-nphk5csqkph2cz73iojgbvhebws6kalq since py-numpy-1.26.3-atxcld5tzykkvtfiowipywlwtvejougp failed
==> Warning: Skipping build of platoengine-develop-bxubpt6z3heogrlq4dr5dfg47jvkjcab since nlopt-2.7.1-nphk5csqkph2cz73iojgbvhebws6kalq failed
==> Warning: Skipping build of platoanalyze-develop-7yw3wcf5ywvjdsct6u5en3wt75e7qmgl since platoengine-develop-bxubpt6z3heogrlq4dr5dfg47jvkjcab failed
==> Warning: Skipping build of morphormtests-main-vucowk3gzutijryex5kbdq2ws7pzipd4 since platoanalyze-develop-7yw3wcf5ywvjdsct6u5en3wt75e7qmgl failed
==> Warning: Skipping build of py-pip-23.1.2-3cjvwwgqgn36uztqir2fb3vfsebggxfh since python-3.11.7-nqaymsohd6i5kvzrormyruamcdehmxyq failed
==> Warning: Skipping build of py-setuptools-68.0.0-cfjcby46luenrkv22i4ijwlikm4fguua since py-pip-23.1.2-3cjvwwgqgn36uztqir2fb3vfsebggxfh failed
==> Warning: Skipping build of py-cython-3.0.8-3ln423atju6gwvowp2uszhmllhda3az6 since py-setuptools-68.0.0-cfjcby46luenrkv22i4ijwlikm4fguua failed
==> Warning: Skipping build of py-wheel-0.41.2-nhmhrbvz5e653vlag5cja2ybthjgxdfh since py-pip-23.1.2-3cjvwwgqgn36uztqir2fb3vfsebggxfh failed
==> Warning: Skipping build of esp-121Lin-yk3mfwaeapozed5bgzmm7bprx57sbqn6 since python-3.11.7-nqaymsohd6i5kvzrormyruamcdehmxyq failed
==> Warning: Skipping build of ninja-1.11.1-oi3kz433ykjhdkyjgtmcblmmylclhc56 since python-3.11.7-nqaymsohd6i5kvzrormyruamcdehmxyq failed
==> Warning: Skipping build of bison-3.8.2-kh22zv7rxpjpm24g634cbp6yhttv77k4 since gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw failed
==> Warning: Skipping build of krb5-1.20.1-djyebecb3275fpyie262j7ztqprdtn4o since bison-3.8.2-kh22zv7rxpjpm24g634cbp6yhttv77k4 failed
==> Warning: Skipping build of openssh-9.5p1-ewt7db3y3odsn2yfq4c5thyd3wmev2pp since krb5-1.20.1-djyebecb3275fpyie262j7ztqprdtn4o failed
==> Warning: Skipping build of openmpi-5.0.2-qbaru236y4t64cwas7w2nwanvu7aj2in since openssh-9.5p1-ewt7db3y3odsn2yfq4c5thyd3wmev2pp failed
==> Warning: Skipping build of parmetis-4.0.3-2ptkn32g2klu23rnb5p6xecrm2t4qgee since openmpi-5.0.2-qbaru236y4t64cwas7w2nwanvu7aj2in failed
==> Warning: Skipping build of trilinos-15.0.0-7n5snbzhudx56dn75jsat4fsow2nebs3 since parmetis-4.0.3-2ptkn32g2klu23rnb5p6xecrm2t4qgee failed
==> Warning: Skipping build of cgns-4.4.0-llqx4mb6fb4bgquxy62lzvmclbonuexc since openmpi-5.0.2-qbaru236y4t64cwas7w2nwanvu7aj2in failed
==> Warning: Skipping build of parallel-netcdf-1.12.3-lq6zdfekdoa2xr3keot2zzrzrw5p5pep since openmpi-5.0.2-qbaru236y4t64cwas7w2nwanvu7aj2in failed
==> Warning: Skipping build of netcdf-c-4.9.2-74duwvf4sa44of3c4bbv2k5bjz2ksunu since parallel-netcdf-1.12.3-lq6zdfekdoa2xr3keot2zzrzrw5p5pep failed
==> Warning: Skipping build of hdf5-1.12.2-45uyut3u5p3f23ogiqthikvzsodzifkv since openmpi-5.0.2-qbaru236y4t64cwas7w2nwanvu7aj2in failed
==> Warning: Skipping build of matio-1.5.17-gmo66lbycrwisrneybnwpqoj4y6ptbtr since hdf5-1.12.2-45uyut3u5p3f23ogiqthikvzsodzifkv failed
==> Installing autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo [40/85]
==> No binary for autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
  Stage: 2.03s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.28s.  Install: 0.22s.  Post-install: 0.07s.  Total: 4.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
==> Installing openssl-3.2.1-wiauzondxkhqgtt522bewzxgeurbgk6u [41/85]
==> No binary for openssl-3.2.1-wiauzondxkhqgtt522bewzxgeurbgk6u found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-wiauzondxkhqgtt522bewzxgeurbgk6u
  Stage: 2.29s.  Install: 34.26s.  Post-install: 0.14s.  Total: 36.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-wiauzondxkhqgtt522bewzxgeurbgk6u
==> Installing libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze [42/85]
==> No binary for libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 9.57s.  Build: 1.83s.  Install: 0.33s.  Post-install: 0.05s.  Total: 12.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
==> Installing openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq [43/85]
==> No binary for openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
  Stage: 4.45s.  Edit: 0.00s.  Build: 1m 18.43s.  Install: 2.87s.  Post-install: 0.09s.  Total: 1m 25.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
==> Installing hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz [44/85]
==> No binary for hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 23.35s.  Build: 6.09s.  Install: 1.43s.  Post-install: 0.14s.  Total: 31.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz
==> Installing automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6 [45/85]
==> No binary for automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 3.37s.  Build: 0.42s.  Install: 0.28s.  Post-install: 0.07s.  Total: 4.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6
==> Installing curl-8.6.0-bnssj4v3zxqv5a6ktd2ica7dq7slqbyi [46/85]
==> No binary for curl-8.6.0-bnssj4v3zxqv5a6ktd2ica7dq7slqbyi found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-bnssj4v3zxqv5a6ktd2ica7dq7slqbyi
  Stage: 2.11s.  Autoreconf: 0.00s.  Configure: 35.67s.  Build: 7.94s.  Install: 1.50s.  Post-install: 0.12s.  Total: 47.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-bnssj4v3zxqv5a6ktd2ica7dq7slqbyi
==> Installing libevent-2.1.12-mpojqpkrzx6mj4i7kz4vpxr2tjhmhmar [47/85]
==> No binary for libevent-2.1.12-mpojqpkrzx6mj4i7kz4vpxr2tjhmhmar found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-mpojqpkrzx6mj4i7kz4vpxr2tjhmhmar
  Stage: 0.55s.  Autoreconf: 4.74s.  Configure: 16.83s.  Build: 3.54s.  Install: 0.77s.  Post-install: 0.07s.  Total: 26.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-mpojqpkrzx6mj4i7kz4vpxr2tjhmhmar
==> Installing numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb [48/85]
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
  Stage: 0.34s.  Autoreconf: 4.26s.  Configure: 4.81s.  Build: 1.56s.  Install: 0.55s.  Post-install: 0.06s.  Total: 11.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
==> Installing cmake-3.27.9-6p4fia5gcb2kzwubdr5q2porb5fjncz3 [49/85]
==> No binary for cmake-3.27.9-6p4fia5gcb2kzwubdr5q2porb5fjncz3 found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-6p4fia5gcb2kzwubdr5q2porb5fjncz3
  Stage: 2.21s.  Bootstrap: 1m 13.03s.  Build: 1m 9.97s.  Install: 1.62s.  Post-install: 0.59s.  Total: 2m 27.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-6p4fia5gcb2kzwubdr5q2porb5fjncz3
==> Installing pmix-5.0.1-b4wc6khj7tj7kcxvnla2776kwx6feupk [50/85]
==> No binary for pmix-5.0.1-b4wc6khj7tj7kcxvnla2776kwx6feupk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-b4wc6khj7tj7kcxvnla2776kwx6feupk
  Stage: 1.12s.  Autoreconf: 0.00s.  Configure: 37.87s.  Build: 1m 5.52s.  Install: 6.64s.  Post-install: 0.13s.  Total: 1m 51.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-b4wc6khj7tj7kcxvnla2776kwx6feupk
==> Installing googletest-1.12.1-smakloptup2plmrvptlrhkzpslktemfp [51/85]
==> No binary for googletest-1.12.1-smakloptup2plmrvptlrhkzpslktemfp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-smakloptup2plmrvptlrhkzpslktemfp
  Stage: 0.58s.  Cmake: 1.37s.  Build: 8.75s.  Install: 0.17s.  Post-install: 0.06s.  Total: 11.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-smakloptup2plmrvptlrhkzpslktemfp
==> Installing snappy-1.1.10-io4jnmwgdaasjl7vhks5sni5pqtbzawf [52/85]
==> No binary for snappy-1.1.10-io4jnmwgdaasjl7vhks5sni5pqtbzawf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-io4jnmwgdaasjl7vhks5sni5pqtbzawf
  Stage: 0.28s.  Cmake: 3.91s.  Build: 1.18s.  Install: 0.09s.  Post-install: 0.05s.  Total: 5.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-io4jnmwgdaasjl7vhks5sni5pqtbzawf
==> Installing libaec-1.0.6-teecnnval7b23cttm74ycyjkiglv5kgd [53/85]
==> No binary for libaec-1.0.6-teecnnval7b23cttm74ycyjkiglv5kgd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-teecnnval7b23cttm74ycyjkiglv5kgd
  Stage: 0.60s.  Cmake: 0.81s.  Build: 0.87s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-teecnnval7b23cttm74ycyjkiglv5kgd
==> Installing metis-5.1.0-jwhj3znmdqfdoipsom35zv6hiimcnz5k [54/85]
==> No binary for metis-5.1.0-jwhj3znmdqfdoipsom35zv6hiimcnz5k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-jwhj3znmdqfdoipsom35zv6hiimcnz5k
  Stage: 0.71s.  Cmake: 1.08s.  Build: 1.56s.  Install: 0.18s.  Post-install: 0.06s.  Total: 3.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-jwhj3znmdqfdoipsom35zv6hiimcnz5k
==> Installing netlib-lapack-3.11.0-ckoddwonadaoyjhao2gouxtywfu7no3u [55/85]
==> No binary for netlib-lapack-3.11.0-ckoddwonadaoyjhao2gouxtywfu7no3u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-ckoddwonadaoyjhao2gouxtywfu7no3u
  Stage: 0.91s.  Cmake: 5.52s.  Build: 32.32s.  Install: 1.04s.  Post-install: 0.07s.  Total: 40.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-ckoddwonadaoyjhao2gouxtywfu7no3u
==> Installing arborx-v1.1-vunnivogrwz7zrc2ygnqpwytet3lcupc [56/85]
==> No binary for arborx-v1.1-vunnivogrwz7zrc2ygnqpwytet3lcupc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-vunnivogrwz7zrc2ygnqpwytet3lcupc
  Stage: 0.52s.  Cmake: 0.37s.  Build: 0.06s.  Install: 0.10s.  Post-install: 0.06s.  Total: 1.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-vunnivogrwz7zrc2ygnqpwytet3lcupc
==> Installing c-blosc-1.21.5-v6gy45nsc3wszrjqq2u6ujcj3vkojzyy [57/85]
==> No binary for c-blosc-1.21.5-v6gy45nsc3wszrjqq2u6ujcj3vkojzyy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-v6gy45nsc3wszrjqq2u6ujcj3vkojzyy
  Stage: 0.51s.  Cmake: 0.57s.  Build: 0.86s.  Install: 0.12s.  Post-install: 0.05s.  Total: 2.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-v6gy45nsc3wszrjqq2u6ujcj3vkojzyy
==> Installing Tpmumps-3.0.4-azp2lextct6ic3qlnps7jug57wik4z4o [58/85]
==> No binary for Tpmumps-3.0.4-azp2lextct6ic3qlnps7jug57wik4z4o found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-azp2lextct6ic3qlnps7jug57wik4z4o
  Stage: 1.15s.  Autoreconf: 0.74s.  Configure: 7.17s.  Build: 13.83s.  Install: 0.24s.  Post-install: 0.06s.  Total: 23.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-azp2lextct6ic3qlnps7jug57wik4z4o
==> Installing ipopt-3.14.5-6nd5o2czzsy2uxfx2kzkmeqmku3pkkxo [59/85]
==> No binary for ipopt-3.14.5-6nd5o2czzsy2uxfx2kzkmeqmku3pkkxo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-6nd5o2czzsy2uxfx2kzkmeqmku3pkkxo
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 14.16s.  Build: 1m 47.17s.  Install: 1.01s.  Post-install: 0.07s.  Total: 2m 3.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-6nd5o2czzsy2uxfx2kzkmeqmku3pkkxo
==> Error: morphormtests-main-vucowk3gzutijryex5kbdq2ws7pzipd4: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-bxubpt6

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-bxubpt6
Failed to change working directory to "/projects/NT_Morph/engine/spack-build-bxubpt6" : No such file or directory

Test location is /projects/NT_Morph/morphormtests/spack-build-vucowk3

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-vucowk3
Failed to change working directory to "/projects/NT_Morph/morphormtests/spack-build-vucowk3" : No such file or directory
cp: cannot stat '/projects/NT_Morph/engine/spack-build-bxubpt6/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/spack-build-vucowk3/Testing/Temporary/LastTest.log': No such file or directory
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   riwo76x  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  6p4fia5      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  bnssj4v          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wiauzon              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4gbya5a      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  i5j7kz4          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qvi65x              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   yk3mfwa      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   nqaymso          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e3xadzz              ^expat@2.6.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   latxjyf              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jnnjptd                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  gbw7ves                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  2qmgsby              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  idhpwvz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   asuvh4i      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   z4fycw2          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  s77qkqp              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ecvfgbx              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mfrfqfg              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mpojqpk              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  e44sgfz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   ewt7db3              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   djyebec                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kh22zv7                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  i7dskm7              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   tb7zvc4              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ehe7xuw      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   ka5hxuz          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vunnivo          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  ckoddwo          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   bdtp7ny          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   mgqta7d              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   l6jkgcy              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   e4mr5x3              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jwhj3zn              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   kzueaqv              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  v6gy45n                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  io4jnmw                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  teecnnv                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  pjvjobi              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   2cx7sos              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xxjxc5o              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   hukc7ze      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  smaklop          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  6nd5o2c          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  azp2lex              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nphk5cs          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   atxcld5          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   oi3kz43              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3ln423a              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   cfjcby4                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3cjvwwg              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cs2x7ph              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   cp5ucwm                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   rc4c2e2                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   nhmhrbv              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-jwhj3znmdqfdoipsom35zv6hiimcnz5k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2qmgsby46fzfknnrvxmeq23rh3lqstze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-pjvjobixeyrsymn4aufifyhx42nynpiq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-vunnivogrwz7zrc2ygnqpwytet3lcupc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-smakloptup2plmrvptlrhkzpslktemfp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-teecnnval7b23cttm74ycyjkiglv5kgd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-io4jnmwgdaasjl7vhks5sni5pqtbzawf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-ckoddwonadaoyjhao2gouxtywfu7no3u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-e44sgfzspsaq2egdtixqd6jsicghuweb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-wiauzondxkhqgtt522bewzxgeurbgk6u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-v6gy45nsc3wszrjqq2u6ujcj3vkojzyy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-azp2lextct6ic3qlnps7jug57wik4z4o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e
==> Installing cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran [46/86]
==> No binary for cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran
  Stage: 1m 35.82s.  Install: 1m 57.72s.  Post-install: 7.90s.  Total: 3m 41.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-bnssj4v3zxqv5a6ktd2ica7dq7slqbyi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-mpojqpkrzx6mj4i7kz4vpxr2tjhmhmar
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-6nd5o2czzsy2uxfx2kzkmeqmku3pkkxo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw [52/86]
==> No binary for gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw
  Stage: 7.28s.  Autoreconf: 0.00s.  Configure: 4m 35.51s.  Build: 1m 57.42s.  Install: 27.97s.  Post-install: 0.45s.  Total: 7m 8.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw
==> Installing hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu [53/86]
==> No binary for hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 24.21s.  Build: 6.22s.  Install: 1.44s.  Post-install: 0.19s.  Total: 32.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu
==> Installing kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr [54/86]
==> No binary for kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr
  Stage: 0.67s.  Install: 0.00s.  Post-install: 0.09s.  Total: 0.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-6p4fia5gcb2kzwubdr5q2porb5fjncz3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-i7dskm7opbg3uvxhoxr7mebuewbesj5a
==> Installing python-3.11.7-nqaymsohd6i5kvzrormyruamcdehmxyq [57/86]
==> No binary for python-3.11.7-nqaymsohd6i5kvzrormyruamcdehmxyq found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-nqaymsohd6i5kvzrormyruamcdehmxyq
  Stage: 1.20s.  Configure: 1m 2.28s.  Build: 19.15s.  Install: 10.57s.  Post-install: 1.47s.  Total: 1m 34.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-nqaymsohd6i5kvzrormyruamcdehmxyq
==> Installing pmix-5.0.1-tb7zvc46pqcuewcbjjz4exzpyogym7fn [58/86]
==> No binary for pmix-5.0.1-tb7zvc46pqcuewcbjjz4exzpyogym7fn found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-tb7zvc46pqcuewcbjjz4exzpyogym7fn
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 38.29s.  Build: 1m 5.72s.  Install: 6.65s.  Post-install: 0.16s.  Total: 1m 51.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-tb7zvc46pqcuewcbjjz4exzpyogym7fn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-s77qkqp6nwsobkfgwzgj3ncuu55wllxo
==> Installing bison-3.8.2-kh22zv7rxpjpm24g634cbp6yhttv77k4 [60/86]
==> No binary for bison-3.8.2-kh22zv7rxpjpm24g634cbp6yhttv77k4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-kh22zv7rxpjpm24g634cbp6yhttv77k4
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 43.32s.  Build: 1.97s.  Install: 1.63s.  Post-install: 0.14s.  Total: 47.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-kh22zv7rxpjpm24g634cbp6yhttv77k4
==> Installing esp-121Lin-yk3mfwaeapozed5bgzmm7bprx57sbqn6 [61/86]
==> No binary for esp-121Lin-yk3mfwaeapozed5bgzmm7bprx57sbqn6 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-yk3mfwaeapozed5bgzmm7bprx57sbqn6
  Stage: 1m 0.74s.  Install: 0.42s.  Post-install: 0.98s.  Total: 1m 2.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-yk3mfwaeapozed5bgzmm7bprx57sbqn6
==> Installing py-pip-23.1.2-3cjvwwgqgn36uztqir2fb3vfsebggxfh [62/86]
==> No binary for py-pip-23.1.2-3cjvwwgqgn36uztqir2fb3vfsebggxfh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-3cjvwwgqgn36uztqir2fb3vfsebggxfh
  Stage: 0.51s.  Install: 2.27s.  Post-install: 0.23s.  Total: 3.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-3cjvwwgqgn36uztqir2fb3vfsebggxfh
==> Installing ninja-1.11.1-oi3kz433ykjhdkyjgtmcblmmylclhc56 [63/86]
==> No binary for ninja-1.11.1-oi3kz433ykjhdkyjgtmcblmmylclhc56 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-oi3kz433ykjhdkyjgtmcblmmylclhc56
  Stage: 0.55s.  Configure: 19.99s.  Install: 0.01s.  Post-install: 0.07s.  Total: 20.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-oi3kz433ykjhdkyjgtmcblmmylclhc56
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-ecvfgbxpzkuprzxjej7ctgt4x5itcxr6
==> Installing krb5-1.20.1-djyebecb3275fpyie262j7ztqprdtn4o [65/86]
==> No binary for krb5-1.20.1-djyebecb3275fpyie262j7ztqprdtn4o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-djyebecb3275fpyie262j7ztqprdtn4o
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 35.71s.  Build: 17.48s.  Install: 2.30s.  Post-install: 0.09s.  Total: 56.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-djyebecb3275fpyie262j7ztqprdtn4o
==> Installing py-wheel-0.41.2-nhmhrbvz5e653vlag5cja2ybthjgxdfh [66/86]
==> No binary for py-wheel-0.41.2-nhmhrbvz5e653vlag5cja2ybthjgxdfh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-nhmhrbvz5e653vlag5cja2ybthjgxdfh
  Stage: 0.51s.  Install: 0.50s.  Post-install: 0.07s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-nhmhrbvz5e653vlag5cja2ybthjgxdfh
==> Installing py-setuptools-68.0.0-cfjcby46luenrkv22i4ijwlikm4fguua [67/86]
==> No binary for py-setuptools-68.0.0-cfjcby46luenrkv22i4ijwlikm4fguua found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-cfjcby46luenrkv22i4ijwlikm4fguua
  Stage: 0.46s.  Install: 0.84s.  Post-install: 0.13s.  Total: 1.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-cfjcby46luenrkv22i4ijwlikm4fguua
==> Installing openssh-9.5p1-ewt7db3y3odsn2yfq4c5thyd3wmev2pp [68/86]
==> No binary for openssh-9.5p1-ewt7db3y3odsn2yfq4c5thyd3wmev2pp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-ewt7db3y3odsn2yfq4c5thyd3wmev2pp
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 52.46s.  Build: 3.06s.  Install: 0.45s.  Post-install: 0.07s.  Total: 56.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-ewt7db3y3odsn2yfq4c5thyd3wmev2pp
==> Installing py-flit-core-3.9.0-rc4c2e2zo5rjgzj4ko3rk3we33rfhmu2 [69/86]
==> No binary for py-flit-core-3.9.0-rc4c2e2zo5rjgzj4ko3rk3we33rfhmu2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-rc4c2e2zo5rjgzj4ko3rk3we33rfhmu2
  Stage: 0.39s.  Install: 0.64s.  Post-install: 0.08s.  Total: 1.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-rc4c2e2zo5rjgzj4ko3rk3we33rfhmu2
==> Installing py-cython-3.0.8-3ln423atju6gwvowp2uszhmllhda3az6 [70/86]
==> No binary for py-cython-3.0.8-3ln423atju6gwvowp2uszhmllhda3az6 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-3ln423atju6gwvowp2uszhmllhda3az6
  Stage: 0.97s.  Install: 2m 35.15s.  Post-install: 0.17s.  Total: 2m 36.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-3ln423atju6gwvowp2uszhmllhda3az6
==> Installing openmpi-5.0.2-z4fycw257r6mgkdcwasb7wkdp6btnefm [71/86]
==> No binary for openmpi-5.0.2-z4fycw257r6mgkdcwasb7wkdp6btnefm found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.2.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-z4fycw257r6mgkdcwasb7wkdp6btnefm
  Stage: 5.24s.  Autoreconf: 0.01s.  Configure: 2m 29.77s.  Build: 2m 24.44s.  Install: 25.47s.  Post-install: 0.50s.  Total: 5m 25.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-z4fycw257r6mgkdcwasb7wkdp6btnefm
==> Installing py-packaging-23.1-cp5ucwmzaoweccvbfqfinu3dmt7gsvhq [72/86]
==> No binary for py-packaging-23.1-cp5ucwmzaoweccvbfqfinu3dmt7gsvhq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-cp5ucwmzaoweccvbfqfinu3dmt7gsvhq
  Stage: 0.46s.  Install: 0.68s.  Post-install: 0.06s.  Total: 1.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-cp5ucwmzaoweccvbfqfinu3dmt7gsvhq
==> Installing amgx-2.3.0-ka5hxuz6mtnpl5d5petblthx6e7234kf [73/86]
==> No binary for amgx-2.3.0-ka5hxuz6mtnpl5d5petblthx6e7234kf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-ka5hxuz6mtnpl5d5petblthx6e7234kf
  Stage: 0.52s.  Cmake: 4.76s.  Build: 3m 34.81s.  Install: 1.47s.  Post-install: 0.71s.  Total: 3m 42.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-ka5hxuz6mtnpl5d5petblthx6e7234kf
==> Installing parallel-netcdf-1.12.3-2cx7sosw7y2hisf4wnrapsdejoctimxw [74/86]
==> No binary for parallel-netcdf-1.12.3-2cx7sosw7y2hisf4wnrapsdejoctimxw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-2cx7sosw7y2hisf4wnrapsdejoctimxw
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 31.43s.  Build: 35.13s.  Install: 1.64s.  Post-install: 0.09s.  Total: 1m 9.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-2cx7sosw7y2hisf4wnrapsdejoctimxw
==> Installing hdf5-1.12.2-asuvh4iz4kedyhohivrddnpsa5zqxwmh [75/86]
==> No binary for hdf5-1.12.2-asuvh4iz4kedyhohivrddnpsa5zqxwmh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-asuvh4iz4kedyhohivrddnpsa5zqxwmh
  Stage: 1.04s.  Cmake: 30.65s.  Build: 21.97s.  Install: 0.70s.  Post-install: 0.20s.  Total: 54.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-asuvh4iz4kedyhohivrddnpsa5zqxwmh
==> Installing parmetis-4.0.3-xxjxc5odwuxqqzv2a7phha7teod4ewfs [76/86]
==> No binary for parmetis-4.0.3-xxjxc5odwuxqqzv2a7phha7teod4ewfs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-xxjxc5odwuxqqzv2a7phha7teod4ewfs
  Stage: 0.80s.  Cmake: 0.87s.  Build: 1.53s.  Install: 0.15s.  Post-install: 0.07s.  Total: 3.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-xxjxc5odwuxqqzv2a7phha7teod4ewfs
==> Installing py-pyproject-metadata-0.7.1-cs2x7phgwftp4f3ausammzlkda4dqhey [77/86]
==> No binary for py-pyproject-metadata-0.7.1-cs2x7phgwftp4f3ausammzlkda4dqhey found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-cs2x7phgwftp4f3ausammzlkda4dqhey
  Stage: 0.43s.  Install: 0.82s.  Post-install: 0.06s.  Total: 1.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-cs2x7phgwftp4f3ausammzlkda4dqhey
==> Installing cgns-4.4.0-mgqta7dm34le2mmcd7z5tc3k2sfk24m6 [78/86]
==> No binary for cgns-4.4.0-mgqta7dm34le2mmcd7z5tc3k2sfk24m6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-mgqta7dm34le2mmcd7z5tc3k2sfk24m6
  Stage: 0.69s.  Cmake: 2.55s.  Build: 26.62s.  Install: 0.31s.  Post-install: 0.07s.  Total: 30.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-mgqta7dm34le2mmcd7z5tc3k2sfk24m6
==> Installing matio-1.5.17-e4mr5x343x45czy55l2vwgkecmavrvi7 [79/86]
==> No binary for matio-1.5.17-e4mr5x343x45czy55l2vwgkecmavrvi7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-e4mr5x343x45czy55l2vwgkecmavrvi7
  Stage: 0.98s.  Autoreconf: 0.00s.  Configure: 9.81s.  Build: 15.66s.  Install: 0.37s.  Post-install: 0.07s.  Total: 27.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-e4mr5x343x45czy55l2vwgkecmavrvi7
==> Installing netcdf-c-4.9.2-kzueaqvuvjm6mdskkmmfwwtznyrnfg2v [80/86]
==> No binary for netcdf-c-4.9.2-kzueaqvuvjm6mdskkmmfwwtznyrnfg2v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-kzueaqvuvjm6mdskkmmfwwtznyrnfg2v
  Stage: 1.53s.  Autoreconf: 0.00s.  Configure: 29.59s.  Build: 15.21s.  Install: 2.02s.  Post-install: 0.08s.  Total: 48.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kzueaqvuvjm6mdskkmmfwwtznyrnfg2v
==> Installing py-numpy-1.26.3-atxcld5tzykkvtfiowipywlwtvejougp [81/86]
==> No binary for py-numpy-1.26.3-atxcld5tzykkvtfiowipywlwtvejougp found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.3.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.3-atxcld5tzykkvtfiowipywlwtvejougp
  Stage: 1.30s.  Install: 51.51s.  Post-install: 0.32s.  Total: 53.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.3-atxcld5tzykkvtfiowipywlwtvejougp
==> Installing trilinos-15.0.0-bdtp7nyhzk7lvqjelusrpgk4yttuiuxk [82/86]
==> No binary for trilinos-15.0.0-bdtp7nyhzk7lvqjelusrpgk4yttuiuxk found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-bdtp7nyhzk7lvqjelusrpgk4yttuiuxk
  Stage: 33.18s.  Cmake: 45.04s.  Build: 30m 24.60s.  Install: 4.69s.  Post-install: 1.71s.  Total: 31m 50.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-bdtp7nyhzk7lvqjelusrpgk4yttuiuxk
==> Installing nlopt-2.7.1-nphk5csqkph2cz73iojgbvhebws6kalq [83/86]
==> No binary for nlopt-2.7.1-nphk5csqkph2cz73iojgbvhebws6kalq found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-nphk5csqkph2cz73iojgbvhebws6kalq
  Stage: 1.85s.  Cmake: 4.73s.  Build: 7.74s.  Install: 0.18s.  Post-install: 0.07s.  Total: 14.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-nphk5csqkph2cz73iojgbvhebws6kalq
==> Installing platoengine-develop-hukc7zegc4y4hvh4w3awgkgwmvs3z62e [84/86]
==> No binary for platoengine-develop-hukc7zegc4y4hvh4w3awgkgwmvs3z62e found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-hukc7zegc4y4hvh4w3awgkgwmvs3z62e
  Stage: 0.00s.  Cmake: 10.80s.  Build: 3m 42.68s.  Install: 0.73s.  Post-install: 0.32s.  Total: 3m 54.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hukc7zegc4y4hvh4w3awgkgwmvs3z62e
==> Installing platoanalyze-develop-ehe7xuwttcegoysjg2qmr44zyb3wnvmh [85/86]
==> No binary for platoanalyze-develop-ehe7xuwttcegoysjg2qmr44zyb3wnvmh found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-ehe7xuwttcegoysjg2qmr44zyb3wnvmh
  Stage: 0.00s.  Cmake: 3.91s.  Build: 19m 57.02s.  Install: 1.25s.  Post-install: 0.78s.  Total: 20m 3.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ehe7xuwttcegoysjg2qmr44zyb3wnvmh
==> Installing morphormtests-main-riwo76xc3lvbketvrwfa66miszwjlujj [86/86]
==> No binary for morphormtests-main-riwo76xc3lvbketvrwfa66miszwjlujj found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-riwo76xc3lvbketvrwfa66miszwjlujj
  Stage: 0.00s.  Cmake: 10.47s.  Build: 5m 39.07s.  Install: 0.31s.  Post-install: 0.11s.  Total: 5m 50.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-riwo76xc3lvbketvrwfa66miszwjlujj
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-hukc7ze

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-hukc7ze
Test project /projects/NT_Morph/engine/spack-build-hukc7ze
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.20 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.25 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.28 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   22.04 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  22.04 sec*proc (1 test)
small    =   1.74 sec*proc (4 tests)

Total Test time (real) =  23.79 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-riwo76x

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-riwo76x
Test project /projects/NT_Morph/morphormtests/spack-build-riwo76x
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.01 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    4.99 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................***Failed    1.57 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  100.34 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    7.13 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   33.80 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.88 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   31.51 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed   58.51 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.11 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  811.68 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   72.99 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   73.28 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.90 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    2.93 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    2.76 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    1.66 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   63.62 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................   Passed  402.15 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  779.75 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    7.22 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   41.90 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    2.01 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    1.24 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    1.88 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    1.19 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    1.22 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    1.13 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    1.14 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.24 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    1.18 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    1.17 sec
      Start 33: runElementUnitTests
33/37 Test #33: runElementUnitTests ...................................   Passed    1.17 sec
      Start 34: runPlatoMathTypesUnitTests
34/37 Test #34: runPlatoMathTypesUnitTests ............................   Passed    0.24 sec
      Start 35: runTensorNormUnitTests
35/37 Test #35: runTensorNormUnitTests ................................   Passed    0.26 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/37 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.27 sec
      Start 37: BamG_UnitTester
37/37 Test #37: BamG_UnitTester .......................................   Passed    0.02 sec

78% tests passed, 8 tests failed out of 37

Label Time Summary:
large     = 1622.94 sec*proc (3 tests)
medium    = 302.13 sec*proc (8 tests)
small     =  21.22 sec*proc (3 tests)

Total Test time (real) = 2528.08 sec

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
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-riwo76x/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
