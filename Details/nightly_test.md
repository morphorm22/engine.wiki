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
Updating files:  53% (133/250)Updating files:  54% (135/250)Updating files:  55% (138/250)Updating files:  56% (140/250)Updating files:  57% (143/250)Updating files:  58% (145/250)Updating files:  59% (148/250)Updating files:  60% (150/250)Updating files:  61% (153/250)Updating files:  62% (155/250)Updating files:  63% (158/250)Updating files:  64% (160/250)Updating files:  65% (163/250)Updating files:  66% (165/250)Updating files:  67% (168/250)Updating files:  68% (170/250)Updating files:  69% (173/250)Updating files:  70% (175/250)Updating files:  71% (178/250)Updating files:  72% (180/250)Updating files:  73% (183/250)Updating files:  74% (185/250)Updating files:  75% (188/250)Updating files:  76% (190/250)Updating files:  77% (193/250)Updating files:  78% (195/250)Updating files:  79% (198/250)Updating files:  80% (200/250)Updating files:  80% (202/250)Updating files:  81% (203/250)Updating files:  82% (205/250)Updating files:  83% (208/250)Updating files:  84% (210/250)Updating files:  85% (213/250)Updating files:  86% (215/250)Updating files:  87% (218/250)Updating files:  88% (220/250)Updating files:  89% (223/250)Updating files:  90% (225/250)Updating files:  91% (228/250)Updating files:  92% (230/250)Updating files:  93% (233/250)Updating files:  94% (235/250)Updating files:  95% (238/250)Updating files:  96% (240/250)Updating files:  97% (243/250)Updating files:  98% (245/250)Updating files:  99% (248/250)Updating files: 100% (250/250)Updating files: 100% (250/250), done.
+ git clone git@github.com:kkmaute/moris
Cloning into 'moris'...
+ cd engine/share/spack-repo
+ cp -r ./plato /projects/NT_Morph/spack/var/spack/repos/plato
+ source ./spack/share/spack/setup-env.sh
++ '[' -n '' ']'
++ export _sp_initializing=true
++ _sp_initializing=true
+++ _spack_determine_shell
+++ '[' -f /proc/151019/exe ']'
++++ readlink /proc/151019/exe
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
+ echo '{"schemaVersion":1,"label":"Today is","message":"Wed Feb  5 01:05:49 AM MST 2025","color":"blue"}'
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
 -   3adxui7  morphormtests@main%gcc@13.3.0+analyze_tests~cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   tpwhzpd      ^cmake@3.31.5%gcc@13.3.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   2wzbqyo          ^curl@8.11.1%gcc@13.3.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   uoxglso              ^nghttp2@1.64.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6v2qadf                  ^diffutils@3.10%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   q4idqy3              ^openssl@3.4.0%gcc@13.3.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   hvpxjfn                  ^ca-certificates-mozilla@2023-05-30%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   mffrzfn          ^ncurses@6.5%gcc@13.3.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   o3xzypa          ^zlib-ng@2.2.3%gcc@13.3.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rhsgb5n      ^esp@121Lin%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   oms6wui          ^python@3.11.7%gcc@13.3.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   djorv77              ^bzip2@1.0.8%gcc@13.3.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   qvkpm46              ^expat@2.6.4%gcc@13.3.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ytcz4ko                  ^libbsd@0.12.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   nylt733                      ^libmd@1.0.4%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ulc4exl              ^gdbm@1.23%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   d6yxwm2              ^gettext@0.23.1%gcc@13.3.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   n4czbqu                  ^libiconv@1.17%gcc@13.3.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   zugwhdr                  ^libxml2@2.13.5%gcc@13.3.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   raoxj7q                  ^tar@1.35%gcc@13.3.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   wyvevqq                      ^pigz@2.8%gcc@13.3.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   u5oxd77              ^libffi@3.4.6%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ahju5hg              ^libxcrypt@4.4.35%gcc@13.3.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   f26oy66              ^readline@8.2%gcc@13.3.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   6del57x              ^sqlite@3.46.0%gcc@13.3.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   errth5i              ^util-linux-uuid@2.40.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wg4igeg              ^xz@5.4.6%gcc@13.3.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   mi5pqrt      ^gcc-runtime@13.3.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  mlmhqga      ^glibc@2.39%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   w43cvh3      ^gmake@4.4.1%gcc@13.3.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   byp5zkl      ^hdf5@1.12.2%gcc@13.3.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   p2r3jyg          ^openmpi@5.0.6%gcc@13.3.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   v2fsqtp              ^autoconf@2.72%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   t5mbqu2                  ^m4@1.4.19%gcc@13.3.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   lhn4zkk                      ^libsigsegv@2.14%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cbv66qh              ^automake@1.16.5%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   b7oenhq              ^hwloc@2.11.1%gcc@13.3.0~cairo~cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   ocf4yqv                  ^libpciaccess@0.17%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ndcpx2a                      ^util-macros@1.20.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qipgsem              ^libevent@2.1.12%gcc@13.3.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wfkcgmf              ^libtool@2.4.7%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   q7jevm4                  ^findutils@4.10.0%gcc@13.3.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   rssqb6d              ^numactl@2.0.18%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   xzxi4zi              ^openssh@9.9p1%gcc@13.3.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   52lrosc                  ^krb5@1.21.3%gcc@13.3.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ctuqbp5                      ^bison@3.8.2%gcc@13.3.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   srbaouj                  ^libedit@3.1-20240808%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2i2lt4q              ^perl@5.40.0%gcc@13.3.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   eezqhgs                  ^berkeley-db@18.1.40%gcc@13.3.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   7o5vmee              ^pmix@5.0.5%gcc@13.3.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   m4kyy5t          ^pkgconf@2.3.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   i5bv67c      ^numdiff@5.9.0%gcc@13.3.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3ypbjab      ^platoanalyze@develop%gcc@13.3.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   6zuqbjg          ^arborx@v1.1%gcc@13.3.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   m76werl          ^netlib-lapack@3.12.1%gcc@13.3.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake
 -   n2mbt7f          ^trilinos@15.0.0%gcc@13.3.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   o4s4miz              ^cgns@4.5.0%gcc@13.3.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   l7pgca6              ^matio@1.5.26%gcc@13.3.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5jrfz2i              ^metis@5.1.0%gcc@13.3.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   tp4j5fa              ^netcdf-c@4.9.2%gcc@13.3.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   pu4sgwi                  ^c-blosc@1.21.5%gcc@13.3.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   2xdtx3w                      ^lz4@1.10.0%gcc@13.3.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   syylkt3                      ^snappy@1.2.1%gcc@13.3.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   hclviln                  ^libaec@1.0.6%gcc@13.3.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   ign6kmk                  ^zstd@1.5.6%gcc@13.3.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   mlfgg64              ^openblas@0.3.29%gcc@13.3.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   y5ykacf              ^parallel-netcdf@1.14.0%gcc@13.3.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   clgrksg              ^parmetis@4.0.3%gcc@13.3.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   uirntur              ^zlib@1.3.1%gcc@13.3.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   hypp2nv      ^platoengine@develop%gcc@13.3.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   ve2lolg          ^boost@1.87.0%gcc@13.3.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   nqtd55r          ^googletest@1.15.2%gcc@13.3.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   kfqfv7y          ^ipopt@3.14.5%gcc@13.3.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sotybgc              ^Tpmumps@3.0.4%gcc@13.3.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   gfpmlu6          ^jsoncpp@1.9.6%gcc@13.3.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   4beohre          ^nlopt@2.9.1%gcc@13.3.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   l23vg35              ^python-venv@1.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   px23zok              ^swig@4.1.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   73du2tv                  ^pcre2@10.44%gcc@13.3.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   a6vg7j7          ^py-numpy@2.2.2%gcc@13.3.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   wrxbkcx              ^py-cython@3.0.11%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   53nuoiz                  ^py-setuptools@75.8.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   efbtjum              ^py-meson-python@0.16.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   b7vcv3j                  ^meson@1.5.1%gcc@13.3.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   omycjqz                      ^ninja@1.12.1%gcc@13.3.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   7rzxqb3                          ^re2c@3.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5cz6mjf                  ^py-packaging@24.2%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   2ljgf2o                      ^py-flit-core@3.9.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   lt4dsfq                  ^py-pyproject-metadata@0.7.1%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   x6u3ku4              ^py-pip@24.3.1%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   nl35hsj              ^py-wheel@0.41.2%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
[+] /usr (external glibc-2.39-mlmhqgapfeu3tlvvanpyy3fkm3nrrxdg)
==> Installing gcc-runtime-13.3.0-mi5pqrtjde7dskq2krinjmuq2lvk223v [2/91]
==> No binary for gcc-runtime-13.3.0-mi5pqrtjde7dskq2krinjmuq2lvk223v found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-13.3.0-mi5pqrtjde7dskq2krinjmuq2lvk223v
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.05s.  Total: 0.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gcc-runtime-13.3.0-mi5pqrtjde7dskq2krinjmuq2lvk223v
==> Installing gmake-4.4.1-w43cvh3k6n4ibzimyh7cojnjwka5wu4h [3/91]
==> No binary for gmake-4.4.1-w43cvh3k6n4ibzimyh7cojnjwka5wu4h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-w43cvh3k6n4ibzimyh7cojnjwka5wu4h
  Stage: 0.79s.  Install: 9.05s.  Post-install: 0.01s.  Total: 9.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gmake-4.4.1-w43cvh3k6n4ibzimyh7cojnjwka5wu4h
==> Installing boost-1.87.0-ve2lolggkuoonr3v4kpy2mktg2olet6l [4/91]
==> No binary for boost-1.87.0-ve2lolggkuoonr3v4kpy2mktg2olet6l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Fetching https://mirror.spack.io/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-ve2lolggkuoonr3v4kpy2mktg2olet6l
  Stage: 32.93s.  Install: 1m 5.15s.  Post-install: 2.14s.  Total: 1m 40.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.87.0-ve2lolggkuoonr3v4kpy2mktg2olet6l
==> Installing ca-certificates-mozilla-2023-05-30-hvpxjfnqh4vah4a5gghkfbweamkkdeat [5/91]
==> No binary for ca-certificates-mozilla-2023-05-30-hvpxjfnqh4vah4a5gghkfbweamkkdeat found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-hvpxjfnqh4vah4a5gghkfbweamkkdeat
  Stage: 1.59s.  Install: 0.00s.  Post-install: 0.00s.  Total: 1.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ca-certificates-mozilla-2023-05-30-hvpxjfnqh4vah4a5gghkfbweamkkdeat
==> Installing berkeley-db-18.1.40-eezqhgs57ussjrddisxtmtvxel6dm2jl [6/91]
==> No binary for berkeley-db-18.1.40-eezqhgs57ussjrddisxtmtvxel6dm2jl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-eezqhgs57ussjrddisxtmtvxel6dm2jl
  Stage: 4.78s.  Autoreconf: 0.00s.  Configure: 7.85s.  Build: 5.72s.  Install: 0.23s.  Post-install: 0.02s.  Total: 18.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/berkeley-db-18.1.40-eezqhgs57ussjrddisxtmtvxel6dm2jl
==> Installing numdiff-5.9.0-i5bv67cqklzhwktits7ce5pbtqoxdpct [7/91]
==> No binary for numdiff-5.9.0-i5bv67cqklzhwktits7ce5pbtqoxdpct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-i5bv67cqklzhwktits7ce5pbtqoxdpct
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 2.55s.  Build: 0.14s.  Install: 0.26s.  Post-install: 0.01s.  Total: 3.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numdiff-5.9.0-i5bv67cqklzhwktits7ce5pbtqoxdpct
==> Installing zstd-1.5.6-ign6kmk64zgvkqgq3ubu7a5nzisb2y6h [8/91]
==> No binary for zstd-1.5.6-ign6kmk64zgvkqgq3ubu7a5nzisb2y6h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-ign6kmk64zgvkqgq3ubu7a5nzisb2y6h
  Stage: 0.72s.  Edit: 0.00s.  Build: 0.00s.  Install: 15.54s.  Post-install: 0.01s.  Total: 16.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zstd-1.5.6-ign6kmk64zgvkqgq3ubu7a5nzisb2y6h
==> Installing libffi-3.4.6-u5oxd772vbx7s4edujqf2zeu76nuo35i [9/91]
==> No binary for libffi-3.4.6-u5oxd772vbx7s4edujqf2zeu76nuo35i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-u5oxd772vbx7s4edujqf2zeu76nuo35i
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 2.62s.  Build: 1.02s.  Install: 0.15s.  Post-install: 0.01s.  Total: 4.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libffi-3.4.6-u5oxd772vbx7s4edujqf2zeu76nuo35i
==> Installing openblas-0.3.29-mlfgg6452k6kihsklv4y36v3y3g3d4fs [10/91]
==> No binary for openblas-0.3.29-mlfgg6452k6kihsklv4y36v3y3g3d4fs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-mlfgg6452k6kihsklv4y36v3y3g3d4fs
  Stage: 4.38s.  Edit: 0.00s.  Build: 3m 45.43s.  Install: 1.57s.  Post-install: 0.10s.  Total: 3m 51.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.29-mlfgg6452k6kihsklv4y36v3y3g3d4fs
==> Installing pkgconf-2.3.0-m4kyy5t3aantixp5hwjh4t6vilcnu2b2 [11/91]
==> No binary for pkgconf-2.3.0-m4kyy5t3aantixp5hwjh4t6vilcnu2b2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-m4kyy5t3aantixp5hwjh4t6vilcnu2b2
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 1.66s.  Build: 0.85s.  Install: 0.14s.  Post-install: 0.01s.  Total: 3.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pkgconf-2.3.0-m4kyy5t3aantixp5hwjh4t6vilcnu2b2
==> Installing util-macros-1.20.1-ndcpx2aouolse5qhncfeqpuao6wzdmsw [12/91]
==> No binary for util-macros-1.20.1-ndcpx2aouolse5qhncfeqpuao6wzdmsw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-ndcpx2aouolse5qhncfeqpuao6wzdmsw
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-macros-1.20.1-ndcpx2aouolse5qhncfeqpuao6wzdmsw
==> Installing pcre2-10.44-73du2tvecjijexvkp64ea4ihefo2veqg [13/91]
==> No binary for pcre2-10.44-73du2tvecjijexvkp64ea4ihefo2veqg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-73du2tvecjijexvkp64ea4ihefo2veqg
  Stage: 1.07s.  Autoreconf: 0.00s.  Configure: 2.27s.  Build: 9.17s.  Install: 0.36s.  Post-install: 0.04s.  Total: 12.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pcre2-10.44-73du2tvecjijexvkp64ea4ihefo2veqg
==> Installing libmd-1.0.4-nylt733mfv5ptpj4ank64vq26v5qm7vc [14/91]
==> No binary for libmd-1.0.4-nylt733mfv5ptpj4ank64vq26v5qm7vc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-nylt733mfv5ptpj4ank64vq26v5qm7vc
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 2.11s.  Build: 0.52s.  Install: 0.12s.  Post-install: 0.01s.  Total: 3.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libmd-1.0.4-nylt733mfv5ptpj4ank64vq26v5qm7vc
==> Installing libsigsegv-2.14-lhn4zkkyzyifaobl7fuacuowaagjordp [15/91]
==> No binary for libsigsegv-2.14-lhn4zkkyzyifaobl7fuacuowaagjordp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-lhn4zkkyzyifaobl7fuacuowaagjordp
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 2.64s.  Build: 0.46s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libsigsegv-2.14-lhn4zkkyzyifaobl7fuacuowaagjordp
==> Installing zlib-1.3.1-uirnturmhjyeclfdxbnjlgmdfjmqfxfz [16/91]
==> No binary for zlib-1.3.1-uirnturmhjyeclfdxbnjlgmdfjmqfxfz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-uirnturmhjyeclfdxbnjlgmdfjmqfxfz
  Stage: 0.77s.  Edit: 0.27s.  Build: 0.54s.  Install: 0.08s.  Post-install: 0.01s.  Total: 1.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-uirnturmhjyeclfdxbnjlgmdfjmqfxfz
==> Installing libiconv-1.17-n4czbquswoy56uhzrpeoipjhaugj5bud [17/91]
==> No binary for libiconv-1.17-n4czbquswoy56uhzrpeoipjhaugj5bud found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-n4czbquswoy56uhzrpeoipjhaugj5bud
  Stage: 1.32s.  Autoreconf: 0.00s.  Configure: 8.14s.  Build: 7.60s.  Install: 0.37s.  Post-install: 0.03s.  Total: 17.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libiconv-1.17-n4czbquswoy56uhzrpeoipjhaugj5bud
