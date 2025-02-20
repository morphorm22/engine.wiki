+ echo 'Building Plato Nightly Test Suite!'
Building Plato Nightly Test Suite!
+ echo 'Cleaning build directory!'
Cleaning build directory!
+ ENGINE_WIKI=/projects/NT_Morph/nightly/engine.wiki
+ cd /projects/NT_Morph
++ pwd
+ export ROOT_DIR=/projects/NT_Morph
+ ROOT_DIR=/projects/NT_Morph
+ rm -rf spack engine analyze moris morphormtests
+ rm -rf .spack-env
+ rm spack.yaml spack.lock
+ git clone git@github.com:spack/spack.git
Cloning into 'spack'...
+ git clone git@github.com:Morphorm/engine.git
Cloning into 'engine'...
+ git clone git@github.com:Morphorm/analyze.git
Cloning into 'analyze'...
+ git clone git@github.com:Morphorm/morphormtests.git
Cloning into 'morphormtests'...
Updating files:  52% (131/250)Updating files:  53% (133/250)Updating files:  54% (135/250)Updating files:  55% (138/250)Updating files:  56% (140/250)Updating files:  57% (143/250)Updating files:  58% (145/250)Updating files:  59% (148/250)Updating files:  60% (150/250)Updating files:  61% (153/250)Updating files:  62% (155/250)Updating files:  63% (158/250)Updating files:  64% (160/250)Updating files:  65% (163/250)Updating files:  66% (165/250)Updating files:  67% (168/250)Updating files:  68% (170/250)Updating files:  69% (173/250)Updating files:  70% (175/250)Updating files:  71% (178/250)Updating files:  72% (180/250)Updating files:  73% (183/250)Updating files:  74% (185/250)Updating files:  75% (188/250)Updating files:  76% (190/250)Updating files:  77% (193/250)Updating files:  78% (195/250)Updating files:  79% (198/250)Updating files:  80% (200/250)Updating files:  80% (202/250)Updating files:  81% (203/250)Updating files:  82% (205/250)Updating files:  83% (208/250)Updating files:  84% (210/250)Updating files:  85% (213/250)Updating files:  86% (215/250)Updating files:  87% (218/250)Updating files:  88% (220/250)Updating files:  89% (223/250)Updating files:  90% (225/250)Updating files:  91% (228/250)Updating files:  92% (230/250)Updating files:  93% (233/250)Updating files:  94% (235/250)Updating files:  95% (238/250)Updating files:  96% (240/250)Updating files:  97% (243/250)Updating files:  98% (245/250)Updating files:  99% (248/250)Updating files: 100% (250/250)Updating files: 100% (250/250), done.
+ git clone git@github.com:kkmaute/moris
Cloning into 'moris'...
+ cd engine/share/spack-repo
+ cp -r ./plato /projects/NT_Morph/spack/var/spack/repos/plato
+ source ./spack/share/spack/setup-env.sh
++ '[' -n '' ']'
++ export _sp_initializing=true
++ _sp_initializing=true
+++ _spack_determine_shell
+++ '[' -f /proc/973699/exe ']'
++++ readlink /proc/973699/exe
+++ _sp_exe=/usr/bin/bash
+++ basename /usr/bin/bash
+++ tr -d 0123456789
++ _sp_shell=bash
++ alias 'spacktivate=spack env activate'
++ '[' bash = bash ']'
++ _sp_source_file=./spack/share/spack/setup-env.sh
++ '[' bash = zsh ']'
++++ dirname ./spack/share/spack/setup-env.sh
+++ cd ./spack/share/spack
+++ pwd
++ _sp_share_dir=/projects/NT_Morph/spack/share/spack
+++++ dirname /projects/NT_Morph/spack/share/spack
++++ dirname /projects/NT_Morph/spack/share
+++ cd /projects/NT_Morph/spack
+++ pwd
++ _sp_prefix=/projects/NT_Morph/spack
++ '[' -x /projects/NT_Morph/spack/bin/spack ']'
++ export SPACK_ROOT=/projects/NT_Morph/spack
++ SPACK_ROOT=/projects/NT_Morph/spack
++ _spack_pathadd PATH /projects/NT_Morph/spack/bin
++ _pa_varname=PATH
++ _pa_new_path=PATH
++ '[' -n /projects/NT_Morph/spack/bin ']'
++ _pa_varname=PATH
++ _pa_new_path=/projects/NT_Morph/spack/bin
++ eval '_pa_oldvalue=${PATH:-}'
+++ _pa_oldvalue=/usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
++ _pa_canonical=/usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:
++ '[' -d /projects/NT_Morph/spack/bin ']'
++ '[' /usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin: = /usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin: ']'
++ '[' -n /usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin ']'
++ eval 'export PATH="/projects/NT_Morph/spack/bin:/usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin"'
+++ export PATH=/projects/NT_Morph/spack/bin:/usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
+++ PATH=/projects/NT_Morph/spack/bin:/usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
++ eval 'spack() {
    : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
    : the real spack script is here: /projects/NT_Morph/spack/bin/spack
    _spack_shell_wrapper "$@"
    return $?
}'
++ '[' bash = bash ']'
++ export -f spack
++ export -f _spack_shell_wrapper
++ for cmd in "${SPACK_PYTHON:-}" python3 python python2
++ command -v ''
++ for cmd in "${SPACK_PYTHON:-}" python3 python python2
++ command -v python3
+++ command -v python3
++ export SPACK_PYTHON=/usr/bin/python3
++ SPACK_PYTHON=/usr/bin/python3
++ break
++ '[' -z '' ']'
++ need_module=no
++ _spack_fn_exists use
++ LANG=
++ type use
++ grep -q function
++ _spack_fn_exists module
++ LANG=
++ type module
++ grep -q function
++ need_module=yes
++ '[' yes = yes ']'
+++ spack --print-shell-vars sh,modules
+++ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+++ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+++ _spack_shell_wrapper --print-shell-vars sh,modules
+++ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+++ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++++ '[' -n '' ']'
+++ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+++ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++++ '[' -n '' ']'
+++ '[' -n '' ']'
+++ _sp_flags=
+++ '[' '!' -z x ']'
+++ '[' -print-shell-vars '!=' --print-shell-vars ']'
+++ _sp_flags=' --print-shell-vars'
+++ shift
+++ '[' '!' -z x ']'
+++ '[' sh,modules '!=' sh,modules ']'
+++ '[' -n ' --print-shell-vars' ']'
+++ '[' ell-vars '!=' ' --print-shell-vars' ']'
+++ command spack --print-shell-vars sh,modules
+++ return
+++ return 0
++ eval '_sp_sys_type='\''linux-ubuntu24.04-cascadelake'\''' '_sp_compatible_sys_types='\''linux-ubuntu24.04-cascadelake:linux-ubuntu24.04-skylake_avx512:linux-ubuntu24.04-skylake:linux-ubuntu24.04-x86_64_v4:linux-ubuntu24.04-broadwell:linux-ubuntu24.04-haswell:linux-ubuntu24.04-ivybridge:linux-ubuntu24.04-x86_64_v3:linux-ubuntu24.04-sandybridge:linux-ubuntu24.04-westmere:linux-ubuntu24.04-nehalem:linux-ubuntu24.04-core2:linux-ubuntu24.04-x86_64_v2:linux-ubuntu24.04-nocona:linux-ubuntu24.04-x86_64'\''' '_sp_tcl_roots='\''/projects/NT_Morph/spack/share/spack/modules'\''' '_sp_lmod_roots='\''/projects/NT_Morph/spack/share/spack/lmod'\''' '_sp_module_prefix='\''not_installed'\'''
+++ _sp_sys_type=linux-ubuntu24.04-cascadelake
+++ _sp_compatible_sys_types=linux-ubuntu24.04-cascadelake:linux-ubuntu24.04-skylake_avx512:linux-ubuntu24.04-skylake:linux-ubuntu24.04-x86_64_v4:linux-ubuntu24.04-broadwell:linux-ubuntu24.04-haswell:linux-ubuntu24.04-ivybridge:linux-ubuntu24.04-x86_64_v3:linux-ubuntu24.04-sandybridge:linux-ubuntu24.04-westmere:linux-ubuntu24.04-nehalem:linux-ubuntu24.04-core2:linux-ubuntu24.04-x86_64_v2:linux-ubuntu24.04-nocona:linux-ubuntu24.04-x86_64
+++ _sp_tcl_roots=/projects/NT_Morph/spack/share/spack/modules
+++ _sp_lmod_roots=/projects/NT_Morph/spack/share/spack/lmod
+++ _sp_module_prefix=not_installed
++ '[' not_installed '!=' not_installed ']'
++ _sp_multi_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules
++ local IFS=:
++ '[' bash = zsh ']'
++ for pth in $2
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-cascadelake
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-cascadelake ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-cascadelake
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-cascadelake ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-skylake_avx512
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-skylake_avx512 ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-skylake_avx512
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-skylake_avx512 ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-skylake
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-skylake ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-skylake
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-skylake ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v4
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v4 ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v4
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v4 ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-broadwell
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-broadwell ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-broadwell
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-broadwell ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-haswell
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-haswell ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-haswell
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-haswell ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-ivybridge
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-ivybridge ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-ivybridge
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-ivybridge ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v3
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v3 ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v3
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v3 ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-sandybridge
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-sandybridge ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-sandybridge
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-sandybridge ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-westmere
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-westmere ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-westmere
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-westmere ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-nehalem
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-nehalem ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-nehalem
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-nehalem ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-core2
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-core2 ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-core2
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-core2 ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v2
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v2 ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v2
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64_v2 ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-nocona
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-nocona ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-nocona
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-nocona ']'
++ for systype in ${_sp_compatible_sys_types}
++ _spack_pathadd MODULEPATH /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64
++ _pa_varname=PATH
++ _pa_new_path=MODULEPATH
++ '[' -n /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64 ']'
++ _pa_varname=MODULEPATH
++ _pa_new_path=/projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64
++ eval '_pa_oldvalue=${MODULEPATH:-}'
+++ _pa_oldvalue=
++ _pa_canonical=:
++ '[' -d /projects/NT_Morph/spack/share/spack/modules/linux-ubuntu24.04-x86_64 ']'
++ test bash = bash
++ source /projects/NT_Morph/spack/share/spack/spack-completion.bash
+++ test -n ''
+++ complete -o bashdefault -o default -F _bash_completion_spack spack
+++ complete -o bashdefault -o default -F _bash_completion_spack spacktivate
+++ SPACK_ALIASES='concretise:concretize;containerise:containerize;rm:remove'
++ unset _sp_initializing
++ export _sp_initializing
+ spack env create -d /projects/NT_Morph
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper env create -d /projects/NT_Morph
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' env '!=' env ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=env
+ shift
+ case $_sp_subcommand in
+ _sp_arg=
+ '[' -n create ']'
+ _sp_arg=create
+ shift
+ '[' create = -h ']'
+ '[' create = --help ']'
+ case $_sp_arg in
+ command spack env create -d /projects/NT_Morph
==> Created independent environment in: /projects/NT_Morph
==> Activate with: spack env activate /projects/NT_Morph
+ return
+ return 0
+ spack env activate /projects/NT_Morph
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper env activate /projects/NT_Morph
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' env '!=' env ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=env
+ shift
+ case $_sp_subcommand in
+ _sp_arg=
+ '[' -n activate ']'
+ _sp_arg=activate
+ shift
+ '[' activate = -h ']'
+ '[' activate = --help ']'
+ case $_sp_arg in
+ _a=' /projects/NT_Morph'
+ '[' ' /projects/NT_Morph' '!=' ' /projects/NT_Morph' ']'
+ '[' ' /projects/NT_Morph' '!=' ' /projects/NT_Morph' ']'
+ '[' ' /projects/NT_Morph' '!=' ' /projects/NT_Morph' ']'
+ '[' ' /projects/NT_Morph' '!=' ' /projects/NT_Morph' ']'
++ SPACK_COLOR=always
++ command spack env activate --sh /projects/NT_Morph
+ stdout='export SPACK_ENV=/projects/NT_Morph;
export SPACK_ENV_VIEW=default;
alias despacktivate='\''spack env deactivate'\'';
export ACLOCAL_PATH=/projects/NT_Morph/.spack-env/view/share/aclocal;
export CMAKE_PREFIX_PATH=/projects/NT_Morph/.spack-env/view;
export MANPATH=/projects/NT_Morph/.spack-env/view/share/man:/projects/NT_Morph/.spack-env/view/man:/usr/local/texlive/2023/texmf-dist/doc/man:;
export PATH=/projects/NT_Morph/.spack-env/view/bin:/projects/NT_Morph/spack/bin:/usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin;
export PKG_CONFIG_PATH=/projects/NT_Morph/.spack-env/view/share/pkgconfig:/projects/NT_Morph/.spack-env/view/lib64/pkgconfig:/projects/NT_Morph/.spack-env/view/lib/pkgconfig;'
+ eval 'export SPACK_ENV=/projects/NT_Morph;
export SPACK_ENV_VIEW=default;
alias despacktivate='\''spack env deactivate'\'';
export ACLOCAL_PATH=/projects/NT_Morph/.spack-env/view/share/aclocal;
export CMAKE_PREFIX_PATH=/projects/NT_Morph/.spack-env/view;
export MANPATH=/projects/NT_Morph/.spack-env/view/share/man:/projects/NT_Morph/.spack-env/view/man:/usr/local/texlive/2023/texmf-dist/doc/man:;
export PATH=/projects/NT_Morph/.spack-env/view/bin:/projects/NT_Morph/spack/bin:/usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin;
export PKG_CONFIG_PATH=/projects/NT_Morph/.spack-env/view/share/pkgconfig:/projects/NT_Morph/.spack-env/view/lib64/pkgconfig:/projects/NT_Morph/.spack-env/view/lib/pkgconfig;'
++ export SPACK_ENV=/projects/NT_Morph
++ SPACK_ENV=/projects/NT_Morph
++ export SPACK_ENV_VIEW=default
++ SPACK_ENV_VIEW=default
++ alias 'despacktivate=spack env deactivate'
++ export ACLOCAL_PATH=/projects/NT_Morph/.spack-env/view/share/aclocal
++ ACLOCAL_PATH=/projects/NT_Morph/.spack-env/view/share/aclocal
++ export CMAKE_PREFIX_PATH=/projects/NT_Morph/.spack-env/view
++ CMAKE_PREFIX_PATH=/projects/NT_Morph/.spack-env/view
++ export MANPATH=/projects/NT_Morph/.spack-env/view/share/man:/projects/NT_Morph/.spack-env/view/man:/usr/local/texlive/2023/texmf-dist/doc/man:
++ MANPATH=/projects/NT_Morph/.spack-env/view/share/man:/projects/NT_Morph/.spack-env/view/man:/usr/local/texlive/2023/texmf-dist/doc/man:
++ export PATH=/projects/NT_Morph/.spack-env/view/bin:/projects/NT_Morph/spack/bin:/usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
++ PATH=/projects/NT_Morph/.spack-env/view/bin:/projects/NT_Morph/spack/bin:/usr/local/texlive/2023/bin/x86_64-linux:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
++ export PKG_CONFIG_PATH=/projects/NT_Morph/.spack-env/view/share/pkgconfig:/projects/NT_Morph/.spack-env/view/lib64/pkgconfig:/projects/NT_Morph/.spack-env/view/lib/pkgconfig
++ PKG_CONFIG_PATH=/projects/NT_Morph/.spack-env/view/share/pkgconfig:/projects/NT_Morph/.spack-env/view/lib64/pkgconfig:/projects/NT_Morph/.spack-env/view/lib/pkgconfig
+ return
+ return 0
+ spack clean -m
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper clean -m
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' clean '!=' clean ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=clean
+ shift
+ case $_sp_subcommand in
+ command spack clean -m
==> Removing cached information on repositories
+ return 0
+ spack rm -a
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper rm -a
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' rm '!=' rm ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=rm
+ shift
+ case $_sp_subcommand in
+ command spack rm -a
+ return 0
+ spack compiler find
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper compiler find
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' compiler '!=' compiler ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=compiler
+ shift
+ case $_sp_subcommand in
+ command spack compiler find
==> Added 5 new compilers to /projects/NT_Morph/spack.yaml
    gcc@13.3.0
    gcc@12.3.0
    gcc@11.4.0
    clang@16.0.6
    clang@15.0.7
==> Compilers are defined in the following files:
    /projects/NT_Morph/spack.yaml
