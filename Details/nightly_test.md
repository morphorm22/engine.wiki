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
+++ '[' -f /proc/1070344/exe ']'
++++ readlink /proc/1070344/exe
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
+ echo '{"schemaVersion":1,"label":"Today is","message":"Fri Mar 21 01:04:35 AM MDT 2025","color":"blue"}'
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
 -   t24uiym  morphormtests@main+analyze_tests~cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   w4u6vu7      ^cmake@3.31.6~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   6c3u3fj          ^curl@8.11.1~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   ygtivck              ^nghttp2@1.65.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   uh26zig                  ^diffutils@3.10 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   csgkxpq              ^openssl@3.4.1~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   cejntjo                  ^ca-certificates-mozilla@2025-02-25 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   5tatqzv          ^ncurses@6.5~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   ltdhz5u          ^zlib-ng@2.2.3+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   zsts2pa      ^esp@126 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   qh52idd          ^python@3.13.2+bz2+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   kabccgp              ^bzip2@1.0.8~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   vj4jilj              ^expat@2.7.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   xd2kcp7                  ^libbsd@0.12.2 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   zvmccu6                      ^libmd@1.1.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   cqk75qo              ^gdbm@1.23 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   uoqkm3y              ^gettext@0.23.1+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   tlh7dqg                  ^libiconv@1.17 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   bhyjaj2                  ^libxml2@2.13.5~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   xcacnyl                  ^tar@1.35 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   xk2ns23                      ^pigz@2.8 build_system=makefile arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   ku2tswo              ^libffi@3.4.6 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   xqk6kwn              ^readline@8.2 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   5b4gboj              ^sqlite@3.46.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   kaysvke              ^util-linux-uuid@2.40.4 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   nh5s2xv              ^xz@5.6.3~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   mpct5ld      ^gcc-runtime@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
[e]  k5mbueh      ^glibc@2.39 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   72y5cs4      ^gmake@4.4.1~guile build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   2l5cswx      ^hdf5@1.12.2~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   ncvh64t          ^openmpi@5.0.6+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   6vfe6ld              ^autoconf@2.72 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   u5rcgpr                  ^m4@1.4.19+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   b3wrao3                      ^libsigsegv@2.14 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   e6d6fds              ^automake@1.16.5 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   rt62bjo              ^hwloc@2.11.1~cairo~cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   6rzxkbm                  ^libpciaccess@0.17 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   hjl2if7                      ^util-macros@1.20.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   wqnrnbu              ^libevent@2.1.12+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   nvvgvcx              ^libtool@2.4.7 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   yukk6o3                  ^findutils@4.10.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   qcgorf3              ^numactl@2.0.18 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   js6l2mz              ^openssh@9.9p1+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   5x3srdy                  ^krb5@1.21.3+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   ikhk6zr                      ^bison@3.8.2~color build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   5kkvnjr                  ^libedit@3.1-20240808 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   73ua66t                  ^libxcrypt@4.4.38~obsolete_api build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   kg3ctgm              ^perl@5.40.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   do4wo7h                  ^berkeley-db@18.1.40+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   7c3wjua              ^pmix@5.0.5~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   fmihfoe          ^pkgconf@2.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   zfj447e      ^numdiff@5.9.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   6wf66uv      ^platoanalyze@develop~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   r7yjtip          ^arborx@v1.1~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   4wa7fb4          ^netlib-lapack@3.12.1~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   5jzczqt          ^trilinos@15.0.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   smbdy23              ^cgns@4.5.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make patches=0ecd9e4 arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   tsxvcp6              ^matio@1.5.26+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   pcl7ngc              ^metis@5.1.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   7cu5r25              ^netcdf-c@4.9.2+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   mf3vpxm                  ^c-blosc@1.21.5+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   4pufbpm                      ^lz4@1.10.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   qx52bjs                      ^snappy@1.2.1~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   k5kzuq7                  ^libaec@1.0.6~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   iqmpdpk                  ^zstd@1.5.6+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   6obrxka              ^openblas@0.3.29~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   5qxiaun              ^parallel-netcdf@1.14.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   ikwdpyd              ^parmetis@4.0.3~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   sfp3gmz              ^zlib@1.3.1+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   rcufjsl      ^platoengine@develop~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   qe7cdbg          ^boost@1.87.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   jlkmmpv          ^googletest@1.15.2~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   ymwi64b          ^ipopt@3.14.5+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   rrpuu5u              ^Tpmumps@3.0.4+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   xwk7cfr          ^jsoncpp@1.9.6~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   mlwq23z          ^nlopt@2.9.1~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   5biofuy              ^python-venv@1.0 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   zauyven              ^swig@4.1.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   o6ihrrc                  ^pcre2@10.44~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   hsbkjzg          ^py-numpy@2.2.4 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   borzy72              ^py-cython@3.0.11 build_system=python_pip arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   xfzbr73                  ^py-setuptools@76.0.0 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   mofczbk              ^py-meson-python@0.16.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   bt5yxse                  ^meson@1.7.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   o64laub                      ^ninja@1.12.1+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   ricdieo                          ^re2c@3.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   xxorqw4                  ^py-packaging@24.2 build_system=python_pip arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   2mxsusu                      ^py-flit-core@3.10.1 build_system=python_pip arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   lqreqrz                  ^py-pyproject-metadata@0.7.1 build_system=python_pip arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   p6m4at7              ^py-pip@24.3.1 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0
 -   cnkutn5              ^py-wheel@0.45.1 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@13.3.0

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
  Stage: 0.00s.  Install: 0.04s.  Post-install: 0.05s.  Total: 0.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gcc-runtime-13.3.0-mpct5ldlnow4qd7om77her2nyfmakwhk
==> Installing boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya [3/91]
==> No binary for boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Fetching https://mirror.spack.io/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya
  Stage: 32.57s.  Install: 1m 5.02s.  Post-install: 2.12s.  Total: 1m 39.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya
==> Installing ca-certificates-mozilla-2025-02-25-cejntjoihzd73zpee5stqaxr5y7ti2vg [4/91]
==> No binary for ca-certificates-mozilla-2025-02-25-cejntjoihzd73zpee5stqaxr5y7ti2vg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/50/50a6277ec69113f00c5fd45f09e8b97a4b3e32daa35d3a95ab30137a55386cef
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2025-02-25-cejntjoihzd73zpee5stqaxr5y7ti2vg
  Stage: 0.64s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ca-certificates-mozilla-2025-02-25-cejntjoihzd73zpee5stqaxr5y7ti2vg
==> Installing gmake-4.4.1-72y5cs4efjxkbl3ncsv5k3waps3dvaog [5/91]
==> No binary for gmake-4.4.1-72y5cs4efjxkbl3ncsv5k3waps3dvaog found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-72y5cs4efjxkbl3ncsv5k3waps3dvaog
  Stage: 0.72s.  Install: 9.12s.  Post-install: 0.01s.  Total: 9.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gmake-4.4.1-72y5cs4efjxkbl3ncsv5k3waps3dvaog
==> Installing lz4-1.10.0-4pufbpmpkvllur6vgh6camvstkjrbe6o [6/91]
==> No binary for lz4-1.10.0-4pufbpmpkvllur6vgh6camvstkjrbe6o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-4pufbpmpkvllur6vgh6camvstkjrbe6o
  Stage: 0.43s.  Edit: 0.00s.  Build: 7.38s.  Install: 0.07s.  Post-install: 0.01s.  Total: 7.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/lz4-1.10.0-4pufbpmpkvllur6vgh6camvstkjrbe6o
==> Installing zlib-ng-2.2.3-ltdhz5ufjn4yajupy2bhw6enpsphn4te [7/91]
==> No binary for zlib-ng-2.2.3-ltdhz5ufjn4yajupy2bhw6enpsphn4te found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-ltdhz5ufjn4yajupy2bhw6enpsphn4te
  Stage: 0.87s.  Autoreconf: 0.00s.  Configure: 2.39s.  Build: 1.08s.  Install: 0.07s.  Post-install: 0.01s.  Total: 4.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-ng-2.2.3-ltdhz5ufjn4yajupy2bhw6enpsphn4te
==> Installing zstd-1.5.6-iqmpdpkld6o4pv2dvgkoyrxrfz3aq4oc [8/91]
==> No binary for zstd-1.5.6-iqmpdpkld6o4pv2dvgkoyrxrfz3aq4oc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-iqmpdpkld6o4pv2dvgkoyrxrfz3aq4oc
  Stage: 0.71s.  Edit: 0.00s.  Build: 0.00s.  Install: 15.13s.  Post-install: 0.01s.  Total: 15.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zstd-1.5.6-iqmpdpkld6o4pv2dvgkoyrxrfz3aq4oc
==> Installing zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k [9/91]
==> No binary for zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k
  Stage: 0.80s.  Edit: 0.28s.  Build: 0.49s.  Install: 0.08s.  Post-install: 0.01s.  Total: 1.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-sfp3gmzpy3oxc755inrgzfkddhz7hs7k
==> Installing numdiff-5.9.0-zfj447e5rora5itz4qcuhmcusj363itq [10/91]
==> No binary for numdiff-5.9.0-zfj447e5rora5itz4qcuhmcusj363itq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-zfj447e5rora5itz4qcuhmcusj363itq
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 2.56s.  Build: 0.13s.  Install: 0.26s.  Post-install: 0.01s.  Total: 3.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numdiff-5.9.0-zfj447e5rora5itz4qcuhmcusj363itq
==> Installing xz-5.6.3-nh5s2xvrcxlyxnmbc3zicejegqhbd4oa [11/91]
==> No binary for xz-5.6.3-nh5s2xvrcxlyxnmbc3zicejegqhbd4oa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a9/a95a49147b2dbb5487517acc0adcd77f9c2032cf00664eeae352405357d14a6c.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.6.3-nh5s2xvrcxlyxnmbc3zicejegqhbd4oa
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 4.76s.  Build: 2.70s.  Install: 0.73s.  Post-install: 0.04s.  Total: 9.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/xz-5.6.3-nh5s2xvrcxlyxnmbc3zicejegqhbd4oa
==> Installing pcre2-10.44-o6ihrrc2ppuwd2rmatkstempkkrqagyu [12/91]
==> No binary for pcre2-10.44-o6ihrrc2ppuwd2rmatkstempkkrqagyu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-o6ihrrc2ppuwd2rmatkstempkkrqagyu
  Stage: 1.14s.  Autoreconf: 0.00s.  Configure: 2.28s.  Build: 9.14s.  Install: 0.37s.  Post-install: 0.04s.  Total: 12.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pcre2-10.44-o6ihrrc2ppuwd2rmatkstempkkrqagyu
==> Installing libsigsegv-2.14-b3wrao3tvdqy3j2zw2trihspsk5jeezs [13/91]
==> No binary for libsigsegv-2.14-b3wrao3tvdqy3j2zw2trihspsk5jeezs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-b3wrao3tvdqy3j2zw2trihspsk5jeezs
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 2.56s.  Build: 0.47s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libsigsegv-2.14-b3wrao3tvdqy3j2zw2trihspsk5jeezs
==> Installing openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra [14/91]
==> No binary for openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra
  Stage: 4.41s.  Edit: 0.00s.  Build: 3m 46.14s.  Install: 1.56s.  Post-install: 0.10s.  Total: 3m 52.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.29-6obrxkazxhlhlsjmd4gjkzfnxcnagvra
==> Installing libmd-1.1.0-zvmccu6ssbhvr33j2jczkifdnyt5fre5 [15/91]
==> No binary for libmd-1.1.0-zvmccu6ssbhvr33j2jczkifdnyt5fre5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1b/1bd6aa42275313af3141c7cf2e5b964e8b1fd488025caf2f971f43b00776b332.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.1.0-zvmccu6ssbhvr33j2jczkifdnyt5fre5
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 2.13s.  Build: 0.82s.  Install: 0.14s.  Post-install: 0.01s.  Total: 3.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libmd-1.1.0-zvmccu6ssbhvr33j2jczkifdnyt5fre5
==> Installing util-macros-1.20.1-hjl2if7telq3gwm47ryqe3loocfa7zh2 [16/91]
==> No binary for util-macros-1.20.1-hjl2if7telq3gwm47ryqe3loocfa7zh2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-hjl2if7telq3gwm47ryqe3loocfa7zh2
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 1.18s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-macros-1.20.1-hjl2if7telq3gwm47ryqe3loocfa7zh2
==> Installing libiconv-1.17-tlh7dqg7zs6uulj2bd4ujkdqie47vozh [17/91]
==> No binary for libiconv-1.17-tlh7dqg7zs6uulj2bd4ujkdqie47vozh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-tlh7dqg7zs6uulj2bd4ujkdqie47vozh
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 8.26s.  Build: 7.56s.  Install: 0.38s.  Post-install: 0.03s.  Total: 17.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libiconv-1.17-tlh7dqg7zs6uulj2bd4ujkdqie47vozh
==> Installing libffi-3.4.6-ku2tswoozozjlbpdja2tz7qsxnvmazvy [18/91]
==> No binary for libffi-3.4.6-ku2tswoozozjlbpdja2tz7qsxnvmazvy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-ku2tswoozozjlbpdja2tz7qsxnvmazvy
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 2.63s.  Build: 1.02s.  Install: 0.16s.  Post-install: 0.01s.  Total: 4.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libffi-3.4.6-ku2tswoozozjlbpdja2tz7qsxnvmazvy
==> Installing berkeley-db-18.1.40-do4wo7hdr5egaxx5moz3mig4nudqup6p [19/91]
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
  Stage: 4.77s.  Autoreconf: 0.00s.  Configure: 7.87s.  Build: 5.73s.  Install: 0.23s.  Post-install: 0.02s.  Total: 18.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/berkeley-db-18.1.40-do4wo7hdr5egaxx5moz3mig4nudqup6p
