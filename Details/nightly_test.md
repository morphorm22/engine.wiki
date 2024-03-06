Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  90% (743/817)Updating files:  91% (744/817)Updating files:  92% (752/817)Updating files:  93% (760/817)Updating files:  94% (768/817)Updating files:  95% (777/817)Updating files:  96% (785/817)Updating files:  97% (793/817)Updating files:  98% (801/817)Updating files:  99% (809/817)Updating files: 100% (817/817)Updating files: 100% (817/817), done.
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
 -   2xsil3f  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   l6jytvh      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   bmiwgr2          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   as2h5kt              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7cu46sl      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cqkvn6t          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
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
 -   qyyk4yv              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   idhpwvz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfzfrh5      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   idsfwzr          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   h4mtalz              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xtfi3dl              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   a6mx4ru              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   eqvxua6              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   kyfjvr2              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   tbvlbxp              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q46u3lf                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cuyjb2n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e3fljd6              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   yiuffsw              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oo2xby3      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   px2l4sj          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   llsocx6          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   tmcgp4m          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   yerufgw              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   t6acl46              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w3nkh42              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   wql33ci              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   k2b626e                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   epj2z64                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   pcp6d4a                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   vfpwnl7              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   u62pd4u              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fwc3m27              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   5ec7kp7      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   ylbdhog          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   sfgzfuw          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   usmxi4x              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ihnmnlb          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t5lsk2u          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   7gw6xwi              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   44gsja3                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   klk3vwe              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   epi67vb                  ^meson@1.2.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd,ae59765 arch=linux-ubuntu22.04-cascadelake
 -   4jub66u                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   5pfvk3f                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   nmiiu63                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   mgmmjt4                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   hvr5e4r              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   hxb6oxp              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th [1/87]
==> No binary for gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.07s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [2/87]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.59s.  Configure: 8.70s.  Build: 6.78s.  Install: 0.18s.  Post-install: 0.08s.  Total: 16.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [3/87]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.72s.  Install: 17.91s.  Post-install: 0.05s.  Total: 18.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [4/87]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.64s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [5/87]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 27.91s.  Install: 56.45s.  Post-install: 2.64s.  Total: 1m 27.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [6/87]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 22.15s.  Build: 7.89s.  Install: 1.35s.  Post-install: 0.07s.  Total: 32.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [7/87]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.54s.  Autoreconf: 0.00s.  Configure: 9.16s.  Build: 1.30s.  Install: 0.49s.  Post-install: 0.07s.  Total: 12.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [8/87]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.24s.  Edit: 0.00s.  Build: 1.42s.  Install: 0.14s.  Post-install: 0.05s.  Total: 1.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [9/87]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.63s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.08s.  Post-install: 0.05s.  Total: 13.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [10/87]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 1m 0.73s.  Build: 3.41s.  Install: 1.78s.  Post-install: 0.07s.  Total: 1m 6.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [11/87]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.23s.  Autoreconf: 0.00s.  Configure: 1.56s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.05s.  Total: 1.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 [12/87]
==> No binary for zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
  Stage: 1.81s.  Autoreconf: 0.01s.  Configure: 4.79s.  Build: 1.00s.  Install: 0.12s.  Post-install: 0.05s.  Total: 7.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [13/87]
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
  Stage: 1.20s.  Autoreconf: 0.00s.  Configure: 22.46s.  Build: 5.67s.  Install: 0.86s.  Post-install: 0.08s.  Total: 30.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n [14/87]
==> No binary for xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
  Stage: 7.54s.  Autoreconf: 0.00s.  Configure: 13.77s.  Build: 3.73s.  Install: 2.64s.  Post-install: 0.09s.  Total: 27.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [15/87]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 5.18s.  Build: 1.33s.  Install: 0.41s.  Post-install: 0.05s.  Total: 7.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [16/87]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.29s.  Edit: 0.72s.  Build: 0.53s.  Install: 0.15s.  Post-install: 0.05s.  Total: 1.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [17/87]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 7.06s.  Build: 12.77s.  Install: 0.95s.  Post-install: 0.08s.  Total: 21.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [18/87]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 6.72s.  Build: 0.80s.  Install: 0.35s.  Post-install: 0.05s.  Total: 8.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [19/87]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 7.58s.  Build: 0.83s.  Install: 0.22s.  Post-install: 0.05s.  Total: 9.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j [20/87]
==> No binary for diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 41.04s.  Build: 1.76s.  Install: 0.96s.  Post-install: 0.06s.  Total: 44.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-tsq7rqn4in2jr7i75tfxmtefvjf4ny4j
==> Installing pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn [21/87]
==> No binary for pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
  Stage: 1.60s.  Edit: 0.00s.  Build: 1.19s.  Install: 0.00s.  Post-install: 0.04s.  Total: 2.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
==> Installing libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b [22/87]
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
  Stage: 1.27s.  Autoreconf: 0.00s.  Configure: 9.39s.  Build: 5.14s.  Install: 0.51s.  Post-install: 0.08s.  Total: 16.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b
==> Installing nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz [23/87]
==> No binary for nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 15.73s.  Build: 3.07s.  Install: 0.58s.  Post-install: 0.06s.  Total: 19.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [24/87]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 27.80s.  Build: 0.89s.  Install: 0.72s.  Post-install: 0.07s.  Total: 30.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
==> Installing ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz [25/87]
==> No binary for ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 39.49s.  Build: 14.39s.  Install: 6.86s.  Post-install: 0.47s.  Total: 1m 1.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
==> Installing swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh [26/87]
==> No binary for swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 12.81s.  Build: 4.18s.  Install: 7.75s.  Post-install: 0.17s.  Total: 25.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
==> Installing libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o [27/87]
==> No binary for libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 10.27s.  Build: 1.31s.  Install: 0.54s.  Post-install: 0.08s.  Total: 12.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
==> Installing m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd [28/87]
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
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 52.10s.  Build: 3.51s.  Install: 0.94s.  Post-install: 0.06s.  Total: 57.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
==> Installing bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw [29/87]
==> No binary for bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
  Stage: 0.29s.  Install: 1.88s.  Post-install: 0.05s.  Total: 2.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
==> Installing readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb [30/87]
==> No binary for readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 9.98s.  Build: 1.13s.  Install: 0.20s.  Post-install: 0.06s.  Total: 11.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
==> Installing libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp [31/87]
==> No binary for libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 10.98s.  Build: 1.95s.  Install: 0.37s.  Post-install: 0.10s.  Total: 13.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
==> Installing expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3 [32/87]
==> No binary for expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3 found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_0/expat-2.6.0.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
  Stage: 1.65s.  Autoreconf: 0.00s.  Configure: 9.31s.  Build: 4.87s.  Install: 0.55s.  Post-install: 0.11s.  Total: 16.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
==> Installing libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku [33/87]
==> No binary for libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 11.84s.  Build: 1.56s.  Install: 0.84s.  Post-install: 0.11s.  Total: 14.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
==> Installing bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz [34/87]
==> No binary for bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 41.08s.  Build: 1.96s.  Install: 1.60s.  Post-install: 0.14s.  Total: 45.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-cuyjb2n2k27hwzhn6e6knjrlvz3qmrvz
==> Installing tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e [35/87]
==> No binary for tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 48.37s.  Build: 3.82s.  Install: 0.94s.  Post-install: 0.12s.  Total: 53.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e
==> Installing sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7 [36/87]
==> No binary for sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 6.47s.  Build: 1m 0.17s.  Install: 0.30s.  Post-install: 0.12s.  Total: 1m 7.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
==> Installing gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx [37/87]
==> No binary for gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 8.64s.  Build: 2.22s.  Install: 1.07s.  Post-install: 0.11s.  Total: 12.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p [38/87]
==> No binary for libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 8.11s.  Build: 1.17s.  Install: 0.33s.  Post-install: 0.05s.  Total: 10.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
==> Installing gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw [39/87]
==> No binary for gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw
  Stage: 3.00s.  Autoreconf: 0.00s.  Configure: 2m 47.66s.  Build: 1m 57.78s.  Install: 27.95s.  Post-install: 0.40s.  Total: 5m 16.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw
==> Installing perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk [40/87]
==> No binary for perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk
  Stage: 1.46s.  Configure: 1m 13.57s.  Build: 25.04s.  Install: 15.26s.  Post-install: 0.52s.  Total: 1m 55.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk
==> Installing hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz [41/87]
==> No binary for hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 23.35s.  Build: 6.18s.  Install: 1.46s.  Post-install: 0.14s.  Total: 31.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-a6mx4ruebs3covudivy4us2vgwp6ypyz
==> Installing openssl-3.2.1-as2h5kta4ulb3qf7xz6uuzdx2e2cc5k3 [42/87]
==> No binary for openssl-3.2.1-as2h5kta4ulb3qf7xz6uuzdx2e2cc5k3 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-as2h5kta4ulb3qf7xz6uuzdx2e2cc5k3
  Stage: 1.45s.  Install: 34.33s.  Post-install: 0.09s.  Total: 35.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-as2h5kta4ulb3qf7xz6uuzdx2e2cc5k3
==> Installing libxcrypt-4.4.35-qyyk4yvncouk4t46zyl2htwrpssnkvp3 [43/87]
==> No binary for libxcrypt-4.4.35-qyyk4yvncouk4t46zyl2htwrpssnkvp3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-qyyk4yvncouk4t46zyl2htwrpssnkvp3
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 9.70s.  Build: 1.89s.  Install: 0.32s.  Post-install: 0.05s.  Total: 12.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-qyyk4yvncouk4t46zyl2htwrpssnkvp3
==> Installing autoconf-2.72-h4mtalzudynkajujeavsyta3eqvoa7gm [44/87]
==> No binary for autoconf-2.72-h4mtalzudynkajujeavsyta3eqvoa7gm found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-h4mtalzudynkajujeavsyta3eqvoa7gm
  Stage: 2.30s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.28s.  Install: 0.22s.  Post-install: 0.06s.  Total: 4.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-h4mtalzudynkajujeavsyta3eqvoa7gm
==> Installing openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx [45/87]
==> No binary for openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx
  Stage: 2.57s.  Edit: 0.00s.  Build: 1m 14.93s.  Install: 2.86s.  Post-install: 0.09s.  Total: 1m 20.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx
==> Installing curl-8.6.0-bmiwgr2bfjz4fosssigjvdcqpns56wkz [46/87]
==> No binary for curl-8.6.0-bmiwgr2bfjz4fosssigjvdcqpns56wkz found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-bmiwgr2bfjz4fosssigjvdcqpns56wkz
  Stage: 1.57s.  Autoreconf: 0.00s.  Configure: 35.99s.  Build: 7.96s.  Install: 1.44s.  Post-install: 0.12s.  Total: 47.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-bmiwgr2bfjz4fosssigjvdcqpns56wkz
==> Installing libevent-2.1.12-eqvxua6dyaxlrfkfmzc4goglfs4vus5p [47/87]
==> No binary for libevent-2.1.12-eqvxua6dyaxlrfkfmzc4goglfs4vus5p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-eqvxua6dyaxlrfkfmzc4goglfs4vus5p
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 19.22s.  Build: 3.51s.  Install: 0.78s.  Post-install: 0.06s.  Total: 23.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-eqvxua6dyaxlrfkfmzc4goglfs4vus5p
==> Installing krb5-1.20.1-q46u3lf6ektfbk7hfsbigcppz4lgkuvx [48/87]
==> No binary for krb5-1.20.1-q46u3lf6ektfbk7hfsbigcppz4lgkuvx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-q46u3lf6ektfbk7hfsbigcppz4lgkuvx
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 28.58s.  Build: 17.67s.  Install: 2.32s.  Post-install: 0.09s.  Total: 49.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-q46u3lf6ektfbk7hfsbigcppz4lgkuvx
==> Installing python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6dal [49/87]
==> No binary for python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6dal found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6dal
  Stage: 1.40s.  Configure: 1m 2.54s.  Build: 18.95s.  Install: 10.51s.  Post-install: 1.48s.  Total: 1m 35.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6dal
