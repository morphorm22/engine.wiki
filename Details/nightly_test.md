Cloning into 'spack'...
Cloning into 'engine'...
Updating files:  90% (1186/1310)Updating files:  91% (1193/1310)Updating files:  92% (1206/1310)Updating files:  93% (1219/1310)Updating files:  94% (1232/1310)Updating files:  95% (1245/1310)Updating files:  96% (1258/1310)Updating files:  97% (1271/1310)Updating files:  98% (1284/1310)Updating files:  99% (1297/1310)Updating files: 100% (1310/1310)Updating files: 100% (1310/1310), done.
Cloning into 'analyze'...
Cloning into 'moris'...
Switched to a new branch 'moris_build_dry_run'
Branch 'moris_build_dry_run' set up to track remote branch 'moris_build_dry_run' from 'origin'.
Switched to a new branch 'morp_full_lib'
Branch 'morp_full_lib' set up to track remote branch 'morp_full_lib' from 'origin'.
==> Created environment in /projects/NT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/NT_Morph
==> gcc@9.5.0 has been removed
==> gcc@12.3.0 has been removed
==> Added repo with namespace 'plato'.
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^cmake@3.26.3 ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk ^trilinos~mumps to environment /projects/NT_Morph
==> Configuring spec platoengine@=develop for development at path engine
==> Configuring spec platoanalyze@=develop for development at path analyze
==> Configuring spec moris@=main for development at path moris
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^cmake@3.26.3 ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk ^trilinos~mumps
 -   hcjtbff  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   rz7refl      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   wganlh7      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   mckhexk          ^curl@8.1.2%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   hcq6m7v              ^nghttp2@1.52.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iiudiih          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   35jd4uc          ^zlib-ng@2.1.3%gcc@11.4.0+compat+opt build_system=autotools patches=299b958,ae9077a,b692621 arch=linux-ubuntu22.04-cascadelake
 -   abj6e6k      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cdhpup5      ^gmake@4.4.1%gcc@11.4.0~guile build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   f4wcz6d      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   tir3h3t      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   uik6ned          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   7dewzua          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   sgxxfbh          ^ipopt@3.14.5%gcc@11.4.0~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   f2ciirj          ^moris@main%gcc@11.4.0+default~examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   kzu4ftm              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   vof2hgm              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   pnzh2bj              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   xlqxmxa              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   vo7wfgi          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   arb3ulc              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ln2pnoq                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3sa6vr4          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tcnzrzk          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   xavs2n4              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   xvs3vg7                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   a2ucqae                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   znrwqyl                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zj3cvnl              ^openssh@9.3p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4lr54y4                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6pk5ocp                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mu43v6e                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   wqhbaig                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   obi2txo              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   mqd67zj                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   qoq7j4a              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   comalzh                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vj7uwpi          ^py-numpy@1.25.2%gcc@11.4.0+blas+lapack build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   iwdlgg7              ^py-cython@0.29.36%gcc@11.4.0 build_system=python_pip patches=c4369ad arch=linux-ubuntu22.04-cascadelake
 -   kwbn7n6              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mxifrdp              ^py-setuptools@63.4.3%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   nvjyud5              ^py-wheel@0.37.1%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   qfo3gdq      ^python@3.11.4%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   f56cpc6          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   y5d4sip              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   k75ttkr          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   soqi3h4              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dhl3qhv                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zvvdcaa          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d6qwbng          ^gettext@0.21.1%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   swsd3q2              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   m2alymk              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pgt2fwj              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   lawxu52                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   caartvn          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   urindx6          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   il3jo7y          ^openssl@3.1.2%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   7czcbkh          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iy3ba7j          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   p4qbaot          ^sqlite@3.42.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   msguezd          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nvezb3l          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   7tu5kez      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   3obpcr7          ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-cascadelake
 -   tl6et44          ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools threads=none arch=linux-ubuntu22.04-cascadelake
 -   lucs56h              ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   pk2cwwc          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   qfn2ft7          ^hdf5@1.14.2%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   5tm6h5v          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ceek7pg              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jeovqwc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gnsf55m          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dr4y6cy          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   egd56y3          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   6ewg7jx              ^c-blosc@1.21.4%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ccgq4hq                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   x2fq77y                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   uz5gvpp              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   cd7ifz6              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   aavjmor          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7q5aybq              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   pdskeaa                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   j67yev2          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   7rg3qm2          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   fgt4hss              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   qodtfev              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   7uu6qyc                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gax73wc                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3i4bzkt          ^superlu-dist@8.1.2%gcc@11.4.0~cuda~int64~ipo~openmp~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7bmcnip          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7 [1/76]
==> No binary for libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 21.52s.  Build: 7.75s.  Install: 1.25s.  Post-install: 0.06s.  Total: 31.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7
==> Installing libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu [2/76]
==> No binary for libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 6.52s.  Build: 0.69s.  Install: 0.30s.  Post-install: 0.04s.  Total: 8.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu
==> Installing pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu [3/76]
==> No binary for pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 5.00s.  Build: 1.20s.  Install: 0.39s.  Post-install: 0.05s.  Total: 7.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu
==> Installing xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm [4/76]
==> No binary for xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 12.27s.  Build: 3.65s.  Install: 2.31s.  Post-install: 0.07s.  Total: 19.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm
==> Installing zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk [5/76]
==> No binary for zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.3.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1542.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1561.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1562.patch
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk
  Stage: 2.02s.  Autoreconf: 0.00s.  Configure: 4.80s.  Build: 1.07s.  Install: 0.12s.  Post-install: 0.07s.  Total: 8.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk
==> Installing zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip [6/76]
==> No binary for zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip
  Stage: 0.36s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.62s.  Post-install: 0.06s.  Total: 14.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip
==> Installing libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5 [7/76]
==> No binary for libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 8.96s.  Build: 1.22s.  Install: 0.46s.  Post-install: 0.05s.  Total: 11.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5
==> Installing berkeley-db-18.1.40-mqd67zjpwsjjtz7qyfwlowympket53y7 [8/76]
==> No binary for berkeley-db-18.1.40-mqd67zjpwsjjtz7qyfwlowympket53y7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-mqd67zjpwsjjtz7qyfwlowympket53y7
  Stage: 1.37s.  Autoreconf: 0.00s.  Configure: 21.98s.  Build: 5.62s.  Install: 0.82s.  Post-install: 0.05s.  Total: 29.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-mqd67zjpwsjjtz7qyfwlowympket53y7
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [9/76]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.23s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h [10/76]
==> No binary for gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'autoreconf'
==> gmake: Executing phase: 'configure'
==> gmake: Executing phase: 'build'
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h
  Stage: 0.95s.  Autoreconf: 0.00s.  Configure: 12.49s.  Build: 5.93s.  Install: 0.00s.  Post-install: 0.03s.  Total: 19.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h