==> Installing zlib-ng-2.2.3-o3xzypaflq56qfgfwxcgblwinjn7fmwi [18/91]
==> No binary for zlib-ng-2.2.3-o3xzypaflq56qfgfwxcgblwinjn7fmwi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-o3xzypaflq56qfgfwxcgblwinjn7fmwi
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 2.39s.  Build: 1.08s.  Install: 0.07s.  Post-install: 0.01s.  Total: 4.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-ng-2.2.3-o3xzypaflq56qfgfwxcgblwinjn7fmwi
==> Installing lz4-1.10.0-2xdtx3w7o6mung7fiqevls43s2gsxnwr [19/91]
==> No binary for lz4-1.10.0-2xdtx3w7o6mung7fiqevls43s2gsxnwr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-2xdtx3w7o6mung7fiqevls43s2gsxnwr
  Stage: 0.42s.  Edit: 0.00s.  Build: 7.38s.  Install: 0.06s.  Post-install: 0.01s.  Total: 7.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/lz4-1.10.0-2xdtx3w7o6mung7fiqevls43s2gsxnwr
==> Installing xz-5.4.6-wg4igeguioz6mawagak7vkoq3wsor2pj [20/91]
==> No binary for xz-5.4.6-wg4igeguioz6mawagak7vkoq3wsor2pj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-wg4igeguioz6mawagak7vkoq3wsor2pj
  Stage: 1.19s.  Autoreconf: 0.00s.  Configure: 4.73s.  Build: 2.76s.  Install: 0.75s.  Post-install: 0.05s.  Total: 9.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/xz-5.4.6-wg4igeguioz6mawagak7vkoq3wsor2pj
==> Installing ncurses-6.5-mffrzfn3j2m2e7j3nzpzavj3fbp6hmsm [21/91]
==> No binary for ncurses-6.5-mffrzfn3j2m2e7j3nzpzavj3fbp6hmsm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-mffrzfn3j2m2e7j3nzpzavj3fbp6hmsm
  Stage: 0.97s.  Autoreconf: 0.00s.  Configure: 19.95s.  Build: 14.24s.  Install: 3.70s.  Post-install: 0.36s.  Total: 39.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ncurses-6.5-mffrzfn3j2m2e7j3nzpzavj3fbp6hmsm
==> Installing util-linux-uuid-2.40.2-errth5iek7mjklavjoltplrr5qa7kika [22/91]
==> No binary for util-linux-uuid-2.40.2-errth5iek7mjklavjoltplrr5qa7kika found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-errth5iek7mjklavjoltplrr5qa7kika
  Stage: 3.37s.  Autoreconf: 0.00s.  Configure: 9.93s.  Build: 0.56s.  Install: 0.27s.  Post-install: 0.03s.  Total: 14.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-linux-uuid-2.40.2-errth5iek7mjklavjoltplrr5qa7kika
==> Installing libpciaccess-0.17-ocf4yqvmlvfsh65bjgvynipsodicw2e4 [23/91]
==> No binary for libpciaccess-0.17-ocf4yqvmlvfsh65bjgvynipsodicw2e4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-ocf4yqvmlvfsh65bjgvynipsodicw2e4
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 2.53s.  Build: 0.70s.  Install: 0.11s.  Post-install: 0.01s.  Total: 3.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libpciaccess-0.17-ocf4yqvmlvfsh65bjgvynipsodicw2e4
==> Installing libbsd-0.12.2-ytcz4kotlou6c4xbnvqenjgpjmcg4ouj [24/91]
==> No binary for libbsd-0.12.2-ytcz4kotlou6c4xbnvqenjgpjmcg4ouj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-ytcz4kotlou6c4xbnvqenjgpjmcg4ouj
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 3.85s.  Build: 1.07s.  Install: 0.19s.  Post-install: 0.04s.  Total: 5.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libbsd-0.12.2-ytcz4kotlou6c4xbnvqenjgpjmcg4ouj
==> Installing diffutils-3.10-6v2qadf6ngcc5kwxvp4cxhfn5cdwg4zv [25/91]
==> No binary for diffutils-3.10-6v2qadf6ngcc5kwxvp4cxhfn5cdwg4zv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-6v2qadf6ngcc5kwxvp4cxhfn5cdwg4zv
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 17.97s.  Build: 1.47s.  Install: 0.34s.  Post-install: 0.02s.  Total: 20.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/diffutils-3.10-6v2qadf6ngcc5kwxvp4cxhfn5cdwg4zv
==> Installing pigz-2.8-wyvevqqh43ndzvi35nkgecvlpqnb5tjh [26/91]
==> No binary for pigz-2.8-wyvevqqh43ndzvi35nkgecvlpqnb5tjh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-wyvevqqh43ndzvi35nkgecvlpqnb5tjh
  Stage: 15.40s.  Edit: 0.00s.  Build: 1.29s.  Install: 0.00s.  Post-install: 0.01s.  Total: 16.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pigz-2.8-wyvevqqh43ndzvi35nkgecvlpqnb5tjh
==> Installing swig-4.1.1-px23zokbj3ur5mjzhxrmwos4xjrghgc3 [27/91]
==> No binary for swig-4.1.1-px23zokbj3ur5mjzhxrmwos4xjrghgc3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-px23zokbj3ur5mjzhxrmwos4xjrghgc3
  Stage: 1.62s.  Autoreconf: 0.00s.  Configure: 3.75s.  Build: 3.65s.  Install: 1.83s.  Post-install: 0.11s.  Total: 10.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/swig-4.1.1-px23zokbj3ur5mjzhxrmwos4xjrghgc3
==> Installing libxml2-2.13.5-zugwhdrg3weis27sutayi2cjkgfmbnau [28/91]
==> No binary for libxml2-2.13.5-zugwhdrg3weis27sutayi2cjkgfmbnau found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-zugwhdrg3weis27sutayi2cjkgfmbnau/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-zugwhdrg3weis27sutayi2cjkgfmbnau/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-zugwhdrg3weis27sutayi2cjkgfmbnau
  Stage: 1.69s.  Autoreconf: 0.00s.  Configure: 2.31s.  Build: 5.51s.  Install: 0.17s.  Post-install: 0.03s.  Total: 9.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxml2-2.13.5-zugwhdrg3weis27sutayi2cjkgfmbnau
==> Installing readline-8.2-f26oy66gwsosqfu7jutn5qwa6nemhi3b [29/91]
==> No binary for readline-8.2-f26oy66gwsosqfu7jutn5qwa6nemhi3b found: installing from source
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
==> readline: Successfully installed readline-8.2-f26oy66gwsosqfu7jutn5qwa6nemhi3b
  Stage: 4.81s.  Autoreconf: 0.00s.  Configure: 3.43s.  Build: 1.21s.  Install: 0.09s.  Post-install: 0.02s.  Total: 9.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/readline-8.2-f26oy66gwsosqfu7jutn5qwa6nemhi3b
==> Installing libedit-3.1-20240808-srbaouj5p6kiiv5ww5ypofhcb42qsvfv [30/91]
==> No binary for libedit-3.1-20240808-srbaouj5p6kiiv5ww5ypofhcb42qsvfv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-srbaouj5p6kiiv5ww5ypofhcb42qsvfv
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 3.28s.  Build: 1.71s.  Install: 0.14s.  Post-install: 0.01s.  Total: 5.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libedit-3.1-20240808-srbaouj5p6kiiv5ww5ypofhcb42qsvfv
==> Installing expat-2.6.4-qvkpm46all3fz4btwgws2h3qq2qngofh [31/91]
==> No binary for expat-2.6.4-qvkpm46all3fz4btwgws2h3qq2qngofh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-qvkpm46all3fz4btwgws2h3qq2qngofh
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 2.87s.  Build: 3.61s.  Install: 0.16s.  Post-install: 0.01s.  Total: 7.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/expat-2.6.4-qvkpm46all3fz4btwgws2h3qq2qngofh
==> Installing m4-1.4.19-t5mbqu2xxqlx47jz2u6u4fvdojvcwszq [32/91]
==> No binary for m4-1.4.19-t5mbqu2xxqlx47jz2u6u4fvdojvcwszq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-t5mbqu2xxqlx47jz2u6u4fvdojvcwszq
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 21.95s.  Build: 3.24s.  Install: 0.40s.  Post-install: 0.02s.  Total: 26.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/m4-1.4.19-t5mbqu2xxqlx47jz2u6u4fvdojvcwszq
==> Installing nghttp2-1.64.0-uoxglsozxkcadsoijxk6eseeykzq55o6 [33/91]
==> No binary for nghttp2-1.64.0-uoxglsozxkcadsoijxk6eseeykzq55o6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-uoxglsozxkcadsoijxk6eseeykzq55o6
  Stage: 1.31s.  Autoreconf: 0.00s.  Configure: 6.01s.  Build: 2.62s.  Install: 0.18s.  Post-install: 0.06s.  Total: 10.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nghttp2-1.64.0-uoxglsozxkcadsoijxk6eseeykzq55o6
==> Installing bzip2-1.0.8-djorv77mlb47wgvun25vaomcg7u5f6kk [34/91]
==> No binary for bzip2-1.0.8-djorv77mlb47wgvun25vaomcg7u5f6kk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-djorv77mlb47wgvun25vaomcg7u5f6kk
  Stage: 10.51s.  Install: 1.75s.  Post-install: 0.06s.  Total: 12.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bzip2-1.0.8-djorv77mlb47wgvun25vaomcg7u5f6kk
==> Installing hwloc-2.11.1-b7oenhqt5z3kog4txqxnwzgz7kd3qjht [35/91]
==> No binary for hwloc-2.11.1-b7oenhqt5z3kog4txqxnwzgz7kd3qjht found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-b7oenhqt5z3kog4txqxnwzgz7kd3qjht
  Stage: 1.46s.  Autoreconf: 0.00s.  Configure: 7.34s.  Build: 5.84s.  Install: 0.44s.  Post-install: 0.08s.  Total: 15.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-b7oenhqt5z3kog4txqxnwzgz7kd3qjht
==> Installing sqlite-3.46.0-6del57xvbc3i7nlzghfq3eyqbvqpdbhi [36/91]
==> No binary for sqlite-3.46.0-6del57xvbc3i7nlzghfq3eyqbvqpdbhi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-6del57xvbc3i7nlzghfq3eyqbvqpdbhi
  Stage: 1.11s.  Autoreconf: 0.00s.  Configure: 2.07s.  Build: 1m 6.13s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1m 9.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/sqlite-3.46.0-6del57xvbc3i7nlzghfq3eyqbvqpdbhi
==> Installing gdbm-1.23-ulc4exlin3d726myegt3xppy5gjk6574 [37/91]
==> No binary for gdbm-1.23-ulc4exlin3d726myegt3xppy5gjk6574 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-ulc4exlin3d726myegt3xppy5gjk6574
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 2.69s.  Build: 1.65s.  Install: 0.38s.  Post-install: 0.02s.  Total: 5.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gdbm-1.23-ulc4exlin3d726myegt3xppy5gjk6574
==> Installing bison-3.8.2-ctuqbp5ljsb5aotlhmb2hvk65lezzbem [38/91]
==> No binary for bison-3.8.2-ctuqbp5ljsb5aotlhmb2hvk65lezzbem found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-ctuqbp5ljsb5aotlhmb2hvk65lezzbem
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 17.12s.  Build: 1.66s.  Install: 0.61s.  Post-install: 0.05s.  Total: 20.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bison-3.8.2-ctuqbp5ljsb5aotlhmb2hvk65lezzbem
==> Installing tar-1.35-raoxj7q7xv527wg4bxpubv7ucnvwppwc [39/91]
==> No binary for tar-1.35-raoxj7q7xv527wg4bxpubv7ucnvwppwc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-raoxj7q7xv527wg4bxpubv7ucnvwppwc
  Stage: 1.35s.  Autoreconf: 0.00s.  Configure: 21.42s.  Build: 2.32s.  Install: 0.28s.  Post-install: 0.01s.  Total: 25.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tar-1.35-raoxj7q7xv527wg4bxpubv7ucnvwppwc
==> Installing perl-5.40.0-2i2lt4qe6nkndxb3372tisav6rvdvbon [40/91]
==> No binary for perl-5.40.0-2i2lt4qe6nkndxb3372tisav6rvdvbon found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-2i2lt4qe6nkndxb3372tisav6rvdvbon/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-2i2lt4qe6nkndxb3372tisav6rvdvbon/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-2i2lt4qe6nkndxb3372tisav6rvdvbon
  Stage: 3.91s.  Configure: 34.00s.  Build: 26.06s.  Install: 15.39s.  Post-install: 0.43s.  Total: 1m 19.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/perl-5.40.0-2i2lt4qe6nkndxb3372tisav6rvdvbon
==> Installing gettext-0.23.1-d6yxwm2yb73yrsbneyo7kp6fpafzecqy [41/91]
==> No binary for gettext-0.23.1-d6yxwm2yb73yrsbneyo7kp6fpafzecqy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-d6yxwm2yb73yrsbneyo7kp6fpafzecqy
  Stage: 2.64s.  Autoreconf: 0.00s.  Configure: 1m 19.56s.  Build: 1m 15.44s.  Install: 7.61s.  Post-install: 0.30s.  Total: 2m 45.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gettext-0.23.1-d6yxwm2yb73yrsbneyo7kp6fpafzecqy
==> Installing libxcrypt-4.4.35-ahju5hg5dbikybmsnjgpxwn236lrwuz3 [42/91]
==> No binary for libxcrypt-4.4.35-ahju5hg5dbikybmsnjgpxwn236lrwuz3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ahju5hg5dbikybmsnjgpxwn236lrwuz3
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 3.07s.  Build: 1.62s.  Install: 0.13s.  Post-install: 0.02s.  Total: 5.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxcrypt-4.4.35-ahju5hg5dbikybmsnjgpxwn236lrwuz3
==> Installing autoconf-2.72-v2fsqtp7oowtgfrk4bsduvz3thu3k7pd [43/91]
==> No binary for autoconf-2.72-v2fsqtp7oowtgfrk4bsduvz3thu3k7pd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-v2fsqtp7oowtgfrk4bsduvz3thu3k7pd
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.13s.  Install: 0.07s.  Post-install: 0.02s.  Total: 2.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/autoconf-2.72-v2fsqtp7oowtgfrk4bsduvz3thu3k7pd
==> Installing openssl-3.4.0-q4idqy3zdcol5kbdhxfcdzilyneuqk6n [44/91]
==> No binary for openssl-3.4.0-q4idqy3zdcol5kbdhxfcdzilyneuqk6n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-q4idqy3zdcol5kbdhxfcdzilyneuqk6n
  Stage: 3.21s.  Install: 33.89s.  Post-install: 0.05s.  Total: 37.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssl-3.4.0-q4idqy3zdcol5kbdhxfcdzilyneuqk6n
==> Installing findutils-4.10.0-q7jevm44hkf2aa67xa6affa77rvib6ou [45/91]
==> No binary for findutils-4.10.0-q7jevm44hkf2aa67xa6affa77rvib6ou found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-q7jevm44hkf2aa67xa6affa77rvib6ou
  Stage: 1.13s.  Autoreconf: 0.00s.  Configure: 25.87s.  Build: 2.78s.  Install: 0.78s.  Post-install: 0.03s.  Total: 30.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/findutils-4.10.0-q7jevm44hkf2aa67xa6affa77rvib6ou
==> Installing automake-1.16.5-cbv66qhvooumpgkac4zzhpbhvt5n7uzq [46/91]
==> No binary for automake-1.16.5-cbv66qhvooumpgkac4zzhpbhvt5n7uzq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-cbv66qhvooumpgkac4zzhpbhvt5n7uzq
  Stage: 0.87s.  Autoreconf: 0.00s.  Configure: 1.23s.  Build: 0.21s.  Install: 0.09s.  Post-install: 0.03s.  Total: 2.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/automake-1.16.5-cbv66qhvooumpgkac4zzhpbhvt5n7uzq