==> Installing pkgconf-2.3.0-fmihfoeeypdnrtb3w63bcmtxsw73pcsn [20/91]
==> No binary for pkgconf-2.3.0-fmihfoeeypdnrtb3w63bcmtxsw73pcsn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-fmihfoeeypdnrtb3w63bcmtxsw73pcsn
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 1.64s.  Build: 0.86s.  Install: 0.14s.  Post-install: 0.01s.  Total: 3.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pkgconf-2.3.0-fmihfoeeypdnrtb3w63bcmtxsw73pcsn
==> Installing pigz-2.8-xk2ns23l4xwnh7vjm73zsdkjg5g4vbtd [21/91]
==> No binary for pigz-2.8-xk2ns23l4xwnh7vjm73zsdkjg5g4vbtd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-xk2ns23l4xwnh7vjm73zsdkjg5g4vbtd
  Stage: 0.52s.  Edit: 0.00s.  Build: 1.29s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pigz-2.8-xk2ns23l4xwnh7vjm73zsdkjg5g4vbtd
==> Installing libbsd-0.12.2-xd2kcp7k2licoypjllcvglfxi3o2daxi [22/91]
==> No binary for libbsd-0.12.2-xd2kcp7k2licoypjllcvglfxi3o2daxi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-xd2kcp7k2licoypjllcvglfxi3o2daxi
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 3.87s.  Build: 1.08s.  Install: 0.19s.  Post-install: 0.04s.  Total: 5.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libbsd-0.12.2-xd2kcp7k2licoypjllcvglfxi3o2daxi
==> Installing diffutils-3.10-uh26zigua7wnbwwexlxtuzkd2vt4ihz5 [23/91]
==> No binary for diffutils-3.10-uh26zigua7wnbwwexlxtuzkd2vt4ihz5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-uh26zigua7wnbwwexlxtuzkd2vt4ihz5
  Stage: 10.78s.  Autoreconf: 0.00s.  Configure: 18.09s.  Build: 1.46s.  Install: 0.34s.  Post-install: 0.02s.  Total: 30.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/diffutils-3.10-uh26zigua7wnbwwexlxtuzkd2vt4ihz5
==> Installing libxml2-2.13.5-bhyjaj26lttpka7ii5v6tq7lupc3yao3 [24/91]
==> No binary for libxml2-2.13.5-bhyjaj26lttpka7ii5v6tq7lupc3yao3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-bhyjaj26lttpka7ii5v6tq7lupc3yao3/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-bhyjaj26lttpka7ii5v6tq7lupc3yao3/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-bhyjaj26lttpka7ii5v6tq7lupc3yao3
  Stage: 1.71s.  Autoreconf: 0.00s.  Configure: 2.32s.  Build: 5.58s.  Install: 0.18s.  Post-install: 0.03s.  Total: 9.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxml2-2.13.5-bhyjaj26lttpka7ii5v6tq7lupc3yao3
==> Installing swig-4.1.1-zauyvencrtrmqjyv5doab5vavdfdp2sv [25/91]
==> No binary for swig-4.1.1-zauyvencrtrmqjyv5doab5vavdfdp2sv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-zauyvencrtrmqjyv5doab5vavdfdp2sv
  Stage: 1.63s.  Autoreconf: 0.00s.  Configure: 3.75s.  Build: 3.64s.  Install: 1.83s.  Post-install: 0.11s.  Total: 11.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/swig-4.1.1-zauyvencrtrmqjyv5doab5vavdfdp2sv
==> Installing libpciaccess-0.17-6rzxkbmrvy7e6fizx6k63nzjud7eqhdk [26/91]
==> No binary for libpciaccess-0.17-6rzxkbmrvy7e6fizx6k63nzjud7eqhdk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-6rzxkbmrvy7e6fizx6k63nzjud7eqhdk
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 2.57s.  Build: 0.70s.  Install: 0.12s.  Post-install: 0.01s.  Total: 4.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libpciaccess-0.17-6rzxkbmrvy7e6fizx6k63nzjud7eqhdk
==> Installing ncurses-6.5-5tatqzvtxibewhayghblr4xgkqn3bmrh [27/91]
==> No binary for ncurses-6.5-5tatqzvtxibewhayghblr4xgkqn3bmrh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-5tatqzvtxibewhayghblr4xgkqn3bmrh
  Stage: 1.10s.  Autoreconf: 0.00s.  Configure: 19.94s.  Build: 14.39s.  Install: 3.71s.  Post-install: 0.35s.  Total: 39.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ncurses-6.5-5tatqzvtxibewhayghblr4xgkqn3bmrh
==> Installing util-linux-uuid-2.40.4-kaysvkev7fzf7h6cmieokua5eez7ogbe [28/91]
==> No binary for util-linux-uuid-2.40.4-kaysvkev7fzf7h6cmieokua5eez7ogbe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5b/5b3b1435c02ba201ebaa5066bb391965a614b61721155dfb7f7b6569e95b0627.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.4-kaysvkev7fzf7h6cmieokua5eez7ogbe
  Stage: 3.42s.  Autoreconf: 0.00s.  Configure: 9.95s.  Build: 0.58s.  Install: 0.27s.  Post-install: 0.03s.  Total: 14.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-linux-uuid-2.40.4-kaysvkev7fzf7h6cmieokua5eez7ogbe
==> Installing expat-2.7.0-vj4jilj5hbcwhw6b3ldw5xz4pafoynyk [29/91]
==> No binary for expat-2.7.0-vj4jilj5hbcwhw6b3ldw5xz4pafoynyk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/10/10f3e94896cd7f44de566cafa2e0e1f35e8df06d119b38d117c0e72d74a4b4b7.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.7.0-vj4jilj5hbcwhw6b3ldw5xz4pafoynyk
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 2.92s.  Build: 3.72s.  Install: 0.17s.  Post-install: 0.01s.  Total: 7.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/expat-2.7.0-vj4jilj5hbcwhw6b3ldw5xz4pafoynyk
==> Installing nghttp2-1.65.0-ygtivckq3vyvjvpowo6lpar3whmw2bhx [30/91]
==> No binary for nghttp2-1.65.0-ygtivckq3vyvjvpowo6lpar3whmw2bhx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8ca4f2a77ba7aac20aca3e3517a2c96cfcf7c6b064ab7d4a0809e7e4e9eb9914.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.65.0-ygtivckq3vyvjvpowo6lpar3whmw2bhx
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 6.06s.  Build: 2.48s.  Install: 0.19s.  Post-install: 0.01s.  Total: 9.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nghttp2-1.65.0-ygtivckq3vyvjvpowo6lpar3whmw2bhx
==> Installing m4-1.4.19-u5rcgpr4pctokyumz2n2gevq572zhuc2 [31/91]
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
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 21.71s.  Build: 3.23s.  Install: 0.39s.  Post-install: 0.02s.  Total: 26.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/m4-1.4.19-u5rcgpr4pctokyumz2n2gevq572zhuc2
==> Installing bzip2-1.0.8-kabccgpjorgp3dqevowpcgquibx5464g [32/91]
==> No binary for bzip2-1.0.8-kabccgpjorgp3dqevowpcgquibx5464g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-kabccgpjorgp3dqevowpcgquibx5464g
  Stage: 0.50s.  Install: 1.78s.  Post-install: 0.01s.  Total: 2.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bzip2-1.0.8-kabccgpjorgp3dqevowpcgquibx5464g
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
  Stage: 4.71s.  Autoreconf: 0.00s.  Configure: 3.41s.  Build: 1.19s.  Install: 0.09s.  Post-install: 0.02s.  Total: 9.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/readline-8.2-xqk6kwnj4hx5zuvzl4qhpmvybb6mgtla
==> Installing hwloc-2.11.1-rt62bjouu2azdgxjdge676zbywig6u24 [34/91]
==> No binary for hwloc-2.11.1-rt62bjouu2azdgxjdge676zbywig6u24 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-rt62bjouu2azdgxjdge676zbywig6u24
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 7.50s.  Build: 5.87s.  Install: 0.45s.  Post-install: 0.09s.  Total: 15.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-rt62bjouu2azdgxjdge676zbywig6u24
==> Installing libedit-3.1-20240808-5kkvnjrtdn6igzm7pr7xvynvp6ekidl4 [35/91]
==> No binary for libedit-3.1-20240808-5kkvnjrtdn6igzm7pr7xvynvp6ekidl4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-5kkvnjrtdn6igzm7pr7xvynvp6ekidl4
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 3.25s.  Build: 1.72s.  Install: 0.15s.  Post-install: 0.02s.  Total: 5.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libedit-3.1-20240808-5kkvnjrtdn6igzm7pr7xvynvp6ekidl4
==> Installing bison-3.8.2-ikhk6zrwitcwpgjz7yt3bp7olclsmysd [36/91]
==> No binary for bison-3.8.2-ikhk6zrwitcwpgjz7yt3bp7olclsmysd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-ikhk6zrwitcwpgjz7yt3bp7olclsmysd
  Stage: 1.25s.  Autoreconf: 0.00s.  Configure: 17.10s.  Build: 1.63s.  Install: 0.61s.  Post-install: 0.05s.  Total: 20.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bison-3.8.2-ikhk6zrwitcwpgjz7yt3bp7olclsmysd
==> Installing tar-1.35-xcacnyleonl3s6efwv5jdjj6rosh2me6 [37/91]
==> No binary for tar-1.35-xcacnyleonl3s6efwv5jdjj6rosh2me6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-xcacnyleonl3s6efwv5jdjj6rosh2me6
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 21.23s.  Build: 2.31s.  Install: 0.29s.  Post-install: 0.01s.  Total: 25.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tar-1.35-xcacnyleonl3s6efwv5jdjj6rosh2me6
==> Installing gdbm-1.23-cqk75qozdmhxps4wlf2cg4ml42542bx3 [38/91]
==> No binary for gdbm-1.23-cqk75qozdmhxps4wlf2cg4ml42542bx3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-cqk75qozdmhxps4wlf2cg4ml42542bx3
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 2.77s.  Build: 1.66s.  Install: 0.38s.  Post-install: 0.02s.  Total: 5.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gdbm-1.23-cqk75qozdmhxps4wlf2cg4ml42542bx3
==> Installing sqlite-3.46.0-5b4gbojhavlayh4ktdhmgu7bhq6iqmyt [39/91]
==> No binary for sqlite-3.46.0-5b4gbojhavlayh4ktdhmgu7bhq6iqmyt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-5b4gbojhavlayh4ktdhmgu7bhq6iqmyt
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 2.05s.  Build: 1m 6.22s.  Install: 0.13s.  Post-install: 0.04s.  Total: 1m 9.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/sqlite-3.46.0-5b4gbojhavlayh4ktdhmgu7bhq6iqmyt
==> Installing gettext-0.23.1-uoqkm3yqgyaplm4qx332a7bfrac7dm62 [40/91]
==> No binary for gettext-0.23.1-uoqkm3yqgyaplm4qx332a7bfrac7dm62 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-uoqkm3yqgyaplm4qx332a7bfrac7dm62
  Stage: 2.40s.  Autoreconf: 0.00s.  Configure: 1m 19.87s.  Build: 1m 14.91s.  Install: 7.74s.  Post-install: 0.30s.  Total: 2m 45.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gettext-0.23.1-uoqkm3yqgyaplm4qx332a7bfrac7dm62
==> Installing perl-5.40.0-kg3ctgmghxmrftiw64tsddi5rbums7t5 [41/91]
==> No binary for perl-5.40.0-kg3ctgmghxmrftiw64tsddi5rbums7t5 found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-perl-5.40.0-kg3ctgmghxmrftiw64tsddi5rbums7t5
        https://mirror.spack.io/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    http://www.cpan.org/src/5.0/perl-5.40.0.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>

/projects/NT_Morph/spack/lib/spack/spack/package_base.py:1502, in do_stage:
       1499
       1500        # Fetch/expand any associated code.
       1501        if self.has_code:
  >>   1502            self.do_fetch(mirror_only)
       1503            self.stage.expand_archive()
       1504        else:
       1505            # Support for post-install hooks requires a stage.source_path