==> Installing libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr [11/76]
==> No binary for libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 7.47s.  Build: 2.60s.  Install: 0.20s.  Post-install: 0.04s.  Total: 10.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr
==> Installing util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z [12/76]
==> No binary for util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 2.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z
==> Installing findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe [13/76]
==> No binary for findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe
  Stage: 0.86s.  Autoreconf: 0.00s.  Configure: 1m 0.06s.  Build: 3.32s.  Install: 1.85s.  Post-install: 0.06s.  Total: 1m 6.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe
==> Installing boost-1.83.0-uik6nedmhjxti5djtdqqhz6yxqgpdtdb [14/76]
==> No binary for boost-1.83.0-uik6nedmhjxti5djtdqqhz6yxqgpdtdb found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.83.0/source/boost_1_83_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-uik6nedmhjxti5djtdqqhz6yxqgpdtdb
  Stage: 19.26s.  Install: 1m 15.99s.  Post-install: 1.83s.  Total: 1m 37.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-uik6nedmhjxti5djtdqqhz6yxqgpdtdb
==> Installing lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj [15/76]
==> No binary for lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj
  Stage: 0.28s.  Edit: 0.00s.  Build: 1.48s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj
==> Installing autoconf-archive-2023.02.20-7uu6qyckwsm7hxif2be4i2nowjzaycnk [16/76]
==> No binary for autoconf-archive-2023.02.20-7uu6qyckwsm7hxif2be4i2nowjzaycnk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-7uu6qyckwsm7hxif2be4i2nowjzaycnk
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 1.55s.  Build: 0.04s.  Install: 0.22s.  Post-install: 0.10s.  Total: 2.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-7uu6qyckwsm7hxif2be4i2nowjzaycnk
==> Installing zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l [17/76]
==> No binary for zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l
  Stage: 1.25s.  Edit: 0.72s.  Build: 0.53s.  Install: 0.12s.  Post-install: 0.04s.  Total: 2.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l
==> Installing diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy [18/76]
==> No binary for diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 40.48s.  Build: 1.70s.  Install: 0.95s.  Post-install: 0.05s.  Total: 43.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy
==> Installing libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x [19/76]
==> No binary for libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 10.00s.  Build: 1.25s.  Install: 0.49s.  Post-install: 0.07s.  Total: 12.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x
==> Installing util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk [20/76]
==> No binary for util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk
  Stage: 1.42s.  Autoreconf: 0.00s.  Configure: 26.97s.  Build: 0.80s.  Install: 0.65s.  Post-install: 0.05s.  Total: 29.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk
==> Installing nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2 [21/76]
==> No binary for nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/9877caa62bd72dde1331da38ce039dadb049817a01c3bdee809da15b754771b8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 14.74s.  Build: 2.71s.  Install: 0.49s.  Post-install: 0.04s.  Total: 18.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2
==> Installing ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d [22/76]
==> No binary for ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 38.54s.  Build: 14.12s.  Install: 6.05s.  Post-install: 0.33s.  Total: 59.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d
==> Installing pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl [23/76]
==> No binary for pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl
  Stage: 0.22s.  Edit: 0.00s.  Build: 1.23s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl
==> Installing libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap [24/76]
==> No binary for libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-m2alymkxo7ter7uhzzqxap7gl2wpedap/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap
  Stage: 1.20s.  Autoreconf: 0.00s.  Configure: 9.14s.  Build: 5.18s.  Install: 0.49s.  Post-install: 0.06s.  Total: 16.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap
==> Installing bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x [25/76]
==> No binary for bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x
  Stage: 0.29s.  Install: 1.95s.  Post-install: 0.06s.  Total: 2.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x
==> Installing m4-1.4.19-7q5aybq63whmmuvt7a2uvmq6uqvbcgfw [26/76]
==> No binary for m4-1.4.19-7q5aybq63whmmuvt7a2uvmq6uqvbcgfw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-7q5aybq63whmmuvt7a2uvmq6uqvbcgfw
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 51.57s.  Build: 3.49s.  Install: 1.03s.  Post-install: 0.05s.  Total: 56.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-7q5aybq63whmmuvt7a2uvmq6uqvbcgfw
==> Installing expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen [27/76]
==> No binary for expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 8.77s.  Build: 4.81s.  Install: 0.50s.  Post-install: 0.04s.  Total: 14.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen
==> Installing libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk [28/76]
==> No binary for libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 10.61s.  Build: 1.93s.  Install: 0.35s.  Post-install: 0.04s.  Total: 13.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk
==> Installing readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw [29/76]
==> No binary for readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 10.08s.  Build: 1.14s.  Install: 0.15s.  Post-install: 0.05s.  Total: 12.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw
==> Installing tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq [30/76]
==> No binary for tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 48.15s.  Build: 3.79s.  Install: 0.89s.  Post-install: 0.05s.  Total: 53.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq
==> Installing libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf [31/76]
==> No binary for libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 11.56s.  Build: 1.50s.  Install: 0.82s.  Post-install: 0.04s.  Total: 14.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf
==> Installing gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb [32/76]
==> No binary for gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 8.41s.  Build: 2.12s.  Install: 0.99s.  Post-install: 0.05s.  Total: 11.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb
==> Installing sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct [33/76]
==> No binary for sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7a/7abcfd161c6e2742ca5c6c0895d1f853c940f203304a0b49da4e1eca5d088ca6.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 6.44s.  Build: 1m 0.51s.  Install: 0.31s.  Post-install: 0.06s.  Total: 1m 7.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct
==> Installing gettext-0.21.1-d6qwbnggittltly266wi3zdeqtz7q7rl [34/76]
==> No binary for gettext-0.21.1-d6qwbnggittltly266wi3zdeqtz7q7rl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/50/50dbc8f39797950aa2c98e939947c527e5ac9ebd2c1b99dd7b06ba33a6767ae6.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.21.1-d6qwbnggittltly266wi3zdeqtz7q7rl
  Stage: 1.09s.  Autoreconf: 0.00s.  Configure: 2m 12.17s.  Build: 1m 41.84s.  Install: 26.30s.  Post-install: 0.28s.  Total: 4m 21.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.21.1-d6qwbnggittltly266wi3zdeqtz7q7rl