==> Installing python-3.11.7-oms6wuiigruglxe2nxrpbbxkuv3odzhu [47/91]
==> No binary for python-3.11.7-oms6wuiigruglxe2nxrpbbxkuv3odzhu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-oms6wuiigruglxe2nxrpbbxkuv3odzhu
  Stage: 3.95s.  Configure: 19.79s.  Build: 19.63s.  Install: 4.54s.  Post-install: 1.19s.  Total: 49.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/python-3.11.7-oms6wuiigruglxe2nxrpbbxkuv3odzhu
==> Installing libevent-2.1.12-qipgsem7nsgwaabtlwzjig7maqre3ydk [48/91]
==> No binary for libevent-2.1.12-qipgsem7nsgwaabtlwzjig7maqre3ydk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-qipgsem7nsgwaabtlwzjig7maqre3ydk
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 6.31s.  Build: 3.24s.  Install: 0.31s.  Post-install: 0.03s.  Total: 10.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libevent-2.1.12-qipgsem7nsgwaabtlwzjig7maqre3ydk
==> Installing curl-8.11.1-2wzbqyo33dz24x2xbpssush64l44wghh [49/91]
==> No binary for curl-8.11.1-2wzbqyo33dz24x2xbpssush64l44wghh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-2wzbqyo33dz24x2xbpssush64l44wghh
  Stage: 1.55s.  Autoreconf: 0.00s.  Configure: 11.11s.  Build: 5.29s.  Install: 0.36s.  Post-install: 0.02s.  Total: 18.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/curl-8.11.1-2wzbqyo33dz24x2xbpssush64l44wghh
==> Installing libtool-2.4.7-wfkcgmf7dh7w3qmls5l6pgx3gazfmfck [50/91]
==> No binary for libtool-2.4.7-wfkcgmf7dh7w3qmls5l6pgx3gazfmfck found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-wfkcgmf7dh7w3qmls5l6pgx3gazfmfck
  Stage: 20.74s.  Autoreconf: 0.00s.  Configure: 3.54s.  Build: 0.98s.  Install: 0.21s.  Post-install: 0.02s.  Total: 25.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libtool-2.4.7-wfkcgmf7dh7w3qmls5l6pgx3gazfmfck
==> Installing krb5-1.21.3-52lrosce7hjwh7gr442hdysda7ps2i2q [51/91]
==> No binary for krb5-1.21.3-52lrosce7hjwh7gr442hdysda7ps2i2q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-52lrosce7hjwh7gr442hdysda7ps2i2q
  Stage: 1.86s.  Autoreconf: 0.00s.  Configure: 8.24s.  Build: 10.64s.  Install: 0.58s.  Post-install: 0.05s.  Total: 21.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/krb5-1.21.3-52lrosce7hjwh7gr442hdysda7ps2i2q
==> Installing esp-121Lin-rhsgb5nf3fb37uryqhhblbrjrqzj7m2t [52/91]
==> No binary for esp-121Lin-rhsgb5nf3fb37uryqhhblbrjrqzj7m2t found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-rhsgb5nf3fb37uryqhhblbrjrqzj7m2t
  Stage: 53.74s.  Install: 0.33s.  Post-install: 0.85s.  Total: 54.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/esp-121Lin-rhsgb5nf3fb37uryqhhblbrjrqzj7m2t
==> Installing python-venv-1.0-l23vg35kc7daoyi52t2ujcbinopsrfu7 [53/91]
==> No binary for python-venv-1.0-l23vg35kc7daoyi52t2ujcbinopsrfu7 found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-l23vg35kc7daoyi52t2ujcbinopsrfu7
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/python-venv-1.0-l23vg35kc7daoyi52t2ujcbinopsrfu7
==> Installing re2c-3.1-7rzxqb34hkesyco3gj3oh6wgzmu4er7i [54/91]
==> No binary for re2c-3.1-7rzxqb34hkesyco3gj3oh6wgzmu4er7i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-7rzxqb34hkesyco3gj3oh6wgzmu4er7i
  Stage: 0.87s.  Autoreconf: 0.00s.  Configure: 2.36s.  Build: 15.12s.  Install: 0.21s.  Post-install: 0.10s.  Total: 18.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/re2c-3.1-7rzxqb34hkesyco3gj3oh6wgzmu4er7i
==> Installing pmix-5.0.5-7o5vmee3wsqx77pk7bxzqls6pzidrgor [55/91]
==> No binary for pmix-5.0.5-7o5vmee3wsqx77pk7bxzqls6pzidrgor found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-7o5vmee3wsqx77pk7bxzqls6pzidrgor
  Stage: 2.67s.  Autoreconf: 0.00s.  Configure: 12.34s.  Build: 42.23s.  Install: 1.79s.  Post-install: 0.09s.  Total: 59.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pmix-5.0.5-7o5vmee3wsqx77pk7bxzqls6pzidrgor
==> Installing cmake-3.31.5-tpwhzpdpvd762uleb4s3kb4n4bbc34oj [56/91]
==> No binary for cmake-3.31.5-tpwhzpdpvd762uleb4s3kb4n4bbc34oj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/66/66fb53a145648be56b46fa9e8ccade3a4d0dfc92e401e52ce76bdad1fea43d27.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.5-tpwhzpdpvd762uleb4s3kb4n4bbc34oj
  Stage: 2.54s.  Bootstrap: 42.52s.  Build: 1m 51.48s.  Install: 2.17s.  Post-install: 1.89s.  Total: 2m 40.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cmake-3.31.5-tpwhzpdpvd762uleb4s3kb4n4bbc34oj
==> Installing numactl-2.0.18-rssqb6dwpo7hfi6i2vjo3gtwxi3zslr6 [57/91]
==> No binary for numactl-2.0.18-rssqb6dwpo7hfi6i2vjo3gtwxi3zslr6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-rssqb6dwpo7hfi6i2vjo3gtwxi3zslr6
  Stage: 0.68s.  Autoreconf: 3.16s.  Configure: 1.48s.  Build: 1.31s.  Install: 0.17s.  Post-install: 0.02s.  Total: 6.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numactl-2.0.18-rssqb6dwpo7hfi6i2vjo3gtwxi3zslr6
==> Installing openssh-9.9p1-xzxi4zibscgjjikq23hswt6yz7nejwfy [58/91]
==> No binary for openssh-9.9p1-xzxi4zibscgjjikq23hswt6yz7nejwfy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-xzxi4zibscgjjikq23hswt6yz7nejwfy
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 21.82s.  Build: 3.30s.  Install: 0.27s.  Post-install: 0.03s.  Total: 26.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssh-9.9p1-xzxi4zibscgjjikq23hswt6yz7nejwfy
==> Installing py-pip-24.3.1-x6u3ku4acbuyfwtk3lu4ovrvkedemulr [59/91]
==> No binary for py-pip-24.3.1-x6u3ku4acbuyfwtk3lu4ovrvkedemulr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-x6u3ku4acbuyfwtk3lu4ovrvkedemulr
  Stage: 0.96s.  Install: 1.64s.  Post-install: 0.13s.  Total: 2.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-pip-24.3.1-x6u3ku4acbuyfwtk3lu4ovrvkedemulr
==> Installing ninja-1.12.1-omycjqzukggyvm4u65trau7cy5uhqanl [60/91]
==> No binary for ninja-1.12.1-omycjqzukggyvm4u65trau7cy5uhqanl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-omycjqzukggyvm4u65trau7cy5uhqanl/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-omycjqzukggyvm4u65trau7cy5uhqanl/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-omycjqzukggyvm4u65trau7cy5uhqanl
  Stage: 1.40s.  Configure: 17.85s.  Install: 0.01s.  Post-install: 0.03s.  Total: 19.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ninja-1.12.1-omycjqzukggyvm4u65trau7cy5uhqanl
==> Installing arborx-v1.1-6zuqbjgdvfxehoshokkf2qjxnmuvnbi3 [61/91]
==> No binary for arborx-v1.1-6zuqbjgdvfxehoshokkf2qjxnmuvnbi3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-6zuqbjgdvfxehoshokkf2qjxnmuvnbi3
  Stage: 0.62s.  Cmake: 0.15s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/arborx-v1.1-6zuqbjgdvfxehoshokkf2qjxnmuvnbi3
==> Installing jsoncpp-1.9.6-gfpmlu63m5l5yw5qnju5unxpxz66paz2 [62/91]
==> No binary for jsoncpp-1.9.6-gfpmlu63m5l5yw5qnju5unxpxz66paz2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-gfpmlu63m5l5yw5qnju5unxpxz66paz2
  Stage: 0.56s.  Cmake: 0.55s.  Build: 2.60s.  Install: 0.05s.  Post-install: 0.03s.  Total: 3.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/jsoncpp-1.9.6-gfpmlu63m5l5yw5qnju5unxpxz66paz2
==> Installing googletest-1.15.2-nqtd55rfpeoovjku3nyydp5rwe2kgiea [63/91]
==> No binary for googletest-1.15.2-nqtd55rfpeoovjku3nyydp5rwe2kgiea found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-nqtd55rfpeoovjku3nyydp5rwe2kgiea
  Stage: 0.56s.  Cmake: 0.29s.  Build: 12.10s.  Install: 0.05s.  Post-install: 0.03s.  Total: 13.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/googletest-1.15.2-nqtd55rfpeoovjku3nyydp5rwe2kgiea
==> Installing snappy-1.2.1-syylkt3rkfkysk6ct4p6cslmesmhld74 [64/91]
==> No binary for snappy-1.2.1-syylkt3rkfkysk6ct4p6cslmesmhld74 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-syylkt3rkfkysk6ct4p6cslmesmhld74
  Stage: 0.58s.  Cmake: 1.84s.  Build: 1.40s.  Install: 0.02s.  Post-install: 0.01s.  Total: 3.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/snappy-1.2.1-syylkt3rkfkysk6ct4p6cslmesmhld74
==> Installing libaec-1.0.6-hclvilnfefne4sk2x6qfvxhxlp24474j [65/91]
==> No binary for libaec-1.0.6-hclvilnfefne4sk2x6qfvxhxlp24474j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-hclvilnfefne4sk2x6qfvxhxlp24474j
  Stage: 0.76s.  Cmake: 0.28s.  Build: 0.64s.  Install: 0.05s.  Post-install: 0.02s.  Total: 1.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libaec-1.0.6-hclvilnfefne4sk2x6qfvxhxlp24474j
==> Installing metis-5.1.0-5jrfz2ihwdmlqnumzsyd2nxc7lx6zd5p [66/91]
==> No binary for metis-5.1.0-5jrfz2ihwdmlqnumzsyd2nxc7lx6zd5p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-5jrfz2ihwdmlqnumzsyd2nxc7lx6zd5p
  Stage: 1.37s.  Cmake: 0.40s.  Build: 1.61s.  Install: 0.07s.  Post-install: 0.02s.  Total: 3.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-5jrfz2ihwdmlqnumzsyd2nxc7lx6zd5p
==> Installing netlib-lapack-3.12.1-m76werlcdbcg4uehoyi2gbsg7uf4xscr [67/91]
==> No binary for netlib-lapack-3.12.1-m76werlcdbcg4uehoyi2gbsg7uf4xscr found: installing from source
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
==> netlib-lapack: Successfully installed netlib-lapack-3.12.1-m76werlcdbcg4uehoyi2gbsg7uf4xscr
  Stage: 2.83s.  Cmake: 3.51s.  Build: 1m 12.45s.  Install: 0.75s.  Post-install: 0.09s.  Total: 1m 19.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netlib-lapack-3.12.1-m76werlcdbcg4uehoyi2gbsg7uf4xscr
==> Installing openmpi-5.0.6-p2r3jygd7evpsoakx4faptrhbqjx2up4 [68/91]
==> No binary for openmpi-5.0.6-p2r3jygd7evpsoakx4faptrhbqjx2up4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-p2r3jygd7evpsoakx4faptrhbqjx2up4
  Stage: 8.23s.  Autoreconf: 0.00s.  Configure: 52.86s.  Build: 1m 38.47s.  Install: 9.57s.  Post-install: 0.41s.  Total: 2m 49.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openmpi-5.0.6-p2r3jygd7evpsoakx4faptrhbqjx2up4
==> Installing py-wheel-0.41.2-nl35hsjqy2vz6jkvhgqx67obtgy7xotx [69/91]
==> No binary for py-wheel-0.41.2-nl35hsjqy2vz6jkvhgqx67obtgy7xotx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-nl35hsjqy2vz6jkvhgqx67obtgy7xotx
  Stage: 0.40s.  Install: 0.34s.  Post-install: 0.03s.  Total: 0.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-wheel-0.41.2-nl35hsjqy2vz6jkvhgqx67obtgy7xotx
==> Installing py-setuptools-75.8.0-53nuoizdxcspeysxaebiimuuixe7gah3 [70/91]
==> No binary for py-setuptools-75.8.0-53nuoizdxcspeysxaebiimuuixe7gah3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e3/e3982f444617239225d675215d51f6ba05f845d4eec313da4418fdbb56fb27e3.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-75.8.0-53nuoizdxcspeysxaebiimuuixe7gah3
  Stage: 0.72s.  Install: 0.83s.  Post-install: 0.13s.  Total: 1.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-setuptools-75.8.0-53nuoizdxcspeysxaebiimuuixe7gah3
==> Installing c-blosc-1.21.5-pu4sgwi5dhfu5x6nhv3xjsgve2cmunnp [71/91]
==> No binary for c-blosc-1.21.5-pu4sgwi5dhfu5x6nhv3xjsgve2cmunnp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-pu4sgwi5dhfu5x6nhv3xjsgve2cmunnp
  Stage: 1.05s.  Cmake: 0.22s.  Build: 0.75s.  Install: 0.04s.  Post-install: 0.02s.  Total: 2.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/c-blosc-1.21.5-pu4sgwi5dhfu5x6nhv3xjsgve2cmunnp
==> Installing Tpmumps-3.0.4-sotybgcrgez7kheemgh36elxmz6cbklq [72/91]
==> No binary for Tpmumps-3.0.4-sotybgcrgez7kheemgh36elxmz6cbklq found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-sotybgcrgez7kheemgh36elxmz6cbklq
  Stage: 1.28s.  Autoreconf: 1.46s.  Configure: 2.24s.  Build: 12.55s.  Install: 0.08s.  Post-install: 0.02s.  Total: 17.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/Tpmumps-3.0.4-sotybgcrgez7kheemgh36elxmz6cbklq
==> Installing hdf5-1.12.2-byp5zklz6wo46ymshjanw5ikjedurrpi [73/91]
==> No binary for hdf5-1.12.2-byp5zklz6wo46ymshjanw5ikjedurrpi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-byp5zklz6wo46ymshjanw5ikjedurrpi
  Stage: 2.37s.  Cmake: 9.56s.  Build: 26.61s.  Install: 0.51s.  Post-install: 0.37s.  Total: 39.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hdf5-1.12.2-byp5zklz6wo46ymshjanw5ikjedurrpi
==> Installing parallel-netcdf-1.14.0-y5ykacfu4wlncrhp6ngh7dkjn4u23otf [74/91]
==> No binary for parallel-netcdf-1.14.0-y5ykacfu4wlncrhp6ngh7dkjn4u23otf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-y5ykacfu4wlncrhp6ngh7dkjn4u23otf
  Stage: 1.07s.  Autoreconf: 0.00s.  Configure: 10.39s.  Build: 33.22s.  Install: 0.51s.  Post-install: 0.05s.  Total: 45.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-y5ykacfu4wlncrhp6ngh7dkjn4u23otf
==> Installing parmetis-4.0.3-clgrksgnfxvoojnf6kinfp47v4ay5xtv [75/91]
==> No binary for parmetis-4.0.3-clgrksgnfxvoojnf6kinfp47v4ay5xtv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-clgrksgnfxvoojnf6kinfp47v4ay5xtv
  Stage: 1.31s.  Cmake: 0.28s.  Build: 1.28s.  Install: 0.06s.  Post-install: 0.03s.  Total: 3.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parmetis-4.0.3-clgrksgnfxvoojnf6kinfp47v4ay5xtv
==> Installing py-flit-core-3.9.0-2ljgf2oddhvfirvgtlbvby4tznwskjwx [76/91]
==> No binary for py-flit-core-3.9.0-2ljgf2oddhvfirvgtlbvby4tznwskjwx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-2ljgf2oddhvfirvgtlbvby4tznwskjwx
  Stage: 0.42s.  Install: 0.48s.  Post-install: 0.04s.  Total: 1.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-flit-core-3.9.0-2ljgf2oddhvfirvgtlbvby4tznwskjwx