==> Warning: Skipping build of krb5-1.21.3-5x3srdym3hjhtqqeld2pl2cqzri3huux since perl-5.40.0-kg3ctgmghxmrftiw64tsddi5rbums7t5 failed
==> Warning: Skipping build of openssh-9.9p1-js6l2mzeg2hr2ajwhkl5ztfzhq37qwau since krb5-1.21.3-5x3srdym3hjhtqqeld2pl2cqzri3huux failed
==> Warning: Skipping build of openmpi-5.0.6-ncvh64tr7wvnf5lrw3dknurrwj25omug since openssh-9.9p1-js6l2mzeg2hr2ajwhkl5ztfzhq37qwau failed
==> Warning: Skipping build of netcdf-c-4.9.2-7cu5r25zzvdgd2ssdc6o3megnkdo4x77 since openmpi-5.0.6-ncvh64tr7wvnf5lrw3dknurrwj25omug failed
==> Warning: Skipping build of trilinos-15.0.0-5jzczqtfynnw6zhhwxn7ycta2wilwtmj since netcdf-c-4.9.2-7cu5r25zzvdgd2ssdc6o3megnkdo4x77 failed
==> Warning: Skipping build of platoanalyze-develop-6wf66uvy4i2iyrkfogoiaxrkxvcooucn since trilinos-15.0.0-5jzczqtfynnw6zhhwxn7ycta2wilwtmj failed
==> Warning: Skipping build of morphormtests-main-t24uiymze6fmxaw74pvjf4abnjt5soom since platoanalyze-develop-6wf66uvy4i2iyrkfogoiaxrkxvcooucn failed
==> Warning: Skipping build of platoengine-develop-rcufjslefbhswkhskslyaggeegh7qh73 since trilinos-15.0.0-5jzczqtfynnw6zhhwxn7ycta2wilwtmj failed
==> Warning: Skipping build of parallel-netcdf-1.14.0-5qxiaundjk6uny76fphjmimwe2zrn3bj since openmpi-5.0.6-ncvh64tr7wvnf5lrw3dknurrwj25omug failed
==> Warning: Skipping build of hdf5-1.12.2-2l5cswxtcbwrnoqv6ulxngpy4gex4eqn since openmpi-5.0.6-ncvh64tr7wvnf5lrw3dknurrwj25omug failed
==> Warning: Skipping build of cgns-4.5.0-smbdy23ixappim3fvgupnxviopgduchp since hdf5-1.12.2-2l5cswxtcbwrnoqv6ulxngpy4gex4eqn failed
==> Warning: Skipping build of matio-1.5.26-tsxvcp6e5zeswx7gbycg6a6ka67e6wui since hdf5-1.12.2-2l5cswxtcbwrnoqv6ulxngpy4gex4eqn failed
==> Warning: Skipping build of parmetis-4.0.3-ikwdpydyderjxpdlem4mrsqzpaknldvq since openmpi-5.0.6-ncvh64tr7wvnf5lrw3dknurrwj25omug failed
==> Warning: Skipping build of libxcrypt-4.4.38-73ua66t2elzglyu76ruzcu2u7pcisf54 since perl-5.40.0-kg3ctgmghxmrftiw64tsddi5rbums7t5 failed
==> Warning: Skipping build of openssl-3.4.1-csgkxpqmwsy6g7jbd4flichooj6aqzgv since perl-5.40.0-kg3ctgmghxmrftiw64tsddi5rbums7t5 failed
==> Warning: Skipping build of curl-8.11.1-6c3u3fjx7lrx4gbmj4cclww25j5cw3ck since openssl-3.4.1-csgkxpqmwsy6g7jbd4flichooj6aqzgv failed
==> Warning: Skipping build of cmake-3.31.6-w4u6vu75ogyyiezwin4acxvpyvhoqoyb since curl-8.11.1-6c3u3fjx7lrx4gbmj4cclww25j5cw3ck failed
==> Warning: Skipping build of c-blosc-1.21.5-mf3vpxmzn2zlqyaibrrnvxiuckbyggeb since cmake-3.31.6-w4u6vu75ogyyiezwin4acxvpyvhoqoyb failed
==> Warning: Skipping build of libaec-1.0.6-k5kzuq7k5pgj53oebszy6simojgreyqw since cmake-3.31.6-w4u6vu75ogyyiezwin4acxvpyvhoqoyb failed
==> Warning: Skipping build of arborx-v1.1-r7yjtips7r7asgv7cmzn3pb2gih75lyx since cmake-3.31.6-w4u6vu75ogyyiezwin4acxvpyvhoqoyb failed
==> Warning: Skipping build of snappy-1.2.1-qx52bjsdk4bpg7lajxkh3l55w3ryvm3n since cmake-3.31.6-w4u6vu75ogyyiezwin4acxvpyvhoqoyb failed
==> Warning: Skipping build of netlib-lapack-3.12.1-4wa7fb4dnrzlig253kjmfjlv2jaqtp6d since cmake-3.31.6-w4u6vu75ogyyiezwin4acxvpyvhoqoyb failed
==> Warning: Skipping build of Tpmumps-3.0.4-rrpuu5ufpnbwmqrdmous5aib6fhtihq3 since netlib-lapack-3.12.1-4wa7fb4dnrzlig253kjmfjlv2jaqtp6d failed
==> Warning: Skipping build of ipopt-3.14.5-ymwi64ba3lqjwkex6geqtxekgolojf4d since Tpmumps-3.0.4-rrpuu5ufpnbwmqrdmous5aib6fhtihq3 failed
==> Warning: Skipping build of googletest-1.15.2-jlkmmpvzlqek3iwblksbhtf6aqnehyzd since cmake-3.31.6-w4u6vu75ogyyiezwin4acxvpyvhoqoyb failed
==> Warning: Skipping build of jsoncpp-1.9.6-xwk7cfrtzlfrlp4ww2fcqymruxy7ah2m since cmake-3.31.6-w4u6vu75ogyyiezwin4acxvpyvhoqoyb failed
==> Warning: Skipping build of nlopt-2.9.1-mlwq23zvo6d3xotgpdzi6b2h25olmydm since cmake-3.31.6-w4u6vu75ogyyiezwin4acxvpyvhoqoyb failed
==> Warning: Skipping build of metis-5.1.0-pcl7ngc2hhbsvi4g4dcjjlesvh6ejllw since cmake-3.31.6-w4u6vu75ogyyiezwin4acxvpyvhoqoyb failed
==> Warning: Skipping build of libevent-2.1.12-wqnrnbuvmykwc4p5hxysu2v2e6fkvwza since openssl-3.4.1-csgkxpqmwsy6g7jbd4flichooj6aqzgv failed
==> Warning: Skipping build of pmix-5.0.5-7c3wjuaafjcl7u2yf7ygwq4ohoawhlq5 since libevent-2.1.12-wqnrnbuvmykwc4p5hxysu2v2e6fkvwza failed
==> Warning: Skipping build of python-3.13.2-qh52iddru63iazbc7wig4mmo6lniotv3 since openssl-3.4.1-csgkxpqmwsy6g7jbd4flichooj6aqzgv failed
==> Warning: Skipping build of py-wheel-0.45.1-cnkutn5mspsip5lif7spgiecpykzltlf since python-3.13.2-qh52iddru63iazbc7wig4mmo6lniotv3 failed
==> Warning: Skipping build of py-numpy-2.2.4-hsbkjzgvv3ml7znub6ktq3fushwg6q6o since py-wheel-0.45.1-cnkutn5mspsip5lif7spgiecpykzltlf failed
==> Warning: Skipping build of py-cython-3.0.11-borzy72j65cta6cmvnu5rfhrbhocz7xh since py-wheel-0.45.1-cnkutn5mspsip5lif7spgiecpykzltlf failed
==> Warning: Skipping build of py-meson-python-0.16.0-mofczbkhl7l7zurcgsmxwacpq7ysdbjy since py-wheel-0.45.1-cnkutn5mspsip5lif7spgiecpykzltlf failed
==> Warning: Skipping build of meson-1.7.0-bt5yxse6l3esbcotl4xaeblteaagbbed since py-wheel-0.45.1-cnkutn5mspsip5lif7spgiecpykzltlf failed
==> Warning: Skipping build of py-flit-core-3.10.1-2mxsusu2suzr2ritvaf3ndpbstxmydxi since py-wheel-0.45.1-cnkutn5mspsip5lif7spgiecpykzltlf failed
==> Warning: Skipping build of py-packaging-24.2-xxorqw4fyux2e7skwl5hv44kdnh7zd35 since py-flit-core-3.10.1-2mxsusu2suzr2ritvaf3ndpbstxmydxi failed
==> Warning: Skipping build of py-pyproject-metadata-0.7.1-lqreqrzl4uuyg7s6uvfcunlayjkb27eg since py-packaging-24.2-xxorqw4fyux2e7skwl5hv44kdnh7zd35 failed
==> Warning: Skipping build of py-pip-24.3.1-p6m4at7ejh2bx5sw5xbm5zjqow3pdzf6 since python-3.13.2-qh52iddru63iazbc7wig4mmo6lniotv3 failed
==> Warning: Skipping build of py-setuptools-76.0.0-xfzbr733jyuvvvfe5f4lvhru3aw2y6lf since py-pip-24.3.1-p6m4at7ejh2bx5sw5xbm5zjqow3pdzf6 failed
==> Warning: Skipping build of ninja-1.12.1-o64laubqlvsshn7vqsx3yicnmfvsmgzd since python-3.13.2-qh52iddru63iazbc7wig4mmo6lniotv3 failed
==> Warning: Skipping build of re2c-3.1-ricdieowihvpqrpmmlqja5fh7aiyubzc since python-3.13.2-qh52iddru63iazbc7wig4mmo6lniotv3 failed
==> Warning: Skipping build of esp-126-zsts2paopj4wytdki3o46jo5y3cu7lge since python-3.13.2-qh52iddru63iazbc7wig4mmo6lniotv3 failed
==> Warning: Skipping build of python-venv-1.0-5biofuyixys3q3kcmwam7gtajy4tpwdi since python-3.13.2-qh52iddru63iazbc7wig4mmo6lniotv3 failed
==> Warning: Skipping build of autoconf-2.72-6vfe6ldndcuutw2wt3hb7tuusgj2krw2 since perl-5.40.0-kg3ctgmghxmrftiw64tsddi5rbums7t5 failed
==> Warning: Skipping build of automake-1.16.5-e6d6fdsxjbuledl6isaqcrseoyy7vrvz since autoconf-2.72-6vfe6ldndcuutw2wt3hb7tuusgj2krw2 failed
==> Warning: Skipping build of numactl-2.0.18-qcgorf3nvwk6gf647t5q3z5thr5itot5 since automake-1.16.5-e6d6fdsxjbuledl6isaqcrseoyy7vrvz failed
==> Installing findutils-4.10.0-yukk6o3yabgryikrhmzzquybynubfigm [42/91]
==> No binary for findutils-4.10.0-yukk6o3yabgryikrhmzzquybynubfigm found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-findutils-4.10.0-yukk6o3yabgryikrhmzzquybynubfigm
        https://mirror.spack.io/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://ftpmirror.gnu.org/findutils/findutils-4.10.0.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://ftpmirror.gnu.org/findutils/findutils-4.10.0.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://ftpmirror.gnu.org/findutils/findutils-4.10.0.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://ftpmirror.gnu.org/findutils/findutils-4.10.0.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
==> Warning: Skipping build of libtool-2.4.7-nvvgvcxh2qrzqagwjwihaxvji4pxqnc7 since findutils-4.10.0-yukk6o3yabgryikrhmzzquybynubfigm failed
==> Error: morphormtests-main-t24uiymze6fmxaw74pvjf4abnjt5soom: Package was not installed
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
 -   loyse4z  morphormtests@main+analyze_tests+cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   652f3kn      ^cmake@3.31.6~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   ouzi2hp          ^curl@8.11.1~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   52nemw3              ^nghttp2@1.65.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   vjtqal6                  ^diffutils@3.10 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   uc546r6              ^openssl@3.4.1~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   hn7wu5b                  ^ca-certificates-mozilla@2025-02-25 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   s26dkmm          ^ncurses@6.5~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   2l6hrlj          ^zlib-ng@2.2.3+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   czrzkdu      ^cuda@11.6.2~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   vh4j6sh          ^libxml2@2.13.5~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   j2vsn6v              ^libiconv@1.17 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   2vh2jx4              ^xz@5.6.3~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   36pemct      ^esp@126 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   dy4hgxj          ^python@3.13.2+bz2+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   fin5cxn              ^bzip2@1.0.8~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   ftt7n3l              ^expat@2.7.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   howcml6                  ^libbsd@0.12.2 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   v5j2ktd                      ^libmd@1.1.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   kp7kv5k              ^gdbm@1.23 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   ymz73zv              ^gettext@0.23.1+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   7akfwg3                  ^tar@1.35 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   7dyscyk                      ^pigz@2.8 build_system=makefile arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   gg5w25e              ^libffi@3.4.6 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   kidhhqe              ^readline@8.2 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   fg5w224              ^sqlite@3.46.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   76gmczy              ^util-linux-uuid@2.40.4 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   sn26j4v      ^gcc-runtime@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