==> Installing automake-1.16.5-xtfi3dla3qbrkhw5p6uy7udoziim6wx6 [50/87]
==> No binary for automake-1.16.5-xtfi3dla3qbrkhw5p6uy7udoziim6wx6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-xtfi3dla3qbrkhw5p6uy7udoziim6wx6
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 3.46s.  Build: 0.42s.  Install: 0.29s.  Post-install: 0.07s.  Total: 4.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-xtfi3dla3qbrkhw5p6uy7udoziim6wx6
==> Installing cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz [51/87]
==> No binary for cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz
  Stage: 2.11s.  Bootstrap: 1m 11.62s.  Build: 1m 10.47s.  Install: 1.74s.  Post-install: 0.58s.  Total: 2m 26.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz
==> Installing pmix-5.0.1-yiuffsw6bavnhvkaoemqkwqqsbzgtt4c [52/87]
==> No binary for pmix-5.0.1-yiuffsw6bavnhvkaoemqkwqqsbzgtt4c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-yiuffsw6bavnhvkaoemqkwqqsbzgtt4c
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 37.92s.  Build: 1m 5.42s.  Install: 6.75s.  Post-install: 0.13s.  Total: 1m 51.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-yiuffsw6bavnhvkaoemqkwqqsbzgtt4c
==> Installing openssh-9.5p1-tbvlbxpf2uzvb3cfbqhjc43jvrx4va4p [53/87]
==> No binary for openssh-9.5p1-tbvlbxpf2uzvb3cfbqhjc43jvrx4va4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-tbvlbxpf2uzvb3cfbqhjc43jvrx4va4p
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 52.40s.  Build: 3.10s.  Install: 0.48s.  Post-install: 0.07s.  Total: 56.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-tbvlbxpf2uzvb3cfbqhjc43jvrx4va4p
==> Installing ninja-1.11.1-4jub66unzv6to7ievucllq2t6q5z66ur [54/87]
==> No binary for ninja-1.11.1-4jub66unzv6to7ievucllq2t6q5z66ur found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-4jub66unzv6to7ievucllq2t6q5z66ur
  Stage: 0.38s.  Configure: 20.06s.  Install: 0.01s.  Post-install: 0.07s.  Total: 20.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-4jub66unzv6to7ievucllq2t6q5z66ur
==> Installing py-pip-23.1.2-hvr5e4ra365wm44ozvlj54dcpqtbv3qk [55/87]
==> No binary for py-pip-23.1.2-hvr5e4ra365wm44ozvlj54dcpqtbv3qk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-hvr5e4ra365wm44ozvlj54dcpqtbv3qk
  Stage: 0.31s.  Install: 2.25s.  Post-install: 0.22s.  Total: 2.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-hvr5e4ra365wm44ozvlj54dcpqtbv3qk
==> Installing esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab [56/87]
==> No binary for esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab
  Stage: 15.10s.  Install: 0.43s.  Post-install: 0.97s.  Total: 16.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab
==> Installing numactl-2.0.14-kyfjvr2zet6i3zmpem2blmqnezoy3bam [57/87]
==> No binary for numactl-2.0.14-kyfjvr2zet6i3zmpem2blmqnezoy3bam found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-kyfjvr2zet6i3zmpem2blmqnezoy3bam
  Stage: 0.23s.  Autoreconf: 4.17s.  Configure: 4.70s.  Build: 1.53s.  Install: 0.54s.  Post-install: 0.06s.  Total: 11.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-kyfjvr2zet6i3zmpem2blmqnezoy3bam
==> Installing arborx-v1.1-px2l4sjj3bsjlq7hmvt3ne35yejcfg6r [58/87]
==> No binary for arborx-v1.1-px2l4sjj3bsjlq7hmvt3ne35yejcfg6r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-px2l4sjj3bsjlq7hmvt3ne35yejcfg6r
  Stage: 0.27s.  Cmake: 0.39s.  Build: 0.07s.  Install: 0.09s.  Post-install: 0.06s.  Total: 0.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-px2l4sjj3bsjlq7hmvt3ne35yejcfg6r
==> Installing netlib-lapack-3.11.0-llsocx6e7gztheami7pgno67d4p3bzyg [59/87]
==> No binary for netlib-lapack-3.11.0-llsocx6e7gztheami7pgno67d4p3bzyg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-llsocx6e7gztheami7pgno67d4p3bzyg
  Stage: 0.67s.  Cmake: 5.56s.  Build: 32.45s.  Install: 1.08s.  Post-install: 0.07s.  Total: 39.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-llsocx6e7gztheami7pgno67d4p3bzyg
==> Installing metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr [60/87]
==> No binary for metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr
  Stage: 0.42s.  Cmake: 1.05s.  Build: 1.55s.  Install: 0.19s.  Post-install: 0.06s.  Total: 3.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr
==> Installing snappy-1.1.10-epj2z64yeav2idb2sqekalyujqfvk3vp [61/87]
==> No binary for snappy-1.1.10-epj2z64yeav2idb2sqekalyujqfvk3vp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-epj2z64yeav2idb2sqekalyujqfvk3vp
  Stage: 0.29s.  Cmake: 4.01s.  Build: 1.22s.  Install: 0.09s.  Post-install: 0.05s.  Total: 5.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-epj2z64yeav2idb2sqekalyujqfvk3vp
==> Installing googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26qubdkusfp [62/87]
==> No binary for googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26qubdkusfp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26qubdkusfp
  Stage: 0.52s.  Cmake: 1.38s.  Build: 8.70s.  Install: 0.17s.  Post-install: 0.06s.  Total: 10.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26qubdkusfp
==> Installing libaec-1.0.6-pcp6d4a23ftx5fmcqfiolm5nkltatq4r [63/87]
==> No binary for libaec-1.0.6-pcp6d4a23ftx5fmcqfiolm5nkltatq4r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-pcp6d4a23ftx5fmcqfiolm5nkltatq4r
  Stage: 0.36s.  Cmake: 0.78s.  Build: 0.85s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-pcp6d4a23ftx5fmcqfiolm5nkltatq4r
==> Installing py-setuptools-68.0.0-44gsja3hofys4eonh63t2prwiwcvafyf [64/87]
==> No binary for py-setuptools-68.0.0-44gsja3hofys4eonh63t2prwiwcvafyf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-44gsja3hofys4eonh63t2prwiwcvafyf
  Stage: 0.45s.  Install: 0.77s.  Post-install: 0.13s.  Total: 1.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-44gsja3hofys4eonh63t2prwiwcvafyf
==> Installing py-wheel-0.41.2-hxb6oxpslmdfdjyp2j2vs3epw5rzq43j [65/87]
==> No binary for py-wheel-0.41.2-hxb6oxpslmdfdjyp2j2vs3epw5rzq43j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-hxb6oxpslmdfdjyp2j2vs3epw5rzq43j
  Stage: 0.34s.  Install: 0.48s.  Post-install: 0.07s.  Total: 0.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-hxb6oxpslmdfdjyp2j2vs3epw5rzq43j
==> Installing openmpi-5.0.2-idsfwzrcjaskkd7qkmqojrt3dw6s56ph [66/87]
==> No binary for openmpi-5.0.2-idsfwzrcjaskkd7qkmqojrt3dw6s56ph found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.2.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-idsfwzrcjaskkd7qkmqojrt3dw6s56ph
  Stage: 5.75s.  Autoreconf: 0.00s.  Configure: 2m 28.47s.  Build: 2m 24.87s.  Install: 25.36s.  Post-install: 0.50s.  Total: 5m 25.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-idsfwzrcjaskkd7qkmqojrt3dw6s56ph
==> Installing Tpmumps-3.0.4-usmxi4xhmpip3qdstyufpr33nkme2zwd [67/87]
==> No binary for Tpmumps-3.0.4-usmxi4xhmpip3qdstyufpr33nkme2zwd found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-usmxi4xhmpip3qdstyufpr33nkme2zwd
  Stage: 1.17s.  Autoreconf: 0.37s.  Configure: 7.16s.  Build: 13.84s.  Install: 0.27s.  Post-install: 0.06s.  Total: 23.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-usmxi4xhmpip3qdstyufpr33nkme2zwd
==> Installing c-blosc-1.21.5-k2b626eizlt77le3msvbyvr7vdqcotcd [68/87]
==> No binary for c-blosc-1.21.5-k2b626eizlt77le3msvbyvr7vdqcotcd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-k2b626eizlt77le3msvbyvr7vdqcotcd
  Stage: 0.36s.  Cmake: 0.61s.  Build: 0.76s.  Install: 0.12s.  Post-install: 0.05s.  Total: 2.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-k2b626eizlt77le3msvbyvr7vdqcotcd
==> Installing meson-1.2.2-epi67vbg3cczs32trawycio42q45ucde [69/87]
==> No binary for meson-1.2.2-epi67vbg3cczs32trawycio42q45ucde found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1c/1caa0ef6082e311bdca9836e7907f548b8c3f041a42ed41f0ff916b83ac7dddd.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/python-3.12-support.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.2.2-epi67vbg3cczs32trawycio42q45ucde
  Stage: 0.53s.  Install: 1.59s.  Post-install: 0.14s.  Total: 2.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.2.2-epi67vbg3cczs32trawycio42q45ucde
==> Installing py-flit-core-3.9.0-mgmmjt4mh6r3dtk3i7bwqtwbevsebrza [70/87]
==> No binary for py-flit-core-3.9.0-mgmmjt4mh6r3dtk3i7bwqtwbevsebrza found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-mgmmjt4mh6r3dtk3i7bwqtwbevsebrza
  Stage: 0.20s.  Install: 0.66s.  Post-install: 0.08s.  Total: 1.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-mgmmjt4mh6r3dtk3i7bwqtwbevsebrza
==> Installing py-cython-3.0.8-7gw6xwitv2y5m52nwufjgwrwfrpdgp7c [71/87]
==> No binary for py-cython-3.0.8-7gw6xwitv2y5m52nwufjgwrwfrpdgp7c found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-7gw6xwitv2y5m52nwufjgwrwfrpdgp7c
  Stage: 0.78s.  Install: 2m 34.71s.  Post-install: 0.17s.  Total: 2m 35.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-7gw6xwitv2y5m52nwufjgwrwfrpdgp7c
==> Installing parallel-netcdf-1.12.3-u62pd4uii3e4j4g4vlro65xskjl5bsbd [72/87]
==> No binary for parallel-netcdf-1.12.3-u62pd4uii3e4j4g4vlro65xskjl5bsbd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-u62pd4uii3e4j4g4vlro65xskjl5bsbd
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 30.89s.  Build: 35.26s.  Install: 1.63s.  Post-install: 0.09s.  Total: 1m 8.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-u62pd4uii3e4j4g4vlro65xskjl5bsbd
==> Installing parmetis-4.0.3-fwc3m276zrwkfadyvxxkmh4lov2mbs2f [73/87]
==> No binary for parmetis-4.0.3-fwc3m276zrwkfadyvxxkmh4lov2mbs2f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-fwc3m276zrwkfadyvxxkmh4lov2mbs2f
  Stage: 0.49s.  Cmake: 0.85s.  Build: 1.55s.  Install: 0.16s.  Post-install: 0.07s.  Total: 3.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-fwc3m276zrwkfadyvxxkmh4lov2mbs2f