==> Installing meson-1.5.1-b7vcv3jau2p5dfhy7rp3l22cjfq46bxi [77/91]
==> No binary for meson-1.5.1-b7vcv3jau2p5dfhy7rp3l22cjfq46bxi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-b7vcv3jau2p5dfhy7rp3l22cjfq46bxi
  Stage: 1.35s.  Install: 1.42s.  Post-install: 0.09s.  Total: 2.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/meson-1.5.1-b7vcv3jau2p5dfhy7rp3l22cjfq46bxi
==> Installing py-cython-3.0.11-wrxbkcxcuyi3udvppwcopqrsqfudfcsv [78/91]
==> No binary for py-cython-3.0.11-wrxbkcxcuyi3udvppwcopqrsqfudfcsv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-wrxbkcxcuyi3udvppwcopqrsqfudfcsv
  Stage: 0.96s.  Install: 2m 46.84s.  Post-install: 0.12s.  Total: 2m 47.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-cython-3.0.11-wrxbkcxcuyi3udvppwcopqrsqfudfcsv
==> Installing ipopt-3.14.5-kfqfv7ypayca3yhp3xbogw42rxbxko66 [79/91]
==> No binary for ipopt-3.14.5-kfqfv7ypayca3yhp3xbogw42rxbxko66 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-kfqfv7ypayca3yhp3xbogw42rxbxko66
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 4.33s.  Build: 1m 32.89s.  Install: 0.45s.  Post-install: 0.03s.  Total: 1m 38.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ipopt-3.14.5-kfqfv7ypayca3yhp3xbogw42rxbxko66
==> Installing cgns-4.5.0-o4s4mizpoeyeywqzullxq2q6lhqvfoip [80/91]
==> No binary for cgns-4.5.0-o4s4mizpoeyeywqzullxq2q6lhqvfoip found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c72355219318755ba0a8646a8e56ee1c138cf909c1d738d258d2774fa4b529e9.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.5.0-o4s4mizpoeyeywqzullxq2q6lhqvfoip
  Stage: 0.98s.  Cmake: 1.04s.  Build: 29.36s.  Install: 0.09s.  Post-install: 0.04s.  Total: 31.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.5.0-o4s4mizpoeyeywqzullxq2q6lhqvfoip
==> Installing matio-1.5.26-l7pgca6odeypyote4mgngambdg6kgn4c [81/91]
==> No binary for matio-1.5.26-l7pgca6odeypyote4mgngambdg6kgn4c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-l7pgca6odeypyote4mgngambdg6kgn4c
  Stage: 2.03s.  Autoreconf: 0.00s.  Configure: 3.74s.  Build: 16.99s.  Install: 0.12s.  Post-install: 0.04s.  Total: 23.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/matio-1.5.26-l7pgca6odeypyote4mgngambdg6kgn4c
==> Installing netcdf-c-4.9.2-tp4j5fazbudbwyjn7ywhds7wxnd2v56m [82/91]
==> No binary for netcdf-c-4.9.2-tp4j5fazbudbwyjn7ywhds7wxnd2v56m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-tp4j5fazbudbwyjn7ywhds7wxnd2v56m
  Stage: 3.51s.  Autoreconf: 0.00s.  Configure: 9.22s.  Build: 12.10s.  Install: 0.59s.  Post-install: 0.04s.  Total: 25.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-tp4j5fazbudbwyjn7ywhds7wxnd2v56m
==> Installing py-packaging-24.2-5cz6mjfbcizmvaaybkefbs3j3vdt4dse [83/91]
==> No binary for py-packaging-24.2-5cz6mjfbcizmvaaybkefbs3j3vdt4dse found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-5cz6mjfbcizmvaaybkefbs3j3vdt4dse
  Stage: 0.60s.  Install: 0.48s.  Post-install: 0.02s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-packaging-24.2-5cz6mjfbcizmvaaybkefbs3j3vdt4dse
==> Installing trilinos-15.0.0-n2mbt7fxizwz2pohkenekla5irrtfz5v [84/91]
==> No binary for trilinos-15.0.0-n2mbt7fxizwz2pohkenekla5irrtfz5v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-n2mbt7fxizwz2pohkenekla5irrtfz5v
  Stage: 25.88s.  Cmake: 10.17s.  Build: 13m 29.92s.  Install: 3.39s.  Post-install: 3.00s.  Total: 14m 12.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-n2mbt7fxizwz2pohkenekla5irrtfz5v
==> Installing py-pyproject-metadata-0.7.1-lt4dsfqutzcugasxj3pjmi54kvsgzicl [85/91]
==> No binary for py-pyproject-metadata-0.7.1-lt4dsfqutzcugasxj3pjmi54kvsgzicl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-lt4dsfqutzcugasxj3pjmi54kvsgzicl
  Stage: 0.39s.  Install: 0.59s.  Post-install: 0.02s.  Total: 1.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-pyproject-metadata-0.7.1-lt4dsfqutzcugasxj3pjmi54kvsgzicl
==> Installing py-meson-python-0.16.0-efbtjum24irdvzjoqvdh7vi2w2tnvnqr [86/91]
==> No binary for py-meson-python-0.16.0-efbtjum24irdvzjoqvdh7vi2w2tnvnqr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-efbtjum24irdvzjoqvdh7vi2w2tnvnqr
  Stage: 0.44s.  Install: 0.91s.  Post-install: 0.02s.  Total: 1.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-meson-python-0.16.0-efbtjum24irdvzjoqvdh7vi2w2tnvnqr
==> Installing py-numpy-2.2.2-a6vg7j7jquwtuhzg437wky5c53hawywx [87/91]
==> No binary for py-numpy-2.2.2-a6vg7j7jquwtuhzg437wky5c53hawywx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ed/ed6906f61834d687738d25988ae117683705636936cc605be0bb208b23df4d8f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.2-a6vg7j7jquwtuhzg437wky5c53hawywx
  Stage: 3.34s.  Install: 49.23s.  Post-install: 0.25s.  Total: 52.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-numpy-2.2.2-a6vg7j7jquwtuhzg437wky5c53hawywx
==> Installing nlopt-2.9.1-4beohrepze33vspeixi3wuuznbn7t6qn [88/91]
==> No binary for nlopt-2.9.1-4beohrepze33vspeixi3wuuznbn7t6qn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-4beohrepze33vspeixi3wuuznbn7t6qn
  Stage: 0.94s.  Cmake: 1.49s.  Build: 5.87s.  Install: 0.05s.  Post-install: 0.03s.  Total: 8.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nlopt-2.9.1-4beohrepze33vspeixi3wuuznbn7t6qn
==> Installing platoengine-develop-hypp2nvi557ux5chpwievq5bktii4vfx [89/91]
==> No binary for platoengine-develop-hypp2nvi557ux5chpwievq5bktii4vfx found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoengine-develop-hypp2nvi557ux5chpwievq5bktii4vfx/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-hypp2nvi557ux5chpwievq5bktii4vfx
  Stage: 0.00s.  Cmake: 1.95s.  Build: 2m 11.88s.  Install: 0.73s.  Post-install: 1.00s.  Total: 2m 15.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoengine-develop-hypp2nvi557ux5chpwievq5bktii4vfx
==> Installing platoanalyze-develop-3ypbjabopt6rec6k6rksbdzbqnmz7kex [90/91]
==> No binary for platoanalyze-develop-3ypbjabopt6rec6k6rksbdzbqnmz7kex found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoanalyze-develop-3ypbjabopt6rec6k6rksbdzbqnmz7kex/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-3ypbjabopt6rec6k6rksbdzbqnmz7kex
  Stage: 0.00s.  Cmake: 1.87s.  Build: 14m 35.94s.  Install: 2.18s.  Post-install: 3.45s.  Total: 14m 43.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoanalyze-develop-3ypbjabopt6rec6k6rksbdzbqnmz7kex
==> Installing morphormtests-main-3adxui7zv3v2x2elkaizodmxxlkfezhv [91/91]
==> No binary for morphormtests-main-3adxui7zv3v2x2elkaizodmxxlkfezhv found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/morphormtests-main-3adxui7zv3v2x2elkaizodmxxlkfezhv/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-3adxui7zv3v2x2elkaizodmxxlkfezhv
  Stage: 0.00s.  Cmake: 0.67s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.05s.  Total: 0.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/morphormtests-main-3adxui7zv3v2x2elkaizodmxxlkfezhv
==> Updating view at /projects/NT_Morph/.spack-env/view
+ return 0
+ '[' 0 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"MF Build","message":"Passing","color":"green"}'
+ ENG_BUILD_DIR=/projects/NT_Morph/engine/build
+ echo ''

+ echo 'Test location is /projects/NT_Morph/engine/build'
Test location is /projects/NT_Morph/engine/build
+ echo ''

+ ctest --test-dir /projects/NT_Morph/engine/build
Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.04 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.60 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.05 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   12.09 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  12.09 sec*proc (1 test)
small    =   0.69 sec*proc (4 tests)

Total Test time (real) =  12.78 sec
+ '[' 0 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"MFEng Tests","message":"Passing","color":"green"}'
+ MFMORPH_BUILD_DIR=/projects/NT_Morph/morphormtests/build
+ echo ''

+ echo 'Test location is /projects/NT_Morph/morphormtests/build'
Test location is /projects/NT_Morph/morphormtests/build
+ echo ''

+ ctest --test-dir /projects/NT_Morph/morphormtests/build
Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/88 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    0.59 sec
      Start  2: runPlatoMainUnitTester
 2/88 Test  #2: runPlatoMainUnitTester ................................   Passed   12.21 sec
      Start  3: runPlatoOperationsUnitTester
 3/88 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.06 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/88 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.00 sec
      Start  5: runPlatoToolsUnitTester
 5/88 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.03 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/88 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed   16.53 sec
      Start  7: Analyze_MassProp3D_MMA
 7/88 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  151.92 sec
      Start  8: Analyze_CompMin2D_OC
 8/88 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.94 sec
      Start  9: Analyze_PruneRefine_2D
 9/88 Test  #9: Analyze_PruneRefine_2D ................................   Passed    7.62 sec
      Start 10: Analyze_PruneRefine_3D
10/88 Test #10: Analyze_PruneRefine_3D ................................   Passed   73.68 sec
      Start 11: Analyze_LocalConstraint_3D
11/88 Test #11: Analyze_LocalConstraint_3D ............................   Passed   13.14 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/88 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   39.73 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/88 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.82 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/88 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.74 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/88 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  212.84 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/88 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.25 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/88 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  519.61 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/88 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  128.02 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/88 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  128.12 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/88 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   18.09 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/88 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  346.48 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/88 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  159.89 sec
      Start 23: Analyze_NLMech2D_MMA
23/88 Test #23: Analyze_NLMech2D_MMA ..................................   Passed  101.97 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/88 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   38.09 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/88 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  140.35 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/88 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    7.03 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/88 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   88.95 sec
      Start 28: Analyze_MultiScenario
28/88 Test #28: Analyze_MultiScenario .................................   Passed  163.53 sec
      Start 29: Analyze_Mech2D_Inverse_MMA
29/88 Test #29: Analyze_Mech2D_Inverse_MMA ............................   Passed    5.26 sec
      Start 30: Analyze_NLThermoMech2D_MMA
30/88 Test #30: Analyze_NLThermoMech2D_MMA ............................   Passed  103.81 sec
      Start 31: Analyze_Thermal_Radiation_MMA
31/88 Test #31: Analyze_Thermal_Radiation_MMA .........................   Passed   41.50 sec
      Start 32: Analyze_ParallelESP_MMA
32/88 Test #32: Analyze_ParallelESP_MMA ...............................***Failed    0.28 sec
      Start 33: Elastic_Tet4_timing
33/88 Test #33: Elastic_Tet4_timing ...................................   Passed    0.00 sec
      Start 34: Elastic_Tet4_regression
34/88 Test #34: Elastic_Tet4_regression ...............................   Passed   50.04 sec
      Start 35: Elastic_Tet4_regression_parallel
35/88 Test #35: Elastic_Tet4_regression_parallel ......................   Passed   14.66 sec
      Start 36: Elastic_Tri3_timing
36/88 Test #36: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 37: Elastic_Tri3_regression
37/88 Test #37: Elastic_Tri3_regression ...............................   Passed    0.17 sec
      Start 38: Elastic_Tri3_regression_parallel
38/88 Test #38: Elastic_Tri3_regression_parallel ......................   Passed    0.31 sec
      Start 39: JouleHeating_Tet4_timing
39/88 Test #39: JouleHeating_Tet4_timing ..............................   Passed    0.00 sec
      Start 40: JouleHeating_Tet4_regression
40/88 Test #40: JouleHeating_Tet4_regression ..........................   Passed    0.28 sec
      Start 41: Electrostatics_Tet4_timing
41/88 Test #41: Electrostatics_Tet4_timing ............................   Passed    0.00 sec
      Start 42: Electrostatics_Tet4_regression
42/88 Test #42: Electrostatics_Tet4_regression ........................   Passed    0.23 sec
      Start 43: Electrostatics_Tet4_regression_parallel
43/88 Test #43: Electrostatics_Tet4_regression_parallel ...............   Passed    0.35 sec
      Start 44: ThermalConvection_Tri3_timing
44/88 Test #44: ThermalConvection_Tri3_timing .........................   Passed    0.00 sec
      Start 45: ThermalConvection_Tri3_regression
45/88 Test #45: ThermalConvection_Tri3_regression .....................   Passed    0.30 sec
      Start 46: ThermalConvection_Tri3_regression_parallel
46/88 Test #46: ThermalConvection_Tri3_regression_parallel ............   Passed    0.37 sec
      Start 47: Thermoelastic_Tet4_timing
47/88 Test #47: Thermoelastic_Tet4_timing .............................   Passed    0.00 sec
      Start 48: Thermoelastic_Tet4_regression
48/88 Test #48: Thermoelastic_Tet4_regression .........................   Passed   86.12 sec
      Start 49: Thermoelastic_Tet4_regression_parallel
49/88 Test #49: Thermoelastic_Tet4_regression_parallel ................   Passed   25.00 sec
      Start 50: Thermoelastic_Tet4_Expr_timing
50/88 Test #50: Thermoelastic_Tet4_Expr_timing ........................   Passed    0.00 sec
      Start 51: Thermoelastic_Tet4_Expr_regression
51/88 Test #51: Thermoelastic_Tet4_Expr_regression ....................   Passed   85.94 sec
      Start 52: Thermoelastic_Tet4_Expr_regression_parallel
52/88 Test #52: Thermoelastic_Tet4_Expr_regression_parallel ...........   Passed   25.14 sec
      Start 53: MechTotalLagrangian_Hex8_timing
53/88 Test #53: MechTotalLagrangian_Hex8_timing .......................   Passed    0.00 sec
      Start 54: MechTotalLagrangian_Hex8_regression
54/88 Test #54: MechTotalLagrangian_Hex8_regression ...................   Passed    0.16 sec
      Start 55: ThermoMechTotalLagrangian_Hex8_timing
55/88 Test #55: ThermoMechTotalLagrangian_Hex8_timing .................   Passed    0.00 sec
      Start 56: ThermoMechTotalLagrangian_Hex8_regression
56/88 Test #56: ThermoMechTotalLagrangian_Hex8_regression .............   Passed    0.16 sec
      Start 57: runRealArrayUnitTests
57/88 Test #57: runRealArrayUnitTests .................................   Passed    0.03 sec
      Start 58: runExpressionParserUnitTests
58/88 Test #58: runExpressionParserUnitTests ..........................   Passed    0.03 sec
      Start 59: runBLASUnitTests
59/88 Test #59: runBLASUnitTests ......................................   Passed    0.15 sec
      Start 60: runPlatoMathHelpersUnitTests
60/88 Test #60: runPlatoMathHelpersUnitTests ..........................   Passed    0.18 sec
      Start 61: runCrsMatrixUtilsUnitTests
61/88 Test #61: runCrsMatrixUtilsUnitTests ............................   Passed    0.12 sec
      Start 62: runElementUnitTests
62/88 Test #62: runElementUnitTests ...................................   Passed    0.14 sec
      Start 63: runLinearMaterialModelUnitTests
63/88 Test #63: runLinearMaterialModelUnitTests .......................   Passed    0.12 sec
      Start 64: runMaterialBasisUnitTests
64/88 Test #64: runMaterialBasisUnitTests .............................   Passed    0.03 sec
      Start 65: runPlatoMaterialModelUnitTests
