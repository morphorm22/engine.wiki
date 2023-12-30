Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Updating files:  90% (1204/1327)Updating files:  91% (1208/1327)Updating files:  92% (1221/1327)Updating files:  93% (1235/1327)Updating files:  94% (1248/1327)Updating files:  95% (1261/1327)Updating files:  96% (1274/1327)Updating files:  97% (1288/1327)Updating files:  98% (1301/1327)Updating files:  99% (1314/1327)Updating files: 100% (1327/1327)Updating files: 100% (1327/1327), done.
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  88% (536/605)Updating files:  89% (539/605)Updating files:  90% (545/605)Updating files:  91% (551/605)Updating files:  92% (557/605)Updating files:  93% (563/605)Updating files:  94% (569/605)Updating files:  95% (575/605)Updating files:  96% (581/605)Updating files:  97% (587/605)Updating files:  98% (593/605)Updating files:  99% (599/605)Updating files: 100% (605/605)Updating files: 100% (605/605), done.
Cloning into 'moris'...
==> Created environment in /projects/NT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/NT_Morph
==> Removing cached information on repositories
==> Error: No compilers match spec gcc@9.5.0
==> gcc@11.4.0 has been removed
==> Error: No compilers match spec clang@14.0.0
==> Added repo with namespace 'plato'.
/projects/NT_Morph/nightly/engine.wiki /projects/NT_Morph
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
   9703aec..41932e6  master     -> origin/master
Updating 9703aec..41932e6
Fast-forward
 Details/wsl2_nightly_test.md | 993 ++-----------------------------------------
 wsl2morphormtests.md         |   1 +
 2 files changed, 42 insertions(+), 952 deletions(-)
 create mode 100644 wsl2morphormtests.md
Switched to a new branch 'working'
/projects/NT_Morph
==> Adding morphormtests@main ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
 -   pdgcmcl  morphormtests@main%gcc@12.3.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   kw6dvez      ^cmake@3.27.9%gcc@12.3.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   ndpid6w          ^curl@8.4.0%gcc@12.3.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   cra5cfc              ^nghttp2@1.57.0%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iaibfan              ^openssl@3.1.3%gcc@12.3.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   577jrhn                  ^ca-certificates-mozilla@2023-05-30%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tqqhncy          ^ncurses@6.4%gcc@12.3.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zv7dphq          ^zlib-ng@2.1.5%gcc@12.3.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2bbisvx      ^esp@121Lin%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   yfvpcoj          ^python@3.11.6%gcc@12.3.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   qjyv5lu              ^bzip2@1.0.8%gcc@12.3.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3inzsp3                  ^diffutils@3.9%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ak4xgnr              ^expat@2.5.0%gcc@12.3.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7rluwut                  ^libbsd@0.11.7%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hbdwwa2                      ^libmd@1.0.4%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pj3euxh              ^gdbm@1.23%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vlu67ct              ^gettext@0.22.4%gcc@12.3.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5eqg2uk                  ^libiconv@1.17%gcc@12.3.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   mzz7xkk                  ^libxml2@2.10.3%gcc@12.3.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   yqp7s6y                  ^tar@1.34%gcc@12.3.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   aekzyhh                      ^pigz@2.7%gcc@12.3.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   olkg6nf              ^libffi@3.4.4%gcc@12.3.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
 -   ohusv66              ^libxcrypt@4.4.35%gcc@12.3.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   z43jy3x              ^readline@8.2%gcc@12.3.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   hh74wtm              ^sqlite@3.43.2%gcc@12.3.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   42idvzx              ^util-linux-uuid@2.38.1%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   p4n3eyb              ^xz@5.4.1%gcc@12.3.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   j7nhk3b      ^gcc-runtime@12.3.0%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   dbftlqg      ^gmake@4.4.1%gcc@12.3.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   76zr4o4      ^hdf5@1.12.2%gcc@12.3.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   usjaxbe          ^openmpi@4.1.3%gcc@12.3.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   34qhsex              ^hwloc@2.9.1%gcc@12.3.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   to7tc2q                  ^libpciaccess@0.17%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   swss4lt                      ^util-macros@1.19.3%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7gpjzvb              ^libevent@2.1.12%gcc@12.3.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lpa6ona                  ^autoconf@2.72%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jdy7ng7                  ^automake@1.16.5%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   54joiz5                  ^libtool@2.4.7%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ggkcpid              ^numactl@2.0.14%gcc@12.3.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   fnj2z5m                  ^m4@1.4.19%gcc@12.3.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   lidz3md                      ^libsigsegv@2.14%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gyp5wlj              ^openssh@9.5p1%gcc@12.3.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qds3gpy                  ^krb5@1.20.1%gcc@12.3.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lyflmk7                      ^bison@3.8.2%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fxsf47p                      ^findutils@4.9.0%gcc@12.3.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   gzsmfoa                  ^libedit@3.1-20210216%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rhqnotl              ^perl@5.38.0%gcc@12.3.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   3ba5wdp                  ^berkeley-db@18.1.40%gcc@12.3.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   jmdek6j              ^pmix@4.2.2%gcc@12.3.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dwbj7y7          ^pkgconf@1.9.5%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   p2pmh4r      ^platoanalyze@develop%gcc@12.3.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   t2ovlbz          ^arborx@v1.1%gcc@12.3.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   666vcln          ^netlib-lapack@3.11.0%gcc@12.3.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ju37avk          ^trilinos@14.0.0%gcc@12.3.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   ppzlvza              ^cgns@4.4.0%gcc@12.3.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   566ueio              ^matio@1.5.17%gcc@12.3.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gmrwn4f              ^metis@5.1.0%gcc@12.3.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   qm2ypjx              ^netcdf-c@4.9.2%gcc@12.3.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   gt3jxyc                  ^c-blosc@1.21.5%gcc@12.3.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ssz27xv                      ^lz4@1.9.4%gcc@12.3.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   jjwx6gw                      ^snappy@1.1.10%gcc@12.3.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vzdazug                  ^libaec@1.0.6%gcc@12.3.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   diejg24                  ^zstd@1.5.5%gcc@12.3.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   uss52ue              ^openblas@0.3.25%gcc@12.3.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   orlghbs              ^parallel-netcdf@1.12.3%gcc@12.3.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fehl5dz              ^parmetis@4.0.3%gcc@12.3.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   snppc34              ^suite-sparse@5.13.0%gcc@12.3.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   oqqpkpr                  ^gmp@6.2.1%gcc@12.3.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   7qgd5iq                  ^mpfr@4.2.0%gcc@12.3.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   5oru4tt                      ^autoconf-archive@2023.02.20%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zedp4y2                      ^texinfo@7.0.3%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xw7d667              ^superlu-dist@8.2.1%gcc@12.3.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   hgupxhr              ^zlib@1.3%gcc@12.3.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   blxhph6      ^platoengine@develop%gcc@12.3.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   umkige4          ^boost@1.83.0%gcc@12.3.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   5lio76l          ^googletest@1.12.1%gcc@12.3.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   zcdfoa4          ^ipopt@3.14.5%gcc@12.3.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qmaq4bn              ^Tpmumps@3.0.4%gcc@12.3.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bxdcvxp          ^moris@main%gcc@12.3.0~debug+default~examples~gcmma~ipo~lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   mfon6pq              ^armadillo@9.800.3%gcc@12.3.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   h2wt7xn              ^arpack-ng@3.8.0%gcc@12.3.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   6bwqagu              ^eigen@3.4.0%gcc@12.3.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   eesxzjc              ^superlu@5.3.0%gcc@12.3.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   s24jdb2          ^nlopt@2.7.0%gcc@12.3.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ldw2dat              ^swig@4.1.1%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   unwpgj7                  ^pcre2@10.42%gcc@12.3.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iuybuxy          ^numdiff@5.9.0%gcc@12.3.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e5p57nh          ^py-numpy@1.26.2%gcc@12.3.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   7qr24kz              ^ninja@1.11.1%gcc@12.3.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6kuhkaq                  ^re2c@2.2%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   y6x3zwg              ^py-cython@3.0.4%gcc@12.3.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   g7qsgcu                  ^py-setuptools@68.0.0%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   e32qatj              ^py-pip@23.1.2%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   opvyevj              ^py-pyproject-metadata@0.7.1%gcc@12.3.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   642q3uq                  ^py-packaging@23.1%gcc@12.3.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   pwymwvx                      ^py-flit-core@3.9.0%gcc@12.3.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   i4e64xe              ^py-wheel@0.41.2%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob [1/68]
==> No binary for gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob
  Stage: 0.00s.  Install: 0.10s.  Post-install: 0.09s.  Total: 0.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob
==> Installing boost-1.83.0-umkige4amqitqqm5wk3ghm7bq3sdzxxm [2/68]
==> No binary for boost-1.83.0-umkige4amqitqqm5wk3ghm7bq3sdzxxm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-umkige4amqitqqm5wk3ghm7bq3sdzxxm
  Stage: 19.29s.  Install: 1m 20.33s.  Post-install: 1.81s.  Total: 1m 41.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/boost-1.83.0-umkige4amqitqqm5wk3ghm7bq3sdzxxm
==> Installing ca-certificates-mozilla-2023-05-30-577jrhnfw47kwhbo6onusywigumxydid [3/68]
==> No binary for ca-certificates-mozilla-2023-05-30-577jrhnfw47kwhbo6onusywigumxydid found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-577jrhnfw47kwhbo6onusywigumxydid
  Stage: 0.45s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ca-certificates-mozilla-2023-05-30-577jrhnfw47kwhbo6onusywigumxydid
==> Installing gmake-4.4.1-dbftlqgjbz7iblfmnumgj7egoxg6ushr [4/68]
==> No binary for gmake-4.4.1-dbftlqgjbz7iblfmnumgj7egoxg6ushr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-dbftlqgjbz7iblfmnumgj7egoxg6ushr
  Stage: 0.58s.  Install: 19.16s.  Post-install: 0.03s.  Total: 19.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmake-4.4.1-dbftlqgjbz7iblfmnumgj7egoxg6ushr
==> Installing autoconf-archive-2023.02.20-5oru4tto67td7zakt5tevl6lmjp6mcxl [5/68]
==> No binary for autoconf-archive-2023.02.20-5oru4tto67td7zakt5tevl6lmjp6mcxl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-5oru4tto67td7zakt5tevl6lmjp6mcxl
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 1.59s.  Build: 0.04s.  Install: 0.22s.  Post-install: 0.09s.  Total: 2.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/autoconf-archive-2023.02.20-5oru4tto67td7zakt5tevl6lmjp6mcxl
==> Installing lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3 [6/68]
==> No binary for lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3
  Stage: 0.36s.  Edit: 0.00s.  Build: 1.55s.  Install: 0.15s.  Post-install: 0.06s.  Total: 2.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3
==> Installing zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw [7/68]
==> No binary for zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw
  Stage: 0.45s.  Edit: 0.00s.  Build: 0.00s.  Install: 15.57s.  Post-install: 0.04s.  Total: 16.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw
==> Installing libsigsegv-2.14-lidz3mdbcwxwqcepd2vfphfimd4jnpjh [8/68]
==> No binary for libsigsegv-2.14-lidz3mdbcwxwqcepd2vfphfimd4jnpjh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-lidz3mdbcwxwqcepd2vfphfimd4jnpjh
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 8.10s.  Build: 0.90s.  Install: 0.23s.  Post-install: 0.04s.  Total: 9.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libsigsegv-2.14-lidz3mdbcwxwqcepd2vfphfimd4jnpjh
==> Installing findutils-4.9.0-fxsf47pcld3e2vorazdj7435nuubvqyf [9/68]
==> No binary for findutils-4.9.0-fxsf47pcld3e2vorazdj7435nuubvqyf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-fxsf47pcld3e2vorazdj7435nuubvqyf
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 1m 10.11s.  Build: 3.77s.  Install: 1.75s.  Post-install: 0.05s.  Total: 1m 16.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/findutils-4.9.0-fxsf47pcld3e2vorazdj7435nuubvqyf
==> Installing zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb [10/68]
==> No binary for zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb
  Stage: 0.49s.  Edit: 0.78s.  Build: 0.62s.  Install: 0.23s.  Post-install: 0.04s.  Total: 2.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb
==> Installing berkeley-db-18.1.40-3ba5wdp7t4w26p64qec6ircqtsd27zdp [11/68]
==> No binary for berkeley-db-18.1.40-3ba5wdp7t4w26p64qec6ircqtsd27zdp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-3ba5wdp7t4w26p64qec6ircqtsd27zdp
  Stage: 1.57s.  Autoreconf: 0.00s.  Configure: 23.97s.  Build: 6.65s.  Install: 0.87s.  Post-install: 0.05s.  Total: 33.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/berkeley-db-18.1.40-3ba5wdp7t4w26p64qec6ircqtsd27zdp
==> Installing zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo [12/68]
==> No binary for zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo
  Stage: 1.91s.  Autoreconf: 0.00s.  Configure: 5.55s.  Build: 1.24s.  Install: 0.12s.  Post-install: 0.04s.  Total: 8.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo
==> Installing libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk [13/68]
==> No binary for libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 23.23s.  Build: 9.00s.  Install: 1.35s.  Post-install: 0.07s.  Total: 34.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk
==> Installing util-macros-1.19.3-swss4lti4onnqy7cneuxb2qsmxqnk6gm [14/68]
==> No binary for util-macros-1.19.3-swss4lti4onnqy7cneuxb2qsmxqnk6gm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-swss4lti4onnqy7cneuxb2qsmxqnk6gm
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.01s.  Install: 0.04s.  Post-install: 0.04s.  Total: 1.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/util-macros-1.19.3-swss4lti4onnqy7cneuxb2qsmxqnk6gm
==> Installing pkgconf-1.9.5-dwbj7y7m2heyskr6vcaykvltpzqiticl [15/68]
==> No binary for pkgconf-1.9.5-dwbj7y7m2heyskr6vcaykvltpzqiticl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-dwbj7y7m2heyskr6vcaykvltpzqiticl
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 5.40s.  Build: 1.33s.  Install: 0.42s.  Post-install: 0.04s.  Total: 7.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pkgconf-1.9.5-dwbj7y7m2heyskr6vcaykvltpzqiticl
==> Installing xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi [16/68]
==> No binary for xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 13.66s.  Build: 4.04s.  Install: 2.48s.  Post-install: 0.07s.  Total: 20.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi
==> Installing pigz-2.7-aekzyhhxojyfsxkbgnzbusjdjhfcn4dm [17/68]
==> No binary for pigz-2.7-aekzyhhxojyfsxkbgnzbusjdjhfcn4dm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-aekzyhhxojyfsxkbgnzbusjdjhfcn4dm
  Stage: 0.23s.  Edit: 0.00s.  Build: 1.38s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pigz-2.7-aekzyhhxojyfsxkbgnzbusjdjhfcn4dm
==> Installing diffutils-3.9-3inzsp3p4d5qcy7kmkfbj5fou6dcxhw2 [18/68]
==> No binary for diffutils-3.9-3inzsp3p4d5qcy7kmkfbj5fou6dcxhw2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-3inzsp3p4d5qcy7kmkfbj5fou6dcxhw2
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 43.20s.  Build: 2.00s.  Install: 1.03s.  Post-install: 0.05s.  Total: 47.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/diffutils-3.9-3inzsp3p4d5qcy7kmkfbj5fou6dcxhw2
==> Installing nghttp2-1.57.0-cra5cfcafvqsbijdky2wnehtnxvcjo55 [19/68]
==> No binary for nghttp2-1.57.0-cra5cfcafvqsbijdky2wnehtnxvcjo55 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-cra5cfcafvqsbijdky2wnehtnxvcjo55
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 16.53s.  Build: 3.42s.  Install: 0.60s.  Post-install: 0.04s.  Total: 21.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nghttp2-1.57.0-cra5cfcafvqsbijdky2wnehtnxvcjo55
==> Installing ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv [20/68]
==> No binary for ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 41.66s.  Build: 16.28s.  Install: 6.97s.  Post-install: 0.33s.  Total: 1m 5.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv
==> Installing libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk [21/68]
==> No binary for libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk
  Stage: 1.29s.  Autoreconf: 0.00s.  Configure: 9.83s.  Build: 5.85s.  Install: 0.55s.  Post-install: 0.06s.  Total: 17.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk
==> Installing m4-1.4.19-fnj2z5mrhx6mydo7vkkj5jg5a64fufzw [22/68]
==> No binary for m4-1.4.19-fnj2z5mrhx6mydo7vkkj5jg5a64fufzw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-fnj2z5mrhx6mydo7vkkj5jg5a64fufzw
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 55.71s.  Build: 3.96s.  Install: 0.96s.  Post-install: 0.05s.  Total: 1m 1.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/m4-1.4.19-fnj2z5mrhx6mydo7vkkj5jg5a64fufzw
==> Installing bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj [23/68]
==> No binary for bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj
  Stage: 0.36s.  Install: 2.20s.  Post-install: 0.04s.  Total: 2.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj
==> Installing readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5 [24/68]
==> No binary for readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 10.51s.  Build: 1.33s.  Install: 0.21s.  Post-install: 0.06s.  Total: 12.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5
==> Installing libedit-3.1-20210216-gzsmfoaiff32fl5ebozrrkwfemrxzsyd [25/68]
==> No binary for libedit-3.1-20210216-gzsmfoaiff32fl5ebozrrkwfemrxzsyd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-gzsmfoaiff32fl5ebozrrkwfemrxzsyd
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 11.59s.  Build: 2.15s.  Install: 0.37s.  Post-install: 0.04s.  Total: 14.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libedit-3.1-20210216-gzsmfoaiff32fl5ebozrrkwfemrxzsyd
==> Installing libtool-2.4.7-54joiz5bxk5eeljjxb7as5edctbm3cho [26/68]
==> No binary for libtool-2.4.7-54joiz5bxk5eeljjxb7as5edctbm3cho found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-54joiz5bxk5eeljjxb7as5edctbm3cho
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 12.57s.  Build: 1.72s.  Install: 0.88s.  Post-install: 0.06s.  Total: 15.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libtool-2.4.7-54joiz5bxk5eeljjxb7as5edctbm3cho
==> Installing tar-1.34-yqp7s6y4ps3d7y7op6iurk6ym64olp5r [27/68]
==> No binary for tar-1.34-yqp7s6y4ps3d7y7op6iurk6ym64olp5r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-yqp7s6y4ps3d7y7op6iurk6ym64olp5r
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 51.21s.  Build: 4.38s.  Install: 0.99s.  Post-install: 0.05s.  Total: 57.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/tar-1.34-yqp7s6y4ps3d7y7op6iurk6ym64olp5r
==> Installing gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo [28/68]
==> No binary for gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 8.97s.  Build: 2.45s.  Install: 1.08s.  Post-install: 0.04s.  Total: 12.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo
==> Installing libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss [29/68]
==> No binary for libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 8.38s.  Build: 1.24s.  Install: 0.36s.  Post-install: 0.03s.  Total: 10.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss
==> Installing gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk [30/68]
==> No binary for gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk
  Stage: 3.18s.  Autoreconf: 0.00s.  Configure: 2m 56.41s.  Build: 2m 9.84s.  Install: 28.92s.  Post-install: 0.29s.  Total: 5m 38.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk
==> Installing perl-5.38.0-rhqnotlj24y6r4z3cyerpklz2hsdxstm [31/68]
==> No binary for perl-5.38.0-rhqnotlj24y6r4z3cyerpklz2hsdxstm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-rhqnotlj24y6r4z3cyerpklz2hsdxstm/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-rhqnotlj24y6r4z3cyerpklz2hsdxstm/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-rhqnotlj24y6r4z3cyerpklz2hsdxstm
  Stage: 1.67s.  Configure: 1m 17.08s.  Build: 25.99s.  Install: 15.11s.  Post-install: 0.41s.  Total: 2m 0.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/perl-5.38.0-rhqnotlj24y6r4z3cyerpklz2hsdxstm
==> Installing hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f [32/68]
==> No binary for hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 24.71s.  Build: 6.78s.  Install: 1.52s.  Post-install: 0.10s.  Total: 33.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f
==> Installing openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf [33/68]
==> No binary for openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.25/OpenBLAS-0.3.25.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf
  Stage: 2.58s.  Edit: 0.00s.  Build: 1m 21.36s.  Install: 3.19s.  Post-install: 0.08s.  Total: 1m 27.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf
==> Installing bison-3.8.2-lyflmk7figqvyvqod7s4ahrbsrcxakyp [34/68]
==> No binary for bison-3.8.2-lyflmk7figqvyvqod7s4ahrbsrcxakyp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-lyflmk7figqvyvqod7s4ahrbsrcxakyp
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 45.75s.  Build: 2.25s.  Install: 1.71s.  Post-install: 0.08s.  Total: 50.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/bison-3.8.2-lyflmk7figqvyvqod7s4ahrbsrcxakyp
==> Installing texinfo-7.0.3-zedp4y2rkw67w2bpoq624w6hayzanfhd [35/68]
==> No binary for texinfo-7.0.3-zedp4y2rkw67w2bpoq624w6hayzanfhd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-zedp4y2rkw67w2bpoq624w6hayzanfhd
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 38.17s.  Build: 4.05s.  Install: 1.70s.  Post-install: 0.10s.  Total: 45.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/texinfo-7.0.3-zedp4y2rkw67w2bpoq624w6hayzanfhd
==> Installing libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed [36/68]
==> No binary for libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 10.17s.  Build: 2.07s.  Install: 0.35s.  Post-install: 0.04s.  Total: 13.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed
==> Installing openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm [37/68]
==> No binary for openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm
  Stage: 1.17s.  Install: 31.83s.  Post-install: 0.08s.  Total: 33.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm
==> Installing autoconf-2.72-lpa6onaqq7u5i5c5qzonysred3x4rizt [38/68]
==> No binary for autoconf-2.72-lpa6onaqq7u5i5c5qzonysred3x4rizt found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-lpa6onaqq7u5i5c5qzonysred3x4rizt
  Stage: 2.54s.  Autoreconf: 0.00s.  Configure: 1.55s.  Build: 0.26s.  Install: 0.22s.  Post-install: 0.05s.  Total: 4.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/autoconf-2.72-lpa6onaqq7u5i5c5qzonysred3x4rizt
==> Installing krb5-1.20.1-qds3gpytc56qzs7mjbmgnlp7egdy2nko [39/68]
==> No binary for krb5-1.20.1-qds3gpytc56qzs7mjbmgnlp7egdy2nko found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-qds3gpytc56qzs7mjbmgnlp7egdy2nko
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 30.11s.  Build: 18.56s.  Install: 2.38s.  Post-install: 0.14s.  Total: 52.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/krb5-1.20.1-qds3gpytc56qzs7mjbmgnlp7egdy2nko
==> Installing curl-8.4.0-ndpid6wx5szcxy7khf7rcizwlvls3crm [40/68]
==> No binary for curl-8.4.0-ndpid6wx5szcxy7khf7rcizwlvls3crm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-ndpid6wx5szcxy7khf7rcizwlvls3crm
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 37.79s.  Build: 7.43s.  Install: 1.08s.  Post-install: 0.14s.  Total: 47.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/curl-8.4.0-ndpid6wx5szcxy7khf7rcizwlvls3crm
==> Installing automake-1.16.5-jdy7ng7c3wek4xon7cazhoypnhbprawo [41/68]
==> No binary for automake-1.16.5-jdy7ng7c3wek4xon7cazhoypnhbprawo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-jdy7ng7c3wek4xon7cazhoypnhbprawo
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 3.56s.  Build: 0.47s.  Install: 0.29s.  Post-install: 0.10s.  Total: 4.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/automake-1.16.5-jdy7ng7c3wek4xon7cazhoypnhbprawo
==> Installing openssh-9.5p1-gyp5wlj4xvwpij6adumnur46fobmf62r [42/68]
==> No binary for openssh-9.5p1-gyp5wlj4xvwpij6adumnur46fobmf62r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-gyp5wlj4xvwpij6adumnur46fobmf62r
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 54.69s.  Build: 3.56s.  Install: 0.53s.  Post-install: 0.05s.  Total: 59.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssh-9.5p1-gyp5wlj4xvwpij6adumnur46fobmf62r
==> Installing cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt [43/68]
==> No binary for cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt
  Stage: 2.32s.  Bootstrap: 1m 16.72s.  Build: 1m 15.93s.  Install: 1.64s.  Post-install: 0.42s.  Total: 2m 37.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt
==> Installing numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh [44/68]
==> No binary for numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh
  Stage: 0.29s.  Autoreconf: 4.23s.  Configure: 5.00s.  Build: 1.67s.  Install: 0.57s.  Post-install: 0.09s.  Total: 11.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh
==> Installing gmp-6.2.1-oqqpkpre5cqf45db3covtgyrkunm3oaa [45/68]
==> No binary for gmp-6.2.1-oqqpkpre5cqf45db3covtgyrkunm3oaa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-oqqpkpre5cqf45db3covtgyrkunm3oaa
  Stage: 0.94s.  Autoreconf: 5.92s.  Configure: 27.91s.  Build: 11.48s.  Install: 1.07s.  Post-install: 0.04s.  Total: 47.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmp-6.2.1-oqqpkpre5cqf45db3covtgyrkunm3oaa
==> Installing libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql [46/68]
==> No binary for libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql
  Stage: 0.36s.  Autoreconf: 4.99s.  Configure: 17.91s.  Build: 3.86s.  Install: 0.76s.  Post-install: 0.05s.  Total: 28.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql
==> Installing superlu-5.3.0-eesxzjc5s3ggbamj4mbmbejrqjzfibtp [47/68]
==> No binary for superlu-5.3.0-eesxzjc5s3ggbamj4mbmbejrqjzfibtp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-eesxzjc5s3ggbamj4mbmbejrqjzfibtp
  Stage: 0.39s.  Cmake: 1.34s.  Build: 1.68s.  Install: 0.19s.  Post-install: 0.05s.  Total: 3.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/superlu-5.3.0-eesxzjc5s3ggbamj4mbmbejrqjzfibtp
