Building MORIS version of Plato!
Cloning into 'spack'...
Cloning into 'engine'...
Updating files:  90% (1189/1312)Updating files:  91% (1194/1312)Updating files:  92% (1208/1312)Updating files:  93% (1221/1312)Updating files:  94% (1234/1312)Updating files:  95% (1247/1312)Updating files:  96% (1260/1312)Updating files:  97% (1273/1312)Updating files:  98% (1286/1312)Updating files:  99% (1299/1312)Updating files: 100% (1312/1312)Updating files: 100% (1312/1312), done.
Cloning into 'analyze'...
Cloning into 'moris'...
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
 -   ptxzloh  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   5spxcn6      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   eto3una      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   4i7uair          ^curl@8.1.2%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   hcq6m7v              ^nghttp2@1.52.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iiudiih          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   35jd4uc          ^zlib-ng@2.1.3%gcc@11.4.0+compat+opt build_system=autotools patches=299b958,ae9077a,b692621 arch=linux-ubuntu22.04-cascadelake
 -   zpsgmdk      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cdhpup5      ^gmake@4.4.1%gcc@11.4.0~guile build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qtjrbjf      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   nefkbbg      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   q6alekf          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   ftajehz          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   x5o5rpr          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mzzbwp2              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7cdokba          ^moris@main%gcc@11.4.0+default~examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/projects/NT_Morph/moris generator=make arch=linux-ubuntu22.04-cascadelake
 -   ti2tjwo              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-cascadelake
 -   6qfz6mp              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   dwsilqx              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   3wp5rh4              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   q65xwld          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   arb3ulc              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ln2pnoq                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3sa6vr4          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ty5vps6          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   xavs2n4              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   xvs3vg7                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   a2ucqae                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   znrwqyl                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vbtac2b              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ydkhkdv                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uz3wsp4                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mu43v6e                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   wqhbaig                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   obi2txo              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   mqd67zj                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   3df3bqi              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uuwerib                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q7zw7ck          ^py-numpy@1.25.2%gcc@11.4.0+blas+lapack build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   vcaymdb              ^py-cython@0.29.36%gcc@11.4.0 build_system=python_pip patches=c4369ad arch=linux-ubuntu22.04-cascadelake
 -   yfc37er              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3koklge              ^py-setuptools@63.4.3%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   gfcutpe              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cqpboac      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   f56cpc6          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   y5d4sip              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   k75ttkr          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   soqi3h4              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dhl3qhv                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zvvdcaa          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vmpmbsm          ^gettext@0.21.1%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   swsd3q2              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   m2alymk              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pgt2fwj              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   lawxu52                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   caartvn          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   urindx6          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   f5ga37t          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   7czcbkh          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iy3ba7j          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   p4qbaot          ^sqlite@3.42.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   msguezd          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nvezb3l          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   kkc4ap6      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   35qvzew          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   jqwcauk          ^hdf5@1.14.2%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   5tm6h5v          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ceek7pg              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jeovqwc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pbcfau4          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qn7lvb3          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   nhqmt5v          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   yrbquaq              ^c-blosc@1.21.4%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ccgq4hq                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   nekiroo                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   qocbrqw              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   cd7ifz6              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   47hxcqz          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7q5aybq              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   pdskeaa                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   w3ovo6c          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   dc3zom6          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   fgt4hss              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-cascadelake
 -   2csf4z2              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   7uu6qyc                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hwtjefp                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mgvqwmg          ^superlu-dist@8.1.2%gcc@11.4.0~cuda~int64~ipo~openmp~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   7bmcnip          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu [1/66]
==> No binary for pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 5.09s.  Build: 1.21s.  Install: 0.41s.  Post-install: 0.04s.  Total: 7.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/66]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.41s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing berkeley-db-18.1.40-mqd67zjpwsjjtz7qyfwlowympket53y7 [3/66]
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
  Stage: 1.39s.  Autoreconf: 0.00s.  Configure: 22.24s.  Build: 5.67s.  Install: 0.83s.  Post-install: 0.07s.  Total: 30.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-mqd67zjpwsjjtz7qyfwlowympket53y7
==> Installing libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7 [4/66]
==> No binary for libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 21.98s.  Build: 7.72s.  Install: 1.26s.  Post-install: 0.06s.  Total: 31.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7
==> Installing zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk [5/66]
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
  Stage: 2.13s.  Autoreconf: 0.00s.  Configure: 4.88s.  Build: 1.11s.  Install: 0.12s.  Post-install: 0.04s.  Total: 8.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk
==> Installing gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h [6/66]
==> No binary for gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'autoreconf'
==> gmake: Executing phase: 'configure'
==> gmake: Executing phase: 'build'
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 12.47s.  Build: 5.98s.  Install: 0.01s.  Post-install: 0.04s.  Total: 19.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h
==> Installing libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr [7/66]
==> No binary for libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 7.56s.  Build: 2.62s.  Install: 0.21s.  Post-install: 0.04s.  Total: 10.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr
==> Installing util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z [8/66]
==> No binary for util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 2.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z
==> Installing xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm [9/66]
==> No binary for xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 12.78s.  Build: 3.64s.  Install: 2.40s.  Post-install: 0.07s.  Total: 19.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm
==> Installing zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip [10/66]
==> No binary for zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip
  Stage: 0.41s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.72s.  Post-install: 0.04s.  Total: 14.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip
==> Installing findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe [11/66]
==> No binary for findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 1m 0.15s.  Build: 3.38s.  Install: 1.93s.  Post-install: 0.06s.  Total: 1m 6.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe
==> Installing boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 [12/66]
==> No binary for boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4 found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.83.0/source/boost_1_83_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
  Stage: 19.26s.  Install: 1m 16.06s.  Post-install: 1.81s.  Total: 1m 37.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
==> Installing lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj [13/66]
==> No binary for lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj
  Stage: 0.36s.  Edit: 0.00s.  Build: 1.40s.  Install: 0.14s.  Post-install: 0.05s.  Total: 1.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj
==> Installing autoconf-archive-2023.02.20-7uu6qyckwsm7hxif2be4i2nowjzaycnk [14/66]
==> No binary for autoconf-archive-2023.02.20-7uu6qyckwsm7hxif2be4i2nowjzaycnk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-7uu6qyckwsm7hxif2be4i2nowjzaycnk
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 1.58s.  Build: 0.04s.  Install: 0.22s.  Post-install: 0.10s.  Total: 2.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-archive-2023.02.20-7uu6qyckwsm7hxif2be4i2nowjzaycnk
==> Installing zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l [15/66]
==> No binary for zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l
  Stage: 1.16s.  Edit: 0.71s.  Build: 0.50s.  Install: 0.13s.  Post-install: 0.03s.  Total: 2.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l
==> Installing nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2 [16/66]
==> No binary for nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/9877caa62bd72dde1331da38ce039dadb049817a01c3bdee809da15b754771b8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 15.09s.  Build: 2.75s.  Install: 0.50s.  Post-install: 0.04s.  Total: 18.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2
==> Installing ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d [17/66]
==> No binary for ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 39.12s.  Build: 14.13s.  Install: 6.29s.  Post-install: 0.33s.  Total: 1m 0.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d
==> Installing diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy [18/66]
==> No binary for diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 40.68s.  Build: 1.72s.  Install: 1.01s.  Post-install: 0.06s.  Total: 43.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy
==> Installing pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl [19/66]
==> No binary for pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl
  Stage: 0.21s.  Edit: 0.00s.  Build: 1.23s.  Install: 0.00s.  Post-install: 0.04s.  Total: 1.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl
==> Installing libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap [20/66]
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
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 9.41s.  Build: 5.21s.  Install: 0.56s.  Post-install: 0.06s.  Total: 16.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap
==> Installing readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw [21/66]
==> No binary for readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 9.97s.  Build: 1.11s.  Install: 0.15s.  Post-install: 0.05s.  Total: 12.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw
==> Installing libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk [22/66]
==> No binary for libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 10.81s.  Build: 1.98s.  Install: 0.35s.  Post-install: 0.04s.  Total: 13.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk
==> Installing bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x [23/66]
==> No binary for bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x
  Stage: 0.29s.  Install: 1.94s.  Post-install: 0.05s.  Total: 2.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x
==> Installing m4-1.4.19-7q5aybq63whmmuvt7a2uvmq6uqvbcgfw [24/66]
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
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 51.84s.  Build: 3.42s.  Install: 0.98s.  Post-install: 0.05s.  Total: 56.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-7q5aybq63whmmuvt7a2uvmq6uqvbcgfw
==> Installing gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb [25/66]
==> No binary for gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 8.53s.  Build: 2.11s.  Install: 1.10s.  Post-install: 0.05s.  Total: 12.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb
==> Installing tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq [26/66]
==> No binary for tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 48.57s.  Build: 3.74s.  Install: 0.95s.  Post-install: 0.05s.  Total: 53.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq
==> Installing libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf [27/66]
==> No binary for libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 11.82s.  Build: 1.47s.  Install: 0.85s.  Post-install: 0.04s.  Total: 14.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf
==> Installing perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml [28/66]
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
  Stage: 2.35s.  Configure: 1m 13.41s.  Build: 25.82s.  Install: 15.56s.  Post-install: 0.38s.  Total: 1m 57.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml
==> Installing gettext-0.21.1-vmpmbsmuhpvtejtl7u4dswh3sbc6d5m4 [29/66]
==> No binary for gettext-0.21.1-vmpmbsmuhpvtejtl7u4dswh3sbc6d5m4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/50/50dbc8f39797950aa2c98e939947c527e5ac9ebd2c1b99dd7b06ba33a6767ae6.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.21.1-vmpmbsmuhpvtejtl7u4dswh3sbc6d5m4
  Stage: 1.11s.  Autoreconf: 0.00s.  Configure: 2m 14.11s.  Build: 1m 41.93s.  Install: 27.04s.  Post-install: 0.28s.  Total: 4m 24.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.21.1-vmpmbsmuhpvtejtl7u4dswh3sbc6d5m4
==> Installing libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3 [30/66]
==> No binary for libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 7.98s.  Build: 1.13s.  Install: 0.34s.  Post-install: 0.03s.  Total: 9.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3
==> Installing openssl-3.1.3-f5ga37tso5rmoxnabyy4hcfd4yadrxm7 [31/66]
==> No binary for openssl-3.1.3-f5ga37tso5rmoxnabyy4hcfd4yadrxm7 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.1.3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-f5ga37tso5rmoxnabyy4hcfd4yadrxm7
  Stage: 1.68s.  Install: 29.62s.  Post-install: 0.08s.  Total: 31.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-f5ga37tso5rmoxnabyy4hcfd4yadrxm7