==> Installing libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3 [35/76]
==> No binary for libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 7.81s.  Build: 1.13s.  Install: 0.33s.  Post-install: 0.03s.  Total: 9.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3
==> Installing perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml [36/76]
==> No binary for perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml found: installing from source
File cpan/Compress-Raw-Zlib/Makefile.PL is read-only; trying to patch anyway
File cpan/Compress-Raw-Zlib/Zlib.xs is read-only; trying to patch anyway
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-obi2txormv3shbutdiam4svxjwoekxml/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml
  Stage: 1.28s.  Configure: 1m 12.92s.  Build: 25.46s.  Install: 15.73s.  Post-install: 0.38s.  Total: 1m 55.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml
==> Installing hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx [37/76]
==> No binary for hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 22.71s.  Build: 6.00s.  Install: 1.39s.  Post-install: 0.10s.  Total: 30.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx
==> Installing texinfo-7.0.3-gax73wcmgz2petgbdpsaj3bj4kcjmnsh [38/76]
==> No binary for texinfo-7.0.3-gax73wcmgz2petgbdpsaj3bj4kcjmnsh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-gax73wcmgz2petgbdpsaj3bj4kcjmnsh
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 35.59s.  Build: 3.75s.  Install: 1.71s.  Post-install: 0.10s.  Total: 42.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-gax73wcmgz2petgbdpsaj3bj4kcjmnsh
==> Installing autoconf-2.69-xvs3vg7pyymthrjeel2mdzsa5bwavhqw [39/76]
==> No binary for autoconf-2.69-xvs3vg7pyymthrjeel2mdzsa5bwavhqw found: installing from source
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
==> autoconf: Successfully installed autoconf-2.69-xvs3vg7pyymthrjeel2mdzsa5bwavhqw
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 2.26s.  Build: 1.20s.  Install: 0.47s.  Post-install: 0.05s.  Total: 4.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-xvs3vg7pyymthrjeel2mdzsa5bwavhqw
==> Installing libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc [40/76]
==> No binary for libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 9.31s.  Build: 1.86s.  Install: 0.32s.  Post-install: 0.04s.  Total: 11.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc
==> Installing bison-3.8.2-6pk5ocpffmu25nppg2ychp7tg3halof5 [41/76]
==> No binary for bison-3.8.2-6pk5ocpffmu25nppg2ychp7tg3halof5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-6pk5ocpffmu25nppg2ychp7tg3halof5
  Stage: 1.17s.  Autoreconf: 0.00s.  Configure: 42.66s.  Build: 1.96s.  Install: 1.65s.  Post-install: 0.07s.  Total: 47.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-6pk5ocpffmu25nppg2ychp7tg3halof5
==> Installing openssl-3.1.2-il3jo7yn62ojzytrek7s7wh6oyndgnnd [42/76]
==> No binary for openssl-3.1.2-il3jo7yn62ojzytrek7s7wh6oyndgnnd found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.1.2.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.2-il3jo7yn62ojzytrek7s7wh6oyndgnnd
  Stage: 1.92s.  Install: 29.46s.  Post-install: 0.08s.  Total: 31.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.2-il3jo7yn62ojzytrek7s7wh6oyndgnnd
==> Installing automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp [43/76]
==> No binary for automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 3.36s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.05s.  Total: 4.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp
==> Installing libevent-2.1.12-comalzha7cnsmn3xn32dksqfgxfdtclp [44/76]
==> No binary for libevent-2.1.12-comalzha7cnsmn3xn32dksqfgxfdtclp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-comalzha7cnsmn3xn32dksqfgxfdtclp
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 18.73s.  Build: 3.50s.  Install: 0.60s.  Post-install: 0.05s.  Total: 23.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-comalzha7cnsmn3xn32dksqfgxfdtclp
==> Installing krb5-1.20.1-4lr54y4mcq4d5k5bnjkolfvpfoxdo7it [45/76]
==> No binary for krb5-1.20.1-4lr54y4mcq4d5k5bnjkolfvpfoxdo7it found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-4lr54y4mcq4d5k5bnjkolfvpfoxdo7it
  Stage: 1.10s.  Autoreconf: 0.00s.  Configure: 27.90s.  Build: 17.13s.  Install: 2.28s.  Post-install: 0.07s.  Total: 48.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-4lr54y4mcq4d5k5bnjkolfvpfoxdo7it
==> Installing curl-8.1.2-mckhexk2ojsva7vwndtysv2kojhrcgr7 [46/76]
==> No binary for curl-8.1.2-mckhexk2ojsva7vwndtysv2kojhrcgr7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b5/b54974d32fd610acace92e3df1f643144015ac65847f0a041fdc17db6f43f243.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.1.2-mckhexk2ojsva7vwndtysv2kojhrcgr7
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 34.72s.  Build: 4.75s.  Install: 1.02s.  Post-install: 0.09s.  Total: 41.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.1.2-mckhexk2ojsva7vwndtysv2kojhrcgr7
==> Installing python-3.11.4-qfo3gdqqczuelnxgwccfava5iv2bdbwn [47/76]
==> No binary for python-3.11.4-qfo3gdqqczuelnxgwccfava5iv2bdbwn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/85c37a265e5c9dd9f75b35f954e31fbfc10383162417285e30ad25cc073a0d63.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.4-qfo3gdqqczuelnxgwccfava5iv2bdbwn
  Stage: 1.08s.  Configure: 53.48s.  Build: 19.22s.  Install: 10.37s.  Post-install: 1.08s.  Total: 1m 25.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.4-qfo3gdqqczuelnxgwccfava5iv2bdbwn
==> Installing gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it [48/76]
==> No binary for gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it
  Stage: 0.75s.  Autoreconf: 6.08s.  Configure: 27.88s.  Build: 10.33s.  Install: 1.02s.  Post-install: 0.04s.  Total: 46.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it
==> Installing numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei [49/76]
==> No binary for numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei
  Stage: 0.34s.  Autoreconf: 4.69s.  Configure: 5.01s.  Build: 1.49s.  Install: 0.52s.  Post-install: 0.04s.  Total: 12.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei
==> Installing pmix-5.0.1-qoq7j4abkc3atqzx2vegvypwux22t5vz [50/76]
==> No binary for pmix-5.0.1-qoq7j4abkc3atqzx2vegvypwux22t5vz found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.1/pmix-5.0.1.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-qoq7j4abkc3atqzx2vegvypwux22t5vz
  Stage: 3.25s.  Autoreconf: 0.00s.  Configure: 37.45s.  Build: 1m 2.21s.  Install: 6.70s.  Post-install: 0.10s.  Total: 1m 49.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-qoq7j4abkc3atqzx2vegvypwux22t5vz