==> Installing hdf5-1.12.2-lfzfrh574ubg4avdxbswgobb3i4mypno [74/87]
==> No binary for hdf5-1.12.2-lfzfrh574ubg4avdxbswgobb3i4mypno found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-lfzfrh574ubg4avdxbswgobb3i4mypno
  Stage: 0.91s.  Cmake: 29.00s.  Build: 22.14s.  Install: 0.67s.  Post-install: 0.19s.  Total: 53.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-lfzfrh574ubg4avdxbswgobb3i4mypno
==> Installing ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph [75/87]
==> No binary for ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 14.29s.  Build: 1m 47.07s.  Install: 1.06s.  Post-install: 0.07s.  Total: 2m 2.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph
==> Installing py-packaging-23.1-nmiiu632addyileadyyxtqlgj2upkyhw [76/87]
==> No binary for py-packaging-23.1-nmiiu632addyileadyyxtqlgj2upkyhw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-nmiiu632addyileadyyxtqlgj2upkyhw
  Stage: 0.24s.  Install: 0.64s.  Post-install: 0.06s.  Total: 1.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-nmiiu632addyileadyyxtqlgj2upkyhw
==> Installing matio-1.5.26-t6acl46znncg5pslsiupbw5nj7sxgs35 [77/87]
==> No binary for matio-1.5.26-t6acl46znncg5pslsiupbw5nj7sxgs35 found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-t6acl46znncg5pslsiupbw5nj7sxgs35
  Stage: 1.81s.  Autoreconf: 0.00s.  Configure: 11.03s.  Build: 15.33s.  Install: 0.33s.  Post-install: 0.07s.  Total: 28.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-t6acl46znncg5pslsiupbw5nj7sxgs35
==> Installing netcdf-c-4.9.2-wql33cinzeltojntfo4m534wgagh7pll [78/87]
==> No binary for netcdf-c-4.9.2-wql33cinzeltojntfo4m534wgagh7pll found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-wql33cinzeltojntfo4m534wgagh7pll
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 29.58s.  Build: 15.18s.  Install: 1.99s.  Post-install: 0.08s.  Total: 48.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-wql33cinzeltojntfo4m534wgagh7pll
==> Installing cgns-4.4.0-yerufgwnqicuquyzffmhyr66datjk6yj [79/87]
==> No binary for cgns-4.4.0-yerufgwnqicuquyzffmhyr66datjk6yj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-yerufgwnqicuquyzffmhyr66datjk6yj
  Stage: 0.58s.  Cmake: 2.52s.  Build: 26.62s.  Install: 0.31s.  Post-install: 0.08s.  Total: 30.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yerufgwnqicuquyzffmhyr66datjk6yj
==> Installing py-pyproject-metadata-0.7.1-5pfvk3fbsgjnh3egoxxk66rixcybr4tf [80/87]
==> No binary for py-pyproject-metadata-0.7.1-5pfvk3fbsgjnh3egoxxk66rixcybr4tf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-5pfvk3fbsgjnh3egoxxk66rixcybr4tf
  Stage: 0.33s.  Install: 0.81s.  Post-install: 0.06s.  Total: 1.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-5pfvk3fbsgjnh3egoxxk66rixcybr4tf
==> Installing trilinos-15.0.0-tmcgp4miemvko2jfzri4zpkle2uploxw [81/87]
==> No binary for trilinos-15.0.0-tmcgp4miemvko2jfzri4zpkle2uploxw found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-tmcgp4miemvko2jfzri4zpkle2uploxw
  Stage: 36.66s.  Cmake: 18.33s.  Build: 11m 5.86s.  Install: 3.59s.  Post-install: 1.41s.  Total: 12m 6.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-tmcgp4miemvko2jfzri4zpkle2uploxw
==> Installing py-meson-python-0.15.0-klk3vwelbmzlv4u5iwkr3zwhrjj2gksf [82/87]
==> No binary for py-meson-python-0.15.0-klk3vwelbmzlv4u5iwkr3zwhrjj2gksf found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-klk3vwelbmzlv4u5iwkr3zwhrjj2gksf
  Stage: 0.86s.  Install: 1.18s.  Post-install: 0.06s.  Total: 2.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-klk3vwelbmzlv4u5iwkr3zwhrjj2gksf
==> Installing py-numpy-1.26.4-t5lsk2uex7ljs47uzsg4yuoudxlf6aui [83/87]
==> No binary for py-numpy-1.26.4-t5lsk2uex7ljs47uzsg4yuoudxlf6aui found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-t5lsk2uex7ljs47uzsg4yuoudxlf6aui
  Stage: 1.48s.  Install: 50.27s.  Post-install: 0.32s.  Total: 52.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-t5lsk2uex7ljs47uzsg4yuoudxlf6aui
==> Installing nlopt-2.7.1-ihnmnlb2oxi5mwdxokjdhoxp6pcfpsec [84/87]
==> No binary for nlopt-2.7.1-ihnmnlb2oxi5mwdxokjdhoxp6pcfpsec found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-ihnmnlb2oxi5mwdxokjdhoxp6pcfpsec
  Stage: 1.85s.  Cmake: 4.64s.  Build: 7.80s.  Install: 0.18s.  Post-install: 0.07s.  Total: 14.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-ihnmnlb2oxi5mwdxokjdhoxp6pcfpsec
==> Installing platoengine-develop-5ec7kp7cttoppg57en6lyub67xerbrz6 [85/87]
==> No binary for platoengine-develop-5ec7kp7cttoppg57en6lyub67xerbrz6 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-5ec7kp7cttoppg57en6lyub67xerbrz6
  Stage: 0.00s.  Cmake: 3.78s.  Build: 1m 44.29s.  Install: 0.61s.  Post-install: 0.26s.  Total: 1m 49.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5ec7kp7cttoppg57en6lyub67xerbrz6
==> Installing platoanalyze-develop-oo2xby373qgr3s5lhxv6e3tmqh5dbjhp [86/87]
==> No binary for platoanalyze-develop-oo2xby373qgr3s5lhxv6e3tmqh5dbjhp found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-oo2xby373qgr3s5lhxv6e3tmqh5dbjhp
  Stage: 0.00s.  Cmake: 3.21s.  Build: 7m 8.56s.  Install: 0.84s.  Post-install: 0.28s.  Total: 7m 13.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-oo2xby373qgr3s5lhxv6e3tmqh5dbjhp
==> Installing morphormtests-main-2xsil3fthxhndsplg3hdm5sgzitlm42g [87/87]
==> No binary for morphormtests-main-2xsil3fthxhndsplg3hdm5sgzitlm42g found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-2xsil3fthxhndsplg3hdm5sgzitlm42g
  Stage: 0.00s.  Cmake: 2.74s.  Build: 2m 17.84s.  Install: 0.30s.  Post-install: 0.11s.  Total: 2m 21.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-2xsil3fthxhndsplg3hdm5sgzitlm42g
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-5ec7kp7

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-5ec7kp7
Test project /projects/NT_Morph/engine/spack-build-5ec7kp7
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.05 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.99 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.99 sec*proc (1 test)
small    =   1.28 sec*proc (4 tests)

Total Test time (real) =  15.28 sec

Test location is /projects/NT_Morph/morphormtests/spack-build-2xsil3f

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-2xsil3f
Test project /projects/NT_Morph/morphormtests/spack-build-2xsil3f
      Start  1: AD_Elastic_Tet4_timing
 1/38 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.01 sec
      Start  2: AD_Elastic_Tet4_regression
 2/38 Test  #2: AD_Elastic_Tet4_regression ............................***Failed    0.24 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/38 Test  #3: Analyze_CompMin3D_Restart_OC ..........................***Failed    0.80 sec
      Start  4: Analyze_MassProp3D_MMA
 4/38 Test  #4: Analyze_MassProp3D_MMA ................................***Failed    0.67 sec
      Start  5: Analyze_CompMin2D_OC
 5/38 Test  #5: Analyze_CompMin2D_OC ..................................***Failed    0.35 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/38 Test  #6: Analyze_CompMin3D_2Load_OC ............................***Failed    0.63 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/38 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................***Failed    0.35 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/38 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................***Failed    0.38 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/38 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................***Failed    0.66 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/38 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................***Failed    0.37 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/38 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed    0.69 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/38 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................***Failed    0.39 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/38 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........***Failed    0.39 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/38 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    0.59 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/38 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    0.67 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/38 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    0.65 sec
      Start 17: Analyze_Uncertain_Load_OC
17/38 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    0.41 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/38 Test #18: Analyze_Thermal_Opt_MMA ...............................***Failed    0.36 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/38 Test #19: Analyze_Tmech_Opt_MMA .................................***Failed    0.36 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/38 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed    0.38 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/38 Test #21: Analyze_VolAvgTensile_MMA .............................***Failed    0.34 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/38 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed    0.36 sec
      Start 23: Analyze_MultiScenario
23/38 Test #23: Analyze_MultiScenario .................................***Failed    0.10 sec
      Start 24: Analyze_ParallelESP_MMA
24/38 Test #24: Analyze_ParallelESP_MMA ...............................***Failed    0.85 sec
      Start 25: runPlatoMathHelpersUnitTests
25/38 Test #25: runPlatoMathHelpersUnitTests ..........................***Failed    0.27 sec
      Start 26: runBLASUnitTests
26/38 Test #26: runBLASUnitTests ......................................   Passed    0.22 sec
      Start 27: runElectroThermalUnitTests
27/38 Test #27: runElectroThermalUnitTests ............................   Passed    0.24 sec
      Start 28: runEllipticNitscheUnitTests
28/38 Test #28: runEllipticNitscheUnitTests ...........................   Passed    0.26 sec
      Start 29: runLinearMaterialModelUnitTests
29/38 Test #29: runLinearMaterialModelUnitTests .......................   Passed    0.21 sec
      Start 30: runPlatoMaterialModelUnitTests
30/38 Test #30: runPlatoMaterialModelUnitTests ........................   Passed    0.20 sec
      Start 31: runMaterialBasisUnitTests
31/38 Test #31: runMaterialBasisUnitTests .............................   Passed    0.13 sec
      Start 32: runReadDataUnitTests
32/38 Test #32: runReadDataUnitTests ..................................   Passed    0.23 sec
      Start 33: runPlatoSpatialModelUnitTests
33/38 Test #33: runPlatoSpatialModelUnitTests .........................   Passed    0.23 sec
      Start 34: runElementUnitTests
34/38 Test #34: runElementUnitTests ...................................   Passed    0.21 sec
      Start 35: runPlatoMathTypesUnitTests
35/38 Test #35: runPlatoMathTypesUnitTests ............................   Passed    0.13 sec
      Start 36: runTensorNormUnitTests
36/38 Test #36: runTensorNormUnitTests ................................   Passed    0.13 sec
      Start 37: runCrsMatrixUtilsUnitTests
37/38 Test #37: runCrsMatrixUtilsUnitTests ............................   Passed    0.13 sec
      Start 38: BamG_UnitTester
38/38 Test #38: BamG_UnitTester .......................................   Passed    0.02 sec

37% tests passed, 24 tests failed out of 38

Label Time Summary:
large     =   1.45 sec*proc (3 tests)
medium    =   3.84 sec*proc (8 tests)
small     =   1.05 sec*proc (3 tests)

Total Test time (real) =  13.65 sec