==> Installing autoconf-2.69-xvs3vg7pyymthrjeel2mdzsa5bwavhqw [32/66]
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
  Stage: 1.00s.  Autoreconf: 0.00s.  Configure: 2.32s.  Build: 1.28s.  Install: 0.49s.  Post-install: 0.05s.  Total: 5.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-xvs3vg7pyymthrjeel2mdzsa5bwavhqw
==> Installing libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc [33/66]
==> No binary for libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 9.49s.  Build: 1.88s.  Install: 0.31s.  Post-install: 0.04s.  Total: 12.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc
==> Installing bison-3.8.2-uz3wsp4xrr6rzwactrfa3zwsirj4moa5 [34/66]
==> No binary for bison-3.8.2-uz3wsp4xrr6rzwactrfa3zwsirj4moa5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-uz3wsp4xrr6rzwactrfa3zwsirj4moa5
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 43.03s.  Build: 1.95s.  Install: 1.64s.  Post-install: 0.07s.  Total: 47.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-uz3wsp4xrr6rzwactrfa3zwsirj4moa5
==> Installing texinfo-7.0.3-hwtjefpamhqxifndgydq3r3vfxhkgkav [35/66]
==> No binary for texinfo-7.0.3-hwtjefpamhqxifndgydq3r3vfxhkgkav found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-hwtjefpamhqxifndgydq3r3vfxhkgkav
  Stage: 1.50s.  Autoreconf: 0.00s.  Configure: 35.91s.  Build: 3.82s.  Install: 1.70s.  Post-install: 0.13s.  Total: 43.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/texinfo-7.0.3-hwtjefpamhqxifndgydq3r3vfxhkgkav
==> Installing hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx [36/66]
==> No binary for hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 23.24s.  Build: 6.01s.  Install: 1.46s.  Post-install: 0.10s.  Total: 31.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx
==> Installing curl-8.1.2-4i7uairnth2hhg2hzv3ygmuhwwmmoc45 [37/66]
==> No binary for curl-8.1.2-4i7uairnth2hhg2hzv3ygmuhwwmmoc45 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b5/b54974d32fd610acace92e3df1f643144015ac65847f0a041fdc17db6f43f243.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.1.2-4i7uairnth2hhg2hzv3ygmuhwwmmoc45
  Stage: 1.07s.  Autoreconf: 0.00s.  Configure: 34.94s.  Build: 4.76s.  Install: 1.02s.  Post-install: 0.09s.  Total: 41.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.1.2-4i7uairnth2hhg2hzv3ygmuhwwmmoc45
==> Installing libevent-2.1.12-uuweribsdvl2oi5vvdcejjoecn6ld4lk [38/66]
==> No binary for libevent-2.1.12-uuweribsdvl2oi5vvdcejjoecn6ld4lk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-uuweribsdvl2oi5vvdcejjoecn6ld4lk
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 18.92s.  Build: 3.51s.  Install: 0.59s.  Post-install: 0.05s.  Total: 23.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-uuweribsdvl2oi5vvdcejjoecn6ld4lk
==> Installing automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp [39/66]
==> No binary for automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 3.43s.  Build: 0.47s.  Install: 0.30s.  Post-install: 0.05s.  Total: 4.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp
==> Installing krb5-1.20.1-ydkhkdvmtk3esqq7nvblwbxol2z6xcq5 [40/66]
==> No binary for krb5-1.20.1-ydkhkdvmtk3esqq7nvblwbxol2z6xcq5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-ydkhkdvmtk3esqq7nvblwbxol2z6xcq5
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 28.38s.  Build: 17.55s.  Install: 2.36s.  Post-install: 0.07s.  Total: 49.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ydkhkdvmtk3esqq7nvblwbxol2z6xcq5
==> Installing cmake-3.26.3-eto3unatd6tpci5na6fsygs6tiflqy4d [41/66]
==> No binary for cmake-3.26.3-eto3unatd6tpci5na6fsygs6tiflqy4d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-eto3unatd6tpci5na6fsygs6tiflqy4d
  Stage: 1.51s.  Bootstrap: 1m 10.28s.  Build: 1m 3.76s.  Install: 1.58s.  Post-install: 0.40s.  Total: 2m 17.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-eto3unatd6tpci5na6fsygs6tiflqy4d
==> Installing pmix-5.0.1-3df3bqifwljzl3f2ifjuvjmnhjetgyfa [42/66]
==> No binary for pmix-5.0.1-3df3bqifwljzl3f2ifjuvjmnhjetgyfa found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.1/pmix-5.0.1.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-3df3bqifwljzl3f2ifjuvjmnhjetgyfa
  Stage: 2.46s.  Autoreconf: 0.00s.  Configure: 37.71s.  Build: 1m 2.74s.  Install: 6.85s.  Post-install: 0.10s.  Total: 1m 49.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-3df3bqifwljzl3f2ifjuvjmnhjetgyfa
==> Installing gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it [43/66]
==> No binary for gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it
  Stage: 1.21s.  Autoreconf: 6.04s.  Configure: 28.29s.  Build: 10.53s.  Install: 1.02s.  Post-install: 0.04s.  Total: 47.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it
==> Installing numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei [44/66]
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
  Stage: 0.45s.  Autoreconf: 4.81s.  Configure: 5.14s.  Build: 1.50s.  Install: 0.53s.  Post-install: 0.04s.  Total: 12.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei
==> Installing openssh-9.5p1-vbtac2bepwndyv3lwodo25yfywcp2yz5 [45/66]
==> No binary for openssh-9.5p1-vbtac2bepwndyv3lwodo25yfywcp2yz5 found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.5p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-vbtac2bepwndyv3lwodo25yfywcp2yz5
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 52.34s.  Build: 3.09s.  Install: 0.47s.  Post-install: 0.05s.  Total: 57.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-vbtac2bepwndyv3lwodo25yfywcp2yz5
==> Installing eigen-3.4.0-dwsilqxthpzsn2fcddramkmay2klhmha [46/66]
==> No binary for eigen-3.4.0-dwsilqxthpzsn2fcddramkmay2klhmha found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-dwsilqxthpzsn2fcddramkmay2klhmha
  Stage: 0.90s.  Cmake: 9.36s.  Build: 0.21s.  Install: 0.39s.  Post-install: 0.10s.  Total: 11.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-dwsilqxthpzsn2fcddramkmay2klhmha
==> Installing metis-5.1.0-qn7lvb3ut3yfd2utjzmkdam3usb45c23 [47/66]
==> No binary for metis-5.1.0-qn7lvb3ut3yfd2utjzmkdam3usb45c23 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-qn7lvb3ut3yfd2utjzmkdam3usb45c23
  Stage: 0.92s.  Cmake: 1.03s.  Build: 1.62s.  Install: 0.17s.  Post-install: 0.04s.  Total: 3.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qn7lvb3ut3yfd2utjzmkdam3usb45c23
==> Installing netlib-lapack-3.11.0-qtjrbjfckdezqi46rkq2u7wxzjx7fjhr [48/66]
==> No binary for netlib-lapack-3.11.0-qtjrbjfckdezqi46rkq2u7wxzjx7fjhr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-qtjrbjfckdezqi46rkq2u7wxzjx7fjhr
  Stage: 0.67s.  Cmake: 7.41s.  Build: 32.36s.  Install: 1.06s.  Post-install: 0.06s.  Total: 41.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-qtjrbjfckdezqi46rkq2u7wxzjx7fjhr
==> Installing snappy-1.1.10-nekirooxhd5wrhpsiem4wmbutiwdy2p6 [49/66]
==> No binary for snappy-1.1.10-nekirooxhd5wrhpsiem4wmbutiwdy2p6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-nekirooxhd5wrhpsiem4wmbutiwdy2p6
  Stage: 0.53s.  Cmake: 3.95s.  Build: 1.23s.  Install: 0.08s.  Post-install: 0.04s.  Total: 5.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nekirooxhd5wrhpsiem4wmbutiwdy2p6
==> Installing libaec-1.0.6-qocbrqwy3dn3p3jhwunv4rlv32wmvjkl [50/66]
==> No binary for libaec-1.0.6-qocbrqwy3dn3p3jhwunv4rlv32wmvjkl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-qocbrqwy3dn3p3jhwunv4rlv32wmvjkl
  Stage: 0.76s.  Cmake: 0.76s.  Build: 0.79s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-qocbrqwy3dn3p3jhwunv4rlv32wmvjkl
==> Installing mpfr-4.2.0-2csf4z2g2yk7lmxy67mb6qhlbz7lwjwg [51/66]
==> No binary for mpfr-4.2.0-2csf4z2g2yk7lmxy67mb6qhlbz7lwjwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-2csf4z2g2yk7lmxy67mb6qhlbz7lwjwg
  Stage: 0.91s.  Autoreconf: 9.76s.  Configure: 14.85s.  Build: 5.55s.  Install: 0.59s.  Post-install: 0.05s.  Total: 31.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-2csf4z2g2yk7lmxy67mb6qhlbz7lwjwg
==> Installing openmpi-4.1.3-ty5vps6wwk3wsfulmeuzo24zeh2trup7 [52/66]
==> No binary for openmpi-4.1.3-ty5vps6wwk3wsfulmeuzo24zeh2trup7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-ty5vps6wwk3wsfulmeuzo24zeh2trup7
  Stage: 3.03s.  Autoreconf: 0.00s.  Configure: 3m 35.67s.  Build: 3m 11.80s.  Install: 26.86s.  Post-install: 0.13s.  Total: 7m 17.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ty5vps6wwk3wsfulmeuzo24zeh2trup7
==> Installing superlu-5.3.0-3wp5rh446wz3dbql3rttgssncq25jrac [53/66]
==> No binary for superlu-5.3.0-3wp5rh446wz3dbql3rttgssncq25jrac found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-3wp5rh446wz3dbql3rttgssncq25jrac
  Stage: 0.72s.  Cmake: 1.16s.  Build: 1.44s.  Install: 0.19s.  Post-install: 0.04s.  Total: 3.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-3wp5rh446wz3dbql3rttgssncq25jrac