==> Installing openssh-9.3p1-zj3cvnln37j4ne36xe75vzc5gscd5azu [51/76]
==> No binary for openssh-9.3p1-zj3cvnln37j4ne36xe75vzc5gscd5azu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e9/e9baba7701a76a51f3d85a62c383a3c9dcd97fa900b859bc7db114c1868af8a8.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.3p1-zj3cvnln37j4ne36xe75vzc5gscd5azu
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 55.32s.  Build: 3.09s.  Install: 0.48s.  Post-install: 0.05s.  Total: 59.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.3p1-zj3cvnln37j4ne36xe75vzc5gscd5azu
==> Installing cmake-3.26.3-wganlh7iyl7fkd6wh432if5ddyxe2g56 [52/76]
==> No binary for cmake-3.26.3-wganlh7iyl7fkd6wh432if5ddyxe2g56 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-wganlh7iyl7fkd6wh432if5ddyxe2g56
  Stage: 0.85s.  Bootstrap: 1m 17.19s.  Build: 1m 3.33s.  Install: 1.66s.  Post-install: 0.40s.  Total: 2m 23.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-wganlh7iyl7fkd6wh432if5ddyxe2g56
==> Installing amdblis-4.1-3obpcr7vr7goztndy6xjmsxpko7w3vsb [53/76]
==> No binary for amdblis-4.1-3obpcr7vr7goztndy6xjmsxpko7w3vsb found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://github.com/amd/blis/archive/4.1.tar.gz
==> No patches needed for amdblis
==> amdblis: Executing phase: 'edit'
==> amdblis: Executing phase: 'build'
==> amdblis: Executing phase: 'install'
==> amdblis: Successfully installed amdblis-4.1-3obpcr7vr7goztndy6xjmsxpko7w3vsb
  Stage: 3.02s.  Edit: 5.13s.  Build: 15.21s.  Install: 0.19s.  Post-install: 0.06s.  Total: 23.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-3obpcr7vr7goztndy6xjmsxpko7w3vsb
==> Installing mpfr-4.2.0-qodtfevc27kzswld2dte4sebaqiewp5o [54/76]
==> No binary for mpfr-4.2.0-qodtfevc27kzswld2dte4sebaqiewp5o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-qodtfevc27kzswld2dte4sebaqiewp5o
  Stage: 0.60s.  Autoreconf: 9.79s.  Configure: 14.73s.  Build: 5.58s.  Install: 0.57s.  Post-install: 0.05s.  Total: 31.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-qodtfevc27kzswld2dte4sebaqiewp5o
==> Installing openmpi-4.1.3-tcnzrzk2skcx6ykvkhiwetidfatzz43c [55/76]
==> No binary for openmpi-4.1.3-tcnzrzk2skcx6ykvkhiwetidfatzz43c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-tcnzrzk2skcx6ykvkhiwetidfatzz43c
  Stage: 3.21s.  Autoreconf: 0.00s.  Configure: 3m 33.01s.  Build: 3m 10.99s.  Install: 26.79s.  Post-install: 0.13s.  Total: 7m 14.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-tcnzrzk2skcx6ykvkhiwetidfatzz43c
==> Installing metis-5.1.0-dr4y6cyu2gxrzmf4g3mu7iswkivnwizb [56/76]
==> No binary for metis-5.1.0-dr4y6cyu2gxrzmf4g3mu7iswkivnwizb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-dr4y6cyu2gxrzmf4g3mu7iswkivnwizb
  Stage: 0.47s.  Cmake: 1.01s.  Build: 1.51s.  Install: 0.18s.  Post-install: 0.04s.  Total: 3.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-dr4y6cyu2gxrzmf4g3mu7iswkivnwizb
==> Installing snappy-1.1.10-x2fq77yvmsitmof5zucss66lo5zgyx3a [57/76]
==> No binary for snappy-1.1.10-x2fq77yvmsitmof5zucss66lo5zgyx3a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-x2fq77yvmsitmof5zucss66lo5zgyx3a
  Stage: 0.34s.  Cmake: 3.80s.  Build: 1.24s.  Install: 0.08s.  Post-install: 0.04s.  Total: 5.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-x2fq77yvmsitmof5zucss66lo5zgyx3a
==> Installing netlib-lapack-3.11.0-f4wcz6dsoa6pjqmrztdktfsllvrhtlyo [58/76]
==> No binary for netlib-lapack-3.11.0-f4wcz6dsoa6pjqmrztdktfsllvrhtlyo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-f4wcz6dsoa6pjqmrztdktfsllvrhtlyo
  Stage: 0.82s.  Cmake: 7.28s.  Build: 31.99s.  Install: 1.03s.  Post-install: 0.06s.  Total: 41.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-f4wcz6dsoa6pjqmrztdktfsllvrhtlyo
==> Installing libaec-1.0.6-uz5gvppn6p7ycfm4bxnsuloyoxavjpn7 [59/76]
==> No binary for libaec-1.0.6-uz5gvppn6p7ycfm4bxnsuloyoxavjpn7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-uz5gvppn6p7ycfm4bxnsuloyoxavjpn7
  Stage: 0.37s.  Cmake: 0.75s.  Build: 0.80s.  Install: 0.13s.  Post-install: 0.04s.  Total: 2.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-uz5gvppn6p7ycfm4bxnsuloyoxavjpn7
==> Installing aocl-utils-4.1-lucs56hour6dlu3nedt6azdvfyu6zzaf [60/76]
==> No binary for aocl-utils-4.1-lucs56hour6dlu3nedt6azdvfyu6zzaf found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://github.com/amd/aocl-utils/archive/refs/tags/4.1.tar.gz
==> No patches needed for aocl-utils
==> aocl-utils: Executing phase: 'cmake'
==> aocl-utils: Executing phase: 'build'
==> aocl-utils: Executing phase: 'install'
==> aocl-utils: Successfully installed aocl-utils-4.1-lucs56hour6dlu3nedt6azdvfyu6zzaf
  Stage: 1.65s.  Cmake: 0.55s.  Build: 0.51s.  Install: 0.09s.  Post-install: 0.04s.  Total: 2.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/aocl-utils-4.1-lucs56hour6dlu3nedt6azdvfyu6zzaf
==> Installing eigen-3.4.0-pnzh2bjrhvcwdv5a77cwy6ypybwz2xb2 [61/76]
==> No binary for eigen-3.4.0-pnzh2bjrhvcwdv5a77cwy6ypybwz2xb2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-pnzh2bjrhvcwdv5a77cwy6ypybwz2xb2
  Stage: 0.83s.  Cmake: 9.26s.  Build: 0.20s.  Install: 0.40s.  Post-install: 0.10s.  Total: 10.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-pnzh2bjrhvcwdv5a77cwy6ypybwz2xb2