+ return 0
+ spack compiler rm gcc@12.3.0
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper compiler rm gcc@12.3.0
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' compiler '!=' compiler ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=compiler
+ shift
+ case $_sp_subcommand in
+ command spack compiler rm gcc@12.3.0
==> gcc@12.3.0 has been removed
+ return 0
+ spack compiler rm gcc@11.4.0
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper compiler rm gcc@11.4.0
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' compiler '!=' compiler ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=compiler
+ shift
+ case $_sp_subcommand in
+ command spack compiler rm gcc@11.4.0
==> gcc@11.4.0 has been removed
+ return 0
+ spack compiler rm clang@15.0.7
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper compiler rm clang@15.0.7
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' compiler '!=' compiler ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=compiler
+ shift
+ case $_sp_subcommand in
+ command spack compiler rm clang@15.0.7
==> clang@15.0.7 has been removed
+ return 0
+ echo 'Building MORIS-Free Plato!'
Building MORIS-Free Plato!
+ spack repo add spack/var/spack/repos/plato
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper repo add spack/var/spack/repos/plato
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' repo '!=' repo ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=repo
+ shift
+ case $_sp_subcommand in
+ command spack repo add spack/var/spack/repos/plato
==> Added repo with namespace 'plato'.
+ return 0
+ spack develop --path /projects/NT_Morph/engine -b /projects/NT_Morph/engine/build platoengine@develop
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper develop --path /projects/NT_Morph/engine -b /projects/NT_Morph/engine/build platoengine@develop
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' develop '!=' develop ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=develop
+ shift
+ case $_sp_subcommand in
+ command spack develop --path /projects/NT_Morph/engine -b /projects/NT_Morph/engine/build platoengine@develop
+ return 0
+ spack develop --path /projects/NT_Morph/analyze -b /projects/NT_Morph/analyze/build platoanalyze@develop
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper develop --path /projects/NT_Morph/analyze -b /projects/NT_Morph/analyze/build platoanalyze@develop
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' develop '!=' develop ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=develop
+ shift
+ case $_sp_subcommand in
+ command spack develop --path /projects/NT_Morph/analyze -b /projects/NT_Morph/analyze/build platoanalyze@develop
+ return 0
+ spack develop --path /projects/NT_Morph/morphormtests -b /projects/NT_Morph/morphormtests/build morphormtests@main
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper develop --path /projects/NT_Morph/morphormtests -b /projects/NT_Morph/morphormtests/build morphormtests@main
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' develop '!=' develop ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=develop
+ shift
+ case $_sp_subcommand in
+ command spack develop --path /projects/NT_Morph/morphormtests -b /projects/NT_Morph/morphormtests/build morphormtests@main
+ return 0
+ spack develop --path /projects/NT_Morph/moris -b /projects/NT_Morph/moris/build moris@main
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper develop --path /projects/NT_Morph/moris -b /projects/NT_Morph/moris/build moris@main
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' develop '!=' develop ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=develop
+ shift
+ case $_sp_subcommand in
+ command spack develop --path /projects/NT_Morph/moris -b /projects/NT_Morph/moris/build moris@main
+ return 0
+ spack add morphormtests@main+hex '^platoanalyze@develop~cuda~amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+analyze_tests~xtk' '^openblas' '^netlib-lapack'
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper add morphormtests@main+hex '^platoanalyze@develop~cuda~amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+analyze_tests~xtk' '^openblas' '^netlib-lapack'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' add '!=' add ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=add
+ shift
+ case $_sp_subcommand in
+ command spack add morphormtests@main+hex '^platoanalyze@develop~cuda~amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+analyze_tests~xtk' '^openblas' '^netlib-lapack'
==> Adding morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
+ return 0
+ spack config add packages:all:variants:build_type=RelWithDebInfo
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper config add packages:all:variants:build_type=RelWithDebInfo
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' config '!=' config ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=config
+ shift
+ case $_sp_subcommand in
+ command spack config add packages:all:variants:build_type=RelWithDebInfo
+ return 0
+ pushd /projects/NT_Morph/nightly/engine.wiki
/projects/NT_Morph/nightly/engine.wiki /projects/NT_Morph
+ git checkout master
Already on 'master'
Your branch is up to date with 'origin/master'.
+ git pull origin master
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
Already up to date.
+ git branch -D working
error: branch 'working' not found
+ git checkout -b working
Switched to a new branch 'working'
+ popd
/projects/NT_Morph
++ date
+ echo '{"schemaVersion":1,"label":"Today is","message":"Thu Feb 20 01:04:01 AM MST 2025","color":"blue"}'
+ echo 'Building MORIS-Free Plato!'
Building MORIS-Free Plato!
+ spack concretize -f -U
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper concretize -f -U
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' concretize '!=' concretize ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=concretize
+ shift
+ case $_sp_subcommand in
+ command spack concretize -f -U
==> Concretized 1 spec:
 -   glok5mf  morphormtests@main%gcc@13.3.0+analyze_tests~cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   3ytn75i      ^cmake@3.31.5%gcc@13.3.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   3dbmpzz          ^curl@8.11.1%gcc@13.3.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   74glza5              ^nghttp2@1.64.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   uh26zig                  ^diffutils@3.10%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3aypyuz              ^openssl@3.4.0%gcc@13.3.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   547fi47                  ^ca-certificates-mozilla@2024-12-31%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   5tatqzv          ^ncurses@6.5%gcc@13.3.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   ltdhz5u          ^zlib-ng@2.2.3%gcc@13.3.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jc24m4l      ^esp@121Lin%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   3gdb3wc          ^python@3.11.7%gcc@13.3.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   zwojt62              ^bzip2@1.0.8%gcc@13.3.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   cje4cjx              ^expat@2.6.4%gcc@13.3.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6guhoqd                  ^libbsd@0.12.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   z3n5mq6                      ^libmd@1.0.4%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cqk75qo              ^gdbm@1.23%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   bjvrkir              ^gettext@0.23.1%gcc@13.3.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tlh7dqg                  ^libiconv@1.17%gcc@13.3.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   xcsgkk5                  ^libxml2@2.13.5%gcc@13.3.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ydxngob                  ^tar@1.35%gcc@13.3.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   xk2ns23                      ^pigz@2.8%gcc@13.3.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   ku2tswo              ^libffi@3.4.6%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   suvkkrn              ^libxcrypt@4.4.35%gcc@13.3.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   xqk6kwn              ^readline@8.2%gcc@13.3.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   5b4gboj              ^sqlite@3.46.0%gcc@13.3.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ohrkfnk              ^util-linux-uuid@2.40.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   4nkediu              ^xz@5.4.6%gcc@13.3.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   mpct5ld      ^gcc-runtime@13.3.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  k5mbueh      ^glibc@2.39%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   72y5cs4      ^gmake@4.4.1%gcc@13.3.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   p43blri      ^hdf5@1.12.2%gcc@13.3.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   xt727tj          ^openmpi@5.0.6%gcc@13.3.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   3o7q6rp              ^autoconf@2.72%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   u5rcgpr                  ^m4@1.4.19%gcc@13.3.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   b3wrao3                      ^libsigsegv@2.14%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2yl3wlu              ^automake@1.16.5%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   u6bab7t              ^hwloc@2.11.1%gcc@13.3.0~cairo~cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   6rzxkbm                  ^libpciaccess@0.17%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hjl2if7                      ^util-macros@1.20.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vd3aiqh              ^libevent@2.1.12%gcc@13.3.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ttxy64h              ^libtool@2.4.7%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   o6oa55s                  ^findutils@4.10.0%gcc@13.3.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   25czsz6              ^numactl@2.0.18%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   esmpxxz              ^openssh@9.9p1%gcc@13.3.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ja3serx                  ^krb5@1.21.3%gcc@13.3.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ikhk6zr                      ^bison@3.8.2%gcc@13.3.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5kkvnjr                  ^libedit@3.1-20240808%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   h75guu6              ^perl@5.40.0%gcc@13.3.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   do4wo7h                  ^berkeley-db@18.1.40%gcc@13.3.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   pjkhyly              ^pmix@5.0.5%gcc@13.3.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fmihfoe          ^pkgconf@2.3.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zfj447e      ^numdiff@5.9.0%gcc@13.3.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   z7gmszg      ^platoanalyze@develop%gcc@13.3.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   edejcmn          ^arborx@v1.1%gcc@13.3.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   yi6l47i          ^netlib-lapack@3.12.1%gcc@13.3.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake
 -   j4dpkhc          ^trilinos@15.0.0%gcc@13.3.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   zhwa24c              ^cgns@4.5.0%gcc@13.3.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   es3tpav              ^matio@1.5.26%gcc@13.3.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wqqiz53              ^metis@5.1.0%gcc@13.3.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   tzppe2e              ^netcdf-c@4.9.2%gcc@13.3.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   kbwkfkx                  ^c-blosc@1.21.5%gcc@13.3.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   4pufbpm                      ^lz4@1.10.0%gcc@13.3.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   7dxwx55                      ^snappy@1.2.1%gcc@13.3.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   oasebz3                  ^libaec@1.0.6%gcc@13.3.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   iqmpdpk                  ^zstd@1.5.6%gcc@13.3.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   6obrxka              ^openblas@0.3.29%gcc@13.3.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   xplpzsh              ^parallel-netcdf@1.14.0%gcc@13.3.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   t7i2xnf              ^parmetis@4.0.3%gcc@13.3.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   sfp3gmz              ^zlib@1.3.1%gcc@13.3.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   rmxsffo      ^platoengine@develop%gcc@13.3.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   qe7cdbg          ^boost@1.87.0%gcc@13.3.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   djzitr6          ^googletest@1.15.2%gcc@13.3.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   h35ee5r          ^ipopt@3.14.5%gcc@13.3.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6u5hnm4              ^Tpmumps@3.0.4%gcc@13.3.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   x7tuqyq          ^jsoncpp@1.9.6%gcc@13.3.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   n7urdje          ^nlopt@2.9.1%gcc@13.3.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   hf35pjn              ^python-venv@1.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   zauyven              ^swig@4.1.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   o6ihrrc                  ^pcre2@10.44%gcc@13.3.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   23eq47y          ^py-numpy@2.2.3%gcc@13.3.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   xrootfl              ^py-cython@3.0.11%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   auki3x3                  ^py-setuptools@75.8.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   z5wy4tp              ^py-meson-python@0.16.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   5w6oqaf                  ^meson@1.5.1%gcc@13.3.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   dkzmsz7                      ^ninja@1.12.1%gcc@13.3.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   ijujmcr                          ^re2c@3.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   k37pza3                  ^py-packaging@24.2%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   pp6y3ha                      ^py-flit-core@3.9.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   euksmt2                  ^py-pyproject-metadata@0.7.1%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   kydyck6              ^py-pip@24.3.1%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   5pm5tno              ^py-wheel@0.41.2%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

+ return 0
+ spack install
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper install
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' install '!=' install ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=install
+ shift
+ case $_sp_subcommand in
+ command spack install
[+] /usr (external glibc-2.39-k5mbuehs7b5vnbiuukcmq4crvpnfidmf)
==> Installing gcc-runtime-13.3.0-mpct5ldlnow4qd7om77her2nyfmakwhk [2/91]
==> No binary for gcc-runtime-13.3.0-mpct5ldlnow4qd7om77her2nyfmakwhk found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-13.3.0-mpct5ldlnow4qd7om77her2nyfmakwhk
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.05s.  Total: 0.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gcc-runtime-13.3.0-mpct5ldlnow4qd7om77her2nyfmakwhk
==> Installing gmake-4.4.1-72y5cs4efjxkbl3ncsv5k3waps3dvaog [3/91]
==> No binary for gmake-4.4.1-72y5cs4efjxkbl3ncsv5k3waps3dvaog found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-72y5cs4efjxkbl3ncsv5k3waps3dvaog
  Stage: 0.85s.  Install: 9.17s.  Post-install: 0.01s.  Total: 10.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gmake-4.4.1-72y5cs4efjxkbl3ncsv5k3waps3dvaog
==> Installing ca-certificates-mozilla-2024-12-31-547fi47vr2icpdeb7lmm3ltr2chsb6bt [4/91]
==> No binary for ca-certificates-mozilla-2024-12-31-547fi47vr2icpdeb7lmm3ltr2chsb6bt found: installing from source
==> Fetching https://curl.se/ca/cacert-2024-12-31.pem
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2024-12-31-547fi47vr2icpdeb7lmm3ltr2chsb6bt
  Stage: 1.34s.  Install: 0.00s.  Post-install: 0.00s.  Total: 1.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ca-certificates-mozilla-2024-12-31-547fi47vr2icpdeb7lmm3ltr2chsb6bt
==> Installing boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya [5/91]
==> No binary for boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Fetching https://mirror.spack.io/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya
  Stage: 32.97s.  Install: 1m 5.32s.  Post-install: 2.14s.  Total: 1m 40.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya
==> Installing berkeley-db-18.1.40-do4wo7hdr5egaxx5moz3mig4nudqup6p [6/91]
==> No binary for berkeley-db-18.1.40-do4wo7hdr5egaxx5moz3mig4nudqup6p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-do4wo7hdr5egaxx5moz3mig4nudqup6p
  Stage: 5.06s.  Autoreconf: 0.00s.  Configure: 7.95s.  Build: 5.76s.  Install: 0.23s.  Post-install: 0.02s.  Total: 19.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/berkeley-db-18.1.40-do4wo7hdr5egaxx5moz3mig4nudqup6p
==> Installing zstd-1.5.6-iqmpdpkld6o4pv2dvgkoyrxrfz3aq4oc [7/91]
==> No binary for zstd-1.5.6-iqmpdpkld6o4pv2dvgkoyrxrfz3aq4oc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-iqmpdpkld6o4pv2dvgkoyrxrfz3aq4oc
  Stage: 1.16s.  Edit: 0.00s.  Build: 0.00s.  Install: 15.59s.  Post-install: 0.01s.  Total: 16.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zstd-1.5.6-iqmpdpkld6o4pv2dvgkoyrxrfz3aq4oc
==> Installing zlib-ng-2.2.3-ltdhz5ufjn4yajupy2bhw6enpsphn4te [8/91]
==> No binary for zlib-ng-2.2.3-ltdhz5ufjn4yajupy2bhw6enpsphn4te found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-ltdhz5ufjn4yajupy2bhw6enpsphn4te
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 2.42s.  Build: 1.09s.  Install: 0.06s.  Post-install: 0.01s.  Total: 4.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-ng-2.2.3-ltdhz5ufjn4yajupy2bhw6enpsphn4te
==> Installing libffi-3.4.6-ku2tswoozozjlbpdja2tz7qsxnvmazvy [9/91]
==> No binary for libffi-3.4.6-ku2tswoozozjlbpdja2tz7qsxnvmazvy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-ku2tswoozozjlbpdja2tz7qsxnvmazvy
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 2.67s.  Build: 1.03s.  Install: 0.16s.  Post-install: 0.01s.  Total: 4.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libffi-3.4.6-ku2tswoozozjlbpdja2tz7qsxnvmazvy
==> Installing lz4-1.10.0-4pufbpmpkvllur6vgh6camvstkjrbe6o [10/91]
==> No binary for lz4-1.10.0-4pufbpmpkvllur6vgh6camvstkjrbe6o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-4pufbpmpkvllur6vgh6camvstkjrbe6o
  Stage: 0.74s.  Edit: 0.00s.  Build: 7.36s.  Install: 0.07s.  Post-install: 0.01s.  Total: 8.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/lz4-1.10.0-4pufbpmpkvllur6vgh6camvstkjrbe6o
==> Installing libiconv-1.17-tlh7dqg7zs6uulj2bd4ujkdqie47vozh [11/91]
==> No binary for libiconv-1.17-tlh7dqg7zs6uulj2bd4ujkdqie47vozh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-tlh7dqg7zs6uulj2bd4ujkdqie47vozh
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 8.20s.  Build: 7.60s.  Install: 0.38s.  Post-install: 0.03s.  Total: 17.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libiconv-1.17-tlh7dqg7zs6uulj2bd4ujkdqie47vozh
==> Installing openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra [12/91]
==> No binary for openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra
  Stage: 4.24s.  Edit: 0.00s.  Build: 3m 47.09s.  Install: 1.67s.  Post-install: 0.10s.  Total: 3m 53.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra
==> Installing libsigsegv-2.14-b3wrao3tvdqy3j2zw2trihspsk5jeezs [13/91]
==> No binary for libsigsegv-2.14-b3wrao3tvdqy3j2zw2trihspsk5jeezs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-b3wrao3tvdqy3j2zw2trihspsk5jeezs
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 2.65s.  Build: 0.48s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libsigsegv-2.14-b3wrao3tvdqy3j2zw2trihspsk5jeezs
==> Installing util-macros-1.20.1-hjl2if7telq3gwm47ryqe3loocfa7zh2 [14/91]
==> No binary for util-macros-1.20.1-hjl2if7telq3gwm47ryqe3loocfa7zh2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-hjl2if7telq3gwm47ryqe3loocfa7zh2
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 1.19s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-macros-1.20.1-hjl2if7telq3gwm47ryqe3loocfa7zh2
==> Installing pkgconf-2.3.0-fmihfoeeypdnrtb3w63bcmtxsw73pcsn [15/91]
==> No binary for pkgconf-2.3.0-fmihfoeeypdnrtb3w63bcmtxsw73pcsn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-fmihfoeeypdnrtb3w63bcmtxsw73pcsn
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 1.70s.  Build: 0.85s.  Install: 0.14s.  Post-install: 0.01s.  Total: 3.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pkgconf-2.3.0-fmihfoeeypdnrtb3w63bcmtxsw73pcsn
==> Installing numdiff-5.9.0-zfj447e5rora5itz4qcuhmcusj363itq [16/91]
==> No binary for numdiff-5.9.0-zfj447e5rora5itz4qcuhmcusj363itq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-zfj447e5rora5itz4qcuhmcusj363itq
  Stage: 0.74s.  Autoreconf: 0.00s.  Configure: 2.60s.  Build: 0.13s.  Install: 0.27s.  Post-install: 0.01s.  Total: 3.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numdiff-5.9.0-zfj447e5rora5itz4qcuhmcusj363itq
==> Installing libmd-1.0.4-z3n5mq6swswgyp2xqkxvyemku5yzdf5r [17/91]
==> No binary for libmd-1.0.4-z3n5mq6swswgyp2xqkxvyemku5yzdf5r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-z3n5mq6swswgyp2xqkxvyemku5yzdf5r
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 2.14s.  Build: 0.52s.  Install: 0.13s.  Post-install: 0.01s.  Total: 3.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libmd-1.0.4-z3n5mq6swswgyp2xqkxvyemku5yzdf5r
==> Installing pcre2-10.44-o6ihrrc2ppuwd2rmatkstempkkrqagyu [18/91]
==> No binary for pcre2-10.44-o6ihrrc2ppuwd2rmatkstempkkrqagyu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-o6ihrrc2ppuwd2rmatkstempkkrqagyu
  Stage: 0.98s.  Autoreconf: 0.00s.  Configure: 2.33s.  Build: 9.15s.  Install: 0.37s.  Post-install: 0.04s.  Total: 12.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pcre2-10.44-o6ihrrc2ppuwd2rmatkstempkkrqagyu
==> Installing xz-5.4.6-4nkediuagvzwemuozov6zattx6hrihgr [19/91]
==> No binary for xz-5.4.6-4nkediuagvzwemuozov6zattx6hrihgr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-4nkediuagvzwemuozov6zattx6hrihgr
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 4.77s.  Build: 2.78s.  Install: 0.78s.  Post-install: 0.04s.  Total: 9.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/xz-5.4.6-4nkediuagvzwemuozov6zattx6hrihgr
==> Installing zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k [20/91]
==> No binary for zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k
  Stage: 0.85s.  Edit: 0.27s.  Build: 0.50s.  Install: 0.09s.  Post-install: 0.01s.  Total: 1.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k
==> Installing pigz-2.8-xk2ns23l4xwnh7vjm73zsdkjg5g4vbtd [21/91]
==> No binary for pigz-2.8-xk2ns23l4xwnh7vjm73zsdkjg5g4vbtd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-xk2ns23l4xwnh7vjm73zsdkjg5g4vbtd
  Stage: 0.34s.  Edit: 0.00s.  Build: 1.29s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pigz-2.8-xk2ns23l4xwnh7vjm73zsdkjg5g4vbtd
==> Installing diffutils-3.10-uh26zigua7wnbwwexlxtuzkd2vt4ihz5 [22/91]
==> No binary for diffutils-3.10-uh26zigua7wnbwwexlxtuzkd2vt4ihz5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-uh26zigua7wnbwwexlxtuzkd2vt4ihz5
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 18.09s.  Build: 1.44s.  Install: 0.34s.  Post-install: 0.02s.  Total: 20.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/diffutils-3.10-uh26zigua7wnbwwexlxtuzkd2vt4ihz5
==> Installing util-linux-uuid-2.40.2-ohrkfnkc6ztafjipuwcbbn3hu37w47g5 [23/91]
==> No binary for util-linux-uuid-2.40.2-ohrkfnkc6ztafjipuwcbbn3hu37w47g5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-ohrkfnkc6ztafjipuwcbbn3hu37w47g5
  Stage: 3.25s.  Autoreconf: 0.00s.  Configure: 10.02s.  Build: 0.56s.  Install: 0.27s.  Post-install: 0.03s.  Total: 14.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-linux-uuid-2.40.2-ohrkfnkc6ztafjipuwcbbn3hu37w47g5
==> Installing ncurses-6.5-5tatqzvtxibewhayghblr4xgkqn3bmrh [24/91]
==> No binary for ncurses-6.5-5tatqzvtxibewhayghblr4xgkqn3bmrh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-5tatqzvtxibewhayghblr4xgkqn3bmrh
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 20.08s.  Build: 14.29s.  Install: 3.81s.  Post-install: 0.40s.  Total: 39.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ncurses-6.5-5tatqzvtxibewhayghblr4xgkqn3bmrh
==> Installing libpciaccess-0.17-6rzxkbmrvy7e6fizx6k63nzjud7eqhdk [25/91]
==> No binary for libpciaccess-0.17-6rzxkbmrvy7e6fizx6k63nzjud7eqhdk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-6rzxkbmrvy7e6fizx6k63nzjud7eqhdk
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 2.56s.  Build: 0.71s.  Install: 0.11s.  Post-install: 0.06s.  Total: 3.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libpciaccess-0.17-6rzxkbmrvy7e6fizx6k63nzjud7eqhdk
==> Installing libbsd-0.12.2-6guhoqdj4t6anjlryqsjjefz5dtar5j2 [26/91]
==> No binary for libbsd-0.12.2-6guhoqdj4t6anjlryqsjjefz5dtar5j2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-6guhoqdj4t6anjlryqsjjefz5dtar5j2
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 3.90s.  Build: 1.08s.  Install: 0.19s.  Post-install: 0.09s.  Total: 6.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libbsd-0.12.2-6guhoqdj4t6anjlryqsjjefz5dtar5j2
==> Installing swig-4.1.1-zauyvencrtrmqjyv5doab5vavdfdp2sv [27/91]
==> No binary for swig-4.1.1-zauyvencrtrmqjyv5doab5vavdfdp2sv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-zauyvencrtrmqjyv5doab5vavdfdp2sv
  Stage: 1.98s.  Autoreconf: 0.00s.  Configure: 3.84s.  Build: 3.67s.  Install: 1.86s.  Post-install: 0.10s.  Total: 11.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/swig-4.1.1-zauyvencrtrmqjyv5doab5vavdfdp2sv