65/88 Test #65: runPlatoMaterialModelUnitTests ........................   Passed    0.13 sec
      Start 66: runPlatoMathTypesUnitTests
66/88 Test #66: runPlatoMathTypesUnitTests ............................   Passed    0.03 sec
      Start 67: runPlatoSpatialModelUnitTests
67/88 Test #67: runPlatoSpatialModelUnitTests .........................   Passed    0.15 sec
      Start 68: runReadDataUnitTests
68/88 Test #68: runReadDataUnitTests ..................................   Passed    0.13 sec
      Start 69: runTensorNormUnitTests
69/88 Test #69: runTensorNormUnitTests ................................   Passed    0.04 sec
      Start 70: runReadWriteUtilitiesUnitTests
70/88 Test #70: runReadWriteUtilitiesUnitTests ........................   Passed    0.13 sec
      Start 71: runAugmentedLagrangianCriterionUnitTests
71/88 Test #71: runAugmentedLagrangianCriterionUnitTests ..............   Passed    0.72 sec
      Start 72: runAugLagStressUnitTests
72/88 Test #72: runAugLagStressUnitTests ..............................   Passed    0.19 sec
      Start 73: runCriterionStateResponseUnitTests
73/88 Test #73: runCriterionStateResponseUnitTests ....................   Passed    0.17 sec
      Start 74: runEllipticNitscheUnitTests
74/88 Test #74: runEllipticNitscheUnitTests ...........................   Passed    0.16 sec
      Start 75: runElastic_Tet10UnitTests
75/88 Test #75: runElastic_Tet10UnitTests .............................   Passed    0.18 sec
      Start 76: runElastostaticTotalLagrangianUnitTests
76/88 Test #76: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.16 sec
      Start 77: runElastostaticUnitTests
77/88 Test #77: runElastostaticUnitTests ..............................   Passed    0.18 sec
      Start 78: runElectroelasticUnitTests
78/88 Test #78: runElectroelasticUnitTests ............................   Passed    0.13 sec
      Start 79: runElectrostaticsUnitTests
79/88 Test #79: runElectrostaticsUnitTests ............................   Passed    0.15 sec
      Start 80: runElectroThermalUnitTests
80/88 Test #80: runElectroThermalUnitTests ............................   Passed    0.15 sec
      Start 81: runSolutionFunctionUnitTests
81/88 Test #81: runSolutionFunctionUnitTests ..........................   Passed    0.14 sec
      Start 82: runSolverInterfaceUnitTests
82/88 Test #82: runSolverInterfaceUnitTests ...........................   Passed    0.18 sec
      Start 83: runThermoelasticUnitTests
83/88 Test #83: runThermoelasticUnitTests .............................   Passed    0.15 sec
      Start 84: runThermoelastostaticTotalLagrangianUnitTests
84/88 Test #84: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.16 sec
      Start 85: runThermostaticUnitTests
85/88 Test #85: runThermostaticUnitTests ..............................   Passed    0.16 sec
      Start 86: runVolumeAverageCriterionUnitTests
86/88 Test #86: runVolumeAverageCriterionUnitTests ....................   Passed    0.19 sec
      Start 87: runTachoSolverUnitTests
87/88 Test #87: runTachoSolverUnitTests ...............................   Passed    0.13 sec
      Start 88: runHelmholtzFilterUnitTests
88/88 Test #88: runHelmholtzFilterUnitTests ...........................   Passed    0.20 sec

99% tests passed, 1 tests failed out of 88

Label Time Summary:
large     = 569.35 sec*proc (2 tests)
medium    = 1172.00 sec*proc (13 tests)
small     =  21.09 sec*proc (3 tests)

Total Test time (real) = 2882.37 sec

The following tests FAILED:
	 32 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
+ '[' 8 -ne 0 ']'
+ echo '{"schemaVersion":1,"label":"MFMorp Tests","message":"Failed","color":"red"}'
+ cp /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/MFEngine_tests.md
+ cp /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/MFMorphorm_tests.md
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
+ rm -rf build build-linux-ubuntu24.04-cascadelake-3adxui7
+ cd engine
+ rm -rf build build-linux-ubuntu24.04-cascadelake-hypp2nv
+ cd analyze
+ rm -rf build build-linux-ubuntu24.04-cascadelake-3ypbjab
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
 -   aekydg5  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   nfh56ku      ^cmake@3.31.5%gcc@11.4.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   imderh2          ^curl@8.11.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   qfhonv2              ^nghttp2@1.64.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ysmzwrf                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   voqbtiu              ^openssl@3.4.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   bqilxld                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   zgozjxe          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   ofntg7a          ^zlib-ng@2.2.3%gcc@11.4.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   epsqxvx      ^cuda@11.6.2%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   gzvdz6u          ^libxml2@2.13.5%gcc@11.4.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2mp4dhm              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   sf6c4bl              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   3ijd5rs      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   ifkfmlg          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   7dcscjv              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   krhnxpv              ^expat@2.6.4%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ismtjfa                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6kink56                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ab6zjxs              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   def6m65              ^gettext@0.23.1%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2unuxqp                  ^tar@1.35%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   nhcsfjp                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   ebdzvx2              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   nncwtcj              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   2qhoaho              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   dw64g7z              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zx6yx3u              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3rkte2g      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  twdww56      ^glibc@2.39%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   nzymv32      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   o6plwm3      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   r4wrmey          ^openmpi@5.0.6%gcc@11.4.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   qgra5bt              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ddlxs5o                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   xylqi22                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   n6mqwpa              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   xyc254t              ^hwloc@2.11.1%gcc@11.4.0~cairo+cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   2fktiav                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wbh4osh                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vyky62w              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kk4plsc              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   a46snpk                  ^findutils@4.10.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   w4vh6od              ^numactl@2.0.18%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2rg7fru              ^openssh@9.9p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lsiry6c                  ^krb5@1.21.3%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   m3cybhi                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qolsqjz                  ^libedit@3.1-20240808%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7l7srxb              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   qhldtfu                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   63skyn2              ^pmix@5.0.5%gcc@11.4.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   e3quyex          ^pkgconf@2.3.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   edudndo      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   isi3low      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   gy7v52f          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu24.04-cascadelake
 -   gthd6qi          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   z5n5vz6          ^netlib-lapack@3.12.1%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake
 -   a2666hh          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   2t3yzfr              ^cgns@4.5.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   n6fktk7              ^kokkos-nvcc-wrapper@4.5.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   nps5sqt              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rgdygsu              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   kilu673              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   h2qylu7                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   ibmvo6z                      ^lz4@1.10.0%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   zuee427                      ^snappy@1.2.1%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   oworall                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   wmspowi                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   irnyorg              ^openblas@0.3.29%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   7wahlsv              ^parallel-netcdf@1.14.0%gcc@11.4.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   o42qdk6              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   h6c3hie              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   24pmxwj      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   7nxgm2o          ^boost@1.87.0%gcc@11.4.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   abxdvgk          ^googletest@1.15.2%gcc@11.4.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   e36mkn6          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cyaegve              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   bttta4i          ^jsoncpp@1.9.6%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   lnrkn2s          ^nlopt@2.9.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   64god7a              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   qqqb3xt              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yenfwsh                  ^pcre2@10.44%gcc@11.4.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   gx7olbn          ^py-numpy@2.2.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   e5pdkcl              ^py-cython@3.0.11%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   u4bnpgj                  ^py-setuptools@75.8.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   zjsuwnn              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   rrddmp5                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   oi4wl4q                      ^ninja@1.12.1%gcc@11.4.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   xwfden6                          ^re2c@3.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ltgc2vn                  ^py-packaging@24.2%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   gxqnofi                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   ly7nac2                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   xusk7ls              ^py-pip@24.3.1%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   7rmovc4              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
[+] /usr (external glibc-2.39-twdww56ekgl6wyykorxplahorr7hytk2)
==> Installing gcc-runtime-11.4.0-3rkte2g7xlwevf2yxs324ag35w47fith [2/94]
==> No binary for gcc-runtime-11.4.0-3rkte2g7xlwevf2yxs324ag35w47fith found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-3rkte2g7xlwevf2yxs324ag35w47fith
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.03s.  Total: 0.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-3rkte2g7xlwevf2yxs324ag35w47fith
==> Installing boost-1.87.0-7nxgm2ohpffbffrxxpxeqlsgd23wqj3d [3/94]
==> No binary for boost-1.87.0-7nxgm2ohpffbffrxxpxeqlsgd23wqj3d found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-7nxgm2ohpffbffrxxpxeqlsgd23wqj3d
  Stage: 15.24s.  Install: 1m 2.61s.  Post-install: 2.10s.  Total: 1m 19.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-7nxgm2ohpffbffrxxpxeqlsgd23wqj3d
==> Installing ca-certificates-mozilla-2023-05-30-bqilxldg6ehtout5ec4oen5qnkqvm6hb [4/94]
==> No binary for ca-certificates-mozilla-2023-05-30-bqilxldg6ehtout5ec4oen5qnkqvm6hb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-bqilxldg6ehtout5ec4oen5qnkqvm6hb
  Stage: 0.00s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-bqilxldg6ehtout5ec4oen5qnkqvm6hb
==> Installing gmake-4.4.1-nzymv32vju4xxxkdxpzsma7xrvkqp2fr [5/94]
==> No binary for gmake-4.4.1-nzymv32vju4xxxkdxpzsma7xrvkqp2fr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-nzymv32vju4xxxkdxpzsma7xrvkqp2fr
  Stage: 0.05s.  Install: 8.37s.  Post-install: 0.01s.  Total: 8.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-nzymv32vju4xxxkdxpzsma7xrvkqp2fr
==> Installing pkgconf-2.3.0-e3quyexvcdk6tiorwqzr5rfgensen2p7 [6/94]
==> No binary for pkgconf-2.3.0-e3quyexvcdk6tiorwqzr5rfgensen2p7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-e3quyexvcdk6tiorwqzr5rfgensen2p7
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 1.59s.  Build: 0.80s.  Install: 0.14s.  Post-install: 0.01s.  Total: 2.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pkgconf-2.3.0-e3quyexvcdk6tiorwqzr5rfgensen2p7
==> Installing libiconv-1.17-2mp4dhmrfoao6ilqsu655ulchu6tbtgv [7/94]
==> No binary for libiconv-1.17-2mp4dhmrfoao6ilqsu655ulchu6tbtgv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2mp4dhmrfoao6ilqsu655ulchu6tbtgv
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.81s.  Build: 6.63s.  Install: 0.37s.  Post-install: 0.03s.  Total: 14.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libiconv-1.17-2mp4dhmrfoao6ilqsu655ulchu6tbtgv
==> Installing xz-5.4.6-sf6c4bll7bbee42mo6zcgi6phepqzkdw [8/94]
==> No binary for xz-5.4.6-sf6c4bll7bbee42mo6zcgi6phepqzkdw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-sf6c4bll7bbee42mo6zcgi6phepqzkdw
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 4.42s.  Build: 2.51s.  Install: 0.75s.  Post-install: 0.04s.  Total: 7.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/xz-5.4.6-sf6c4bll7bbee42mo6zcgi6phepqzkdw
==> Installing libffi-3.4.6-ebdzvx2tgb22yjc24gn3z3mnqh22qbgg [9/94]
==> No binary for libffi-3.4.6-ebdzvx2tgb22yjc24gn3z3mnqh22qbgg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-ebdzvx2tgb22yjc24gn3z3mnqh22qbgg
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.55s.  Build: 0.88s.  Install: 0.16s.  Post-install: 0.01s.  Total: 3.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libffi-3.4.6-ebdzvx2tgb22yjc24gn3z3mnqh22qbgg
==> Installing numdiff-5.9.0-edudndonx62qzzsvbkjbv76tor36dwzp [10/94]
==> No binary for numdiff-5.9.0-edudndonx62qzzsvbkjbv76tor36dwzp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-edudndonx62qzzsvbkjbv76tor36dwzp
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.40s.  Build: 0.13s.  Install: 0.26s.  Post-install: 0.01s.  Total: 2.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-edudndonx62qzzsvbkjbv76tor36dwzp
==> Installing berkeley-db-18.1.40-qhldtfuhaox2vl2b7sqq4x42ydjiw4bs [11/94]
==> No binary for berkeley-db-18.1.40-qhldtfuhaox2vl2b7sqq4x42ydjiw4bs found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-qhldtfuhaox2vl2b7sqq4x42ydjiw4bs
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 7.46s.  Build: 5.11s.  Install: 0.24s.  Post-install: 0.02s.  Total: 13.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-qhldtfuhaox2vl2b7sqq4x42ydjiw4bs
==> Installing libsigsegv-2.14-xylqi22znuvfxevq6cgsus4kwpjuijdx [12/94]
==> No binary for libsigsegv-2.14-xylqi22znuvfxevq6cgsus4kwpjuijdx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-xylqi22znuvfxevq6cgsus4kwpjuijdx
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.50s.  Build: 0.44s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-xylqi22znuvfxevq6cgsus4kwpjuijdx
==> Installing openblas-0.3.29-irnyorg7fomffdajqa53ywgd5kho5me5 [13/94]
==> No binary for openblas-0.3.29-irnyorg7fomffdajqa53ywgd5kho5me5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-irnyorg7fomffdajqa53ywgd5kho5me5
  Stage: 0.71s.  Edit: 0.00s.  Build: 3m 31.75s.  Install: 1.30s.  Post-install: 0.10s.  Total: 3m 33.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-0.3.29-irnyorg7fomffdajqa53ywgd5kho5me5
==> Installing lz4-1.10.0-ibmvo6zgdiquq5n2nk6phyfu7uzq3f6a [14/94]
==> No binary for lz4-1.10.0-ibmvo6zgdiquq5n2nk6phyfu7uzq3f6a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-ibmvo6zgdiquq5n2nk6phyfu7uzq3f6a
  Stage: 0.01s.  Edit: 0.00s.  Build: 5.83s.  Install: 0.06s.  Post-install: 0.01s.  Total: 5.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/lz4-1.10.0-ibmvo6zgdiquq5n2nk6phyfu7uzq3f6a
==> Installing util-macros-1.20.1-wbh4oshpisajrmlyzai6lg3x6ax3ngx7 [15/94]
==> No binary for util-macros-1.20.1-wbh4oshpisajrmlyzai6lg3x6ax3ngx7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-wbh4oshpisajrmlyzai6lg3x6ax3ngx7
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-wbh4oshpisajrmlyzai6lg3x6ax3ngx7
==> Installing zlib-1.3.1-h6c3hiepk5qqiukbhh4pxjpkgj2kagef [16/94]
==> No binary for zlib-1.3.1-h6c3hiepk5qqiukbhh4pxjpkgj2kagef found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-h6c3hiepk5qqiukbhh4pxjpkgj2kagef
  Stage: 0.03s.  Edit: 0.25s.  Build: 0.42s.  Install: 0.09s.  Post-install: 0.01s.  Total: 0.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1-h6c3hiepk5qqiukbhh4pxjpkgj2kagef
==> Installing libmd-1.0.4-6kink56q7wg5rn5uuon5vsdnu6cyulws [17/94]
==> No binary for libmd-1.0.4-6kink56q7wg5rn5uuon5vsdnu6cyulws found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-6kink56q7wg5rn5uuon5vsdnu6cyulws
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.04s.  Build: 0.48s.  Install: 0.12s.  Post-install: 0.01s.  Total: 2.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libmd-1.0.4-6kink56q7wg5rn5uuon5vsdnu6cyulws
==> Installing pcre2-10.44-yenfwshjwtqfmrkbm5p4glvldvcrlofz [18/94]
==> No binary for pcre2-10.44-yenfwshjwtqfmrkbm5p4glvldvcrlofz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-yenfwshjwtqfmrkbm5p4glvldvcrlofz
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 2.22s.  Build: 11.25s.  Install: 0.36s.  Post-install: 0.04s.  Total: 14.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pcre2-10.44-yenfwshjwtqfmrkbm5p4glvldvcrlofz
==> Installing zstd-1.5.6-wmspowiuu5mvoqrrverwxsz2hahpetkm [19/94]
==> No binary for zstd-1.5.6-wmspowiuu5mvoqrrverwxsz2hahpetkm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-wmspowiuu5mvoqrrverwxsz2hahpetkm
  Stage: 0.05s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.24s.  Post-install: 0.01s.  Total: 12.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zstd-1.5.6-wmspowiuu5mvoqrrverwxsz2hahpetkm