==> Installing c-blosc-1.21.4-yrbquaqsxu6o5dwk5ty7y7ztl235rlk7 [54/66]
==> No binary for c-blosc-1.21.4-yrbquaqsxu6o5dwk5ty7y7ztl235rlk7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e7/e72bd03827b8564bbb3dc3ea0d0e689b4863871ce3861d946f2efd7a186ecf3e.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.4-yrbquaqsxu6o5dwk5ty7y7ztl235rlk7
  Stage: 0.76s.  Cmake: 0.51s.  Build: 0.84s.  Install: 0.12s.  Post-install: 0.04s.  Total: 2.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-yrbquaqsxu6o5dwk5ty7y7ztl235rlk7
==> Installing suite-sparse-5.13.0-dc3zom6crhzxirtkw5ix65k3pirkevnv [55/66]
==> No binary for suite-sparse-5.13.0-dc3zom6crhzxirtkw5ix65k3pirkevnv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-dc3zom6crhzxirtkw5ix65k3pirkevnv
  Stage: 5.09s.  Install: 18.57s.  Post-install: 0.06s.  Total: 23.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-dc3zom6crhzxirtkw5ix65k3pirkevnv
==> Installing parmetis-4.0.3-w3ovo6cybh2ryt2qgevm4pquah26ztib [56/66]
==> No binary for parmetis-4.0.3-w3ovo6cybh2ryt2qgevm4pquah26ztib found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-w3ovo6cybh2ryt2qgevm4pquah26ztib
  Stage: 0.47s.  Cmake: 0.71s.  Build: 1.56s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-w3ovo6cybh2ryt2qgevm4pquah26ztib
==> Installing arpack-ng-3.8.0-6qfz6mp62oweqtm464g3cicaeccn5y6d [57/66]
==> No binary for arpack-ng-3.8.0-6qfz6mp62oweqtm464g3cicaeccn5y6d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-6qfz6mp62oweqtm464g3cicaeccn5y6d
  Stage: 0.63s.  Cmake: 7.78s.  Build: 3.71s.  Install: 0.20s.  Post-install: 0.05s.  Total: 12.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-6qfz6mp62oweqtm464g3cicaeccn5y6d
==> Installing hdf5-1.14.2-jqwcaukzkkez5bscfbnj5xuowmvzwcdn [58/66]
==> No binary for hdf5-1.14.2-jqwcaukzkkez5bscfbnj5xuowmvzwcdn found: installing from source
==> Fetching https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.14/hdf5-1.14.2/src/hdf5-1.14.2.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.2-jqwcaukzkkez5bscfbnj5xuowmvzwcdn
  Stage: 14.20s.  Cmake: 21.04s.  Build: 22.70s.  Install: 0.73s.  Post-install: 0.18s.  Total: 58.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-jqwcaukzkkez5bscfbnj5xuowmvzwcdn
==> Installing parallel-netcdf-1.12.3-47hxcqzyykwdn6icfzbxpnixyzr3up7w [59/66]
==> No binary for parallel-netcdf-1.12.3-47hxcqzyykwdn6icfzbxpnixyzr3up7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-47hxcqzyykwdn6icfzbxpnixyzr3up7w
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 31.37s.  Build: 33.65s.  Install: 1.61s.  Post-install: 0.07s.  Total: 1m 7.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-47hxcqzyykwdn6icfzbxpnixyzr3up7w
==> Installing superlu-dist-8.1.2-mgvqwmgir7oi6ntbxeeknywnqgimj4et [60/66]
==> No binary for superlu-dist-8.1.2-mgvqwmgir7oi6ntbxeeknywnqgimj4et found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b16c442bb01ea8b298c0aab9a2584aa4615d09786aac968cb2f3118c058206b.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.1.2-mgvqwmgir7oi6ntbxeeknywnqgimj4et
  Stage: 0.81s.  Cmake: 9.15s.  Build: 9.22s.  Install: 0.28s.  Post-install: 0.08s.  Total: 19.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-mgvqwmgir7oi6ntbxeeknywnqgimj4et
==> Installing armadillo-9.800.3-ti2tjwohbue5z4b5u5bzjwivli5233wn [61/66]
==> No binary for armadillo-9.800.3-ti2tjwohbue5z4b5u5bzjwivli5233wn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-ti2tjwohbue5z4b5u5bzjwivli5233wn
  Stage: 1.33s.  Cmake: 0.74s.  Build: 0.68s.  Install: 0.14s.  Post-install: 0.11s.  Total: 3.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-ti2tjwohbue5z4b5u5bzjwivli5233wn
==> Installing cgns-4.4.0-35qvzew2vbkbreqjyxxb3r6uowtr62ug [62/66]
==> No binary for cgns-4.4.0-35qvzew2vbkbreqjyxxb3r6uowtr62ug found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-35qvzew2vbkbreqjyxxb3r6uowtr62ug
  Stage: 0.66s.  Cmake: 2.49s.  Build: 27.13s.  Install: 0.29s.  Post-install: 0.05s.  Total: 30.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-35qvzew2vbkbreqjyxxb3r6uowtr62ug
==> Installing matio-1.5.17-pbcfau4rrakg722ikcq4zeiocibau2c5 [63/66]
==> No binary for matio-1.5.17-pbcfau4rrakg722ikcq4zeiocibau2c5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-pbcfau4rrakg722ikcq4zeiocibau2c5
  Stage: 0.99s.  Autoreconf: 0.00s.  Configure: 9.57s.  Build: 15.86s.  Install: 0.34s.  Post-install: 0.05s.  Total: 26.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-pbcfau4rrakg722ikcq4zeiocibau2c5
==> Installing netcdf-c-4.9.2-nhqmt5vsgq54bhua27jt6wvsyunhoxlq [64/66]
==> No binary for netcdf-c-4.9.2-nhqmt5vsgq54bhua27jt6wvsyunhoxlq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-nhqmt5vsgq54bhua27jt6wvsyunhoxlq
  Stage: 2.50s.  Autoreconf: 0.00s.  Configure: 28.98s.  Build: 15.04s.  Install: 2.02s.  Post-install: 0.06s.  Total: 48.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nhqmt5vsgq54bhua27jt6wvsyunhoxlq
==> Installing trilinos-14.0.0-kkc4ap6c5zqdsfzjdflmb7xnho2o7mv5 [65/66]
==> No binary for trilinos-14.0.0-kkc4ap6c5zqdsfzjdflmb7xnho2o7mv5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-kkc4ap6c5zqdsfzjdflmb7xnho2o7mv5
  Stage: 14.97s.  Cmake: 20.99s.  Build: 10m 53.64s.  Install: 3.71s.  Post-install: 1.13s.  Total: 11m 35.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-kkc4ap6c5zqdsfzjdflmb7xnho2o7mv5
==> Installing moris-main-7cdokbam6ccqtd6lfxbeeusla7kw765n [66/66]
==> No binary for moris-main-7cdokbam6ccqtd6lfxbeeusla7kw765n found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-7cdokbam6ccqtd6lfxbeeusla7kw765n
  Stage: 0.00s.  Cmake: 6.64s.  Build: 4m 35.92s.  Install: 5.74s.  Post-install: 3.08s.  Total: 4m 51.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-7cdokbam6ccqtd6lfxbeeusla7kw765n
==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x
==> Installing libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu [6/73]
==> No binary for libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 6.62s.  Build: 0.68s.  Install: 0.31s.  Post-install: 0.04s.  Total: 8.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip
==> Installing libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5 [10/73]
==> No binary for libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 9.04s.  Build: 1.24s.  Install: 0.44s.  Post-install: 0.05s.  Total: 11.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l
==> Installing pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7 [18/73]
==> No binary for pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 6.93s.  Build: 12.90s.  Install: 0.90s.  Post-install: 0.08s.  Total: 21.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7
==> Installing numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6 [19/73]
==> No binary for numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 7.98s.  Build: 0.20s.  Install: 1.16s.  Post-install: 0.06s.  Total: 10.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-f5ga37tso5rmoxnabyy4hcfd4yadrxm7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw
==> Installing libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x [23/73]
==> No binary for libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 10.08s.  Build: 1.23s.  Install: 0.50s.  Post-install: 0.09s.  Total: 12.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap
==> Installing util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk [25/73]
==> No binary for util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk
  Stage: 1.37s.  Autoreconf: 0.00s.  Configure: 27.56s.  Build: 0.78s.  Install: 0.65s.  Post-install: 0.07s.  Total: 30.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-dwsilqxthpzsn2fcddramkmay2klhmha
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-qtjrbjfckdezqi46rkq2u7wxzjx7fjhr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nekirooxhd5wrhpsiem4wmbutiwdy2p6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-qocbrqwy3dn3p3jhwunv4rlv32wmvjkl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qn7lvb3ut3yfd2utjzmkdam3usb45c23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-2csf4z2g2yk7lmxy67mb6qhlbz7lwjwg
==> Installing swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm [34/73]
==> No binary for swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 12.74s.  Build: 4.17s.  Install: 7.81s.  Post-install: 0.12s.  Total: 25.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-uuweribsdvl2oi5vvdcejjoecn6ld4lk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.1.2-4i7uairnth2hhg2hzv3ygmuhwwmmoc45
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb
==> Installing sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct [39/73]
==> No binary for sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7a/7abcfd161c6e2742ca5c6c0895d1f853c940f203304a0b49da4e1eca5d088ca6.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 6.57s.  Build: 1m 0.62s.  Install: 0.32s.  Post-install: 0.06s.  Total: 1m 8.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct
==> Installing expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen [40/73]
==> No binary for expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 8.80s.  Build: 4.79s.  Install: 0.51s.  Post-install: 0.04s.  Total: 15.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-3wp5rh446wz3dbql3rttgssncq25jrac
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-yrbquaqsxu6o5dwk5ty7y7ztl235rlk7
==> Installing Tpmumps-3.0.4-mzzbwp237p2k5zer5n2ag56vhchhkhob [44/73]
==> No binary for Tpmumps-3.0.4-mzzbwp237p2k5zer5n2ag56vhchhkhob found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-mzzbwp237p2k5zer5n2ag56vhchhkhob
  Stage: 1.50s.  Autoreconf: 0.60s.  Configure: 7.65s.  Build: 14.08s.  Install: 0.28s.  Post-install: 0.04s.  Total: 24.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-mzzbwp237p2k5zer5n2ag56vhchhkhob
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-dc3zom6crhzxirtkw5ix65k3pirkevnv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-eto3unatd6tpci5na6fsygs6tiflqy4d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.21.1-vmpmbsmuhpvtejtl7u4dswh3sbc6d5m4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-3df3bqifwljzl3f2ifjuvjmnhjetgyfa
==> Installing ipopt-3.14.5-x5o5rprw2occqilzaeckndd4p6coxmz7 [49/73]
==> No binary for ipopt-3.14.5-x5o5rprw2occqilzaeckndd4p6coxmz7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-x5o5rprw2occqilzaeckndd4p6coxmz7
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 14.00s.  Build: 1m 48.40s.  Install: 1.09s.  Post-install: 0.05s.  Total: 2m 4.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-x5o5rprw2occqilzaeckndd4p6coxmz7
==> Installing googletest-1.12.1-ftajehzlrn4e4pegv6hinzracwgmqwpz [50/73]
==> No binary for googletest-1.12.1-ftajehzlrn4e4pegv6hinzracwgmqwpz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-ftajehzlrn4e4pegv6hinzracwgmqwpz
  Stage: 0.57s.  Cmake: 1.15s.  Build: 8.83s.  Install: 0.16s.  Post-install: 0.04s.  Total: 10.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ftajehzlrn4e4pegv6hinzracwgmqwpz