==> Installing superlu-5.3.0-xlqxmxaqdjyipygi7i3cawfma27cbaeo [62/76]
==> No binary for superlu-5.3.0-xlqxmxaqdjyipygi7i3cawfma27cbaeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-xlqxmxaqdjyipygi7i3cawfma27cbaeo
  Stage: 0.77s.  Cmake: 1.17s.  Build: 1.44s.  Install: 0.19s.  Post-install: 0.05s.  Total: 3.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-xlqxmxaqdjyipygi7i3cawfma27cbaeo
==> Installing parallel-netcdf-1.12.3-aavjmorce4di3kbkw5zr5oi6qzdltjd2 [63/76]
==> No binary for parallel-netcdf-1.12.3-aavjmorce4di3kbkw5zr5oi6qzdltjd2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-aavjmorce4di3kbkw5zr5oi6qzdltjd2
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 31.05s.  Build: 33.69s.  Install: 1.59s.  Post-install: 0.07s.  Total: 1m 7.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-aavjmorce4di3kbkw5zr5oi6qzdltjd2
==> Installing hdf5-1.14.2-qfn2ft7cix355y4peegl33el5ntrfvrd [64/76]
==> No binary for hdf5-1.14.2-qfn2ft7cix355y4peegl33el5ntrfvrd found: installing from source
==> Fetching https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.14/hdf5-1.14.2/src/hdf5-1.14.2.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.2-qfn2ft7cix355y4peegl33el5ntrfvrd
  Stage: 15.08s.  Cmake: 20.81s.  Build: 22.66s.  Install: 0.71s.  Post-install: 0.18s.  Total: 59.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-qfn2ft7cix355y4peegl33el5ntrfvrd
==> Installing parmetis-4.0.3-j67yev2l44gtecdb4ad464nwy6qyky5h [65/76]
==> No binary for parmetis-4.0.3-j67yev2l44gtecdb4ad464nwy6qyky5h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-j67yev2l44gtecdb4ad464nwy6qyky5h
  Stage: 0.54s.  Cmake: 0.78s.  Build: 1.56s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-j67yev2l44gtecdb4ad464nwy6qyky5h
==> Installing c-blosc-1.21.4-6ewg7jxvyugtvtifdl45w6lja4lhritc [66/76]
==> No binary for c-blosc-1.21.4-6ewg7jxvyugtvtifdl45w6lja4lhritc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e7/e72bd03827b8564bbb3dc3ea0d0e689b4863871ce3861d946f2efd7a186ecf3e.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.4-6ewg7jxvyugtvtifdl45w6lja4lhritc
  Stage: 0.38s.  Cmake: 0.51s.  Build: 0.70s.  Install: 0.12s.  Post-install: 0.04s.  Total: 1.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-6ewg7jxvyugtvtifdl45w6lja4lhritc
==> Installing amdlibflame-4.1-tl6et44cywkh6oqdb52md5s5f5n5w4g5 [67/76]
==> No binary for amdlibflame-4.1-tl6et44cywkh6oqdb52md5s5f5n5w4g5 found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://github.com/amd/libflame/archive/4.1.tar.gz
==> No patches needed for amdlibflame
==> amdlibflame: Executing phase: 'autoreconf'
==> amdlibflame: Executing phase: 'configure'
==> amdlibflame: Executing phase: 'build'
==> amdlibflame: Executing phase: 'install'
==> amdlibflame: Successfully installed amdlibflame-4.1-tl6et44cywkh6oqdb52md5s5f5n5w4g5
  Stage: 9.18s.  Autoreconf: 0.00s.  Configure: 22.33s.  Build: 1m 35.22s.  Install: 0.83s.  Post-install: 0.12s.  Total: 2m 7.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-tl6et44cywkh6oqdb52md5s5f5n5w4g5
==> Installing matio-1.5.17-gnsf55m4h5smzz55cczxu3dlxvkqbfi2 [68/76]
==> No binary for matio-1.5.17-gnsf55m4h5smzz55cczxu3dlxvkqbfi2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-gnsf55m4h5smzz55cczxu3dlxvkqbfi2
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 9.44s.  Build: 15.94s.  Install: 0.33s.  Post-install: 0.05s.  Total: 26.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-gnsf55m4h5smzz55cczxu3dlxvkqbfi2
==> Installing cgns-4.4.0-pk2cwwcz7mlvt6hdtdblpcix53fbivqt [69/76]
==> No binary for cgns-4.4.0-pk2cwwcz7mlvt6hdtdblpcix53fbivqt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-pk2cwwcz7mlvt6hdtdblpcix53fbivqt
  Stage: 0.44s.  Cmake: 2.41s.  Build: 27.24s.  Install: 0.29s.  Post-install: 0.05s.  Total: 30.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-pk2cwwcz7mlvt6hdtdblpcix53fbivqt
==> Installing netcdf-c-4.9.2-egd56y3tsizqty5sagbo4f27vxw4kbrp [70/76]
==> No binary for netcdf-c-4.9.2-egd56y3tsizqty5sagbo4f27vxw4kbrp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-egd56y3tsizqty5sagbo4f27vxw4kbrp
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 28.64s.  Build: 14.73s.  Install: 1.94s.  Post-install: 0.06s.  Total: 46.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-egd56y3tsizqty5sagbo4f27vxw4kbrp
==> Installing arpack-ng-3.8.0-vof2hgmrdut47auccm5cy5rxybzzwjbw [71/76]
==> No binary for arpack-ng-3.8.0-vof2hgmrdut47auccm5cy5rxybzzwjbw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-vof2hgmrdut47auccm5cy5rxybzzwjbw
  Stage: 0.38s.  Cmake: 7.82s.  Build: 4.27s.  Install: 0.18s.  Post-install: 0.05s.  Total: 12.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-vof2hgmrdut47auccm5cy5rxybzzwjbw
==> Installing suite-sparse-5.13.0-7rg3qm26gm22npfl3ce2pc74rjfcjrqg [72/76]
==> No binary for suite-sparse-5.13.0-7rg3qm26gm22npfl3ce2pc74rjfcjrqg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-7rg3qm26gm22npfl3ce2pc74rjfcjrqg
  Stage: 2.18s.  Install: 18.70s.  Post-install: 0.06s.  Total: 21.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-7rg3qm26gm22npfl3ce2pc74rjfcjrqg
==> Installing superlu-dist-8.1.2-3i4bzktga2josdc4po6keg4cyaolrou6 [73/76]
==> No binary for superlu-dist-8.1.2-3i4bzktga2josdc4po6keg4cyaolrou6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b16c442bb01ea8b298c0aab9a2584aa4615d09786aac968cb2f3118c058206b.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.1.2-3i4bzktga2josdc4po6keg4cyaolrou6
  Stage: 0.71s.  Cmake: 9.04s.  Build: 9.47s.  Install: 0.33s.  Post-install: 0.08s.  Total: 19.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-3i4bzktga2josdc4po6keg4cyaolrou6