[e]  tjzktbr      ^glibc@2.39 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   kgguczj      ^gmake@4.4.1~guile build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   sf2b4k7      ^hdf5@1.12.2~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   chjnk2e          ^openmpi@5.0.6+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   jhps5qp              ^autoconf@2.72 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   vlblkle                  ^m4@1.4.19+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   d6s3dfo                      ^libsigsegv@2.14 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   hdo3nlh              ^automake@1.16.5 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   f524j2l              ^hwloc@2.11.1~cairo+cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   zpovht6                  ^libpciaccess@0.17 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   z4d33eg                      ^util-macros@1.20.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   ak26dvw              ^libevent@2.1.12+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   uo3ywut              ^libtool@2.4.7 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   nzmbblp                  ^findutils@4.10.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   f5ddahi              ^numactl@2.0.18 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   yf7774r              ^openssh@9.9p1+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   bqyjyr4                  ^krb5@1.21.3+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   y4gloh4                      ^bison@3.8.2~color build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   wmqmqve                  ^libedit@3.1-20240808 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   aft5wmh                  ^libxcrypt@4.4.38~obsolete_api build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   y7ezn6y              ^perl@5.40.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   2lnhu2b                  ^berkeley-db@18.1.40+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   hagwc2p              ^pmix@5.0.5~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   aioutse          ^pkgconf@2.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   747jygm      ^numdiff@5.9.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   u3723b4      ^platoanalyze@develop+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   c5ywqzi          ^amgx@2.3.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   mr7o2ib          ^arborx@v1.1~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   7lsmzhl          ^netlib-lapack@3.12.1~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   jlkx23p          ^trilinos@15.0.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   sfldam4              ^cgns@4.5.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make patches=0ecd9e4 arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   deyzgu4              ^kokkos-nvcc-wrapper@4.5.01 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   dehgv3o              ^matio@1.5.26+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   dpvpaf4              ^metis@5.1.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   lppzjek              ^netcdf-c@4.9.2+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   yblzg7c                  ^c-blosc@1.21.5+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   is7oqzs                      ^lz4@1.10.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   ddepi53                      ^snappy@1.2.1~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   nqw6t4p                  ^libaec@1.0.6~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   u5yzw2a                  ^zstd@1.5.6+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   kt2cfyl              ^openblas@0.3.29~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   enfv7fu              ^parallel-netcdf@1.14.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   wpe6ao5              ^parmetis@4.0.3~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   h5uqsp2              ^zlib@1.3.1+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   2ka5hrv      ^platoengine@develop~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   tv4ateh          ^boost@1.87.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   dvwcdor          ^googletest@1.15.2~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   mowoyx3          ^ipopt@3.14.5+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   zjuloc5              ^Tpmumps@3.0.4+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   uoiv7zg          ^jsoncpp@1.9.6~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   vxqngmf          ^nlopt@2.9.1~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   y3mqejv              ^python-venv@1.0 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   2zqpbse              ^swig@4.1.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   l5p46qn                  ^pcre2@10.44~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   l6skaoa          ^py-numpy@2.2.4 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   lfnvk3v              ^py-cython@3.0.11 build_system=python_pip arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   ex55avg                  ^py-setuptools@76.0.0 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   7w65gmi              ^py-meson-python@0.16.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   zmutzea                  ^meson@1.7.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   g27rtor                      ^ninja@1.12.1+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   gqegepa                          ^re2c@3.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   h5h52po                  ^py-packaging@24.2 build_system=python_pip arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   qwhex3b                      ^py-flit-core@3.10.1 build_system=python_pip arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   p5v7bz7                  ^py-pyproject-metadata@0.7.1 build_system=python_pip arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   umzowem              ^py-pip@24.3.1 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0
 -   fnqpbvj              ^py-wheel@0.45.1 build_system=generic arch=linux-ubuntu24.04-cascadelake %gcc@11.4.0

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
==> Installing ca-certificates-mozilla-2025-02-25-hn7wu5bnlcjm6wghmoyrqrvjfojrlhfu [3/94]
==> No binary for ca-certificates-mozilla-2025-02-25-hn7wu5bnlcjm6wghmoyrqrvjfojrlhfu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/50/50a6277ec69113f00c5fd45f09e8b97a4b3e32daa35d3a95ab30137a55386cef
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2025-02-25-hn7wu5bnlcjm6wghmoyrqrvjfojrlhfu
  Stage: 0.00s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2025-02-25-hn7wu5bnlcjm6wghmoyrqrvjfojrlhfu
==> Installing gmake-4.4.1-kgguczjew7zwqceth4bczqua4tgb3i3k [4/94]
==> No binary for gmake-4.4.1-kgguczjew7zwqceth4bczqua4tgb3i3k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-kgguczjew7zwqceth4bczqua4tgb3i3k
  Stage: 0.05s.  Install: 8.36s.  Post-install: 0.01s.  Total: 8.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-kgguczjew7zwqceth4bczqua4tgb3i3k
==> Installing boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2 [5/94]
==> No binary for boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2
  Stage: 15.21s.  Install: 1m 2.56s.  Post-install: 2.09s.  Total: 1m 19.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2
==> Installing util-macros-1.20.1-z4d33egykdz5eqkykabavbifqig7qt3z [6/94]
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
==> Installing openblas-0.3.29-kt2cfylumqsbpkq4nv4n5jglknyvvhwu [7/94]
==> No binary for openblas-0.3.29-kt2cfylumqsbpkq4nv4n5jglknyvvhwu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-kt2cfylumqsbpkq4nv4n5jglknyvvhwu
  Stage: 0.71s.  Edit: 0.00s.  Build: 3m 32.15s.  Install: 1.31s.  Post-install: 0.10s.  Total: 3m 34.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-0.3.29-kt2cfylumqsbpkq4nv4n5jglknyvvhwu
==> Installing libffi-3.4.6-gg5w25ebphaovrzypnpjilqapvad3sw5 [8/94]
==> No binary for libffi-3.4.6-gg5w25ebphaovrzypnpjilqapvad3sw5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-gg5w25ebphaovrzypnpjilqapvad3sw5
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.60s.  Build: 0.88s.  Install: 0.15s.  Post-install: 0.01s.  Total: 3.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libffi-3.4.6-gg5w25ebphaovrzypnpjilqapvad3sw5
==> Installing xz-5.6.3-2vh2jx4mrhaxosulcoeawrz7vyfixonl [9/94]
==> No binary for xz-5.6.3-2vh2jx4mrhaxosulcoeawrz7vyfixonl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a9/a95a49147b2dbb5487517acc0adcd77f9c2032cf00664eeae352405357d14a6c.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.6.3-2vh2jx4mrhaxosulcoeawrz7vyfixonl
  Stage: 0.21s.  Autoreconf: 0.00s.  Configure: 4.48s.  Build: 2.41s.  Install: 0.73s.  Post-install: 0.04s.  Total: 7.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/xz-5.6.3-2vh2jx4mrhaxosulcoeawrz7vyfixonl
==> Installing libiconv-1.17-j2vsn6vd2bvz4ozykgu4mfyozokxhvvz [10/94]
==> No binary for libiconv-1.17-j2vsn6vd2bvz4ozykgu4mfyozokxhvvz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-j2vsn6vd2bvz4ozykgu4mfyozokxhvvz
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.90s.  Build: 6.63s.  Install: 0.39s.  Post-install: 0.03s.  Total: 15.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libiconv-1.17-j2vsn6vd2bvz4ozykgu4mfyozokxhvvz
==> Installing zstd-1.5.6-u5yzw2aktrsqplsvy53baqpptjyefedq [11/94]
==> No binary for zstd-1.5.6-u5yzw2aktrsqplsvy53baqpptjyefedq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-u5yzw2aktrsqplsvy53baqpptjyefedq
  Stage: 0.05s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.23s.  Post-install: 0.01s.  Total: 12.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zstd-1.5.6-u5yzw2aktrsqplsvy53baqpptjyefedq
==> Installing libmd-1.1.0-v5j2ktdk3yq3k6hh6fvtftrfbqgrmaqv [12/94]
==> No binary for libmd-1.1.0-v5j2ktdk3yq3k6hh6fvtftrfbqgrmaqv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1b/1bd6aa42275313af3141c7cf2e5b964e8b1fd488025caf2f971f43b00776b332.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.1.0-v5j2ktdk3yq3k6hh6fvtftrfbqgrmaqv
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.07s.  Build: 0.74s.  Install: 0.15s.  Post-install: 0.01s.  Total: 3.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libmd-1.1.0-v5j2ktdk3yq3k6hh6fvtftrfbqgrmaqv
==> Installing libsigsegv-2.14-d6s3dfojavsv3rs7ypndqvp32gsj2gdx [13/94]
==> No binary for libsigsegv-2.14-d6s3dfojavsv3rs7ypndqvp32gsj2gdx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-d6s3dfojavsv3rs7ypndqvp32gsj2gdx
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.49s.  Build: 0.44s.  Install: 0.09s.  Post-install: 0.01s.  Total: 3.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-d6s3dfojavsv3rs7ypndqvp32gsj2gdx
==> Installing lz4-1.10.0-is7oqzsx3oqc3s57mv6dfmre2ed7dsaa [14/94]
==> No binary for lz4-1.10.0-is7oqzsx3oqc3s57mv6dfmre2ed7dsaa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-is7oqzsx3oqc3s57mv6dfmre2ed7dsaa
  Stage: 0.02s.  Edit: 0.00s.  Build: 5.80s.  Install: 0.06s.  Post-install: 0.01s.  Total: 5.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/lz4-1.10.0-is7oqzsx3oqc3s57mv6dfmre2ed7dsaa
==> Installing pcre2-10.44-l5p46qn43jy52ofyqvn3jmu3hu4nt4wt [15/94]
==> No binary for pcre2-10.44-l5p46qn43jy52ofyqvn3jmu3hu4nt4wt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-l5p46qn43jy52ofyqvn3jmu3hu4nt4wt
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 2.22s.  Build: 11.30s.  Install: 0.37s.  Post-install: 0.04s.  Total: 14.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pcre2-10.44-l5p46qn43jy52ofyqvn3jmu3hu4nt4wt
==> Installing pkgconf-2.3.0-aioutseyoos4l474v3hjtsrt5b6zr5tc [16/94]
==> No binary for pkgconf-2.3.0-aioutseyoos4l474v3hjtsrt5b6zr5tc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-aioutseyoos4l474v3hjtsrt5b6zr5tc
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 1.61s.  Build: 0.81s.  Install: 0.15s.  Post-install: 0.01s.  Total: 2.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pkgconf-2.3.0-aioutseyoos4l474v3hjtsrt5b6zr5tc
==> Installing numdiff-5.9.0-747jygmbhhbaxwvuilcyob2d3wjyjhwm [17/94]
==> No binary for numdiff-5.9.0-747jygmbhhbaxwvuilcyob2d3wjyjhwm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-747jygmbhhbaxwvuilcyob2d3wjyjhwm
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.42s.  Build: 0.13s.  Install: 0.27s.  Post-install: 0.01s.  Total: 2.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-747jygmbhhbaxwvuilcyob2d3wjyjhwm
==> Installing berkeley-db-18.1.40-2lnhu2bbiopbco6ylspziyczojuuukjt [18/94]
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
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 7.51s.  Build: 5.13s.  Install: 0.23s.  Post-install: 0.02s.  Total: 13.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-2lnhu2bbiopbco6ylspziyczojuuukjt
==> Installing zlib-ng-2.2.3-2l6hrljomjh3yoj2l5n3sdmou7o4eveg [19/94]
==> No binary for zlib-ng-2.2.3-2l6hrljomjh3yoj2l5n3sdmou7o4eveg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-2l6hrljomjh3yoj2l5n3sdmou7o4eveg
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 1.98s.  Build: 0.89s.  Install: 0.07s.  Post-install: 0.01s.  Total: 3.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.3-2l6hrljomjh3yoj2l5n3sdmou7o4eveg
==> Installing zlib-1.3.1-h5uqsp2s6fxiy3b6w7lebkuwyqdsyogm [20/94]
==> No binary for zlib-1.3.1-h5uqsp2s6fxiy3b6w7lebkuwyqdsyogm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-h5uqsp2s6fxiy3b6w7lebkuwyqdsyogm
  Stage: 0.03s.  Edit: 0.24s.  Build: 0.43s.  Install: 0.09s.  Post-install: 0.01s.  Total: 0.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1-h5uqsp2s6fxiy3b6w7lebkuwyqdsyogm