==> Installing python-3.11.6-cqpboacvmj55xgeqa2y3xkags6c3fqyn [51/73]
==> No binary for python-3.11.6-cqpboacvmj55xgeqa2y3xkags6c3fqyn found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.6/Python-3.11.6.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-cqpboacvmj55xgeqa2y3xkags6c3fqyn
  Stage: 1.16s.  Configure: 1m 1.35s.  Build: 19.28s.  Install: 10.52s.  Post-install: 1.08s.  Total: 1m 33.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-cqpboacvmj55xgeqa2y3xkags6c3fqyn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ydkhkdvmtk3esqq7nvblwbxol2z6xcq5
==> Installing esp-121Lin-zpsgmdkmw56spx5vqrforler74fw4abf [53/73]
==> No binary for esp-121Lin-zpsgmdkmw56spx5vqrforler74fw4abf found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-zpsgmdkmw56spx5vqrforler74fw4abf
  Stage: 54.19s.  Install: 0.46s.  Post-install: 0.85s.  Total: 55.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zpsgmdkmw56spx5vqrforler74fw4abf
==> Installing py-pip-23.1.2-yfc37erpqe3jnnombknpqtt72dyortlt [54/73]
==> No binary for py-pip-23.1.2-yfc37erpqe3jnnombknpqtt72dyortlt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-yfc37erpqe3jnnombknpqtt72dyortlt
  Stage: 0.54s.  Install: 2.34s.  Post-install: 0.16s.  Total: 3.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-yfc37erpqe3jnnombknpqtt72dyortlt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-vbtac2bepwndyv3lwodo25yfywcp2yz5
==> Installing py-wheel-0.41.2-gfcutpecxehmkonai452mns6p3q4quoq [56/73]
==> No binary for py-wheel-0.41.2-gfcutpecxehmkonai452mns6p3q4quoq found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-gfcutpecxehmkonai452mns6p3q4quoq
  Stage: 0.66s.  Install: 0.51s.  Post-install: 0.04s.  Total: 1.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-gfcutpecxehmkonai452mns6p3q4quoq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ty5vps6wwk3wsfulmeuzo24zeh2trup7
==> Installing py-setuptools-63.4.3-3koklgehkwvogybuquytxh7dkvpchdyn [58/73]
==> No binary for py-setuptools-63.4.3-3koklgehkwvogybuquytxh7dkvpchdyn found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/s/setuptools/setuptools-63.4.3.tar.gz
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-63.4.3-3koklgehkwvogybuquytxh7dkvpchdyn
  Stage: 1.11s.  Install: 1.85s.  Post-install: 0.10s.  Total: 3.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-63.4.3-3koklgehkwvogybuquytxh7dkvpchdyn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-47hxcqzyykwdn6icfzbxpnixyzr3up7w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-jqwcaukzkkez5bscfbnj5xuowmvzwcdn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-w3ovo6cybh2ryt2qgevm4pquah26ztib
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-6qfz6mp62oweqtm464g3cicaeccn5y6d
==> Installing py-cython-0.29.36-vcaymdbb3id7e6bwt3bute7glu5245az [63/73]
==> No binary for py-cython-0.29.36-vcaymdbb3id7e6bwt3bute7glu5245az found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/41c0cfd2d754e383c9eeb95effc9aa4ab847d0c9747077ddd7c0dcb68c3bc01f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-cython/5712.patch
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-0.29.36-vcaymdbb3id7e6bwt3bute7glu5245az
  Stage: 0.48s.  Install: 48.14s.  Post-install: 0.11s.  Total: 48.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-0.29.36-vcaymdbb3id7e6bwt3bute7glu5245az
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nhqmt5vsgq54bhua27jt6wvsyunhoxlq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-35qvzew2vbkbreqjyxxb3r6uowtr62ug
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-pbcfau4rrakg722ikcq4zeiocibau2c5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-mgvqwmgir7oi6ntbxeeknywnqgimj4et
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-ti2tjwohbue5z4b5u5bzjwivli5233wn
==> Installing py-numpy-1.25.2-q7zw7ckdm4isjkkz5gfcq3oj3kcxmld3 [69/73]
==> No binary for py-numpy-1.25.2-q7zw7ckdm4isjkkz5gfcq3oj3kcxmld3 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.25.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.25.2-q7zw7ckdm4isjkkz5gfcq3oj3kcxmld3
  Stage: 1.37s.  Install: 2m 55.29s.  Post-install: 0.25s.  Total: 2m 57.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.25.2-q7zw7ckdm4isjkkz5gfcq3oj3kcxmld3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-kkc4ap6c5zqdsfzjdflmb7xnho2o7mv5
==> Installing nlopt-2.7.0-q65xwlddmeux2ytnkhihgta7luwmbqe7 [71/73]
==> No binary for nlopt-2.7.0-q65xwlddmeux2ytnkhihgta7luwmbqe7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-q65xwlddmeux2ytnkhihgta7luwmbqe7
  Stage: 0.79s.  Cmake: 5.61s.  Build: 7.89s.  Install: 0.17s.  Post-install: 0.05s.  Total: 14.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-q65xwlddmeux2ytnkhihgta7luwmbqe7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-7cdokbam6ccqtd6lfxbeeusla7kw765n
==> Installing platoengine-develop-nefkbbgjli7obufaoy4rtqq7tndj2dnc [73/73]
==> No binary for platoengine-develop-nefkbbgjli7obufaoy4rtqq7tndj2dnc found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-nefkbbgjli7obufaoy4rtqq7tndj2dnc
  Stage: 0.00s.  Cmake: 7.59s.  Build: 1m 45.97s.  Install: 0.91s.  Post-install: 0.55s.  Total: 1m 55.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-nefkbbgjli7obufaoy4rtqq7tndj2dnc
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
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-q6alekfa2r46a5go73wczpwvj6utare4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmp-6.2.1-fgt4hsscjunnbo2d4ajzpvl6rb5we6it
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-f5ga37tso5rmoxnabyy4hcfd4yadrxm7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nekirooxhd5wrhpsiem4wmbutiwdy2p6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qn7lvb3ut3yfd2utjzmkdam3usb45c23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-qtjrbjfckdezqi46rkq2u7wxzjx7fjhr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ftajehzlrn4e4pegv6hinzracwgmqwpz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-qocbrqwy3dn3p3jhwunv4rlv32wmvjkl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/eigen-3.4.0-dwsilqxthpzsn2fcddramkmay2klhmha
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/mpfr-4.2.0-2csf4z2g2yk7lmxy67mb6qhlbz7lwjwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.1.2-4i7uairnth2hhg2hzv3ygmuhwwmmoc45
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-uuweribsdvl2oi5vvdcejjoecn6ld4lk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-yrbquaqsxu6o5dwk5ty7y7ztl235rlk7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-mzzbwp237p2k5zer5n2ag56vhchhkhob
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-5.3.0-3wp5rh446wz3dbql3rttgssncq25jrac
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/suite-sparse-5.13.0-dc3zom6crhzxirtkw5ix65k3pirkevnv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-eto3unatd6tpci5na6fsygs6tiflqy4d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.21.1-vmpmbsmuhpvtejtl7u4dswh3sbc6d5m4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-x5o5rprw2occqilzaeckndd4p6coxmz7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-3df3bqifwljzl3f2ifjuvjmnhjetgyfa
==> Installing arborx-v1.1-5spxcn63f7icnr4xlqzldr346r3z7y24 [51/72]
==> No binary for arborx-v1.1-5spxcn63f7icnr4xlqzldr346r3z7y24 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-5spxcn63f7icnr4xlqzldr346r3z7y24
  Stage: 0.55s.  Cmake: 0.34s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-5spxcn63f7icnr4xlqzldr346r3z7y24
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ydkhkdvmtk3esqq7nvblwbxol2z6xcq5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-cqpboacvmj55xgeqa2y3xkags6c3fqyn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-vbtac2bepwndyv3lwodo25yfywcp2yz5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zpsgmdkmw56spx5vqrforler74fw4abf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-63.4.3-3koklgehkwvogybuquytxh7dkvpchdyn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ty5vps6wwk3wsfulmeuzo24zeh2trup7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.25.2-q7zw7ckdm4isjkkz5gfcq3oj3kcxmld3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-w3ovo6cybh2ryt2qgevm4pquah26ztib
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-47hxcqzyykwdn6icfzbxpnixyzr3up7w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arpack-ng-3.8.0-6qfz6mp62oweqtm464g3cicaeccn5y6d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-jqwcaukzkkez5bscfbnj5xuowmvzwcdn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-q65xwlddmeux2ytnkhihgta7luwmbqe7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/superlu-dist-8.1.2-mgvqwmgir7oi6ntbxeeknywnqgimj4et
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/armadillo-9.800.3-ti2tjwohbue5z4b5u5bzjwivli5233wn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-35qvzew2vbkbreqjyxxb3r6uowtr62ug
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nhqmt5vsgq54bhua27jt6wvsyunhoxlq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-pbcfau4rrakg722ikcq4zeiocibau2c5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-kkc4ap6c5zqdsfzjdflmb7xnho2o7mv5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/moris-main-7cdokbam6ccqtd6lfxbeeusla7kw765n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-nefkbbgjli7obufaoy4rtqq7tndj2dnc
==> Installing platoanalyze-develop-ptxzlohulq4l4xvkgo4rnoxz4cs2ajdo [72/72]
==> No binary for platoanalyze-develop-ptxzlohulq4l4xvkgo4rnoxz4cs2ajdo found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-ptxzlohulq4l4xvkgo4rnoxz4cs2ajdo
  Stage: 0.00s.  Cmake: 3.69s.  Build: 6m 56.53s.  Install: 0.78s.  Post-install: 0.23s.  Total: 7m 1.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ptxzlohulq4l4xvkgo4rnoxz4cs2ajdo