==> Installing libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26 [48/68]
==> No binary for libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26
  Stage: 0.38s.  Cmake: 0.81s.  Build: 0.95s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26
==> Installing snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma [49/68]
==> No binary for snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma
  Stage: 0.30s.  Cmake: 4.43s.  Build: 1.43s.  Install: 0.09s.  Post-install: 0.04s.  Total: 6.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma
==> Installing metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf [50/68]
==> No binary for metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf
  Stage: 0.44s.  Cmake: 1.10s.  Build: 1.82s.  Install: 0.19s.  Post-install: 0.04s.  Total: 3.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf
==> Installing eigen-3.4.0-6bwqagu34ualww2zwqts7bju44oj4v7u [51/68]
==> No binary for eigen-3.4.0-6bwqagu34ualww2zwqts7bju44oj4v7u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-6bwqagu34ualww2zwqts7bju44oj4v7u
  Stage: 0.49s.  Cmake: 10.13s.  Build: 0.19s.  Install: 0.39s.  Post-install: 0.10s.  Total: 11.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/eigen-3.4.0-6bwqagu34ualww2zwqts7bju44oj4v7u
==> Installing netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm [52/68]
==> No binary for netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm
  Stage: 0.91s.  Cmake: 6.12s.  Build: 35.61s.  Install: 1.04s.  Post-install: 0.06s.  Total: 43.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm
==> Installing mpfr-4.2.0-7qgd5iqqkr7j2q7ipwcrqzxzltig3h6c [53/68]
==> No binary for mpfr-4.2.0-7qgd5iqqkr7j2q7ipwcrqzxzltig3h6c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-7qgd5iqqkr7j2q7ipwcrqzxzltig3h6c
  Stage: 0.81s.  Autoreconf: 9.24s.  Configure: 15.16s.  Build: 6.10s.  Install: 0.56s.  Post-install: 0.05s.  Total: 32.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/mpfr-4.2.0-7qgd5iqqkr7j2q7ipwcrqzxzltig3h6c
==> Installing pmix-4.2.2-jmdek6jy6xadjvdywjhv3sbgvddbnnt4 [54/68]
==> No binary for pmix-4.2.2-jmdek6jy6xadjvdywjhv3sbgvddbnnt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-jmdek6jy6xadjvdywjhv3sbgvddbnnt4
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 42.58s.  Build: 1m 7.48s.  Install: 5.42s.  Post-install: 0.07s.  Total: 1m 56.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pmix-4.2.2-jmdek6jy6xadjvdywjhv3sbgvddbnnt4
==> Installing c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo [55/68]
==> No binary for c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo
  Stage: 0.41s.  Cmake: 0.59s.  Build: 1.08s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo
==> Installing suite-sparse-5.13.0-snppc34ypha2ogfxpvicbcs6zkbaacyt [56/68]
==> No binary for suite-sparse-5.13.0-snppc34ypha2ogfxpvicbcs6zkbaacyt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-snppc34ypha2ogfxpvicbcs6zkbaacyt
  Stage: 3.77s.  Install: 20.82s.  Post-install: 0.06s.  Total: 24.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/suite-sparse-5.13.0-snppc34ypha2ogfxpvicbcs6zkbaacyt
==> Installing openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k [57/68]
==> No binary for openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k
  Stage: 2.66s.  Autoreconf: 0.00s.  Configure: 3m 46.29s.  Build: 3m 36.83s.  Install: 26.30s.  Post-install: 0.13s.  Total: 7m 52.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k
==> Installing parallel-netcdf-1.12.3-orlghbso5j232o37ypcnf6cq2256aamc [58/68]
==> No binary for parallel-netcdf-1.12.3-orlghbso5j232o37ypcnf6cq2256aamc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-orlghbso5j232o37ypcnf6cq2256aamc
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 33.51s.  Build: 36.27s.  Install: 1.68s.  Post-install: 0.09s.  Total: 1m 12.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parallel-netcdf-1.12.3-orlghbso5j232o37ypcnf6cq2256aamc
==> Installing arpack-ng-3.8.0-h2wt7xnvxwlv2txxa2t6nvkvnx3masxz [59/68]
==> No binary for arpack-ng-3.8.0-h2wt7xnvxwlv2txxa2t6nvkvnx3masxz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-h2wt7xnvxwlv2txxa2t6nvkvnx3masxz
  Stage: 0.47s.  Cmake: 6.21s.  Build: 4.38s.  Install: 0.20s.  Post-install: 0.05s.  Total: 11.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arpack-ng-3.8.0-h2wt7xnvxwlv2txxa2t6nvkvnx3masxz
==> Installing parmetis-4.0.3-fehl5dztgwixkvaasomit5ovncnl2o6j [60/68]
==> No binary for parmetis-4.0.3-fehl5dztgwixkvaasomit5ovncnl2o6j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-fehl5dztgwixkvaasomit5ovncnl2o6j
  Stage: 0.71s.  Cmake: 0.89s.  Build: 1.77s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parmetis-4.0.3-fehl5dztgwixkvaasomit5ovncnl2o6j
==> Installing hdf5-1.12.2-76zr4o4lg6atna23cflukh3xscuqznqa [61/68]
==> No binary for hdf5-1.12.2-76zr4o4lg6atna23cflukh3xscuqznqa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-76zr4o4lg6atna23cflukh3xscuqznqa
  Stage: 1.34s.  Cmake: 30.15s.  Build: 25.51s.  Install: 0.68s.  Post-install: 0.17s.  Total: 58.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hdf5-1.12.2-76zr4o4lg6atna23cflukh3xscuqznqa
==> Installing armadillo-9.800.3-mfon6pqc2ea3keibox7v6exnfrh5ktnq [62/68]
==> No binary for armadillo-9.800.3-mfon6pqc2ea3keibox7v6exnfrh5ktnq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-mfon6pqc2ea3keibox7v6exnfrh5ktnq
  Stage: 0.74s.  Cmake: 0.80s.  Build: 0.75s.  Install: 0.15s.  Post-install: 0.11s.  Total: 2.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/armadillo-9.800.3-mfon6pqc2ea3keibox7v6exnfrh5ktnq
==> Installing superlu-dist-8.2.1-xw7d667lperhtcqiiaxb6akeibohb6hf [63/68]
==> No binary for superlu-dist-8.2.1-xw7d667lperhtcqiiaxb6akeibohb6hf found: installing from source
==> Fetching https://github.com/xiaoyeli/superlu_dist/archive/v8.2.1.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-xw7d667lperhtcqiiaxb6akeibohb6hf
  Stage: 1.94s.  Cmake: 7.48s.  Build: 10.84s.  Install: 0.34s.  Post-install: 0.08s.  Total: 20.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/superlu-dist-8.2.1-xw7d667lperhtcqiiaxb6akeibohb6hf
==> Installing netcdf-c-4.9.2-qm2ypjxr5opu4ou3cpfwjttfxd2qyya5 [64/68]
==> No binary for netcdf-c-4.9.2-qm2ypjxr5opu4ou3cpfwjttfxd2qyya5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-qm2ypjxr5opu4ou3cpfwjttfxd2qyya5
  Stage: 1.66s.  Autoreconf: 0.00s.  Configure: 31.08s.  Build: 17.15s.  Install: 2.05s.  Post-install: 0.06s.  Total: 52.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netcdf-c-4.9.2-qm2ypjxr5opu4ou3cpfwjttfxd2qyya5
==> Installing cgns-4.4.0-ppzlvzaxyaas3k536ofjxwkd7sibjrdy [65/68]
==> No binary for cgns-4.4.0-ppzlvzaxyaas3k536ofjxwkd7sibjrdy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-ppzlvzaxyaas3k536ofjxwkd7sibjrdy
  Stage: 0.54s.  Cmake: 2.68s.  Build: 30.13s.  Install: 0.32s.  Post-install: 0.08s.  Total: 33.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cgns-4.4.0-ppzlvzaxyaas3k536ofjxwkd7sibjrdy
==> Installing matio-1.5.17-566ueiokj57345v5vm7cxj6wiyhm5czy [66/68]
==> No binary for matio-1.5.17-566ueiokj57345v5vm7cxj6wiyhm5czy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-566ueiokj57345v5vm7cxj6wiyhm5czy
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 10.27s.  Build: 17.89s.  Install: 0.36s.  Post-install: 0.05s.  Total: 29.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/matio-1.5.17-566ueiokj57345v5vm7cxj6wiyhm5czy
==> Installing trilinos-14.0.0-ju37avkq3jxixyx7dxcxo6sijbkiatgf [67/68]
==> No binary for trilinos-14.0.0-ju37avkq3jxixyx7dxcxo6sijbkiatgf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-ju37avkq3jxixyx7dxcxo6sijbkiatgf
  Stage: 9.58s.  Cmake: 19.93s.  Build: 11m 36.24s.  Install: 3.58s.  Post-install: 1.12s.  Total: 12m 11.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/trilinos-14.0.0-ju37avkq3jxixyx7dxcxo6sijbkiatgf
==> Installing moris-main-bxdcvxpt2trpuzcwcps2ekdomxhqhcbc [68/68]
==> No binary for moris-main-bxdcvxpt2trpuzcwcps2ekdomxhqhcbc found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-bxdcvxpt2trpuzcwcps2ekdomxhqhcbc
  Stage: 0.00s.  Cmake: 7.17s.  Build: 4m 50.31s.  Install: 5.99s.  Post-install: 2.57s.  Total: 5m 6.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/moris-main-bxdcvxpt2trpuzcwcps2ekdomxhqhcbc
==> Updating view at /projects/NT_Morph/.spack-env/view
Building MORIS version of Plato!
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/eigen-3.4.0-6bwqagu34ualww2zwqts7bju44oj4v7u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmp-6.2.1-oqqpkpre5cqf45db3covtgyrkunm3oaa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmake-4.4.1-dbftlqgjbz7iblfmnumgj7egoxg6ushr
==> Installing re2c-2.2-6kuhkaqptpl7fouaixtn55isjjmlnhol [11/80]
==> No binary for re2c-2.2-6kuhkaqptpl7fouaixtn55isjjmlnhol found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-6kuhkaqptpl7fouaixtn55isjjmlnhol
  Stage: 0.57s.  Configure: 8.65s.  Build: 7.66s.  Install: 0.19s.  Post-install: 0.07s.  Total: 17.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/re2c-2.2-6kuhkaqptpl7fouaixtn55isjjmlnhol
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/boost-1.83.0-umkige4amqitqqm5wk3ghm7bq3sdzxxm
==> Installing libffi-3.4.4-olkg6nfmhbbwaxyie7zwvk6sbv2e4el2 [13/80]
==> No binary for libffi-3.4.4-olkg6nfmhbbwaxyie7zwvk6sbv2e4el2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-olkg6nfmhbbwaxyie7zwvk6sbv2e4el2
  Stage: 1.63s.  Autoreconf: 0.00s.  Configure: 9.68s.  Build: 1.44s.  Install: 0.52s.  Post-install: 0.04s.  Total: 13.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libffi-3.4.4-olkg6nfmhbbwaxyie7zwvk6sbv2e4el2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv
==> Installing libmd-1.0.4-hbdwwa2c7zg5yadgbnspu3wprf3sw545 [19/80]
==> No binary for libmd-1.0.4-hbdwwa2c7zg5yadgbnspu3wprf3sw545 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-hbdwwa2c7zg5yadgbnspu3wprf3sw545
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 7.16s.  Build: 0.85s.  Install: 0.33s.  Post-install: 0.05s.  Total: 8.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libmd-1.0.4-hbdwwa2c7zg5yadgbnspu3wprf3sw545
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pigz-2.7-aekzyhhxojyfsxkbgnzbusjdjhfcn4dm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pkgconf-1.9.5-dwbj7y7m2heyskr6vcaykvltpzqiticl
==> Installing numdiff-5.9.0-iuybuxyyc2dyi45gd6olw5i4fpl3jw4g [25/80]
==> No binary for numdiff-5.9.0-iuybuxyyc2dyi45gd6olw5i4fpl3jw4g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-iuybuxyyc2dyi45gd6olw5i4fpl3jw4g
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 8.47s.  Build: 0.20s.  Install: 1.18s.  Post-install: 0.04s.  Total: 10.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numdiff-5.9.0-iuybuxyyc2dyi45gd6olw5i4fpl3jw4g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/mpfr-4.2.0-7qgd5iqqkr7j2q7ipwcrqzxzltig3h6c
==> Installing pcre2-10.42-unwpgj7ydaqxyrfyis6s2z6ycj5xvxdh [29/80]
==> No binary for pcre2-10.42-unwpgj7ydaqxyrfyis6s2z6ycj5xvxdh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-unwpgj7ydaqxyrfyis6s2z6ycj5xvxdh
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 7.39s.  Build: 10.53s.  Install: 1.01s.  Post-install: 0.06s.  Total: 19.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pcre2-10.42-unwpgj7ydaqxyrfyis6s2z6ycj5xvxdh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5
==> Installing libbsd-0.11.7-7rluwutril4s72v434cat3wz2a5hefkx [32/80]
==> No binary for libbsd-0.11.7-7rluwutril4s72v434cat3wz2a5hefkx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-7rluwutril4s72v434cat3wz2a5hefkx
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 10.77s.  Build: 1.42s.  Install: 0.57s.  Post-install: 0.06s.  Total: 13.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libbsd-0.11.7-7rluwutril4s72v434cat3wz2a5hefkx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/superlu-5.3.0-eesxzjc5s3ggbamj4mbmbejrqjzfibtp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libedit-3.1-20210216-gzsmfoaiff32fl5ebozrrkwfemrxzsyd
==> Installing Tpmumps-3.0.4-qmaq4bnlxmspkyxz3igbhcqjvotsgle2 [35/80]
==> No binary for Tpmumps-3.0.4-qmaq4bnlxmspkyxz3igbhcqjvotsgle2 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-qmaq4bnlxmspkyxz3igbhcqjvotsgle2
  Stage: 1.23s.  Autoreconf: 0.85s.  Configure: 7.60s.  Build: 14.96s.  Install: 0.26s.  Post-install: 0.04s.  Total: 25.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/Tpmumps-3.0.4-qmaq4bnlxmspkyxz3igbhcqjvotsgle2