==> Installing libxml2-2.13.5-xcsgkk52lsj73c4yrsmg3zy675gmpoba [28/91]
==> No binary for libxml2-2.13.5-xcsgkk52lsj73c4yrsmg3zy675gmpoba found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-xcsgkk52lsj73c4yrsmg3zy675gmpoba/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-xcsgkk52lsj73c4yrsmg3zy675gmpoba/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-xcsgkk52lsj73c4yrsmg3zy675gmpoba
  Stage: 1.73s.  Autoreconf: 0.00s.  Configure: 2.32s.  Build: 5.54s.  Install: 0.18s.  Post-install: 0.03s.  Total: 9.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxml2-2.13.5-xcsgkk52lsj73c4yrsmg3zy675gmpoba
==> Installing bzip2-1.0.8-zwojt62duim7rp5gkdzttypqqgo4n2pl [29/91]
==> No binary for bzip2-1.0.8-zwojt62duim7rp5gkdzttypqqgo4n2pl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-zwojt62duim7rp5gkdzttypqqgo4n2pl
  Stage: 0.49s.  Install: 1.78s.  Post-install: 0.01s.  Total: 2.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bzip2-1.0.8-zwojt62duim7rp5gkdzttypqqgo4n2pl
==> Installing m4-1.4.19-u5rcgpr4pctokyumz2n2gevq572zhuc2 [30/91]
==> No binary for m4-1.4.19-u5rcgpr4pctokyumz2n2gevq572zhuc2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-u5rcgpr4pctokyumz2n2gevq572zhuc2
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 21.91s.  Build: 3.24s.  Install: 0.38s.  Post-install: 0.02s.  Total: 26.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/m4-1.4.19-u5rcgpr4pctokyumz2n2gevq572zhuc2
==> Installing nghttp2-1.64.0-74glza5v45qehm3jflgifefuyychwmzg [31/91]
==> No binary for nghttp2-1.64.0-74glza5v45qehm3jflgifefuyychwmzg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-74glza5v45qehm3jflgifefuyychwmzg
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 6.01s.  Build: 2.63s.  Install: 0.18s.  Post-install: 0.01s.  Total: 9.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nghttp2-1.64.0-74glza5v45qehm3jflgifefuyychwmzg
==> Installing libedit-3.1-20240808-5kkvnjrtdn6igzm7pr7xvynvp6ekidl4 [32/91]
==> No binary for libedit-3.1-20240808-5kkvnjrtdn6igzm7pr7xvynvp6ekidl4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-5kkvnjrtdn6igzm7pr7xvynvp6ekidl4
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 3.24s.  Build: 1.72s.  Install: 0.15s.  Post-install: 0.01s.  Total: 5.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libedit-3.1-20240808-5kkvnjrtdn6igzm7pr7xvynvp6ekidl4
==> Installing readline-8.2-xqk6kwnj4hx5zuvzl4qhpmvybb6mgtla [33/91]
==> No binary for readline-8.2-xqk6kwnj4hx5zuvzl4qhpmvybb6mgtla found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Fetching https://mirror.spack.io/_source-cache/archive/e0/e06503822c62f7bc0d9f387d4c78c09e0ce56e53872011363c74786c7cd4c053
==> Fetching https://mirror.spack.io/_source-cache/archive/24/24f587ba46b46ed2b1868ccaf9947504feba154bb8faabd4adaea63ef7e6acb0
==> Fetching https://mirror.spack.io/_source-cache/archive/79/79572eeaeb82afdc6869d7ad4cba9d4f519b1218070e17fa90bbecd49bd525ac
==> Fetching https://mirror.spack.io/_source-cache/archive/62/622ba387dae5c185afb4b9b20634804e5f6c1c6e5e87ebee7c35a8f065114c99
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c7b45ff8c0d24d81482e6e0677e81563d13c74241f7b86c4de00d239bc81f5a1
==> Fetching https://mirror.spack.io/_source-cache/archive/59/5911a5b980d7900aabdbee483f86dab7056851e6400efb002776a0a4a1bab6f6
==> Fetching https://mirror.spack.io/_source-cache/archive/a1/a177edc9d8c9f82e8c19d0630ab351f3fd1b201d655a1ddb5d51c4cee197b26a
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d9885e692e1998523fd5c61f558cecd2aafd67a07bd3bfe1d7ad5a31777a116
==> Fetching https://mirror.spack.io/_source-cache/archive/75/758e2ec65a0c214cfe6161f5cde3c5af4377c67d820ea01d13de3ca165f67b4c
==> Fetching https://mirror.spack.io/_source-cache/archive/e0/e0013d907f3a9e6482cc0934de1bd82ee3c3c4fd07a9646aa9899af237544dd7
==> Fetching https://mirror.spack.io/_source-cache/archive/6c/6c8adf8ed4a2ca629f7fd11301ed6293a6248c9da0c674f86217df715efccbd3
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ea434957d6ec3a7b61763f1f3552dad0ebdd6754d65888b5cd6d80db3a788a8
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-002
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-003
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-004
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-005
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-006
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-007
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-008
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-009
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-010
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-011
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-012
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-013
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-xqk6kwnj4hx5zuvzl4qhpmvybb6mgtla
  Stage: 5.66s.  Autoreconf: 0.00s.  Configure: 3.44s.  Build: 1.19s.  Install: 0.09s.  Post-install: 0.02s.  Total: 10.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/readline-8.2-xqk6kwnj4hx5zuvzl4qhpmvybb6mgtla
==> Installing expat-2.6.4-cje4cjxe5sqddxh6s6gitrbcsulxy5rb [34/91]
==> No binary for expat-2.6.4-cje4cjxe5sqddxh6s6gitrbcsulxy5rb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-cje4cjxe5sqddxh6s6gitrbcsulxy5rb
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 2.87s.  Build: 3.61s.  Install: 0.17s.  Post-install: 0.01s.  Total: 7.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/expat-2.6.4-cje4cjxe5sqddxh6s6gitrbcsulxy5rb
==> Installing hwloc-2.11.1-u6bab7thtp2bgqzj5vgypnq4zk5dop5k [35/91]
==> No binary for hwloc-2.11.1-u6bab7thtp2bgqzj5vgypnq4zk5dop5k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-u6bab7thtp2bgqzj5vgypnq4zk5dop5k
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 7.44s.  Build: 5.87s.  Install: 0.45s.  Post-install: 0.08s.  Total: 15.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-u6bab7thtp2bgqzj5vgypnq4zk5dop5k
==> Installing tar-1.35-ydxngobacpn6tikdosh7wyg6ddtmutgi [36/91]
==> No binary for tar-1.35-ydxngobacpn6tikdosh7wyg6ddtmutgi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-ydxngobacpn6tikdosh7wyg6ddtmutgi
  Stage: 1.12s.  Autoreconf: 0.00s.  Configure: 21.41s.  Build: 2.32s.  Install: 0.29s.  Post-install: 0.01s.  Total: 25.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tar-1.35-ydxngobacpn6tikdosh7wyg6ddtmutgi
==> Installing bison-3.8.2-ikhk6zrwitcwpgjz7yt3bp7olclsmysd [37/91]
==> No binary for bison-3.8.2-ikhk6zrwitcwpgjz7yt3bp7olclsmysd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-ikhk6zrwitcwpgjz7yt3bp7olclsmysd
  Stage: 1.32s.  Autoreconf: 0.00s.  Configure: 17.23s.  Build: 1.63s.  Install: 0.61s.  Post-install: 0.05s.  Total: 20.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bison-3.8.2-ikhk6zrwitcwpgjz7yt3bp7olclsmysd
==> Installing sqlite-3.46.0-5b4gbojhavlayh4ktdhmgu7bhq6iqmyt [38/91]
==> No binary for sqlite-3.46.0-5b4gbojhavlayh4ktdhmgu7bhq6iqmyt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-5b4gbojhavlayh4ktdhmgu7bhq6iqmyt
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 2.07s.  Build: 1m 6.09s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1m 9.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/sqlite-3.46.0-5b4gbojhavlayh4ktdhmgu7bhq6iqmyt
==> Installing gdbm-1.23-cqk75qozdmhxps4wlf2cg4ml42542bx3 [39/91]
==> No binary for gdbm-1.23-cqk75qozdmhxps4wlf2cg4ml42542bx3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-cqk75qozdmhxps4wlf2cg4ml42542bx3
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 2.76s.  Build: 1.67s.  Install: 0.38s.  Post-install: 0.02s.  Total: 5.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gdbm-1.23-cqk75qozdmhxps4wlf2cg4ml42542bx3
==> Installing gettext-0.23.1-bjvrkir5lyryrfyuhscarfoifxzuulsk [40/91]
==> No binary for gettext-0.23.1-bjvrkir5lyryrfyuhscarfoifxzuulsk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-bjvrkir5lyryrfyuhscarfoifxzuulsk
  Stage: 2.64s.  Autoreconf: 0.00s.  Configure: 1m 20.65s.  Build: 1m 15.74s.  Install: 7.80s.  Post-install: 0.30s.  Total: 2m 47.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gettext-0.23.1-bjvrkir5lyryrfyuhscarfoifxzuulsk
==> Installing perl-5.40.0-h75guu6prtfajqeqmj6n3wnk6e7g5m27 [41/91]
==> No binary for perl-5.40.0-h75guu6prtfajqeqmj6n3wnk6e7g5m27 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-h75guu6prtfajqeqmj6n3wnk6e7g5m27/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-h75guu6prtfajqeqmj6n3wnk6e7g5m27/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-h75guu6prtfajqeqmj6n3wnk6e7g5m27
  Stage: 4.12s.  Configure: 34.30s.  Build: 25.81s.  Install: 15.44s.  Post-install: 0.43s.  Total: 1m 20.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/perl-5.40.0-h75guu6prtfajqeqmj6n3wnk6e7g5m27
==> Installing findutils-4.10.0-o6oa55syqh4m2pfc65bzj4x3fyeeuh7e [42/91]
==> No binary for findutils-4.10.0-o6oa55syqh4m2pfc65bzj4x3fyeeuh7e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-o6oa55syqh4m2pfc65bzj4x3fyeeuh7e
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 26.17s.  Build: 2.80s.  Install: 0.78s.  Post-install: 0.03s.  Total: 30.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/findutils-4.10.0-o6oa55syqh4m2pfc65bzj4x3fyeeuh7e
==> Installing autoconf-2.72-3o7q6rpcrv273e3lmmz6opmss6moq46j [43/91]
==> No binary for autoconf-2.72-3o7q6rpcrv273e3lmmz6opmss6moq46j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-3o7q6rpcrv273e3lmmz6opmss6moq46j
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.13s.  Install: 0.06s.  Post-install: 0.02s.  Total: 2.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/autoconf-2.72-3o7q6rpcrv273e3lmmz6opmss6moq46j
==> Installing openssl-3.4.0-3aypyuzaiidtz3jtdtj4dsqpn23fegig [44/91]
==> No binary for openssl-3.4.0-3aypyuzaiidtz3jtdtj4dsqpn23fegig found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-3aypyuzaiidtz3jtdtj4dsqpn23fegig
  Stage: 3.02s.  Install: 34.04s.  Post-install: 0.05s.  Total: 37.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssl-3.4.0-3aypyuzaiidtz3jtdtj4dsqpn23fegig
==> Installing libxcrypt-4.4.35-suvkkrnij6757jbjj4fmmxqqd5jm5dqd [45/91]
==> No binary for libxcrypt-4.4.35-suvkkrnij6757jbjj4fmmxqqd5jm5dqd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-suvkkrnij6757jbjj4fmmxqqd5jm5dqd
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 3.11s.  Build: 1.64s.  Install: 0.14s.  Post-install: 0.02s.  Total: 5.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxcrypt-4.4.35-suvkkrnij6757jbjj4fmmxqqd5jm5dqd
==> Installing libtool-2.4.7-ttxy64hh5uuvzdejw645drsbwxzpzzh2 [46/91]
==> No binary for libtool-2.4.7-ttxy64hh5uuvzdejw645drsbwxzpzzh2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-ttxy64hh5uuvzdejw645drsbwxzpzzh2
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 3.62s.  Build: 0.99s.  Install: 0.22s.  Post-install: 0.02s.  Total: 5.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libtool-2.4.7-ttxy64hh5uuvzdejw645drsbwxzpzzh2
==> Installing automake-1.16.5-2yl3wluepyla7p2on7bhyvniaoom7i7u [47/91]
==> No binary for automake-1.16.5-2yl3wluepyla7p2on7bhyvniaoom7i7u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-2yl3wluepyla7p2on7bhyvniaoom7i7u
  Stage: 0.74s.  Autoreconf: 0.00s.  Configure: 1.24s.  Build: 0.23s.  Install: 0.09s.  Post-install: 0.03s.  Total: 2.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/automake-1.16.5-2yl3wluepyla7p2on7bhyvniaoom7i7u
==> Installing krb5-1.21.3-ja3serxinjcrhme5o3rbmgivkl3d2wcu [48/91]
==> No binary for krb5-1.21.3-ja3serxinjcrhme5o3rbmgivkl3d2wcu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-ja3serxinjcrhme5o3rbmgivkl3d2wcu
  Stage: 1.95s.  Autoreconf: 0.00s.  Configure: 8.24s.  Build: 10.76s.  Install: 0.60s.  Post-install: 0.05s.  Total: 21.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/krb5-1.21.3-ja3serxinjcrhme5o3rbmgivkl3d2wcu
==> Installing curl-8.11.1-3dbmpzzbzwiv6qi556in4gxql7fn5ncm [49/91]
==> No binary for curl-8.11.1-3dbmpzzbzwiv6qi556in4gxql7fn5ncm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-3dbmpzzbzwiv6qi556in4gxql7fn5ncm
  Stage: 1.31s.  Autoreconf: 0.00s.  Configure: 11.28s.  Build: 5.31s.  Install: 0.37s.  Post-install: 0.02s.  Total: 18.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/curl-8.11.1-3dbmpzzbzwiv6qi556in4gxql7fn5ncm
==> Installing libevent-2.1.12-vd3aiqh5uaiywdmlyzcbxcmdxa5c5wpi [50/91]
==> No binary for libevent-2.1.12-vd3aiqh5uaiywdmlyzcbxcmdxa5c5wpi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-vd3aiqh5uaiywdmlyzcbxcmdxa5c5wpi
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 6.50s.  Build: 3.25s.  Install: 0.33s.  Post-install: 0.03s.  Total: 10.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libevent-2.1.12-vd3aiqh5uaiywdmlyzcbxcmdxa5c5wpi
==> Installing python-3.11.7-3gdb3wcwe3z36urwuj7h55ubwtc4nnw6 [51/91]
==> No binary for python-3.11.7-3gdb3wcwe3z36urwuj7h55ubwtc4nnw6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-3gdb3wcwe3z36urwuj7h55ubwtc4nnw6
  Stage: 4.22s.  Configure: 20.09s.  Build: 19.63s.  Install: 4.59s.  Post-install: 1.19s.  Total: 49.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/python-3.11.7-3gdb3wcwe3z36urwuj7h55ubwtc4nnw6
==> Installing numactl-2.0.18-25czsz6rak4dqzz3sjgshr6uusjo6hkl [52/91]
==> No binary for numactl-2.0.18-25czsz6rak4dqzz3sjgshr6uusjo6hkl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-25czsz6rak4dqzz3sjgshr6uusjo6hkl
  Stage: 0.38s.  Autoreconf: 3.20s.  Configure: 1.49s.  Build: 1.31s.  Install: 0.18s.  Post-install: 0.02s.  Total: 6.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numactl-2.0.18-25czsz6rak4dqzz3sjgshr6uusjo6hkl
==> Installing openssh-9.9p1-esmpxxz6buba7wtidz5zoobgj6gpt7ot [53/91]
==> No binary for openssh-9.9p1-esmpxxz6buba7wtidz5zoobgj6gpt7ot found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-esmpxxz6buba7wtidz5zoobgj6gpt7ot
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 21.62s.  Build: 3.30s.  Install: 0.14s.  Post-install: 0.03s.  Total: 26.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssh-9.9p1-esmpxxz6buba7wtidz5zoobgj6gpt7ot
==> Installing cmake-3.31.5-3ytn75izjuwz363qom6ijne3k2ozlcue [54/91]
==> No binary for cmake-3.31.5-3ytn75izjuwz363qom6ijne3k2ozlcue found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/66/66fb53a145648be56b46fa9e8ccade3a4d0dfc92e401e52ce76bdad1fea43d27.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.5-3ytn75izjuwz363qom6ijne3k2ozlcue
  Stage: 2.27s.  Bootstrap: 42.82s.  Build: 1m 51.56s.  Install: 2.22s.  Post-install: 1.89s.  Total: 2m 40.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cmake-3.31.5-3ytn75izjuwz363qom6ijne3k2ozlcue
==> Installing pmix-5.0.5-pjkhyly2x3ob6ylzmythuf56ch33cbmw [55/91]
==> No binary for pmix-5.0.5-pjkhyly2x3ob6ylzmythuf56ch33cbmw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-pjkhyly2x3ob6ylzmythuf56ch33cbmw
  Stage: 2.59s.  Autoreconf: 0.00s.  Configure: 12.52s.  Build: 42.49s.  Install: 1.82s.  Post-install: 0.09s.  Total: 59.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pmix-5.0.5-pjkhyly2x3ob6ylzmythuf56ch33cbmw
==> Installing python-venv-1.0-hf35pjn5fzcf54oqxxmkr4bhmkwhtnnw [56/91]
==> No binary for python-venv-1.0-hf35pjn5fzcf54oqxxmkr4bhmkwhtnnw found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-hf35pjn5fzcf54oqxxmkr4bhmkwhtnnw
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/python-venv-1.0-hf35pjn5fzcf54oqxxmkr4bhmkwhtnnw
==> Installing re2c-3.1-ijujmcr7nndwrwgbwidkqbk7k2wkr3b6 [57/91]
==> No binary for re2c-3.1-ijujmcr7nndwrwgbwidkqbk7k2wkr3b6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-ijujmcr7nndwrwgbwidkqbk7k2wkr3b6
  Stage: 0.86s.  Autoreconf: 0.00s.  Configure: 2.41s.  Build: 15.11s.  Install: 0.21s.  Post-install: 0.10s.  Total: 18.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/re2c-3.1-ijujmcr7nndwrwgbwidkqbk7k2wkr3b6
==> Installing esp-121Lin-jc24m4lcm6puy3uweq2f3jwlq6fsedsm [58/91]
==> No binary for esp-121Lin-jc24m4lcm6puy3uweq2f3jwlq6fsedsm found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-jc24m4lcm6puy3uweq2f3jwlq6fsedsm
  Stage: 1m 11.02s.  Install: 0.34s.  Post-install: 0.86s.  Total: 1m 12.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/esp-121Lin-jc24m4lcm6puy3uweq2f3jwlq6fsedsm