==> Updating view at /projects/NT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-nefkbbg
Test project /projects/NT_Morph/engine/spack-build-nefkbbg
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.21 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.92 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.26 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   57.69 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    1.47 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed   11.32 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  780.02 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.78 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed  181.16 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    9.78 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed  146.58 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  255.26 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed   10.34 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed  658.38 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  1189.24 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  1187.90 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.56 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.63 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.59 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    0.57 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   49.56 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  2177.33 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  2176.69 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    7.30 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed  152.25 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    0.29 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 3039.35 sec*proc (4 tests)
medium    = 3318.94 sec*proc (8 tests)
small     =  28.83 sec*proc (7 tests)

Total Test time (real) = 9065.14 sec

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
Output from these tests are in: /projects/NT_Morph/engine/spack-build-nefkbbg/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Internal ctest changing into directory: /projects/NT_Morph/analyze/spack-build-ptxzloh
Test project /projects/NT_Morph/analyze/spack-build-ptxzloh
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.29 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................   Passed    0.26 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................   Passed    0.28 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................   Passed    0.31 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.24 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.24 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.18 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................   Passed    0.25 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................   Passed    0.28 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................   Passed    0.25 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.17 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.18 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.24 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................   Passed    0.28 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................   Passed    0.29 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................   Passed    0.30 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................   Passed    0.27 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................   Passed    0.32 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................   Passed    0.27 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................   Passed    0.25 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................   Passed    0.26 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................   Passed    0.31 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............   Passed    0.28 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................   Passed    0.26 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.30 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........   Passed    0.26 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...   Passed    0.30 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................   Passed    0.34 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.23 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   11.31 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

94% tests passed, 2 tests failed out of 31

Total Test time (real) =  21.04 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	 30 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/analyze/spack-build-ptxzloh/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building plain Plato!
Cloning into 'spack'...
Cloning into 'engine'...
Updating files:  90% (1189/1312)Updating files:  91% (1194/1312)Updating files:  92% (1208/1312)Updating files:  93% (1221/1312)Updating files:  94% (1234/1312)Updating files:  95% (1247/1312)Updating files:  96% (1260/1312)Updating files:  97% (1273/1312)Updating files:  98% (1286/1312)Updating files:  99% (1299/1312)Updating files: 100% (1312/1312)Updating files: 100% (1312/1312), done.
Cloning into 'analyze'...
==> Created environment in /projects/MFNT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/MFNT_Morph
==> gcc@9.5.0 has been removed
==> gcc@12.3.0 has been removed
==> Added repo with namespace 'plato'.
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^cmake@3.26.3 ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing ^trilinos~mumps to environment /projects/MFNT_Morph
==> Configuring spec platoengine@=develop for development at path engine
==> Configuring spec platoanalyze@=develop for development at path analyze
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^cmake@3.26.3 ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing ^trilinos~mumps
 -   gblvtcx  platoanalyze@develop%gcc@11.4.0~amgx~cuda+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests build_system=cmake build_type=Release dev_path=/projects/MFNT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   5spxcn6      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   eto3una      ^cmake@3.26.3%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   4i7uair          ^curl@8.1.2%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   hcq6m7v              ^nghttp2@1.52.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iiudiih          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   35jd4uc          ^zlib-ng@2.1.3%gcc@11.4.0+compat+opt build_system=autotools patches=299b958,ae9077a,b692621 arch=linux-ubuntu22.04-cascadelake
 -   zpsgmdk      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cdhpup5      ^gmake@4.4.1%gcc@11.4.0~guile build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qtjrbjf      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   sgzkqwp      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/MFNT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   3c5yokg          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   ftajehz          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   x5o5rpr          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mzzbwp2              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q65xwld          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   arb3ulc              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ln2pnoq                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3sa6vr4          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5ze7jz5          ^openmpi@4.1.6%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   xavs2n4              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   xvs3vg7                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-cascadelake
 -   a2ucqae                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   znrwqyl                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vbtac2b              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ydkhkdv                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uz3wsp4                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mu43v6e                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   wqhbaig                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   obi2txo              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   mqd67zj                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   3df3bqi              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uuwerib                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q7zw7ck          ^py-numpy@1.25.2%gcc@11.4.0+blas+lapack build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   vcaymdb              ^py-cython@0.29.36%gcc@11.4.0 build_system=python_pip patches=c4369ad arch=linux-ubuntu22.04-cascadelake
 -   yfc37er              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3koklge              ^py-setuptools@63.4.3%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   gfcutpe              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cqpboac      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   f56cpc6          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   y5d4sip              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   k75ttkr          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   soqi3h4              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dhl3qhv                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zvvdcaa          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vmpmbsm          ^gettext@0.21.1%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   swsd3q2              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   m2alymk              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pgt2fwj              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   lawxu52                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   caartvn          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   urindx6          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   f5ga37t          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   q3cafyy              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   7czcbkh          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iy3ba7j          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   p4qbaot          ^sqlite@3.42.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   msguezd          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nvezb3l          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ui67fuj      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   53xbgt3          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   t3pnaap              ^hdf5@1.14.2%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   5tm6h5v          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ceek7pg              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jeovqwc                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6pkbbqd          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qn7lvb3          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   ojaptst          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   yrbquaq              ^c-blosc@1.21.4%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ccgq4hq                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   nekiroo                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   qocbrqw              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   cd7ifz6              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   zgcsqfe          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7q5aybq              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   pdskeaa                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   h3pkpfo          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   7bmcnip          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake

==> Installing pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu [1/78]
==> No binary for pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 5.04s.  Build: 1.20s.  Install: 0.41s.  Post-install: 0.05s.  Total: 7.36s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-7czcbkhw2dr6xyb5fqt6zwbrkxbdaacu
==> Installing ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh [2/78]
==> No binary for ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
  Stage: 0.35s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.41s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-q3cafyyy5c53hkieisrjvdlcya4iufxh
==> Installing berkeley-db-18.1.40-mqd67zjpwsjjtz7qyfwlowympket53y7 [3/78]
==> No binary for berkeley-db-18.1.40-mqd67zjpwsjjtz7qyfwlowympket53y7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-mqd67zjpwsjjtz7qyfwlowympket53y7
  Stage: 1.43s.  Autoreconf: 0.00s.  Configure: 22.41s.  Build: 5.67s.  Install: 0.85s.  Post-install: 0.05s.  Total: 30.46s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-mqd67zjpwsjjtz7qyfwlowympket53y7
==> Installing libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7 [4/78]
==> No binary for libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 22.09s.  Build: 7.92s.  Install: 1.29s.  Post-install: 0.06s.  Total: 31.86s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-swsd3q2aepihf2xy4fva7gynrmzpsqp7
==> Installing zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk [5/78]
==> No binary for zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.3.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1542.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1561.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/zlib-ng/pr-1562.patch
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk
  Stage: 2.16s.  Autoreconf: 0.00s.  Configure: 4.79s.  Build: 1.05s.  Install: 0.14s.  Post-install: 0.06s.  Total: 8.26s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.3-35jd4uciudyhqx3pw4tyqluabaobhndk
==> Installing gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h [6/78]
==> No binary for gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'autoreconf'
==> gmake: Executing phase: 'configure'
==> gmake: Executing phase: 'build'
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 12.65s.  Build: 5.99s.  Install: 0.01s.  Post-install: 0.06s.  Total: 19.35s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-cdhpup565vu2ryyvcujm7enpifcp7c4h
==> Installing libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu [7/78]
==> No binary for libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 6.73s.  Build: 0.69s.  Install: 0.32s.  Post-install: 0.05s.  Total: 8.13s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-dhl3qhv5gzuh5julr4ywnrcngnxyxonu
==> Installing xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm [8/78]
==> No binary for xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 12.64s.  Build: 3.64s.  Install: 2.44s.  Post-install: 0.07s.  Total: 19.50s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.1-nvezb3lt6iq7utqp6rsy4rmhqtq375rm
==> Installing zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip [9/78]
==> No binary for zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip
  Stage: 0.38s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.32s.  Post-install: 0.07s.  Total: 13.81s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-cd7ifz6svzv5zajvc7lyugvomp45tpip
==> Installing libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5 [10/78]
==> No binary for libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 8.99s.  Build: 1.25s.  Install: 0.48s.  Post-install: 0.04s.  Total: 11.26s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-caartvn6463eriqtzbmkfxrykhcwr5i5
==> Installing boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf [11/78]
==> No binary for boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.83.0/source/boost_1_83_0.tar.bz2
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
  Stage: 19.83s.  Install: 46.00s.  Post-install: 1.79s.  Total: 1m 7.65s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.83.0-3c5yokg7rh3mzzuyznwuwsllzlex3zpf
==> Installing pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7 [12/78]
==> No binary for pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 6.82s.  Build: 12.86s.  Install: 0.88s.  Post-install: 0.07s.  Total: 21.64s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-ln2pnoq2i52xru3oj2ccio3tdakweew7
==> Installing numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6 [13/78]
==> No binary for numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 7.93s.  Build: 0.19s.  Install: 1.14s.  Post-install: 0.04s.  Total: 9.66s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-3sa6vr477fkkaawc6bclohah3o3hthz6
==> Installing libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr [14/78]
==> No binary for libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 7.47s.  Build: 2.59s.  Install: 0.21s.  Post-install: 0.04s.  Total: 10.72s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-pdskeaabsyk47fmsopqwtb5eolxi6xcr
==> Installing util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z [15/78]
==> No binary for util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z
  Stage: 0.23s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.04s.  Total: 1.89s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-jeovqwc5pgeq3sqvdorhq4nsmyzlko4z