The following tests FAILED:
	  2 - AD_Elastic_Tet4_regression (Failed)
	  3 - Analyze_CompMin3D_Restart_OC (Failed)
	  4 - Analyze_MassProp3D_MMA (Failed)
	  5 - Analyze_CompMin2D_OC (Failed)
	  6 - Analyze_CompMin3D_2Load_OC (Failed)
	  7 - Analyze_CompMin3D_MultiBlock_OC (Failed)
	  8 - Analyze_CompMin3D_Orthotropic_OC (Failed)
	  9 - Analyze_CompMin3D_2_constraints_KSAL (Failed)
	 10 - Analyze_CompMin3D_2Loads_1Performer_OC (Failed)
	 11 - Analyze_DisplacementCriterion_MMA (Failed)
	 12 - Analyze_FixedBlocks_NoEnforceBounds_OC (Failed)
	 13 - Analyze_FixedBlocks_DefaultEnforceBounds_OC (Failed)
	 14 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 15 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 16 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 17 - Analyze_Uncertain_Load_OC (Failed)
	 18 - Analyze_Thermal_Opt_MMA (Failed)
	 19 - Analyze_Tmech_Opt_MMA (Failed)
	 20 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 21 - Analyze_VolAvgTensile_MMA (Failed)
	 22 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 23 - Analyze_MultiScenario (Failed)
	 24 - Analyze_ParallelESP_MMA (Failed)
	 25 - runPlatoMathHelpersUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/spack-build-2xsil3f/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   cg7zosj  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  l6jytvh      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  bmiwgr2          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  as2h5kt              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zv2p4ky          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4gbya5a      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  i5j7kz4          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qvi65x              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  7cu46sl      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  cqkvn6t          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  t4fpte3              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tsq7rqn                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e3xadzz              ^expat@2.6.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5id4drn                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  latxjyf              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jnnjptd                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  gbw7ves                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  qyyk4yv              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  idhpwvz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2mnm3ac      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   eirltzn          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  h4mtalz              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qeiwbun                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xtfi3dl              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mfrfqfg              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  hcschoq                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  eqvxua6              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3qjg66e              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  kyfjvr2              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  tbvlbxp              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  q46u3lf                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cuyjb2n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  okl3e6y                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e3fljd6              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   znvwhk5              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gblczin      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   eegh34n          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  px2l4sj          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  llsocx6          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   t7w425v          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   5m3glms              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   l6jkgcy              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   hmw2wmq              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  w3nkh42              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   cajyg6w              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  k2b626e                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  epj2z64                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  pcp6d4a                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  vfpwnl7              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   gshazzp              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jmhd6xu              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   lq7hbjr      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  ylbdhog          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sfgzfuw          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  usmxi4x              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ihnmnlb          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xhlwuqo              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t5lsk2u          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  7gw6xwi              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  44gsja3                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  klk3vwe              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  epi67vb                  ^meson@1.2.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd,ae59765 arch=linux-ubuntu22.04-cascadelake
[+]  4jub66u                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  5pfvk3f                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  nmiiu63                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  mgmmjt4                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  hvr5e4r              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  hxb6oxp              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-pcp6d4a23ftx5fmcqfiolm5nkltatq4r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26qubdkusfp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-qyyk4yvncouk4t46zyl2htwrpssnkvp3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.5-zv2p4ky6jsafyumn6nshw6uertf6ewp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3qjg66escevexoduo67t4cw6ywr7jzku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-i5j7kz4hqyatsv77yaklfjt2egcckb3b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-as2h5kta4ulb3qf7xz6uuzdx2e2cc5k3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xhlwuqourc47gojlggdpsgj3m2bas4hh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-gbw7vesbq5oaj2o3vqd6no7jlz5mp7hn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-px2l4sjj3bsjlq7hmvt3ne35yejcfg6r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-llsocx6e7gztheami7pgno67d4p3bzyg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-epj2z64yeav2idb2sqekalyujqfvk3vp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-5id4drnbok56rux5br4e3i2dtida6g2o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t4fpte36n33no2whp3r6xvua76xxtunw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-hcschoqchazsrdnyttuwhyuqu6o5ys4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-kyfjvr2zet6i3zmpem2blmqnezoy3bam
==> Installing cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran [37/75]
==> No binary for cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran
  Stage: 1m 26.79s.  Install: 1m 40.23s.  Post-install: 7.64s.  Total: 3m 14.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-bmiwgr2bfjz4fosssigjvdcqpns56wkz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-eqvxua6dyaxlrfkfmzc4goglfs4vus5p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-k2b626eizlt77le3msvbyvr7vdqcotcd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-qeiwbunrw6jgopo4by5qj75nzvfm6amd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-okl3e6ypu2sdedeqasojuis6bx4rurdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.0-e3xadzzuc56ke7iskw3j2i6zwvidbar3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-usmxi4xhmpip3qdstyufpr33nkme2zwd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-jnnjptdoks7c6jfpyewjxsnz2xhxsu3e
==> Installing hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu [47/75]
==> No binary for hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 24.38s.  Build: 6.29s.  Install: 1.46s.  Post-install: 0.14s.  Total: 32.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu
==> Installing kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr [48/75]
==> No binary for kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr
  Stage: 0.80s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-l6jkgcyawhswokeh7cn7y75sbjgyojmr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-idhpwvzsxdhjqq3moc4zxpvazil44dh7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-latxjyfozd5fwljx62bfclvnmyrhevsw
==> Installing pmix-5.0.1-znvwhk5fpt4hrhqbockglugnnxir2b46 [54/75]
==> No binary for pmix-5.0.1-znvwhk5fpt4hrhqbockglugnnxir2b46 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-znvwhk5fpt4hrhqbockglugnnxir2b46
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 38.44s.  Build: 1m 5.63s.  Install: 6.53s.  Post-install: 0.13s.  Total: 1m 51.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-znvwhk5fpt4hrhqbockglugnnxir2b46
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-e3fljd6szzwcmuonkiwkvsgs2lfxfsvk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6dal
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-q46u3lf6ektfbk7hfsbigcppz4lgkuvx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-xtfi3dla3qbrkhw5p6uy7udoziim6wx6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-h4mtalzudynkajujeavsyta3eqvoa7gm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-t5lsk2uex7ljs47uzsg4yuoudxlf6aui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-tbvlbxpf2uzvb3cfbqhjc43jvrx4va4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-ihnmnlb2oxi5mwdxokjdhoxp6pcfpsec
==> Installing openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm [64/75]
==> No binary for openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ee/ee46ad8eeee2c3ff70772160bff877cbf38c330a0bc3b3ddc811648b3396698f.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm
  Stage: 4.13s.  Autoreconf: 0.00s.  Configure: 2m 29.52s.  Build: 2m 24.39s.  Install: 25.67s.  Post-install: 0.50s.  Total: 5m 24.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm
==> Installing parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf [65/75]
==> No binary for parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.32s.  Build: 35.25s.  Install: 1.60s.  Post-install: 0.09s.  Total: 1m 8.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf
==> Installing parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r [66/75]
==> No binary for parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r
  Stage: 0.10s.  Cmake: 0.84s.  Build: 1.56s.  Install: 0.17s.  Post-install: 0.07s.  Total: 2.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r
==> Installing hdf5-1.12.2-2mnm3acz3uchvterwitmwevwie6qevpy [67/75]
==> No binary for hdf5-1.12.2-2mnm3acz3uchvterwitmwevwie6qevpy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-2mnm3acz3uchvterwitmwevwie6qevpy
  Stage: 0.26s.  Cmake: 28.93s.  Build: 22.11s.  Install: 0.72s.  Post-install: 0.20s.  Total: 52.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-2mnm3acz3uchvterwitmwevwie6qevpy
==> Installing amgx-2.3.0-eegh34n6calnpaifiln7sttayhsc3wht [68/75]
==> No binary for amgx-2.3.0-eegh34n6calnpaifiln7sttayhsc3wht found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-eegh34n6calnpaifiln7sttayhsc3wht
  Stage: 0.56s.  Cmake: 4.70s.  Build: 3m 33.58s.  Install: 1.43s.  Post-install: 0.72s.  Total: 3m 41.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-eegh34n6calnpaifiln7sttayhsc3wht
==> Installing matio-1.5.26-hmw2wmqhkwj5cob3s6ids57vk2rnajnu [69/75]
==> No binary for matio-1.5.26-hmw2wmqhkwj5cob3s6ids57vk2rnajnu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-hmw2wmqhkwj5cob3s6ids57vk2rnajnu
  Stage: 0.12s.  Autoreconf: 0.00s.  Configure: 10.64s.  Build: 15.33s.  Install: 0.34s.  Post-install: 0.08s.  Total: 26.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-hmw2wmqhkwj5cob3s6ids57vk2rnajnu
==> Installing cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo [70/75]
==> No binary for cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo
  Stage: 0.06s.  Cmake: 2.60s.  Build: 26.67s.  Install: 0.32s.  Post-install: 0.07s.  Total: 29.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo
==> Installing netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy [71/75]
==> No binary for netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 29.99s.  Build: 15.36s.  Install: 2.03s.  Post-install: 0.08s.  Total: 47.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy
==> Installing trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w [72/75]
==> No binary for trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w
  Stage: 2.83s.  Cmake: 44.37s.  Build: 30m 8.23s.  Install: 4.81s.  Post-install: 1.74s.  Total: 31m 2.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w
==> Installing platoengine-develop-lq7hbjrw75vucjad6qmcpdrob62ayrfs [73/75]
==> No binary for platoengine-develop-lq7hbjrw75vucjad6qmcpdrob62ayrfs found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