==> Installing diffutils-3.10-vjtqal6344tjjzhtqndotkxs6zzw473z [21/94]
==> No binary for diffutils-3.10-vjtqal6344tjjzhtqndotkxs6zzw473z found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-vjtqal6344tjjzhtqndotkxs6zzw473z
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 17.38s.  Build: 1.35s.  Install: 0.34s.  Post-install: 0.02s.  Total: 19.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/diffutils-3.10-vjtqal6344tjjzhtqndotkxs6zzw473z
==> Installing libbsd-0.12.2-howcml6mjw2c72dj5jtt6aafa6hp2mqs [22/94]
==> No binary for libbsd-0.12.2-howcml6mjw2c72dj5jtt6aafa6hp2mqs found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-howcml6mjw2c72dj5jtt6aafa6hp2mqs
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 3.70s.  Build: 1.00s.  Install: 0.18s.  Post-install: 0.04s.  Total: 4.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-howcml6mjw2c72dj5jtt6aafa6hp2mqs
==> Installing libpciaccess-0.17-zpovht6vax7wvzfauvo7e66tjenjtghr [23/94]
==> No binary for libpciaccess-0.17-zpovht6vax7wvzfauvo7e66tjenjtghr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-zpovht6vax7wvzfauvo7e66tjenjtghr
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.50s.  Build: 0.67s.  Install: 0.12s.  Post-install: 0.01s.  Total: 3.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-zpovht6vax7wvzfauvo7e66tjenjtghr
==> Installing ncurses-6.5-s26dkmmfqkmnaslvnuzp2qjwricpfhzj [24/94]
==> No binary for ncurses-6.5-s26dkmmfqkmnaslvnuzp2qjwricpfhzj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-s26dkmmfqkmnaslvnuzp2qjwricpfhzj
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 19.37s.  Build: 13.07s.  Install: 3.65s.  Post-install: 0.36s.  Total: 36.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ncurses-6.5-s26dkmmfqkmnaslvnuzp2qjwricpfhzj
==> Installing util-linux-uuid-2.40.4-76gmczyhptglqgatfz7c52i52jbegicz [25/94]
==> No binary for util-linux-uuid-2.40.4-76gmczyhptglqgatfz7c52i52jbegicz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5b/5b3b1435c02ba201ebaa5066bb391965a614b61721155dfb7f7b6569e95b0627.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.4-76gmczyhptglqgatfz7c52i52jbegicz
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 9.66s.  Build: 0.54s.  Install: 0.27s.  Post-install: 0.03s.  Total: 10.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.4-76gmczyhptglqgatfz7c52i52jbegicz
==> Installing swig-4.1.1-2zqpbse7dxwmgdtif7v4e2d7evr66f66 [26/94]
==> No binary for swig-4.1.1-2zqpbse7dxwmgdtif7v4e2d7evr66f66 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-2zqpbse7dxwmgdtif7v4e2d7evr66f66
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 3.67s.  Build: 3.94s.  Install: 1.84s.  Post-install: 0.11s.  Total: 9.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/swig-4.1.1-2zqpbse7dxwmgdtif7v4e2d7evr66f66
==> Installing libxml2-2.13.5-vh4j6shyo25mkkna6kjyyamkzyzb5cgx [27/94]
==> No binary for libxml2-2.13.5-vh4j6shyo25mkkna6kjyyamkzyzb5cgx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-vh4j6shyo25mkkna6kjyyamkzyzb5cgx/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-vh4j6shyo25mkkna6kjyyamkzyzb5cgx/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-vh4j6shyo25mkkna6kjyyamkzyzb5cgx
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 2.27s.  Build: 4.72s.  Install: 0.18s.  Post-install: 0.03s.  Total: 7.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxml2-2.13.5-vh4j6shyo25mkkna6kjyyamkzyzb5cgx
==> Installing pigz-2.8-7dyscyk2sy6h34lippxsoehgyewj7odr [28/94]
==> No binary for pigz-2.8-7dyscyk2sy6h34lippxsoehgyewj7odr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-7dyscyk2sy6h34lippxsoehgyewj7odr
  Stage: 0.01s.  Edit: 0.00s.  Build: 1.12s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pigz-2.8-7dyscyk2sy6h34lippxsoehgyewj7odr
==> Installing bzip2-1.0.8-fin5cxnurvi5s2ff4kad5ac5gqftebir [29/94]
==> No binary for bzip2-1.0.8-fin5cxnurvi5s2ff4kad5ac5gqftebir found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-fin5cxnurvi5s2ff4kad5ac5gqftebir
  Stage: 0.03s.  Install: 1.58s.  Post-install: 0.01s.  Total: 1.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-fin5cxnurvi5s2ff4kad5ac5gqftebir
==> Installing m4-1.4.19-vlblklewkfcasbree3pvicehacmdq4vy [30/94]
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
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 20.83s.  Build: 2.90s.  Install: 0.40s.  Post-install: 0.02s.  Total: 24.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/m4-1.4.19-vlblklewkfcasbree3pvicehacmdq4vy
==> Installing nghttp2-1.65.0-52nemw344nzgsdihuscigecy7ra7ealb [31/94]
==> No binary for nghttp2-1.65.0-52nemw344nzgsdihuscigecy7ra7ealb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8c/8ca4f2a77ba7aac20aca3e3517a2c96cfcf7c6b064ab7d4a0809e7e4e9eb9914.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.65.0-52nemw344nzgsdihuscigecy7ra7ealb
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 5.81s.  Build: 2.31s.  Install: 0.18s.  Post-install: 0.01s.  Total: 8.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nghttp2-1.65.0-52nemw344nzgsdihuscigecy7ra7ealb
==> Installing expat-2.7.0-ftt7n3lmonglimbpc56vlbtjui52kq53 [32/94]
==> No binary for expat-2.7.0-ftt7n3lmonglimbpc56vlbtjui52kq53 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/10/10f3e94896cd7f44de566cafa2e0e1f35e8df06d119b38d117c0e72d74a4b4b7.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.7.0-ftt7n3lmonglimbpc56vlbtjui52kq53
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 2.79s.  Build: 3.61s.  Install: 0.16s.  Post-install: 0.01s.  Total: 6.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/expat-2.7.0-ftt7n3lmonglimbpc56vlbtjui52kq53
==> Installing readline-8.2-kidhhqeggrmovf5oezach34clbdrxqyp [33/94]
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
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 3.29s.  Build: 1.05s.  Install: 0.09s.  Post-install: 0.02s.  Total: 4.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/readline-8.2-kidhhqeggrmovf5oezach34clbdrxqyp
==> Installing libedit-3.1-20240808-wmqmqvee4rceitjklxym7w2sehuz7th6 [34/94]
==> No binary for libedit-3.1-20240808-wmqmqvee4rceitjklxym7w2sehuz7th6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-wmqmqvee4rceitjklxym7w2sehuz7th6
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 3.08s.  Build: 1.57s.  Install: 0.15s.  Post-install: 0.01s.  Total: 4.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libedit-3.1-20240808-wmqmqvee4rceitjklxym7w2sehuz7th6
==> Installing cuda-11.6.2-czrzkduzfvw23t5m63rvvxrv5bno3447 [35/94]
==> No binary for cuda-11.6.2-czrzkduzfvw23t5m63rvvxrv5bno3447 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/99/99b7a73dcc52a52cef4c1fceb4a60c3015ac9b6404082c1677d9efdaba1d4593
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.6.2-czrzkduzfvw23t5m63rvvxrv5bno3447
  Stage: 7m 35.14s.  Install: 1m 10.57s.  Post-install: 5.67s.  Total: 8m 51.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-czrzkduzfvw23t5m63rvvxrv5bno3447
==> Installing tar-1.35-7akfwg3wft5fbo45njg2y6cmaaslj7tk [36/94]
==> No binary for tar-1.35-7akfwg3wft5fbo45njg2y6cmaaslj7tk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-7akfwg3wft5fbo45njg2y6cmaaslj7tk
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 43.91s.  Build: 2.11s.  Install: 0.30s.  Post-install: 0.01s.  Total: 46.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tar-1.35-7akfwg3wft5fbo45njg2y6cmaaslj7tk
==> Installing bison-3.8.2-y4gloh4tdfk76xuhqk2hxopybttzldwa [37/94]
==> No binary for bison-3.8.2-y4gloh4tdfk76xuhqk2hxopybttzldwa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-y4gloh4tdfk76xuhqk2hxopybttzldwa
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 16.83s.  Build: 1.53s.  Install: 0.61s.  Post-install: 0.05s.  Total: 19.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bison-3.8.2-y4gloh4tdfk76xuhqk2hxopybttzldwa
==> Installing gdbm-1.23-kp7kv5krpatuwrrd5lf7cauajv27yalx [38/94]
==> No binary for gdbm-1.23-kp7kv5krpatuwrrd5lf7cauajv27yalx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-kp7kv5krpatuwrrd5lf7cauajv27yalx
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.74s.  Build: 1.55s.  Install: 0.38s.  Post-install: 0.02s.  Total: 4.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gdbm-1.23-kp7kv5krpatuwrrd5lf7cauajv27yalx
==> Installing sqlite-3.46.0-fg5w22454t3oqmqq6nxakcc5ej7og7dl [39/94]
==> No binary for sqlite-3.46.0-fg5w22454t3oqmqq6nxakcc5ej7og7dl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-fg5w22454t3oqmqq6nxakcc5ej7og7dl
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 2.08s.  Build: 1m 0.75s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1m 3.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-fg5w22454t3oqmqq6nxakcc5ej7og7dl
==> Installing kokkos-nvcc-wrapper-4.5.01-deyzgu4dafzn4pgrdjjyvlbmb57oe5zj [40/94]
==> No binary for kokkos-nvcc-wrapper-4.5.01-deyzgu4dafzn4pgrdjjyvlbmb57oe5zj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e0/e0008c89d7f03ebbe31eb3c89d40fe529b4e4072b40331ae6b9d6599f02dff44.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.5.01-deyzgu4dafzn4pgrdjjyvlbmb57oe5zj
  Stage: 0.90s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.5.01-deyzgu4dafzn4pgrdjjyvlbmb57oe5zj
==> Installing hwloc-2.11.1-f524j2laddtt57s25eiya64vpuaq5hx7 [41/94]
==> No binary for hwloc-2.11.1-f524j2laddtt57s25eiya64vpuaq5hx7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-f524j2laddtt57s25eiya64vpuaq5hx7
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.46s.  Build: 5.54s.  Install: 0.45s.  Post-install: 0.08s.  Total: 13.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-f524j2laddtt57s25eiya64vpuaq5hx7
==> Installing gettext-0.23.1-ymz73zvm2dz4u2wle5fix4av36cka4mu [42/94]
==> No binary for gettext-0.23.1-ymz73zvm2dz4u2wle5fix4av36cka4mu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-ymz73zvm2dz4u2wle5fix4av36cka4mu
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 1m 16.95s.  Build: 1m 9.23s.  Install: 7.67s.  Post-install: 0.30s.  Total: 2m 34.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gettext-0.23.1-ymz73zvm2dz4u2wle5fix4av36cka4mu
==> Installing perl-5.40.0-y7ezn6ymzwnjjrgpbhtbugkgq3yhm2cb [43/94]
==> No binary for perl-5.40.0-y7ezn6ymzwnjjrgpbhtbugkgq3yhm2cb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-y7ezn6ymzwnjjrgpbhtbugkgq3yhm2cb/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-y7ezn6ymzwnjjrgpbhtbugkgq3yhm2cb/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-y7ezn6ymzwnjjrgpbhtbugkgq3yhm2cb
  Stage: 4.15s.  Configure: 33.14s.  Build: 25.01s.  Install: 15.31s.  Post-install: 0.43s.  Total: 1m 18.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/perl-5.40.0-y7ezn6ymzwnjjrgpbhtbugkgq3yhm2cb
==> Installing findutils-4.10.0-nzmbblpgar7kmurque5bc5m5meeiv4cm [44/94]
==> No binary for findutils-4.10.0-nzmbblpgar7kmurque5bc5m5meeiv4cm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-nzmbblpgar7kmurque5bc5m5meeiv4cm
  Stage: 1.06s.  Autoreconf: 0.00s.  Configure: 24.98s.  Build: 2.63s.  Install: 0.80s.  Post-install: 0.03s.  Total: 29.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/findutils-4.10.0-nzmbblpgar7kmurque5bc5m5meeiv4cm
==> Installing autoconf-2.72-jhps5qpxzyuw4ul6gfjoux6ukfj5yo27 [45/94]
==> No binary for autoconf-2.72-jhps5qpxzyuw4ul6gfjoux6ukfj5yo27 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-jhps5qpxzyuw4ul6gfjoux6ukfj5yo27
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.13s.  Install: 0.07s.  Post-install: 0.02s.  Total: 2.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/autoconf-2.72-jhps5qpxzyuw4ul6gfjoux6ukfj5yo27
==> Installing openssl-3.4.1-uc546r65cihetuyr64bqvv5yytwund5n [46/94]
==> No binary for openssl-3.4.1-uc546r65cihetuyr64bqvv5yytwund5n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/00/002a2d6b30b58bf4bea46c43bdd96365aaf8daa6c428782aa4feee06da197df3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.1-uc546r65cihetuyr64bqvv5yytwund5n
  Stage: 3.20s.  Install: 32.61s.  Post-install: 0.05s.  Total: 35.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssl-3.4.1-uc546r65cihetuyr64bqvv5yytwund5n
==> Installing libxcrypt-4.4.38-aft5wmhuit4wcy3zi4xpbkw3o56wiu4x [47/94]
==> No binary for libxcrypt-4.4.38-aft5wmhuit4wcy3zi4xpbkw3o56wiu4x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/80/80304b9c306ea799327f01d9a7549bdb28317789182631f1b54f4511b4206dd6.tar.xz
==> No patches needed for libxcrypt
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.38-aft5wmhuit4wcy3zi4xpbkw3o56wiu4x
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 2.95s.  Build: 1.52s.  Install: 0.14s.  Post-install: 0.02s.  Total: 5.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.38-aft5wmhuit4wcy3zi4xpbkw3o56wiu4x
==> Installing libtool-2.4.7-uo3ywutq32ek3qdgcbklpunzahyfapyb [48/94]
==> No binary for libtool-2.4.7-uo3ywutq32ek3qdgcbklpunzahyfapyb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-uo3ywutq32ek3qdgcbklpunzahyfapyb
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 3.45s.  Build: 0.91s.  Install: 0.22s.  Post-install: 0.02s.  Total: 5.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libtool-2.4.7-uo3ywutq32ek3qdgcbklpunzahyfapyb
==> Installing automake-1.16.5-hdo3nlhtihcu6hd34bf4hmngd7dhvr56 [49/94]
==> No binary for automake-1.16.5-hdo3nlhtihcu6hd34bf4hmngd7dhvr56 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-hdo3nlhtihcu6hd34bf4hmngd7dhvr56
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 1.19s.  Build: 0.21s.  Install: 0.09s.  Post-install: 0.03s.  Total: 2.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/automake-1.16.5-hdo3nlhtihcu6hd34bf4hmngd7dhvr56
==> Installing libevent-2.1.12-ak26dvwe3nurzuhl5cgmfmhu5hng6xol [50/94]
==> No binary for libevent-2.1.12-ak26dvwe3nurzuhl5cgmfmhu5hng6xol found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-ak26dvwe3nurzuhl5cgmfmhu5hng6xol
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 6.07s.  Build: 3.04s.  Install: 0.31s.  Post-install: 0.03s.  Total: 10.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ak26dvwe3nurzuhl5cgmfmhu5hng6xol
==> Installing krb5-1.21.3-bqyjyr4ssa2pmyd5tr7pkzjpsdt6ginf [51/94]
==> No binary for krb5-1.21.3-bqyjyr4ssa2pmyd5tr7pkzjpsdt6ginf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-bqyjyr4ssa2pmyd5tr7pkzjpsdt6ginf
  Stage: 1.94s.  Autoreconf: 0.00s.  Configure: 7.88s.  Build: 10.20s.  Install: 0.59s.  Post-install: 0.05s.  Total: 20.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/krb5-1.21.3-bqyjyr4ssa2pmyd5tr7pkzjpsdt6ginf