==> Installing util-linux-uuid-2.38.1-42idvzx3x5klulm7js5giyor7arylzqt [36/80]
==> No binary for util-linux-uuid-2.38.1-42idvzx3x5klulm7js5giyor7arylzqt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-42idvzx3x5klulm7js5giyor7arylzqt
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 29.45s.  Build: 0.93s.  Install: 0.68s.  Post-install: 0.05s.  Total: 31.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/util-linux-uuid-2.38.1-42idvzx3x5klulm7js5giyor7arylzqt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nghttp2-1.57.0-cra5cfcafvqsbijdky2wnehtnxvcjo55
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/tar-1.34-yqp7s6y4ps3d7y7op6iurk6ym64olp5r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/suite-sparse-5.13.0-snppc34ypha2ogfxpvicbcs6zkbaacyt
==> Installing swig-4.1.1-ldw2dat4o7llz66mpyfrhl6p7xy5js2q [43/80]
==> No binary for swig-4.1.1-ldw2dat4o7llz66mpyfrhl6p7xy5js2q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-ldw2dat4o7llz66mpyfrhl6p7xy5js2q
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 13.37s.  Build: 4.10s.  Install: 8.21s.  Post-install: 0.12s.  Total: 26.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/swig-4.1.1-ldw2dat4o7llz66mpyfrhl6p7xy5js2q
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo
==> Installing sqlite-3.43.2-hh74wtmfo353xeoottdo6mrxbt37mref [45/80]
==> No binary for sqlite-3.43.2-hh74wtmfo353xeoottdo6mrxbt37mref found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-hh74wtmfo353xeoottdo6mrxbt37mref
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 6.85s.  Build: 1m 8.08s.  Install: 0.31s.  Post-install: 0.06s.  Total: 1m 15.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/sqlite-3.43.2-hh74wtmfo353xeoottdo6mrxbt37mref
==> Installing expat-2.5.0-ak4xgnr5snbde44mdmaq7hccsdhfqj2r [46/80]
==> No binary for expat-2.5.0-ak4xgnr5snbde44mdmaq7hccsdhfqj2r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-ak4xgnr5snbde44mdmaq7hccsdhfqj2r
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 9.56s.  Build: 5.04s.  Install: 0.56s.  Post-install: 0.04s.  Total: 15.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/expat-2.5.0-ak4xgnr5snbde44mdmaq7hccsdhfqj2r
==> Installing ipopt-3.14.5-zcdfoa4kjyolyzmourdnoemrxgpvef2y [47/80]
==> No binary for ipopt-3.14.5-zcdfoa4kjyolyzmourdnoemrxgpvef2y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-zcdfoa4kjyolyzmourdnoemrxgpvef2y
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 14.97s.  Build: 1m 55.77s.  Install: 1.03s.  Post-install: 0.10s.  Total: 2m 12.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ipopt-3.14.5-zcdfoa4kjyolyzmourdnoemrxgpvef2y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/curl-8.4.0-ndpid6wx5szcxy7khf7rcizwlvls3crm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pmix-4.2.2-jmdek6jy6xadjvdywjhv3sbgvddbnnt4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/krb5-1.20.1-qds3gpytc56qzs7mjbmgnlp7egdy2nko
==> Installing python-3.11.6-yfvpcojmeruv4nqy3j2et3bxxogcommh [54/80]
==> No binary for python-3.11.6-yfvpcojmeruv4nqy3j2et3bxxogcommh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-yfvpcojmeruv4nqy3j2et3bxxogcommh
  Stage: 1.23s.  Configure: 1m 5.02s.  Build: 21.05s.  Install: 10.50s.  Post-install: 1.07s.  Total: 1m 39.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/python-3.11.6-yfvpcojmeruv4nqy3j2et3bxxogcommh
==> Installing googletest-1.12.1-5lio76lbcx5pe3kxaxolzq5dodar6maq [55/80]
==> No binary for googletest-1.12.1-5lio76lbcx5pe3kxaxolzq5dodar6maq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-5lio76lbcx5pe3kxaxolzq5dodar6maq
  Stage: 0.38s.  Cmake: 1.40s.  Build: 9.50s.  Install: 0.17s.  Post-install: 0.04s.  Total: 11.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/googletest-1.12.1-5lio76lbcx5pe3kxaxolzq5dodar6maq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssh-9.5p1-gyp5wlj4xvwpij6adumnur46fobmf62r
==> Installing py-pip-23.1.2-e32qatjhfhcbmuu7ncd743jof762hfqd [57/80]
==> No binary for py-pip-23.1.2-e32qatjhfhcbmuu7ncd743jof762hfqd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-e32qatjhfhcbmuu7ncd743jof762hfqd
  Stage: 0.29s.  Install: 2.25s.  Post-install: 0.15s.  Total: 2.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-pip-23.1.2-e32qatjhfhcbmuu7ncd743jof762hfqd
==> Installing ninja-1.11.1-7qr24kz6ffybnjbrtlaee5cf4kyr5yif [58/80]
==> No binary for ninja-1.11.1-7qr24kz6ffybnjbrtlaee5cf4kyr5yif found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-7qr24kz6ffybnjbrtlaee5cf4kyr5yif
  Stage: 0.24s.  Configure: 22.57s.  Install: 0.02s.  Post-install: 0.05s.  Total: 22.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ninja-1.11.1-7qr24kz6ffybnjbrtlaee5cf4kyr5yif
==> Installing esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm [59/80]
==> No binary for esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm
  Stage: 12.27s.  Install: 0.40s.  Post-install: 0.83s.  Total: 13.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k
==> Installing py-wheel-0.41.2-i4e64xecnhx23hqdrfdep5ppeg7cwqgd [61/80]
==> No binary for py-wheel-0.41.2-i4e64xecnhx23hqdrfdep5ppeg7cwqgd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-i4e64xecnhx23hqdrfdep5ppeg7cwqgd
  Stage: 0.33s.  Install: 0.49s.  Post-install: 0.05s.  Total: 0.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-wheel-0.41.2-i4e64xecnhx23hqdrfdep5ppeg7cwqgd
==> Installing py-setuptools-68.0.0-g7qsgcusizcrikw4cp7cdlddnfln5juy [62/80]
==> No binary for py-setuptools-68.0.0-g7qsgcusizcrikw4cp7cdlddnfln5juy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-g7qsgcusizcrikw4cp7cdlddnfln5juy
  Stage: 0.27s.  Install: 0.81s.  Post-install: 0.09s.  Total: 1.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-setuptools-68.0.0-g7qsgcusizcrikw4cp7cdlddnfln5juy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arpack-ng-3.8.0-h2wt7xnvxwlv2txxa2t6nvkvnx3masxz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hdf5-1.12.2-76zr4o4lg6atna23cflukh3xscuqznqa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parallel-netcdf-1.12.3-orlghbso5j232o37ypcnf6cq2256aamc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parmetis-4.0.3-fehl5dztgwixkvaasomit5ovncnl2o6j
==> Installing py-flit-core-3.9.0-pwymwvxkcfuluwspy6ovic2f6f6bgjff [67/80]
==> No binary for py-flit-core-3.9.0-pwymwvxkcfuluwspy6ovic2f6f6bgjff found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-pwymwvxkcfuluwspy6ovic2f6f6bgjff
  Stage: 0.22s.  Install: 0.65s.  Post-install: 0.06s.  Total: 0.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-flit-core-3.9.0-pwymwvxkcfuluwspy6ovic2f6f6bgjff
==> Installing py-cython-3.0.4-y6x3zwg5clgbt5hbesagw2kprqpqktdw [68/80]
==> No binary for py-cython-3.0.4-y6x3zwg5clgbt5hbesagw2kprqpqktdw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-y6x3zwg5clgbt5hbesagw2kprqpqktdw
  Stage: 0.40s.  Install: 2m 52.94s.  Post-install: 0.13s.  Total: 2m 53.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-cython-3.0.4-y6x3zwg5clgbt5hbesagw2kprqpqktdw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/armadillo-9.800.3-mfon6pqc2ea3keibox7v6exnfrh5ktnq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cgns-4.4.0-ppzlvzaxyaas3k536ofjxwkd7sibjrdy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/matio-1.5.17-566ueiokj57345v5vm7cxj6wiyhm5czy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netcdf-c-4.9.2-qm2ypjxr5opu4ou3cpfwjttfxd2qyya5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/superlu-dist-8.2.1-xw7d667lperhtcqiiaxb6akeibohb6hf
==> Installing py-packaging-23.1-642q3uqgzqgaehjcuvyqtbizq54poxr3 [74/80]
==> No binary for py-packaging-23.1-642q3uqgzqgaehjcuvyqtbizq54poxr3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-642q3uqgzqgaehjcuvyqtbizq54poxr3
  Stage: 0.39s.  Install: 0.64s.  Post-install: 0.04s.  Total: 1.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-packaging-23.1-642q3uqgzqgaehjcuvyqtbizq54poxr3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/trilinos-14.0.0-ju37avkq3jxixyx7dxcxo6sijbkiatgf
==> Installing py-pyproject-metadata-0.7.1-opvyevj5rgow7kesfzyu2qcdrg4bidkq [76/80]
==> No binary for py-pyproject-metadata-0.7.1-opvyevj5rgow7kesfzyu2qcdrg4bidkq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-opvyevj5rgow7kesfzyu2qcdrg4bidkq
  Stage: 0.20s.  Install: 0.78s.  Post-install: 0.04s.  Total: 1.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-pyproject-metadata-0.7.1-opvyevj5rgow7kesfzyu2qcdrg4bidkq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/moris-main-bxdcvxpt2trpuzcwcps2ekdomxhqhcbc
==> Installing py-numpy-1.26.2-e5p57nhsjjopbrgqkaqbqschhymq64os [78/80]
==> No binary for py-numpy-1.26.2-e5p57nhsjjopbrgqkaqbqschhymq64os found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.2-e5p57nhsjjopbrgqkaqbqschhymq64os
  Stage: 1.89s.  Install: 57.41s.  Post-install: 0.25s.  Total: 59.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-numpy-1.26.2-e5p57nhsjjopbrgqkaqbqschhymq64os
==> Installing nlopt-2.7.0-s24jdb2oif2tpnoeap2x3vc5zusziz5g [79/80]
==> No binary for nlopt-2.7.0-s24jdb2oif2tpnoeap2x3vc5zusziz5g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-s24jdb2oif2tpnoeap2x3vc5zusziz5g
  Stage: 0.59s.  Cmake: 6.09s.  Build: 8.44s.  Install: 0.18s.  Post-install: 0.05s.  Total: 15.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nlopt-2.7.0-s24jdb2oif2tpnoeap2x3vc5zusziz5g