==> Installing findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe [16/78]
==> No binary for findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 1m 0.42s.  Build: 3.35s.  Install: 1.88s.  Post-install: 0.05s.  Total: 1m 6.32s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-mu43v6e5jnkluk7lbetzjmopztqwhkqe
==> Installing lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj [17/78]
==> No binary for lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj
  Stage: 0.28s.  Edit: 0.00s.  Build: 1.42s.  Install: 0.15s.  Post-install: 0.04s.  Total: 1.93s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ccgq4hqwbh7lexpoeeum7z3od3jtctuj
==> Installing zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l [18/78]
==> No binary for zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l
  Stage: 1.17s.  Edit: 0.71s.  Build: 0.54s.  Install: 0.12s.  Post-install: 0.05s.  Total: 2.63s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-7bmcnipwi7rbjrfvo5vgxyh372jswc5l
==> Installing ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d [19/78]
==> No binary for ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 39.06s.  Build: 14.17s.  Install: 6.32s.  Post-install: 0.33s.  Total: 1m 0.37s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-iiudiiha4fveo4sfyudgdqoterkyfq6d
==> Installing util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk [20/78]
==> No binary for util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk
  Stage: 0.86s.  Autoreconf: 0.00s.  Configure: 27.29s.  Build: 0.84s.  Install: 0.68s.  Post-install: 0.05s.  Total: 29.79s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-msguezdu4fmia4b7k6nko2l3gtxwg7wk
==> Installing nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2 [21/78]
==> No binary for nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/9877caa62bd72dde1331da38ce039dadb049817a01c3bdee809da15b754771b8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 15.20s.  Build: 2.77s.  Install: 0.53s.  Post-install: 0.04s.  Total: 19.08s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.52.0-hcq6m7vnbo7jz7ld2ggg6sehe373xey2
==> Installing diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy [22/78]
==> No binary for diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 41.00s.  Build: 1.72s.  Install: 1.07s.  Post-install: 0.05s.  Total: 44.33s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.9-y5d4sip34m5kqoucvtj4lm3xh2jwn5xy
==> Installing pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl [23/78]
==> No binary for pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl
  Stage: 0.24s.  Edit: 0.00s.  Build: 1.21s.  Install: 0.00s.  Post-install: 0.04s.  Total: 1.54s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.7-lawxu52inyf5gl4zgkrwc2tqedqh66jl
==> Installing libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x [24/78]
==> No binary for libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 10.03s.  Build: 1.24s.  Install: 0.54s.  Post-install: 0.07s.  Total: 12.23s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.11.7-soqi3h4ytvy7pr2j2x6tzurd6ok3ht2x
==> Installing libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap [25/78]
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
  Stage: 1.28s.  Autoreconf: 0.00s.  Configure: 9.30s.  Build: 5.24s.  Install: 0.55s.  Post-install: 0.06s.  Total: 16.50s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-m2alymkxo7ter7uhzzqxap7gl2wpedap
==> Installing swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm [26/78]
==> No binary for swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm
  Stage: 1.30s.  Autoreconf: 0.00s.  Configure: 12.73s.  Build: 4.17s.  Install: 7.91s.  Post-install: 0.12s.  Total: 26.30s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-arb3ulcgfoguy57luuuc56co5o6662vm
==> Installing readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw [27/78]
==> No binary for readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 10.01s.  Build: 1.24s.  Install: 0.16s.  Post-install: 0.05s.  Total: 12.07s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-iy3ba7jvoc3dh3ryt2xej6qqt2ckjazw
==> Installing libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk [28/78]
==> No binary for libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 10.88s.  Build: 1.95s.  Install: 0.35s.  Post-install: 0.04s.  Total: 13.59s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20210216-wqhbaigqyokc57yd6xztlftpsq7wjrfk
==> Installing m4-1.4.19-7q5aybq63whmmuvt7a2uvmq6uqvbcgfw [29/78]
==> No binary for m4-1.4.19-7q5aybq63whmmuvt7a2uvmq6uqvbcgfw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-7q5aybq63whmmuvt7a2uvmq6uqvbcgfw
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 51.77s.  Build: 3.45s.  Install: 1.08s.  Post-install: 0.05s.  Total: 56.87s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-7q5aybq63whmmuvt7a2uvmq6uqvbcgfw
==> Installing bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x [30/78]
==> No binary for bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x
  Stage: 0.31s.  Install: 1.94s.  Post-install: 0.04s.  Total: 2.32s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-f56cpc6kndpplvxvsmkzqngdbiyzpq3x
==> Installing expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen [31/78]
==> No binary for expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 8.83s.  Build: 4.93s.  Install: 0.51s.  Post-install: 0.04s.  Total: 14.71s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.5.0-k75ttkrc233mi73kq2ooo3ogqiopxgen
==> Installing sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct [32/78]
==> No binary for sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7a/7abcfd161c6e2742ca5c6c0895d1f853c940f203304a0b49da4e1eca5d088ca6.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 6.55s.  Build: 1m 0.64s.  Install: 0.29s.  Post-install: 0.07s.  Total: 1m 8.04s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.42.0-p4qbaotnxoppoq7ptgw2genukvhbbtct
==> Installing gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb [33/78]
==> No binary for gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 8.45s.  Build: 2.10s.  Install: 1.05s.  Post-install: 0.04s.  Total: 12.04s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-zvvdcaaps6ssn2mqbnywiwkrdhivruvb
==> Installing libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf [34/78]
==> No binary for libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 11.87s.  Build: 1.51s.  Install: 0.85s.  Post-install: 0.04s.  Total: 14.71s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-znrwqylmrv5ws3uxwbxp6dhf4byzvdjf
==> Installing tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq [35/78]
==> No binary for tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 48.59s.  Build: 3.87s.  Install: 0.94s.  Post-install: 0.05s.  Total: 54.01s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-pgt2fwj5md2nbozb3kycq5fy334pefmq
==> Installing perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml [36/78]
==> No binary for perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml found: installing from source
File cpan/Compress-Raw-Zlib/Makefile.PL is read-only; trying to patch anyway
File cpan/Compress-Raw-Zlib/Zlib.xs is read-only; trying to patch anyway
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-obi2txormv3shbutdiam4svxjwoekxml/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml/spack-src/cpanm/cpanm
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml
  Stage: 1.40s.  Configure: 1m 13.51s.  Build: 25.53s.  Install: 15.59s.  Post-install: 0.38s.  Total: 1m 56.47s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-obi2txormv3shbutdiam4svxjwoekxml
==> Installing libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3 [37/78]
==> No binary for libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 8.04s.  Build: 1.16s.  Install: 0.34s.  Post-install: 0.03s.  Total: 9.94s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-ceek7pggu4y267o2kcfrgr6jcfp7bty3
==> Installing gettext-0.21.1-vmpmbsmuhpvtejtl7u4dswh3sbc6d5m4 [38/78]
==> No binary for gettext-0.21.1-vmpmbsmuhpvtejtl7u4dswh3sbc6d5m4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/50/50dbc8f39797950aa2c98e939947c527e5ac9ebd2c1b99dd7b06ba33a6767ae6.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.21.1-vmpmbsmuhpvtejtl7u4dswh3sbc6d5m4
  Stage: 1.10s.  Autoreconf: 0.00s.  Configure: 2m 13.36s.  Build: 1m 41.85s.  Install: 26.94s.  Post-install: 0.28s.  Total: 4m 23.64s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.21.1-vmpmbsmuhpvtejtl7u4dswh3sbc6d5m4
==> Installing openssl-3.1.3-f5ga37tso5rmoxnabyy4hcfd4yadrxm7 [39/78]
==> No binary for openssl-3.1.3-f5ga37tso5rmoxnabyy4hcfd4yadrxm7 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.1.3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-f5ga37tso5rmoxnabyy4hcfd4yadrxm7
  Stage: 1.96s.  Install: 29.50s.  Post-install: 0.08s.  Total: 31.58s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.1.3-f5ga37tso5rmoxnabyy4hcfd4yadrxm7
==> Installing autoconf-2.69-xvs3vg7pyymthrjeel2mdzsa5bwavhqw [40/78]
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
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 2.35s.  Build: 1.24s.  Install: 0.49s.  Post-install: 0.05s.  Total: 5.14s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.69-xvs3vg7pyymthrjeel2mdzsa5bwavhqw
==> Installing libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc [41/78]
==> No binary for libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 9.47s.  Build: 1.84s.  Install: 0.30s.  Post-install: 0.04s.  Total: 12.06s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-urindx6wxuksyrsmxcnbtg2b45dkn7nc
==> Installing hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx [42/78]
==> No binary for hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 23.08s.  Build: 6.03s.  Install: 1.42s.  Post-install: 0.10s.  Total: 31.46s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-5tm6h5veydvaxqtnpc4v3pzlc2h57iwx
==> Installing bison-3.8.2-uz3wsp4xrr6rzwactrfa3zwsirj4moa5 [43/78]
==> No binary for bison-3.8.2-uz3wsp4xrr6rzwactrfa3zwsirj4moa5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-uz3wsp4xrr6rzwactrfa3zwsirj4moa5
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 43.18s.  Build: 1.92s.  Install: 1.69s.  Post-install: 0.07s.  Total: 47.50s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-uz3wsp4xrr6rzwactrfa3zwsirj4moa5
==> Installing curl-8.1.2-4i7uairnth2hhg2hzv3ygmuhwwmmoc45 [44/78]
==> No binary for curl-8.1.2-4i7uairnth2hhg2hzv3ygmuhwwmmoc45 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b5/b54974d32fd610acace92e3df1f643144015ac65847f0a041fdc17db6f43f243.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.1.2-4i7uairnth2hhg2hzv3ygmuhwwmmoc45
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 34.85s.  Build: 4.86s.  Install: 1.03s.  Post-install: 0.09s.  Total: 41.95s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.1.2-4i7uairnth2hhg2hzv3ygmuhwwmmoc45
==> Installing libevent-2.1.12-uuweribsdvl2oi5vvdcejjoecn6ld4lk [45/78]
==> No binary for libevent-2.1.12-uuweribsdvl2oi5vvdcejjoecn6ld4lk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-uuweribsdvl2oi5vvdcejjoecn6ld4lk
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 18.97s.  Build: 3.48s.  Install: 0.68s.  Post-install: 0.05s.  Total: 23.58s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-uuweribsdvl2oi5vvdcejjoecn6ld4lk
==> Installing automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp [46/78]
==> No binary for automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 3.44s.  Build: 0.45s.  Install: 0.28s.  Post-install: 0.05s.  Total: 4.66s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-a2ucqae7t7fwdnlgpvhwprdbnueccufp
==> Installing python-3.11.6-cqpboacvmj55xgeqa2y3xkags6c3fqyn [47/78]
==> No binary for python-3.11.6-cqpboacvmj55xgeqa2y3xkags6c3fqyn found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.6/Python-3.11.6.tgz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-cqpboacvmj55xgeqa2y3xkags6c3fqyn
  Stage: 1.45s.  Configure: 1m 1.33s.  Build: 19.33s.  Install: 10.38s.  Post-install: 1.11s.  Total: 1m 33.70s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.6-cqpboacvmj55xgeqa2y3xkags6c3fqyn