==> Installing python-3.13.2-dy4hgxjlh6vwcfdg6gy27hmyprnpyedx [52/94]
==> No binary for python-3.13.2-dy4hgxjlh6vwcfdg6gy27hmyprnpyedx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b8d79530e3b7c96a5cb2d40d431ddb512af4a563e863728d8713039aa50203f9.tgz
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.13.2-dy4hgxjlh6vwcfdg6gy27hmyprnpyedx
  Stage: 4.40s.  Configure: 17.95s.  Build: 14.24s.  Install: 3.80s.  Post-install: 1.23s.  Total: 41.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-3.13.2-dy4hgxjlh6vwcfdg6gy27hmyprnpyedx
==> Installing curl-8.11.1-ouzi2hpxew3zrwb2dvxrh6vamq5go6zo [53/94]
==> No binary for curl-8.11.1-ouzi2hpxew3zrwb2dvxrh6vamq5go6zo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-ouzi2hpxew3zrwb2dvxrh6vamq5go6zo
  Stage: 1.56s.  Autoreconf: 0.00s.  Configure: 10.85s.  Build: 4.96s.  Install: 0.37s.  Post-install: 0.02s.  Total: 17.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/curl-8.11.1-ouzi2hpxew3zrwb2dvxrh6vamq5go6zo
==> Installing numactl-2.0.18-f5ddahiw4cmkup5ymmehirea524rx2iq [54/94]
==> No binary for numactl-2.0.18-f5ddahiw4cmkup5ymmehirea524rx2iq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-f5ddahiw4cmkup5ymmehirea524rx2iq
  Stage: 0.60s.  Autoreconf: 3.18s.  Configure: 1.49s.  Build: 1.17s.  Install: 0.17s.  Post-install: 0.02s.  Total: 6.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numactl-2.0.18-f5ddahiw4cmkup5ymmehirea524rx2iq
==> Installing pmix-5.0.5-hagwc2pzasq7hpgcukrb3taqheb3dzci [55/94]
==> No binary for pmix-5.0.5-hagwc2pzasq7hpgcukrb3taqheb3dzci found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-hagwc2pzasq7hpgcukrb3taqheb3dzci
  Stage: 2.65s.  Autoreconf: 0.00s.  Configure: 12.11s.  Build: 39.55s.  Install: 1.83s.  Post-install: 0.09s.  Total: 56.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pmix-5.0.5-hagwc2pzasq7hpgcukrb3taqheb3dzci
==> Installing openssh-9.9p1-yf7774rcx5zsxyxkh2exqte2uanzcblf [56/94]
==> No binary for openssh-9.9p1-yf7774rcx5zsxyxkh2exqte2uanzcblf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-yf7774rcx5zsxyxkh2exqte2uanzcblf
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 20.67s.  Build: 2.99s.  Install: 0.23s.  Post-install: 0.03s.  Total: 24.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssh-9.9p1-yf7774rcx5zsxyxkh2exqte2uanzcblf
==> Installing python-venv-1.0-y3mqejvf7rgldsoktpbzeppdjqi2tctb [57/94]
==> No binary for python-venv-1.0-y3mqejvf7rgldsoktpbzeppdjqi2tctb found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-y3mqejvf7rgldsoktpbzeppdjqi2tctb
  Stage: 0.00s.  Install: 0.04s.  Post-install: 0.02s.  Total: 0.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-venv-1.0-y3mqejvf7rgldsoktpbzeppdjqi2tctb
==> Installing re2c-3.1-gqegepamsg2v6uf6xfndzq2gwiu7ssjr [58/94]
==> No binary for re2c-3.1-gqegepamsg2v6uf6xfndzq2gwiu7ssjr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-gqegepamsg2v6uf6xfndzq2gwiu7ssjr
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 2.33s.  Build: 14.31s.  Install: 0.21s.  Post-install: 0.10s.  Total: 17.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/re2c-3.1-gqegepamsg2v6uf6xfndzq2gwiu7ssjr
==> Installing esp-126-36pemctxzkfmy5uk2mlv5uwxanjz4gsn [59/94]
==> No binary for esp-126-36pemctxzkfmy5uk2mlv5uwxanjz4gsn found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP126-linux-x86_64.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-126-36pemctxzkfmy5uk2mlv5uwxanjz4gsn
  Stage: 1m 29.98s.  Install: 0.41s.  Post-install: 0.98s.  Total: 1m 31.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-126-36pemctxzkfmy5uk2mlv5uwxanjz4gsn
==> Installing cmake-3.31.6-652f3knydgyytaktxuv4mdknutinh6zc [60/94]
==> No binary for cmake-3.31.6-652f3knydgyytaktxuv4mdknutinh6zc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/65/653427f0f5014750aafff22727fb2aa60c6c732ca91808cfb78ce22ddd9e55f0.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.6-652f3knydgyytaktxuv4mdknutinh6zc
  Stage: 2.48s.  Bootstrap: 42.92s.  Build: 1m 50.43s.  Install: 2.28s.  Post-install: 1.95s.  Total: 2m 40.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cmake-3.31.6-652f3knydgyytaktxuv4mdknutinh6zc
==> Installing openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsifk [61/94]
==> No binary for openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsifk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsifk
  Stage: 8.18s.  Autoreconf: 0.00s.  Configure: 51.48s.  Build: 1m 33.36s.  Install: 9.68s.  Post-install: 0.40s.  Total: 2m 43.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsifk
==> Installing py-pip-24.3.1-umzowemulweuc3ltw2avd4toh3wskt7z [62/94]
==> No binary for py-pip-24.3.1-umzowemulweuc3ltw2avd4toh3wskt7z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-umzowemulweuc3ltw2avd4toh3wskt7z
  Stage: 0.86s.  Install: 1.88s.  Post-install: 0.13s.  Total: 2.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pip-24.3.1-umzowemulweuc3ltw2avd4toh3wskt7z
==> Installing ninja-1.12.1-g27rtorvlycgdxiz7n6rypjve63ni4t3 [63/94]
==> No binary for ninja-1.12.1-g27rtorvlycgdxiz7n6rypjve63ni4t3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-g27rtorvlycgdxiz7n6rypjve63ni4t3/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-g27rtorvlycgdxiz7n6rypjve63ni4t3/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-g27rtorvlycgdxiz7n6rypjve63ni4t3
  Stage: 1.42s.  Configure: 16.28s.  Install: 0.01s.  Post-install: 0.03s.  Total: 17.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ninja-1.12.1-g27rtorvlycgdxiz7n6rypjve63ni4t3
==> Installing googletest-1.15.2-dvwcdorjvcy3i6c5tfia4eggx2436fkd [64/94]
==> No binary for googletest-1.15.2-dvwcdorjvcy3i6c5tfia4eggx2436fkd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-dvwcdorjvcy3i6c5tfia4eggx2436fkd
  Stage: 0.59s.  Cmake: 0.28s.  Build: 11.49s.  Install: 0.05s.  Post-install: 0.03s.  Total: 12.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.2-dvwcdorjvcy3i6c5tfia4eggx2436fkd
==> Installing metis-5.1.0-dpvpaf4y542do2v5nl475csqgbpu2bbm [65/94]
==> No binary for metis-5.1.0-dpvpaf4y542do2v5nl475csqgbpu2bbm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-dpvpaf4y542do2v5nl475csqgbpu2bbm
  Stage: 1.31s.  Cmake: 0.37s.  Build: 1.44s.  Install: 0.07s.  Post-install: 0.02s.  Total: 3.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dpvpaf4y542do2v5nl475csqgbpu2bbm
==> Installing arborx-v1.1-mr7o2ibfskbzfeglga7edcc4vwprdomf [66/94]
==> No binary for arborx-v1.1-mr7o2ibfskbzfeglga7edcc4vwprdomf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-mr7o2ibfskbzfeglga7edcc4vwprdomf
  Stage: 0.49s.  Cmake: 0.14s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/arborx-v1.1-mr7o2ibfskbzfeglga7edcc4vwprdomf
==> Installing jsoncpp-1.9.6-uoiv7zgd6di43d5a6bmdjriowcky6gzh [67/94]
==> No binary for jsoncpp-1.9.6-uoiv7zgd6di43d5a6bmdjriowcky6gzh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-uoiv7zgd6di43d5a6bmdjriowcky6gzh
  Stage: 0.46s.  Cmake: 0.51s.  Build: 2.36s.  Install: 0.04s.  Post-install: 0.03s.  Total: 3.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-uoiv7zgd6di43d5a6bmdjriowcky6gzh
==> Installing libaec-1.0.6-nqw6t4psvkry7e4xt53hvadzv75xoutp [68/94]
==> No binary for libaec-1.0.6-nqw6t4psvkry7e4xt53hvadzv75xoutp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-nqw6t4psvkry7e4xt53hvadzv75xoutp
  Stage: 0.84s.  Cmake: 0.28s.  Build: 0.56s.  Install: 0.05s.  Post-install: 0.02s.  Total: 1.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libaec-1.0.6-nqw6t4psvkry7e4xt53hvadzv75xoutp
==> Installing netlib-lapack-3.12.1-7lsmzhlrymsoecv55tmffahwqtzcugxe [69/94]
==> No binary for netlib-lapack-3.12.1-7lsmzhlrymsoecv55tmffahwqtzcugxe found: installing from source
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
==> netlib-lapack: Successfully installed netlib-lapack-3.12.1-7lsmzhlrymsoecv55tmffahwqtzcugxe
  Stage: 2.64s.  Cmake: 3.51s.  Build: 1m 8.16s.  Install: 0.78s.  Post-install: 0.08s.  Total: 1m 15.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.1-7lsmzhlrymsoecv55tmffahwqtzcugxe
==> Installing snappy-1.2.1-ddepi53dukbssttsj3ut4m77nlqtw5ym [70/94]
==> No binary for snappy-1.2.1-ddepi53dukbssttsj3ut4m77nlqtw5ym found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-ddepi53dukbssttsj3ut4m77nlqtw5ym
  Stage: 0.65s.  Cmake: 1.64s.  Build: 1.18s.  Install: 0.02s.  Post-install: 0.01s.  Total: 3.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/snappy-1.2.1-ddepi53dukbssttsj3ut4m77nlqtw5ym
==> Installing parallel-netcdf-1.14.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hkh [71/94]
==> No binary for parallel-netcdf-1.14.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hkh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hkh
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 10.51s.  Build: 31.25s.  Install: 0.51s.  Post-install: 0.05s.  Total: 43.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hkh
==> Installing amgx-2.3.0-c5ywqzio6vvk2tzwfo53itaq6oqyditn [72/94]
==> No binary for amgx-2.3.0-c5ywqzio6vvk2tzwfo53itaq6oqyditn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-c5ywqzio6vvk2tzwfo53itaq6oqyditn
  Stage: 0.87s.  Cmake: 3.96s.  Build: 5m 26.76s.  Install: 2.84s.  Post-install: 4.43s.  Total: 5m 38.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/amgx-2.3.0-c5ywqzio6vvk2tzwfo53itaq6oqyditn
==> Installing hdf5-1.12.2-sf2b4k7wpisprs56khkhakwez6qzjta4 [73/94]
==> No binary for hdf5-1.12.2-sf2b4k7wpisprs56khkhakwez6qzjta4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-sf2b4k7wpisprs56khkhakwez6qzjta4
  Stage: 2.48s.  Cmake: 9.26s.  Build: 30.65s.  Install: 4.40s.  Post-install: 0.38s.  Total: 47.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-sf2b4k7wpisprs56khkhakwez6qzjta4
==> Installing py-setuptools-76.0.0-ex55avgiafwzgsmmf5zpc6fkzobzvfok [74/94]
==> No binary for py-setuptools-76.0.0-ex55avgiafwzgsmmf5zpc6fkzobzvfok found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/19/199466a166ff664970d0ee145839f5582cb9bca7a0a3a2e795b6a9cb2308e9c6.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-76.0.0-ex55avgiafwzgsmmf5zpc6fkzobzvfok
  Stage: 0.67s.  Install: 4.39s.  Post-install: 0.14s.  Total: 5.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-setuptools-76.0.0-ex55avgiafwzgsmmf5zpc6fkzobzvfok