10 errors found in build log:
     1076    make[2]: Entering directory '/projects/NT_Morph/engine/spack-build
             -lq7hbjr'
     1077    make[2]: Entering directory '/projects/NT_Morph/engine/spack-build
             -lq7hbjr'
     1078    [ 36%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/XMLGenerator_UnitMain.cpp.o
     1079    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_ge
             nerator/unittest && /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2
             ua2hhcv7cm/bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIA
             LIZATION_NO_LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLE
             M -DENABLE_PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 
             -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab/include -I/proje
             cts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtu
             qngjlfomsmbzcuph/include -I/projects/NT_Morph/engine/base/src/dako
             ta -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Mor
             ph/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/o
             perations -I/projects/NT_Morph/engine/base/src/tools -I/projects/N
             T_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src
             /models -I/projects/NT_Morph/engine/base/src/data_layer -I/project
             s/NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/en
             gine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfa
             ce -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/N
             T_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedS
             upportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproble
             mLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_
             Morph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/p
             rojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/a
             pps/services/unittest -I/projects/NT_Morph/engine/base/src/input_g
             enerator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxq
             i5yhklfrywg6gexnr7or2w/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.
             1-ylbdhogc7ccttyqsuqzgb26qubdkusfp/include -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netc
             df-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu/include -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx
             /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu
             73bzpr/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jmhd6xudmqvwulryw
             l6bdjp4la2td75r/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5
             ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12
             .3-gshazzppizsvonipxgg3jjafjxqyiguf/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgn
             s-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo/include -march=skylake-av
             x512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures
             -this -arch=sm_86   -fPIC -fpermissive --expt-extended-lambda --ex
             pt-relaxed-constexpr -lgfortran  -fPIC -fpermissive --expt-extende
             d-lambda --expt-relaxed-constexpr -lgfortran -Wno-unused-variable 
             -Wno-write-strings -march=skylake-avx512 -mtune=skylake-avx512 -ex
             tended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/
             src/input_generator/unittest/CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/XMLGenerator_UnitMain.cpp.o -MF CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/XMLGenerator_UnitMain.cpp.o.d -o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/XMLGenerator_UnitMain.cpp.o -c /projec
             ts/NT_Morph/engine/base/src/input_generator/unittest/XMLGenerator_
             UnitMain.cpp
     1080    [ 37%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGenerator_Main.cpp.o
     1081    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_ge
             nerator && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7c
             m/bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_
             NO_LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABL
             E_PRUNE -DESP_ENABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -
             DUSING_OPEN_MPI -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqg
             gheab/include -I/projects/NT_Morph/engine/apps -I/projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3
             .14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/include -I/projects/NT_Morp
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
             linos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtx
             u/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in25txp7h6lv5u
             5nasawxkzgx/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3nkh425fvltbin
             f6bhydkekiu73bzpr/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jmhd6x
             udmqvwulrywl6bdjp4la2td75r/include -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb
             4km26cugsd5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-
             netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf/include -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo/include -march
             =skylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lamb
             da-captures-this -arch=sm_86   -fPIC -fpermissive --expt-extended-
             lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fpermissive --e
             xpt-extended-lambda --expt-relaxed-constexpr -lgfortran -march=sky
             lake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext-lambda-ca
             ptures-this -arch=sm_86 -MD -MT base/src/input_generator/CMakeFile
             s/XMLGenerator.dir/XMLGenerator_Main.cpp.o -MF CMakeFiles/XMLGener
             ator.dir/XMLGenerator_Main.cpp.o.d -o CMakeFiles/XMLGenerator.dir/
             XMLGenerator_Main.cpp.o -c /projects/NT_Morph/engine/base/src/inpu
             t_generator/XMLGenerator_Main.cpp
  >> 1082    /projects/NT_Morph/engine/base/src/input_generator/XMLGeneratorDat
             aStruct.hpp(700): error: the object has type qualifiers that are n
             ot compatible with the member function "XMLGen::InputData::block"
     1083                object type is: const XMLGen::InputData
     1084    
     1085    1 error detected in the compilation of "/projects/NT_Morph/engine/
             base/src/input_generator/XMLGenerator_Main.cpp".
  >> 1086    make[2]: *** [base/src/input_generator/CMakeFiles/XMLGenerator.dir
             /build.make:79: base/src/input_generator/CMakeFiles/XMLGenerator.d
             ir/XMLGenerator_Main.cpp.o] Error 1
     1087    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             lq7hbjr'
  >> 1088    make[1]: *** [CMakeFiles/Makefile2:1589: base/src/input_generator/
             CMakeFiles/XMLGenerator.dir/all] Error 2
     1089    make[1]: *** Waiting for unfinished jobs....
     1090    [ 37%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/XMLGenerator_UnitTester.cpp
             .o
     1091    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_ge
             nerator/unittest && /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2
             ua2hhcv7cm/bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIA
             LIZATION_NO_LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLE
             M -DENABLE_PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 
             -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab/include -I/proje
             cts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtu
             qngjlfomsmbzcuph/include -I/projects/NT_Morph/engine/base/src/dako
             ta -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Mor
             ph/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/o
             perations -I/projects/NT_Morph/engine/base/src/tools -I/projects/N
             T_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src
             /models -I/projects/NT_Morph/engine/base/src/data_layer -I/project
             s/NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/en
             gine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfa
             ce -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/N
             T_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedS
             upportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproble
             mLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_
             Morph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/p
             rojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/a
             pps/services/unittest -I/projects/NT_Morph/engine/base/src/input_g
             enerator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxq
             i5yhklfrywg6gexnr7or2w/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.
             1-ylbdhogc7ccttyqsuqzgb26qubdkusfp/include -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netc
             df-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu/include -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx
             /include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu
             73bzpr/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jmhd6xudmqvwulryw
             l6bdjp4la2td75r/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5
             ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12
             .3-gshazzppizsvonipxgg3jjafjxqyiguf/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgn
             s-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo/include -march=skylake-av
             x512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures
             -this -arch=sm_86   -fPIC -fpermissive --expt-extended-lambda --ex
             pt-relaxed-constexpr -lgfortran  -fPIC -fpermissive --expt-extende
             d-lambda --expt-relaxed-constexpr -lgfortran -Wno-unused-variable 
             -Wno-write-strings -march=skylake-avx512 -mtune=skylake-avx512 -ex
             tended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/
             src/input_generator/unittest/CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/XMLGenerator_UnitTester.cpp.o -MF CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/XMLGenerator_UnitTester.cpp.o.d -o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/XMLGenerator_UnitTester.cpp.o -c /
             projects/NT_Morph/engine/base/src/input_generator/unittest/XMLGene
             rator_UnitTester.cpp
     1092    [ 38%] Building CXX object base/src/MarkFaces/CMakeFiles/MarkFaces
             .dir/MarkFaces.cpp.o
     1093    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/MarkFace
             s && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/
             mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB
              -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUN
             E -DESP_ENABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -DUSING
             _OPEN_MPI -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab/
             include -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-
             sfgzfuwsblhrajtuqngjlfomsmbzcuph/include -I/projects/NT_Morph/engi
             ne/base/src/dakota -I/projects/NT_Morph/engine/base/src/analyze -I
             /projects/NT_Morph/engine/base/src/optimize -I/projects/NT_Morph/e
             ngine/base/src/operations -I/projects/NT_Morph/engine/base/src/too
             ls -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_Morph
             /engine/base/src/models -I/projects/NT_Morph/engine/base/src/data_
             layer -I/projects/NT_Morph/engine/base/src/input_generator -I/proj
             ects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/engine/
             base/src/interface -I/projects/NT_Morph/engine/base/src/geometry/E
             SP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlatoSubp
             roblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/BoundedSupportFunction -I/projects/NT_Morph/engine/base/sr
             c/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projects/NT
             _Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/projects/
             NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/projects
             /NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/proje
             cts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/ParameterData
              -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Spati
             alSearching -I/projects/NT_Morph/engine/base/src/xtk -I/projects/N
             T_Morph/engine/apps/services/unittest -I/projects/NT_Morph/engine/
             apps/services -isystem /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklf
             rywg6gexnr7or2w/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wk
             g35y5wvnbqa4hnpbundjc5qy/include -isystem /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-v
             g56c7cwco5s43zgulyileykhuir4csu/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2
             .9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu/include -isystem /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/o
             penblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r/inc
             lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gshazzppizsvonip
             xgg3jjafjxqyiguf/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfux
             ounn3iskl3wtuk4lipoqo/include -march=skylake-avx512 -mtune=skylake
             -avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_86  
              -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-constexp
             r -lgfortran  -fPIC -fpermissive --expt-extended-lambda --expt-rel
             axed-constexpr -lgfortran -march=skylake-avx512 -mtune=skylake-avx
             512 -extended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -M
             T base/src/MarkFaces/CMakeFiles/MarkFaces.dir/MarkFaces.cpp.o -MF 
             CMakeFiles/MarkFaces.dir/MarkFaces.cpp.o.d -o CMakeFiles/MarkFaces
             .dir/MarkFaces.cpp.o -c /projects/NT_Morph/engine/base/src/MarkFac
             es/MarkFaces.cpp
     1094    [ 38%] Building CXX object base/src/Su2ToExodus/CMakeFiles/Su2ToEx
             odus.dir/Su2ToExodus.cpp.o
     1095    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/Su2ToExo
             dus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bi
             n/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_L
             IB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PR
             UNE -DESP_ENABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -DUSI
             NG_OPEN_MPI -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqgghea
             b/include -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.
             5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/include -I/projects/NT_Morph/en
             gine/base/src/dakota -I/projects/NT_Morph/engine/base/src/analyze 
             -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT_Morph
             /engine/base/src/operations -I/projects/NT_Morph/engine/base/src/t
             ools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_Mor
             ph/engine/base/src/models -I/projects/NT_Morph/engine/base/src/dat
             a_layer -I/projects/NT_Morph/engine/base/src/input_generator -I/pr
             ojects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/engin
             e/base/src/interface -I/projects/NT_Morph/engine/base/src/geometry
             /ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlatoSu
             bproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
             emLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
             emLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine/base/
             src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projects/
             NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/project
             s/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/projec
             ts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I/pr
             ojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/ParameterDa
             ta -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Spa
             tialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/projects
             /NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/engin
             e/apps/services -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhk
             lfrywg6gexnr7or2w/include -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6
             wkg35y5wvnbqa4hnpbundjc5qy/include -isystem /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0
             -vg56c7cwco5s43zgulyileykhuir4csu/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc
             -2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu/include -isystem /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr/include -i
             system /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqw
             g/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gshazzppizsvon
             ipxgg3jjafjxqyiguf/include -isystem /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjf
             uxounn3iskl3wtuk4lipoqo/include -march=skylake-avx512 -mtune=skyla
             ke-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_86
                -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-conste
             xpr -lgfortran  -fPIC -fpermissive --expt-extended-lambda --expt-r
             elaxed-constexpr -lgfortran -march=skylake-avx512 -mtune=skylake-a
             vx512 -extended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD 
             -MT base/src/Su2ToExodus/CMakeFiles/Su2ToExodus.dir/Su2ToExodus.cp
             p.o -MF CMakeFiles/Su2ToExodus.dir/Su2ToExodus.cpp.o.d -o CMakeFil
             es/Su2ToExodus.dir/Su2ToExodus.cpp.o -c /projects/NT_Morph/engine/
             base/src/Su2ToExodus/Su2ToExodus.cpp
     1096    [ 38%] Building CXX object base/src/input_checkers/CMakeFiles/Inpu
             tXMLChecker.dir/InputXMLChecker.cpp.o
  >> 1097    /projects/NT_Morph/engine/base/src/input_generator/XMLGeneratorDat
             aStruct.hpp(700): error: the object has type qualifiers that are n
             ot compatible with the member function "XMLGen::InputData::block"
     1098                object type is: const XMLGen::InputData
     1099    
     1100    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_ch
             eckers && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm
             /bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_N
             O_LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE
             _PRUNE -DESP_ENABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -I
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab/include -I/p
             rojects/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sfgzfuwsblhr
             ajtuqngjlfomsmbzcuph/include -I/projects/NT_Morph/engine/base/src/
             dakota -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT
             _Morph/engine/base/src/optimize -I/projects/NT_Morph/engine/base/s
             rc/operations -I/projects/NT_Morph/engine/base/src/tools -I/projec
             ts/NT_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base
             /src/models -I/projects/NT_Morph/engine/base/src/data_layer -I/pro
             jects/NT_Morph/engine/base/src/input_generator -I/projects/NT_Morp
             h/engine/base/src/Filters -I/projects/NT_Morph/engine/base/src/int
             erface -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projec
             ts/NT_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrar
             y -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agen
             t -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Boun
             dedSupportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engin
             e/base/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph
             /engine/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morp
             h/engine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects
             /NT_Morph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching 
             -I/projects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engi
             ne/apps/services/unittest -isystem /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w42
             5vpxqi5yhklfrywg6gexnr7or2w/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.
             9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bo
             ost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu/include -isystem
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx/includ
             e -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr/
             include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4
             la2td75r/include -isystem /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa36
             5efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gsha
             zzppizsvonipxgg3jjafjxqyiguf/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0
             -5m3glmsjfuxounn3iskl3wtuk4lipoqo/include -march=skylake-avx512 -m
             tune=skylake-avx512  -extended-lambda -Wext-lambda-captures-this -
             arch=sm_86   -fPIC -fpermissive --expt-extended-lambda --expt-rela
             xed-constexpr -lgfortran  -fPIC -fpermissive --expt-extended-lambd
             a --expt-relaxed-constexpr -lgfortran -march=skylake-avx512 -mtune
             =skylake-avx512 -extended-lambda -Wext-lambda-captures-this -arch=
             sm_86 -MD -MT base/src/input_checkers/CMakeFiles/InputXMLChecker.d
             ir/InputXMLChecker.cpp.o -MF CMakeFiles/InputXMLChecker.dir/InputX
             MLChecker.cpp.o.d -o CMakeFiles/InputXMLChecker.dir/InputXMLChecke
             r.cpp.o -c /projects/NT_Morph/engine/base/src/input_checkers/Input
             XMLChecker.cpp
     1101    1 error detected in the compilation of "/projects/NT_Morph/engine/
             base/src/input_generator/unittest/XMLGenerator_UnitTester.cpp".
  >> 1102    make[2]: *** [base/src/input_generator/unittest/CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/build.make:93: base/src/input_generator/
             unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGenerator_
             UnitTester.cpp.o] Error 1
     1103    make[2]: *** Waiting for unfinished jobs....
     1104    [ 38%] Building CXX object apps/esp/CMakeFiles/PythonPlatoESP.dir/
             PlatoESPPythonModule.cpp.o
     1105    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/esp && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DPythonPlatoESP_EXPORTS -DSTK_
             ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab/in
             clude -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sf
             gzfuwsblhrajtuqngjlfomsmbzcuph/include -I/projects/NT_Morph/engine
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
             e/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/python-3.11.7-cqkvn6tke5leic3vgtmwybtiol7t6
             dal/include/python3.11 -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg
             35y5wvnbqa4hnpbundjc5qy/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg
             56c7cwco5s43zgulyileykhuir4csu/include -isystem /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.
             9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/op
             enblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx/include -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr/include -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gshazzppizsvonipx
             gg3jjafjxqyiguf/include -isystem /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfuxo
             unn3iskl3wtuk4lipoqo/include -march=skylake-avx512 -mtune=skylake-
             avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_86   
             -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-constexpr
              -lgfortran  -fPIC -fpermissive --expt-extended-lambda --expt-rela
             xed-constexpr -lgfortran -fPIC -lmpi -march=skylake-avx512 -mtune=
             skylake-avx512 -extended-lambda -Wext-lambda-captures-this -arch=s
             m_86 -MD -MT apps/esp/CMakeFiles/PythonPlatoESP.dir/PlatoESPPython
             Module.cpp.o -MF CMakeFiles/PythonPlatoESP.dir/PlatoESPPythonModul
             e.cpp.o.d -o CMakeFiles/PythonPlatoESP.dir/PlatoESPPythonModule.cp
             p.o -c /projects/NT_Morph/engine/apps/esp/PlatoESPPythonModule.cpp
     1106    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             lq7hbjr'
  >> 1107    make[1]: *** [CMakeFiles/Makefile2:1635: base/src/input_generator/
             unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/all] Error 2
     1108    [ 38%] Building CXX object apps/services/CMakeFiles/PlatoMain.dir/
             PlatoApp.cpp.o
     1109    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services && 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpic+
             + -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBU
             ILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DE
             SP_ENABLED -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             esp-121Lin-7cu46slyyykaoqdv2ltrmhlppqggheab/include -I/projects/NT
             _Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlf
             omsmbzcuph/include -I/projects/NT_Morph/engine/base/src/dakota -I/
             projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Morph/eng
             ine/base/src/optimize -I/projects/NT_Morph/engine/base/src/operati
             ons -I/projects/NT_Morph/engine/base/src/tools -I/projects/NT_Morp
             h/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src/model
             s -I/projects/NT_Morph/engine/base/src/data_layer -I/projects/NT_M
             orph/engine/base/src/input_generator -I/projects/NT_Morph/engine/b
             ase/src/Filters -I/projects/NT_Morph/engine/base/src/interface -I/
             projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/NT_Morp
             h/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I/proje
             cts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I/proje
             cts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedSupport
             Function -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/base/src
             /PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/base/s
             rc/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine/base/
             src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/
             engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/project
             s/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/se
             rvices/unittest -I/projects/NT_Morph/engine/base/src/prune/main -I
             /projects/NT_Morph/engine/base/src/support_structure/main -I/proje
             cts/NT_Morph/engine/base/src/DecomposeMesh -I/projects/NT_Morph/en
             gine/apps/services -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5
             yhklfrywg6gexnr7or2w/include -isystem /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-caj
             yg6wkg35y5wvnbqa4hnpbundjc5qy/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
             4.0-vg56c7cwco5s43zgulyileykhuir4csu/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hw
             loc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx/include -isys
             tem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/parmetis-4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75
             r/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhy
             oqwg/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gshazzppizs
             vonipxgg3jjafjxqyiguf/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-5m3glm
             sjfuxounn3iskl3wtuk4lipoqo/include -march=skylake-avx512 -mtune=sk
             ylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm
             _86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-con
             stexpr -lgfortran  -fPIC -fpermissive --expt-extended-lambda --exp
             t-relaxed-constexpr -lgfortran -march=skylake-avx512 -mtune=skylak
             e-avx512 -extended-lambda -Wext-lambda-captures-this -arch=sm_86 -
             MD -MT apps/services/CMakeFiles/PlatoMain.dir/PlatoApp.cpp.o -MF C
             MakeFiles/PlatoMain.dir/PlatoApp.cpp.o.d -o CMakeFiles/PlatoMain.d
             ir/PlatoApp.cpp.o -c /projects/NT_Morph/engine/apps/services/Plato
             App.cpp
     1110    /projects/NT_Morph/engine/base/src/optimize/IpoptMMASubproblemSolv
             er.hpp(433): warning #550-D: variable "tStatus" was set but never 
             used
     1111              detected during:
     1112                instantiation of "Plato::IpoptMMASubproblemSolver<Scal
             arType, OrdinalType>::IpoptMMASubproblemSolver(std::shared_ptr<Pla
             to::MethodMovingAsymptotesCriterion<ScalarType, OrdinalType>> &, s
             td::vector<std::shared_ptr<Plato::MethodMovingAsymptotesCriterion<
             ScalarType, OrdinalType>>, std::allocator<std::shared_ptr<Plato::M
             ethodMovingAsymptotesCriterion<ScalarType, OrdinalType>>>> &, cons
             t std::shared_ptr<Plato::DataFactory<ScalarType, OrdinalType>> &) 
             [with ScalarType=double, OrdinalType=size_t]"
     1113    /usr/include/c++/11/ext/new_allocator.h(162): here

     ...

     1318    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/uni
             ttest && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/
             bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO
             _LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_
             PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DE
             PENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyyk
             aoqdv2ltrmhlppqggheab/include -I/projects/NT_Morph/engine/apps -I/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/include -I/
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
             c-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbu
             ndjc5qy/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46e
             dljo6kliobtxu/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in
             25txp7h6lv5u5nasawxkzgx/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3n
             kh425fvltbinf6bhydkekiu73bzpr/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-
             4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26
             qubdkusfp/include -march=skylake-avx512 -mtune=skylake-avx512  -ex
             tended-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fper
             missive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran
               -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-constex
             pr -lgfortran -march=skylake-avx512 -mtune=skylake-avx512 -extende
             d-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT apps/servi
             ces/unittest/CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_Uncerta
             inMaterial.cpp.o -MF CMakeFiles/PlatoMainUnitTester.dir/Plato_Test
             _UncertainMaterial.cpp.o.d -o CMakeFiles/PlatoMainUnitTester.dir/P
             lato_Test_UncertainMaterial.cpp.o -c /projects/NT_Morph/engine/app
             s/services/unittest/Plato_Test_UncertainMaterial.cpp
     1319    [ 46%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/Plato_Test_Srom.cpp.o
     1320    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/uni
             ttest && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/
             bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO
             _LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_
             PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DE
             PENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyyk
             aoqdv2ltrmhlppqggheab/include -I/projects/NT_Morph/engine/apps -I/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/include -I/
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
             c-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbu
             ndjc5qy/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46e
             dljo6kliobtxu/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in
             25txp7h6lv5u5nasawxkzgx/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3n
             kh425fvltbinf6bhydkekiu73bzpr/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-
             4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26
             qubdkusfp/include -march=skylake-avx512 -mtune=skylake-avx512  -ex
             tended-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fper
             missive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran
               -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-constex
             pr -lgfortran -march=skylake-avx512 -mtune=skylake-avx512 -extende
             d-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT apps/servi
             ces/unittest/CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_Srom.cp
             p.o -MF CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_Srom.cpp.o.d
              -o CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_Srom.cpp.o -c /p
             rojects/NT_Morph/engine/apps/services/unittest/Plato_Test_Srom.cpp
     1321    [ 47%] Linking CXX executable PlatoMain
     1322    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services && 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake 
             -E cmake_link_script CMakeFiles/PlatoMain.dir/link.txt --verbose=1
     1323    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt-
             extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fpermi
             ssive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -
             DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 -ar
             ch=sm_86 CMakeFiles/PlatoMain.dir/Plato_Main.cpp.o CMakeFiles/Plat
             oMain.dir/PlatoApp.cpp.o -o PlatoMain  -Wl,-rpath,/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-
             3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/lib:/projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0
             -vg56c7cwco5s43zgulyileykhuir4csu/lib:/projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7
             w425vpxqi5yhklfrywg6gexnr7or2w/lib:/projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfu
             xounn3iskl3wtuk4lipoqo/lib:/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5w
             vnbqa4hnpbundjc5qy/lib:/projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-gshazzppiz
             svonipxgg3jjafjxqyiguf/lib:/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jmhd6xudmqvwul
             rywl6bdjp4la2td75r/lib:/projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3nkh425fvltbinf6bhyd
             kekiu73bzpr/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqw
             g/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in25txp7h6lv5u5nasawxkzgx/l
             ib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliobtxu/lib:::::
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
             :::: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/lib/l
             ibipopt.so ../../base/src/tools/libPlatoParser.a ../../base/src/to
             ols/libPlatoExceptions.a ../../base/src/tools/libPlatoConsole.a ..
             /../base/src/analyze/libPlatoAnalyze.a ../../base/src/data_layer/l
             ibPlatoDataLayer.a ../../base/src/Filters/libPlatoFilters.a ../../
             base/src/interface/libPlatoInterface.a ../../base/src/models/libPl
             atoPenaltyModels.a ../../base/src/optimize/libPlatoOptimizer.a ../
             ../base/src/proxy/libPlatoProxy.a ../../base/src/PlatoSubproblemLi
             brary/Agent/libPlatoPSLAgent.a ../../base/src/PlatoSubproblemLibra
             ryInterface/libPlatoPlatoKernelLibraryInterface.a ../../base/src/P
             latoSubproblemLibrary/SpatialSearching/libPlatoPSLSpatialSearching
             .a ../../base/src/PlatoSubproblemLibrary/AbstractInterface/libPlat
             oPSLAbstractInterface.a ../../base/src/PlatoSubproblemLibrary/Boun
             dedSupportFunction/libPlatoPSLBoundedSupportFunction.a ../../base/
             src/PlatoSubproblemLibrary/DiscreteGlobalOptimization/libPlatoPSLD
             iscreteGlobalOptimization.a ../../base/src/PlatoSubproblemLibrary/
             Example/libPlatoPSLExample.a ../../base/src/PlatoSubproblemLibrary
             /Filter/libPlatoPSLFilter.a ../../base/src/PlatoSubproblemLibrary/
             Geometry/libPlatoPSLGeometry.a ../../base/src/PlatoSubproblemLibra
             ry/Helper/libPlatoPSLHelper.a ../../base/src/PlatoSubproblemLibrar
             y/ParameterData/libPlatoPSLParameterData.a ../../base/src/operatio
             ns/libPlatoOperations.a ../../base/src/operations/libPlatoOperatio
             ns.a ../../base/src/prune/main/libPrune.a ../../base/src/geometry/
             ESP/libPlatoGeometryESP.a ../../base/src/geometry/ESP/libPlatoGeom
             etryESP.a ../../base/src/support_structure/main/libSupportStructur
             eLib.a ../../base/src/DecomposeMesh/libPlatoDecomposeMesh.a ../../
             base/src/DecomposeMesh/libPlatoDecomposeMesh.a /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.1
             4.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/lib/libipopt.so ../../base/sr
             c/tools/libPlatoParser.a ../../base/src/tools/libPlatoExceptions.a
              ../../base/src/tools/libPlatoConsole.a ../../base/src/analyze/lib
             PlatoAnalyze.a ../../base/src/data_layer/libPlatoDataLayer.a ../..
             /base/src/Filters/libPlatoFilters.a ../../base/src/interface/libPl
             atoInterface.a ../../base/src/models/libPlatoPenaltyModels.a ../..
             /base/src/optimize/libPlatoOptimizer.a ../../base/src/proxy/libPla
             toProxy.a ../../base/src/PlatoSubproblemLibrary/Agent/libPlatoPSLA
             gent.a ../../base/src/PlatoSubproblemLibraryInterface/libPlatoPlat
             oKernelLibraryInterface.a ../../base/src/PlatoSubproblemLibrary/Sp
             atialSearching/libPlatoPSLSpatialSearching.a ../../base/src/PlatoS
             ubproblemLibrary/AbstractInterface/libPlatoPSLAbstractInterface.a 
             ../../base/src/PlatoSubproblemLibrary/BoundedSupportFunction/libPl
             atoPSLBoundedSupportFunction.a ../../base/src/PlatoSubproblemLibra
             ry/DiscreteGlobalOptimization/libPlatoPSLDiscreteGlobalOptimizatio
             n.a ../../base/src/PlatoSubproblemLibrary/Example/libPlatoPSLExamp
             le.a ../../base/src/PlatoSubproblemLibrary/Filter/libPlatoPSLFilte
             r.a ../../base/src/PlatoSubproblemLibrary/Geometry/libPlatoPSLGeom
             etry.a ../../base/src/PlatoSubproblemLibrary/Helper/libPlatoPSLHel
             per.a ../../base/src/PlatoSubproblemLibrary/ParameterData/libPlato
             PSLParameterData.a ../../base/src/operations/libPlatoOperations.a 
             ../../base/src/operations/libPlatoOperations.a ../../base/src/prun
             e/main/libPrune.a ../../base/src/geometry/ESP/libPlatoGeometryESP.
             a ../../base/src/geometry/ESP/libPlatoGeometryESP.a ../../base/src
             /support_structure/main/libSupportStructureLib.a ../../base/src/De
             composeMesh/libPlatoDecomposeMesh.a ../../base/src/DecomposeMesh/l
             ibPlatoDecomposeMesh.a ../../base/src/Filters/libPlatoFilters.a ..
             /../base/src/data_layer/libPlatoDataLayer.a ../../base/src/tools/l
             ibPlatoParser.a ../../base/src/tools/libPlatoExceptions.a ../../ba
             se/src/tools/libPlatoConsole.a /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sfgzfuwsblhr
             ajtuqngjlfomsmbzcuph/lib/libipopt.so ../../base/src/analyze/libPla
             toAnalyze.a libPlatoApp.a /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgu
             lyileykhuir4csu/lib/libboost_serialization.so.1.84.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libmuelu-adapter
             s.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or
             2w/lib/libmuelu.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhkl
             frywg6gexnr7or2w/lib/libpercept.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_emend.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_bala
             nce_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6ge
             xnr7or2w/lib/libstk_tools_lib.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7
             w425vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_transfer_utils_lib.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/
             libstk_io_util.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklf
             rywg6gexnr7or2w/lib/libstk_io.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7
             w425vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_mesh_base.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_tr
             ansfer.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gex
             nr7or2w/lib/libstk_search.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425
             vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_topology.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_expreva
             l.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or
             2w/lib/libstk_math.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5y
             hklfrywg6gexnr7or2w/lib/libstk_coupling.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_util_command_l
             ine.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7
             or2w/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425
             vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_util_registry.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_ut
             il_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gex
             nr7or2w/lib/libstk_util_parallel.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libstk_util_util.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libint
             repid2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gex
             nr7or2w/lib/libintrepid.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vp
             xqi5yhklfrywg6gexnr7or2w/lib/libifpack2.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libanasazitpetra.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib
             /libModeLaplace.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhkl
             frywg6gexnr7or2w/lib/libanasaziepetra.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libanasazi.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libmapv
             arlib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexn
             r7or2w/lib/libsuplib_cpp.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425v
             pxqi5yhklfrywg6gexnr7or2w/lib/libsuplib_c.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libsuplib.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libs
             upes.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr
             7or2w/lib/libaprepro_lib.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425v
             pxqi5yhklfrywg6gexnr7or2w/lib/libchaco.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libio_info_lib.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/li
             bIonit.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gex
             nr7or2w/lib/libIotr.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5
             yhklfrywg6gexnr7or2w/lib/libIohb.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libIogs.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libIotm.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/li
             bIogn.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexn
             r7or2w/lib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5y
             hklfrywg6gexnr7or2w/lib/libIonull.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libIocgns.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libIopg.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib
             /libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg
             6gexnr7or2w/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vp
             xqi5yhklfrywg6gexnr7or2w/lib/libIoss.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-
             5m3glmsjfuxounn3iskl3wtuk4lipoqo/lib/libcgns.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libnemesis.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libex
             oIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg
             6gexnr7or2w/lib/libexodus_for.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7
             w425vpxqi5yhklfrywg6gexnr7or2w/lib/libexodus.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/net
             cdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbundjc5qy/lib/libnetcdf.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf/lib/
             libpnetcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexn
             r7or2w/lib/libamesos2.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxq
             i5yhklfrywg6gexnr7or2w/lib/libtacho.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libbelosxpetra.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libbe
             lostpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6
             gexnr7or2w/lib/libbelosepetra.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7
             w425vpxqi5yhklfrywg6gexnr7or2w/lib/libbelos.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libml.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libifp
             ack.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7
             or2w/lib/libzoltan2.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5
             yhklfrywg6gexnr7or2w/lib/libpamgen_extras.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libpamgen.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/liba
             mesos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexn
             r7or2w/lib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w4
             25vpxqi5yhklfrywg6gexnr7or2w/lib/libgaleri-epetra.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libaztecoo.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w
             /lib/libxpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5y
             hklfrywg6gexnr7or2w/lib/libxpetra.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libtrilinosss.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libtpetr
             aext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr
             7or2w/lib/libtpetrainout.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425v
             pxqi5yhklfrywg6gexnr7or2w/lib/libtpetra.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libtpetraclassic.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib
             /libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-4gbya5a4smr5cscmdtgm5
             txkmhqquran/lib64/libcusolver.so /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425v
             pxqi5yhklfrywg6gexnr7or2w/lib/libepetraext.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libtriutils.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/l
             ibshards.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6g
             exnr7or2w/lib/libzoltan.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jmhd6xudm
             qvwulrywl6bdjp4la2td75r/lib/libparmetis.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w
             3nkh425fvltbinf6bhydkekiu73bzpr/lib/libmetis.so -lm /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib
             -1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/lib/libz.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libepetra.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libm
             initensor.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6
             gexnr7or2w/lib/libsacado.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425v
             pxqi5yhklfrywg6gexnr7or2w/lib/libkokkoskernels.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m
             etis-5.1.0-w3nkh425fvltbinf6bhydkekiu73bzpr/lib/libmetis.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libteucho
             skokkoscomm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfryw
             g6gexnr7or2w/lib/libteuchoskokkoscompat.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libteuchosremainder.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/
             lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in
             25txp7h6lv5u5nasawxkzgx/lib/libopenblas.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.
             26-vfpwnl7in25txp7h6lv5u5nasawxkzgx/lib/libopenblas.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libteuchoscomm
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2
             w/lib/libteuchosparameterlist.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7
             w425vpxqi5yhklfrywg6gexnr7or2w/lib/libteuchosparser.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libteucho
             score.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4
             csu/lib/libboost_filesystem-mt.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwc
             o5s43zgulyileykhuir4csu/lib/libboost_filesystem.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_graph-mt.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboo
             st_graph.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4cs
             u/lib/libboost_math_tr1.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zg
             ulyileykhuir4csu/lib/libboost_math_tr1f-mt.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84
             .0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_tr1f.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_m
             ath_tr1-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4
             csu/lib/libboost_math_c99.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43
             zgulyileykhuir4csu/lib/libboost_math_c99f-mt.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_tr1l.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost
             _math_c99l.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4
             csu/lib/libboost_math_c99f.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s4
             3zgulyileykhuir4csu/lib/libboost_math_c99-mt.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_tr1l-mt.so
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libbo
             ost_math_c99l-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyiley
             khuir4csu/lib/libboost_program_options.so /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-v
             g56c7cwco5s43zgulyileykhuir4csu/lib/libboost_program_options-mt.so
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libbo
             ost_regex.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4c
             su/lib/libboost_regex-mt.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43z
             gulyileykhuir4csu/lib/libboost_wserialization.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
             .84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_serialization.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/lib
             boost_serialization-mt.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgu
             lyileykhuir4csu/lib/libboost_wserialization-mt.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
             1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_stacktrace_ba
             sic.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib
             /libboost_stacktrace_addr2line-mt.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7
             cwco5s43zgulyileykhuir4csu/lib/libboost_stacktrace_basic-mt.so /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_
             stacktrace_noop.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileyk
             huir4csu/lib/libboost_stacktrace_noop-mt.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0
             -vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_stacktrace_backtrac
             e-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/li
             b/libboost_stacktrace_addr2line.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cw
             co5s43zgulyileykhuir4csu/lib/libboost_stacktrace_backtrace.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_s
             ystem-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4cs
             u/lib/libboost_system.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhk
             lfrywg6gexnr7or2w/lib/libkokkossimd.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/libkokkosalgorithms.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/lib/
             libkokkoscontainers.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t7w425vpxqi5
             yhklfrywg6gexnr7or2w/lib/libkokkoscore.so.15.0 /usr/lib/x86_64-lin
             ux-gnu/libdl.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46edljo6kliob
             txu/lib/libhwloc.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-4gbya5a4smr5cscmdtgm5txk
             mhqquran/lib64/libcublas.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-4gbya5a4smr5cscm
             dtgm5txkmhqquran/lib64/libcublasLt.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-4gbya5
             a4smr5cscmdtgm5txkmhqquran/lib64/libculibos.a /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.
             0-4gbya5a4smr5cscmdtgm5txkmhqquran/lib64/libcufft.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cud
             a-11.8.0-4gbya5a4smr5cscmdtgm5txkmhqquran/lib64/libcudart.so
  >> 1324    /projects/NT_Morph/engine/base/src/input_generator/XMLGeneratorDat
             aStruct.hpp(700): error: the object has type qualifiers that are n
             ot compatible with the member function "XMLGen::InputData::block"
     1325                object type is: const XMLGen::InputData
     1326    
     1327    [ 47%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/Plato_Test_LocalStatisticsOperations.cpp.o
     1328    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/uni
             ttest && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/
             bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO
             _LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_
             PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DE
             PENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyyk
             aoqdv2ltrmhlppqggheab/include -I/projects/NT_Morph/engine/apps -I/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/include -I/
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
             c-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbu
             ndjc5qy/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46e
             dljo6kliobtxu/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in
             25txp7h6lv5u5nasawxkzgx/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3n
             kh425fvltbinf6bhydkekiu73bzpr/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-
             4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26
             qubdkusfp/include -march=skylake-avx512 -mtune=skylake-avx512  -ex
             tended-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fper
             missive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran
               -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-constex
             pr -lgfortran -march=skylake-avx512 -mtune=skylake-avx512 -extende
             d-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT apps/servi
             ces/unittest/CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_LocalSt
             atisticsOperations.cpp.o -MF CMakeFiles/PlatoMainUnitTester.dir/Pl
             ato_Test_LocalStatisticsOperations.cpp.o.d -o CMakeFiles/PlatoMain
             UnitTester.dir/Plato_Test_LocalStatisticsOperations.cpp.o -c /proj
             ects/NT_Morph/engine/apps/services/unittest/Plato_Test_LocalStatis
             ticsOperations.cpp
     1329    [ 47%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/Plato_Test_MethodMovingAsymptotes.cpp.o
     1330    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/uni
             ttest && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/
             bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO
             _LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_
             PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DE
             PENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyyk
             aoqdv2ltrmhlppqggheab/include -I/projects/NT_Morph/engine/apps -I/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/include -I/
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
             c-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbu
             ndjc5qy/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46e
             dljo6kliobtxu/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in
             25txp7h6lv5u5nasawxkzgx/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3n
             kh425fvltbinf6bhydkekiu73bzpr/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-
             4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26
             qubdkusfp/include -march=skylake-avx512 -mtune=skylake-avx512  -ex
             tended-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fper
             missive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran
               -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-constex
             pr -lgfortran -march=skylake-avx512 -mtune=skylake-avx512 -extende
             d-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT apps/servi
             ces/unittest/CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_MethodM
             ovingAsymptotes.cpp.o -MF CMakeFiles/PlatoMainUnitTester.dir/Plato
             _Test_MethodMovingAsymptotes.cpp.o.d -o CMakeFiles/PlatoMainUnitTe
             ster.dir/Plato_Test_MethodMovingAsymptotes.cpp.o -c /projects/NT_M
             orph/engine/apps/services/unittest/Plato_Test_MethodMovingAsymptot
             es.cpp

     ...

     1334    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/uni
             ttest && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/
             bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO
             _LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_
             PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DE
             PENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyyk
             aoqdv2ltrmhlppqggheab/include -I/projects/NT_Morph/engine/apps -I/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/include -I/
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
             c-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbu
             ndjc5qy/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46e
             dljo6kliobtxu/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in
             25txp7h6lv5u5nasawxkzgx/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3n
             kh425fvltbinf6bhydkekiu73bzpr/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-
             4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26
             qubdkusfp/include -march=skylake-avx512 -mtune=skylake-avx512  -ex
             tended-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fper
             missive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran
               -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-constex
             pr -lgfortran -march=skylake-avx512 -mtune=skylake-avx512 -extende
             d-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT apps/servi
             ces/unittest/CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_FreeFun
             ctions.cpp.o -MF CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_Fre
             eFunctions.cpp.o.d -o CMakeFiles/PlatoMainUnitTester.dir/Plato_Tes
             t_FreeFunctions.cpp.o -c /projects/NT_Morph/engine/apps/services/u
             nittest/Plato_Test_FreeFunctions.cpp
     1335    [ 48%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/PSL_Test_Triangle.cpp.o
     1336    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/uni
             ttest && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/
             bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO
             _LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_
             PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DE
             PENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyyk
             aoqdv2ltrmhlppqggheab/include -I/projects/NT_Morph/engine/apps -I/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/include -I/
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
             c-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbu
             ndjc5qy/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46e
             dljo6kliobtxu/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in
             25txp7h6lv5u5nasawxkzgx/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3n
             kh425fvltbinf6bhydkekiu73bzpr/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-
             4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26
             qubdkusfp/include -march=skylake-avx512 -mtune=skylake-avx512  -ex
             tended-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fper
             missive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran
               -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-constex
             pr -lgfortran -march=skylake-avx512 -mtune=skylake-avx512 -extende
             d-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT apps/servi
             ces/unittest/CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Triangle.
             cpp.o -MF CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Triangle.cpp
             .o.d -o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Triangle.cpp.o
              -c /projects/NT_Morph/engine/apps/services/unittest/PSL_Test_Tria
             ngle.cpp
     1337    1 error detected in the compilation of "/projects/NT_Morph/engine/
             apps/services/unittest/Plato_Test_UncertainLoadGeneratorXML.cpp".
     1338    [ 48%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/PSL_Test_OverhangFilter.cpp.o
     1339    cd /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/uni
             ttest && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/
             bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO
             _LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_
             PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DE
             PENDENCE -DNDEBUG -DSTK_ENABLED -I/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-7cu46slyyyk
             aoqdv2ltrmhlppqggheab/include -I/projects/NT_Morph/engine/apps -I/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/ipopt-3.14.5-sfgzfuwsblhrajtuqngjlfomsmbzcuph/include -I/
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
             c-11.4.0/trilinos-15.0.0-t7w425vpxqi5yhklfrywg6gexnr7or2w/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cajyg6wkg35y5wvnbqa4hnpbu
             ndjc5qy/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mfrfqfgzgr5b7pwm46e
             dljo6kliobtxu/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-vfpwnl7in
             25txp7h6lv5u5nasawxkzgx/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-w3n
             kh425fvltbinf6bhydkekiu73bzpr/include -isystem /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-
             4.0.3-jmhd6xudmqvwulrywl6bdjp4la2td75r/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/include -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/parallel-netcdf-1.12.3-gshazzppizsvonipxgg3jjafjxqyiguf/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/cgns-4.4.0-5m3glmsjfuxounn3iskl3wtuk4lipoqo/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/googletest-1.12.1-ylbdhogc7ccttyqsuqzgb26
             qubdkusfp/include -march=skylake-avx512 -mtune=skylake-avx512  -ex
             tended-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fper
             missive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran
               -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-constex
             pr -lgfortran -march=skylake-avx512 -mtune=skylake-avx512 -extende
             d-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT apps/servi
             ces/unittest/CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_OverhangF
             ilter.cpp.o -MF CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Overha
             ngFilter.cpp.o.d -o CMakeFiles/PlatoMainUnitTester.dir/PSL_Test_Ov
             erhangFilter.cpp.o -c /projects/NT_Morph/engine/apps/services/unit
             test/PSL_Test_OverhangFilter.cpp
  >> 1340    make[2]: *** [apps/services/unittest/CMakeFiles/PlatoMainUnitTeste
             r.dir/build.make:457: apps/services/unittest/CMakeFiles/PlatoMainU
             nitTester.dir/Plato_Test_UncertainLoadGeneratorXML.cpp.o] Error 1
     1341    make[2]: *** Waiting for unfinished jobs....
     1342    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             lq7hbjr'
     1343    [ 48%] Built target PlatoMain
     1344    /projects/NT_Morph/engine/base/src/optimize/IpoptMMASubproblemSolv
             er.hpp(433): warning #550-D: variable "tStatus" was set but never 
             used
     1345              detected during:
     1346                instantiation of "Plato::IpoptMMASubproblemSolver<Scal
             arType, OrdinalType>::IpoptMMASubproblemSolver(std::shared_ptr<Pla
             to::MethodMovingAsymptotesCriterion<ScalarType, OrdinalType>> &, s
             td::vector<std::shared_ptr<Plato::MethodMovingAsymptotesCriterion<
             ScalarType, OrdinalType>>, std::allocator<std::shared_ptr<Plato::M
             ethodMovingAsymptotesCriterion<ScalarType, OrdinalType>>>> &, cons
             t std::shared_ptr<Plato::DataFactory<ScalarType, OrdinalType>> &) 
             [with ScalarType=double, OrdinalType=size_t]"

     ...

     1390                instantiation of "void Plato::MethodMovingAsymptotes<S
             calarType, OrdinalType>::solve() [with ScalarType=double, OrdinalT
             ype=size_t]"
     1391    /projects/NT_Morph/engine/base/src/optimize/Plato_MethodMovingAsym
             ptotesInterface.hpp(148): here
     1392                instantiation of "void Plato::solve_mma(const std::sha
             red_ptr<Plato::Criterion<ScalarType, OrdinalType>> &, const std::s
             hared_ptr<Plato::CriterionList<ScalarType, OrdinalType>> &, const 
             Plato::AlgorithmInputsMMA<ScalarType, OrdinalType> &, Plato::Algor
             ithmOutputsMMA<ScalarType, OrdinalType> &) [with ScalarType=double
             , OrdinalType=size_t]"
     1393    /projects/NT_Morph/engine/apps/services/unittest/Plato_Test_Method
             MovingAsymptotes.cpp(766): here
     1394    
     1395    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             lq7hbjr'
  >> 1396    make[1]: *** [CMakeFiles/Makefile2:2394: apps/services/unittest/CM
             akeFiles/PlatoMainUnitTester.dir/all] Error 2
     1397    make[1]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             lq7hbjr'
  >> 1398    make: *** [Makefile:149: all] Error 2
     1399    ==> platoengine: Executing phase: 'install'
     1400    ==> [2024-03-06-03:09:02.498912] 'make' '-j16' 'install'
     1401    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake 
             -S/projects/NT_Morph/engine -B/projects/NT_Morph/engine/spack-buil
             d-5ec7kp7 --check-build-system CMakeFiles/Makefile.cmake 0
     1402    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake 
             -E cmake_progress_start /projects/NT_Morph/engine/spack-build-5ec7
             kp7/CMakeFiles /projects/NT_Morph/engine/spack-build-5ec7kp7//CMak
             eFiles/progress.marks
     1403    make  -f CMakeFiles/Makefile2 all
     1404    make[1]: Entering directory '/projects/NT_Morph/engine/spack-build
             -5ec7kp7'

See build log for details:
  /projects/NT_Morph/engine/spack-build-out.txt

==> Warning: Skipping build of platoanalyze-develop-gblczinbrr4fdjdoeracgncnplm43doo since platoengine-develop-lq7hbjrw75vucjad6qmcpdrob62ayrfs failed
==> Warning: Skipping build of morphormtests-main-cg7zosjs2wx3nbikkbrixcz47lrbgp4k since platoanalyze-develop-gblczinbrr4fdjdoeracgncnplm43doo failed
==> Error: morphormtests-main-cg7zosjs2wx3nbikkbrixcz47lrbgp4k: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-lq7hbjr

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-lq7hbjr
Test project /projects/NT_Morph/engine/spack-build-lq7hbjr
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.19 sec
    Start 2: PlatoXMLGenerator_UnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
Unable to find executable: /projects/NT_Morph/engine/spack-build-lq7hbjr/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....***Not Run   0.00 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.27 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
Could not find executable /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/PlatoMainUnitTester
Looked in the following places:
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Development/PlatoMainUnitTester
/projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/Development/PlatoMainUnitTester
Unable to find executable: /projects/NT_Morph/engine/spack-build-lq7hbjr/apps/services/unittest/PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............***Not Run   0.00 sec

60% tests passed, 2 tests failed out of 5

Label Time Summary:
large    =   0.00 sec*proc (1 test)
small    =   0.47 sec*proc (4 tests)

Total Test time (real) =   0.48 sec

The following tests FAILED:
	  2 - PlatoXMLGenerator_UnitTester (Not Run)
	  5 - PlatoMainUnitTester (Not Run)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-lq7hbjr/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/spack-build-cg7zosj

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-cg7zosj
Failed to change working directory to "/projects/NT_Morph/morphormtests/spack-build-cg7zosj" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/spack-build-cg7zosj/Testing/Temporary/LastTest.log': No such file or directory