==> Installing platoengine-develop-blxhph6ijxwpjlng4swm4b3zzluftere [80/80]
==> No binary for platoengine-develop-blxhph6ijxwpjlng4swm4b3zzluftere found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-blxhph6ijxwpjlng4swm4b3zzluftere
  Stage: 0.00s.  Cmake: 7.01s.  Build: 2m 11.03s.  Install: 1.41s.  Post-install: 1.21s.  Total: 2m 20.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoengine-develop-blxhph6ijxwpjlng4swm4b3zzluftere
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmp-6.2.1-oqqpkpre5cqf45db3covtgyrkunm3oaa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmake-4.4.1-dbftlqgjbz7iblfmnumgj7egoxg6ushr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/boost-1.83.0-umkige4amqitqqm5wk3ghm7bq3sdzxxm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nghttp2-1.57.0-cra5cfcafvqsbijdky2wnehtnxvcjo55
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/eigen-3.4.0-6bwqagu34ualww2zwqts7bju44oj4v7u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libmd-1.0.4-hbdwwa2c7zg5yadgbnspu3wprf3sw545
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pcre2-10.42-unwpgj7ydaqxyrfyis6s2z6ycj5xvxdh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libffi-3.4.4-olkg6nfmhbbwaxyie7zwvk6sbv2e4el2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pkgconf-1.9.5-dwbj7y7m2heyskr6vcaykvltpzqiticl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/googletest-1.12.1-5lio76lbcx5pe3kxaxolzq5dodar6maq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/mpfr-4.2.0-7qgd5iqqkr7j2q7ipwcrqzxzltig3h6c
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numdiff-5.9.0-iuybuxyyc2dyi45gd6olw5i4fpl3jw4g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pigz-2.7-aekzyhhxojyfsxkbgnzbusjdjhfcn4dm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/superlu-5.3.0-eesxzjc5s3ggbamj4mbmbejrqjzfibtp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libbsd-0.11.7-7rluwutril4s72v434cat3wz2a5hefkx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libedit-3.1-20210216-gzsmfoaiff32fl5ebozrrkwfemrxzsyd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/swig-4.1.1-ldw2dat4o7llz66mpyfrhl6p7xy5js2q
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/util-linux-uuid-2.38.1-42idvzx3x5klulm7js5giyor7arylzqt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/suite-sparse-5.13.0-snppc34ypha2ogfxpvicbcs6zkbaacyt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/Tpmumps-3.0.4-qmaq4bnlxmspkyxz3igbhcqjvotsgle2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/tar-1.34-yqp7s6y4ps3d7y7op6iurk6ym64olp5r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/curl-8.4.0-ndpid6wx5szcxy7khf7rcizwlvls3crm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/expat-2.5.0-ak4xgnr5snbde44mdmaq7hccsdhfqj2r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/sqlite-3.43.2-hh74wtmfo353xeoottdo6mrxbt37mref
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ipopt-3.14.5-zcdfoa4kjyolyzmourdnoemrxgpvef2y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pmix-4.2.2-jmdek6jy6xadjvdywjhv3sbgvddbnnt4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/krb5-1.20.1-qds3gpytc56qzs7mjbmgnlp7egdy2nko
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/python-3.11.6-yfvpcojmeruv4nqy3j2et3bxxogcommh
==> Installing arborx-v1.1-t2ovlbzv3femhky3t7gpzwgh6uv2lft2 [55/74]
==> No binary for arborx-v1.1-t2ovlbzv3femhky3t7gpzwgh6uv2lft2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-t2ovlbzv3femhky3t7gpzwgh6uv2lft2
  Stage: 0.27s.  Cmake: 0.40s.  Build: 0.07s.  Install: 0.10s.  Post-install: 0.04s.  Total: 0.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arborx-v1.1-t2ovlbzv3femhky3t7gpzwgh6uv2lft2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssh-9.5p1-gyp5wlj4xvwpij6adumnur46fobmf62r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-numpy-1.26.2-e5p57nhsjjopbrgqkaqbqschhymq64os
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nlopt-2.7.0-s24jdb2oif2tpnoeap2x3vc5zusziz5g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arpack-ng-3.8.0-h2wt7xnvxwlv2txxa2t6nvkvnx3masxz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parallel-netcdf-1.12.3-orlghbso5j232o37ypcnf6cq2256aamc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hdf5-1.12.2-76zr4o4lg6atna23cflukh3xscuqznqa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parmetis-4.0.3-fehl5dztgwixkvaasomit5ovncnl2o6j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/armadillo-9.800.3-mfon6pqc2ea3keibox7v6exnfrh5ktnq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cgns-4.4.0-ppzlvzaxyaas3k536ofjxwkd7sibjrdy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/matio-1.5.17-566ueiokj57345v5vm7cxj6wiyhm5czy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netcdf-c-4.9.2-qm2ypjxr5opu4ou3cpfwjttfxd2qyya5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/superlu-dist-8.2.1-xw7d667lperhtcqiiaxb6akeibohb6hf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/trilinos-14.0.0-ju37avkq3jxixyx7dxcxo6sijbkiatgf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/moris-main-bxdcvxpt2trpuzcwcps2ekdomxhqhcbc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoengine-develop-blxhph6ijxwpjlng4swm4b3zzluftere
==> Installing platoanalyze-develop-p2pmh4rbt3nlksosvevh6kbtqu65x76y [73/74]
==> No binary for platoanalyze-develop-p2pmh4rbt3nlksosvevh6kbtqu65x76y found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-p2pmh4rbt3nlksosvevh6kbtqu65x76y
  Stage: 0.00s.  Cmake: 3.53s.  Build: 6m 44.87s.  Install: 0.85s.  Post-install: 0.26s.  Total: 6m 49.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoanalyze-develop-p2pmh4rbt3nlksosvevh6kbtqu65x76y
==> Installing morphormtests-main-pdgcmclc3kdipa4mup5wmz43fuyjb7ug [74/74]
==> No binary for morphormtests-main-pdgcmclc3kdipa4mup5wmz43fuyjb7ug found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> Error: ProcessError: Command exited with status 1:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt/bin/cmake' '-G' 'Unix Makefiles' '-DCMAKE_INSTALL_PREFIX:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/morphormtests-main-pdgcmclc3kdipa4mup5wmz43fuyjb7ug' '-DCMAKE_BUILD_TYPE:STRING=Release' '-DCMAKE_INTERPROCEDURAL_OPTIMIZATION:BOOL=OFF' '-DCMAKE_VERBOSE_MAKEFILE:BOOL=ON' '-DCMAKE_INSTALL_RPATH_USE_LINK_PATH:BOOL=ON' '-DCMAKE_INSTALL_RPATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/morphormtests-main-pdgcmclc3kdipa4mup5wmz43fuyjb7ug/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/morphormtests-main-pdgcmclc3kdipa4mup5wmz43fuyjb7ug/lib64;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hdf5-1.12.2-76zr4o4lg6atna23cflukh3xscuqznqa/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pmix-4.2.2-jmdek6jy6xadjvdywjhv3sbgvddbnnt4/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoanalyze-develop-p2pmh4rbt3nlksosvevh6kbtqu65x76y/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arborx-v1.1-t2ovlbzv3femhky3t7gpzwgh6uv2lft2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoengine-develop-blxhph6ijxwpjlng4swm4b3zzluftere/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/boost-1.83.0-umkige4amqitqqm5wk3ghm7bq3sdzxxm/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/googletest-1.12.1-5lio76lbcx5pe3kxaxolzq5dodar6maq/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ipopt-3.14.5-zcdfoa4kjyolyzmourdnoemrxgpvef2y/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/Tpmumps-3.0.4-qmaq4bnlxmspkyxz3igbhcqjvotsgle2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/moris-main-bxdcvxpt2trpuzcwcps2ekdomxhqhcbc/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/armadillo-9.800.3-mfon6pqc2ea3keibox7v6exnfrh5ktnq/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arpack-ng-3.8.0-h2wt7xnvxwlv2txxa2t6nvkvnx3masxz/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/superlu-5.3.0-eesxzjc5s3ggbamj4mbmbejrqjzfibtp/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/superlu-dist-8.2.1-xw7d667lperhtcqiiaxb6akeibohb6hf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parmetis-4.0.3-fehl5dztgwixkvaasomit5ovncnl2o6j/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/trilinos-14.0.0-ju37avkq3jxixyx7dxcxo6sijbkiatgf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cgns-4.4.0-ppzlvzaxyaas3k536ofjxwkd7sibjrdy/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/matio-1.5.17-566ueiokj57345v5vm7cxj6wiyhm5czy/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netcdf-c-4.9.2-qm2ypjxr5opu4ou3cpfwjttfxd2qyya5/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parallel-netcdf-1.12.3-orlghbso5j232o37ypcnf6cq2256aamc/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/suite-sparse-5.13.0-snppc34ypha2ogfxpvicbcs6zkbaacyt/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmp-6.2.1-oqqpkpre5cqf45db3covtgyrkunm3oaa/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/mpfr-4.2.0-7qgd5iqqkr7j2q7ipwcrqzxzltig3h6c/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nlopt-2.7.0-s24jdb2oif2tpnoeap2x3vc5zusziz5g/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pcre2-10.42-unwpgj7ydaqxyrfyis6s2z6ycj5xvxdh/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-numpy-1.26.2-e5p57nhsjjopbrgqkaqbqschhymq64os/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/python-3.11.6-yfvpcojmeruv4nqy3j2et3bxxogcommh/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/expat-2.5.0-ak4xgnr5snbde44mdmaq7hccsdhfqj2r/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libbsd-0.11.7-7rluwutril4s72v434cat3wz2a5hefkx/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libmd-1.0.4-hbdwwa2c7zg5yadgbnspu3wprf3sw545/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libffi-3.4.4-olkg6nfmhbbwaxyie7zwvk6sbv2e4el2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/sqlite-3.43.2-hh74wtmfo353xeoottdo6mrxbt37mref/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/util-linux-uuid-2.38.1-42idvzx3x5klulm7js5giyor7arylzqt/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm/lib64' '-DCMAKE_PREFIX_PATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoanalyze-develop-p2pmh4rbt3nlksosvevh6kbtqu65x76y;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoengine-develop-blxhph6ijxwpjlng4swm4b3zzluftere;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numdiff-5.9.0-iuybuxyyc2dyi45gd6olw5i4fpl3jw4g;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nlopt-2.7.0-s24jdb2oif2tpnoeap2x3vc5zusziz5g;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/swig-4.1.1-ldw2dat4o7llz66mpyfrhl6p7xy5js2q;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pcre2-10.42-unwpgj7ydaqxyrfyis6s2z6ycj5xvxdh;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-numpy-1.26.2-e5p57nhsjjopbrgqkaqbqschhymq64os;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/moris-main-bxdcvxpt2trpuzcwcps2ekdomxhqhcbc;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/trilinos-14.0.0-ju37avkq3jxixyx7dxcxo6sijbkiatgf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/suite-sparse-5.13.0-snppc34ypha2ogfxpvicbcs6zkbaacyt;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/mpfr-4.2.0-7qgd5iqqkr7j2q7ipwcrqzxzltig3h6c;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmp-6.2.1-oqqpkpre5cqf45db3covtgyrkunm3oaa;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netcdf-c-4.9.2-qm2ypjxr5opu4ou3cpfwjttfxd2qyya5;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parallel-netcdf-1.12.3-orlghbso5j232o37ypcnf6cq2256aamc;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/matio-1.5.17-566ueiokj57345v5vm7cxj6wiyhm5czy;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cgns-4.4.0-ppzlvzaxyaas3k536ofjxwkd7sibjrdy;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/superlu-dist-8.2.1-xw7d667lperhtcqiiaxb6akeibohb6hf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parmetis-4.0.3-fehl5dztgwixkvaasomit5ovncnl2o6j;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/eigen-3.4.0-6bwqagu34ualww2zwqts7bju44oj4v7u;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/armadillo-9.800.3-mfon6pqc2ea3keibox7v6exnfrh5ktnq;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/superlu-5.3.0-eesxzjc5s3ggbamj4mbmbejrqjzfibtp;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arpack-ng-3.8.0-h2wt7xnvxwlv2txxa2t6nvkvnx3masxz;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ipopt-3.14.5-zcdfoa4kjyolyzmourdnoemrxgpvef2y;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/Tpmumps-3.0.4-qmaq4bnlxmspkyxz3igbhcqjvotsgle2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/googletest-1.12.1-5lio76lbcx5pe3kxaxolzq5dodar6maq;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/boost-1.83.0-umkige4amqitqqm5wk3ghm7bq3sdzxxm;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arborx-v1.1-t2ovlbzv3femhky3t7gpzwgh6uv2lft2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hdf5-1.12.2-76zr4o4lg6atna23cflukh3xscuqznqa;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pmix-4.2.2-jmdek6jy6xadjvdywjhv3sbgvddbnnt4;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/python-3.11.6-yfvpcojmeruv4nqy3j2et3bxxogcommh;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/util-linux-uuid-2.38.1-42idvzx3x5klulm7js5giyor7arylzqt;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/sqlite-3.43.2-hh74wtmfo353xeoottdo6mrxbt37mref;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libffi-3.4.4-olkg6nfmhbbwaxyie7zwvk6sbv2e4el2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/tar-1.34-yqp7s6y4ps3d7y7op6iurk6ym64olp5r;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/expat-2.5.0-ak4xgnr5snbde44mdmaq7hccsdhfqj2r;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libbsd-0.11.7-7rluwutril4s72v434cat3wz2a5hefkx;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libmd-1.0.4-hbdwwa2c7zg5yadgbnspu3wprf3sw545;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmake-4.4.1-dbftlqgjbz7iblfmnumgj7egoxg6ushr;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob' '-DPLATO_DIR:FILEPATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoengine-develop-blxhph6ijxwpjlng4swm4b3zzluftere' '-DANALYZE=ON' '-DANALYZE_MPMD_BINARY=analyze_MPMD' '-DANALYZE_BINARY_DIR:FILEPATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoanalyze-develop-p2pmh4rbt3nlksosvevh6kbtqu65x76y' '-DSTK_ENABLED=ON' '-DESP_ENABLED=ON' '-DESP_LIB_DIR:PATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm/lib' '-DESP_INC_DIR:PATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm/include' '-DENABLE_PRUNE=ON' '-DCMAKE_C_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k/bin/mpicc' '-DCMAKE_CXX_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k/bin/mpic++' '-DCMAKE_Fortran_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k/bin/mpif90' '-DMPI_BASE_DIR:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.3-usjaxbewqj4wxg6telovudouotr52p2k' '-DSTK_ENABLED=ON' '/projects/NT_Morph/analyze'