==> Installing py-wheel-0.45.1-fnqpbvj2e4j37efx3zpajxo24mcoee5t [75/94]
==> No binary for py-wheel-0.45.1-fnqpbvj2e4j37efx3zpajxo24mcoee5t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/708e7481cc80179af0e556bbf0cc00b8444c7321e2700b8d8580231d13017248.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.45.1-fnqpbvj2e4j37efx3zpajxo24mcoee5t
  Stage: 0.50s.  Install: 3.94s.  Post-install: 0.03s.  Total: 4.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-wheel-0.45.1-fnqpbvj2e4j37efx3zpajxo24mcoee5t
==> Installing parmetis-4.0.3-wpe6ao5indampni2ymonc54vmyo6lpuq [76/94]
==> No binary for parmetis-4.0.3-wpe6ao5indampni2ymonc54vmyo6lpuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-wpe6ao5indampni2ymonc54vmyo6lpuq
  Stage: 2.14s.  Cmake: 0.83s.  Build: 1.17s.  Install: 0.06s.  Post-install: 0.03s.  Total: 4.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-wpe6ao5indampni2ymonc54vmyo6lpuq
==> Installing Tpmumps-3.0.4-zjuloc5go3dbw34aja4teicutnu52us7 [77/94]
==> No binary for Tpmumps-3.0.4-zjuloc5go3dbw34aja4teicutnu52us7 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-zjuloc5go3dbw34aja4teicutnu52us7
  Stage: 1.33s.  Autoreconf: 22.69s.  Configure: 2.20s.  Build: 11.60s.  Install: 0.08s.  Post-install: 0.02s.  Total: 38.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-zjuloc5go3dbw34aja4teicutnu52us7
==> Installing c-blosc-1.21.5-yblzg7cl26e23qcbqwjvjs4d6drqfxu2 [78/94]
==> No binary for c-blosc-1.21.5-yblzg7cl26e23qcbqwjvjs4d6drqfxu2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-yblzg7cl26e23qcbqwjvjs4d6drqfxu2
  Stage: 0.86s.  Cmake: 0.22s.  Build: 0.69s.  Install: 0.04s.  Post-install: 0.02s.  Total: 1.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-yblzg7cl26e23qcbqwjvjs4d6drqfxu2
==> Installing matio-1.5.26-dehgv3o5ghbvwdvazt7eeo3p7zuxzkn3 [79/94]
==> No binary for matio-1.5.26-dehgv3o5ghbvwdvazt7eeo3p7zuxzkn3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-dehgv3o5ghbvwdvazt7eeo3p7zuxzkn3
  Stage: 1.81s.  Autoreconf: 0.00s.  Configure: 3.62s.  Build: 14.47s.  Install: 0.12s.  Post-install: 0.04s.  Total: 20.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/matio-1.5.26-dehgv3o5ghbvwdvazt7eeo3p7zuxzkn3
==> Installing cgns-4.5.0-sfldam42ami3vb2tmrfsckjntnuyuboh [80/94]
==> No binary for cgns-4.5.0-sfldam42ami3vb2tmrfsckjntnuyuboh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c72355219318755ba0a8646a8e56ee1c138cf909c1d738d258d2774fa4b529e9.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/cgns/cgns-4.5-tk-private.patch
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.5.0-sfldam42ami3vb2tmrfsckjntnuyuboh
  Stage: 0.91s.  Cmake: 1.06s.  Build: 26.59s.  Install: 0.08s.  Post-install: 0.04s.  Total: 28.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.5.0-sfldam42ami3vb2tmrfsckjntnuyuboh
==> Installing py-flit-core-3.10.1-qwhex3bmufqkf7smj43jge4wpuv3gcv4 [81/94]
==> No binary for py-flit-core-3.10.1-qwhex3bmufqkf7smj43jge4wpuv3gcv4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/66/66e5b87874a0d6e39691f0e22f09306736b633548670ad3c09ec9db03c5662f7.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.10.1-qwhex3bmufqkf7smj43jge4wpuv3gcv4
  Stage: 0.41s.  Install: 0.50s.  Post-install: 0.02s.  Total: 0.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-flit-core-3.10.1-qwhex3bmufqkf7smj43jge4wpuv3gcv4
==> Installing meson-1.7.0-zmutzeakof376mf32rfwafabhoziofkt [82/94]
==> No binary for meson-1.7.0-zmutzeakof376mf32rfwafabhoziofkt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a6/a6ca46e2a11a0278bb6492ecd4e0520ff441b164ebfdef1e012b11beb848d26e.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.7.0-zmutzeakof376mf32rfwafabhoziofkt
  Stage: 1.26s.  Install: 1.60s.  Post-install: 0.09s.  Total: 3.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/meson-1.7.0-zmutzeakof376mf32rfwafabhoziofkt
==> Installing py-cython-3.0.11-lfnvk3vhjqrsqbtrb3lxeblqd47nlcze [83/94]
==> No binary for py-cython-3.0.11-lfnvk3vhjqrsqbtrb3lxeblqd47nlcze found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-lfnvk3vhjqrsqbtrb3lxeblqd47nlcze
  Stage: 0.90s.  Install: 2m 36.36s.  Post-install: 0.12s.  Total: 2m 37.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-cython-3.0.11-lfnvk3vhjqrsqbtrb3lxeblqd47nlcze
==> Installing ipopt-3.14.5-mowoyx3hkajk2rc7jbcclp5w7n3zs2bb [84/94]
==> No binary for ipopt-3.14.5-mowoyx3hkajk2rc7jbcclp5w7n3zs2bb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-mowoyx3hkajk2rc7jbcclp5w7n3zs2bb
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 4.25s.  Build: 1m 33.36s.  Install: 0.47s.  Post-install: 0.03s.  Total: 1m 38.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-mowoyx3hkajk2rc7jbcclp5w7n3zs2bb
==> Installing netcdf-c-4.9.2-lppzjekvpi5fdlg675hyxxawtvh6dcnw [85/94]
==> No binary for netcdf-c-4.9.2-lppzjekvpi5fdlg675hyxxawtvh6dcnw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-lppzjekvpi5fdlg675hyxxawtvh6dcnw
  Stage: 3.45s.  Autoreconf: 0.00s.  Configure: 9.23s.  Build: 10.99s.  Install: 0.60s.  Post-install: 0.04s.  Total: 24.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lppzjekvpi5fdlg675hyxxawtvh6dcnw
==> Installing py-packaging-24.2-h5h52polwtgerhm7ev5ychqar6fyswqt [86/94]
==> No binary for py-packaging-24.2-h5h52polwtgerhm7ev5ychqar6fyswqt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-h5h52polwtgerhm7ev5ychqar6fyswqt
  Stage: 15.58s.  Install: 0.51s.  Post-install: 0.02s.  Total: 16.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-packaging-24.2-h5h52polwtgerhm7ev5ychqar6fyswqt
==> Installing trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx [87/94]
==> No binary for trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-kgguczjew7zwqceth4bczqua4tgb3i3k/bin/make' '-j16'