==> Installing zlib-ng-2.2.3-ofntg7awp6i6ivtoxsgzkp7br7slhm5x [20/94]
==> No binary for zlib-ng-2.2.3-ofntg7awp6i6ivtoxsgzkp7br7slhm5x found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-ofntg7awp6i6ivtoxsgzkp7br7slhm5x
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 2.02s.  Build: 0.88s.  Install: 0.06s.  Post-install: 0.01s.  Total: 3.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.3-ofntg7awp6i6ivtoxsgzkp7br7slhm5x
==> Installing ncurses-6.5-zgozjxegvqd5qrzwuwnhodl6gzhtjnid [21/94]
==> No binary for ncurses-6.5-zgozjxegvqd5qrzwuwnhodl6gzhtjnid found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-zgozjxegvqd5qrzwuwnhodl6gzhtjnid
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 19.45s.  Build: 13.06s.  Install: 3.63s.  Post-install: 0.36s.  Total: 36.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ncurses-6.5-zgozjxegvqd5qrzwuwnhodl6gzhtjnid
==> Installing util-linux-uuid-2.40.2-zx6yx3u2fcwkca44s46ledjlmwvviajh [22/94]
==> No binary for util-linux-uuid-2.40.2-zx6yx3u2fcwkca44s46ledjlmwvviajh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-zx6yx3u2fcwkca44s46ledjlmwvviajh
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 9.53s.  Build: 0.53s.  Install: 0.27s.  Post-install: 0.03s.  Total: 10.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-zx6yx3u2fcwkca44s46ledjlmwvviajh
==> Installing diffutils-3.10-ysmzwrffrndtijw5qcwry6nnjg23tdrk [23/94]
==> No binary for diffutils-3.10-ysmzwrffrndtijw5qcwry6nnjg23tdrk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-ysmzwrffrndtijw5qcwry6nnjg23tdrk
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 17.24s.  Build: 1.35s.  Install: 0.34s.  Post-install: 0.02s.  Total: 19.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/diffutils-3.10-ysmzwrffrndtijw5qcwry6nnjg23tdrk
==> Installing libpciaccess-0.17-2fktiavto3xyc6azuefhymlbg2ypgr6x [24/94]
==> No binary for libpciaccess-0.17-2fktiavto3xyc6azuefhymlbg2ypgr6x found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-2fktiavto3xyc6azuefhymlbg2ypgr6x
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.48s.  Build: 0.68s.  Install: 0.12s.  Post-install: 0.01s.  Total: 3.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2fktiavto3xyc6azuefhymlbg2ypgr6x
==> Installing libbsd-0.12.2-ismtjfa2qwmhtxlsqfnh6ouivfxw325w [25/94]
==> No binary for libbsd-0.12.2-ismtjfa2qwmhtxlsqfnh6ouivfxw325w found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-ismtjfa2qwmhtxlsqfnh6ouivfxw325w
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 3.75s.  Build: 1.00s.  Install: 0.19s.  Post-install: 0.04s.  Total: 5.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-ismtjfa2qwmhtxlsqfnh6ouivfxw325w
==> Installing swig-4.1.1-qqqb3xtsbim22izpc2n6o7kcdjvhdj2g [26/94]
==> No binary for swig-4.1.1-qqqb3xtsbim22izpc2n6o7kcdjvhdj2g found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-qqqb3xtsbim22izpc2n6o7kcdjvhdj2g
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 3.67s.  Build: 3.93s.  Install: 1.83s.  Post-install: 0.11s.  Total: 9.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/swig-4.1.1-qqqb3xtsbim22izpc2n6o7kcdjvhdj2g
==> Installing pigz-2.8-nhcsfjpqnzas34kialtpbllfmmpgj2t3 [27/94]
==> No binary for pigz-2.8-nhcsfjpqnzas34kialtpbllfmmpgj2t3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-nhcsfjpqnzas34kialtpbllfmmpgj2t3
  Stage: 0.01s.  Edit: 0.00s.  Build: 1.13s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pigz-2.8-nhcsfjpqnzas34kialtpbllfmmpgj2t3
==> Installing libxml2-2.13.5-gzvdz6uxrinoccigiznbxbbk3hl5dslk [28/94]
==> No binary for libxml2-2.13.5-gzvdz6uxrinoccigiznbxbbk3hl5dslk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-gzvdz6uxrinoccigiznbxbbk3hl5dslk/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-gzvdz6uxrinoccigiznbxbbk3hl5dslk/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-gzvdz6uxrinoccigiznbxbbk3hl5dslk
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 2.23s.  Build: 4.67s.  Install: 0.18s.  Post-install: 0.03s.  Total: 7.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxml2-2.13.5-gzvdz6uxrinoccigiznbxbbk3hl5dslk
==> Installing libedit-3.1-20240808-qolsqjzlvrebumd34oczkwmxzr6gpbnk [29/94]
==> No binary for libedit-3.1-20240808-qolsqjzlvrebumd34oczkwmxzr6gpbnk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-qolsqjzlvrebumd34oczkwmxzr6gpbnk
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 3.13s.  Build: 1.56s.  Install: 0.14s.  Post-install: 0.01s.  Total: 4.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libedit-3.1-20240808-qolsqjzlvrebumd34oczkwmxzr6gpbnk
==> Installing readline-8.2-2qhoahonejyz65boqzvxo2rcfrh4szf4 [30/94]
==> No binary for readline-8.2-2qhoahonejyz65boqzvxo2rcfrh4szf4 found: installing from source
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
==> readline: Successfully installed readline-8.2-2qhoahonejyz65boqzvxo2rcfrh4szf4
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 3.32s.  Build: 1.05s.  Install: 0.09s.  Post-install: 0.02s.  Total: 4.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/readline-8.2-2qhoahonejyz65boqzvxo2rcfrh4szf4
==> Installing bzip2-1.0.8-7dcscjvs3ce5unobwsr6g6jfc7e5wai4 [31/94]
==> No binary for bzip2-1.0.8-7dcscjvs3ce5unobwsr6g6jfc7e5wai4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-7dcscjvs3ce5unobwsr6g6jfc7e5wai4
  Stage: 0.02s.  Install: 1.57s.  Post-install: 0.01s.  Total: 1.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-7dcscjvs3ce5unobwsr6g6jfc7e5wai4
==> Installing nghttp2-1.64.0-qfhonv2xplbqa5tu5fea2ji6ixckukld [32/94]
==> No binary for nghttp2-1.64.0-qfhonv2xplbqa5tu5fea2ji6ixckukld found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-qfhonv2xplbqa5tu5fea2ji6ixckukld
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 5.79s.  Build: 2.45s.  Install: 0.18s.  Post-install: 0.01s.  Total: 8.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nghttp2-1.64.0-qfhonv2xplbqa5tu5fea2ji6ixckukld
==> Installing m4-1.4.19-ddlxs5octdg23lex72pgygxdjbtlcdm2 [33/94]
==> No binary for m4-1.4.19-ddlxs5octdg23lex72pgygxdjbtlcdm2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-ddlxs5octdg23lex72pgygxdjbtlcdm2
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 21.98s.  Build: 4.47s.  Install: 0.38s.  Post-install: 0.02s.  Total: 26.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/m4-1.4.19-ddlxs5octdg23lex72pgygxdjbtlcdm2
==> Installing expat-2.6.4-krhnxpvbd5pzapuvzblxoa3bxsbhacy7 [34/94]
==> No binary for expat-2.6.4-krhnxpvbd5pzapuvzblxoa3bxsbhacy7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-krhnxpvbd5pzapuvzblxoa3bxsbhacy7
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 2.76s.  Build: 3.61s.  Install: 0.17s.  Post-install: 0.01s.  Total: 6.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/expat-2.6.4-krhnxpvbd5pzapuvzblxoa3bxsbhacy7
==> Installing cuda-11.6.2-epsqxvxws5wfnovtozpgoyier53j53uy [35/94]
==> No binary for cuda-11.6.2-epsqxvxws5wfnovtozpgoyier53j53uy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/99/99b7a73dcc52a52cef4c1fceb4a60c3015ac9b6404082c1677d9efdaba1d4593
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.6.2-epsqxvxws5wfnovtozpgoyier53j53uy
  Stage: 7m 35.39s.  Install: 1m 10.36s.  Post-install: 5.67s.  Total: 8m 51.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-epsqxvxws5wfnovtozpgoyier53j53uy
==> Installing gdbm-1.23-ab6zjxslsjxnz3ez4tsomevurnyufg5i [36/94]
==> No binary for gdbm-1.23-ab6zjxslsjxnz3ez4tsomevurnyufg5i found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-ab6zjxslsjxnz3ez4tsomevurnyufg5i
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.62s.  Build: 1.55s.  Install: 0.37s.  Post-install: 0.02s.  Total: 4.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gdbm-1.23-ab6zjxslsjxnz3ez4tsomevurnyufg5i
==> Installing sqlite-3.46.0-dw64g7zyoblu6q5kvv3mgsjerex2gm5i [37/94]
==> No binary for sqlite-3.46.0-dw64g7zyoblu6q5kvv3mgsjerex2gm5i found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-dw64g7zyoblu6q5kvv3mgsjerex2gm5i
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 2.05s.  Build: 1m 0.71s.  Install: 0.13s.  Post-install: 0.04s.  Total: 1m 3.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-dw64g7zyoblu6q5kvv3mgsjerex2gm5i
==> Installing tar-1.35-2unuxqpw3ra4bkq3tsvjfpetgenmyz7k [38/94]
==> No binary for tar-1.35-2unuxqpw3ra4bkq3tsvjfpetgenmyz7k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-2unuxqpw3ra4bkq3tsvjfpetgenmyz7k
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 20.50s.  Build: 2.12s.  Install: 0.29s.  Post-install: 0.01s.  Total: 23.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tar-1.35-2unuxqpw3ra4bkq3tsvjfpetgenmyz7k
==> Installing bison-3.8.2-m3cybhieeu6gdzb5npyeht6lq5m7omo6 [39/94]
==> No binary for bison-3.8.2-m3cybhieeu6gdzb5npyeht6lq5m7omo6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-m3cybhieeu6gdzb5npyeht6lq5m7omo6
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 16.71s.  Build: 1.53s.  Install: 0.62s.  Post-install: 0.05s.  Total: 19.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bison-3.8.2-m3cybhieeu6gdzb5npyeht6lq5m7omo6
==> Installing kokkos-nvcc-wrapper-4.5.01-n6fktk7zzirrxxq4tzra7scix5naxczj [40/94]
==> No binary for kokkos-nvcc-wrapper-4.5.01-n6fktk7zzirrxxq4tzra7scix5naxczj found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.5.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.5.01-n6fktk7zzirrxxq4tzra7scix5naxczj
  Stage: 2.03s.  Install: 0.00s.  Post-install: 0.01s.  Total: 2.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.5.01-n6fktk7zzirrxxq4tzra7scix5naxczj
==> Installing hwloc-2.11.1-xyc254tey4tzqdyt5354ko7cq7q57gw6 [41/94]
==> No binary for hwloc-2.11.1-xyc254tey4tzqdyt5354ko7cq7q57gw6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-xyc254tey4tzqdyt5354ko7cq7q57gw6
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.50s.  Build: 5.56s.  Install: 0.46s.  Post-install: 0.08s.  Total: 13.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-xyc254tey4tzqdyt5354ko7cq7q57gw6
==> Installing perl-5.40.0-7l7srxbyfgs2wa5mjsrid3knrbkd44zy [42/94]
==> No binary for perl-5.40.0-7l7srxbyfgs2wa5mjsrid3knrbkd44zy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-7l7srxbyfgs2wa5mjsrid3knrbkd44zy/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-7l7srxbyfgs2wa5mjsrid3knrbkd44zy/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-7l7srxbyfgs2wa5mjsrid3knrbkd44zy
  Stage: 0.51s.  Configure: 32.93s.  Build: 24.95s.  Install: 15.34s.  Post-install: 0.43s.  Total: 1m 14.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/perl-5.40.0-7l7srxbyfgs2wa5mjsrid3knrbkd44zy
==> Installing gettext-0.23.1-def6m65wg2efvzdurpw323wzokm3rfj6 [43/94]
==> No binary for gettext-0.23.1-def6m65wg2efvzdurpw323wzokm3rfj6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-def6m65wg2efvzdurpw323wzokm3rfj6
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 1m 16.71s.  Build: 1m 9.94s.  Install: 7.62s.  Post-install: 0.30s.  Total: 2m 35.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gettext-0.23.1-def6m65wg2efvzdurpw323wzokm3rfj6
==> Installing libxcrypt-4.4.35-nncwtcjdrwpwjgm2cee7dmes37f2fzy6 [44/94]
==> No binary for libxcrypt-4.4.35-nncwtcjdrwpwjgm2cee7dmes37f2fzy6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-nncwtcjdrwpwjgm2cee7dmes37f2fzy6
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 2.95s.  Build: 1.52s.  Install: 0.13s.  Post-install: 0.02s.  Total: 4.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-nncwtcjdrwpwjgm2cee7dmes37f2fzy6
==> Installing openssl-3.4.0-voqbtiusshqwuofat75rho6ervyleeqr [45/94]
==> No binary for openssl-3.4.0-voqbtiusshqwuofat75rho6ervyleeqr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-voqbtiusshqwuofat75rho6ervyleeqr
  Stage: 0.38s.  Install: 32.45s.  Post-install: 0.05s.  Total: 32.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssl-3.4.0-voqbtiusshqwuofat75rho6ervyleeqr
==> Installing autoconf-2.72-qgra5bt2hwduogxrxyklgszex7ag5g4a [46/94]
==> No binary for autoconf-2.72-qgra5bt2hwduogxrxyklgszex7ag5g4a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-qgra5bt2hwduogxrxyklgszex7ag5g4a
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.13s.  Install: 0.07s.  Post-install: 0.02s.  Total: 1.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/autoconf-2.72-qgra5bt2hwduogxrxyklgszex7ag5g4a
==> Installing findutils-4.10.0-a46snpkksy5mymooj55gb5hnnef3ohkz [47/94]
==> No binary for findutils-4.10.0-a46snpkksy5mymooj55gb5hnnef3ohkz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-a46snpkksy5mymooj55gb5hnnef3ohkz
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 24.98s.  Build: 2.62s.  Install: 0.81s.  Post-install: 0.03s.  Total: 28.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/findutils-4.10.0-a46snpkksy5mymooj55gb5hnnef3ohkz
==> Installing curl-8.11.1-imderh26bvpcugfze7i6x4ucojn4kqhy [48/94]
==> No binary for curl-8.11.1-imderh26bvpcugfze7i6x4ucojn4kqhy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-imderh26bvpcugfze7i6x4ucojn4kqhy
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 10.74s.  Build: 4.95s.  Install: 0.37s.  Post-install: 0.02s.  Total: 16.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/curl-8.11.1-imderh26bvpcugfze7i6x4ucojn4kqhy
==> Installing python-3.11.7-ifkfmlgdnekd2k76c53ym4gmmjpinkyb [49/94]
==> No binary for python-3.11.7-ifkfmlgdnekd2k76c53ym4gmmjpinkyb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-ifkfmlgdnekd2k76c53ym4gmmjpinkyb
  Stage: 0.26s.  Configure: 19.13s.  Build: 17.94s.  Install: 4.61s.  Post-install: 1.25s.  Total: 43.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-3.11.7-ifkfmlgdnekd2k76c53ym4gmmjpinkyb