1 error found in build log:
     54    -- Plato: Elliptic physics added
     55    -- Plato: Mechanical physics added
     56    -- Plato: Parabolic physics added
     57    -- Plato: Hyperbolic physics added
     58    -- Plato: Micromorphic physics added
     59    -- Plato: Helmholtz filter added
  >> 60    CMake Error at CMakeLists.txt:298 (MESSAGE):
     61      Cannot locate the executable for exodiff, exiting
     62    
     63    
     64    -- Configuring incomplete, errors occurred!
     65    ==> platoanalyze: Executing phase: 'build'
     66    ==> [2023-12-28-21:55:53.563119] 'make' '-j16'

See build log for details:
  /projects/NT_Morph/analyze/spack-build-out.txt

==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/analyze/spack-build-pdgcmcl

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-pdgcmcl
Test project /projects/NT_Morph/analyze/spack-build-pdgcmcl
No tests were found!!!
Building MORIS-Free Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk
 -   ysjwdbt  morphormtests@main%gcc@12.3.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
[+]  kw6dvez      ^cmake@3.27.9%gcc@12.3.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  ndpid6w          ^curl@8.4.0%gcc@12.3.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  cra5cfc              ^nghttp2@1.57.0%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  iaibfan              ^openssl@3.1.3%gcc@12.3.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  577jrhn                  ^ca-certificates-mozilla@2023-05-30%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tqqhncy          ^ncurses@6.4%gcc@12.3.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zv7dphq          ^zlib-ng@2.1.5%gcc@12.3.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2bbisvx      ^esp@121Lin%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  yfvpcoj          ^python@3.11.6%gcc@12.3.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  qjyv5lu              ^bzip2@1.0.8%gcc@12.3.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3inzsp3                  ^diffutils@3.9%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ak4xgnr              ^expat@2.5.0%gcc@12.3.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7rluwut                  ^libbsd@0.11.7%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hbdwwa2                      ^libmd@1.0.4%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pj3euxh              ^gdbm@1.23%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vlu67ct              ^gettext@0.22.4%gcc@12.3.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5eqg2uk                  ^libiconv@1.17%gcc@12.3.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  mzz7xkk                  ^libxml2@2.10.3%gcc@12.3.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  yqp7s6y                  ^tar@1.34%gcc@12.3.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  aekzyhh                      ^pigz@2.7%gcc@12.3.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  olkg6nf              ^libffi@3.4.4%gcc@12.3.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  ohusv66              ^libxcrypt@4.4.35%gcc@12.3.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  z43jy3x              ^readline@8.2%gcc@12.3.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  hh74wtm              ^sqlite@3.43.2%gcc@12.3.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  42idvzx              ^util-linux-uuid@2.38.1%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  p4n3eyb              ^xz@5.4.1%gcc@12.3.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  j7nhk3b      ^gcc-runtime@12.3.0%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  dbftlqg      ^gmake@4.4.1%gcc@12.3.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   53vynle      ^hdf5@1.12.2%gcc@12.3.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   q6vs3id          ^openmpi@4.1.6%gcc@12.3.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  34qhsex              ^hwloc@2.9.1%gcc@12.3.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  to7tc2q                  ^libpciaccess@0.17%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  swss4lt                      ^util-macros@1.19.3%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7gpjzvb              ^libevent@2.1.12%gcc@12.3.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lpa6ona                  ^autoconf@2.72%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jdy7ng7                  ^automake@1.16.5%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  54joiz5                  ^libtool@2.4.7%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ggkcpid              ^numactl@2.0.14%gcc@12.3.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  fnj2z5m                  ^m4@1.4.19%gcc@12.3.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  lidz3md                      ^libsigsegv@2.14%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gyp5wlj              ^openssh@9.5p1%gcc@12.3.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qds3gpy                  ^krb5@1.20.1%gcc@12.3.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lyflmk7                      ^bison@3.8.2%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fxsf47p                      ^findutils@4.9.0%gcc@12.3.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  gzsmfoa                  ^libedit@3.1-20210216%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rhqnotl              ^perl@5.38.0%gcc@12.3.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  3ba5wdp                  ^berkeley-db@18.1.40%gcc@12.3.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   urdu6sc              ^pmix@5.0.1%gcc@12.3.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  dwbj7y7          ^pkgconf@1.9.5%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l5n2hen      ^platoanalyze@develop%gcc@12.3.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
[+]  t2ovlbz          ^arborx@v1.1%gcc@12.3.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  666vcln          ^netlib-lapack@3.11.0%gcc@12.3.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vbf2hmw          ^trilinos@14.0.0%gcc@12.3.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   qyotnuf              ^cgns@4.4.0%gcc@12.3.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   cpfvscg              ^matio@1.5.17%gcc@12.3.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gmrwn4f              ^metis@5.1.0%gcc@12.3.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   w4igkk3              ^netcdf-c@4.9.2%gcc@12.3.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  gt3jxyc                  ^c-blosc@1.21.5%gcc@12.3.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ssz27xv                      ^lz4@1.9.4%gcc@12.3.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  jjwx6gw                      ^snappy@1.1.10%gcc@12.3.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vzdazug                  ^libaec@1.0.6%gcc@12.3.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  diejg24                  ^zstd@1.5.5%gcc@12.3.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  uss52ue              ^openblas@0.3.25%gcc@12.3.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   woialx4              ^parallel-netcdf@1.12.3%gcc@12.3.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   biuo7wk              ^parmetis@4.0.3%gcc@12.3.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  hgupxhr              ^zlib@1.3%gcc@12.3.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   yzmnlew      ^platoengine@develop%gcc@12.3.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   fglvgpa          ^boost@1.83.0%gcc@12.3.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  5lio76l          ^googletest@1.12.1%gcc@12.3.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  zcdfoa4          ^ipopt@3.14.5%gcc@12.3.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qmaq4bn              ^Tpmumps@3.0.4%gcc@12.3.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  s24jdb2          ^nlopt@2.7.0%gcc@12.3.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ldw2dat              ^swig@4.1.1%gcc@12.3.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  unwpgj7                  ^pcre2@10.42%gcc@12.3.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  iuybuxy          ^numdiff@5.9.0%gcc@12.3.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e5p57nh          ^py-numpy@1.26.2%gcc@12.3.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  7qr24kz              ^ninja@1.11.1%gcc@12.3.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  6kuhkaq                  ^re2c@2.2%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  y6x3zwg              ^py-cython@3.0.4%gcc@12.3.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  g7qsgcu                  ^py-setuptools@68.0.0%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  e32qatj              ^py-pip@23.1.2%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  opvyevj              ^py-pyproject-metadata@0.7.1%gcc@12.3.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  642q3uq                  ^py-packaging@23.1%gcc@12.3.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  pwymwvx                      ^py-flit-core@3.9.0%gcc@12.3.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  i4e64xe              ^py-wheel@0.41.2%gcc@12.3.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nghttp2-1.57.0-cra5cfcafvqsbijdky2wnehtnxvcjo55
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libsigsegv-2.14-lidz3mdbcwxwqcepd2vfphfimd4jnpjh
==> Installing boost-1.83.0-fglvgpahltsxntv2dtilkd6wkvpar75l [8/69]
==> No binary for boost-1.83.0-fglvgpahltsxntv2dtilkd6wkvpar75l found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-fglvgpahltsxntv2dtilkd6wkvpar75l
  Stage: 16.71s.  Install: 49.84s.  Post-install: 1.75s.  Total: 1m 8.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/boost-1.83.0-fglvgpahltsxntv2dtilkd6wkvpar75l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pkgconf-1.9.5-dwbj7y7m2heyskr6vcaykvltpzqiticl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/googletest-1.12.1-5lio76lbcx5pe3kxaxolzq5dodar6maq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arborx-v1.1-t2ovlbzv3femhky3t7gpzwgh6uv2lft2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmake-4.4.1-dbftlqgjbz7iblfmnumgj7egoxg6ushr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pigz-2.7-aekzyhhxojyfsxkbgnzbusjdjhfcn4dm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/m4-1.4.19-fnj2z5mrhx6mydo7vkkj5jg5a64fufzw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/Tpmumps-3.0.4-qmaq4bnlxmspkyxz3igbhcqjvotsgle2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/util-linux-uuid-2.38.1-42idvzx3x5klulm7js5giyor7arylzqt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numdiff-5.9.0-iuybuxyyc2dyi45gd6olw5i4fpl3jw4g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libffi-3.4.4-olkg6nfmhbbwaxyie7zwvk6sbv2e4el2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libmd-1.0.4-hbdwwa2c7zg5yadgbnspu3wprf3sw545
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pcre2-10.42-unwpgj7ydaqxyrfyis6s2z6ycj5xvxdh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/berkeley-db-18.1.40-3ba5wdp7t4w26p64qec6ircqtsd27zdp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/tar-1.34-yqp7s6y4ps3d7y7op6iurk6ym64olp5r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/curl-8.4.0-ndpid6wx5szcxy7khf7rcizwlvls3crm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ipopt-3.14.5-zcdfoa4kjyolyzmourdnoemrxgpvef2y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libedit-3.1-20210216-gzsmfoaiff32fl5ebozrrkwfemrxzsyd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libbsd-0.11.7-7rluwutril4s72v434cat3wz2a5hefkx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/swig-4.1.1-ldw2dat4o7llz66mpyfrhl6p7xy5js2q
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/sqlite-3.43.2-hh74wtmfo353xeoottdo6mrxbt37mref
==> Installing pmix-5.0.1-urdu6scavsrcd7zqzeyojrlu6i6zza2t [50/69]
==> No binary for pmix-5.0.1-urdu6scavsrcd7zqzeyojrlu6i6zza2t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-urdu6scavsrcd7zqzeyojrlu6i6zza2t
  Stage: 1.09s.  Autoreconf: 0.00s.  Configure: 39.84s.  Build: 1m 10.94s.  Install: 6.75s.  Post-install: 0.10s.  Total: 1m 58.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pmix-5.0.1-urdu6scavsrcd7zqzeyojrlu6i6zza2t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/expat-2.5.0-ak4xgnr5snbde44mdmaq7hccsdhfqj2r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/krb5-1.20.1-qds3gpytc56qzs7mjbmgnlp7egdy2nko
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/perl-5.38.0-rhqnotlj24y6r4z3cyerpklz2hsdxstm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/python-3.11.6-yfvpcojmeruv4nqy3j2et3bxxogcommh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssh-9.5p1-gyp5wlj4xvwpij6adumnur46fobmf62r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-numpy-1.26.2-e5p57nhsjjopbrgqkaqbqschhymq64os
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm
==> Installing openmpi-4.1.6-q6vs3id2sybj4nbaxoikcz2ipdpnudnr [58/69]
==> No binary for openmpi-4.1.6-q6vs3id2sybj4nbaxoikcz2ipdpnudnr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f7/f740994485516deb63b5311af122c265179f5328a0d857a567b85db00b11e415.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-q6vs3id2sybj4nbaxoikcz2ipdpnudnr
  Stage: 2.76s.  Autoreconf: 0.00s.  Configure: 3m 46.04s.  Build: 3m 34.19s.  Install: 26.46s.  Post-install: 0.13s.  Total: 7m 49.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.6-q6vs3id2sybj4nbaxoikcz2ipdpnudnr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nlopt-2.7.0-s24jdb2oif2tpnoeap2x3vc5zusziz5g
==> Installing hdf5-1.12.2-53vynleirs7c3ww7qgycbdomcsmeu7yl [60/69]
==> No binary for hdf5-1.12.2-53vynleirs7c3ww7qgycbdomcsmeu7yl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-53vynleirs7c3ww7qgycbdomcsmeu7yl
  Stage: 0.28s.  Cmake: 30.05s.  Build: 25.70s.  Install: 0.71s.  Post-install: 0.18s.  Total: 57.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hdf5-1.12.2-53vynleirs7c3ww7qgycbdomcsmeu7yl
==> Installing parmetis-4.0.3-biuo7wkzldcuo5lvtvozyq2wac3qijdj [61/69]
==> No binary for parmetis-4.0.3-biuo7wkzldcuo5lvtvozyq2wac3qijdj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-biuo7wkzldcuo5lvtvozyq2wac3qijdj
  Stage: 0.12s.  Cmake: 0.95s.  Build: 1.73s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parmetis-4.0.3-biuo7wkzldcuo5lvtvozyq2wac3qijdj