6 errors found in build log:
     3727    [ 26%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_n_one_attr.c.o
     3728    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsi
             fk/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlk
             x23p -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23p
             c5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-j
             lkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lppzjekvpi5fd
             lg675hyxxawtvh6dcnw/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hkh/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_n_one_attr.c.o -MF CMakeFiles/exodu
             s.dir/src/deprecated/ex_put_n_one_attr.c.o.d -o CMakeFiles/exodus.
             dir/src/deprecated/ex_put_n_one_attr.c.o -c /tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spa
             ck-src/packages/seacas/libraries/exodus/src/deprecated/ex_put_n_on
             e_attr.c
     3729    [ 26%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /zz/zz_hash.c.o
     3730    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsifk/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwpr
             w27lkdqzzzsx/spack-build-jlkx23p/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lk
             dqzzzsx/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx
             23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4ao
             r7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27l
             kdqzzzsx/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23
             pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7
             wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdq
             zzzsx/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dpvpaf4y542do
             2v5nl475csqgbpu2bbm/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-wpe6
             ao5indampni2ymonc54vmyo6lpuq/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -h5uqsp2s6fxiy3b6w7lebkuwyqdsyogm/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/zz/zz_hash.c.o -MF
              CMakeFiles/zoltan.dir/zz/zz_hash.c.o.d -o CMakeFiles/zoltan.dir/z
             z/zz_hash.c.o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/
             zz/zz_hash.c
     3731    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-tv4atehxarozpuenqqqg4
             ytp6u44wen2/include/boost/math/special_functions/ellint_rj.hpp:22,
     3732                     from /tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/pamgen
             /rtcompiler/Registrar.C:14:
  >> 3733    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2/include/bo
             ost/math/tools/config.hpp:683:10: fatal error: cuda/std/array: No 
             such file or directory
     3734      683 | #include <cuda/std/array>
     3735          |          ^~~~~~~~~~~~~~~~
     3736    compilation terminated.
  >> 3737    make[2]: *** [packages/pamgen/src/CMakeFiles/pamgen.dir/build.make
             :558: packages/pamgen/src/CMakeFiles/pamgen.dir/__/rtcompiler/Regi
             strar.C.o] Error 1
     3738    make[2]: *** Waiting for unfinished jobs....
     3739    [ 26%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /zz/zz_map.c.o
     3740    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsifk/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwpr
             w27lkdqzzzsx/spack-build-jlkx23p/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lk
             dqzzzsx/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx
             23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4ao
             r7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27l
             kdqzzzsx/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23
             pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7
             wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdq
             zzzsx/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-dpvpaf4y542do
             2v5nl475csqgbpu2bbm/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-wpe6
             ao5indampni2ymonc54vmyo6lpuq/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -h5uqsp2s6fxiy3b6w7lebkuwyqdsyogm/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/zz/zz_map.c.o -MF 
             CMakeFiles/zoltan.dir/zz/zz_map.c.o.d -o CMakeFiles/zoltan.dir/zz/
             zz_map.c.o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-
             jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/zoltan/src/zz/
             zz_map.c
     3741    [ 26%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_n_side_set.c.o
     3742    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsi
             fk/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlk
             x23p -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23p
             c5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-j
             lkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lppzjekvpi5fd
             lg675hyxxawtvh6dcnw/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hkh/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_n_side_set.c.o -MF CMakeFiles/exodu
             s.dir/src/deprecated/ex_put_n_side_set.c.o.d -o CMakeFiles/exodus.
             dir/src/deprecated/ex_put_n_side_set.c.o -c /tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spa
             ck-src/packages/seacas/libraries/exodus/src/deprecated/ex_put_n_si
             de_set.c
     3743    [ 26%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_n_side_set_df.c.o

     ...

     3935    [ 27%] Building CXX object packages/seacas/applications/epu/CMakeF
             iles/epu.dir/EP_SystemInterface.C.o
     3936    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsi
             fk/bin/mpic++  -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw2
             7lkdqzzzsx/spack-src/packages/seacas/applications/epu -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27l
             kdqzzzsx/spack-src/packages/seacas/libraries/exodus/include -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7ww
             prw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/libraries/exodu
             s -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5g
             a4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/libraries/suplib_
             c -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5g
             a4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/libraries/suplib_
             cpp -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lppzjekvpi5fdlg675hyxxawtvh6
             dcnw/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-enfv7fuj7vg
             u3wkv2gd6bzjj5ayg7hkh/include -march=skylake-avx512 -mtune=skylake
             -avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_86  
             -O2 -g -DNDEBUG -std=c++17 -MD -MT packages/seacas/applications/ep
             u/CMakeFiles/epu.dir/EP_SystemInterface.C.o -MF CMakeFiles/epu.dir
             /EP_SystemInterface.C.o.d -o CMakeFiles/epu.dir/EP_SystemInterface
             .C.o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23
             pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/applications/
             epu/EP_SystemInterface.C
     3937    [ 27%] Linking CXX shared library libkokkoscore.so
     3938    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/kokkos/core/src
              && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/cmake-3.31.6-652f3knydgyytaktxuv4mdknutinh6zc/bin/cm
             ake -E cmake_link_script CMakeFiles/kokkoscore.dir/link.txt --verb
             ose=1
     3939    nvlink fatal   : Could not open input file '/usr/lib/x86_64-linux-
             gnu/librt.a'
     3940    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsifk/bin/mpic+
             + -fPIC  -march=skylake-avx512 -mtune=skylake-avx512  -extended-la
             mbda -Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -DKOK
             KOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 -arch=s
             m_86 -Wl,--dependency-file=CMakeFiles/kokkoscore.dir/link.d -share
             d -Wl,-soname,libkokkoscore.so.15 -o libkokkoscore.so.15.0 CMakeFi
             les/kokkoscore.dir/impl/Kokkos_CPUDiscovery.cpp.o CMakeFiles/kokko
             score.dir/impl/Kokkos_Command_Line_Parsing.cpp.o CMakeFiles/kokkos
             core.dir/impl/Kokkos_Core.cpp.o CMakeFiles/kokkoscore.dir/impl/Kok
             kos_Error.cpp.o CMakeFiles/kokkoscore.dir/impl/Kokkos_ExecPolicy.c
             pp.o CMakeFiles/kokkoscore.dir/impl/Kokkos_HostBarrier.cpp.o CMake
             Files/kokkoscore.dir/impl/Kokkos_HostSpace.cpp.o CMakeFiles/kokkos
             core.dir/impl/Kokkos_HostSpace_deepcopy.cpp.o CMakeFiles/kokkoscor
             e.dir/impl/Kokkos_HostThreadTeam.cpp.o CMakeFiles/kokkoscore.dir/i
             mpl/Kokkos_MemoryPool.cpp.o CMakeFiles/kokkoscore.dir/impl/Kokkos_
             MemorySpace.cpp.o CMakeFiles/kokkoscore.dir/impl/Kokkos_Profiling.
             cpp.o CMakeFiles/kokkoscore.dir/impl/Kokkos_SharedAlloc.cpp.o CMak
             eFiles/kokkoscore.dir/impl/Kokkos_Spinwait.cpp.o CMakeFiles/kokkos
             core.dir/impl/Kokkos_Stacktrace.cpp.o CMakeFiles/kokkoscore.dir/im
             pl/Kokkos_hwloc.cpp.o CMakeFiles/kokkoscore.dir/Cuda/Kokkos_CudaSp
             ace.cpp.o CMakeFiles/kokkoscore.dir/Cuda/Kokkos_Cuda_Instance.cpp.
             o CMakeFiles/kokkoscore.dir/Cuda/Kokkos_Cuda_Task.cpp.o CMakeFiles
             /kokkoscore.dir/Serial/Kokkos_Serial.cpp.o CMakeFiles/kokkoscore.d
             ir/Serial/Kokkos_Serial_Task.cpp.o CMakeFiles/kokkoscore.dir/__/__
             /tpls/desul/src/Lock_Array_CUDA.cpp.o  -Wl,-rpath,/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-
             2.11.1-f524j2laddtt57s25eiya64vpuaq5hx7/lib:::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::: /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-czrz
             kduzfvw23t5m63rvvxrv5bno3447/lib64/libcufft.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6
             .2-czrzkduzfvw23t5m63rvvxrv5bno3447/lib64/libcublas.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c
             uda-11.6.2-czrzkduzfvw23t5m63rvvxrv5bno3447/lib64/libcublasLt.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/cuda-11.6.2-czrzkduzfvw23t5m63rvvxrv5bno3447/lib64/libcul
             ibos.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascad
             elake/gcc-11.4.0/cuda-11.6.2-czrzkduzfvw23t5m63rvvxrv5bno3447/lib6
             4/libcudart.so -ldl /usr/lib/x86_64-linux-gnu/librt.a /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hw
             loc-2.11.1-f524j2laddtt57s25eiya64vpuaq5hx7/lib/libhwloc.so /usr/l
             ib/x86_64-linux-gnu/libdl.a
  >> 3941    make[2]: *** [packages/kokkos/core/src/CMakeFiles/kokkoscore.dir/b
             uild.make:448: packages/kokkos/core/src/libkokkoscore.so.15.0] Err
             or 1
     3942    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p
             '
  >> 3943    make[1]: *** [CMakeFiles/Makefile2:6590: packages/kokkos/core/src/
             CMakeFiles/kokkoscore.dir/all] Error 2
     3944    make[1]: *** Waiting for unfinished jobs....
     3945    [ 27%] Building CXX object packages/seacas/applications/epu/CMakeF
             iles/epu.dir/epu.C.o
     3946    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsi
             fk/bin/mpic++  -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw2
             7lkdqzzzsx/spack-src/packages/seacas/applications/epu -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27l
             kdqzzzsx/spack-src/packages/seacas/libraries/exodus/include -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7ww
             prw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/libraries/exodu
             s -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5g
             a4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/libraries/suplib_
             c -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5g
             a4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/libraries/suplib_
             cpp -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lppzjekvpi5fdlg675hyxxawtvh6
             dcnw/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-enfv7fuj7vg
             u3wkv2gd6bzjj5ayg7hkh/include -march=skylake-avx512 -mtune=skylake
             -avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_86  
             -O2 -g -DNDEBUG -std=c++17 -MD -MT packages/seacas/applications/ep
             u/CMakeFiles/epu.dir/epu.C.o -MF CMakeFiles/epu.dir/epu.C.o.d -o C
             MakeFiles/epu.dir/epu.C.o -c /tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages
             /seacas/applications/epu/epu.C
     3947    [ 27%] Building CXX object packages/seacas/libraries/aprepro_lib/C
             MakeFiles/aprepro_lib.dir/apr_builtin.cc.o
     3948    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/librarie
             s/aprepro_lib && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneu
             azqsifk/bin/mpic++ -DEXODUS_SUPPORT -Daprepro_lib_EXPORTS -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwpr
             w27lkdqzzzsx/spack-build-jlkx23p -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/pa
             ckages/seacas/libraries/aprepro_lib -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src
             /packages/seacas/libraries/exodus/include -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spa
             ck-build-jlkx23p/packages/seacas/libraries/exodus -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4
             .0/netcdf-c-4.9.2-lppzjekvpi5fdlg675hyxxawtvh6dcnw/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/parallel-netcdf-1.14.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hk
             h/include -march=skylake-avx512 -mtune=skylake-avx512  -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -std
             =c++17 -fPIC -MD -MT packages/seacas/libraries/aprepro_lib/CMakeFi
             les/aprepro_lib.dir/apr_builtin.cc.o -MF CMakeFiles/aprepro_lib.di
             r/apr_builtin.cc.o.d -o CMakeFiles/aprepro_lib.dir/apr_builtin.cc.
             o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5
             ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/libraries/aprepr
             o_lib/apr_builtin.cc
     3949    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p
             '
  >> 3950    make[1]: *** [CMakeFiles/Makefile2:9020: packages/pamgen/src/CMake
             Files/pamgen.dir/all] Error 2
     3951    [ 27%] Building CXX object packages/seacas/libraries/aprepro_lib/C
             MakeFiles/aprepro_lib.dir/apr_units.cc.o
     3952    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/librarie
             s/aprepro_lib && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneu
             azqsifk/bin/mpic++ -DEXODUS_SUPPORT -Daprepro_lib_EXPORTS -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwpr
             w27lkdqzzzsx/spack-build-jlkx23p -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/pa
             ckages/seacas/libraries/aprepro_lib -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src
             /packages/seacas/libraries/exodus/include -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spa
             ck-build-jlkx23p/packages/seacas/libraries/exodus -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4
             .0/netcdf-c-4.9.2-lppzjekvpi5fdlg675hyxxawtvh6dcnw/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/parallel-netcdf-1.14.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hk
             h/include -march=skylake-avx512 -mtune=skylake-avx512  -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -std
             =c++17 -fPIC -MD -MT packages/seacas/libraries/aprepro_lib/CMakeFi
             les/aprepro_lib.dir/apr_units.cc.o -MF CMakeFiles/aprepro_lib.dir/
             apr_units.cc.o.d -o CMakeFiles/aprepro_lib.dir/apr_units.cc.o -c /
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor
             7wwprw27lkdqzzzsx/spack-src/packages/seacas/libraries/aprepro_lib/
             apr_units.cc
     3953    [ 27%] Building CXX object packages/seacas/applications/epu/CMakeF
             iles/pepu.dir/EP_SystemInterface.C.o
     3954    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsi
             fk/bin/mpic++ -DSEACAS_HAVE_MPI -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-j
             lkx23p -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx2
             3pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/applications
             /epu -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23p
             c5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-j
             lkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seaca
             s/libraries/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/
             libraries/suplib_c -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/
             libraries/suplib_cpp -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lppzjekvpi5
             fdlg675hyxxawtvh6dcnw/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1
             .14.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hkh/include -march=skylake-avx5
             12 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures-t
             his -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -MD -MT packages/seaca
             s/applications/epu/CMakeFiles/pepu.dir/EP_SystemInterface.C.o -MF 
             CMakeFiles/pepu.dir/EP_SystemInterface.C.o.d -o CMakeFiles/pepu.di
             r/EP_SystemInterface.C.o -c /tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/
             seacas/applications/epu/EP_SystemInterface.C
     3955    [ 27%] Building CXX object packages/seacas/applications/epu/CMakeF
             iles/pepu.dir/pepu.C.o
     3956    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsi
             fk/bin/mpic++ -DSEACAS_HAVE_MPI -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-j
             lkx23p -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx2
             3pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/applications
             /epu -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23p
             c5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-j
             lkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seaca
             s/libraries/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/
             libraries/suplib_c -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-src/packages/seacas/
             libraries/suplib_cpp -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lppzjekvpi5
             fdlg675hyxxawtvh6dcnw/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1
             .14.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hkh/include -march=skylake-avx5
             12 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures-t
             his -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -MD -MT packages/seaca
             s/applications/epu/CMakeFiles/pepu.dir/pepu.C.o -MF CMakeFiles/pep
             u.dir/pepu.C.o.d -o CMakeFiles/pepu.dir/pepu.C.o -c /tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqz
             zzsx/spack-src/packages/seacas/applications/epu/pepu.C

     ...

     4025    [ 27%] Linking CXX executable pepu
     4026    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga
             4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/cmake-3.31.6-652f3knydgyytaktxuv4mdknutinh6z
             c/bin/cmake -E cmake_link_script CMakeFiles/pepu.dir/link.txt --ve
             rbose=1
     4027    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.6-chjnk2edxxirjnrilk3eopneuazqsifk/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -Wl,--depen
             dency-file=CMakeFiles/pepu.dir/link.d CMakeFiles/pepu.dir/EP_Exodu
             sFile.C.o CMakeFiles/pepu.dir/EP_Internals.C.o CMakeFiles/pepu.dir
             /EP_ParallelDisks.C.o CMakeFiles/pepu.dir/EP_SystemInterface.C.o C
             MakeFiles/pepu.dir/pepu.C.o -o pepu  -Wl,-rpath,/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx
             /spack-build-jlkx23p/packages/seacas/libraries/exodus:/projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ne
             tcdf-c-4.9.2-lppzjekvpi5fdlg675hyxxawtvh6dcnw/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parall
             el-netcdf-1.14.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hkh/lib:/tmp/hansen/
             spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkd
             qzzzsx/spack-build-jlkx23p/packages/seacas/libraries/suplib_c:/tmp
             /hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7ww
             prw27lkdqzzzsx/spack-build-jlkx23p/packages/seacas/libraries/supli
             b_cpp: ../../libraries/exodus/libexodus.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c
             -4.9.2-lppzjekvpi5fdlg675hyxxawtvh6dcnw/lib/libnetcdf.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0
             /parallel-netcdf-1.14.0-enfv7fuj7vgu3wkv2gd6bzjj5ayg7hkh/lib/libpn
             etcdf.so ../../libraries/suplib_c/libsuplib_c.so.15.0 ../../librar
             ies/suplib_cpp/libsuplib_cpp.so.15.0
     4028    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p
             '
     4029    [ 27%] Built target pepu
     4030    make[1]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-jlkx23p
             '
  >> 4031    make: *** [Makefile:169: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx/spack-build-out.txt

==> Warning: Skipping build of platoanalyze-develop-u3723b4j7owqhg6d2jhyz7xz2nmljqqi since trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx failed
==> Warning: Skipping build of morphormtests-main-loyse4z47mkkxd4m23pdxl2yv4gbv2mv since platoanalyze-develop-u3723b4j7owqhg6d2jhyz7xz2nmljqqi failed
==> Warning: Skipping build of platoengine-develop-2ka5hrvsj5v4cmwwprqbegyl6qtzpidd since trilinos-15.0.0-jlkx23pc5ga4aor7wwprw27lkdqzzzsx failed
==> Installing py-pyproject-metadata-0.7.1-p5v7bz74gylty6rmngl5ok66p43f5cys [88/94]
==> No binary for py-pyproject-metadata-0.7.1-p5v7bz74gylty6rmngl5ok66p43f5cys found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-p5v7bz74gylty6rmngl5ok66p43f5cys
  Stage: 0.36s.  Install: 0.66s.  Post-install: 0.02s.  Total: 1.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-p5v7bz74gylty6rmngl5ok66p43f5cys
==> Installing py-meson-python-0.16.0-7w65gmim7glnjyedamzixcpd6m6tyqck [89/94]
==> No binary for py-meson-python-0.16.0-7w65gmim7glnjyedamzixcpd6m6tyqck found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-7w65gmim7glnjyedamzixcpd6m6tyqck
  Stage: 0.39s.  Install: 1.00s.  Post-install: 0.02s.  Total: 1.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-7w65gmim7glnjyedamzixcpd6m6tyqck
==> Installing py-numpy-2.2.4-l6skaoa4zmprhmnuojpnoixva7jtbj74 [90/94]
==> No binary for py-numpy-2.2.4-l6skaoa4zmprhmnuojpnoixva7jtbj74 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9ba03692a45d3eef66559efe1d1096c4b9b75c0986b5dff5530c378fb8331d4f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.4-l6skaoa4zmprhmnuojpnoixva7jtbj74
  Stage: 3.29s.  Install: 44.33s.  Post-install: 0.23s.  Total: 47.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-numpy-2.2.4-l6skaoa4zmprhmnuojpnoixva7jtbj74
==> Installing nlopt-2.9.1-vxqngmfdqxknppirdlzr3fhp67zvom76 [91/94]
==> No binary for nlopt-2.9.1-vxqngmfdqxknppirdlzr3fhp67zvom76 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-vxqngmfdqxknppirdlzr3fhp67zvom76
  Stage: 0.78s.  Cmake: 1.48s.  Build: 5.44s.  Install: 0.05s.  Post-install: 0.03s.  Total: 7.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nlopt-2.9.1-vxqngmfdqxknppirdlzr3fhp67zvom76
==> Error: morphormtests-main-loyse4z47mkkxd4m23pdxl2yv4gbv2mv: Package was not installed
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