==> Installing krb5-1.20.1-ydkhkdvmtk3esqq7nvblwbxol2z6xcq5 [48/78]
==> No binary for krb5-1.20.1-ydkhkdvmtk3esqq7nvblwbxol2z6xcq5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-ydkhkdvmtk3esqq7nvblwbxol2z6xcq5
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 28.24s.  Build: 17.30s.  Install: 2.35s.  Post-install: 0.07s.  Total: 48.68s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-ydkhkdvmtk3esqq7nvblwbxol2z6xcq5
==> Installing cmake-3.26.3-eto3unatd6tpci5na6fsygs6tiflqy4d [49/78]
==> No binary for cmake-3.26.3-eto3unatd6tpci5na6fsygs6tiflqy4d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbd8d39217509d163cb544a40d6428ac666ddc83e22905d3e52c925781f0f659.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.26.3-eto3unatd6tpci5na6fsygs6tiflqy4d
  Stage: 1.00s.  Bootstrap: 1m 10.25s.  Build: 1m 3.33s.  Install: 1.62s.  Post-install: 0.40s.  Total: 2m 16.68s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.26.3-eto3unatd6tpci5na6fsygs6tiflqy4d
==> Installing pmix-5.0.1-3df3bqifwljzl3f2ifjuvjmnhjetgyfa [50/78]
==> No binary for pmix-5.0.1-3df3bqifwljzl3f2ifjuvjmnhjetgyfa found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.1/pmix-5.0.1.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-3df3bqifwljzl3f2ifjuvjmnhjetgyfa
  Stage: 2.49s.  Autoreconf: 0.00s.  Configure: 37.68s.  Build: 1m 3.06s.  Install: 6.87s.  Post-install: 0.10s.  Total: 1m 50.30s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-3df3bqifwljzl3f2ifjuvjmnhjetgyfa
==> Installing numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei [51/78]
==> No binary for numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei
  Stage: 0.33s.  Autoreconf: 4.83s.  Configure: 5.10s.  Build: 1.46s.  Install: 0.52s.  Post-install: 0.04s.  Total: 12.37s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-xavs2n4zyo5as5g372tzhq4oi6zcaiei
==> Installing esp-121Lin-zpsgmdkmw56spx5vqrforler74fw4abf [52/78]
==> No binary for esp-121Lin-zpsgmdkmw56spx5vqrforler74fw4abf found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-zpsgmdkmw56spx5vqrforler74fw4abf
  Stage: 17.50s.  Install: 0.43s.  Post-install: 0.87s.  Total: 18.88s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zpsgmdkmw56spx5vqrforler74fw4abf
==> Installing py-pip-23.1.2-yfc37erpqe3jnnombknpqtt72dyortlt [53/78]
==> No binary for py-pip-23.1.2-yfc37erpqe3jnnombknpqtt72dyortlt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-yfc37erpqe3jnnombknpqtt72dyortlt
  Stage: 0.28s.  Install: 2.23s.  Post-install: 0.16s.  Total: 2.74s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-yfc37erpqe3jnnombknpqtt72dyortlt
==> Installing openssh-9.5p1-vbtac2bepwndyv3lwodo25yfywcp2yz5 [54/78]
==> No binary for openssh-9.5p1-vbtac2bepwndyv3lwodo25yfywcp2yz5 found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.5p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-vbtac2bepwndyv3lwodo25yfywcp2yz5
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 51.88s.  Build: 3.07s.  Install: 0.51s.  Post-install: 0.05s.  Total: 56.87s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-vbtac2bepwndyv3lwodo25yfywcp2yz5
==> Installing snappy-1.1.10-nekirooxhd5wrhpsiem4wmbutiwdy2p6 [55/78]
==> No binary for snappy-1.1.10-nekirooxhd5wrhpsiem4wmbutiwdy2p6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-nekirooxhd5wrhpsiem4wmbutiwdy2p6
  Stage: 0.59s.  Cmake: 3.92s.  Build: 1.24s.  Install: 0.09s.  Post-install: 0.04s.  Total: 5.97s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nekirooxhd5wrhpsiem4wmbutiwdy2p6
==> Installing googletest-1.12.1-ftajehzlrn4e4pegv6hinzracwgmqwpz [56/78]
==> No binary for googletest-1.12.1-ftajehzlrn4e4pegv6hinzracwgmqwpz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-ftajehzlrn4e4pegv6hinzracwgmqwpz
  Stage: 0.30s.  Cmake: 1.12s.  Build: 8.79s.  Install: 0.15s.  Post-install: 0.07s.  Total: 10.52s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ftajehzlrn4e4pegv6hinzracwgmqwpz
==> Installing metis-5.1.0-qn7lvb3ut3yfd2utjzmkdam3usb45c23 [57/78]
==> No binary for metis-5.1.0-qn7lvb3ut3yfd2utjzmkdam3usb45c23 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-qn7lvb3ut3yfd2utjzmkdam3usb45c23
  Stage: 0.46s.  Cmake: 1.01s.  Build: 1.58s.  Install: 0.18s.  Post-install: 0.04s.  Total: 3.37s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-qn7lvb3ut3yfd2utjzmkdam3usb45c23
==> Installing arborx-v1.1-5spxcn63f7icnr4xlqzldr346r3z7y24 [58/78]
==> No binary for arborx-v1.1-5spxcn63f7icnr4xlqzldr346r3z7y24 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-5spxcn63f7icnr4xlqzldr346r3z7y24
  Stage: 0.26s.  Cmake: 0.33s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.04s.  Total: 0.89s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-5spxcn63f7icnr4xlqzldr346r3z7y24
==> Installing libaec-1.0.6-qocbrqwy3dn3p3jhwunv4rlv32wmvjkl [59/78]
==> No binary for libaec-1.0.6-qocbrqwy3dn3p3jhwunv4rlv32wmvjkl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-qocbrqwy3dn3p3jhwunv4rlv32wmvjkl
  Stage: 0.33s.  Cmake: 0.72s.  Build: 0.84s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.15s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-qocbrqwy3dn3p3jhwunv4rlv32wmvjkl
==> Installing netlib-lapack-3.11.0-qtjrbjfckdezqi46rkq2u7wxzjx7fjhr [60/78]
==> No binary for netlib-lapack-3.11.0-qtjrbjfckdezqi46rkq2u7wxzjx7fjhr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-qtjrbjfckdezqi46rkq2u7wxzjx7fjhr
  Stage: 0.78s.  Cmake: 7.41s.  Build: 32.27s.  Install: 0.99s.  Post-install: 0.08s.  Total: 41.62s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-qtjrbjfckdezqi46rkq2u7wxzjx7fjhr
==> Installing py-wheel-0.41.2-gfcutpecxehmkonai452mns6p3q4quoq [61/78]
==> No binary for py-wheel-0.41.2-gfcutpecxehmkonai452mns6p3q4quoq found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-gfcutpecxehmkonai452mns6p3q4quoq
  Stage: 0.68s.  Install: 0.48s.  Post-install: 0.05s.  Total: 1.26s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-gfcutpecxehmkonai452mns6p3q4quoq
==> Installing openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7 [62/78]
==> No binary for openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7 found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.6.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7
  Stage: 3.52s.  Autoreconf: 0.01s.  Configure: 3m 35.96s.  Build: 3m 12.52s.  Install: 26.20s.  Post-install: 0.13s.  Total: 7m 18.59s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-5ze7jz5poxjkcoscf5wiutjaq3k2gfb7
==> Installing c-blosc-1.21.4-yrbquaqsxu6o5dwk5ty7y7ztl235rlk7 [63/78]
==> No binary for c-blosc-1.21.4-yrbquaqsxu6o5dwk5ty7y7ztl235rlk7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e7/e72bd03827b8564bbb3dc3ea0d0e689b4863871ce3861d946f2efd7a186ecf3e.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.4-yrbquaqsxu6o5dwk5ty7y7ztl235rlk7
  Stage: 0.39s.  Cmake: 0.55s.  Build: 0.84s.  Install: 0.12s.  Post-install: 0.04s.  Total: 2.03s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.4-yrbquaqsxu6o5dwk5ty7y7ztl235rlk7
==> Installing Tpmumps-3.0.4-mzzbwp237p2k5zer5n2ag56vhchhkhob [64/78]
==> No binary for Tpmumps-3.0.4-mzzbwp237p2k5zer5n2ag56vhchhkhob found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-mzzbwp237p2k5zer5n2ag56vhchhkhob
  Stage: 1.28s.  Autoreconf: 0.39s.  Configure: 7.56s.  Build: 13.93s.  Install: 0.29s.  Post-install: 0.04s.  Total: 23.60s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-mzzbwp237p2k5zer5n2ag56vhchhkhob
==> Installing py-setuptools-63.4.3-3koklgehkwvogybuquytxh7dkvpchdyn [65/78]
==> No binary for py-setuptools-63.4.3-3koklgehkwvogybuquytxh7dkvpchdyn found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/s/setuptools/setuptools-63.4.3.tar.gz
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-63.4.3-3koklgehkwvogybuquytxh7dkvpchdyn
  Stage: 0.85s.  Install: 1.89s.  Post-install: 0.10s.  Total: 2.93s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-63.4.3-3koklgehkwvogybuquytxh7dkvpchdyn