==> Installing parallel-netcdf-1.12.3-woialx4qyeefxxd34kxwxzlpdaj7teoo [62/69]
==> No binary for parallel-netcdf-1.12.3-woialx4qyeefxxd34kxwxzlpdaj7teoo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-woialx4qyeefxxd34kxwxzlpdaj7teoo
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 33.25s.  Build: 36.30s.  Install: 1.67s.  Post-install: 0.11s.  Total: 1m 11.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parallel-netcdf-1.12.3-woialx4qyeefxxd34kxwxzlpdaj7teoo
==> Installing cgns-4.4.0-qyotnufxbtmalxifl57kplgpgrwmelwa [63/69]
==> No binary for cgns-4.4.0-qyotnufxbtmalxifl57kplgpgrwmelwa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-qyotnufxbtmalxifl57kplgpgrwmelwa
  Stage: 0.07s.  Cmake: 2.68s.  Build: 30.22s.  Install: 0.32s.  Post-install: 0.05s.  Total: 33.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cgns-4.4.0-qyotnufxbtmalxifl57kplgpgrwmelwa
==> Installing matio-1.5.17-cpfvscg5jgy6noi2jauka44jtnilo6dy [64/69]
==> No binary for matio-1.5.17-cpfvscg5jgy6noi2jauka44jtnilo6dy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-cpfvscg5jgy6noi2jauka44jtnilo6dy
  Stage: 0.16s.  Autoreconf: 0.01s.  Configure: 10.25s.  Build: 18.02s.  Install: 0.39s.  Post-install: 0.09s.  Total: 29.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/matio-1.5.17-cpfvscg5jgy6noi2jauka44jtnilo6dy
==> Installing netcdf-c-4.9.2-w4igkk3sanb2zny2icqetdgqg3b56j3v [65/69]
==> No binary for netcdf-c-4.9.2-w4igkk3sanb2zny2icqetdgqg3b56j3v found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-w4igkk3sanb2zny2icqetdgqg3b56j3v
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 31.03s.  Build: 17.29s.  Install: 2.04s.  Post-install: 0.06s.  Total: 50.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netcdf-c-4.9.2-w4igkk3sanb2zny2icqetdgqg3b56j3v
==> Installing trilinos-14.0.0-vbf2hmw4vr55eddgeksbnz7pwtaerk35 [66/69]
==> No binary for trilinos-14.0.0-vbf2hmw4vr55eddgeksbnz7pwtaerk35 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-vbf2hmw4vr55eddgeksbnz7pwtaerk35
  Stage: 2.76s.  Cmake: 18.83s.  Build: 11m 30.83s.  Install: 3.57s.  Post-install: 1.01s.  Total: 11m 57.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/trilinos-14.0.0-vbf2hmw4vr55eddgeksbnz7pwtaerk35
==> Installing platoengine-develop-yzmnlewde7s4kvchguzdx2tsa36nkyge [67/69]
==> No binary for platoengine-develop-yzmnlewde7s4kvchguzdx2tsa36nkyge found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-yzmnlewde7s4kvchguzdx2tsa36nkyge
  Stage: 0.00s.  Cmake: 5.71s.  Build: 1m 50.16s.  Install: 0.61s.  Post-install: 0.21s.  Total: 1m 56.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoengine-develop-yzmnlewde7s4kvchguzdx2tsa36nkyge
==> Installing platoanalyze-develop-l5n2henhfpdh6rwnuav3ntp6dr4rj7rt [68/69]
==> No binary for platoanalyze-develop-l5n2henhfpdh6rwnuav3ntp6dr4rj7rt found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-l5n2henhfpdh6rwnuav3ntp6dr4rj7rt
  Stage: 0.00s.  Cmake: 3.18s.  Build: 6m 41.59s.  Install: 0.80s.  Post-install: 0.23s.  Total: 6m 46.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoanalyze-develop-l5n2henhfpdh6rwnuav3ntp6dr4rj7rt
==> Installing morphormtests-main-ysjwdbtfbpbaosvwevyzm2pf3gf3rydw [69/69]
==> No binary for morphormtests-main-ysjwdbtfbpbaosvwevyzm2pf3gf3rydw found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> Error: ProcessError: Command exited with status 1:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt/bin/cmake' '-G' 'Unix Makefiles' '-DCMAKE_INSTALL_PREFIX:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/morphormtests-main-ysjwdbtfbpbaosvwevyzm2pf3gf3rydw' '-DCMAKE_BUILD_TYPE:STRING=Release' '-DCMAKE_INTERPROCEDURAL_OPTIMIZATION:BOOL=OFF' '-DCMAKE_VERBOSE_MAKEFILE:BOOL=ON' '-DCMAKE_INSTALL_RPATH_USE_LINK_PATH:BOOL=ON' '-DCMAKE_INSTALL_RPATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/morphormtests-main-ysjwdbtfbpbaosvwevyzm2pf3gf3rydw/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/morphormtests-main-ysjwdbtfbpbaosvwevyzm2pf3gf3rydw/lib64;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hdf5-1.12.2-53vynleirs7c3ww7qgycbdomcsmeu7yl/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.6-q6vs3id2sybj4nbaxoikcz2ipdpnudnr/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pmix-5.0.1-urdu6scavsrcd7zqzeyojrlu6i6zza2t/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoanalyze-develop-l5n2henhfpdh6rwnuav3ntp6dr4rj7rt/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arborx-v1.1-t2ovlbzv3femhky3t7gpzwgh6uv2lft2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoengine-develop-yzmnlewde7s4kvchguzdx2tsa36nkyge/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/boost-1.83.0-fglvgpahltsxntv2dtilkd6wkvpar75l/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/googletest-1.12.1-5lio76lbcx5pe3kxaxolzq5dodar6maq/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ipopt-3.14.5-zcdfoa4kjyolyzmourdnoemrxgpvef2y/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/Tpmumps-3.0.4-qmaq4bnlxmspkyxz3igbhcqjvotsgle2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nlopt-2.7.0-s24jdb2oif2tpnoeap2x3vc5zusziz5g/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pcre2-10.42-unwpgj7ydaqxyrfyis6s2z6ycj5xvxdh/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-numpy-1.26.2-e5p57nhsjjopbrgqkaqbqschhymq64os/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/python-3.11.6-yfvpcojmeruv4nqy3j2et3bxxogcommh/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/expat-2.5.0-ak4xgnr5snbde44mdmaq7hccsdhfqj2r/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libbsd-0.11.7-7rluwutril4s72v434cat3wz2a5hefkx/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libmd-1.0.4-hbdwwa2c7zg5yadgbnspu3wprf3sw545/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libffi-3.4.4-olkg6nfmhbbwaxyie7zwvk6sbv2e4el2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/sqlite-3.43.2-hh74wtmfo353xeoottdo6mrxbt37mref/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/util-linux-uuid-2.38.1-42idvzx3x5klulm7js5giyor7arylzqt/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/trilinos-14.0.0-vbf2hmw4vr55eddgeksbnz7pwtaerk35/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cgns-4.4.0-qyotnufxbtmalxifl57kplgpgrwmelwa/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/matio-1.5.17-cpfvscg5jgy6noi2jauka44jtnilo6dy/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netcdf-c-4.9.2-w4igkk3sanb2zny2icqetdgqg3b56j3v/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parallel-netcdf-1.12.3-woialx4qyeefxxd34kxwxzlpdaj7teoo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parmetis-4.0.3-biuo7wkzldcuo5lvtvozyq2wac3qijdj/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm/lib64' '-DCMAKE_PREFIX_PATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoanalyze-develop-l5n2henhfpdh6rwnuav3ntp6dr4rj7rt;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoengine-develop-yzmnlewde7s4kvchguzdx2tsa36nkyge;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/trilinos-14.0.0-vbf2hmw4vr55eddgeksbnz7pwtaerk35;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-1.3-hgupxhrgdcno6w6tbocfhczr5stxiwtb;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parmetis-4.0.3-biuo7wkzldcuo5lvtvozyq2wac3qijdj;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netcdf-c-4.9.2-w4igkk3sanb2zny2icqetdgqg3b56j3v;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/parallel-netcdf-1.12.3-woialx4qyeefxxd34kxwxzlpdaj7teoo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libaec-1.0.6-vzdazug4f4twv4nz4moqw7hogrligh26;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/c-blosc-1.21.5-gt3jxycfcpsbytqp5zf6wc6ohdif42qo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/snappy-1.1.10-jjwx6gwwpghsol6z3gqbjy23dpfuf7ma;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/lz4-1.9.4-ssz27xvdkotr5pontx73zmwvnysoocw3;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/matio-1.5.17-cpfvscg5jgy6noi2jauka44jtnilo6dy;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cgns-4.4.0-qyotnufxbtmalxifl57kplgpgrwmelwa;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numdiff-5.9.0-iuybuxyyc2dyi45gd6olw5i4fpl3jw4g;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/nlopt-2.7.0-s24jdb2oif2tpnoeap2x3vc5zusziz5g;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/swig-4.1.1-ldw2dat4o7llz66mpyfrhl6p7xy5js2q;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pcre2-10.42-unwpgj7ydaqxyrfyis6s2z6ycj5xvxdh;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/py-numpy-1.26.2-e5p57nhsjjopbrgqkaqbqschhymq64os;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ipopt-3.14.5-zcdfoa4kjyolyzmourdnoemrxgpvef2y;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/Tpmumps-3.0.4-qmaq4bnlxmspkyxz3igbhcqjvotsgle2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openblas-0.3.25-uss52uejqsig6rw7d4i6xxoq7bt23trf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/metis-5.1.0-gmrwn4fleh2z4pdfo33kawmxoi2xcuyf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/googletest-1.12.1-5lio76lbcx5pe3kxaxolzq5dodar6maq;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/boost-1.83.0-fglvgpahltsxntv2dtilkd6wkvpar75l;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/netlib-lapack-3.11.0-666vclnljyvt4767jpjqwqm53zs7kptm;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/arborx-v1.1-t2ovlbzv3femhky3t7gpzwgh6uv2lft2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hdf5-1.12.2-53vynleirs7c3ww7qgycbdomcsmeu7yl;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.6-q6vs3id2sybj4nbaxoikcz2ipdpnudnr;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/pmix-5.0.1-urdu6scavsrcd7zqzeyojrlu6i6zza2t;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/numactl-2.0.14-ggkcpidoaiej2z6j5neahdeq2njwgooh;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libevent-2.1.12-7gpjzvb5dphl26tmy623olebcxei3bql;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/hwloc-2.9.1-34qhsexwls2s43mkrlqyrerjespa2u7f;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libpciaccess-0.17-to7tc2q3j54kj5ty3u2se7lrtxbzb2ss;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/python-3.11.6-yfvpcojmeruv4nqy3j2et3bxxogcommh;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/util-linux-uuid-2.38.1-42idvzx3x5klulm7js5giyor7arylzqt;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/sqlite-3.43.2-hh74wtmfo353xeoottdo6mrxbt37mref;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxcrypt-4.4.35-ohusv6674ozhrncjkhahhnnipr7ry4ed;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libffi-3.4.4-olkg6nfmhbbwaxyie7zwvk6sbv2e4el2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gettext-0.22.4-vlu67ctmr7ar7aax2j2t7tx32j7b7tpk;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/tar-1.34-yqp7s6y4ps3d7y7op6iurk6ym64olp5r;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zstd-1.5.5-diejg24zcpmksmcsoaeuasr5gklkxqrw;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libxml2-2.10.3-mzz7xkk6yuqkfehngqsyrymq3jtj4mfk;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/xz-5.4.1-p4n3eybvhzszojs2gliv2sewj5lkoeoi;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/expat-2.5.0-ak4xgnr5snbde44mdmaq7hccsdhfqj2r;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libbsd-0.11.7-7rluwutril4s72v434cat3wz2a5hefkx;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libmd-1.0.4-hbdwwa2c7zg5yadgbnspu3wprf3sw545;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/cmake-3.27.9-kw6dvezjopcoz4hh5m7blpdlwqo6osjt;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openssl-3.1.3-iaibfan27iwosntljkl3nkx2wz4kkrwm;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/zlib-ng-2.1.5-zv7dphqek4phsdmmywbtyc264dydpteo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gdbm-1.23-pj3euxhxnb4pbyeygkipxebid4kghwuo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/readline-8.2-z43jy3x4s437vkimbm3le3q5hd73fli5;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/ncurses-6.4-tqqhncy6o5k7fsamsvqt3egyqixhe3hv;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/bzip2-1.0.8-qjyv5luu6qjrcnnujwgnccgsa6gjg7dj;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/libiconv-1.17-5eqg2ukqszirngausbhzsilj2vyeccpk;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gmake-4.4.1-dbftlqgjbz7iblfmnumgj7egoxg6ushr;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/gcc-runtime-12.3.0-j7nhk3btm7yjvhpsdt67ab3j46qqjfob' '-DPLATO_DIR:FILEPATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoengine-develop-yzmnlewde7s4kvchguzdx2tsa36nkyge' '-DANALYZE=ON' '-DANALYZE_MPMD_BINARY=analyze_MPMD' '-DANALYZE_BINARY_DIR:FILEPATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/platoanalyze-develop-l5n2henhfpdh6rwnuav3ntp6dr4rj7rt' '-DSTK_ENABLED=ON' '-DESP_ENABLED=ON' '-DESP_LIB_DIR:PATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm/lib' '-DESP_INC_DIR:PATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/esp-121Lin-2bbisvxcbgh2detwvtb34yrv7ohhdhqm/include' '-DENABLE_PRUNE=ON' '-DCMAKE_C_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.6-q6vs3id2sybj4nbaxoikcz2ipdpnudnr/bin/mpicc' '-DCMAKE_CXX_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.6-q6vs3id2sybj4nbaxoikcz2ipdpnudnr/bin/mpic++' '-DCMAKE_Fortran_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.6-q6vs3id2sybj4nbaxoikcz2ipdpnudnr/bin/mpif90' '-DMPI_BASE_DIR:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-12.3.0/openmpi-4.1.6-q6vs3id2sybj4nbaxoikcz2ipdpnudnr' '-DSTK_ENABLED=ON' '/projects/NT_Morph/analyze'