==> Installing arborx-v1.1-edejcmnsecqvkaih46dnjdiga4cpxfck [59/91]
==> No binary for arborx-v1.1-edejcmnsecqvkaih46dnjdiga4cpxfck found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-edejcmnsecqvkaih46dnjdiga4cpxfck
  Stage: 0.60s.  Cmake: 0.14s.  Build: 0.02s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/arborx-v1.1-edejcmnsecqvkaih46dnjdiga4cpxfck
==> Installing jsoncpp-1.9.6-x7tuqyqcgfn25uznvavefcy26vm5itzr [60/91]
==> No binary for jsoncpp-1.9.6-x7tuqyqcgfn25uznvavefcy26vm5itzr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-x7tuqyqcgfn25uznvavefcy26vm5itzr
  Stage: 15.70s.  Cmake: 0.53s.  Build: 2.60s.  Install: 0.04s.  Post-install: 0.03s.  Total: 18.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/jsoncpp-1.9.6-x7tuqyqcgfn25uznvavefcy26vm5itzr
==> Installing libaec-1.0.6-oasebz3jl6b52gnpealgk2w2jlcvmqtx [61/91]
==> No binary for libaec-1.0.6-oasebz3jl6b52gnpealgk2w2jlcvmqtx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-oasebz3jl6b52gnpealgk2w2jlcvmqtx
  Stage: 1.53s.  Cmake: 0.29s.  Build: 0.65s.  Install: 0.05s.  Post-install: 0.02s.  Total: 2.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libaec-1.0.6-oasebz3jl6b52gnpealgk2w2jlcvmqtx
==> Installing snappy-1.2.1-7dxwx55ire2w4ymwewjjzrpqhm4j6kne [62/91]
==> No binary for snappy-1.2.1-7dxwx55ire2w4ymwewjjzrpqhm4j6kne found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-7dxwx55ire2w4ymwewjjzrpqhm4j6kne
  Stage: 0.55s.  Cmake: 1.82s.  Build: 1.40s.  Install: 0.02s.  Post-install: 0.02s.  Total: 3.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/snappy-1.2.1-7dxwx55ire2w4ymwewjjzrpqhm4j6kne
==> Installing netlib-lapack-3.12.1-yi6l47infm3q27rcrxyyel2bg6ukjapw [63/91]
==> No binary for netlib-lapack-3.12.1-yi6l47infm3q27rcrxyyel2bg6ukjapw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2c/2ca6407a001a474d4d4d35f3a61550156050c48016d949f0da0529c0aa052422.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/b1/b1af8b6ef2113a59aba006319ded0c1a282533c3815289e1c9e91185f63ee9fe
==> Fetching https://mirror.spack.io/_source-cache/archive/e3/e318340ec2e10539b756f50a4816242519d9a14134d3966c669ec64d292758c8
==> Fetching https://mirror.spack.io/_source-cache/archive/30/3059ebf898cbca5101db77b77c645ab144a3cecbe58dd2bb46d9b84e7debee92
==> Applied patch https://github.com/Reference-LAPACK/lapack/pull/1093.patch?full_index=1
==> Applied patch https://github.com/Reference-LAPACK/lapack/pull/1094.patch?full_index=1
==> Applied patch https://github.com/Reference-LAPACK/lapack/pull/1099.patch?full_index=1
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.12.1-yi6l47infm3q27rcrxyyel2bg6ukjapw
  Stage: 2.87s.  Cmake: 3.48s.  Build: 1m 12.83s.  Install: 0.76s.  Post-install: 0.08s.  Total: 1m 20.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netlib-lapack-3.12.1-yi6l47infm3q27rcrxyyel2bg6ukjapw
==> Installing metis-5.1.0-wqqiz535pu7ycvx25me7sxmsb53wy7bl [64/91]
==> No binary for metis-5.1.0-wqqiz535pu7ycvx25me7sxmsb53wy7bl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-wqqiz535pu7ycvx25me7sxmsb53wy7bl
  Stage: 1.31s.  Cmake: 0.38s.  Build: 1.63s.  Install: 0.07s.  Post-install: 0.02s.  Total: 3.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-wqqiz535pu7ycvx25me7sxmsb53wy7bl
==> Installing googletest-1.15.2-djzitr6sqrdm4jh63p4x3gm6vzcnvlx4 [65/91]
==> No binary for googletest-1.15.2-djzitr6sqrdm4jh63p4x3gm6vzcnvlx4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-djzitr6sqrdm4jh63p4x3gm6vzcnvlx4
  Stage: 0.68s.  Cmake: 0.31s.  Build: 12.13s.  Install: 0.05s.  Post-install: 0.03s.  Total: 13.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/googletest-1.15.2-djzitr6sqrdm4jh63p4x3gm6vzcnvlx4
==> Installing openmpi-5.0.6-xt727tjroqcyug7dg353v3ff4ssuhl4c [66/91]
==> No binary for openmpi-5.0.6-xt727tjroqcyug7dg353v3ff4ssuhl4c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-xt727tjroqcyug7dg353v3ff4ssuhl4c
  Stage: 8.11s.  Autoreconf: 0.00s.  Configure: 53.37s.  Build: 1m 39.53s.  Install: 9.65s.  Post-install: 0.41s.  Total: 2m 51.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openmpi-5.0.6-xt727tjroqcyug7dg353v3ff4ssuhl4c
==> Installing py-pip-24.3.1-kydyck6r4aaaah4o56viwgw2ej253jtw [67/91]
==> No binary for py-pip-24.3.1-kydyck6r4aaaah4o56viwgw2ej253jtw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-kydyck6r4aaaah4o56viwgw2ej253jtw
  Stage: 0.69s.  Install: 1.67s.  Post-install: 0.13s.  Total: 2.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-pip-24.3.1-kydyck6r4aaaah4o56viwgw2ej253jtw
==> Installing ninja-1.12.1-dkzmsz7iz6uvanftv6anwhd5hvzrzthm [68/91]
==> No binary for ninja-1.12.1-dkzmsz7iz6uvanftv6anwhd5hvzrzthm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-dkzmsz7iz6uvanftv6anwhd5hvzrzthm/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-dkzmsz7iz6uvanftv6anwhd5hvzrzthm/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-dkzmsz7iz6uvanftv6anwhd5hvzrzthm
  Stage: 1.41s.  Configure: 17.93s.  Install: 0.01s.  Post-install: 0.03s.  Total: 19.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ninja-1.12.1-dkzmsz7iz6uvanftv6anwhd5hvzrzthm
==> Installing c-blosc-1.21.5-kbwkfkxs5fjd5zl3szygwvyf5dvy6fux [69/91]
==> No binary for c-blosc-1.21.5-kbwkfkxs5fjd5zl3szygwvyf5dvy6fux found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-kbwkfkxs5fjd5zl3szygwvyf5dvy6fux
  Stage: 15.92s.  Cmake: 0.23s.  Build: 0.75s.  Install: 0.04s.  Post-install: 0.02s.  Total: 17.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/c-blosc-1.21.5-kbwkfkxs5fjd5zl3szygwvyf5dvy6fux
==> Installing Tpmumps-3.0.4-6u5hnm4w2hdgpe2xhhhdo4xirdmqe6za [70/91]
==> No binary for Tpmumps-3.0.4-6u5hnm4w2hdgpe2xhhhdo4xirdmqe6za found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Error: KeyError: 'No spec with name lapack in Tpmumps@3.0.4/6u5hnm4w2hdgpe2xhhhdo4xirdmqe6za'

/projects/NT_Morph/spack/var/spack/repos/plato/packages/Tpmumps/package.py:46, in configure_args:
         43#        blas_dir = spec['blas'].prefix
         44#        lapack_dir = spec['lapack'].prefix
         45        blas_dir = spec['blas'].prefix.libs
  >>     46        lapack_dir = spec['lapack'].prefix.libs
         47
         48        blas_lib = spec['blas'].libs.ld_flags
         49        lapack_lib = spec['lapack'].libs.ld_flags

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-Tpmumps-3.0.4-6u5hnm4w2hdgpe2xhhhdo4xirdmqe6za/spack-build-out.txt

==> Warning: Skipping build of ipopt-3.14.5-h35ee5rh4tvtbdlk5lubpnep5y3tmmfh since Tpmumps-3.0.4-6u5hnm4w2hdgpe2xhhhdo4xirdmqe6za failed
==> Warning: Skipping build of platoengine-develop-rmxsffovhet3pql4brlfti73txi7ijkj since ipopt-3.14.5-h35ee5rh4tvtbdlk5lubpnep5y3tmmfh failed
==> Warning: Skipping build of morphormtests-main-glok5mf6m2jjn5hos6n74zeatktujhgt since platoengine-develop-rmxsffovhet3pql4brlfti73txi7ijkj failed
==> Warning: Skipping build of platoanalyze-develop-z7gmszgvku2plunibnmnlqkcug3qxa22 since platoengine-develop-rmxsffovhet3pql4brlfti73txi7ijkj failed
==> Installing hdf5-1.12.2-p43blriw5aockuxigvgxcgcpdnc5enzb [71/91]
==> No binary for hdf5-1.12.2-p43blriw5aockuxigvgxcgcpdnc5enzb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-p43blriw5aockuxigvgxcgcpdnc5enzb
  Stage: 7.14s.  Cmake: 9.49s.  Build: 26.47s.  Install: 0.52s.  Post-install: 0.37s.  Total: 44.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hdf5-1.12.2-p43blriw5aockuxigvgxcgcpdnc5enzb
==> Installing parallel-netcdf-1.14.0-xplpzshld7gf36km7b4zyh362nnwlmj3 [72/91]
==> No binary for parallel-netcdf-1.14.0-xplpzshld7gf36km7b4zyh362nnwlmj3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-xplpzshld7gf36km7b4zyh362nnwlmj3
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 10.51s.  Build: 33.28s.  Install: 0.51s.  Post-install: 0.05s.  Total: 45.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-xplpzshld7gf36km7b4zyh362nnwlmj3
==> Installing parmetis-4.0.3-t7i2xnfujlahvdwkfucaqh72zkefgnls [73/91]
==> No binary for parmetis-4.0.3-t7i2xnfujlahvdwkfucaqh72zkefgnls found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-t7i2xnfujlahvdwkfucaqh72zkefgnls
  Stage: 1.46s.  Cmake: 0.29s.  Build: 1.30s.  Install: 0.05s.  Post-install: 0.03s.  Total: 3.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parmetis-4.0.3-t7i2xnfujlahvdwkfucaqh72zkefgnls
==> Installing py-wheel-0.41.2-5pm5tnovwrc2snyxwxr6d35xm2fyvprv [74/91]
==> No binary for py-wheel-0.41.2-5pm5tnovwrc2snyxwxr6d35xm2fyvprv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-5pm5tnovwrc2snyxwxr6d35xm2fyvprv
  Stage: 0.29s.  Install: 0.33s.  Post-install: 0.03s.  Total: 0.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-wheel-0.41.2-5pm5tnovwrc2snyxwxr6d35xm2fyvprv
==> Installing py-setuptools-75.8.0-auki3x3vh5t5rqjybhj6b6l6kqmllnr5 [75/91]
==> No binary for py-setuptools-75.8.0-auki3x3vh5t5rqjybhj6b6l6kqmllnr5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e3/e3982f444617239225d675215d51f6ba05f845d4eec313da4418fdbb56fb27e3.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-75.8.0-auki3x3vh5t5rqjybhj6b6l6kqmllnr5
  Stage: 0.53s.  Install: 0.85s.  Post-install: 0.14s.  Total: 1.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-setuptools-75.8.0-auki3x3vh5t5rqjybhj6b6l6kqmllnr5
==> Installing cgns-4.5.0-zhwa24ccyinluy3ar4bww6ozclusptym [76/91]
==> No binary for cgns-4.5.0-zhwa24ccyinluy3ar4bww6ozclusptym found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c72355219318755ba0a8646a8e56ee1c138cf909c1d738d258d2774fa4b529e9.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.5.0-zhwa24ccyinluy3ar4bww6ozclusptym
  Stage: 15.93s.  Cmake: 1.10s.  Build: 29.39s.  Install: 0.09s.  Post-install: 0.04s.  Total: 46.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.5.0-zhwa24ccyinluy3ar4bww6ozclusptym
==> Installing matio-1.5.26-es3tpavpe24qvgrkmh7rlgdtdwxqoztv [77/91]
==> No binary for matio-1.5.26-es3tpavpe24qvgrkmh7rlgdtdwxqoztv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-es3tpavpe24qvgrkmh7rlgdtdwxqoztv
  Stage: 2.06s.  Autoreconf: 0.00s.  Configure: 3.67s.  Build: 17.08s.  Install: 0.12s.  Post-install: 0.04s.  Total: 23.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/matio-1.5.26-es3tpavpe24qvgrkmh7rlgdtdwxqoztv
==> Installing netcdf-c-4.9.2-tzppe2efqiud7swlwfkabf4hzgbrziwd [78/91]
==> No binary for netcdf-c-4.9.2-tzppe2efqiud7swlwfkabf4hzgbrziwd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-tzppe2efqiud7swlwfkabf4hzgbrziwd
  Stage: 3.53s.  Autoreconf: 0.00s.  Configure: 9.46s.  Build: 12.19s.  Install: 0.60s.  Post-install: 0.04s.  Total: 25.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-tzppe2efqiud7swlwfkabf4hzgbrziwd
==> Installing py-flit-core-3.9.0-pp6y3hatybs3joxy5hsrnkhsrplm6gy4 [79/91]
==> No binary for py-flit-core-3.9.0-pp6y3hatybs3joxy5hsrnkhsrplm6gy4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-pp6y3hatybs3joxy5hsrnkhsrplm6gy4
  Stage: 0.44s.  Install: 0.48s.  Post-install: 0.04s.  Total: 1.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-flit-core-3.9.0-pp6y3hatybs3joxy5hsrnkhsrplm6gy4
==> Installing py-cython-3.0.11-xrootflvsn5csa3deeo7at4zr5rld7sq [80/91]
==> No binary for py-cython-3.0.11-xrootflvsn5csa3deeo7at4zr5rld7sq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-xrootflvsn5csa3deeo7at4zr5rld7sq
  Stage: 0.92s.  Install: 2m 47.64s.  Post-install: 0.12s.  Total: 2m 48.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-cython-3.0.11-xrootflvsn5csa3deeo7at4zr5rld7sq
==> Installing meson-1.5.1-5w6oqafmh76zzj5e3y7pwemr3u545ofq [81/91]
==> No binary for meson-1.5.1-5w6oqafmh76zzj5e3y7pwemr3u545ofq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-5w6oqafmh76zzj5e3y7pwemr3u545ofq
  Stage: 1.40s.  Install: 1.41s.  Post-install: 0.08s.  Total: 2.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/meson-1.5.1-5w6oqafmh76zzj5e3y7pwemr3u545ofq