==> Installing libevent-2.1.12-vyky62weotu5ycxpmtzbnxrq2rusu57d [50/94]
==> No binary for libevent-2.1.12-vyky62weotu5ycxpmtzbnxrq2rusu57d found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-vyky62weotu5ycxpmtzbnxrq2rusu57d
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 6.09s.  Build: 3.02s.  Install: 0.33s.  Post-install: 0.03s.  Total: 9.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libevent-2.1.12-vyky62weotu5ycxpmtzbnxrq2rusu57d
==> Installing automake-1.16.5-n6mqwpaxre64vaejgqklxu3hnxyftamz [51/94]
==> No binary for automake-1.16.5-n6mqwpaxre64vaejgqklxu3hnxyftamz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-n6mqwpaxre64vaejgqklxu3hnxyftamz
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 1.20s.  Build: 0.23s.  Install: 0.09s.  Post-install: 0.03s.  Total: 1.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/automake-1.16.5-n6mqwpaxre64vaejgqklxu3hnxyftamz
==> Installing libtool-2.4.7-kk4plsct4f564kqwxn53nbj7bj5pssra [52/94]
==> No binary for libtool-2.4.7-kk4plsct4f564kqwxn53nbj7bj5pssra found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-kk4plsct4f564kqwxn53nbj7bj5pssra
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 3.45s.  Build: 0.91s.  Install: 0.22s.  Post-install: 0.02s.  Total: 4.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libtool-2.4.7-kk4plsct4f564kqwxn53nbj7bj5pssra
==> Installing krb5-1.21.3-lsiry6ckgd2e72wxqg3wqsv4bjwdnejt [53/94]
==> No binary for krb5-1.21.3-lsiry6ckgd2e72wxqg3wqsv4bjwdnejt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-lsiry6ckgd2e72wxqg3wqsv4bjwdnejt
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 7.82s.  Build: 10.24s.  Install: 0.59s.  Post-install: 0.05s.  Total: 18.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/krb5-1.21.3-lsiry6ckgd2e72wxqg3wqsv4bjwdnejt
==> Installing cmake-3.31.5-nfh56kub23ezmopm7kjrxvvwkjbebjtc [54/94]
==> No binary for cmake-3.31.5-nfh56kub23ezmopm7kjrxvvwkjbebjtc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/66/66fb53a145648be56b46fa9e8ccade3a4d0dfc92e401e52ce76bdad1fea43d27.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.5-nfh56kub23ezmopm7kjrxvvwkjbebjtc
  Stage: 0.42s.  Bootstrap: 42.85s.  Build: 1m 50.12s.  Install: 2.27s.  Post-install: 1.94s.  Total: 2m 37.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cmake-3.31.5-nfh56kub23ezmopm7kjrxvvwkjbebjtc
==> Installing python-venv-1.0-64god7awiqgy4p5wflj3stg6kpjzyekg [55/94]
==> No binary for python-venv-1.0-64god7awiqgy4p5wflj3stg6kpjzyekg found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-64god7awiqgy4p5wflj3stg6kpjzyekg
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-venv-1.0-64god7awiqgy4p5wflj3stg6kpjzyekg
==> Installing esp-121Lin-3ijd5rszcx7nvy6flnzq66mrtqtnflhs [56/94]
==> No binary for esp-121Lin-3ijd5rszcx7nvy6flnzq66mrtqtnflhs found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-3ijd5rszcx7nvy6flnzq66mrtqtnflhs
  Stage: 6.63s.  Install: 0.34s.  Post-install: 0.86s.  Total: 7.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-3ijd5rszcx7nvy6flnzq66mrtqtnflhs
==> Installing re2c-3.1-xwfden6abz5hawuferqtop62u3jg3pbf [57/94]
==> No binary for re2c-3.1-xwfden6abz5hawuferqtop62u3jg3pbf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-xwfden6abz5hawuferqtop62u3jg3pbf
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 2.30s.  Build: 14.26s.  Install: 0.21s.  Post-install: 0.10s.  Total: 17.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/re2c-3.1-xwfden6abz5hawuferqtop62u3jg3pbf
==> Installing pmix-5.0.5-63skyn2rohgthdtsly5ve6xx7dw6dtk3 [58/94]
==> No binary for pmix-5.0.5-63skyn2rohgthdtsly5ve6xx7dw6dtk3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-63skyn2rohgthdtsly5ve6xx7dw6dtk3
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 12.36s.  Build: 39.73s.  Install: 1.81s.  Post-install: 0.09s.  Total: 54.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pmix-5.0.5-63skyn2rohgthdtsly5ve6xx7dw6dtk3
==> Installing numactl-2.0.18-w4vh6odolumgtkkxjw2f6ux477sfpo7e [59/94]
==> No binary for numactl-2.0.18-w4vh6odolumgtkkxjw2f6ux477sfpo7e found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-w4vh6odolumgtkkxjw2f6ux477sfpo7e
  Stage: 0.01s.  Autoreconf: 3.17s.  Configure: 1.49s.  Build: 1.18s.  Install: 0.17s.  Post-install: 0.02s.  Total: 6.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numactl-2.0.18-w4vh6odolumgtkkxjw2f6ux477sfpo7e
==> Installing openssh-9.9p1-2rg7fruazl4umy6y6dab5x5obctyernc [60/94]
==> No binary for openssh-9.9p1-2rg7fruazl4umy6y6dab5x5obctyernc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-2rg7fruazl4umy6y6dab5x5obctyernc
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 20.46s.  Build: 2.99s.  Install: 0.14s.  Post-install: 0.03s.  Total: 23.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssh-9.9p1-2rg7fruazl4umy6y6dab5x5obctyernc
==> Installing libaec-1.0.6-oworallh6mrit57xcgsjyoougpscvlhx [61/94]
==> No binary for libaec-1.0.6-oworallh6mrit57xcgsjyoougpscvlhx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-oworallh6mrit57xcgsjyoougpscvlhx
  Stage: 0.04s.  Cmake: 0.27s.  Build: 0.56s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libaec-1.0.6-oworallh6mrit57xcgsjyoougpscvlhx
==> Installing googletest-1.15.2-abxdvgkooef7efehszkbqravab6ml2gj [62/94]
==> No binary for googletest-1.15.2-abxdvgkooef7efehszkbqravab6ml2gj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-abxdvgkooef7efehszkbqravab6ml2gj
  Stage: 0.02s.  Cmake: 0.28s.  Build: 11.49s.  Install: 0.05s.  Post-install: 0.03s.  Total: 11.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.2-abxdvgkooef7efehszkbqravab6ml2gj
==> Installing arborx-v1.1-gthd6qime3pcv3u7teoxrlooogo442ol [63/94]
==> No binary for arborx-v1.1-gthd6qime3pcv3u7teoxrlooogo442ol found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-gthd6qime3pcv3u7teoxrlooogo442ol
  Stage: 0.01s.  Cmake: 0.13s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/arborx-v1.1-gthd6qime3pcv3u7teoxrlooogo442ol
==> Installing jsoncpp-1.9.6-bttta4i45t6v76akxqwhxx45cbwcaoz4 [64/94]
==> No binary for jsoncpp-1.9.6-bttta4i45t6v76akxqwhxx45cbwcaoz4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-bttta4i45t6v76akxqwhxx45cbwcaoz4
  Stage: 0.01s.  Cmake: 0.52s.  Build: 2.35s.  Install: 0.04s.  Post-install: 0.04s.  Total: 3.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-bttta4i45t6v76akxqwhxx45cbwcaoz4
==> Installing netlib-lapack-3.12.1-z5n5vz66zbsrh4rkajncjosluqgr4dvq [65/94]
==> No binary for netlib-lapack-3.12.1-z5n5vz66zbsrh4rkajncjosluqgr4dvq found: installing from source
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
==> netlib-lapack: Successfully installed netlib-lapack-3.12.1-z5n5vz66zbsrh4rkajncjosluqgr4dvq
  Stage: 0.27s.  Cmake: 3.42s.  Build: 1m 8.18s.  Install: 0.77s.  Post-install: 0.08s.  Total: 1m 12.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.1-z5n5vz66zbsrh4rkajncjosluqgr4dvq
==> Installing metis-5.1.0-rgdygsu35h76l6hjl7htvusnke4mdul5 [66/94]
==> No binary for metis-5.1.0-rgdygsu35h76l6hjl7htvusnke4mdul5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-rgdygsu35h76l6hjl7htvusnke4mdul5
  Stage: 0.10s.  Cmake: 0.36s.  Build: 1.43s.  Install: 0.07s.  Post-install: 0.02s.  Total: 2.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-rgdygsu35h76l6hjl7htvusnke4mdul5
==> Installing snappy-1.2.1-zuee427chqg7zjujxpc4utqdsrcu6r3x [67/94]
==> No binary for snappy-1.2.1-zuee427chqg7zjujxpc4utqdsrcu6r3x found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-zuee427chqg7zjujxpc4utqdsrcu6r3x
  Stage: 0.02s.  Cmake: 1.64s.  Build: 1.20s.  Install: 0.03s.  Post-install: 0.01s.  Total: 2.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/snappy-1.2.1-zuee427chqg7zjujxpc4utqdsrcu6r3x
==> Installing py-pip-24.3.1-xusk7lss2vtlurqu65nu5lvx5amyu4pt [68/94]
==> No binary for py-pip-24.3.1-xusk7lss2vtlurqu65nu5lvx5amyu4pt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-xusk7lss2vtlurqu65nu5lvx5amyu4pt
  Stage: 0.01s.  Install: 1.63s.  Post-install: 0.13s.  Total: 1.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pip-24.3.1-xusk7lss2vtlurqu65nu5lvx5amyu4pt
==> Installing ninja-1.12.1-oi4wl4qtbyvljqgfy5qj33zxpkbvqxia [69/94]
==> No binary for ninja-1.12.1-oi4wl4qtbyvljqgfy5qj33zxpkbvqxia found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-oi4wl4qtbyvljqgfy5qj33zxpkbvqxia/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-oi4wl4qtbyvljqgfy5qj33zxpkbvqxia/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-oi4wl4qtbyvljqgfy5qj33zxpkbvqxia
  Stage: 0.04s.  Configure: 16.28s.  Install: 0.01s.  Post-install: 0.03s.  Total: 16.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ninja-1.12.1-oi4wl4qtbyvljqgfy5qj33zxpkbvqxia
==> Installing openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n6h [70/94]
==> No binary for openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n6h found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n6h
  Stage: 3.94s.  Autoreconf: 0.00s.  Configure: 51.08s.  Build: 1m 33.21s.  Install: 9.65s.  Post-install: 0.41s.  Total: 2m 38.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n6h
==> Installing Tpmumps-3.0.4-cyaegvezlhzr3mfj7jzqkunrznnc445s [71/94]
==> No binary for Tpmumps-3.0.4-cyaegvezlhzr3mfj7jzqkunrznnc445s found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-cyaegvezlhzr3mfj7jzqkunrznnc445s
  Stage: 2.87s.  Autoreconf: 1.07s.  Configure: 2.17s.  Build: 11.56s.  Install: 0.07s.  Post-install: 0.02s.  Total: 17.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-cyaegvezlhzr3mfj7jzqkunrznnc445s
==> Installing c-blosc-1.21.5-h2qylu7v6ktrrszsvugdkhi2zdzkbjjh [72/94]
==> No binary for c-blosc-1.21.5-h2qylu7v6ktrrszsvugdkhi2zdzkbjjh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-h2qylu7v6ktrrszsvugdkhi2zdzkbjjh
  Stage: 0.05s.  Cmake: 0.21s.  Build: 0.61s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-h2qylu7v6ktrrszsvugdkhi2zdzkbjjh
==> Installing py-setuptools-75.8.0-u4bnpgj3fzuadsliqi4nffojncuksrfb [73/94]
==> No binary for py-setuptools-75.8.0-u4bnpgj3fzuadsliqi4nffojncuksrfb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e3/e3982f444617239225d675215d51f6ba05f845d4eec313da4418fdbb56fb27e3.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-75.8.0-u4bnpgj3fzuadsliqi4nffojncuksrfb
  Stage: 0.01s.  Install: 0.83s.  Post-install: 0.14s.  Total: 1.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-setuptools-75.8.0-u4bnpgj3fzuadsliqi4nffojncuksrfb
==> Installing py-wheel-0.41.2-7rmovc4zm7unuc7ahexpdacll2qjtwv2 [74/94]
==> No binary for py-wheel-0.41.2-7rmovc4zm7unuc7ahexpdacll2qjtwv2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-7rmovc4zm7unuc7ahexpdacll2qjtwv2
  Stage: 0.00s.  Install: 0.32s.  Post-install: 0.03s.  Total: 0.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-7rmovc4zm7unuc7ahexpdacll2qjtwv2
==> Installing amgx-2.3.0-gy7v52feky76ocuwsxk3rmbjznykxtvh [75/94]
==> No binary for amgx-2.3.0-gy7v52feky76ocuwsxk3rmbjznykxtvh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-gy7v52feky76ocuwsxk3rmbjznykxtvh
  Stage: 0.82s.  Cmake: 4.02s.  Build: 5m 18.60s.  Install: 2.80s.  Post-install: 4.42s.  Total: 5m 30.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/amgx-2.3.0-gy7v52feky76ocuwsxk3rmbjznykxtvh
==> Installing hdf5-1.12.2-o6plwm3nzpvzj3cqb7gbzpe3btyi7apx [76/94]
==> No binary for hdf5-1.12.2-o6plwm3nzpvzj3cqb7gbzpe3btyi7apx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-o6plwm3nzpvzj3cqb7gbzpe3btyi7apx
  Stage: 0.21s.  Cmake: 9.18s.  Build: 24.94s.  Install: 0.52s.  Post-install: 0.37s.  Total: 35.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-o6plwm3nzpvzj3cqb7gbzpe3btyi7apx
==> Installing parmetis-4.0.3-o42qdk6wceht53s4gtpngcjzkxybzwnw [77/94]
==> No binary for parmetis-4.0.3-o42qdk6wceht53s4gtpngcjzkxybzwnw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-o42qdk6wceht53s4gtpngcjzkxybzwnw
  Stage: 0.07s.  Cmake: 0.28s.  Build: 1.17s.  Install: 0.06s.  Post-install: 0.03s.  Total: 1.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-o42qdk6wceht53s4gtpngcjzkxybzwnw
==> Installing parallel-netcdf-1.14.0-7wahlsvgzenea4poxjd5fu53awvbhvtx [78/94]
==> No binary for parallel-netcdf-1.14.0-7wahlsvgzenea4poxjd5fu53awvbhvtx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-7wahlsvgzenea4poxjd5fu53awvbhvtx
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 10.22s.  Build: 31.40s.  Install: 0.51s.  Post-install: 0.05s.  Total: 42.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-7wahlsvgzenea4poxjd5fu53awvbhvtx
==> Installing ipopt-3.14.5-e36mkn6par5zdinw24ej2am66gucs2qa [79/94]
==> No binary for ipopt-3.14.5-e36mkn6par5zdinw24ej2am66gucs2qa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-e36mkn6par5zdinw24ej2am66gucs2qa
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 4.49s.  Build: 1m 33.35s.  Install: 0.48s.  Post-install: 0.03s.  Total: 1m 38.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-e36mkn6par5zdinw24ej2am66gucs2qa
==> Installing py-flit-core-3.9.0-gxqnofiwcpl6lwlt3o3vlpx53t6qxzew [80/94]
==> No binary for py-flit-core-3.9.0-gxqnofiwcpl6lwlt3o3vlpx53t6qxzew found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-gxqnofiwcpl6lwlt3o3vlpx53t6qxzew
  Stage: 0.01s.  Install: 0.49s.  Post-install: 0.04s.  Total: 0.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-gxqnofiwcpl6lwlt3o3vlpx53t6qxzew
==> Installing py-cython-3.0.11-e5pdkclzo335wsry5bxk3aljjqepf4dn [81/94]
==> No binary for py-cython-3.0.11-e5pdkclzo335wsry5bxk3aljjqepf4dn found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-e5pdkclzo335wsry5bxk3aljjqepf4dn
  Stage: 0.05s.  Install: 2m 31.41s.  Post-install: 0.12s.  Total: 2m 31.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-cython-3.0.11-e5pdkclzo335wsry5bxk3aljjqepf4dn
==> Installing meson-1.5.1-rrddmp5jrjakcrsbhztpiklhbnxrlszf [82/94]
==> No binary for meson-1.5.1-rrddmp5jrjakcrsbhztpiklhbnxrlszf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-rrddmp5jrjakcrsbhztpiklhbnxrlszf
  Stage: 0.10s.  Install: 1.42s.  Post-install: 0.09s.  Total: 1.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/meson-1.5.1-rrddmp5jrjakcrsbhztpiklhbnxrlszf