1 error found in build log:
     54    -- Plato: Elliptic physics added
     55    -- Plato: Mechanical physics added
     56    -- Plato: Parabolic physics added
     57    -- Plato: Hyperbolic physics added
     58    -- Plato: Micromorphic physics added
     59    -- Plato: Helmholtz filter added
  >> 60    CMake Error at CMakeLists.txt:298 (MESSAGE):
     61      Cannot locate the executable for exodiff, exiting
     62    
     63    
     64    -- Configuring incomplete, errors occurred!
     65    ==> platoanalyze: Executing phase: 'build'
     66    ==> [2023-12-28-22:33:07.992505] 'make' '-j16'

See build log for details:
  /projects/NT_Morph/analyze/spack-build-out.txt

==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/analyze/spack-build-ysjwdbt

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-ysjwdbt
Test project /projects/NT_Morph/analyze/spack-build-ysjwdbt
No tests were found!!!
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Error: concretization failed for the following reasons:

   1. trilinos: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
   2. platoengine: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
   3. platoanalyze: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
   4. hwloc: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
   5. amgx: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
   6. trilinos: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
        required because conflict applies to spec +cuda ^cuda@:11.8~allow-unsupported-compilers 
          required because trilinos depends on cuda@11.1: when cuda_arch=86 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
                required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoengine depends on cuda@11.1: when cuda_arch=86 
          required because platoanalyze depends on cuda@11.1: when cuda_arch=86 
          required because amgx depends on cuda@11.1: when cuda_arch=86 
            required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
          required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
          required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
          required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
          required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
          required because platoengine depends on trilinos+boost+stk when +stk 
          required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
          required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
          required because platoanalyze depends on trilinos+pamgen when +geometry 
          required because platoanalyze depends on trilinos+tacho when +tacho 
          required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because conflict is triggered when %gcc@12: 
          required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
            required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoanalyze depends on platoengine+esp when +esp 
            required because platoanalyze depends on platoengine+geometry when +geometry 
            required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
            required because platoanalyze depends on platoengine+expy when +python 
            required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
          required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
          required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
          required because platoengine depends on trilinos+boost+stk when +stk 
          required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
          required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
          required because platoanalyze depends on trilinos+pamgen when +geometry 
          required because platoanalyze depends on trilinos+tacho when +tacho 
          required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
   7. platoengine: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
        required because conflict is triggered when %gcc@12: 
          required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoanalyze depends on platoengine+esp when +esp 
          required because platoanalyze depends on platoengine+geometry when +geometry 
          required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
          required because platoanalyze depends on platoengine+expy when +python 
          required because platoanalyze depends on platoengine+expy when +verificationtests 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because conflict applies to spec +cuda ^cuda@:11.8~allow-unsupported-compilers 
          required because trilinos depends on cuda@11.1: when cuda_arch=86 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
                required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoengine depends on cuda@11.1: when cuda_arch=86 
          required because platoanalyze depends on cuda@11.1: when cuda_arch=86 
          required because amgx depends on cuda@11.1: when cuda_arch=86 
            required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
          required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
          required because platoanalyze depends on platoengine+esp when +esp 
          required because platoanalyze depends on platoengine+geometry when +geometry 
          required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
          required because platoanalyze depends on platoengine+expy when +python 
          required because platoanalyze depends on platoengine+expy when +verificationtests 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
   8. platoanalyze: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
        required because conflict is triggered when %gcc@12: 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because conflict applies to spec +cuda ^cuda@:11.8~allow-unsupported-compilers 
          required because trilinos depends on cuda@11.1: when cuda_arch=86 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
                required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoengine depends on cuda@11.1: when cuda_arch=86 
          required because platoanalyze depends on cuda@11.1: when cuda_arch=86 
          required because amgx depends on cuda@11.1: when cuda_arch=86 
            required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
   9. hwloc: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
        required because conflict applies to spec +cuda ^cuda@:11.8~allow-unsupported-compilers 
          required because trilinos depends on cuda@11.1: when cuda_arch=86 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
                required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoengine depends on cuda@11.1: when cuda_arch=86 
          required because platoanalyze depends on cuda@11.1: when cuda_arch=86 
          required because amgx depends on cuda@11.1: when cuda_arch=86 
            required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
          required because trilinos depends on hwloc+cuda when @13:+cuda+kokkos 
          required because pmix depends on hwloc@1.11:1,2: when @3: 
            required because openmpi depends on pmix@3.2: when @4:~internal-pmix 
          required because openmpi depends on hwloc@2: when @4:~internal-hwloc 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because conflict is triggered when %gcc@12: 
          required because trilinos depends on hwloc+cuda when @13:+cuda+kokkos 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
                required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because pmix depends on hwloc@1.11:1,2: when @3: 
            required because openmpi depends on pmix@3.2: when @4:~internal-pmix 
          required because openmpi depends on hwloc@2: when @4:~internal-hwloc 
   10. amgx: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
        required because conflict applies to spec +cuda ^cuda@:11.8~allow-unsupported-compilers 
          required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because trilinos depends on cuda@11.1: when cuda_arch=86 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
          required because platoengine depends on cuda@11.1: when cuda_arch=86 
          required because platoanalyze depends on cuda@11.1: when cuda_arch=86 
          required because amgx depends on cuda@11.1: when cuda_arch=86 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because conflict is triggered when %gcc@12: 
          required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
==> Error: concretization failed for the following reasons:

   1. trilinos: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
   2. platoengine: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
   3. platoanalyze: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
   4. hwloc: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
   5. amgx: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
   6. trilinos: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
        required because conflict is triggered when %gcc@12: 
          required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
            required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoanalyze depends on platoengine+esp when +esp 
            required because platoanalyze depends on platoengine+geometry when +geometry 
            required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
            required because platoanalyze depends on platoengine+expy when +python 
            required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
          required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
          required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
          required because platoengine depends on trilinos+boost+stk when +stk 
          required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
          required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
          required because platoanalyze depends on trilinos+pamgen when +geometry 
          required because platoanalyze depends on trilinos+tacho when +tacho 
          required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because conflict applies to spec +cuda ^cuda@:11.8~allow-unsupported-compilers 
          required because trilinos depends on cuda@11.1: when cuda_arch=86 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
                required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoengine depends on cuda@11.1: when cuda_arch=86 
          required because platoanalyze depends on cuda@11.1: when cuda_arch=86 
          required because amgx depends on cuda@11.1: when cuda_arch=86 
            required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
          required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
          required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
          required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
          required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
          required because platoengine depends on trilinos+boost+stk when +stk 
          required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
          required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
          required because platoanalyze depends on trilinos+pamgen when +geometry 
          required because platoanalyze depends on trilinos+tacho when +tacho 
          required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
   7. platoengine: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
        required because conflict is triggered when %gcc@12: 
          required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoanalyze depends on platoengine+esp when +esp 
          required because platoanalyze depends on platoengine+geometry when +geometry 
          required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
          required because platoanalyze depends on platoengine+expy when +python 
          required because platoanalyze depends on platoengine+expy when +verificationtests 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because conflict applies to spec +cuda ^cuda@:11.8~allow-unsupported-compilers 
          required because trilinos depends on cuda@11.1: when cuda_arch=86 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
                required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoengine depends on cuda@11.1: when cuda_arch=86 
          required because platoanalyze depends on cuda@11.1: when cuda_arch=86 
          required because amgx depends on cuda@11.1: when cuda_arch=86 
            required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
          required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
          required because platoanalyze depends on platoengine+esp when +esp 
          required because platoanalyze depends on platoengine+geometry when +geometry 
          required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
          required because platoanalyze depends on platoengine+expy when +python 
          required because platoanalyze depends on platoengine+expy when +verificationtests 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
   8. platoanalyze: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
        required because conflict applies to spec +cuda ^cuda@:11.8~allow-unsupported-compilers 
          required because trilinos depends on cuda@11.1: when cuda_arch=86 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
                required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoengine depends on cuda@11.1: when cuda_arch=86 
          required because platoanalyze depends on cuda@11.1: when cuda_arch=86 
          required because amgx depends on cuda@11.1: when cuda_arch=86 
            required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because conflict is triggered when %gcc@12: 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
   9. hwloc: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
        required because conflict is triggered when %gcc@12: 
          required because trilinos depends on hwloc+cuda when @13:+cuda+kokkos 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
                required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because pmix depends on hwloc@1.11:1,2: when @3: 
            required because openmpi depends on pmix@3.2: when @4:~internal-pmix 
          required because openmpi depends on hwloc@2: when @4:~internal-hwloc 
        required because conflict applies to spec +cuda ^cuda@:11.8~allow-unsupported-compilers 
          required because trilinos depends on cuda@11.1: when cuda_arch=86 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
                required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
              required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoengine depends on cuda@11.1: when cuda_arch=86 
          required because platoanalyze depends on cuda@11.1: when cuda_arch=86 
          required because amgx depends on cuda@11.1: when cuda_arch=86 
            required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
          required because trilinos depends on hwloc+cuda when @13:+cuda+kokkos 
          required because pmix depends on hwloc@1.11:1,2: when @3: 
            required because openmpi depends on pmix@3.2: when @4:~internal-pmix 
          required because openmpi depends on hwloc@2: when @4:~internal-hwloc 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
   10. amgx: '%gcc@12:' conflicts with '+cuda ^cuda@:11.8~allow-unsupported-compilers'
        required because conflict applies to spec +cuda ^cuda@:11.8~allow-unsupported-compilers 
          required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because trilinos depends on cuda@11.1: when cuda_arch=86 
            required because platoengine depends on trilinos@14.0.0+chaco+exodus+intrepid~mumps+shards gotype=int 
              required because platoanalyze depends on platoengine+cuda~dakota cuda_arch=86 when +cuda+mpmd 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because platoengine depends on trilinos+cuda~mumps+wrapper when +cuda 
            required because platoengine depends on trilinos+boost+intrepid2+minitensor+pamgen when +geometry 
            required because platoengine depends on trilinos+boost+percept+stk+zoltan when +prune 
            required because platoengine depends on trilinos+boost+stk when +stk 
            required because platoanalyze depends on trilinos@14.0.0+exodus+kokkos+kokkoskernels gotype=int 
            required because platoanalyze depends on trilinos+cuda~mumps+wrapper cuda_arch=86 when +cuda 
            required because platoanalyze depends on trilinos+pamgen when +geometry 
            required because platoanalyze depends on trilinos+tacho when +tacho 
            required because platoanalyze depends on trilinos+amesos2+belos+ifpack2+muelu+tpetra+zoltan2 when +tpetra 
          required because platoengine depends on cuda@11.1: when cuda_arch=86 
          required because platoanalyze depends on cuda@11.1: when cuda_arch=86 
          required because amgx depends on cuda@11.1: when cuda_arch=86 
          required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because conflict is triggered when %gcc@12: 
          required because platoanalyze depends on amgx cuda_arch=86 when +cuda 
            required because morphormtests@main ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra cuda_arch=86 ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing~xtk cuda_arch=86 ^trilinos@14.0.0+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 

Test location is /projects/NT_Morph/analyze/spack-build-ysjwdbt

Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-ysjwdbt
Test project /projects/NT_Morph/analyze/spack-build-ysjwdbt
No tests were found!!!
/projects/NT_Morph
On branch working
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   Details/nightly_test.md
	modified:   build.md
	modified:   builddate.md
	modified:   cudabuild.md
	modified:   mfbuild.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	Details/CUDAMorphorm_tests.md
	Details/MFMorphorm_tests.md
	Details/Morphorm_tests.md
	cudamorphormtests.md
	mfmorphormtests.md
	morphormtests.md

no changes added to commit (use "git add" and/or "git commit -a")
origin	git@github.com:morphorm22/engine.wiki.git (fetch)
origin	git@github.com:morphorm22/engine.wiki.git (push)
[working 8d5bed0] Thu Dec 28 10:42:15 PM MST 2023
 11 files changed, 2056 insertions(+), 2523 deletions(-)
 create mode 100644 Details/CUDAMorphorm_tests.md
 create mode 100644 Details/MFMorphorm_tests.md
 create mode 100644 Details/Morphorm_tests.md
 rewrite Details/nightly_test.md (68%)
 create mode 100644 cudamorphormtests.md
 create mode 100644 mfmorphormtests.md
 create mode 100644 morphormtests.md
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
Already up to date.
Switched to branch 'working'
Current branch working is up to date.
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
[KSuccessfully rebased and updated refs/heads/master.
To github.com:morphorm22/engine.wiki.git
   41932e6..8d5bed0  master -> master
Deleted branch working (was 8d5bed0).