==> Installing trilinos-15.0.0-j4dpkhchqpwzla4gck6a3bmbwr5i35mn [82/91]
==> No binary for trilinos-15.0.0-j4dpkhchqpwzla4gck6a3bmbwr5i35mn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> Error: ProcessError: Command exited with status 1:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cmake-3.31.5-3ytn75izjuwz363qom6ijne3k2ozlcue/bin/cmake' '-G' 'Unix Makefiles' '-DCMAKE_INSTALL_PREFIX:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-j4dpkhchqpwzla4gck6a3bmbwr5i35mn' '-DCMAKE_INSTALL_RPATH_USE_LINK_PATH:BOOL=ON' '-DCMAKE_INSTALL_RPATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-j4dpkhchqpwzla4gck6a3bmbwr5i35mn/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-j4dpkhchqpwzla4gck6a3bmbwr5i35mn/lib64' '-DCMAKE_PREFIX_PATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.5.0-zhwa24ccyinluy3ar4bww6ozclusptym;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cmake-3.31.5-3ytn75izjuwz363qom6ijne3k2ozlcue;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gmake-4.4.1-72y5cs4efjxkbl3ncsv5k3waps3dvaog;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/matio-1.5.26-es3tpavpe24qvgrkmh7rlgdtdwxqoztv;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-tzppe2efqiud7swlwfkabf4hzgbrziwd;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netlib-lapack-3.12.1-yi6l47infm3q27rcrxyyel2bg6ukjapw;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parmetis-4.0.3-t7i2xnfujlahvdwkfucaqh72zkefgnls;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bzip2-1.0.8-zwojt62duim7rp5gkdzttypqqgo4n2pl;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/c-blosc-1.21.5-kbwkfkxs5fjd5zl3szygwvyf5dvy6fux;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hdf5-1.12.2-p43blriw5aockuxigvgxcgcpdnc5enzb;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libaec-1.0.6-oasebz3jl6b52gnpealgk2w2jlcvmqtx;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-xplpzshld7gf36km7b4zyh362nnwlmj3;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-wqqiz535pu7ycvx25me7sxmsb53wy7bl;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/lz4-1.10.0-4pufbpmpkvllur6vgh6camvstkjrbe6o;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/snappy-1.2.1-7dxwx55ire2w4ymwewjjzrpqhm4j6kne;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zstd-1.5.6-iqmpdpkld6o4pv2dvgkoyrxrfz3aq4oc;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openmpi-5.0.6-xt727tjroqcyug7dg353v3ff4ssuhl4c;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numactl-2.0.18-25czsz6rak4dqzz3sjgshr6uusjo6hkl;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pmix-5.0.5-pjkhyly2x3ob6ylzmythuf56ch33cbmw;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-u6bab7thtp2bgqzj5vgypnq4zk5dop5k;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libevent-2.1.12-vd3aiqh5uaiywdmlyzcbxcmdxa5c5wpi;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libpciaccess-0.17-6rzxkbmrvy7e6fizx6k63nzjud7eqhdk;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxml2-2.13.5-xcsgkk52lsj73c4yrsmg3zy675gmpoba;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ncurses-6.5-5tatqzvtxibewhayghblr4xgkqn3bmrh;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssl-3.4.0-3aypyuzaiidtz3jtdtj4dsqpn23fegig;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libiconv-1.17-tlh7dqg7zs6uulj2bd4ujkdqie47vozh;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/xz-5.4.6-4nkediuagvzwemuozov6zattx6hrihgr;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-ng-2.2.3-ltdhz5ufjn4yajupy2bhw6enpsphn4te;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gcc-runtime-13.3.0-mpct5ldlnow4qd7om77her2nyfmakwhk' '-DCMAKE_BUILD_TYPE:STRING=RelWithDebInfo' '-DCMAKE_VERBOSE_MAKEFILE:BOOL=ON' '-DCMAKE_INTERPROCEDURAL_OPTIMIZATION:BOOL=OFF' '-DCMAKE_POLICY_DEFAULT_CMP0090:STRING=NEW' '-DCMAKE_FIND_USE_PACKAGE_REGISTRY:BOOL=OFF' '-DCMAKE_EXPORT_COMPILE_COMMANDS:BOOL=ON' '-DTrilinos_VERBOSE_CONFIGURE:BOOL=OFF' '-DBUILD_SHARED_LIBS:BOOL=ON' '-DTrilinos_ENABLE_ALL_OPTIONAL_PACKAGES:BOOL=OFF' '-DTrilinos_ENABLE_ALL_PACKAGES:BOOL=OFF' '-DTrilinos_ENABLE_CXX11:BOOL=ON' '-DTrilinos_ENABLE_DEBUG:BOOL=OFF' '-DTrilinos_ENABLE_EXAMPLES:BOOL=OFF' '-DTrilinos_ENABLE_SECONDARY_TESTED_CODE:BOOL=ON' '-DTrilinos_ENABLE_TESTS:BOOL=OFF' '-DTrilinos_ENABLE_Fortran:BOOL=ON' '-DTrilinos_ENABLE_OpenMP:BOOL=OFF' '-DTrilinos_ENABLE_EXPLICIT_INSTANTIATION:BOOL=ON' '-DCMAKE_CXX_STANDARD:STRING=17' '-DTrilinos_ENABLE_Adelus:BOOL=OFF' '-DTrilinos_ENABLE_Amesos:BOOL=ON' '-DTrilinos_ENABLE_Amesos2:BOOL=ON' '-DTrilinos_ENABLE_Anasazi:BOOL=ON' '-DTrilinos_ENABLE_AztecOO:BOOL=ON' '-DTrilinos_ENABLE_Belos:BOOL=ON' '-DTrilinos_ENABLE_Epetra:BOOL=ON' '-DTrilinos_ENABLE_EpetraExt:BOOL=ON' '-DTrilinos_ENABLE_FEI:BOOL=OFF' '-DTrilinos_ENABLE_Gtest:BOOL=OFF' '-DTrilinos_ENABLE_Ifpack:BOOL=ON' '-DTrilinos_ENABLE_Ifpack2:BOOL=ON' '-DTrilinos_ENABLE_Intrepid:BOOL=ON' '-DTrilinos_ENABLE_Intrepid2:BOOL=ON' '-DTrilinos_ENABLE_Isorropia:BOOL=OFF' '-DTrilinos_ENABLE_Kokkos:BOOL=ON' '-DTrilinos_ENABLE_KokkosKernels:BOOL=ON' '-DTrilinos_ENABLE_MiniTensor:BOOL=ON' '-DTrilinos_ENABLE_Mesquite:BOOL=OFF' '-DTrilinos_ENABLE_ML:BOOL=ON' '-DTrilinos_ENABLE_MueLu:BOOL=ON' '-DTrilinos_ENABLE_NOX:BOOL=OFF' '-DTrilinos_ENABLE_Pamgen:BOOL=ON' '-DTrilinos_ENABLE_Panzer:BOOL=OFF' '-DTrilinos_ENABLE_Percept:BOOL=ON' '-DTrilinos_ENABLE_Pike:BOOL=OFF' '-DTrilinos_ENABLE_Piro:BOOL=OFF' '-DTrilinos_ENABLE_Phalanx:BOOL=OFF' '-DTrilinos_ENABLE_PyTrilinos:BOOL=OFF' '-DTrilinos_ENABLE_ROL:BOOL=OFF' '-DTrilinos_ENABLE_Rythmos:BOOL=OFF' '-DTrilinos_ENABLE_Sacado:BOOL=ON' '-DTrilinos_ENABLE_SCOREC:BOOL=OFF' '-DTrilinos_ENABLE_Shards:BOOL=ON' '-DTrilinos_ENABLE_ShyLU:BOOL=OFF' '-DTrilinos_ENABLE_STK:BOOL=ON' '-DTrilinos_ENABLE_Stokhos:BOOL=OFF' '-DTrilinos_ENABLE_Stratimikos:BOOL=OFF' '-DTrilinos_ENABLE_Teko:BOOL=OFF' '-DTrilinos_ENABLE_Tempus:BOOL=OFF' '-DTrilinos_ENABLE_Thyra:BOOL=OFF' '-DTrilinos_ENABLE_Teuchos:BOOL=ON' '-DTrilinos_ENABLE_Tpetra:BOOL=ON' '-DTrilinos_ENABLE_TrilinosCouplings:BOOL=OFF' '-DTrilinos_ENABLE_Triutils:BOOL=ON' '-DTrilinos_ENABLE_Zoltan:BOOL=ON' '-DTrilinos_ENABLE_Zoltan2:BOOL=ON' '-DEpetraExt_BUILD_BTF:BOOL=OFF' '-DEpetraExt_BUILD_EXPERIMENTAL:BOOL=OFF' '-DEpetraExt_BUILD_GRAPH_REORDERINGS:BOOL=OFF' '-DAmesos2_ENABLE_Basker:BOOL=OFF' '-DAmesos2_ENABLE_LAPACK:BOOL=ON' '-DAmesos2_ENABLE_MUMPS:BOOL=OFF' '-DTrilinos_ENABLE_ShyLU_NodeTacho:BOOL=ON' '-DTacho_ENABLE_INT_INT:BOOL=ON' '-DTrilinos_ENABLE_SEACAS:BOOL=ON' '-DTrilinos_ENABLE_SEACASExodus:BOOL=ON' '-DTrilinos_ENABLE_SEACASIoss:BOOL=ON' '-DTrilinos_ENABLE_SEACASEpu:BOOL=ON' '-DTrilinos_ENABLE_SEACASExodiff:BOOL=ON' '-DTrilinos_ENABLE_SEACASNemspread:BOOL=ON' '-DTrilinos_ENABLE_SEACASNemslice:BOOL=ON' '-DTrilinos_ENABLE_SEACAS:BOOL=ON' '-DTrilinos_ENABLE_SEACASChaco:BOOL=ON' '-DTPL_ENABLE_ADIOS2:BOOL=OFF' '-DTPL_ENABLE_Boost:BOOL=ON' '-DBoost_INCLUDE_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya/include' '-DBoost_ROOT:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya' '-DBoost_LIBRARY_NAMES:STRING=boost_stacktrace_from_exception-mt;boost_stacktrace_from_exception;boost_filesystem-mt;boost_filesystem;boost_graph-mt;boost_graph;boost_program_options-mt;boost_program_options;boost_regex-mt;boost_regex;boost_serialization-mt;boost_serialization;boost_wserialization-mt;boost_wserialization;boost_stacktrace_addr2line-mt;boost_stacktrace_addr2line;boost_stacktrace_backtrace-mt;boost_stacktrace_backtrace;boost_stacktrace_basic-mt;boost_stacktrace_basic;boost_stacktrace_noop-mt;boost_stacktrace_noop;boost_system-mt;boost_system' '-DBoost_LIBRARY_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya/lib' '-DTPL_ENABLE_CUDA:BOOL=OFF' '-DTPL_ENABLE_HDF5:BOOL=OFF' '-DTPL_ENABLE_HYPRE:BOOL=OFF' '-DTPL_ENABLE_MUMPS:BOOL=OFF' '-DTPL_ENABLE_UMFPACK:BOOL=OFF' '-DTPL_ENABLE_SuperLU:BOOL=OFF' '-DTPL_ENABLE_SuperLUDist:BOOL=OFF' '-DTPL_ENABLE_X11:BOOL=OFF' '-DTPL_ENABLE_STRUMPACK:BOOL=OFF' '-DTPL_ENABLE_BLAS:BOOL=ON' '-DBLAS_INCLUDE_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra/include' '-DBLAS_ROOT:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra' '-DBLAS_LIBRARY_NAMES:STRING=openblas' '-DBLAS_LIBRARY_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra/lib' '-DTPL_ENABLE_CGNS:BOOL=ON' '-DCGNS_INCLUDE_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.5.0-zhwa24ccyinluy3ar4bww6ozclusptym/include' '-DCGNS_ROOT:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.5.0-zhwa24ccyinluy3ar4bww6ozclusptym' '-DCGNS_LIBRARY_NAMES:STRING=cgns' '-DCGNS_LIBRARY_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.5.0-zhwa24ccyinluy3ar4bww6ozclusptym/lib' '-DTPL_ENABLE_LAPACK:BOOL=OFF' '-DTPL_ENABLE_Matio:BOOL=ON' '-DMatio_INCLUDE_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/matio-1.5.26-es3tpavpe24qvgrkmh7rlgdtdwxqoztv/include' '-DMatio_ROOT:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/matio-1.5.26-es3tpavpe24qvgrkmh7rlgdtdwxqoztv' '-DMatio_LIBRARY_NAMES:STRING=matio' '-DMatio_LIBRARY_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/matio-1.5.26-es3tpavpe24qvgrkmh7rlgdtdwxqoztv/lib' '-DTPL_ENABLE_METIS:BOOL=ON' '-DMETIS_INCLUDE_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-wqqiz535pu7ycvx25me7sxmsb53wy7bl/include' '-DMETIS_ROOT:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-wqqiz535pu7ycvx25me7sxmsb53wy7bl' '-DMETIS_LIBRARY_NAMES:STRING=metis' '-DMETIS_LIBRARY_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-wqqiz535pu7ycvx25me7sxmsb53wy7bl/lib' '-DTPL_ENABLE_Netcdf:BOOL=ON' '-DNetcdf_INCLUDE_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-tzppe2efqiud7swlwfkabf4hzgbrziwd/include' '-DNetcdf_ROOT:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-tzppe2efqiud7swlwfkabf4hzgbrziwd' '-DNetcdf_LIBRARY_NAMES:STRING=netcdf' '-DNetcdf_LIBRARY_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-tzppe2efqiud7swlwfkabf4hzgbrziwd/lib' '-DTPL_ENABLE_SCALAPACK:BOOL=OFF' '-DTPL_ENABLE_Zlib:BOOL=ON' '-DZlib_INCLUDE_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k/include' '-DZlib_ROOT:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k' '-DZlib_LIBRARY_NAMES:STRING=z' '-DZlib_LIBRARY_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k/lib' '-DTPL_ENABLE_Pnetcdf:BOOL=ON' '-DPnetcdf_INCLUDE_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-xplpzshld7gf36km7b4zyh362nnwlmj3/include' '-DPnetcdf_ROOT:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-xplpzshld7gf36km7b4zyh362nnwlmj3' '-DPnetcdf_LIBRARY_NAMES:STRING=pnetcdf' '-DPnetcdf_LIBRARY_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-xplpzshld7gf36km7b4zyh362nnwlmj3/lib' '-DTPL_ENABLE_HWLOC:BOOL=ON' '-DHWLOC_INCLUDE_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-u6bab7thtp2bgqzj5vgypnq4zk5dop5k/include' '-DHWLOC_ROOT:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-u6bab7thtp2bgqzj5vgypnq4zk5dop5k' '-DHWLOC_LIBRARY_NAMES:STRING=hwloc' '-DHWLOC_LIBRARY_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-u6bab7thtp2bgqzj5vgypnq4zk5dop5k/lib' '-DTPL_ENABLE_MPI:BOOL=ON' '-DCMAKE_C_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openmpi-5.0.6-xt727tjroqcyug7dg353v3ff4ssuhl4c/bin/mpicc' '-DCMAKE_CXX_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openmpi-5.0.6-xt727tjroqcyug7dg353v3ff4ssuhl4c/bin/mpic++' '-DCMAKE_Fortran_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openmpi-5.0.6-xt727tjroqcyug7dg353v3ff4ssuhl4c/bin/mpif90' '-DMPI_BASE_DIR:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openmpi-5.0.6-xt727tjroqcyug7dg353v3ff4ssuhl4c' '-DTPL_ENABLE_ParMETIS:BOOL=ON' '-DParMETIS_LIBRARY_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parmetis-4.0.3-t7i2xnfujlahvdwkfucaqh72zkefgnls/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-wqqiz535pu7ycvx25me7sxmsb53wy7bl/lib' '-DParMETIS_LIBRARY_NAMES:STRING=parmetis;metis' '-DTPL_ParMETIS_INCLUDE_DIRS:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parmetis-4.0.3-t7i2xnfujlahvdwkfucaqh72zkefgnls/include;/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-wqqiz535pu7ycvx25me7sxmsb53wy7bl/include' '-DTPL_Netcdf_Enables_Netcdf4:BOOL=ON' '-DTPL_Netcdf_PARALLEL:BOOL=ON' '-DPNetCDF_ROOT:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-xplpzshld7gf36km7b4zyh362nnwlmj3' '-DTPL_ENABLE_Cholmod:BOOL=OFF' '-DTeuchos_ENABLE_COMPLEX:BOOL=OFF' '-DTeuchos_ENABLE_FLOAT:BOOL=OFF' '-DKokkos_ARCH_BDW:BOOL=OFF' '-DKokkos_ARCH_HSW:BOOL=OFF' '-DTpetra_INST_OPENMP:BOOL=OFF' '-DTpetra_INST_DOUBLE:BOOL=ON' '-DTpetra_INST_COMPLEX_DOUBLE:BOOL=OFF' '-DTpetra_INST_COMPLEX_FLOAT:BOOL=OFF' '-DTpetra_INST_FLOAT:BOOL=OFF' '-DTpetra_INST_SERIAL:BOOL=ON' '-DTpetra_INST_INT_INT:BOOL=ON' '-DTpetra_INST_INT_LONG:BOOL=OFF' '-DTpetra_INST_INT_LONG_LONG:BOOL=OFF' '-DKokkos_ARCH_SKX:BOOL=ON' '-DKokkos_ENABLE_CUDA:BOOL=OFF' '-DKokkos_ENABLE_OPENMP:BOOL=OFF' '-DCMAKE_INSTALL_NAME_DIR:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-j4dpkhchqpwzla4gck6a3bmbwr5i35mn/lib' '/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-j4dpkhchqpwzla4gck6a3bmbwr5i35mn/spack-src'

1 error found in build log:
     129    
     130    Disabling forward required packages and optional intra-package supp
            ort that have a dependency on disabled packages Trilinos_ENABLE_<TR
            IBITS_PACKAGE>=OFF (or TPL_ENABLE_<TRIBITS_EXTERNAL_PACKAGE>=OFF) .
            ..
     131    
     132    -- Setting ShyLU_NodeTacho_ENABLE_CUDA=OFF because ShyLU_NodeTacho 
            has an optional library dependence on disabled package CUDA
     133    -- Setting Trilinos_ENABLE_TeuchosNumerics=OFF because TeuchosNumer
            ics has a required library dependence on disabled package LAPACK
     134    -- Setting KokkosKernels_ENABLE_LAPACK=OFF because KokkosKernels ha
            s an optional library dependence on disabled package LAPACK
  >> 135    CMake Error at cmake/tribits/core/package_arch/TribitsAdjustPackage
            Enables.cmake:1025 (message):
     136       ***
     137       *** ERROR: Setting Trilinos_ENABLE_Epetra=OFF which was 'ON' bec
            ause Epetra has a required library dependence on disabled package L
            APACK!
     138       ***
     139    
     140    Call Stack (most recent call first):
     141      cmake/tribits/core/package_arch/TribitsAdjustPackageEnables.cmake
            :1002 (tribits_private_print_disable)

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-j4dpkhchqpwzla4gck6a3bmbwr5i35mn/spack-build-out.txt

==> Installing py-packaging-24.2-k37pza35x3i6nu3sz6dlwxsr3weig436 [83/91]
==> No binary for py-packaging-24.2-k37pza35x3i6nu3sz6dlwxsr3weig436 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-k37pza35x3i6nu3sz6dlwxsr3weig436
  Stage: 0.36s.  Install: 0.50s.  Post-install: 0.02s.  Total: 0.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-packaging-24.2-k37pza35x3i6nu3sz6dlwxsr3weig436
==> Installing py-pyproject-metadata-0.7.1-euksmt2mu7h6l42wpsecue4fducg2fdk [84/91]
==> No binary for py-pyproject-metadata-0.7.1-euksmt2mu7h6l42wpsecue4fducg2fdk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-euksmt2mu7h6l42wpsecue4fducg2fdk
  Stage: 0.39s.  Install: 0.59s.  Post-install: 0.02s.  Total: 1.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-pyproject-metadata-0.7.1-euksmt2mu7h6l42wpsecue4fducg2fdk
==> Installing py-meson-python-0.16.0-z5wy4tp3un4fe65cbvax6gpvlafsa6cg [85/91]
==> No binary for py-meson-python-0.16.0-z5wy4tp3un4fe65cbvax6gpvlafsa6cg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-z5wy4tp3un4fe65cbvax6gpvlafsa6cg
  Stage: 0.56s.  Install: 0.92s.  Post-install: 0.02s.  Total: 1.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-meson-python-0.16.0-z5wy4tp3un4fe65cbvax6gpvlafsa6cg
==> Installing py-numpy-2.2.3-23eq47yrz4qzlohn5gs2dsiq73wkignf [86/91]
==> No binary for py-numpy-2.2.3-23eq47yrz4qzlohn5gs2dsiq73wkignf found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-2.2.3.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.3-23eq47yrz4qzlohn5gs2dsiq73wkignf
  Stage: 3.69s.  Install: 49.15s.  Post-install: 0.25s.  Total: 53.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-numpy-2.2.3-23eq47yrz4qzlohn5gs2dsiq73wkignf
==> Installing nlopt-2.9.1-n7urdjehc5sfk6l33fkhlp3dov2tdxdi [87/91]
==> No binary for nlopt-2.9.1-n7urdjehc5sfk6l33fkhlp3dov2tdxdi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-n7urdjehc5sfk6l33fkhlp3dov2tdxdi
  Stage: 0.91s.  Cmake: 1.52s.  Build: 5.88s.  Install: 0.05s.  Post-install: 0.03s.  Total: 8.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nlopt-2.9.1-n7urdjehc5sfk6l33fkhlp3dov2tdxdi
==> Error: morphormtests-main-glok5mf6m2jjn5hos6n74zeatktujhgt: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view
+ return 1
+ '[' 1 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"MF Build","message":"Failed","color":"red"}'
+ ENG_BUILD_DIR=/projects/NT_Morph/engine/build
+ echo ''

+ echo 'Test location is /projects/NT_Morph/engine/build'
Test location is /projects/NT_Morph/engine/build
+ echo ''

+ ctest --test-dir /projects/NT_Morph/engine/build
Internal ctest changing into directory: /projects/NT_Morph/engine/build
Failed to change working directory to "/projects/NT_Morph/engine/build" : No such file or directory
+ '[' 1 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"MFEng Tests","message":"Failed","color":"red"}'
+ MFMORPH_BUILD_DIR=/projects/NT_Morph/morphormtests/build
+ echo ''

+ echo 'Test location is /projects/NT_Morph/morphormtests/build'
Test location is /projects/NT_Morph/morphormtests/build
+ echo ''