==> Installing armadillo-9.800.3-kzu4ftm5rtdcqqwgpg36qnmrc7yu5psd [74/76]
==> No binary for armadillo-9.800.3-kzu4ftm5rtdcqqwgpg36qnmrc7yu5psd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-kzu4ftm5rtdcqqwgpg36qnmrc7yu5psd
  Stage: 0.67s.  Cmake: 0.67s.  Build: 0.71s.  Install: 0.14s.  Post-install: 0.11s.  Total: 2.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-kzu4ftm5rtdcqqwgpg36qnmrc7yu5psd
==> Installing trilinos-14.0.0-7tu5kezwez5vnuwegbdf5vdejxle3k5g [75/76]
==> No binary for trilinos-14.0.0-7tu5kezwez5vnuwegbdf5vdejxle3k5g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-7tu5kezwez5vnuwegbdf5vdejxle3k5g
  Stage: 6.17s.  Cmake: 21.15s.  Build: 10m 54.31s.  Install: 3.66s.  Post-install: 1.12s.  Total: 11m 27.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7tu5kezwez5vnuwegbdf5vdejxle3k5g
==> Installing moris-main-f2ciirj6jprikqw77nq5ttt7bfngwsyp [76/76]
==> No binary for moris-main-f2ciirj6jprikqw77nq5ttt7bfngwsyp found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-f2ciirj6jprikqw77nq5ttt7bfngwsyp
  Stage: 0.00s.  Cmake: 6.64s.  Build: 4m 35.37s.  Install: 5.77s.  Post-install: 3.09s.  Total: 4m 51.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-f2ciirj6jprikqw77nq5ttt7bfngwsyp
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-uik6nedmhjxti5djtdqqhz6yxqgpdtdb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l
==> Installing pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7 [19/74]
==> No binary for pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7
  Stage: 1.12s.  Autoreconf: 0.00s.  Configure: 6.71s.  Build: 12.66s.  Install: 0.85s.  Post-install: 0.07s.  Total: 21.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7
==> Installing numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6 [20/74]
==> No binary for numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 8.16s.  Build: 0.19s.  Install: 1.11s.  Post-install: 0.05s.  Total: 10.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.2-il3jo7yn62ojzytrek7s7wh6oyndgnnd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-uz5gvppn6p7ycfm4bxnsuloyoxavjpn7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-x2fq77yvmsitmof5zucss66lo5zgyx3a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-dr4y6cyu2gxrzmf4g3mu7iswkivnwizb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-f4wcz6dsoa6pjqmrztdktfsllvrhtlyo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-pnzh2bjrhvcwdv5a77cwy6ypybwz2xb2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-qodtfevc27kzswld2dte4sebaqiewp5o
==> Installing swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm [34/74]
==> No binary for swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm
  Stage: 0.74s.  Autoreconf: 0.00s.  Configure: 12.51s.  Build: 4.17s.  Install: 7.54s.  Post-install: 0.12s.  Total: 25.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-comalzha7cnsmn3xn32dksqfgxfdtclp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.1.2-mckhexk2ojsva7vwndtysv2kojhrcgr7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-6ewg7jxvyugtvtifdl45w6lja4lhritc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-wganlh7iyl7fkd6wh432if5ddyxe2g56
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.21.1-d6qwbnggittltly266wi3zdeqtz7q7rl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-qoq7j4abkc3atqzx2vegvypwux22t5vz
==> Installing googletest-1.12.1-7dewzua6wjur4qpqgcfkql4rvh2sh4zv [46/74]
==> No binary for googletest-1.12.1-7dewzua6wjur4qpqgcfkql4rvh2sh4zv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-7dewzua6wjur4qpqgcfkql4rvh2sh4zv
  Stage: 0.38s.  Cmake: 1.02s.  Build: 8.83s.  Install: 0.16s.  Post-install: 0.04s.  Total: 10.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-7dewzua6wjur4qpqgcfkql4rvh2sh4zv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-4lr54y4mcq4d5k5bnjkolfvpfoxdo7it
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.4-qfo3gdqqczuelnxgwccfava5iv2bdbwn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.3p1-zj3cvnln37j4ne36xe75vzc5gscd5azu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-3obpcr7vr7goztndy6xjmsxpko7w3vsb
==> Installing py-pip-23.1.2-kwbn7n6rkoh6ojruylveyccrgx2xebon [51/74]
==> No binary for py-pip-23.1.2-kwbn7n6rkoh6ojruylveyccrgx2xebon found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-kwbn7n6rkoh6ojruylveyccrgx2xebon
  Stage: 0.49s.  Install: 2.31s.  Post-install: 0.16s.  Total: 3.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-kwbn7n6rkoh6ojruylveyccrgx2xebon
==> Installing esp-121Lin-abj6e6k7qqppe5oscqjly7ea7xkmnjzq [52/74]
==> No binary for esp-121Lin-abj6e6k7qqppe5oscqjly7ea7xkmnjzq found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-abj6e6k7qqppe5oscqjly7ea7xkmnjzq
  Stage: 12.74s.  Install: 0.43s.  Post-install: 0.85s.  Total: 14.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-abj6e6k7qqppe5oscqjly7ea7xkmnjzq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-tcnzrzk2skcx6ykvkhiwetidfatzz43c
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-tl6et44cywkh6oqdb52md5s5f5n5w4g5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-xlqxmxaqdjyipygi7i3cawfma27cbaeo
==> Installing py-wheel-0.37.1-nvjyud5lbcuc2dj3ebm2u2wc5fr23xfi [56/74]
==> No binary for py-wheel-0.37.1-nvjyud5lbcuc2dj3ebm2u2wc5fr23xfi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4bdcd7d840138086126cd09254dc6195fb4fc6f01c050a1d7236f2630db1d22a
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.37.1-nvjyud5lbcuc2dj3ebm2u2wc5fr23xfi
  Stage: 0.18s.  Install: 0.46s.  Post-install: 0.04s.  Total: 0.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.37.1-nvjyud5lbcuc2dj3ebm2u2wc5fr23xfi