==> Installing matio-1.5.26-nps5sqtvkgtwq4efxt4milcz5gzzjj2c [83/94]
==> No binary for matio-1.5.26-nps5sqtvkgtwq4efxt4milcz5gzzjj2c found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-nps5sqtvkgtwq4efxt4milcz5gzzjj2c
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 3.61s.  Build: 14.43s.  Install: 0.12s.  Post-install: 0.04s.  Total: 18.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/matio-1.5.26-nps5sqtvkgtwq4efxt4milcz5gzzjj2c
==> Installing cgns-4.5.0-2t3yzfra2ivd6y7ccwbnjhovalyugnq5 [84/94]
==> No binary for cgns-4.5.0-2t3yzfra2ivd6y7ccwbnjhovalyugnq5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c72355219318755ba0a8646a8e56ee1c138cf909c1d738d258d2774fa4b529e9.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.5.0-2t3yzfra2ivd6y7ccwbnjhovalyugnq5
  Stage: 0.03s.  Cmake: 1.04s.  Build: 26.74s.  Install: 0.09s.  Post-install: 0.04s.  Total: 28.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.5.0-2t3yzfra2ivd6y7ccwbnjhovalyugnq5
==> Installing netcdf-c-4.9.2-kilu67335fql6s2o6mv52xuarm3a4xjr [85/94]
==> No binary for netcdf-c-4.9.2-kilu67335fql6s2o6mv52xuarm3a4xjr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-kilu67335fql6s2o6mv52xuarm3a4xjr
  Stage: 0.21s.  Autoreconf: 0.00s.  Configure: 9.11s.  Build: 10.97s.  Install: 0.59s.  Post-install: 0.04s.  Total: 21.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kilu67335fql6s2o6mv52xuarm3a4xjr
==> Installing py-packaging-24.2-ltgc2vnakgrsont6fplziemkzx5m4sta [86/94]
==> No binary for py-packaging-24.2-ltgc2vnakgrsont6fplziemkzx5m4sta found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-ltgc2vnakgrsont6fplziemkzx5m4sta
  Stage: 0.01s.  Install: 0.46s.  Post-install: 0.02s.  Total: 0.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-packaging-24.2-ltgc2vnakgrsont6fplziemkzx5m4sta
==> Installing trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld [87/94]
==> No binary for trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-nzymv32vju4xxxkdxpzsma7xrvkqp2fr/bin/make' '-j16'

4 errors found in build log:
     3598    [ 24%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /simple/block.c.o
     3599    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n6h/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjz
             t54umebqfcld/spack-build-a2666hh/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54um
             ebqfcld/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a266
             6hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jm
             m2pxjzt54umebqfcld/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54u
             mebqfcld/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666h
             hz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2
             pxjzt54umebqfcld/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umeb
             qfcld/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-rgdygsu35h76l
             6hjl7htvusnke4mdul5/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-o42q
             dk6wceht53s4gtpngcjzkxybzwnw/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -h6c3hiepk5qqiukbhh4pxjpkgj2kagef/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/simple/block.c.o -
             MF CMakeFiles/zoltan.dir/simple/block.c.o.d -o CMakeFiles/zoltan.d
             ir/simple/block.c.o -c /tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zolta
             n/src/simple/block.c
     3600    [ 25%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_get_sset_var.c.o
     3601    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n
             6h/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a26
             66hh -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hh
             z3vu7jmm2pxjzt54umebqfcld/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a
             2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kilu67335fql6
             s2o6mv52xuarm3a4xjr/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-7wahlsvgzenea4poxjd5fu53awvbhvtx/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_get_sset_var.c.o -MF CMakeFiles/exodus.
             dir/src/deprecated/ex_get_sset_var.c.o.d -o CMakeFiles/exodus.dir/
             src/deprecated/ex_get_sset_var.c.o -c /tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src
             /packages/seacas/libraries/exodus/src/deprecated/ex_get_sset_var.c
     3602    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-7nxgm2ohpffbffrxxpxeq
             lsgd23wqj3d/include/boost/math/special_functions/ellint_rj.hpp:22,
     3603                     from /tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/pamgen
             /rtcompiler/Registrar.C:14:
  >> 3604    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/boost-1.87.0-7nxgm2ohpffbffrxxpxeqlsgd23wqj3d/include/bo
             ost/math/tools/config.hpp:683:10: fatal error: cuda/std/array: No 
             such file or directory
     3605      683 | #include <cuda/std/array>
     3606          |          ^~~~~~~~~~~~~~~~
     3607    compilation terminated.
  >> 3608    make[2]: *** [packages/pamgen/src/CMakeFiles/pamgen.dir/build.make
             :558: packages/pamgen/src/CMakeFiles/pamgen.dir/__/rtcompiler/Regi
             strar.C.o] Error 1
     3609    make[2]: *** Waiting for unfinished jobs....
     3610    [ 25%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_get_sset_var_tab.c.o
     3611    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n
             6h/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a26
             66hh -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hh
             z3vu7jmm2pxjzt54umebqfcld/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a
             2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kilu67335fql6
             s2o6mv52xuarm3a4xjr/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-7wahlsvgzenea4poxjd5fu53awvbhvtx/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_get_sset_var_tab.c.o -MF CMakeFiles/exo
             dus.dir/src/deprecated/ex_get_sset_var_tab.c.o.d -o CMakeFiles/exo
             dus.dir/src/deprecated/ex_get_sset_var_tab.c.o -c /tmp/hansen/spac
             k-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfc
             ld/spack-src/packages/seacas/libraries/exodus/src/deprecated/ex_ge
             t_sset_var_tab.c
     3612    [ 25%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /simple/cyclic.c.o
     3613    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n6h/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjz
             t54umebqfcld/spack-build-a2666hh/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54um
             ebqfcld/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a266
             6hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jm
             m2pxjzt54umebqfcld/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54u
             mebqfcld/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666h
             hz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2
             pxjzt54umebqfcld/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umeb
             qfcld/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-rgdygsu35h76l
             6hjl7htvusnke4mdul5/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-o42q
             dk6wceht53s4gtpngcjzkxybzwnw/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -h6c3hiepk5qqiukbhh4pxjpkgj2kagef/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/simple/cyclic.c.o 
             -MF CMakeFiles/zoltan.dir/simple/cyclic.c.o.d -o CMakeFiles/zoltan
             .dir/simple/cyclic.c.o -c /tmp/hansen/spack-stage/spack-stage-tril
             inos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zo
             ltan/src/simple/cyclic.c
     3614    [ 25%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_get_var_name.c.o

     ...

     3735    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n
             6h/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a26
             66hh -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hh
             z3vu7jmm2pxjzt54umebqfcld/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a
             2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kilu67335fql6
             s2o6mv52xuarm3a4xjr/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-7wahlsvgzenea4poxjd5fu53awvbhvtx/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_nodal_var_slab.c.o -MF CMakeFiles/e
             xodus.dir/src/deprecated/ex_put_nodal_var_slab.c.o.d -o CMakeFiles
             /exodus.dir/src/deprecated/ex_put_nodal_var_slab.c.o -c /tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54u
             mebqfcld/spack-src/packages/seacas/libraries/exodus/src/deprecated
             /ex_put_nodal_var_slab.c
     3736    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n6h/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjz
             t54umebqfcld/spack-build-a2666hh/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54um
             ebqfcld/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a266
             6hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jm
             m2pxjzt54umebqfcld/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54u
             mebqfcld/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666h
             hz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2
             pxjzt54umebqfcld/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umeb
             qfcld/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-rgdygsu35h76l
             6hjl7htvusnke4mdul5/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-o42q
             dk6wceht53s4gtpngcjzkxybzwnw/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -h6c3hiepk5qqiukbhh4pxjpkgj2kagef/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/Utilities/DDirecto
             ry/DD_Set_Neighbor_Hash_Fn1.c.o -MF CMakeFiles/zoltan.dir/Utilitie
             s/DDirectory/DD_Set_Neighbor_Hash_Fn1.c.o.d -o CMakeFiles/zoltan.d
             ir/Utilities/DDirectory/DD_Set_Neighbor_Hash_Fn1.c.o -c /tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54u
             mebqfcld/spack-src/packages/zoltan/src/Utilities/DDirectory/DD_Set
             _Neighbor_Hash_Fn1.c
     3737    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n
             6h/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a26
             66hh -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hh
             z3vu7jmm2pxjzt54umebqfcld/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a
             2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kilu67335fql6
             s2o6mv52xuarm3a4xjr/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-7wahlsvgzenea4poxjd5fu53awvbhvtx/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_node_map.c.o -MF CMakeFiles/exodus.
             dir/src/deprecated/ex_put_node_map.c.o.d -o CMakeFiles/exodus.dir/
             src/deprecated/ex_put_node_map.c.o -c /tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src
             /packages/seacas/libraries/exodus/src/deprecated/ex_put_node_map.c
     3738    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n6h/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjz
             t54umebqfcld/spack-build-a2666hh/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54um
             ebqfcld/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a266
             6hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jm
             m2pxjzt54umebqfcld/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54u
             mebqfcld/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666h
             hz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2
             pxjzt54umebqfcld/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umeb
             qfcld/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-rgdygsu35h76l
             6hjl7htvusnke4mdul5/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-o42q
             dk6wceht53s4gtpngcjzkxybzwnw/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -h6c3hiepk5qqiukbhh4pxjpkgj2kagef/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/Utilities/shared/z
             oltan_align.c.o -MF CMakeFiles/zoltan.dir/Utilities/shared/zoltan_
             align.c.o.d -o CMakeFiles/zoltan.dir/Utilities/shared/zoltan_align
             .c.o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666h
             hz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/Utilities
             /shared/zoltan_align.c
     3739    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n
             6h/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a26
             66hh -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hh
             z3vu7jmm2pxjzt54umebqfcld/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a
             2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kilu67335fql6
             s2o6mv52xuarm3a4xjr/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-7wahlsvgzenea4poxjd5fu53awvbhvtx/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_node_num_map.c.o -MF CMakeFiles/exo
             dus.dir/src/deprecated/ex_put_node_num_map.c.o.d -o CMakeFiles/exo
             dus.dir/src/deprecated/ex_put_node_num_map.c.o -c /tmp/hansen/spac
             k-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfc
             ld/spack-src/packages/seacas/libraries/exodus/src/deprecated/ex_pu
             t_node_num_map.c
     3740    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh
             '
  >> 3741    make[1]: *** [CMakeFiles/Makefile2:9020: packages/pamgen/src/CMake
             Files/pamgen.dir/all] Error 2
     3742    make[1]: *** Waiting for unfinished jobs....
     3743    [ 26%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /Utilities/shared/zoltan_id.c.o
     3744    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n6h/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjz
             t54umebqfcld/spack-build-a2666hh/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54um
             ebqfcld/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a266
             6hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jm
             m2pxjzt54umebqfcld/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54u
             mebqfcld/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666h
             hz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2
             pxjzt54umebqfcld/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umeb
             qfcld/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-rgdygsu35h76l
             6hjl7htvusnke4mdul5/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-o42q
             dk6wceht53s4gtpngcjzkxybzwnw/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -h6c3hiepk5qqiukbhh4pxjpkgj2kagef/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/Utilities/shared/z
             oltan_id.c.o -MF CMakeFiles/zoltan.dir/Utilities/shared/zoltan_id.
             c.o.d -o CMakeFiles/zoltan.dir/Utilities/shared/zoltan_id.c.o -c /
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm
             2pxjzt54umebqfcld/spack-src/packages/zoltan/src/Utilities/shared/z
             oltan_id.c
     3745    [ 26%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_node_set.c.o
     3746    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n
             6h/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a26
             66hh -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hh
             z3vu7jmm2pxjzt54umebqfcld/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a
             2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kilu67335fql6
             s2o6mv52xuarm3a4xjr/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-7wahlsvgzenea4poxjd5fu53awvbhvtx/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_node_set.c.o -MF CMakeFiles/exodus.
             dir/src/deprecated/ex_put_node_set.c.o.d -o CMakeFiles/exodus.dir/
             src/deprecated/ex_put_node_set.c.o -c /tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-src
             /packages/seacas/libraries/exodus/src/deprecated/ex_put_node_set.c
     3747    [ 26%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /zz/zz_coord.c.o

     ...

     3834    [ 27%] Built target exodus
     3835    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.6-r4wrmeyyfdppvyyordo3lhr3j3we5n6h/bin/mpic+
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
             2.11.1-xyc254tey4tzqdyt5354ko7cq7q57gw6/lib:::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::: /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-epsq
             xvxws5wfnovtozpgoyier53j53uy/lib64/libcufft.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6
             .2-epsqxvxws5wfnovtozpgoyier53j53uy/lib64/libcublas.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c
             uda-11.6.2-epsqxvxws5wfnovtozpgoyier53j53uy/lib64/libcublasLt.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/cuda-11.6.2-epsqxvxws5wfnovtozpgoyier53j53uy/lib64/libcul
             ibos.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascad
             elake/gcc-11.4.0/cuda-11.6.2-epsqxvxws5wfnovtozpgoyier53j53uy/lib6
             4/libcudart.so -ldl /usr/lib/x86_64-linux-gnu/librt.a /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hw
             loc-2.11.1-xyc254tey4tzqdyt5354ko7cq7q57gw6/lib/libhwloc.so /usr/l
             ib/x86_64-linux-gnu/libdl.a
     3836    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu
             7jmm2pxjzt54umebqfcld/spack-build-a2666hh/packages/kokkos/core/src
              && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/cmake-3.31.5-nfh56kub23ezmopm7kjrxvvwkjbebjtc/bin/cm
             ake -E cmake_symlink_library libkokkoscore.so.15.0 libkokkoscore.s
             o.15 libkokkoscore.so
     3837    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh
             '
     3838    [ 27%] Built target kokkoscore
     3839    make[1]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-a2666hh
             '
  >> 3840    make: *** [Makefile:169: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld/spack-build-out.txt

==> Warning: Skipping build of platoengine-develop-24pmxwjrk6r7vq36xyay6y5zym3xzqzv since trilinos-15.0.0-a2666hhz3vu7jmm2pxjzt54umebqfcld failed
==> Warning: Skipping build of morphormtests-main-aekydg5wbk6mp6aoptmmglnxekacsqsf since platoengine-develop-24pmxwjrk6r7vq36xyay6y5zym3xzqzv failed
==> Warning: Skipping build of platoanalyze-develop-isi3lowpqz4kczmu6bzuvphxipwybp7z since platoengine-develop-24pmxwjrk6r7vq36xyay6y5zym3xzqzv failed
==> Installing py-pyproject-metadata-0.7.1-ly7nac26e7utoilvd5h6zviz3tn3hiek [88/94]
==> No binary for py-pyproject-metadata-0.7.1-ly7nac26e7utoilvd5h6zviz3tn3hiek found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-ly7nac26e7utoilvd5h6zviz3tn3hiek
  Stage: 0.01s.  Install: 0.60s.  Post-install: 0.02s.  Total: 0.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-ly7nac26e7utoilvd5h6zviz3tn3hiek
==> Installing py-meson-python-0.16.0-zjsuwnnqvddqq7ncfkvfktkjgkcvxsvg [89/94]
==> No binary for py-meson-python-0.16.0-zjsuwnnqvddqq7ncfkvfktkjgkcvxsvg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-zjsuwnnqvddqq7ncfkvfktkjgkcvxsvg
  Stage: 0.01s.  Install: 0.88s.  Post-install: 0.02s.  Total: 0.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-zjsuwnnqvddqq7ncfkvfktkjgkcvxsvg
==> Installing py-numpy-2.2.2-gx7olbnmzbzwtw2losup7pm3wqqw72ni [90/94]
==> No binary for py-numpy-2.2.2-gx7olbnmzbzwtw2losup7pm3wqqw72ni found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ed/ed6906f61834d687738d25988ae117683705636936cc605be0bb208b23df4d8f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.2-gx7olbnmzbzwtw2losup7pm3wqqw72ni
  Stage: 0.26s.  Install: 43.58s.  Post-install: 0.25s.  Total: 44.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-numpy-2.2.2-gx7olbnmzbzwtw2losup7pm3wqqw72ni
==> Installing nlopt-2.9.1-lnrkn2s5eouzq4hio4cc44efk4twcts2 [91/94]
==> No binary for nlopt-2.9.1-lnrkn2s5eouzq4hio4cc44efk4twcts2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-lnrkn2s5eouzq4hio4cc44efk4twcts2
  Stage: 0.02s.  Cmake: 1.45s.  Build: 5.32s.  Install: 0.05s.  Post-install: 0.04s.  Total: 6.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nlopt-2.9.1-lnrkn2s5eouzq4hio4cc44efk4twcts2
==> Error: morphormtests-main-aekydg5wbk6mp6aoptmmglnxekacsqsf: Package was not installed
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