+ ctest --test-dir /projects/NT_Morph/morphormtests/build
Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
+ '[' 1 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"MFMorp Tests","message":"Failed","color":"red"}'
+ cp /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/MFEngine_tests.md
cp: cannot stat '/projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log': No such file or directory
+ cp /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/MFMorphorm_tests.md
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
+ echo 'Building CUDA Plato!'
Building CUDA Plato!
+ cd /projects/NT_Morph
+ spack clean -m
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper clean -m
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' clean '!=' clean ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=clean
+ shift
+ case $_sp_subcommand in
+ command spack clean -m
==> Removing cached information on repositories
+ return 0
+ spack rm -a
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper rm -a
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' rm '!=' rm ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=rm
+ shift
+ case $_sp_subcommand in
+ command spack rm -a
+ return 0
+ cd moris
+ rm -rf 'build*'
+ cd morphormtests
+ rm -rf 'build*'
+ cd engine
+ rm -rf 'build*'
+ cd analyze
+ rm -rf 'build*'
+ spack rm morphormtests@main+hex '^platoanalyze@develop~cuda~amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+analyze_tests~xtk' '^openblas' '^netlib-lapack'
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper rm morphormtests@main+hex '^platoanalyze@develop~cuda~amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+analyze_tests~xtk' '^openblas' '^netlib-lapack'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' rm '!=' rm ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=rm
+ shift
+ case $_sp_subcommand in
+ command spack rm morphormtests@main+hex '^platoanalyze@develop~cuda~amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+analyze_tests~xtk' '^openblas' '^netlib-lapack'
==> Error: Cannot remove 'morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk' from 'specs' definition in /projects/NT_Morph/spack.yaml, no spec matches
+ return 1
+ spack add morphormtests@main+cuda+hex '^platoanalyze@develop+cuda+amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk+cuda' '^openblas' '^netlib-lapack' '^cuda@11.6' '^trilinos+exodus+chaco+intrepid+shards~mumps+cuda+wrapper' gotype=int
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper add morphormtests@main+cuda+hex '^platoanalyze@develop+cuda+amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk+cuda' '^openblas' '^netlib-lapack' '^cuda@11.6' '^trilinos+exodus+chaco+intrepid+shards~mumps+cuda+wrapper' gotype=int
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' add '!=' add ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=add
+ shift
+ case $_sp_subcommand in
+ command spack add morphormtests@main+cuda+hex '^platoanalyze@develop+cuda+amgx+mpmd+python+geometry+esp+enginemesh+tacho+tpetra+hex' '^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk+cuda' '^openblas' '^netlib-lapack' '^cuda@11.6' '^trilinos+exodus+chaco+intrepid+shards~mumps+cuda+wrapper' gotype=int
==> Adding morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
+ return 0
+ spack config add 'packages:all:variants:cuda_arch=86 build_type=RelWithDebInfo'
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper config add 'packages:all:variants:cuda_arch=86 build_type=RelWithDebInfo'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' config '!=' config ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=config
+ shift
+ case $_sp_subcommand in
+ command spack config add 'packages:all:variants:cuda_arch=86 build_type=RelWithDebInfo'
+ return 0
+ spack compiler find
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper compiler find
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' compiler '!=' compiler ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=compiler
+ shift
+ case $_sp_subcommand in
+ command spack compiler find
==> Added 3 new compilers to /projects/NT_Morph/spack.yaml
    gcc@12.3.0
    gcc@11.4.0
    clang@15.0.7
==> Compilers are defined in the following files:
    /projects/NT_Morph/spack.yaml
+ return 0
+ spack compiler rm gcc@12.3.0
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper compiler rm gcc@12.3.0
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' compiler '!=' compiler ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=compiler
+ shift
+ case $_sp_subcommand in
+ command spack compiler rm gcc@12.3.0
==> gcc@12.3.0 has been removed
+ return 0
+ spack compiler rm gcc@13.2.0
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper compiler rm gcc@13.2.0
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' compiler '!=' compiler ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=compiler
+ shift
+ case $_sp_subcommand in
+ command spack compiler rm gcc@13.2.0
==> Error: No compilers match spec gcc@13.2.0
+ return 1
+ spack compiler rm clang@15.0.7
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper compiler rm clang@15.0.7
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' compiler '!=' compiler ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=compiler
+ shift
+ case $_sp_subcommand in
+ command spack compiler rm clang@15.0.7
==> clang@15.0.7 has been removed
+ return 0
+ spack concretize -f -U
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper concretize -f -U
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' concretize '!=' concretize ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=concretize
+ shift
+ case $_sp_subcommand in
+ command spack concretize -f -U
==> Concretized 1 spec:
 -   rg52ejk  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   whoyrt3      ^cmake@3.31.5%gcc@11.4.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   ngjueoe          ^curl@8.11.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   4u43qgd              ^nghttp2@1.64.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vjtqal6                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hmzd4nl              ^openssl@3.4.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   krtd5cp                  ^ca-certificates-mozilla@2024-12-31%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   s26dkmm          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   2l6hrlj          ^zlib-ng@2.2.3%gcc@11.4.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jnillmj      ^cuda@11.6.2%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   u2tk3qv          ^libxml2@2.13.5%gcc@11.4.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   j2vsn6v              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   7xvle3q              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   3yhkhlr      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   dpd7mez          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   t3xtxkp              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   yet2ymv              ^expat@2.6.4%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   72hbf7v                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   534wbxr                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kp7kv5k              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6t6bp2r              ^gettext@0.23.1%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kh6jv6d                  ^tar@1.35%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   7dyscyk                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   gg5w25e              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ocvo6eb              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   kidhhqe              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   fg5w224              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yyccdcy              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sn26j4v      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  tjzktbr      ^glibc@2.39%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kgguczj      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   mp57oqq      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   mjx4zdc          ^openmpi@5.0.6%gcc@11.4.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   5ww3i6q              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vlblkle                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   d6s3dfo                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   35ebe76              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6gd3vwj              ^hwloc@2.11.1%gcc@11.4.0~cairo+cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   zpovht6                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   z4d33eg                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sej5cfr              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zvh3sbd              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rmnlc3a                  ^findutils@4.10.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   uczqxlr              ^numactl@2.0.18%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sapu3j2              ^openssh@9.9p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6g74jff                  ^krb5@1.21.3%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   y4gloh4                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wmqmqve                  ^libedit@3.1-20240808%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wb33apr              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   2lnhu2b                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   f7s7l74              ^pmix@5.0.5%gcc@11.4.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   aioutse          ^pkgconf@2.3.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   747jygm      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sktotcp      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   fuc4kyg          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu24.04-cascadelake
 -   kuxb4de          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   efmfngh          ^netlib-lapack@3.12.1%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake
 -   64ymxka          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   nfonvyw              ^cgns@4.5.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   nd6epy4              ^kokkos-nvcc-wrapper@4.5.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   mf3bat3              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vsjbqz2              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   yurzuxp              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   hw7ta5z                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   is7oqzs                      ^lz4@1.10.0%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   ztetat4                      ^snappy@1.2.1%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   r67hdvb                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   u5yzw2a                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   kt2cfyl              ^openblas@0.3.29%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   h5cuq2r              ^parallel-netcdf@1.14.0%gcc@11.4.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cqbzxev              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   h5uqsp2              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   25e3p3s      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   tv4ateh          ^boost@1.87.0%gcc@11.4.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   bbigdgh          ^googletest@1.15.2%gcc@11.4.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   uy57q3p          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   xcna6ih              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   it2h2hf          ^jsoncpp@1.9.6%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   y4gn36g          ^nlopt@2.9.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   fbr7hkq              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   2zqpbse              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   l5p46qn                  ^pcre2@10.44%gcc@11.4.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   a2hdqxk          ^py-numpy@2.2.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   hlm5kow              ^py-cython@3.0.11%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   ggyw6cp                  ^py-setuptools@75.8.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   5ynkua7              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   nhhwzne                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   fe6qzqz                      ^ninja@1.12.1%gcc@11.4.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   yzxoham                          ^re2c@3.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jp2vllt                  ^py-packaging@24.2%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   q4lfndt                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   bwmzbxb                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   u5zhgmz              ^py-pip@24.3.1%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   v6tb27c              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

+ return 0
+ spack install
+ : this is a shell function from: /projects/NT_Morph/spack/share/spack/setup-env.sh
+ : the real spack script is here: /projects/NT_Morph/spack/bin/spack
+ _spack_shell_wrapper install
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_LIBRARY_PATH-}" ]; then export SPACK_DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ for var in DYLD_LIBRARY_PATH DYLD_FALLBACK_LIBRARY_PATH
+ eval 'if [ -n "${DYLD_FALLBACK_LIBRARY_PATH-}" ]; then export SPACK_DYLD_FALLBACK_LIBRARY_PATH=${DYLD_FALLBACK_LIBRARY_PATH}; fi'
++ '[' -n '' ']'
+ '[' -n '' ']'
+ _sp_flags=
+ '[' '!' -z x ']'
+ '[' install '!=' install ']'
+ '[' -n '' ']'
+ '[' '' '!=' '' ']'
+ _sp_subcommand=
+ '[' '!' -z x ']'
+ _sp_subcommand=install
+ shift
+ case $_sp_subcommand in
+ command spack install
[+] /usr (external glibc-2.39-tjzktbrv7ifygiroajpzl2scvhjzg3iz)
==> Installing gcc-runtime-11.4.0-sn26j4vn5k6zl5ztwwaihxq4eoyjz52j [2/94]
==> No binary for gcc-runtime-11.4.0-sn26j4vn5k6zl5ztwwaihxq4eoyjz52j found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-sn26j4vn5k6zl5ztwwaihxq4eoyjz52j
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.03s.  Total: 0.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-sn26j4vn5k6zl5ztwwaihxq4eoyjz52j
==> Installing boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2 [3/94]
==> No binary for boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2
  Stage: 15.30s.  Install: 1m 2.31s.  Post-install: 2.09s.  Total: 1m 19.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2
==> Installing ca-certificates-mozilla-2024-12-31-krtd5cpojhp4jhvuk3v26bggor6ymbxx [4/94]
==> No binary for ca-certificates-mozilla-2024-12-31-krtd5cpojhp4jhvuk3v26bggor6ymbxx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a3/a3f328c21e39ddd1f2be1cea43ac0dec819eaa20a90425d7da901a11531b3aa5
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2024-12-31-krtd5cpojhp4jhvuk3v26bggor6ymbxx
  Stage: 0.00s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2024-12-31-krtd5cpojhp4jhvuk3v26bggor6ymbxx
==> Installing gmake-4.4.1-kgguczjew7zwqceth4bczqua4tgb3i3k [5/94]
==> No binary for gmake-4.4.1-kgguczjew7zwqceth4bczqua4tgb3i3k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-kgguczjew7zwqceth4bczqua4tgb3i3k
  Stage: 0.05s.  Install: 8.46s.  Post-install: 0.01s.  Total: 8.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-kgguczjew7zwqceth4bczqua4tgb3i3k
==> Installing xz-5.4.6-7xvle3qnak53kewvd6rffcg5qxio5pfs [6/94]
==> No binary for xz-5.4.6-7xvle3qnak53kewvd6rffcg5qxio5pfs found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-7xvle3qnak53kewvd6rffcg5qxio5pfs
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 4.49s.  Build: 2.54s.  Install: 0.77s.  Post-install: 0.04s.  Total: 8.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/xz-5.4.6-7xvle3qnak53kewvd6rffcg5qxio5pfs
==> Installing berkeley-db-18.1.40-2lnhu2bbiopbco6ylspziyczojuuukjt [7/94]
==> No binary for berkeley-db-18.1.40-2lnhu2bbiopbco6ylspziyczojuuukjt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-2lnhu2bbiopbco6ylspziyczojuuukjt
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 7.60s.  Build: 5.13s.  Install: 0.23s.  Post-install: 0.02s.  Total: 13.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-2lnhu2bbiopbco6ylspziyczojuuukjt
==> Installing numdiff-5.9.0-747jygmbhhbaxwvuilcyob2d3wjyjhwm [8/94]
==> No binary for numdiff-5.9.0-747jygmbhhbaxwvuilcyob2d3wjyjhwm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-747jygmbhhbaxwvuilcyob2d3wjyjhwm
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.44s.  Build: 0.13s.  Install: 0.27s.  Post-install: 0.01s.  Total: 2.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-747jygmbhhbaxwvuilcyob2d3wjyjhwm
==> Installing libffi-3.4.6-gg5w25ebphaovrzypnpjilqapvad3sw5 [9/94]
==> No binary for libffi-3.4.6-gg5w25ebphaovrzypnpjilqapvad3sw5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-gg5w25ebphaovrzypnpjilqapvad3sw5
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.59s.  Build: 0.88s.  Install: 0.16s.  Post-install: 0.01s.  Total: 3.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libffi-3.4.6-gg5w25ebphaovrzypnpjilqapvad3sw5
==> Installing libsigsegv-2.14-d6s3dfojavsv3rs7ypndqvp32gsj2gdx [10/94]
==> No binary for libsigsegv-2.14-d6s3dfojavsv3rs7ypndqvp32gsj2gdx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-d6s3dfojavsv3rs7ypndqvp32gsj2gdx
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.50s.  Build: 0.44s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-d6s3dfojavsv3rs7ypndqvp32gsj2gdx
==> Installing zlib-1.3.1-h5uqsp2s6fxiy3b6w7lebkuwyqdsyogm [11/94]
==> No binary for zlib-1.3.1-h5uqsp2s6fxiy3b6w7lebkuwyqdsyogm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-h5uqsp2s6fxiy3b6w7lebkuwyqdsyogm
  Stage: 0.03s.  Edit: 0.24s.  Build: 0.42s.  Install: 0.09s.  Post-install: 0.01s.  Total: 0.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1-h5uqsp2s6fxiy3b6w7lebkuwyqdsyogm
==> Installing pkgconf-2.3.0-aioutseyoos4l474v3hjtsrt5b6zr5tc [12/94]
==> No binary for pkgconf-2.3.0-aioutseyoos4l474v3hjtsrt5b6zr5tc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-aioutseyoos4l474v3hjtsrt5b6zr5tc
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 1.61s.  Build: 0.81s.  Install: 0.14s.  Post-install: 0.01s.  Total: 2.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pkgconf-2.3.0-aioutseyoos4l474v3hjtsrt5b6zr5tc
==> Installing libiconv-1.17-j2vsn6vd2bvz4ozykgu4mfyozokxhvvz [13/94]
==> No binary for libiconv-1.17-j2vsn6vd2bvz4ozykgu4mfyozokxhvvz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-j2vsn6vd2bvz4ozykgu4mfyozokxhvvz
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.85s.  Build: 6.66s.  Install: 0.38s.  Post-install: 0.03s.  Total: 15.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libiconv-1.17-j2vsn6vd2bvz4ozykgu4mfyozokxhvvz
==> Installing lz4-1.10.0-is7oqzsx3oqc3s57mv6dfmre2ed7dsaa [14/94]
==> No binary for lz4-1.10.0-is7oqzsx3oqc3s57mv6dfmre2ed7dsaa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-is7oqzsx3oqc3s57mv6dfmre2ed7dsaa
  Stage: 0.01s.  Edit: 0.00s.  Build: 5.83s.  Install: 0.06s.  Post-install: 0.01s.  Total: 5.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/lz4-1.10.0-is7oqzsx3oqc3s57mv6dfmre2ed7dsaa
==> Installing zstd-1.5.6-u5yzw2aktrsqplsvy53baqpptjyefedq [15/94]
==> No binary for zstd-1.5.6-u5yzw2aktrsqplsvy53baqpptjyefedq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-u5yzw2aktrsqplsvy53baqpptjyefedq
  Stage: 0.05s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.44s.  Post-install: 0.01s.  Total: 12.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zstd-1.5.6-u5yzw2aktrsqplsvy53baqpptjyefedq
==> Installing util-macros-1.20.1-z4d33egykdz5eqkykabavbifqig7qt3z [16/94]
==> No binary for util-macros-1.20.1-z4d33egykdz5eqkykabavbifqig7qt3z found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-z4d33egykdz5eqkykabavbifqig7qt3z
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-z4d33egykdz5eqkykabavbifqig7qt3z
==> Installing openblas-0.3.29-kt2cfylumqsbpkq4nv4n5jglknyvvhwu [17/94]
==> No binary for openblas-0.3.29-kt2cfylumqsbpkq4nv4n5jglknyvvhwu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-kt2cfylumqsbpkq4nv4n5jglknyvvhwu
  Stage: 0.71s.  Edit: 0.00s.  Build: 3m 32.90s.  Install: 1.31s.  Post-install: 0.10s.  Total: 3m 35.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-0.3.29-kt2cfylumqsbpkq4nv4n5jglknyvvhwu
==> Installing libmd-1.0.4-534wbxrnoclqvj5d2w3bsgt3wrp74j6g [18/94]
==> No binary for libmd-1.0.4-534wbxrnoclqvj5d2w3bsgt3wrp74j6g found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-534wbxrnoclqvj5d2w3bsgt3wrp74j6g
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.05s.  Build: 0.50s.  Install: 0.12s.  Post-install: 0.01s.  Total: 2.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libmd-1.0.4-534wbxrnoclqvj5d2w3bsgt3wrp74j6g
==> Installing pcre2-10.44-l5p46qn43jy52ofyqvn3jmu3hu4nt4wt [19/94]
==> No binary for pcre2-10.44-l5p46qn43jy52ofyqvn3jmu3hu4nt4wt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-l5p46qn43jy52ofyqvn3jmu3hu4nt4wt
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 2.24s.  Build: 11.22s.  Install: 0.38s.  Post-install: 0.04s.  Total: 14.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pcre2-10.44-l5p46qn43jy52ofyqvn3jmu3hu4nt4wt
==> Installing zlib-ng-2.2.3-2l6hrljomjh3yoj2l5n3sdmou7o4eveg [20/94]
==> No binary for zlib-ng-2.2.3-2l6hrljomjh3yoj2l5n3sdmou7o4eveg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-2l6hrljomjh3yoj2l5n3sdmou7o4eveg
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 2.01s.  Build: 0.87s.  Install: 0.07s.  Post-install: 0.01s.  Total: 3.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.3-2l6hrljomjh3yoj2l5n3sdmou7o4eveg
==> Installing util-linux-uuid-2.40.2-yyccdcyva57izsjmonbfkty3ksvnt7by [21/94]
==> No binary for util-linux-uuid-2.40.2-yyccdcyva57izsjmonbfkty3ksvnt7by found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-yyccdcyva57izsjmonbfkty3ksvnt7by
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 9.68s.  Build: 0.54s.  Install: 0.27s.  Post-install: 0.03s.  Total: 10.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-yyccdcyva57izsjmonbfkty3ksvnt7by
==> Installing ncurses-6.5-s26dkmmfqkmnaslvnuzp2qjwricpfhzj [22/94]
==> No binary for ncurses-6.5-s26dkmmfqkmnaslvnuzp2qjwricpfhzj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-s26dkmmfqkmnaslvnuzp2qjwricpfhzj
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 19.37s.  Build: 13.12s.  Install: 3.67s.  Post-install: 0.35s.  Total: 36.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ncurses-6.5-s26dkmmfqkmnaslvnuzp2qjwricpfhzj
==> Installing diffutils-3.10-vjtqal6344tjjzhtqndotkxs6zzw473z [23/94]
==> No binary for diffutils-3.10-vjtqal6344tjjzhtqndotkxs6zzw473z found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-vjtqal6344tjjzhtqndotkxs6zzw473z
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 17.41s.  Build: 1.34s.  Install: 0.35s.  Post-install: 0.02s.  Total: 19.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/diffutils-3.10-vjtqal6344tjjzhtqndotkxs6zzw473z
==> Installing libpciaccess-0.17-zpovht6vax7wvzfauvo7e66tjenjtghr [24/94]
==> No binary for libpciaccess-0.17-zpovht6vax7wvzfauvo7e66tjenjtghr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-zpovht6vax7wvzfauvo7e66tjenjtghr
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.53s.  Build: 0.66s.  Install: 0.12s.  Post-install: 0.01s.  Total: 3.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-zpovht6vax7wvzfauvo7e66tjenjtghr
==> Installing libbsd-0.12.2-72hbf7vapdwbsjcxp2udtqvgnrhsfmlf [25/94]
==> No binary for libbsd-0.12.2-72hbf7vapdwbsjcxp2udtqvgnrhsfmlf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-72hbf7vapdwbsjcxp2udtqvgnrhsfmlf
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 3.75s.  Build: 1.01s.  Install: 0.19s.  Post-install: 0.04s.  Total: 5.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-72hbf7vapdwbsjcxp2udtqvgnrhsfmlf
==> Installing swig-4.1.1-2zqpbse7dxwmgdtif7v4e2d7evr66f66 [26/94]
==> No binary for swig-4.1.1-2zqpbse7dxwmgdtif7v4e2d7evr66f66 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-2zqpbse7dxwmgdtif7v4e2d7evr66f66
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 3.69s.  Build: 3.93s.  Install: 1.86s.  Post-install: 0.11s.  Total: 9.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/swig-4.1.1-2zqpbse7dxwmgdtif7v4e2d7evr66f66
==> Installing libxml2-2.13.5-u2tk3qvht4pmgwjgjwe4tqyvqozrqwyw [27/94]
==> No binary for libxml2-2.13.5-u2tk3qvht4pmgwjgjwe4tqyvqozrqwyw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-u2tk3qvht4pmgwjgjwe4tqyvqozrqwyw/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-u2tk3qvht4pmgwjgjwe4tqyvqozrqwyw/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-u2tk3qvht4pmgwjgjwe4tqyvqozrqwyw
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 2.28s.  Build: 4.72s.  Install: 0.18s.  Post-install: 0.03s.  Total: 7.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxml2-2.13.5-u2tk3qvht4pmgwjgjwe4tqyvqozrqwyw
==> Installing pigz-2.8-7dyscyk2sy6h34lippxsoehgyewj7odr [28/94]
==> No binary for pigz-2.8-7dyscyk2sy6h34lippxsoehgyewj7odr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-7dyscyk2sy6h34lippxsoehgyewj7odr
  Stage: 0.01s.  Edit: 0.00s.  Build: 1.12s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pigz-2.8-7dyscyk2sy6h34lippxsoehgyewj7odr