==> Installing py-setuptools-63.4.3-mxifrdpil3wykdtvkxae5rrwvwl6fcao [57/74]
==> No binary for py-setuptools-63.4.3-mxifrdpil3wykdtvkxae5rrwvwl6fcao found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7f/7f61f7e82647f77d4118eeaf43d64cbcd4d87e38af9611694d4866eb070cd10d
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-63.4.3-mxifrdpil3wykdtvkxae5rrwvwl6fcao
  Stage: 0.37s.  Install: 0.89s.  Post-install: 0.10s.  Total: 1.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-63.4.3-mxifrdpil3wykdtvkxae5rrwvwl6fcao
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-qfn2ft7cix355y4peegl33el5ntrfvrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-aavjmorce4di3kbkw5zr5oi6qzdltjd2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-j67yev2l44gtecdb4ad464nwy6qyky5h
==> Installing ipopt-3.14.5-sgxxfbho6vm6fuz2bicifmadladhcjxn [61/74]
==> No binary for ipopt-3.14.5-sgxxfbho6vm6fuz2bicifmadladhcjxn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-sgxxfbho6vm6fuz2bicifmadladhcjxn
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 13.94s.  Build: 1m 48.80s.  Install: 1.15s.  Post-install: 0.06s.  Total: 2m 4.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sgxxfbho6vm6fuz2bicifmadladhcjxn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-vof2hgmrdut47auccm5cy5rxybzzwjbw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-7rg3qm26gm22npfl3ce2pc74rjfcjrqg
==> Installing py-cython-0.29.36-iwdlgg7wclwwsabvdwkfodiiu57soj4d [64/74]
==> No binary for py-cython-0.29.36-iwdlgg7wclwwsabvdwkfodiiu57soj4d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/41c0cfd2d754e383c9eeb95effc9aa4ab847d0c9747077ddd7c0dcb68c3bc01f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-cython/5712.patch
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-0.29.36-iwdlgg7wclwwsabvdwkfodiiu57soj4d
  Stage: 0.49s.  Install: 48.38s.  Post-install: 0.11s.  Total: 49.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-0.29.36-iwdlgg7wclwwsabvdwkfodiiu57soj4d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-pk2cwwcz7mlvt6hdtdblpcix53fbivqt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-gnsf55m4h5smzz55cczxu3dlxvkqbfi2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-egd56y3tsizqty5sagbo4f27vxw4kbrp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-3i4bzktga2josdc4po6keg4cyaolrou6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-kzu4ftm5rtdcqqwgpg36qnmrc7yu5psd
==> Installing py-numpy-1.25.2-vj7uwpi6lmxyrc4saoqyotil4ptbplbb [70/74]
==> No binary for py-numpy-1.25.2-vj7uwpi6lmxyrc4saoqyotil4ptbplbb found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.25.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.25.2-vj7uwpi6lmxyrc4saoqyotil4ptbplbb
  Stage: 1.25s.  Install: 2m 56.25s.  Post-install: 0.27s.  Total: 2m 57.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.25.2-vj7uwpi6lmxyrc4saoqyotil4ptbplbb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7tu5kezwez5vnuwegbdf5vdejxle3k5g
==> Installing nlopt-2.7.0-vo7wfgiajrbi4x2jmgeblxom5drbom7d [72/74]
==> No binary for nlopt-2.7.0-vo7wfgiajrbi4x2jmgeblxom5drbom7d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-vo7wfgiajrbi4x2jmgeblxom5drbom7d
  Stage: 0.37s.  Cmake: 5.48s.  Build: 7.94s.  Install: 0.18s.  Post-install: 0.05s.  Total: 14.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-vo7wfgiajrbi4x2jmgeblxom5drbom7d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-f2ciirj6jprikqw77nq5ttt7bfngwsyp
==> Installing platoengine-develop-tir3h3tcwyoebh5h47zj6enia7ehm62m [74/74]
==> No binary for platoengine-develop-tir3h3tcwyoebh5h47zj6enia7ehm62m found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-tir3h3tcwyoebh5h47zj6enia7ehm62m
  Stage: 0.00s.  Cmake: 7.74s.  Build: 1m 44.34s.  Install: 0.92s.  Post-install: 0.55s.  Total: 1m 53.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-tir3h3tcwyoebh5h47zj6enia7ehm62m
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-uik6nedmhjxti5djtdqqhz6yxqgpdtdb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.2-il3jo7yn62ojzytrek7s7wh6oyndgnnd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-7dewzua6wjur4qpqgcfkql4rvh2sh4zv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-x2fq77yvmsitmof5zucss66lo5zgyx3a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-f4wcz6dsoa6pjqmrztdktfsllvrhtlyo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-dr4y6cyu2gxrzmf4g3mu7iswkivnwizb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-pnzh2bjrhvcwdv5a77cwy6ypybwz2xb2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-uz5gvppn6p7ycfm4bxnsuloyoxavjpn7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-qodtfevc27kzswld2dte4sebaqiewp5o
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-comalzha7cnsmn3xn32dksqfgxfdtclp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.1.2-mckhexk2ojsva7vwndtysv2kojhrcgr7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-6ewg7jxvyugtvtifdl45w6lja4lhritc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.21.1-d6qwbnggittltly266wi3zdeqtz7q7rl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-wganlh7iyl7fkd6wh432if5ddyxe2g56
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-qoq7j4abkc3atqzx2vegvypwux22t5vz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.4-qfo3gdqqczuelnxgwccfava5iv2bdbwn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-4lr54y4mcq4d5k5bnjkolfvpfoxdo7it
==> Installing arborx-v1.1-rz7reflnaeitxlomgizattj6w4xhuik5 [49/73]
==> No binary for arborx-v1.1-rz7reflnaeitxlomgizattj6w4xhuik5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-rz7reflnaeitxlomgizattj6w4xhuik5
  Stage: 0.26s.  Cmake: 0.31s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 0.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-rz7reflnaeitxlomgizattj6w4xhuik5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-abj6e6k7qqppe5oscqjly7ea7xkmnjzq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-63.4.3-mxifrdpil3wykdtvkxae5rrwvwl6fcao
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdblis-4.1-3obpcr7vr7goztndy6xjmsxpko7w3vsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.3p1-zj3cvnln37j4ne36xe75vzc5gscd5azu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amdlibflame-4.1-tl6et44cywkh6oqdb52md5s5f5n5w4g5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-xlqxmxaqdjyipygi7i3cawfma27cbaeo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-tcnzrzk2skcx6ykvkhiwetidfatzz43c
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-7rg3qm26gm22npfl3ce2pc74rjfcjrqg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.25.2-vj7uwpi6lmxyrc4saoqyotil4ptbplbb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sgxxfbho6vm6fuz2bicifmadladhcjxn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-j67yev2l44gtecdb4ad464nwy6qyky5h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-aavjmorce4di3kbkw5zr5oi6qzdltjd2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-vof2hgmrdut47auccm5cy5rxybzzwjbw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-qfn2ft7cix355y4peegl33el5ntrfvrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-vo7wfgiajrbi4x2jmgeblxom5drbom7d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-3i4bzktga2josdc4po6keg4cyaolrou6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-kzu4ftm5rtdcqqwgpg36qnmrc7yu5psd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-pk2cwwcz7mlvt6hdtdblpcix53fbivqt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-egd56y3tsizqty5sagbo4f27vxw4kbrp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-gnsf55m4h5smzz55cczxu3dlxvkqbfi2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7tu5kezwez5vnuwegbdf5vdejxle3k5g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-f2ciirj6jprikqw77nq5ttt7bfngwsyp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-tir3h3tcwyoebh5h47zj6enia7ehm62m
==> Installing platoanalyze-develop-hcjtbffhdkaogtpqsaueaokvnampkinr [73/73]
==> No binary for platoanalyze-develop-hcjtbffhdkaogtpqsaueaokvnampkinr found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-hcjtbffhdkaogtpqsaueaokvnampkinr
  Stage: 0.00s.  Cmake: 3.72s.  Build: 5m 51.33s.  Install: 0.69s.  Post-install: 0.18s.  Total: 5m 56.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-hcjtbffhdkaogtpqsaueaokvnampkinr