==> Installing parallel-netcdf-1.12.3-zgcsqfeykkch6x2bwm6ckd2hpwv6oiuj [66/78]
==> No binary for parallel-netcdf-1.12.3-zgcsqfeykkch6x2bwm6ckd2hpwv6oiuj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-zgcsqfeykkch6x2bwm6ckd2hpwv6oiuj
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 31.54s.  Build: 33.69s.  Install: 1.61s.  Post-install: 0.07s.  Total: 1m 7.46s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-zgcsqfeykkch6x2bwm6ckd2hpwv6oiuj
==> Installing parmetis-4.0.3-h3pkpfonqc2itgs2p4qcsa7uxeiqxl5i [67/78]
==> No binary for parmetis-4.0.3-h3pkpfonqc2itgs2p4qcsa7uxeiqxl5i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-h3pkpfonqc2itgs2p4qcsa7uxeiqxl5i
  Stage: 0.50s.  Cmake: 0.79s.  Build: 1.61s.  Install: 0.16s.  Post-install: 0.05s.  Total: 3.28s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-h3pkpfonqc2itgs2p4qcsa7uxeiqxl5i
==> Installing hdf5-1.14.2-t3pnaap3wnzcdo4gpe65vclyx64x3pmn [68/78]
==> No binary for hdf5-1.14.2-t3pnaap3wnzcdo4gpe65vclyx64x3pmn found: installing from source
==> Fetching https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.14/hdf5-1.14.2/src/hdf5-1.14.2.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.2-t3pnaap3wnzcdo4gpe65vclyx64x3pmn
  Stage: 14.04s.  Cmake: 20.94s.  Build: 22.45s.  Install: 0.71s.  Post-install: 0.18s.  Total: 58.46s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.2-t3pnaap3wnzcdo4gpe65vclyx64x3pmn
==> Installing ipopt-3.14.5-x5o5rprw2occqilzaeckndd4p6coxmz7 [69/78]
==> No binary for ipopt-3.14.5-x5o5rprw2occqilzaeckndd4p6coxmz7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-x5o5rprw2occqilzaeckndd4p6coxmz7
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 13.91s.  Build: 1m 49.23s.  Install: 1.13s.  Post-install: 0.05s.  Total: 2m 4.91s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-x5o5rprw2occqilzaeckndd4p6coxmz7
==> Installing py-cython-0.29.36-vcaymdbb3id7e6bwt3bute7glu5245az [70/78]
==> No binary for py-cython-0.29.36-vcaymdbb3id7e6bwt3bute7glu5245az found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/41c0cfd2d754e383c9eeb95effc9aa4ab847d0c9747077ddd7c0dcb68c3bc01f.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/py-cython/5712.patch
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-0.29.36-vcaymdbb3id7e6bwt3bute7glu5245az
  Stage: 0.82s.  Install: 48.54s.  Post-install: 0.11s.  Total: 49.53s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-0.29.36-vcaymdbb3id7e6bwt3bute7glu5245az
==> Installing cgns-4.4.0-53xbgt36fsh7rndo4smpmaxk7d4czxkv [71/78]
==> No binary for cgns-4.4.0-53xbgt36fsh7rndo4smpmaxk7d4czxkv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-53xbgt36fsh7rndo4smpmaxk7d4czxkv
  Stage: 0.39s.  Cmake: 2.54s.  Build: 27.09s.  Install: 0.29s.  Post-install: 0.05s.  Total: 30.50s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-53xbgt36fsh7rndo4smpmaxk7d4czxkv
==> Installing netcdf-c-4.9.2-ojaptstljs6yb2jeqgw5qw4ahptg5exz [72/78]
==> No binary for netcdf-c-4.9.2-ojaptstljs6yb2jeqgw5qw4ahptg5exz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-ojaptstljs6yb2jeqgw5qw4ahptg5exz
  Stage: 1.45s.  Autoreconf: 0.00s.  Configure: 29.19s.  Build: 14.98s.  Install: 2.04s.  Post-install: 0.06s.  Total: 47.87s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ojaptstljs6yb2jeqgw5qw4ahptg5exz
==> Installing matio-1.5.17-6pkbbqdnlgfm2nncjygwmuewwbkdx7ct [73/78]
==> No binary for matio-1.5.17-6pkbbqdnlgfm2nncjygwmuewwbkdx7ct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-6pkbbqdnlgfm2nncjygwmuewwbkdx7ct
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 9.63s.  Build: 15.94s.  Install: 0.35s.  Post-install: 0.05s.  Total: 26.70s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.17-6pkbbqdnlgfm2nncjygwmuewwbkdx7ct
==> Installing py-numpy-1.25.2-q7zw7ckdm4isjkkz5gfcq3oj3kcxmld3 [74/78]
==> No binary for py-numpy-1.25.2-q7zw7ckdm4isjkkz5gfcq3oj3kcxmld3 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.25.2.tar.gz
==> Applied patch /projects/MFNT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.25.2-q7zw7ckdm4isjkkz5gfcq3oj3kcxmld3
  Stage: 2.62s.  Install: 2m 56.15s.  Post-install: 0.26s.  Total: 2m 59.16s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.25.2-q7zw7ckdm4isjkkz5gfcq3oj3kcxmld3
==> Installing trilinos-14.0.0-ui67fuj3lnfgv2knj7pizjurzois42pn [75/78]
==> No binary for trilinos-14.0.0-ui67fuj3lnfgv2knj7pizjurzois42pn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-ui67fuj3lnfgv2knj7pizjurzois42pn
  Stage: 6.42s.  Cmake: 19.88s.  Build: 10m 42.19s.  Install: 3.59s.  Post-install: 1.04s.  Total: 11m 13.66s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ui67fuj3lnfgv2knj7pizjurzois42pn
==> Installing nlopt-2.7.0-q65xwlddmeux2ytnkhihgta7luwmbqe7 [76/78]
==> No binary for nlopt-2.7.0-q65xwlddmeux2ytnkhihgta7luwmbqe7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-q65xwlddmeux2ytnkhihgta7luwmbqe7
  Stage: 0.44s.  Cmake: 5.58s.  Build: 7.89s.  Install: 0.18s.  Post-install: 0.05s.  Total: 14.26s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.0-q65xwlddmeux2ytnkhihgta7luwmbqe7
==> Installing platoengine-develop-sgzkqwpocqjf62i6d37rrqywbcnpsz2x [77/78]
==> No binary for platoengine-develop-sgzkqwpocqjf62i6d37rrqywbcnpsz2x found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-sgzkqwpocqjf62i6d37rrqywbcnpsz2x
  Stage: 0.00s.  Cmake: 4.57s.  Build: 1m 26.18s.  Install: 0.53s.  Post-install: 0.20s.  Total: 1m 31.72s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-sgzkqwpocqjf62i6d37rrqywbcnpsz2x
==> Installing platoanalyze-develop-gblvtcx4h4wjacnbx4fpopej5ftkou3w [78/78]
==> No binary for platoanalyze-develop-gblvtcx4h4wjacnbx4fpopej5ftkou3w found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-gblvtcx4h4wjacnbx4fpopej5ftkou3w
  Stage: 0.00s.  Cmake: 3.69s.  Build: 6m 53.71s.  Install: 0.79s.  Post-install: 0.24s.  Total: 6m 58.64s
[+] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-gblvtcx4h4wjacnbx4fpopej5ftkou3w
==> Updating view at /projects/MFNT_Morph/.spack-env/view
Internal ctest changing into directory: /projects/MFNT_Morph/engine/spack-build-sgzkqwp
Test project /projects/MFNT_Morph/engine/spack-build-sgzkqwp
      Start  1: PlatoTools_UnitTester
 1/26 Test  #1: PlatoTools_UnitTester .................................   Passed    0.20 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/26 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.89 sec
      Start  3: Plato_Operations_UnitTester
 3/26 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.24 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/26 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.02 sec
      Start  5: PlatoMainUnitTester
 5/26 Test  #5: PlatoMainUnitTester ...................................   Passed   57.46 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/26 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed   11.29 sec
      Start  7: Analyze_MassProp3D_MMA
 7/26 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  780.21 sec
      Start  8: Analyze_CompMin2D_OC
 8/26 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    5.76 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/26 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed  181.23 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/26 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    9.76 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/26 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed  146.37 sec
      Start 12: Analyze_CompMin3D_2_constraints_KSAL
12/26 Test #12: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  254.50 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/26 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed   10.30 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/26 Test #14: Analyze_DisplacementCriterion_MMA .....................***Failed  657.31 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/26 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  1187.80 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/26 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  1187.73 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/26 Test #17: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.54 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/26 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.59 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/26 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.60 sec
      Start 20: Analyze_Uncertain_Load_OC
20/26 Test #20: Analyze_Uncertain_Load_OC .............................***Failed    1.61 sec
      Start 21: Analyze_Thermal_Opt_MMA
21/26 Test #21: Analyze_Thermal_Opt_MMA ...............................   Passed   49.61 sec
      Start 22: Analyze_Tmech_Opt_MMA
22/26 Test #22: Analyze_Tmech_Opt_MMA .................................***Failed  2176.62 sec
      Start 23: Analyze_Tmech_PNorm_Opt_MMA
23/26 Test #23: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  2177.66 sec
      Start 24: Analyze_VolAvgTensile_MMA
24/26 Test #24: Analyze_VolAvgTensile_MMA .............................   Passed    7.29 sec
      Start 25: Analyze_Thermomechanics_MMA_IPOPT
25/26 Test #25: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed  152.24 sec
      Start 26: Analyze_ParallelESP_MMA
26/26 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.30 sec

65% tests passed, 9 tests failed out of 26

Label Time Summary:
large     = 3038.80 sec*proc (4 tests)
medium    = 3318.49 sec*proc (8 tests)
small     =  28.70 sec*proc (7 tests)

Total Test time (real) = 9061.14 sec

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
Output from these tests are in: /projects/MFNT_Morph/engine/spack-build-sgzkqwp/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Internal ctest changing into directory: /projects/MFNT_Morph/analyze/spack-build-gblvtcx
Test project /projects/MFNT_Morph/analyze/spack-build-gblvtcx
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.29 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................   Passed    0.27 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................   Passed    0.27 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................   Passed    0.30 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.24 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.24 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.17 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................   Passed    0.26 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................   Passed    0.27 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................   Passed    0.25 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.17 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.17 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.24 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................   Passed    0.29 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................   Passed    0.29 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................   Passed    0.31 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................   Passed    0.26 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................   Passed    0.33 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................   Passed    0.26 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................   Passed    0.25 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................   Passed    0.27 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................   Passed    0.33 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............   Passed    0.28 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................   Passed    0.26 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.31 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........   Passed    0.26 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...   Passed    0.27 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................   Passed    0.34 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.23 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   10.88 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.02 sec

94% tests passed, 2 tests failed out of 31

Total Test time (real) =  20.60 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	 30 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/MFNT_Morph/analyze/spack-build-gblvtcx/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