==> Installing libedit-3.1-20240808-wmqmqvee4rceitjklxym7w2sehuz7th6 [29/94]
==> No binary for libedit-3.1-20240808-wmqmqvee4rceitjklxym7w2sehuz7th6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-wmqmqvee4rceitjklxym7w2sehuz7th6
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 3.11s.  Build: 1.56s.  Install: 0.15s.  Post-install: 0.01s.  Total: 4.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libedit-3.1-20240808-wmqmqvee4rceitjklxym7w2sehuz7th6
==> Installing readline-8.2-kidhhqeggrmovf5oezach34clbdrxqyp [30/94]
==> No binary for readline-8.2-kidhhqeggrmovf5oezach34clbdrxqyp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e0/e06503822c62f7bc0d9f387d4c78c09e0ce56e53872011363c74786c7cd4c053
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/24/24f587ba46b46ed2b1868ccaf9947504feba154bb8faabd4adaea63ef7e6acb0
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/79/79572eeaeb82afdc6869d7ad4cba9d4f519b1218070e17fa90bbecd49bd525ac
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/62/622ba387dae5c185afb4b9b20634804e5f6c1c6e5e87ebee7c35a8f065114c99
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c7b45ff8c0d24d81482e6e0677e81563d13c74241f7b86c4de00d239bc81f5a1
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/59/5911a5b980d7900aabdbee483f86dab7056851e6400efb002776a0a4a1bab6f6
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a1/a177edc9d8c9f82e8c19d0630ab351f3fd1b201d655a1ddb5d51c4cee197b26a
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3d/3d9885e692e1998523fd5c61f558cecd2aafd67a07bd3bfe1d7ad5a31777a116
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/75/758e2ec65a0c214cfe6161f5cde3c5af4377c67d820ea01d13de3ca165f67b4c
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e0/e0013d907f3a9e6482cc0934de1bd82ee3c3c4fd07a9646aa9899af237544dd7
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/6c/6c8adf8ed4a2ca629f7fd11301ed6293a6248c9da0c674f86217df715efccbd3
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1e/1ea434957d6ec3a7b61763f1f3552dad0ebdd6754d65888b5cd6d80db3a788a8
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-002
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-003
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-004
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-005
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-006
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-007
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-008
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-009
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-010
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-011
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-012
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-013
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-kidhhqeggrmovf5oezach34clbdrxqyp
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 3.30s.  Build: 1.04s.  Install: 0.09s.  Post-install: 0.02s.  Total: 4.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/readline-8.2-kidhhqeggrmovf5oezach34clbdrxqyp
==> Installing nghttp2-1.64.0-4u43qgdq7qsoepb4mxnxexiug6y4sgtb [31/94]
==> No binary for nghttp2-1.64.0-4u43qgdq7qsoepb4mxnxexiug6y4sgtb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-4u43qgdq7qsoepb4mxnxexiug6y4sgtb
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 5.84s.  Build: 2.45s.  Install: 0.18s.  Post-install: 0.01s.  Total: 8.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nghttp2-1.64.0-4u43qgdq7qsoepb4mxnxexiug6y4sgtb
==> Installing bzip2-1.0.8-t3xtxkp3eyof72zw63lnakfulslmwboy [32/94]
==> No binary for bzip2-1.0.8-t3xtxkp3eyof72zw63lnakfulslmwboy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-t3xtxkp3eyof72zw63lnakfulslmwboy
  Stage: 0.03s.  Install: 1.59s.  Post-install: 0.01s.  Total: 1.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-t3xtxkp3eyof72zw63lnakfulslmwboy
==> Installing m4-1.4.19-vlblklewkfcasbree3pvicehacmdq4vy [33/94]
==> No binary for m4-1.4.19-vlblklewkfcasbree3pvicehacmdq4vy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-vlblklewkfcasbree3pvicehacmdq4vy
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 21.02s.  Build: 2.91s.  Install: 0.39s.  Post-install: 0.02s.  Total: 24.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/m4-1.4.19-vlblklewkfcasbree3pvicehacmdq4vy
==> Installing expat-2.6.4-yet2ymv5e7t7o25jc4dpuqfoskzdv2ej [34/94]
==> No binary for expat-2.6.4-yet2ymv5e7t7o25jc4dpuqfoskzdv2ej found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-yet2ymv5e7t7o25jc4dpuqfoskzdv2ej
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 2.80s.  Build: 3.61s.  Install: 0.17s.  Post-install: 0.01s.  Total: 6.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/expat-2.6.4-yet2ymv5e7t7o25jc4dpuqfoskzdv2ej
==> Installing cuda-11.6.2-jnillmj4kyjtam5yjatp3elarxui4iqj [35/94]
==> No binary for cuda-11.6.2-jnillmj4kyjtam5yjatp3elarxui4iqj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/99/99b7a73dcc52a52cef4c1fceb4a60c3015ac9b6404082c1677d9efdaba1d4593
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.6.2-jnillmj4kyjtam5yjatp3elarxui4iqj
  Stage: 7m 35.13s.  Install: 1m 11.04s.  Post-install: 6.19s.  Total: 8m 52.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-jnillmj4kyjtam5yjatp3elarxui4iqj
==> Installing gdbm-1.23-kp7kv5krpatuwrrd5lf7cauajv27yalx [36/94]
==> No binary for gdbm-1.23-kp7kv5krpatuwrrd5lf7cauajv27yalx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-kp7kv5krpatuwrrd5lf7cauajv27yalx
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 4.15s.  Build: 1.93s.  Install: 0.38s.  Post-install: 0.02s.  Total: 6.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gdbm-1.23-kp7kv5krpatuwrrd5lf7cauajv27yalx
==> Installing sqlite-3.46.0-fg5w22454t3oqmqq6nxakcc5ej7og7dl [37/94]
==> No binary for sqlite-3.46.0-fg5w22454t3oqmqq6nxakcc5ej7og7dl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-fg5w22454t3oqmqq6nxakcc5ej7og7dl
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 9.22s.  Build: 1m 1.40s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1m 10.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-fg5w22454t3oqmqq6nxakcc5ej7og7dl
==> Installing tar-1.35-kh6jv6dom2csmvlwnmxt4xetrgjhqyty [38/94]
==> No binary for tar-1.35-kh6jv6dom2csmvlwnmxt4xetrgjhqyty found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-kh6jv6dom2csmvlwnmxt4xetrgjhqyty
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 20.65s.  Build: 2.13s.  Install: 0.30s.  Post-install: 0.01s.  Total: 23.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tar-1.35-kh6jv6dom2csmvlwnmxt4xetrgjhqyty
==> Installing bison-3.8.2-y4gloh4tdfk76xuhqk2hxopybttzldwa [39/94]
==> No binary for bison-3.8.2-y4gloh4tdfk76xuhqk2hxopybttzldwa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-y4gloh4tdfk76xuhqk2hxopybttzldwa
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 16.67s.  Build: 1.53s.  Install: 0.63s.  Post-install: 0.05s.  Total: 19.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bison-3.8.2-y4gloh4tdfk76xuhqk2hxopybttzldwa
==> Installing hwloc-2.11.1-6gd3vwjypmwftfybeyojajzvkvitabdu [40/94]
==> No binary for hwloc-2.11.1-6gd3vwjypmwftfybeyojajzvkvitabdu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-6gd3vwjypmwftfybeyojajzvkvitabdu
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.56s.  Build: 5.51s.  Install: 0.46s.  Post-install: 0.08s.  Total: 13.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-6gd3vwjypmwftfybeyojajzvkvitabdu
==> Installing kokkos-nvcc-wrapper-4.5.01-nd6epy4fiflglpyd35hro5qz3ezrpx7l [41/94]
==> No binary for kokkos-nvcc-wrapper-4.5.01-nd6epy4fiflglpyd35hro5qz3ezrpx7l found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.5.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.5.01-nd6epy4fiflglpyd35hro5qz3ezrpx7l
  Stage: 12.19s.  Install: 0.00s.  Post-install: 0.01s.  Total: 12.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.5.01-nd6epy4fiflglpyd35hro5qz3ezrpx7l
==> Installing perl-5.40.0-wb33aprhnfhmekhewdo5ulh2vbm3iqsx [42/94]
==> No binary for perl-5.40.0-wb33aprhnfhmekhewdo5ulh2vbm3iqsx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-wb33aprhnfhmekhewdo5ulh2vbm3iqsx/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-wb33aprhnfhmekhewdo5ulh2vbm3iqsx/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-wb33aprhnfhmekhewdo5ulh2vbm3iqsx
  Stage: 0.49s.  Configure: 33.29s.  Build: 24.86s.  Install: 15.28s.  Post-install: 0.43s.  Total: 1m 14.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/perl-5.40.0-wb33aprhnfhmekhewdo5ulh2vbm3iqsx
==> Installing gettext-0.23.1-6t6bp2rmcjhxarmu5hjvmctxxzocuhuu [43/94]
==> No binary for gettext-0.23.1-6t6bp2rmcjhxarmu5hjvmctxxzocuhuu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-6t6bp2rmcjhxarmu5hjvmctxxzocuhuu
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 1m 17.18s.  Build: 1m 10.63s.  Install: 7.76s.  Post-install: 0.30s.  Total: 2m 36.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gettext-0.23.1-6t6bp2rmcjhxarmu5hjvmctxxzocuhuu
==> Installing openssl-3.4.0-hmzd4nlwxegihxi3qsttwcp26yb6nzjm [44/94]
==> No binary for openssl-3.4.0-hmzd4nlwxegihxi3qsttwcp26yb6nzjm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-hmzd4nlwxegihxi3qsttwcp26yb6nzjm
  Stage: 0.38s.  Install: 32.60s.  Post-install: 0.05s.  Total: 33.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssl-3.4.0-hmzd4nlwxegihxi3qsttwcp26yb6nzjm
==> Installing libxcrypt-4.4.35-ocvo6ebapl3butrhnbrzspc4dptr2kf6 [45/94]
==> No binary for libxcrypt-4.4.35-ocvo6ebapl3butrhnbrzspc4dptr2kf6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ocvo6ebapl3butrhnbrzspc4dptr2kf6
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 2.97s.  Build: 1.52s.  Install: 0.13s.  Post-install: 0.01s.  Total: 4.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ocvo6ebapl3butrhnbrzspc4dptr2kf6
==> Installing autoconf-2.72-5ww3i6q7jeqksnvtazvfwfiqj2ldng3k [46/94]
==> No binary for autoconf-2.72-5ww3i6q7jeqksnvtazvfwfiqj2ldng3k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-5ww3i6q7jeqksnvtazvfwfiqj2ldng3k
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.13s.  Install: 0.07s.  Post-install: 0.03s.  Total: 1.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/autoconf-2.72-5ww3i6q7jeqksnvtazvfwfiqj2ldng3k
==> Installing findutils-4.10.0-rmnlc3aw5sq6gkhfw6auhl7rewli5xy3 [47/94]
==> No binary for findutils-4.10.0-rmnlc3aw5sq6gkhfw6auhl7rewli5xy3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-rmnlc3aw5sq6gkhfw6auhl7rewli5xy3
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 25.12s.  Build: 2.63s.  Install: 0.79s.  Post-install: 0.03s.  Total: 28.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/findutils-4.10.0-rmnlc3aw5sq6gkhfw6auhl7rewli5xy3
==> Installing libevent-2.1.12-sej5cfrtjv2xdbpo3ygfq2jouwxzi4qd [48/94]
==> No binary for libevent-2.1.12-sej5cfrtjv2xdbpo3ygfq2jouwxzi4qd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-sej5cfrtjv2xdbpo3ygfq2jouwxzi4qd
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 6.19s.  Build: 3.17s.  Install: 0.33s.  Post-install: 0.03s.  Total: 9.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libevent-2.1.12-sej5cfrtjv2xdbpo3ygfq2jouwxzi4qd
==> Installing curl-8.11.1-ngjueoe5ftgrprrpafvb76ptwceimpdh [49/94]
==> No binary for curl-8.11.1-ngjueoe5ftgrprrpafvb76ptwceimpdh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-ngjueoe5ftgrprrpafvb76ptwceimpdh
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 11.01s.  Build: 5.00s.  Install: 0.37s.  Post-install: 0.02s.  Total: 16.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/curl-8.11.1-ngjueoe5ftgrprrpafvb76ptwceimpdh
==> Installing python-3.11.7-dpd7mezuxkosvclasgq66qav7pgp55iv [50/94]
==> No binary for python-3.11.7-dpd7mezuxkosvclasgq66qav7pgp55iv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-dpd7mezuxkosvclasgq66qav7pgp55iv
  Stage: 0.28s.  Configure: 19.30s.  Build: 17.92s.  Install: 4.60s.  Post-install: 1.19s.  Total: 43.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-3.11.7-dpd7mezuxkosvclasgq66qav7pgp55iv
==> Installing automake-1.16.5-35ebe76qk4vjwkuphfnk2z4znwoo767o [51/94]
==> No binary for automake-1.16.5-35ebe76qk4vjwkuphfnk2z4znwoo767o found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-35ebe76qk4vjwkuphfnk2z4znwoo767o
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 1.20s.  Build: 0.22s.  Install: 0.09s.  Post-install: 0.03s.  Total: 1.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/automake-1.16.5-35ebe76qk4vjwkuphfnk2z4znwoo767o
==> Installing libtool-2.4.7-zvh3sbdeuiex7pxltipfk5fyiyenlmu7 [52/94]
==> No binary for libtool-2.4.7-zvh3sbdeuiex7pxltipfk5fyiyenlmu7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-zvh3sbdeuiex7pxltipfk5fyiyenlmu7
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 3.50s.  Build: 0.91s.  Install: 0.23s.  Post-install: 0.02s.  Total: 4.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libtool-2.4.7-zvh3sbdeuiex7pxltipfk5fyiyenlmu7
==> Installing krb5-1.21.3-6g74jff3niizos7ia4fgmux3he2pxnx7 [53/94]
==> No binary for krb5-1.21.3-6g74jff3niizos7ia4fgmux3he2pxnx7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-6g74jff3niizos7ia4fgmux3he2pxnx7
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 7.91s.  Build: 10.24s.  Install: 0.61s.  Post-install: 0.05s.  Total: 19.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/krb5-1.21.3-6g74jff3niizos7ia4fgmux3he2pxnx7
==> Installing pmix-5.0.5-f7s7l74qyxks7jefdxzbvd5znkxpasgw [54/94]
==> No binary for pmix-5.0.5-f7s7l74qyxks7jefdxzbvd5znkxpasgw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-f7s7l74qyxks7jefdxzbvd5znkxpasgw
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 12.39s.  Build: 39.73s.  Install: 1.83s.  Post-install: 0.09s.  Total: 54.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pmix-5.0.5-f7s7l74qyxks7jefdxzbvd5znkxpasgw
==> Installing cmake-3.31.5-whoyrt3x5fdec6ogq7qyspgfjkkwj77g [55/94]
==> No binary for cmake-3.31.5-whoyrt3x5fdec6ogq7qyspgfjkkwj77g found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/66/66fb53a145648be56b46fa9e8ccade3a4d0dfc92e401e52ce76bdad1fea43d27.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.5-whoyrt3x5fdec6ogq7qyspgfjkkwj77g
  Stage: 0.42s.  Bootstrap: 43.12s.  Build: 1m 50.31s.  Install: 2.25s.  Post-install: 1.93s.  Total: 2m 38.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cmake-3.31.5-whoyrt3x5fdec6ogq7qyspgfjkkwj77g
==> Installing python-venv-1.0-fbr7hkqjmoxlb5ghly2bztjklblohged [56/94]
==> No binary for python-venv-1.0-fbr7hkqjmoxlb5ghly2bztjklblohged found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-fbr7hkqjmoxlb5ghly2bztjklblohged
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-venv-1.0-fbr7hkqjmoxlb5ghly2bztjklblohged
==> Installing re2c-3.1-yzxohamderif4hwlxcraw4f5ht5gsk2b [57/94]
==> No binary for re2c-3.1-yzxohamderif4hwlxcraw4f5ht5gsk2b found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-yzxohamderif4hwlxcraw4f5ht5gsk2b
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 2.33s.  Build: 14.34s.  Install: 0.22s.  Post-install: 0.10s.  Total: 17.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/re2c-3.1-yzxohamderif4hwlxcraw4f5ht5gsk2b
==> Installing esp-121Lin-3yhkhlrpm6xmu6z5jajan2y7fm4jcz4r [58/94]
==> No binary for esp-121Lin-3yhkhlrpm6xmu6z5jajan2y7fm4jcz4r found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-3yhkhlrpm6xmu6z5jajan2y7fm4jcz4r
  Stage: 6.61s.  Install: 0.33s.  Post-install: 0.85s.  Total: 7.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-3yhkhlrpm6xmu6z5jajan2y7fm4jcz4r
==> Installing numactl-2.0.18-uczqxlro7cqfv3aaxpqof7hslftumf6g [59/94]
==> No binary for numactl-2.0.18-uczqxlro7cqfv3aaxpqof7hslftumf6g found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-uczqxlro7cqfv3aaxpqof7hslftumf6g
  Stage: 0.01s.  Autoreconf: 3.24s.  Configure: 1.57s.  Build: 1.18s.  Install: 0.18s.  Post-install: 0.02s.  Total: 6.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numactl-2.0.18-uczqxlro7cqfv3aaxpqof7hslftumf6g
==> Installing openssh-9.9p1-sapu3j2xzlk7wdqskkwde5nmtpku7ajj [60/94]
==> No binary for openssh-9.9p1-sapu3j2xzlk7wdqskkwde5nmtpku7ajj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-sapu3j2xzlk7wdqskkwde5nmtpku7ajj
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 20.57s.  Build: 3.00s.  Install: 0.19s.  Post-install: 0.03s.  Total: 23.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssh-9.9p1-sapu3j2xzlk7wdqskkwde5nmtpku7ajj
==> Installing arborx-v1.1-kuxb4de26oinhbovki4lyeilcchyl54l [61/94]
==> No binary for arborx-v1.1-kuxb4de26oinhbovki4lyeilcchyl54l found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-kuxb4de26oinhbovki4lyeilcchyl54l
  Stage: 0.01s.  Cmake: 0.13s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/arborx-v1.1-kuxb4de26oinhbovki4lyeilcchyl54l