==> Updating view at /projects/NT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-tir3h3t
Test project /projects/NT_Morph/engine/spack-build-tir3h3t
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.20 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.85 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.25 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   58.16 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    1.46 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................***Failed    2.29 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................***Failed  101.19 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................***Failed    1.06 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................***Failed   13.09 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................***Failed    1.53 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................***Failed    4.22 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................***Failed   39.52 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................***Failed    1.56 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed   27.65 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................***Failed   42.51 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........***Failed   42.38 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.54 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.57 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.58 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    1.56 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................***Failed   30.84 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  204.88 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  204.46 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................***Failed    5.34 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   50.29 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.29 sec

22% tests passed, 21 tests failed out of 27

Label Time Summary:
large     = 294.50 sec*proc (4 tests)
medium    = 242.11 sec*proc (8 tests)
small     =   9.74 sec*proc (7 tests)

Total Test time (real) = 840.32 sec

The following tests FAILED:
	  6 - PlatoXTK_UnitTester (Failed)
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
	 27 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-tir3h3t/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-hcjtbff
Test project /projects/NT_Morph/analyze/spack-build-hcjtbff
      Start  1: runPlatoMathHelpersUnitTests
 1/30 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.29 sec
      Start  2: runBLASUnitTests
 2/30 Test  #2: runBLASUnitTests ................................   Passed    0.26 sec
      Start  3: runEllipticNitscheUnitTests
 3/30 Test  #3: runEllipticNitscheUnitTests .....................   Passed    0.29 sec
      Start  4: runLinearMaterialModelUnitTests
 4/30 Test  #4: runLinearMaterialModelUnitTests .................   Passed    0.23 sec
      Start  5: runPlatoMaterialModelUnitTests
 5/30 Test  #5: runPlatoMaterialModelUnitTests ..................   Passed    0.24 sec
      Start  6: runMaterialBasisUnitTests
 6/30 Test  #6: runMaterialBasisUnitTests .......................   Passed    0.17 sec
      Start  7: runReadDataUnitTests
 7/30 Test  #7: runReadDataUnitTests ............................   Passed    0.25 sec
      Start  8: runPlatoSpatialModelUnitTests
 8/30 Test  #8: runPlatoSpatialModelUnitTests ...................   Passed    0.26 sec
      Start  9: runElementUnitTests
 9/30 Test  #9: runElementUnitTests .............................   Passed    0.24 sec
      Start 10: runPlatoMathTypesUnitTests
10/30 Test #10: runPlatoMathTypesUnitTests ......................   Passed    0.17 sec
      Start 11: runTensorNormUnitTests
11/30 Test #11: runTensorNormUnitTests ..........................   Passed    0.17 sec
      Start 12: runCrsMatrixUtilsUnitTests
12/30 Test #12: runCrsMatrixUtilsUnitTests ......................   Passed    0.23 sec
      Start 13: runThermostaticUnitTests
13/30 Test #13: runThermostaticUnitTests ........................   Passed    0.26 sec
      Start 14: runElastostaticUnitTests
14/30 Test #14: runElastostaticUnitTests ........................   Passed    0.27 sec
      Start 15: runElastic_Tet10UnitTests
15/30 Test #15: runElastic_Tet10UnitTests .......................   Passed    0.28 sec
      Start 16: runThermoelasticUnitTests
16/30 Test #16: runThermoelasticUnitTests .......................   Passed    0.25 sec
      Start 17: runAugLagStressUnitTests
17/30 Test #17: runAugLagStressUnitTests ........................   Passed    0.31 sec
      Start 18: runElectrostaticsUnitTests
18/30 Test #18: runElectrostaticsUnitTests ......................   Passed    0.25 sec
      Start 19: runElectroelasticUnitTests
19/30 Test #19: runElectroelasticUnitTests ......................   Passed    0.24 sec
      Start 20: runSolutionFunctionUnitTests
20/30 Test #20: runSolutionFunctionUnitTests ....................   Passed    0.22 sec
      Start 21: runSolverInterfaceUnitTests
21/30 Test #21: runSolverInterfaceUnitTests .....................   Passed    0.30 sec
      Start 22: runAugLagStressCriterionUnitTests
22/30 Test #22: runAugLagStressCriterionUnitTests ...............   Passed    0.27 sec
      Start 23: runMultipointConstraintUnitTests
23/30 Test #23: runMultipointConstraintUnitTests ................   Passed    0.26 sec
      Start 24: runVolumeAverageCriterionUnitTests
24/30 Test #24: runVolumeAverageCriterionUnitTests ..............   Passed    0.28 sec
      Start 25: runElastostaticTotalLagrangianUnitTests
25/30 Test #25: runElastostaticTotalLagrangianUnitTests .........   Passed    0.25 sec
      Start 26: runThermoelastostaticTotalLagrangianUnitTests
26/30 Test #26: runThermoelastostaticTotalLagrangianUnitTests ...   Passed    0.26 sec
      Start 27: runHelmholtzFilterUnitTests
27/30 Test #27: runHelmholtzFilterUnitTests .....................   Passed    0.31 sec
      Start 28: runTachoSolverUnitTests
28/30 Test #28: runTachoSolverUnitTests .........................   Passed    0.23 sec
      Start 29: runMeshMapUnitTests
29/30 Test #29: runMeshMapUnitTests .............................***Failed   10.83 sec
      Start 30: BamG_UnitTester
30/30 Test #30: BamG_UnitTester .................................   Passed    0.02 sec

93% tests passed, 2 tests failed out of 30

Total Test time (real) =  19.90 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	 29 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/analyze/spack-build-hcjtbff/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