==> Installing libaec-1.0.6-r67hdvb3rmw4q73c4y2jzctcipstcbym [62/94]
==> No binary for libaec-1.0.6-r67hdvb3rmw4q73c4y2jzctcipstcbym found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-r67hdvb3rmw4q73c4y2jzctcipstcbym
  Stage: 0.04s.  Cmake: 0.27s.  Build: 0.56s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libaec-1.0.6-r67hdvb3rmw4q73c4y2jzctcipstcbym
==> Installing googletest-1.15.2-bbigdghh6fib2x54lru3d5o6uogiuq2o [63/94]
==> No binary for googletest-1.15.2-bbigdghh6fib2x54lru3d5o6uogiuq2o found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-bbigdghh6fib2x54lru3d5o6uogiuq2o
  Stage: 0.03s.  Cmake: 0.28s.  Build: 11.51s.  Install: 0.05s.  Post-install: 0.03s.  Total: 11.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.2-bbigdghh6fib2x54lru3d5o6uogiuq2o
==> Installing netlib-lapack-3.12.1-efmfnght5ge2pmidunkkrosdcwcsxutm [64/94]
==> No binary for netlib-lapack-3.12.1-efmfnght5ge2pmidunkkrosdcwcsxutm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2c/2ca6407a001a474d4d4d35f3a61550156050c48016d949f0da0529c0aa052422.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b1/b1af8b6ef2113a59aba006319ded0c1a282533c3815289e1c9e91185f63ee9fe
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e3/e318340ec2e10539b756f50a4816242519d9a14134d3966c669ec64d292758c8
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/30/3059ebf898cbca5101db77b77c645ab144a3cecbe58dd2bb46d9b84e7debee92
==> Applied patch https://github.com/Reference-LAPACK/lapack/pull/1093.patch?full_index=1
==> Applied patch https://github.com/Reference-LAPACK/lapack/pull/1094.patch?full_index=1
==> Applied patch https://github.com/Reference-LAPACK/lapack/pull/1099.patch?full_index=1
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.12.1-efmfnght5ge2pmidunkkrosdcwcsxutm
  Stage: 0.26s.  Cmake: 3.49s.  Build: 1m 8.35s.  Install: 0.77s.  Post-install: 0.08s.  Total: 1m 13.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.1-efmfnght5ge2pmidunkkrosdcwcsxutm
==> Installing metis-5.1.0-vsjbqz2y5iulmmdwqdannmuisyyr6sie [65/94]
==> No binary for metis-5.1.0-vsjbqz2y5iulmmdwqdannmuisyyr6sie found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-vsjbqz2y5iulmmdwqdannmuisyyr6sie
  Stage: 0.10s.  Cmake: 0.37s.  Build: 1.43s.  Install: 0.07s.  Post-install: 0.02s.  Total: 2.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-vsjbqz2y5iulmmdwqdannmuisyyr6sie
==> Installing jsoncpp-1.9.6-it2h2hfmrnp5ya7u2756bzbvifc2dtht [66/94]
==> No binary for jsoncpp-1.9.6-it2h2hfmrnp5ya7u2756bzbvifc2dtht found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-it2h2hfmrnp5ya7u2756bzbvifc2dtht
  Stage: 0.01s.  Cmake: 0.50s.  Build: 2.36s.  Install: 0.04s.  Post-install: 0.03s.  Total: 2.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-it2h2hfmrnp5ya7u2756bzbvifc2dtht
==> Installing snappy-1.2.1-ztetat4xc4bh73re3u2tgumv6m6b5kmh [67/94]
==> No binary for snappy-1.2.1-ztetat4xc4bh73re3u2tgumv6m6b5kmh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-ztetat4xc4bh73re3u2tgumv6m6b5kmh
  Stage: 0.03s.  Cmake: 1.70s.  Build: 1.18s.  Install: 0.02s.  Post-install: 0.01s.  Total: 2.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/snappy-1.2.1-ztetat4xc4bh73re3u2tgumv6m6b5kmh
==> Installing py-pip-24.3.1-u5zhgmzja55v4bftsqr2af2c5yy7takm [68/94]
==> No binary for py-pip-24.3.1-u5zhgmzja55v4bftsqr2af2c5yy7takm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-u5zhgmzja55v4bftsqr2af2c5yy7takm
  Stage: 0.01s.  Install: 1.63s.  Post-install: 0.14s.  Total: 1.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pip-24.3.1-u5zhgmzja55v4bftsqr2af2c5yy7takm
==> Installing ninja-1.12.1-fe6qzqzg54ndcxlylzer2x4w2e6yh4gu [69/94]
==> No binary for ninja-1.12.1-fe6qzqzg54ndcxlylzer2x4w2e6yh4gu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-fe6qzqzg54ndcxlylzer2x4w2e6yh4gu/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-fe6qzqzg54ndcxlylzer2x4w2e6yh4gu/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-fe6qzqzg54ndcxlylzer2x4w2e6yh4gu
  Stage: 0.04s.  Configure: 16.36s.  Install: 0.01s.  Post-install: 0.03s.  Total: 16.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ninja-1.12.1-fe6qzqzg54ndcxlylzer2x4w2e6yh4gu
==> Installing openmpi-5.0.6-mjx4zdcsdmsjp6mdzrw4jjimxnaq33ge [70/94]
==> No binary for openmpi-5.0.6-mjx4zdcsdmsjp6mdzrw4jjimxnaq33ge found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-mjx4zdcsdmsjp6mdzrw4jjimxnaq33ge
  Stage: 3.95s.  Autoreconf: 0.00s.  Configure: 51.23s.  Build: 1m 33.96s.  Install: 9.78s.  Post-install: 0.41s.  Total: 2m 39.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openmpi-5.0.6-mjx4zdcsdmsjp6mdzrw4jjimxnaq33ge
==> Installing Tpmumps-3.0.4-xcna6ihg5fawr5picvga7qfhm5pzpsul [71/94]
==> No binary for Tpmumps-3.0.4-xcna6ihg5fawr5picvga7qfhm5pzpsul found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Error: KeyError: 'No spec with name lapack in Tpmumps@3.0.4/xcna6ihg5fawr5picvga7qfhm5pzpsul'

/projects/NT_Morph/spack/var/spack/repos/plato/packages/Tpmumps/package.py:46, in configure_args:
         43#        blas_dir = spec['blas'].prefix
         44#        lapack_dir = spec['lapack'].prefix
         45        blas_dir = spec['blas'].prefix.libs
  >>     46        lapack_dir = spec['lapack'].prefix.libs
         47
         48        blas_lib = spec['blas'].libs.ld_flags
         49        lapack_lib = spec['lapack'].libs.ld_flags

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-Tpmumps-3.0.4-xcna6ihg5fawr5picvga7qfhm5pzpsul/spack-build-out.txt

==> Warning: Skipping build of ipopt-3.14.5-uy57q3px3gfxwmy3ctqpgxqatxlucny6 since Tpmumps-3.0.4-xcna6ihg5fawr5picvga7qfhm5pzpsul failed
==> Warning: Skipping build of platoengine-develop-25e3p3senycazttrvdpnk2tlkcliwmp4 since ipopt-3.14.5-uy57q3px3gfxwmy3ctqpgxqatxlucny6 failed
==> Warning: Skipping build of morphormtests-main-rg52ejk5w5dqrzdvrzjhuslnzv3ypzva since platoengine-develop-25e3p3senycazttrvdpnk2tlkcliwmp4 failed
==> Warning: Skipping build of platoanalyze-develop-sktotcprloveqakhdcbpqtigkspzg7cf since platoengine-develop-25e3p3senycazttrvdpnk2tlkcliwmp4 failed
==> Installing c-blosc-1.21.5-hw7ta5zlpidfyxrljnxw7jhe3s2cims4 [72/94]
==> No binary for c-blosc-1.21.5-hw7ta5zlpidfyxrljnxw7jhe3s2cims4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-hw7ta5zlpidfyxrljnxw7jhe3s2cims4
  Stage: 0.05s.  Cmake: 0.21s.  Build: 0.61s.  Install: 0.04s.  Post-install: 0.01s.  Total: 0.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-hw7ta5zlpidfyxrljnxw7jhe3s2cims4
==> Installing py-setuptools-75.8.0-ggyw6cpahziorwpxl2agdnz536w7aedb [73/94]
==> No binary for py-setuptools-75.8.0-ggyw6cpahziorwpxl2agdnz536w7aedb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e3/e3982f444617239225d675215d51f6ba05f845d4eec313da4418fdbb56fb27e3.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-75.8.0-ggyw6cpahziorwpxl2agdnz536w7aedb
  Stage: 0.01s.  Install: 0.83s.  Post-install: 0.14s.  Total: 1.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-setuptools-75.8.0-ggyw6cpahziorwpxl2agdnz536w7aedb
==> Installing py-wheel-0.41.2-v6tb27cgtornwb7anhar3hab7uuhbdyo [74/94]
==> No binary for py-wheel-0.41.2-v6tb27cgtornwb7anhar3hab7uuhbdyo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-v6tb27cgtornwb7anhar3hab7uuhbdyo
  Stage: 0.00s.  Install: 0.32s.  Post-install: 0.03s.  Total: 0.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-v6tb27cgtornwb7anhar3hab7uuhbdyo
==> Installing parallel-netcdf-1.14.0-h5cuq2rip72fqzjt6cytojihbg323mv4 [75/94]
==> No binary for parallel-netcdf-1.14.0-h5cuq2rip72fqzjt6cytojihbg323mv4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-h5cuq2rip72fqzjt6cytojihbg323mv4
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 10.49s.  Build: 31.29s.  Install: 0.52s.  Post-install: 0.06s.  Total: 42.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-h5cuq2rip72fqzjt6cytojihbg323mv4
==> Installing parmetis-4.0.3-cqbzxev77fqk53ujpvvqmleqrs4bweg5 [76/94]
==> No binary for parmetis-4.0.3-cqbzxev77fqk53ujpvvqmleqrs4bweg5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-cqbzxev77fqk53ujpvvqmleqrs4bweg5
  Stage: 0.07s.  Cmake: 0.28s.  Build: 1.17s.  Install: 0.06s.  Post-install: 0.03s.  Total: 1.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-cqbzxev77fqk53ujpvvqmleqrs4bweg5
==> Installing amgx-2.3.0-fuc4kygvsrpejeeehex7ildkzk3unyjs [77/94]
==> No binary for amgx-2.3.0-fuc4kygvsrpejeeehex7ildkzk3unyjs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-fuc4kygvsrpejeeehex7ildkzk3unyjs
  Stage: 0.92s.  Cmake: 3.98s.  Build: 5m 18.78s.  Install: 2.83s.  Post-install: 4.45s.  Total: 5m 31.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/amgx-2.3.0-fuc4kygvsrpejeeehex7ildkzk3unyjs
==> Installing hdf5-1.12.2-mp57oqq37j3njuus5fcumhxsudxcszyh [78/94]
==> No binary for hdf5-1.12.2-mp57oqq37j3njuus5fcumhxsudxcszyh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-mp57oqq37j3njuus5fcumhxsudxcszyh
  Stage: 0.19s.  Cmake: 9.35s.  Build: 26.68s.  Install: 5.32s.  Post-install: 0.37s.  Total: 42.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-mp57oqq37j3njuus5fcumhxsudxcszyh
==> Installing py-cython-3.0.11-hlm5kowza6sjonnrbca4oxuiiw54teuk [79/94]
==> No binary for py-cython-3.0.11-hlm5kowza6sjonnrbca4oxuiiw54teuk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-hlm5kowza6sjonnrbca4oxuiiw54teuk
  Stage: 0.05s.  Install: 2m 31.74s.  Post-install: 0.12s.  Total: 2m 31.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-cython-3.0.11-hlm5kowza6sjonnrbca4oxuiiw54teuk
==> Installing py-flit-core-3.9.0-q4lfndtawixbu345sxtf3rpydfhiwp4a [80/94]
==> No binary for py-flit-core-3.9.0-q4lfndtawixbu345sxtf3rpydfhiwp4a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-q4lfndtawixbu345sxtf3rpydfhiwp4a
  Stage: 0.01s.  Install: 0.49s.  Post-install: 0.04s.  Total: 0.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-q4lfndtawixbu345sxtf3rpydfhiwp4a
==> Installing meson-1.5.1-nhhwzneuxwkpzsjp5lisvaciw7iiiqjw [81/94]
==> No binary for meson-1.5.1-nhhwzneuxwkpzsjp5lisvaciw7iiiqjw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-nhhwzneuxwkpzsjp5lisvaciw7iiiqjw
  Stage: 0.11s.  Install: 1.45s.  Post-install: 0.09s.  Total: 1.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/meson-1.5.1-nhhwzneuxwkpzsjp5lisvaciw7iiiqjw
==> Installing netcdf-c-4.9.2-yurzuxpjbevbarvgxo46qpazobz4wiy5 [82/94]
==> No binary for netcdf-c-4.9.2-yurzuxpjbevbarvgxo46qpazobz4wiy5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-yurzuxpjbevbarvgxo46qpazobz4wiy5
  Stage: 0.21s.  Autoreconf: 0.00s.  Configure: 9.35s.  Build: 11.04s.  Install: 0.60s.  Post-install: 0.04s.  Total: 21.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-yurzuxpjbevbarvgxo46qpazobz4wiy5
==> Installing cgns-4.5.0-nfonvywltx6oojmoqxd5ginxug3l3f3s [83/94]
==> No binary for cgns-4.5.0-nfonvywltx6oojmoqxd5ginxug3l3f3s found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c72355219318755ba0a8646a8e56ee1c138cf909c1d738d258d2774fa4b529e9.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.5.0-nfonvywltx6oojmoqxd5ginxug3l3f3s
  Stage: 0.03s.  Cmake: 1.04s.  Build: 26.92s.  Install: 0.09s.  Post-install: 0.04s.  Total: 28.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.5.0-nfonvywltx6oojmoqxd5ginxug3l3f3s
==> Installing matio-1.5.26-mf3bat3t4oliy5a2hyccpbq2hcdxroal [84/94]
==> No binary for matio-1.5.26-mf3bat3t4oliy5a2hyccpbq2hcdxroal found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-mf3bat3t4oliy5a2hyccpbq2hcdxroal
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 3.69s.  Build: 14.46s.  Install: 0.13s.  Post-install: 0.04s.  Total: 18.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/matio-1.5.26-mf3bat3t4oliy5a2hyccpbq2hcdxroal
==> Installing py-packaging-24.2-jp2vlltkgdco4f5nav5ynrmr5coqsbmd [85/94]
==> No binary for py-packaging-24.2-jp2vlltkgdco4f5nav5ynrmr5coqsbmd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-jp2vlltkgdco4f5nav5ynrmr5coqsbmd
  Stage: 0.01s.  Install: 0.48s.  Post-install: 0.02s.  Total: 0.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-packaging-24.2-jp2vlltkgdco4f5nav5ynrmr5coqsbmd
==> Installing trilinos-15.0.0-64ymxkah5lpgly3ne643u3tc7ylope3w [86/94]
==> No binary for trilinos-15.0.0-64ymxkah5lpgly3ne643u3tc7ylope3w found: installing from source
==> Error: AttributeError: 'Spec' object has no attribute 'kokkos_cxx'

The 'trilinos' package cannot find an attribute while trying to build from sources. This might be due to a change in Spack's package format to support multiple build-systems for a single package. You can fix this by updating the build recipe, and you can also report the issue as a bug. More information at https://spack.readthedocs.io/en/latest/packaging_guide.html#installation-procedure

/projects/NT_Morph/spack/var/spack/repos/plato/packages/trilinos/package.py:521, in setup_build_environment:
        518        spec = self.spec
        519        if "+cuda" in spec and "+wrapper" in spec:
        520            if "+mpi" in spec:
  >>    521                env.set("OMPI_CXX", spec["kokkos-nvcc-wrapper"].kokkos_cxx)
        522                env.set("MPICH_CXX", spec["kokkos-nvcc-wrapper"].kokkos_cxx)
        523                env.set("MPICXX_CXX", spec["kokkos-nvcc-wrapper"].kokkos_cxx)
        524            else:


==> Installing py-pyproject-metadata-0.7.1-bwmzbxbhb6ex6fhemhbusvjfn2hyjmpt [87/94]
==> No binary for py-pyproject-metadata-0.7.1-bwmzbxbhb6ex6fhemhbusvjfn2hyjmpt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-bwmzbxbhb6ex6fhemhbusvjfn2hyjmpt
  Stage: 0.01s.  Install: 0.60s.  Post-install: 0.02s.  Total: 0.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-bwmzbxbhb6ex6fhemhbusvjfn2hyjmpt
==> Installing py-meson-python-0.16.0-5ynkua74bkibniy7hfjlzhzegygectd7 [88/94]
==> No binary for py-meson-python-0.16.0-5ynkua74bkibniy7hfjlzhzegygectd7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-5ynkua74bkibniy7hfjlzhzegygectd7
  Stage: 0.01s.  Install: 0.92s.  Post-install: 0.02s.  Total: 1.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-5ynkua74bkibniy7hfjlzhzegygectd7
==> Installing py-numpy-2.2.3-a2hdqxk6zxcz5qvlxcsb47om3b26x334 [89/94]
==> No binary for py-numpy-2.2.3-a2hdqxk6zxcz5qvlxcsb47om3b26x334 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/db/dbdc15f0c81611925f382dfa97b3bd0bc2c1ce19d4fe50482cb0ddc12ba30020.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.3-a2hdqxk6zxcz5qvlxcsb47om3b26x334
  Stage: 0.25s.  Install: 43.89s.  Post-install: 0.25s.  Total: 44.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-numpy-2.2.3-a2hdqxk6zxcz5qvlxcsb47om3b26x334
==> Installing nlopt-2.9.1-y4gn36gyqcjeyp6bvtvnd2reprilo4h5 [90/94]
==> No binary for nlopt-2.9.1-y4gn36gyqcjeyp6bvtvnd2reprilo4h5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-y4gn36gyqcjeyp6bvtvnd2reprilo4h5
  Stage: 0.02s.  Cmake: 1.48s.  Build: 5.35s.  Install: 0.05s.  Post-install: 0.04s.  Total: 7.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nlopt-2.9.1-y4gn36gyqcjeyp6bvtvnd2reprilo4h5
==> Error: morphormtests-main-rg52ejk5w5dqrzdvrzjhuslnzv3ypzva: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view
+ return 1
+ '[' 1 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"CUDA Build","message":"Failed","color":"red"}'
+ ENG_BUILD_DIR=/projects/NT_Morph/engine/build
+ echo ''

+ echo 'Test location is /projects/NT_Morph/engine/build'
Test location is /projects/NT_Morph/engine/build
+ echo ''

+ ctest --test-dir /projects/NT_Morph/engine/build
Internal ctest changing into directory: /projects/NT_Morph/engine/build
Failed to change working directory to "/projects/NT_Morph/engine/build" : No such file or directory
+ '[' 1 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"CUDA E Tests","message":"Failed","color":"red"}'
+ ANA_BUILD_DIR=/projects/NT_Morph/morphormtests/build
+ echo ''

+ echo 'Test location is /projects/NT_Morph/morphormtests/build'
Test location is /projects/NT_Morph/morphormtests/build
+ echo ''

+ ctest --test-dir /projects/NT_Morph/morphormtests/build
Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
+ '[' 1 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"CUDA M Tests","message":"Failed","color":"red"}'
+ cp /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/CUDAEngine_tests.md
cp: cannot stat '/projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log': No such file or directory
+ cp /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/CUDAMorphorm_tests.md
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
+ cp /projects/NT_Morph/nightly_test.log /projects/NT_Morph/nightly/engine.wiki/Details/nightly_test.md
