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
+++ '[' -f /proc/101807/exe ']'
++++ readlink /proc/101807/exe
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
+ echo '{"schemaVersion":1,"label":"Today is","message":"Wed Jan 22 01:06:45 AM MST 2025","color":"blue"}'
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
 -   wqxy6qk  morphormtests@main%gcc@13.3.0+analyze_tests~cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   bk3yc6n      ^cmake@3.31.4%gcc@13.3.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   r5gxau3          ^curl@8.11.1%gcc@13.3.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   jwvtcjs              ^nghttp2@1.64.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yvbtg6z                  ^diffutils@3.10%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   dmu777d              ^openssl@3.4.0%gcc@13.3.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   j4reqsd                  ^ca-certificates-mozilla@2023-05-30%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   pqtqkzr          ^ncurses@6.5%gcc@13.3.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   uu2tvmh          ^zlib-ng@2.2.3%gcc@13.3.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vd4ivq5      ^esp@121Lin%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   ausmmhc          ^python@3.11.7%gcc@13.3.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   xneixgy              ^bzip2@1.0.8%gcc@13.3.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   gvgwvsc              ^expat@2.6.4%gcc@13.3.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mkgmg3s                  ^libbsd@0.12.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   j2n4ipb                      ^libmd@1.0.4%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fz3dtnv              ^gdbm@1.23%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7qtzwla              ^gettext@0.23.1%gcc@13.3.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   okiwuk4                  ^libiconv@1.17%gcc@13.3.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   bsyg55o                  ^libxml2@2.13.5%gcc@13.3.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   drsor6f                  ^tar@1.35%gcc@13.3.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   7sbe22x                      ^pigz@2.8%gcc@13.3.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   tajdopn              ^libffi@3.4.6%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fcl2k7l              ^libxcrypt@4.4.35%gcc@13.3.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   yi45e4n              ^readline@8.2%gcc@13.3.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   5grfrim              ^sqlite@3.46.0%gcc@13.3.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   gujkmlw              ^util-linux-uuid@2.40.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3asinxx              ^xz@5.4.6%gcc@13.3.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   7snb4qo      ^gcc-runtime@13.3.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  mlmhqga      ^glibc@2.39%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   klhwl5y      ^gmake@4.4.1%gcc@13.3.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   taedfn5      ^hdf5@1.12.2%gcc@13.3.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   kzildpg          ^openmpi@5.0.6%gcc@13.3.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   nxachqo              ^autoconf@2.72%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rmzo6mj                  ^m4@1.4.19%gcc@13.3.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   2o3b5io                      ^libsigsegv@2.14%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sepakkq              ^automake@1.16.5%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sykmogo              ^hwloc@2.11.1%gcc@13.3.0~cairo~cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   rjogjwq                  ^libpciaccess@0.17%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rcgayld                      ^util-macros@1.20.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jfeymhi              ^libevent@2.1.12%gcc@13.3.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jnzxjo3              ^libtool@2.4.7%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   dfukjk3                  ^findutils@4.10.0%gcc@13.3.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   mjrujkr              ^numactl@2.0.18%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mo47py2              ^openssh@9.9p1%gcc@13.3.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jvr6z6s                  ^krb5@1.21.3%gcc@13.3.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   eduvwg6                      ^bison@3.8.2%gcc@13.3.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   iienc2u                  ^libedit@3.1-20240808%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rdqnui5              ^perl@5.40.0%gcc@13.3.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   qcrjjfr                  ^berkeley-db@18.1.40%gcc@13.3.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   64jyl6t              ^pmix@5.0.5%gcc@13.3.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   e5xcepe          ^pkgconf@2.3.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tpgretm      ^numdiff@5.9.0%gcc@13.3.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   skemyo6      ^platoanalyze@develop%gcc@13.3.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   gzpncd6          ^arborx@v1.1%gcc@13.3.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   443qx7p          ^netlib-lapack@3.12.1%gcc@13.3.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake
 -   zcdyy4j          ^trilinos@15.0.0%gcc@13.3.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   gemfnsw              ^cgns@4.5.0%gcc@13.3.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   73b7gu6              ^matio@1.5.26%gcc@13.3.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   gqcvcaw              ^metis@5.1.0%gcc@13.3.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   qkaptwg              ^netcdf-c@4.9.2%gcc@13.3.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   ig3uat3                  ^c-blosc@1.21.5%gcc@13.3.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   fy4bwhg                      ^lz4@1.10.0%gcc@13.3.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   uxns3sx                      ^snappy@1.2.1%gcc@13.3.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   3wp7j2w                  ^libaec@1.0.6%gcc@13.3.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   unieqhx                  ^zstd@1.5.6%gcc@13.3.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   um3tidd              ^openblas@0.3.29%gcc@13.3.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   dihltni              ^parallel-netcdf@1.14.0%gcc@13.3.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   txiobjm              ^parmetis@4.0.3%gcc@13.3.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   nnml2y6              ^zlib@1.3.1%gcc@13.3.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   hrgf5hy      ^platoengine@develop%gcc@13.3.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   pcptvhj          ^boost@1.87.0%gcc@13.3.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   xufcrml          ^googletest@1.15.2%gcc@13.3.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   i7ejxe3          ^ipopt@3.14.5%gcc@13.3.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   imv7jek              ^Tpmumps@3.0.4%gcc@13.3.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   x6lr57a          ^jsoncpp@1.9.6%gcc@13.3.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   uej6bg5          ^nlopt@2.9.1%gcc@13.3.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   53gzx2p              ^python-venv@1.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   ggvyuzo              ^swig@4.1.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zo565ob                  ^pcre2@10.44%gcc@13.3.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   bqlf6cd          ^py-numpy@2.2.2%gcc@13.3.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   qslpkjg              ^py-cython@3.0.11%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   i3oefuj                  ^py-setuptools@75.8.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   xnd7dig              ^py-meson-python@0.16.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   46lcn55                  ^meson@1.5.1%gcc@13.3.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   r3xl3a2                      ^ninja@1.12.1%gcc@13.3.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   yf5pklv                          ^re2c@3.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   s22333n                  ^py-packaging@24.2%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   eqemh2x                      ^py-flit-core@3.9.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   nuwtec6                  ^py-pyproject-metadata@0.7.1%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   g5j5lvk              ^py-pip@24.3.1%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   peqqvrc              ^py-wheel@0.41.2%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
==> Installing gcc-runtime-13.3.0-7snb4qo6di64ej4ax7jqfr24kpbmuzmx [2/91]
==> No binary for gcc-runtime-13.3.0-7snb4qo6di64ej4ax7jqfr24kpbmuzmx found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-13.3.0-7snb4qo6di64ej4ax7jqfr24kpbmuzmx
  Stage: 0.00s.  Install: 0.04s.  Post-install: 0.05s.  Total: 0.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gcc-runtime-13.3.0-7snb4qo6di64ej4ax7jqfr24kpbmuzmx
==> Installing ca-certificates-mozilla-2023-05-30-j4reqsdektd2xne2hp2ghnz3xthnunee [3/91]
==> No binary for ca-certificates-mozilla-2023-05-30-j4reqsdektd2xne2hp2ghnz3xthnunee found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-j4reqsdektd2xne2hp2ghnz3xthnunee
  Stage: 0.60s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ca-certificates-mozilla-2023-05-30-j4reqsdektd2xne2hp2ghnz3xthnunee
==> Installing gmake-4.4.1-klhwl5yydivl46szpveklbz7otzhg73a [4/91]
==> No binary for gmake-4.4.1-klhwl5yydivl46szpveklbz7otzhg73a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-klhwl5yydivl46szpveklbz7otzhg73a
  Stage: 0.85s.  Install: 9.19s.  Post-install: 0.01s.  Total: 10.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gmake-4.4.1-klhwl5yydivl46szpveklbz7otzhg73a
==> Installing boost-1.87.0-pcptvhjinofg2j6ct3yzxhvv7i7irn4i [5/91]
==> No binary for boost-1.87.0-pcptvhjinofg2j6ct3yzxhvv7i7irn4i found: installing from source
==> Fetching https://archives.boost.io/release/1.87.0/source/boost_1_87_0.tar.bz2
==> Fetching https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-pcptvhjinofg2j6ct3yzxhvv7i7irn4i
  Stage: 53.12s.  Install: 1m 5.03s.  Post-install: 2.09s.  Total: 2m 0.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.87.0-pcptvhjinofg2j6ct3yzxhvv7i7irn4i
==> Installing openblas-0.3.29-um3tiddfkhyfhe2ynsyxhpgq4fsgd737 [6/91]
==> No binary for openblas-0.3.29-um3tiddfkhyfhe2ynsyxhpgq4fsgd737 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.29/OpenBLAS-0.3.29.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-um3tiddfkhyfhe2ynsyxhpgq4fsgd737
  Stage: 6.85s.  Edit: 0.00s.  Build: 3m 45.81s.  Install: 1.56s.  Post-install: 0.10s.  Total: 3m 54.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.29-um3tiddfkhyfhe2ynsyxhpgq4fsgd737
==> Installing libffi-3.4.6-tajdopnhb7cnf4mwi4w74ifxijp7ik4f [7/91]
==> No binary for libffi-3.4.6-tajdopnhb7cnf4mwi4w74ifxijp7ik4f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-tajdopnhb7cnf4mwi4w74ifxijp7ik4f
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 2.59s.  Build: 1.02s.  Install: 0.16s.  Post-install: 0.01s.  Total: 4.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libffi-3.4.6-tajdopnhb7cnf4mwi4w74ifxijp7ik4f
==> Installing pkgconf-2.3.0-e5xcepemjq3ls7fytgujrz54no4qbevp [8/91]
==> No binary for pkgconf-2.3.0-e5xcepemjq3ls7fytgujrz54no4qbevp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-e5xcepemjq3ls7fytgujrz54no4qbevp
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 1.62s.  Build: 0.84s.  Install: 0.14s.  Post-install: 0.01s.  Total: 3.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pkgconf-2.3.0-e5xcepemjq3ls7fytgujrz54no4qbevp
==> Installing zlib-1.3.1-nnml2y6dnqud7kyiabizqaanwkjkq6si [9/91]
==> No binary for zlib-1.3.1-nnml2y6dnqud7kyiabizqaanwkjkq6si found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-nnml2y6dnqud7kyiabizqaanwkjkq6si
  Stage: 0.69s.  Edit: 0.25s.  Build: 0.49s.  Install: 0.08s.  Post-install: 0.01s.  Total: 1.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-nnml2y6dnqud7kyiabizqaanwkjkq6si
==> Installing numdiff-5.9.0-tpgretmvjxpcnnckfc3czxecewxwbmkf [10/91]
==> No binary for numdiff-5.9.0-tpgretmvjxpcnnckfc3czxecewxwbmkf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-tpgretmvjxpcnnckfc3czxecewxwbmkf
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 2.53s.  Build: 0.13s.  Install: 0.26s.  Post-install: 0.01s.  Total: 3.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numdiff-5.9.0-tpgretmvjxpcnnckfc3czxecewxwbmkf
==> Installing util-macros-1.20.1-rcgayldfggoqnzfisyshlpvchlrjujso [11/91]
==> No binary for util-macros-1.20.1-rcgayldfggoqnzfisyshlpvchlrjujso found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-rcgayldfggoqnzfisyshlpvchlrjujso
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-macros-1.20.1-rcgayldfggoqnzfisyshlpvchlrjujso
==> Installing pcre2-10.44-zo565obnsulqzncv3hbid2oq4qvgcmza [12/91]
==> No binary for pcre2-10.44-zo565obnsulqzncv3hbid2oq4qvgcmza found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-zo565obnsulqzncv3hbid2oq4qvgcmza
  Stage: 1.09s.  Autoreconf: 0.00s.  Configure: 2.30s.  Build: 9.12s.  Install: 0.36s.  Post-install: 0.04s.  Total: 12.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pcre2-10.44-zo565obnsulqzncv3hbid2oq4qvgcmza
==> Installing libmd-1.0.4-j2n4ipbafb7xuvxs46esnxdvuzxgrxcj [13/91]
==> No binary for libmd-1.0.4-j2n4ipbafb7xuvxs46esnxdvuzxgrxcj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-j2n4ipbafb7xuvxs46esnxdvuzxgrxcj
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 2.11s.  Build: 0.52s.  Install: 0.12s.  Post-install: 0.01s.  Total: 3.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libmd-1.0.4-j2n4ipbafb7xuvxs46esnxdvuzxgrxcj
==> Installing libsigsegv-2.14-2o3b5ionrvxzcschlblkgb6dhkvefdqr [14/91]
==> No binary for libsigsegv-2.14-2o3b5ionrvxzcschlblkgb6dhkvefdqr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-2o3b5ionrvxzcschlblkgb6dhkvefdqr
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 2.57s.  Build: 0.47s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libsigsegv-2.14-2o3b5ionrvxzcschlblkgb6dhkvefdqr
==> Installing libiconv-1.17-okiwuk4lsytbyi2rp7xvkdpmthh6ziqg [15/91]
==> No binary for libiconv-1.17-okiwuk4lsytbyi2rp7xvkdpmthh6ziqg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-okiwuk4lsytbyi2rp7xvkdpmthh6ziqg
  Stage: 1.51s.  Autoreconf: 0.00s.  Configure: 8.05s.  Build: 7.61s.  Install: 0.37s.  Post-install: 0.03s.  Total: 17.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libiconv-1.17-okiwuk4lsytbyi2rp7xvkdpmthh6ziqg
==> Installing xz-5.4.6-3asinxxgnhjbp77cux3apr3mhnzsz5nd [16/91]
==> No binary for xz-5.4.6-3asinxxgnhjbp77cux3apr3mhnzsz5nd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-3asinxxgnhjbp77cux3apr3mhnzsz5nd
  Stage: 1.09s.  Autoreconf: 0.00s.  Configure: 4.71s.  Build: 2.74s.  Install: 0.75s.  Post-install: 0.04s.  Total: 9.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/xz-5.4.6-3asinxxgnhjbp77cux3apr3mhnzsz5nd
==> Installing zlib-ng-2.2.3-uu2tvmhz6wvdxzrwtqkmknlmueyxzgm3 [17/91]
==> No binary for zlib-ng-2.2.3-uu2tvmhz6wvdxzrwtqkmknlmueyxzgm3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-uu2tvmhz6wvdxzrwtqkmknlmueyxzgm3
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 2.39s.  Build: 1.08s.  Install: 0.06s.  Post-install: 0.01s.  Total: 4.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-ng-2.2.3-uu2tvmhz6wvdxzrwtqkmknlmueyxzgm3
==> Installing zstd-1.5.6-unieqhxrqokkcaegotstjpmiojs5rlkj [18/91]
==> No binary for zstd-1.5.6-unieqhxrqokkcaegotstjpmiojs5rlkj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-unieqhxrqokkcaegotstjpmiojs5rlkj
  Stage: 0.96s.  Edit: 0.00s.  Build: 0.00s.  Install: 15.12s.  Post-install: 0.01s.  Total: 16.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zstd-1.5.6-unieqhxrqokkcaegotstjpmiojs5rlkj
==> Installing berkeley-db-18.1.40-qcrjjfrlxmitb4ubt2deqxrpcbwbwtof [19/91]
==> No binary for berkeley-db-18.1.40-qcrjjfrlxmitb4ubt2deqxrpcbwbwtof found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-qcrjjfrlxmitb4ubt2deqxrpcbwbwtof
  Stage: 6.92s.  Autoreconf: 0.00s.  Configure: 7.77s.  Build: 5.73s.  Install: 0.23s.  Post-install: 0.02s.  Total: 20.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/berkeley-db-18.1.40-qcrjjfrlxmitb4ubt2deqxrpcbwbwtof
==> Installing lz4-1.10.0-fy4bwhgfroknieesczegzsc3lndzo2e3 [20/91]
==> No binary for lz4-1.10.0-fy4bwhgfroknieesczegzsc3lndzo2e3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-fy4bwhgfroknieesczegzsc3lndzo2e3
  Stage: 0.57s.  Edit: 0.00s.  Build: 7.42s.  Install: 0.07s.  Post-install: 0.01s.  Total: 8.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/lz4-1.10.0-fy4bwhgfroknieesczegzsc3lndzo2e3
==> Installing ncurses-6.5-pqtqkzrzag7q65e5g5wxxzbhwn5zbteg [21/91]
==> No binary for ncurses-6.5-pqtqkzrzag7q65e5g5wxxzbhwn5zbteg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-pqtqkzrzag7q65e5g5wxxzbhwn5zbteg
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 19.87s.  Build: 14.23s.  Install: 3.70s.  Post-install: 0.35s.  Total: 39.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ncurses-6.5-pqtqkzrzag7q65e5g5wxxzbhwn5zbteg
==> Installing util-linux-uuid-2.40.2-gujkmlworo45lcb7esfkxg6sillbt54l [22/91]
==> No binary for util-linux-uuid-2.40.2-gujkmlworo45lcb7esfkxg6sillbt54l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-gujkmlworo45lcb7esfkxg6sillbt54l
  Stage: 4.72s.  Autoreconf: 0.00s.  Configure: 9.87s.  Build: 0.57s.  Install: 0.27s.  Post-install: 0.03s.  Total: 15.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-linux-uuid-2.40.2-gujkmlworo45lcb7esfkxg6sillbt54l
==> Installing libpciaccess-0.17-rjogjwq3n2mnn6v3rxw6gretct3q67zu [23/91]
==> No binary for libpciaccess-0.17-rjogjwq3n2mnn6v3rxw6gretct3q67zu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-rjogjwq3n2mnn6v3rxw6gretct3q67zu
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 2.53s.  Build: 0.71s.  Install: 0.12s.  Post-install: 0.01s.  Total: 4.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libpciaccess-0.17-rjogjwq3n2mnn6v3rxw6gretct3q67zu
==> Installing libbsd-0.12.2-mkgmg3sb2pdgo4lxuimfrva5ucm2dca5 [24/91]
==> No binary for libbsd-0.12.2-mkgmg3sb2pdgo4lxuimfrva5ucm2dca5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-mkgmg3sb2pdgo4lxuimfrva5ucm2dca5
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 3.79s.  Build: 1.07s.  Install: 0.18s.  Post-install: 0.04s.  Total: 5.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libbsd-0.12.2-mkgmg3sb2pdgo4lxuimfrva5ucm2dca5
==> Installing diffutils-3.10-yvbtg6zgjvsyn42ichrswire7fnivzpn [25/91]
==> No binary for diffutils-3.10-yvbtg6zgjvsyn42ichrswire7fnivzpn found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-diffutils-3.10-yvbtg6zgjvsyn42ichrswire7fnivzpn
        https://mirror.spack.io/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
==> Warning: Skipping build of bison-3.8.2-eduvwg6pnwq5yj43nxy2cdvyprauhof2 since diffutils-3.10-yvbtg6zgjvsyn42ichrswire7fnivzpn failed
==> Warning: Skipping build of krb5-1.21.3-jvr6z6sklp7nlxg65ib2we7mhaum3knq since bison-3.8.2-eduvwg6pnwq5yj43nxy2cdvyprauhof2 failed
==> Warning: Skipping build of openssh-9.9p1-mo47py24defaujactvafvzbycsq3vc5a since krb5-1.21.3-jvr6z6sklp7nlxg65ib2we7mhaum3knq failed
==> Warning: Skipping build of openmpi-5.0.6-kzildpgotkhgvlltxbvocksomkqnid5h since openssh-9.9p1-mo47py24defaujactvafvzbycsq3vc5a failed
==> Warning: Skipping build of parmetis-4.0.3-txiobjmpthtidou57lmwmue4bynv5wkc since openmpi-5.0.6-kzildpgotkhgvlltxbvocksomkqnid5h failed
==> Warning: Skipping build of trilinos-15.0.0-zcdyy4ja4trbqazmjuc62x5quhysk56o since parmetis-4.0.3-txiobjmpthtidou57lmwmue4bynv5wkc failed
==> Warning: Skipping build of platoanalyze-develop-skemyo6vzujo5dq6qcpzwn2tjuag62i5 since trilinos-15.0.0-zcdyy4ja4trbqazmjuc62x5quhysk56o failed
==> Warning: Skipping build of morphormtests-main-wqxy6qkjj33ywj4r6hgsi3su4gjhgkfn since platoanalyze-develop-skemyo6vzujo5dq6qcpzwn2tjuag62i5 failed
==> Warning: Skipping build of platoengine-develop-hrgf5hyts6nwnydesptafiyngaptko52 since trilinos-15.0.0-zcdyy4ja4trbqazmjuc62x5quhysk56o failed
==> Warning: Skipping build of netcdf-c-4.9.2-qkaptwgkn6kh7qmwxg3xqdv2f6h2n6by since openmpi-5.0.6-kzildpgotkhgvlltxbvocksomkqnid5h failed
==> Warning: Skipping build of parallel-netcdf-1.14.0-dihltni5y33misfhhmeohoniroza7xvh since openmpi-5.0.6-kzildpgotkhgvlltxbvocksomkqnid5h failed
==> Warning: Skipping build of hdf5-1.12.2-taedfn5rduzwhem4rhkhelz2w76ukkoe since openmpi-5.0.6-kzildpgotkhgvlltxbvocksomkqnid5h failed
==> Warning: Skipping build of matio-1.5.26-73b7gu6j3fjdirxel6ny4we4hkraly3o since hdf5-1.12.2-taedfn5rduzwhem4rhkhelz2w76ukkoe failed
==> Warning: Skipping build of cgns-4.5.0-gemfnswjagddvgoi3ko2i7imaidgubkb since hdf5-1.12.2-taedfn5rduzwhem4rhkhelz2w76ukkoe failed
==> Warning: Skipping build of nghttp2-1.64.0-jwvtcjsii4x54b5hd3ux57bootjaji4j since diffutils-3.10-yvbtg6zgjvsyn42ichrswire7fnivzpn failed
==> Warning: Skipping build of curl-8.11.1-r5gxau3uvhb42has7o7oig5geihtadxa since nghttp2-1.64.0-jwvtcjsii4x54b5hd3ux57bootjaji4j failed
==> Warning: Skipping build of cmake-3.31.4-bk3yc6ngjpwoaes57qv6pntyxzo2u32x since curl-8.11.1-r5gxau3uvhb42has7o7oig5geihtadxa failed
==> Warning: Skipping build of c-blosc-1.21.5-ig3uat3724ffzwl2yzh7gi65qk6i2jjn since cmake-3.31.4-bk3yc6ngjpwoaes57qv6pntyxzo2u32x failed
==> Warning: Skipping build of jsoncpp-1.9.6-x6lr57aq67tl5tlmckwn6yp5hxzbajc6 since cmake-3.31.4-bk3yc6ngjpwoaes57qv6pntyxzo2u32x failed
==> Warning: Skipping build of arborx-v1.1-gzpncd6d2lfqe765iinj6paxosoud4gc since cmake-3.31.4-bk3yc6ngjpwoaes57qv6pntyxzo2u32x failed
==> Warning: Skipping build of metis-5.1.0-gqcvcawzhieegpvchpwjsdwgmbx6ka4e since cmake-3.31.4-bk3yc6ngjpwoaes57qv6pntyxzo2u32x failed
==> Warning: Skipping build of Tpmumps-3.0.4-imv7jekbqpushz6hexruiqwka56oospc since metis-5.1.0-gqcvcawzhieegpvchpwjsdwgmbx6ka4e failed
==> Warning: Skipping build of ipopt-3.14.5-i7ejxe3nxusnhlrlekq4qdprrptcaus2 since Tpmumps-3.0.4-imv7jekbqpushz6hexruiqwka56oospc failed
==> Warning: Skipping build of libaec-1.0.6-3wp7j2wmbmexwv6zuuxernazvgnc6w62 since cmake-3.31.4-bk3yc6ngjpwoaes57qv6pntyxzo2u32x failed
==> Warning: Skipping build of nlopt-2.9.1-uej6bg53quglre32lmkaioy4vy2ex2it since cmake-3.31.4-bk3yc6ngjpwoaes57qv6pntyxzo2u32x failed
==> Warning: Skipping build of snappy-1.2.1-uxns3sxyobwqobxlgzsci5c6axdd6vcs since cmake-3.31.4-bk3yc6ngjpwoaes57qv6pntyxzo2u32x failed
==> Warning: Skipping build of googletest-1.15.2-xufcrmlq5sagilnziklrm7k5ab7xuiwz since cmake-3.31.4-bk3yc6ngjpwoaes57qv6pntyxzo2u32x failed
==> Warning: Skipping build of netlib-lapack-3.12.1-443qx7pvvp6mgnuwkyaqdixhgarpjqb5 since cmake-3.31.4-bk3yc6ngjpwoaes57qv6pntyxzo2u32x failed
==> Warning: Skipping build of m4-1.4.19-rmzo6mjpdcf2d5jrasizm4s4zqhe42xi since diffutils-3.10-yvbtg6zgjvsyn42ichrswire7fnivzpn failed
==> Warning: Skipping build of numactl-2.0.18-mjrujkrsuj3scnpdaz5rtp66wn7azos2 since m4-1.4.19-rmzo6mjpdcf2d5jrasizm4s4zqhe42xi failed
==> Warning: Skipping build of autoconf-2.72-nxachqoj2gk7t7eprozssow4cnvzcxh5 since m4-1.4.19-rmzo6mjpdcf2d5jrasizm4s4zqhe42xi failed
==> Warning: Skipping build of automake-1.16.5-sepakkqsihe6xwuusppgvefrjdw7m7yr since autoconf-2.72-nxachqoj2gk7t7eprozssow4cnvzcxh5 failed
==> Warning: Skipping build of libtool-2.4.7-jnzxjo3k35na776l6dlnxgiu26465zpa since m4-1.4.19-rmzo6mjpdcf2d5jrasizm4s4zqhe42xi failed
==> Warning: Skipping build of bzip2-1.0.8-xneixgy2aqio3ytoeulvxxkrg6acjkgt since diffutils-3.10-yvbtg6zgjvsyn42ichrswire7fnivzpn failed
==> Warning: Skipping build of gettext-0.23.1-7qtzwla5p7y6o5gaqroj2uz5qpdgyh4j since bzip2-1.0.8-xneixgy2aqio3ytoeulvxxkrg6acjkgt failed
==> Warning: Skipping build of findutils-4.10.0-dfukjk3oyc6ptht35w6tjjyaytkk4xfe since gettext-0.23.1-7qtzwla5p7y6o5gaqroj2uz5qpdgyh4j failed
==> Warning: Skipping build of python-3.11.7-ausmmhckeqvnkn2khdqumkgnqbjzyuo5 since gettext-0.23.1-7qtzwla5p7y6o5gaqroj2uz5qpdgyh4j failed
==> Warning: Skipping build of re2c-3.1-yf5pklv6g6jzrayzgpk73axbon45scjo since python-3.11.7-ausmmhckeqvnkn2khdqumkgnqbjzyuo5 failed
==> Warning: Skipping build of ninja-1.12.1-r3xl3a2bnjduyvcptkjcj73cuijxn7j7 since re2c-3.1-yf5pklv6g6jzrayzgpk73axbon45scjo failed
==> Warning: Skipping build of meson-1.5.1-46lcn55mokx5qufr25wa6ezpek5sx5cm since ninja-1.12.1-r3xl3a2bnjduyvcptkjcj73cuijxn7j7 failed
==> Warning: Skipping build of py-meson-python-0.16.0-xnd7digucn4dlowb5t6fcd5ysv6iey5l since meson-1.5.1-46lcn55mokx5qufr25wa6ezpek5sx5cm failed
==> Warning: Skipping build of py-numpy-2.2.2-bqlf6cdbwbmdxtxa4pdgtql7clpwxhxu since py-meson-python-0.16.0-xnd7digucn4dlowb5t6fcd5ysv6iey5l failed
==> Warning: Skipping build of py-setuptools-75.8.0-i3oefuj3mwdrhmbrfezartohfcnx6v3u since python-3.11.7-ausmmhckeqvnkn2khdqumkgnqbjzyuo5 failed
==> Warning: Skipping build of py-pyproject-metadata-0.7.1-nuwtec64jjwrt7g5on2kzvyaxoryrtjv since py-setuptools-75.8.0-i3oefuj3mwdrhmbrfezartohfcnx6v3u failed
==> Warning: Skipping build of py-cython-3.0.11-qslpkjgswnlxpbahyhyuses66yxobwm6 since py-setuptools-75.8.0-i3oefuj3mwdrhmbrfezartohfcnx6v3u failed
==> Warning: Skipping build of py-pip-24.3.1-g5j5lvkqdhsn5svlskj5lrhi2wh5mo4l since python-3.11.7-ausmmhckeqvnkn2khdqumkgnqbjzyuo5 failed
==> Warning: Skipping build of py-packaging-24.2-s22333na63b5vyivgtg3hxbuugieamgf since py-pip-24.3.1-g5j5lvkqdhsn5svlskj5lrhi2wh5mo4l failed
==> Warning: Skipping build of py-wheel-0.41.2-peqqvrcwut5b7oq2m27laeofqogbl76o since py-pip-24.3.1-g5j5lvkqdhsn5svlskj5lrhi2wh5mo4l failed
==> Warning: Skipping build of py-flit-core-3.9.0-eqemh2xmme6yu6ab7j5enhl4whrwrs2u since py-wheel-0.41.2-peqqvrcwut5b7oq2m27laeofqogbl76o failed
==> Warning: Skipping build of esp-121Lin-vd4ivq5eb6t5xsxwma2hykydd5js4eom since python-3.11.7-ausmmhckeqvnkn2khdqumkgnqbjzyuo5 failed
==> Warning: Skipping build of python-venv-1.0-53gzx2pdemmgeq76du2bwnetrjefyq7f since python-3.11.7-ausmmhckeqvnkn2khdqumkgnqbjzyuo5 failed
==> Warning: Skipping build of perl-5.40.0-rdqnui5hru3bssoftasag3g5tyqjv6kw since bzip2-1.0.8-xneixgy2aqio3ytoeulvxxkrg6acjkgt failed
==> Warning: Skipping build of openssl-3.4.0-dmu777dawr3reeryfko5ajnonf3kj6wy since perl-5.40.0-rdqnui5hru3bssoftasag3g5tyqjv6kw failed
==> Warning: Skipping build of libevent-2.1.12-jfeymhiqdncqpbeitocw4hvxs33ooqhd since openssl-3.4.0-dmu777dawr3reeryfko5ajnonf3kj6wy failed
==> Warning: Skipping build of pmix-5.0.5-64jyl6tavuan6lzkz5pkxpnmoxubcoj2 since libevent-2.1.12-jfeymhiqdncqpbeitocw4hvxs33ooqhd failed
==> Warning: Skipping build of libxcrypt-4.4.35-fcl2k7lufsmwxid2newzgyzrq7jaojot since perl-5.40.0-rdqnui5hru3bssoftasag3g5tyqjv6kw failed
==> Warning: Skipping build of tar-1.35-drsor6fygptsb257tbkhk6lukcvengkl since bzip2-1.0.8-xneixgy2aqio3ytoeulvxxkrg6acjkgt failed
==> Installing libxml2-2.13.5-bsyg55oi45r3ivtmcuayaumu5zarswt5 [26/91]
==> No binary for libxml2-2.13.5-bsyg55oi45r3ivtmcuayaumu5zarswt5 found: installing from source
==> Cannot find version 2.13.5 in url_list
==> Error: FetchError: All fetchers failed for spack-stage-libxml2-2.13.5-bsyg55oi45r3ivtmcuayaumu5zarswt5
        https://mirror.spack.io/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://download.gnome.org/sources/libxml2/2.13/libxml2-2.13.5.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://download.gnome.org/sources/libxml2/2.13/libxml2-2.13.5.tar.xz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
==> Warning: Skipping build of hwloc-2.11.1-sykmogorto4pfwxneqmheesrz6jqerkm since libxml2-2.13.5-bsyg55oi45r3ivtmcuayaumu5zarswt5 failed
==> Installing pigz-2.8-7sbe22xr5bcb44uuqmaz5gqsp5lrjysv [27/91]
==> No binary for pigz-2.8-7sbe22xr5bcb44uuqmaz5gqsp5lrjysv found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-pigz-2.8-7sbe22xr5bcb44uuqmaz5gqsp5lrjysv
        https://mirror.spack.io/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://github.com/madler/pigz/archive/v2.8.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
==> Installing swig-4.1.1-ggvyuzonh7txpnwukkhpjscikuuljrpt [28/91]
==> No binary for swig-4.1.1-ggvyuzonh7txpnwukkhpjscikuuljrpt found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-swig-4.1.1-ggvyuzonh7txpnwukkhpjscikuuljrpt
        https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://prdownloads.sourceforge.net/swig/swig-4.1.1.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://prdownloads.sourceforge.net/swig/swig-4.1.1.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://prdownloads.sourceforge.net/swig/swig-4.1.1.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://prdownloads.sourceforge.net/swig/swig-4.1.1.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://prdownloads.sourceforge.net/swig/swig-4.1.1.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://prdownloads.sourceforge.net/swig/swig-4.1.1.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
==> Installing readline-8.2-yi45e4nryoi2m7oflboty7d6owl7x552 [29/91]
==> No binary for readline-8.2-yi45e4nryoi2m7oflboty7d6owl7x552 found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-readline-8.2-yi45e4nryoi2m7oflboty7d6owl7x552
        https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://ftpmirror.gnu.org/readline/readline-8.2.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://ftpmirror.gnu.org/readline/readline-8.2.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://ftpmirror.gnu.org/readline/readline-8.2.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
==> Warning: Skipping build of gdbm-1.23-fz3dtnvj55urrb35kegtbcsru4bxu4y7 since readline-8.2-yi45e4nryoi2m7oflboty7d6owl7x552 failed
==> Warning: Skipping build of sqlite-3.46.0-5grfrimoiz5f5nzd2zklai3bkffghhna since readline-8.2-yi45e4nryoi2m7oflboty7d6owl7x552 failed
==> Installing libedit-3.1-20240808-iienc2urlojt3jhgjvttelploj6ixfs7 [30/91]
==> No binary for libedit-3.1-20240808-iienc2urlojt3jhgjvttelploj6ixfs7 found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-libedit-3.1-20240808-iienc2urlojt3jhgjvttelploj6ixfs7
        https://mirror.spack.io/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    http://thrysoee.dk/editline/libedit-20240808-3.1.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    http://thrysoee.dk/editline/libedit-20240808-3.1.tar.gz: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
==> Installing expat-2.6.4-gvgwvscje4rriva4qzmckwramgqmgxhh [31/91]
==> No binary for expat-2.6.4-gvgwvscje4rriva4qzmckwramgqmgxhh found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-expat-2.6.4-gvgwvscje4rriva4qzmckwramgqmgxhh
        https://mirror.spack.io/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://github.com/libexpat/libexpat/releases/download/R_2_6_4/expat-2.6.4.tar.bz2: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
    https://github.com/libexpat/libexpat/releases/download/R_2_6_4/expat-2.6.4.tar.bz2: URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
==> Error: morphormtests-main-wqxy6qkjj33ywj4r6hgsi3su4gjhgkfn: Package was not installed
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
 -   mk3eegg  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   xjwuoom      ^cmake@3.31.4%gcc@11.4.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   mdijzir          ^curl@8.11.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   n74yksv              ^nghttp2@1.64.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tnkl33e                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qfgaw23              ^openssl@3.4.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   fneayje                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   prn2yne          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   fsfvyf5          ^zlib-ng@2.2.3%gcc@11.4.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   xbsb6hs      ^cuda@11.6.2%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   zrt27rs          ^libxml2@2.13.5%gcc@11.4.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2ecoel5              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   fu575ou              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   6xridyd      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   5ji4zzm          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   3f6jn3p              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   sv675do              ^expat@2.6.4%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3lvcqay                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   v5tjcnu                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ivol6qp              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kh7vu6b              ^gettext@0.23.1%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cfn5rq4                  ^tar@1.35%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   rlfpjax                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   sxorkqy              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6ezis5k              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   b52snty              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   hjpo2gi              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   z7ywi6y              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ojeubdn      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  twdww56      ^glibc@2.39%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   r7kdqld      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   ezcwmrk      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   uyt6mn6          ^openmpi@5.0.6%gcc@11.4.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   hoabr22              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5ukjuba                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   ddmxrnq                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7fkingy              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lx4ggkt              ^hwloc@2.11.1%gcc@11.4.0~cairo+cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   x6rcquy                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   izfuf2b                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wslz2aq              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   owhjqqe              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   azzcj74                  ^findutils@4.10.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   o6ta3am              ^numactl@2.0.18%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sy5ajax              ^openssh@9.9p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   r63jbdg                  ^krb5@1.21.3%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qlkcdrf                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tz3oac2                  ^libedit@3.1-20240808%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qtehhw5              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   acsjo3k                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   4cqg4lk              ^pmix@5.0.5%gcc@11.4.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5wb6cpl          ^pkgconf@2.3.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zcwrpvu      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tuyi7s7      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   a3armbh          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu24.04-cascadelake
 -   vdwpgzu          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   yuy6ulk          ^netlib-lapack@3.12.1%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake
 -   iwt3q46          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   w56uvl5              ^cgns@4.5.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   oilg6dn              ^kokkos-nvcc-wrapper@4.4.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   5nttfwv              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tzudfnm              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   utnoapc              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   yuuds7v                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   wswoehc                      ^lz4@1.10.0%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   rkwctce                      ^snappy@1.2.1%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   6vynfn3                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   rg2wrmb                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   mgqjbug              ^openblas@0.3.29%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   qnwpecz              ^parallel-netcdf@1.14.0%gcc@11.4.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rikoer5              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   ioauuik              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   deuoknv      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   jwanehf          ^boost@1.87.0%gcc@11.4.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   cpvkpek          ^googletest@1.15.2%gcc@11.4.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   lhol65y          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   agfszug              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yvdintt          ^jsoncpp@1.9.6%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   lcbninf          ^nlopt@2.9.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   vliavp3              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   fc7ickb              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lfqcfpk                  ^pcre2@10.44%gcc@11.4.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   udyugqs          ^py-numpy@2.2.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   stsqcvg              ^py-cython@3.0.11%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   qk3kqvi                  ^py-setuptools@75.8.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   vh4lpm5              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   2kzv7yf                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   lmscect                      ^ninja@1.12.1%gcc@11.4.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   ec5x6jp                          ^re2c@3.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   x6c2sba                  ^py-packaging@24.2%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   xogsdxx                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   nghmw5s                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   4l7eo33              ^py-pip@24.3.1%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   uahnd2l              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
==> Installing gcc-runtime-11.4.0-ojeubdn7vt76jckeazvea7yeqxoed7st [2/94]
==> No binary for gcc-runtime-11.4.0-ojeubdn7vt76jckeazvea7yeqxoed7st found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-ojeubdn7vt76jckeazvea7yeqxoed7st
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.03s.  Total: 0.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-ojeubdn7vt76jckeazvea7yeqxoed7st
==> Installing boost-1.87.0-jwanehfrz2cc2qyjt3ixdr26iaszjfwg [3/94]
==> No binary for boost-1.87.0-jwanehfrz2cc2qyjt3ixdr26iaszjfwg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-jwanehfrz2cc2qyjt3ixdr26iaszjfwg
  Stage: 15.25s.  Install: 1m 3.37s.  Post-install: 2.14s.  Total: 1m 20.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-jwanehfrz2cc2qyjt3ixdr26iaszjfwg
==> Installing gmake-4.4.1-r7kdqldkhdtk4dy4olwjuynmuqfp4aal [4/94]
==> No binary for gmake-4.4.1-r7kdqldkhdtk4dy4olwjuynmuqfp4aal found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-r7kdqldkhdtk4dy4olwjuynmuqfp4aal
  Stage: 0.05s.  Install: 8.42s.  Post-install: 0.01s.  Total: 8.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-r7kdqldkhdtk4dy4olwjuynmuqfp4aal
==> Installing ca-certificates-mozilla-2023-05-30-fneayjeutwvd7z6vxqau7u4hfm3is264 [5/94]
==> No binary for ca-certificates-mozilla-2023-05-30-fneayjeutwvd7z6vxqau7u4hfm3is264 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-fneayjeutwvd7z6vxqau7u4hfm3is264
  Stage: 0.00s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-fneayjeutwvd7z6vxqau7u4hfm3is264
==> Installing openblas-0.3.29-mgqjbug3aw5bg4eg6gebpzutmrunmje2 [6/94]
==> No binary for openblas-0.3.29-mgqjbug3aw5bg4eg6gebpzutmrunmje2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-mgqjbug3aw5bg4eg6gebpzutmrunmje2
  Stage: 0.71s.  Edit: 0.00s.  Build: 3m 31.42s.  Install: 1.32s.  Post-install: 0.10s.  Total: 3m 33.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-0.3.29-mgqjbug3aw5bg4eg6gebpzutmrunmje2
==> Installing pcre2-10.44-lfqcfpksowsmr5ycqfnl4kuwzztyiye3 [7/94]
==> No binary for pcre2-10.44-lfqcfpksowsmr5ycqfnl4kuwzztyiye3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-lfqcfpksowsmr5ycqfnl4kuwzztyiye3
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 2.22s.  Build: 11.25s.  Install: 0.37s.  Post-install: 0.04s.  Total: 14.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pcre2-10.44-lfqcfpksowsmr5ycqfnl4kuwzztyiye3
==> Installing xz-5.4.6-fu575oumc7oqyvfvx4bqdhg2bapnd2ij [8/94]
==> No binary for xz-5.4.6-fu575oumc7oqyvfvx4bqdhg2bapnd2ij found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-fu575oumc7oqyvfvx4bqdhg2bapnd2ij
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 4.44s.  Build: 2.53s.  Install: 0.76s.  Post-install: 0.05s.  Total: 8.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/xz-5.4.6-fu575oumc7oqyvfvx4bqdhg2bapnd2ij
==> Installing lz4-1.10.0-wswoehca72e6lwgvevh2hhr7pmaffstm [9/94]
==> No binary for lz4-1.10.0-wswoehca72e6lwgvevh2hhr7pmaffstm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-wswoehca72e6lwgvevh2hhr7pmaffstm
  Stage: 0.01s.  Edit: 0.00s.  Build: 5.79s.  Install: 0.06s.  Post-install: 0.01s.  Total: 5.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/lz4-1.10.0-wswoehca72e6lwgvevh2hhr7pmaffstm
==> Installing berkeley-db-18.1.40-acsjo3klbuyh2cx4h62gsrxnpscggpr4 [10/94]
==> No binary for berkeley-db-18.1.40-acsjo3klbuyh2cx4h62gsrxnpscggpr4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-acsjo3klbuyh2cx4h62gsrxnpscggpr4
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 7.47s.  Build: 5.13s.  Install: 0.23s.  Post-install: 0.02s.  Total: 13.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-acsjo3klbuyh2cx4h62gsrxnpscggpr4
==> Installing zlib-ng-2.2.3-fsfvyf5tpm4pkf5mevjc325hifl7yx2k [11/94]
==> No binary for zlib-ng-2.2.3-fsfvyf5tpm4pkf5mevjc325hifl7yx2k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-fsfvyf5tpm4pkf5mevjc325hifl7yx2k
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 1.97s.  Build: 0.88s.  Install: 0.06s.  Post-install: 0.01s.  Total: 2.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.3-fsfvyf5tpm4pkf5mevjc325hifl7yx2k
==> Installing libffi-3.4.6-sxorkqycwg34t2hunfiap4w2uioedo5q [12/94]
==> No binary for libffi-3.4.6-sxorkqycwg34t2hunfiap4w2uioedo5q found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-sxorkqycwg34t2hunfiap4w2uioedo5q
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.53s.  Build: 0.88s.  Install: 0.16s.  Post-install: 0.01s.  Total: 3.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libffi-3.4.6-sxorkqycwg34t2hunfiap4w2uioedo5q
==> Installing zstd-1.5.6-rg2wrmbxzjcl2ut7vgofijbzhjwdygv4 [13/94]
==> No binary for zstd-1.5.6-rg2wrmbxzjcl2ut7vgofijbzhjwdygv4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-rg2wrmbxzjcl2ut7vgofijbzhjwdygv4
  Stage: 0.05s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.16s.  Post-install: 0.01s.  Total: 12.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zstd-1.5.6-rg2wrmbxzjcl2ut7vgofijbzhjwdygv4
==> Installing zlib-1.3.1-ioauuiksnldzpe43zrowdncrhm2kydab [14/94]
==> No binary for zlib-1.3.1-ioauuiksnldzpe43zrowdncrhm2kydab found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-ioauuiksnldzpe43zrowdncrhm2kydab
  Stage: 0.03s.  Edit: 0.24s.  Build: 0.43s.  Install: 0.08s.  Post-install: 0.01s.  Total: 0.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1-ioauuiksnldzpe43zrowdncrhm2kydab
==> Installing libmd-1.0.4-v5tjcnu2hlzyympfhndatenyhueuhdzr [15/94]
==> No binary for libmd-1.0.4-v5tjcnu2hlzyympfhndatenyhueuhdzr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-v5tjcnu2hlzyympfhndatenyhueuhdzr
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.03s.  Build: 0.49s.  Install: 0.12s.  Post-install: 0.01s.  Total: 2.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libmd-1.0.4-v5tjcnu2hlzyympfhndatenyhueuhdzr
==> Installing util-macros-1.20.1-izfuf2b6enufsza657pzduinphmkmfzv [16/94]
==> No binary for util-macros-1.20.1-izfuf2b6enufsza657pzduinphmkmfzv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-izfuf2b6enufsza657pzduinphmkmfzv
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-izfuf2b6enufsza657pzduinphmkmfzv
==> Installing numdiff-5.9.0-zcwrpvu5usfx2qq5nbbftjys6lgo3mmk [17/94]
==> No binary for numdiff-5.9.0-zcwrpvu5usfx2qq5nbbftjys6lgo3mmk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-zcwrpvu5usfx2qq5nbbftjys6lgo3mmk
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.42s.  Build: 0.13s.  Install: 0.26s.  Post-install: 0.01s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-zcwrpvu5usfx2qq5nbbftjys6lgo3mmk
==> Installing libiconv-1.17-2ecoel5qqu2ilhpy5iy2elswikm4u7e6 [18/94]
==> No binary for libiconv-1.17-2ecoel5qqu2ilhpy5iy2elswikm4u7e6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2ecoel5qqu2ilhpy5iy2elswikm4u7e6
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.78s.  Build: 6.63s.  Install: 0.38s.  Post-install: 0.08s.  Total: 15.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libiconv-1.17-2ecoel5qqu2ilhpy5iy2elswikm4u7e6
==> Installing libsigsegv-2.14-ddmxrnq72drzj4c44kf3e5vvzuo3psux [19/94]
==> No binary for libsigsegv-2.14-ddmxrnq72drzj4c44kf3e5vvzuo3psux found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ddmxrnq72drzj4c44kf3e5vvzuo3psux
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.47s.  Build: 0.44s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ddmxrnq72drzj4c44kf3e5vvzuo3psux
==> Installing pkgconf-2.3.0-5wb6cplo2uyweosmwwyvybkw4vrpts4c [20/94]
==> No binary for pkgconf-2.3.0-5wb6cplo2uyweosmwwyvybkw4vrpts4c found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-5wb6cplo2uyweosmwwyvybkw4vrpts4c
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 1.57s.  Build: 0.81s.  Install: 0.14s.  Post-install: 0.01s.  Total: 2.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pkgconf-2.3.0-5wb6cplo2uyweosmwwyvybkw4vrpts4c
==> Installing pigz-2.8-rlfpjaxlwf2noaq4km736tqm2ttloj3v [21/94]
==> No binary for pigz-2.8-rlfpjaxlwf2noaq4km736tqm2ttloj3v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-rlfpjaxlwf2noaq4km736tqm2ttloj3v
  Stage: 0.39s.  Edit: 0.00s.  Build: 1.13s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pigz-2.8-rlfpjaxlwf2noaq4km736tqm2ttloj3v
==> Installing libbsd-0.12.2-3lvcqayokvyhw4ul3n7qlzzxwvzts4mf [22/94]
==> No binary for libbsd-0.12.2-3lvcqayokvyhw4ul3n7qlzzxwvzts4mf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-3lvcqayokvyhw4ul3n7qlzzxwvzts4mf
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 3.67s.  Build: 0.99s.  Install: 0.19s.  Post-install: 0.04s.  Total: 4.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-3lvcqayokvyhw4ul3n7qlzzxwvzts4mf
==> Installing diffutils-3.10-tnkl33ei5466a5qnyu7ucbigciin7ezb [23/94]
==> No binary for diffutils-3.10-tnkl33ei5466a5qnyu7ucbigciin7ezb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-tnkl33ei5466a5qnyu7ucbigciin7ezb
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 17.39s.  Build: 1.33s.  Install: 0.35s.  Post-install: 0.02s.  Total: 20.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/diffutils-3.10-tnkl33ei5466a5qnyu7ucbigciin7ezb
==> Installing libpciaccess-0.17-x6rcquylborxvddh45clundlvm4y3yxl [24/94]
==> No binary for libpciaccess-0.17-x6rcquylborxvddh45clundlvm4y3yxl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-x6rcquylborxvddh45clundlvm4y3yxl
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.47s.  Build: 0.66s.  Install: 0.11s.  Post-install: 0.01s.  Total: 3.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-x6rcquylborxvddh45clundlvm4y3yxl
==> Installing util-linux-uuid-2.40.2-z7ywi6yeaq3gjbc3n45r3jrehira4ogs [25/94]
==> No binary for util-linux-uuid-2.40.2-z7ywi6yeaq3gjbc3n45r3jrehira4ogs found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-z7ywi6yeaq3gjbc3n45r3jrehira4ogs
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 9.51s.  Build: 0.53s.  Install: 0.27s.  Post-install: 0.03s.  Total: 10.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-z7ywi6yeaq3gjbc3n45r3jrehira4ogs
==> Installing libxml2-2.13.5-zrt27rse3ivnvs3kq6ms73heghhafk3x [26/94]
==> No binary for libxml2-2.13.5-zrt27rse3ivnvs3kq6ms73heghhafk3x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-zrt27rse3ivnvs3kq6ms73heghhafk3x/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-zrt27rse3ivnvs3kq6ms73heghhafk3x/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-zrt27rse3ivnvs3kq6ms73heghhafk3x
  Stage: 1.80s.  Autoreconf: 0.00s.  Configure: 2.22s.  Build: 4.71s.  Install: 0.18s.  Post-install: 0.03s.  Total: 8.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxml2-2.13.5-zrt27rse3ivnvs3kq6ms73heghhafk3x
==> Installing ncurses-6.5-prn2yneq3bgkdr53nfpwhnfmsuqerpo3 [27/94]
==> No binary for ncurses-6.5-prn2yneq3bgkdr53nfpwhnfmsuqerpo3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-prn2yneq3bgkdr53nfpwhnfmsuqerpo3
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 19.24s.  Build: 13.07s.  Install: 3.61s.  Post-install: 0.35s.  Total: 36.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ncurses-6.5-prn2yneq3bgkdr53nfpwhnfmsuqerpo3
==> Installing swig-4.1.1-fc7ickbvpb2jbulmq2hqux27xkhwbagr [28/94]
==> No binary for swig-4.1.1-fc7ickbvpb2jbulmq2hqux27xkhwbagr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-fc7ickbvpb2jbulmq2hqux27xkhwbagr
  Stage: 2.37s.  Autoreconf: 0.00s.  Configure: 3.66s.  Build: 3.96s.  Install: 1.84s.  Post-install: 0.11s.  Total: 11.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/swig-4.1.1-fc7ickbvpb2jbulmq2hqux27xkhwbagr
==> Installing expat-2.6.4-sv675do7q5gzi5xfidr54g2brljcp7oj [29/94]
==> No binary for expat-2.6.4-sv675do7q5gzi5xfidr54g2brljcp7oj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-sv675do7q5gzi5xfidr54g2brljcp7oj
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 2.74s.  Build: 3.61s.  Install: 0.16s.  Post-install: 0.01s.  Total: 7.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/expat-2.6.4-sv675do7q5gzi5xfidr54g2brljcp7oj
==> Installing nghttp2-1.64.0-n74yksv2czh2wvgoxcqi27aptry46vqi [30/94]
==> No binary for nghttp2-1.64.0-n74yksv2czh2wvgoxcqi27aptry46vqi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-n74yksv2czh2wvgoxcqi27aptry46vqi
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 5.72s.  Build: 2.43s.  Install: 0.18s.  Post-install: 0.01s.  Total: 9.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nghttp2-1.64.0-n74yksv2czh2wvgoxcqi27aptry46vqi
==> Installing bzip2-1.0.8-3f6jn3p6sjiefbnbbiq6bzyqtssavewt [31/94]
==> No binary for bzip2-1.0.8-3f6jn3p6sjiefbnbbiq6bzyqtssavewt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-3f6jn3p6sjiefbnbbiq6bzyqtssavewt
  Stage: 0.59s.  Install: 1.59s.  Post-install: 0.01s.  Total: 2.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-3f6jn3p6sjiefbnbbiq6bzyqtssavewt
==> Installing m4-1.4.19-5ukjubat4pvt2eeu2w5qybreeglr2qic [32/94]
==> No binary for m4-1.4.19-5ukjubat4pvt2eeu2w5qybreeglr2qic found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-5ukjubat4pvt2eeu2w5qybreeglr2qic
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 20.93s.  Build: 2.89s.  Install: 0.39s.  Post-install: 0.02s.  Total: 25.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/m4-1.4.19-5ukjubat4pvt2eeu2w5qybreeglr2qic
==> Installing cuda-11.6.2-xbsb6hscw2csevs47nl5n47ek2akdwm6 [33/94]
==> No binary for cuda-11.6.2-xbsb6hscw2csevs47nl5n47ek2akdwm6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/99/99b7a73dcc52a52cef4c1fceb4a60c3015ac9b6404082c1677d9efdaba1d4593
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.6.2-xbsb6hscw2csevs47nl5n47ek2akdwm6
  Stage: 11m 38.69s.  Install: 1m 10.44s.  Post-install: 5.66s.  Total: 12m 54.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-xbsb6hscw2csevs47nl5n47ek2akdwm6
==> Installing readline-8.2-b52sntyayjtvkbrnehwa2snd7mfmwpaf [34/94]
==> No binary for readline-8.2-b52sntyayjtvkbrnehwa2snd7mfmwpaf found: installing from source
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
==> readline: Successfully installed readline-8.2-b52sntyayjtvkbrnehwa2snd7mfmwpaf
  Stage: 30.17s.  Autoreconf: 0.00s.  Configure: 3.23s.  Build: 1.04s.  Install: 0.09s.  Post-install: 0.02s.  Total: 34.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/readline-8.2-b52sntyayjtvkbrnehwa2snd7mfmwpaf
==> Installing libedit-3.1-20240808-tz3oac27ot6nmjxae3dvxldyfz7t3mk4 [35/94]
==> No binary for libedit-3.1-20240808-tz3oac27ot6nmjxae3dvxldyfz7t3mk4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-tz3oac27ot6nmjxae3dvxldyfz7t3mk4
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 3.06s.  Build: 1.56s.  Install: 0.15s.  Post-install: 0.01s.  Total: 5.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libedit-3.1-20240808-tz3oac27ot6nmjxae3dvxldyfz7t3mk4
==> Installing tar-1.35-cfn5rq4m4gwbjimq4viuxhmw3cpcnedl [36/94]
==> No binary for tar-1.35-cfn5rq4m4gwbjimq4viuxhmw3cpcnedl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-cfn5rq4m4gwbjimq4viuxhmw3cpcnedl
  Stage: 1.42s.  Autoreconf: 0.00s.  Configure: 20.41s.  Build: 2.12s.  Install: 0.30s.  Post-install: 0.01s.  Total: 24.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tar-1.35-cfn5rq4m4gwbjimq4viuxhmw3cpcnedl
==> Installing bison-3.8.2-qlkcdrfjjm3p2j5ind5dwxogvxendxw7 [37/94]
==> No binary for bison-3.8.2-qlkcdrfjjm3p2j5ind5dwxogvxendxw7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-qlkcdrfjjm3p2j5ind5dwxogvxendxw7
  Stage: 1.65s.  Autoreconf: 0.00s.  Configure: 16.52s.  Build: 1.53s.  Install: 0.60s.  Post-install: 0.05s.  Total: 20.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bison-3.8.2-qlkcdrfjjm3p2j5ind5dwxogvxendxw7
==> Installing hwloc-2.11.1-lx4ggktpq3ailyerd3okq5ldc46uc4sc [38/94]
==> No binary for hwloc-2.11.1-lx4ggktpq3ailyerd3okq5ldc46uc4sc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-lx4ggktpq3ailyerd3okq5ldc46uc4sc
  Stage: 1.63s.  Autoreconf: 0.00s.  Configure: 7.43s.  Build: 5.51s.  Install: 0.45s.  Post-install: 0.08s.  Total: 15.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-lx4ggktpq3ailyerd3okq5ldc46uc4sc
==> Installing kokkos-nvcc-wrapper-4.4.01-oilg6dn7gfy6dneznn6kzzg4thtqhzxp [39/94]
==> No binary for kokkos-nvcc-wrapper-4.4.01-oilg6dn7gfy6dneznn6kzzg4thtqhzxp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3f7096d17eaaa4004c7497ac082bf1ae3ff47b5104149e54af021a89414c3682.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.4.01-oilg6dn7gfy6dneznn6kzzg4thtqhzxp
  Stage: 0.97s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.4.01-oilg6dn7gfy6dneznn6kzzg4thtqhzxp
==> Installing gdbm-1.23-ivol6qpamtm5sib35m2hp4cymhgk3jmj [40/94]
==> No binary for gdbm-1.23-ivol6qpamtm5sib35m2hp4cymhgk3jmj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-ivol6qpamtm5sib35m2hp4cymhgk3jmj
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 2.61s.  Build: 1.55s.  Install: 0.37s.  Post-install: 0.02s.  Total: 5.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gdbm-1.23-ivol6qpamtm5sib35m2hp4cymhgk3jmj
==> Installing sqlite-3.46.0-hjpo2gicqni3b2ifgiizmnvjkb4wn2aj [41/94]
==> No binary for sqlite-3.46.0-hjpo2gicqni3b2ifgiizmnvjkb4wn2aj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-hjpo2gicqni3b2ifgiizmnvjkb4wn2aj
  Stage: 1.12s.  Autoreconf: 0.00s.  Configure: 1.96s.  Build: 1m 0.48s.  Install: 0.12s.  Post-install: 0.04s.  Total: 1m 3.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-hjpo2gicqni3b2ifgiizmnvjkb4wn2aj
==> Installing gettext-0.23.1-kh7vu6bt645byalncowqsymw7h3qmman [42/94]
==> No binary for gettext-0.23.1-kh7vu6bt645byalncowqsymw7h3qmman found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-kh7vu6bt645byalncowqsymw7h3qmman
  Stage: 3.28s.  Autoreconf: 0.00s.  Configure: 1m 16.56s.  Build: 1m 10.27s.  Install: 7.66s.  Post-install: 0.30s.  Total: 2m 38.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gettext-0.23.1-kh7vu6bt645byalncowqsymw7h3qmman
==> Installing perl-5.40.0-qtehhw5foeei7ay2iuyazliywxi4a3ji [43/94]
==> No binary for perl-5.40.0-qtehhw5foeei7ay2iuyazliywxi4a3ji found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-qtehhw5foeei7ay2iuyazliywxi4a3ji/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-qtehhw5foeei7ay2iuyazliywxi4a3ji/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-qtehhw5foeei7ay2iuyazliywxi4a3ji
  Stage: 5.46s.  Configure: 33.15s.  Build: 24.89s.  Install: 15.21s.  Post-install: 0.43s.  Total: 1m 19.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/perl-5.40.0-qtehhw5foeei7ay2iuyazliywxi4a3ji
==> Installing findutils-4.10.0-azzcj74urxozzp6irj5drqzy2brgj34d [44/94]
==> No binary for findutils-4.10.0-azzcj74urxozzp6irj5drqzy2brgj34d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-azzcj74urxozzp6irj5drqzy2brgj34d
  Stage: 0.97s.  Autoreconf: 0.00s.  Configure: 25.15s.  Build: 2.63s.  Install: 0.78s.  Post-install: 0.03s.  Total: 29.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/findutils-4.10.0-azzcj74urxozzp6irj5drqzy2brgj34d
==> Installing openssl-3.4.0-qfgaw23fzg6ko4nulxoadbh5ucqbkjwq [45/94]
==> No binary for openssl-3.4.0-qfgaw23fzg6ko4nulxoadbh5ucqbkjwq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-qfgaw23fzg6ko4nulxoadbh5ucqbkjwq
  Stage: 4.32s.  Install: 32.51s.  Post-install: 0.05s.  Total: 36.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssl-3.4.0-qfgaw23fzg6ko4nulxoadbh5ucqbkjwq
==> Installing libxcrypt-4.4.35-6ezis5kp5xq5bxwpppgyoglluf6272al [46/94]
==> No binary for libxcrypt-4.4.35-6ezis5kp5xq5bxwpppgyoglluf6272al found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-6ezis5kp5xq5bxwpppgyoglluf6272al
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 2.93s.  Build: 1.51s.  Install: 0.13s.  Post-install: 0.01s.  Total: 5.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-6ezis5kp5xq5bxwpppgyoglluf6272al
==> Installing autoconf-2.72-hoabr2256ywwdshkbhdn5hbrhuw5lviw [47/94]
==> No binary for autoconf-2.72-hoabr2256ywwdshkbhdn5hbrhuw5lviw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-hoabr2256ywwdshkbhdn5hbrhuw5lviw
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.13s.  Install: 0.06s.  Post-install: 0.02s.  Total: 2.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/autoconf-2.72-hoabr2256ywwdshkbhdn5hbrhuw5lviw
==> Installing libtool-2.4.7-owhjqqewk6zpmzxnqpwbq6eu2jkzcpzc [48/94]
==> No binary for libtool-2.4.7-owhjqqewk6zpmzxnqpwbq6eu2jkzcpzc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-owhjqqewk6zpmzxnqpwbq6eu2jkzcpzc
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 3.43s.  Build: 0.90s.  Install: 0.22s.  Post-install: 0.03s.  Total: 5.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libtool-2.4.7-owhjqqewk6zpmzxnqpwbq6eu2jkzcpzc
==> Installing curl-8.11.1-mdijzirbustmjzh3sfrn3cflr6vambbk [49/94]
==> No binary for curl-8.11.1-mdijzirbustmjzh3sfrn3cflr6vambbk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-mdijzirbustmjzh3sfrn3cflr6vambbk
  Stage: 1.38s.  Autoreconf: 0.00s.  Configure: 10.77s.  Build: 4.93s.  Install: 0.37s.  Post-install: 0.02s.  Total: 17.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/curl-8.11.1-mdijzirbustmjzh3sfrn3cflr6vambbk
==> Installing libevent-2.1.12-wslz2aqiegjuqpzlqkab4vjvcyzpzker [50/94]
==> No binary for libevent-2.1.12-wslz2aqiegjuqpzlqkab4vjvcyzpzker found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-wslz2aqiegjuqpzlqkab4vjvcyzpzker
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 6.05s.  Build: 3.02s.  Install: 0.32s.  Post-install: 0.03s.  Total: 10.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libevent-2.1.12-wslz2aqiegjuqpzlqkab4vjvcyzpzker
==> Installing krb5-1.21.3-r63jbdge36olape5fnzpyq55olqq42jx [51/94]
==> No binary for krb5-1.21.3-r63jbdge36olape5fnzpyq55olqq42jx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-r63jbdge36olape5fnzpyq55olqq42jx
  Stage: 2.39s.  Autoreconf: 0.00s.  Configure: 7.81s.  Build: 10.25s.  Install: 0.59s.  Post-install: 0.05s.  Total: 21.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/krb5-1.21.3-r63jbdge36olape5fnzpyq55olqq42jx
==> Installing python-3.11.7-5ji4zzmayp6kxerelkwvpcq6zlrfgzy5 [52/94]
==> No binary for python-3.11.7-5ji4zzmayp6kxerelkwvpcq6zlrfgzy5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-5ji4zzmayp6kxerelkwvpcq6zlrfgzy5
  Stage: 5.84s.  Configure: 19.06s.  Build: 17.91s.  Install: 4.59s.  Post-install: 1.19s.  Total: 48.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-3.11.7-5ji4zzmayp6kxerelkwvpcq6zlrfgzy5
==> Installing automake-1.16.5-7fkingydawm5t6q3speqx3e32kuqpigg [53/94]
==> No binary for automake-1.16.5-7fkingydawm5t6q3speqx3e32kuqpigg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-7fkingydawm5t6q3speqx3e32kuqpigg
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 1.19s.  Build: 0.21s.  Install: 0.09s.  Post-install: 0.03s.  Total: 2.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/automake-1.16.5-7fkingydawm5t6q3speqx3e32kuqpigg
==> Installing cmake-3.31.4-xjwuoomkbskwn7fbvmt7k65ibltby5uz [54/94]
==> No binary for cmake-3.31.4-xjwuoomkbskwn7fbvmt7k65ibltby5uz found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.31.4/cmake-3.31.4.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.4-xjwuoomkbskwn7fbvmt7k65ibltby5uz
  Stage: 3.96s.  Bootstrap: 43.21s.  Build: 1m 50.28s.  Install: 2.30s.  Post-install: 1.94s.  Total: 2m 41.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cmake-3.31.4-xjwuoomkbskwn7fbvmt7k65ibltby5uz
==> Installing pmix-5.0.5-4cqg4lkho5pdf6ruzyiu62a5653tw24r [55/94]
==> No binary for pmix-5.0.5-4cqg4lkho5pdf6ruzyiu62a5653tw24r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-4cqg4lkho5pdf6ruzyiu62a5653tw24r
  Stage: 3.27s.  Autoreconf: 0.00s.  Configure: 12.16s.  Build: 39.47s.  Install: 1.82s.  Post-install: 0.09s.  Total: 56.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pmix-5.0.5-4cqg4lkho5pdf6ruzyiu62a5653tw24r
==> Installing openssh-9.9p1-sy5ajaxwm27t45upzunzk4zdv5vyzctp [56/94]
==> No binary for openssh-9.9p1-sy5ajaxwm27t45upzunzk4zdv5vyzctp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-sy5ajaxwm27t45upzunzk4zdv5vyzctp
  Stage: 1.28s.  Autoreconf: 0.00s.  Configure: 20.62s.  Build: 3.00s.  Install: 0.28s.  Post-install: 0.03s.  Total: 25.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssh-9.9p1-sy5ajaxwm27t45upzunzk4zdv5vyzctp
==> Installing python-venv-1.0-vliavp36elzq6hyaizyuvidx67czwa62 [57/94]
==> No binary for python-venv-1.0-vliavp36elzq6hyaizyuvidx67czwa62 found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-vliavp36elzq6hyaizyuvidx67czwa62
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-venv-1.0-vliavp36elzq6hyaizyuvidx67czwa62
==> Installing esp-121Lin-6xridyd33y4li6znc6xcogw7yx7o6rsn [58/94]
==> No binary for esp-121Lin-6xridyd33y4li6znc6xcogw7yx7o6rsn found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-6xridyd33y4li6znc6xcogw7yx7o6rsn
  Stage: 3m 8.21s.  Install: 0.34s.  Post-install: 0.86s.  Total: 3m 9.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-6xridyd33y4li6znc6xcogw7yx7o6rsn
==> Installing re2c-3.1-ec5x6jprk5kv5ppitovmcxvkhw7cuc2d [59/94]
==> No binary for re2c-3.1-ec5x6jprk5kv5ppitovmcxvkhw7cuc2d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-ec5x6jprk5kv5ppitovmcxvkhw7cuc2d
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 2.27s.  Build: 14.36s.  Install: 0.21s.  Post-install: 0.10s.  Total: 17.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/re2c-3.1-ec5x6jprk5kv5ppitovmcxvkhw7cuc2d
==> Installing numactl-2.0.18-o6ta3am6yl42no6rayh6t4ucymrd7ubc [60/94]
==> No binary for numactl-2.0.18-o6ta3am6yl42no6rayh6t4ucymrd7ubc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-o6ta3am6yl42no6rayh6t4ucymrd7ubc
  Stage: 0.46s.  Autoreconf: 3.18s.  Configure: 1.47s.  Build: 1.18s.  Install: 0.17s.  Post-install: 0.02s.  Total: 6.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numactl-2.0.18-o6ta3am6yl42no6rayh6t4ucymrd7ubc
==> Installing arborx-v1.1-vdwpgzuenqk5tz37dfx743tjjtzt4gkx [61/94]
==> No binary for arborx-v1.1-vdwpgzuenqk5tz37dfx743tjjtzt4gkx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-vdwpgzuenqk5tz37dfx743tjjtzt4gkx
  Stage: 0.49s.  Cmake: 0.14s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/arborx-v1.1-vdwpgzuenqk5tz37dfx743tjjtzt4gkx
==> Installing snappy-1.2.1-rkwctcevqlx6hlfpaqdpkrwyuvucqhdd [62/94]
==> No binary for snappy-1.2.1-rkwctcevqlx6hlfpaqdpkrwyuvucqhdd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-rkwctcevqlx6hlfpaqdpkrwyuvucqhdd
  Stage: 0.57s.  Cmake: 1.63s.  Build: 1.21s.  Install: 0.03s.  Post-install: 0.02s.  Total: 3.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/snappy-1.2.1-rkwctcevqlx6hlfpaqdpkrwyuvucqhdd
==> Installing metis-5.1.0-tzudfnm7n5o6v4w6scg7mmqksznztdoj [63/94]
==> No binary for metis-5.1.0-tzudfnm7n5o6v4w6scg7mmqksznztdoj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-tzudfnm7n5o6v4w6scg7mmqksznztdoj
  Stage: 1.54s.  Cmake: 0.38s.  Build: 1.43s.  Install: 0.07s.  Post-install: 0.02s.  Total: 3.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-tzudfnm7n5o6v4w6scg7mmqksznztdoj
==> Installing googletest-1.15.2-cpvkpeksunbsz46ozz3xnuapauwwh5dg [64/94]
==> No binary for googletest-1.15.2-cpvkpeksunbsz46ozz3xnuapauwwh5dg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-cpvkpeksunbsz46ozz3xnuapauwwh5dg
  Stage: 0.60s.  Cmake: 0.28s.  Build: 11.49s.  Install: 0.05s.  Post-install: 0.03s.  Total: 12.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.2-cpvkpeksunbsz46ozz3xnuapauwwh5dg
==> Installing libaec-1.0.6-6vynfn3g2vwbystzoz2btnrmykj4t3n3 [65/94]
==> No binary for libaec-1.0.6-6vynfn3g2vwbystzoz2btnrmykj4t3n3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-6vynfn3g2vwbystzoz2btnrmykj4t3n3
  Stage: 1.06s.  Cmake: 0.27s.  Build: 0.56s.  Install: 0.04s.  Post-install: 0.02s.  Total: 2.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libaec-1.0.6-6vynfn3g2vwbystzoz2btnrmykj4t3n3
==> Installing netlib-lapack-3.12.1-yuy6ulkbroqun3scgvvk2h5ofb6mmxia [66/94]
==> No binary for netlib-lapack-3.12.1-yuy6ulkbroqun3scgvvk2h5ofb6mmxia found: installing from source
==> Fetching https://github.com/Reference-LAPACK/lapack/archive/refs/tags/v3.12.1.tar.gz
==> Fetching https://github.com/Reference-LAPACK/lapack/pull/1093.patch?full_index=1
==> Fetching https://github.com/Reference-LAPACK/lapack/pull/1094.patch?full_index=1
==> Fetching https://github.com/Reference-LAPACK/lapack/pull/1099.patch?full_index=1
==> Applied patch https://github.com/Reference-LAPACK/lapack/pull/1093.patch?full_index=1
==> Applied patch https://github.com/Reference-LAPACK/lapack/pull/1094.patch?full_index=1
==> Applied patch https://github.com/Reference-LAPACK/lapack/pull/1099.patch?full_index=1
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.12.1-yuy6ulkbroqun3scgvvk2h5ofb6mmxia
  Stage: 6.67s.  Cmake: 3.52s.  Build: 1m 8.24s.  Install: 0.81s.  Post-install: 0.08s.  Total: 1m 19.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.1-yuy6ulkbroqun3scgvvk2h5ofb6mmxia
==> Installing jsoncpp-1.9.6-yvdinttnulotjkwtmn3hs6lpv3fmn3yz [67/94]
==> No binary for jsoncpp-1.9.6-yvdinttnulotjkwtmn3hs6lpv3fmn3yz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-yvdinttnulotjkwtmn3hs6lpv3fmn3yz
  Stage: 0.49s.  Cmake: 0.54s.  Build: 2.35s.  Install: 0.04s.  Post-install: 0.03s.  Total: 3.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-yvdinttnulotjkwtmn3hs6lpv3fmn3yz
==> Installing py-pip-24.3.1-4l7eo33bp5gui4n5lld6mps2vfuvmthi [68/94]
==> No binary for py-pip-24.3.1-4l7eo33bp5gui4n5lld6mps2vfuvmthi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-4l7eo33bp5gui4n5lld6mps2vfuvmthi
  Stage: 0.72s.  Install: 1.64s.  Post-install: 0.14s.  Total: 2.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pip-24.3.1-4l7eo33bp5gui4n5lld6mps2vfuvmthi
==> Installing ninja-1.12.1-lmscectfkv7u7hr7h5ybunqnkentfhm5 [69/94]
==> No binary for ninja-1.12.1-lmscectfkv7u7hr7h5ybunqnkentfhm5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-lmscectfkv7u7hr7h5ybunqnkentfhm5/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-lmscectfkv7u7hr7h5ybunqnkentfhm5/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-lmscectfkv7u7hr7h5ybunqnkentfhm5
  Stage: 1.24s.  Configure: 16.29s.  Install: 0.01s.  Post-install: 0.03s.  Total: 17.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ninja-1.12.1-lmscectfkv7u7hr7h5ybunqnkentfhm5
==> Installing openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhvyqvp6 [70/94]
==> No binary for openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhvyqvp6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhvyqvp6
  Stage: 10.43s.  Autoreconf: 0.00s.  Configure: 50.78s.  Build: 1m 33.22s.  Install: 9.68s.  Post-install: 0.40s.  Total: 2m 44.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhvyqvp6
==> Installing c-blosc-1.21.5-yuuds7vu3vucgdxd6xmc5evbgplmsusj [71/94]
==> No binary for c-blosc-1.21.5-yuuds7vu3vucgdxd6xmc5evbgplmsusj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-yuuds7vu3vucgdxd6xmc5evbgplmsusj
  Stage: 0.88s.  Cmake: 0.21s.  Build: 0.62s.  Install: 0.04s.  Post-install: 0.02s.  Total: 1.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-yuuds7vu3vucgdxd6xmc5evbgplmsusj
==> Installing Tpmumps-3.0.4-agfszugzoylccw4qzywcnw4ygvtw2kqd [72/94]
==> No binary for Tpmumps-3.0.4-agfszugzoylccw4qzywcnw4ygvtw2kqd found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-agfszugzoylccw4qzywcnw4ygvtw2kqd
  Stage: 1.40s.  Autoreconf: 2.41s.  Configure: 2.19s.  Build: 11.53s.  Install: 0.07s.  Post-install: 0.02s.  Total: 17.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-agfszugzoylccw4qzywcnw4ygvtw2kqd
==> Installing py-setuptools-75.8.0-qk3kqvifkrivvwwosqbofiqwws5chulz [73/94]
==> No binary for py-setuptools-75.8.0-qk3kqvifkrivvwwosqbofiqwws5chulz found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-75.8.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-75.8.0-qk3kqvifkrivvwwosqbofiqwws5chulz
  Stage: 1.08s.  Install: 0.84s.  Post-install: 0.14s.  Total: 2.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-setuptools-75.8.0-qk3kqvifkrivvwwosqbofiqwws5chulz
==> Installing py-wheel-0.41.2-uahnd2lqtn7pn75bw2asoo4myeje6w73 [74/94]
==> No binary for py-wheel-0.41.2-uahnd2lqtn7pn75bw2asoo4myeje6w73 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-uahnd2lqtn7pn75bw2asoo4myeje6w73
  Stage: 0.39s.  Install: 0.34s.  Post-install: 0.03s.  Total: 0.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-uahnd2lqtn7pn75bw2asoo4myeje6w73
==> Installing amgx-2.3.0-a3armbhg772rlamf2fm2p7gtciwvvc7b [75/94]
==> No binary for amgx-2.3.0-a3armbhg772rlamf2fm2p7gtciwvvc7b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-a3armbhg772rlamf2fm2p7gtciwvvc7b
  Stage: 0.92s.  Cmake: 3.99s.  Build: 5m 19.43s.  Install: 2.91s.  Post-install: 4.43s.  Total: 5m 31.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/amgx-2.3.0-a3armbhg772rlamf2fm2p7gtciwvvc7b
==> Installing parallel-netcdf-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx [76/94]
==> No binary for parallel-netcdf-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx
  Stage: 0.95s.  Autoreconf: 0.00s.  Configure: 10.20s.  Build: 31.24s.  Install: 0.50s.  Post-install: 0.05s.  Total: 43.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx
==> Installing hdf5-1.12.2-ezcwmrkn6grsstryk67vfzycjjbmerx7 [77/94]
==> No binary for hdf5-1.12.2-ezcwmrkn6grsstryk67vfzycjjbmerx7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ezcwmrkn6grsstryk67vfzycjjbmerx7
  Stage: 3.42s.  Cmake: 9.51s.  Build: 23.35s.  Install: 0.55s.  Post-install: 0.37s.  Total: 37.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ezcwmrkn6grsstryk67vfzycjjbmerx7
==> Installing parmetis-4.0.3-rikoer5pyeo34eaf4lfwuivnrherr7pw [78/94]
==> No binary for parmetis-4.0.3-rikoer5pyeo34eaf4lfwuivnrherr7pw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-rikoer5pyeo34eaf4lfwuivnrherr7pw
  Stage: 1.78s.  Cmake: 0.29s.  Build: 1.17s.  Install: 0.06s.  Post-install: 0.03s.  Total: 3.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-rikoer5pyeo34eaf4lfwuivnrherr7pw
==> Installing ipopt-3.14.5-lhol65y4iqcqlnjsjl7btwxfurxtytfn [79/94]
==> No binary for ipopt-3.14.5-lhol65y4iqcqlnjsjl7btwxfurxtytfn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-lhol65y4iqcqlnjsjl7btwxfurxtytfn
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 4.29s.  Build: 1m 33.45s.  Install: 0.48s.  Post-install: 0.03s.  Total: 1m 39.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-lhol65y4iqcqlnjsjl7btwxfurxtytfn
==> Installing meson-1.5.1-2kzv7yfztf7ftioglfb3zqpzkyxs4w4m [80/94]
==> No binary for meson-1.5.1-2kzv7yfztf7ftioglfb3zqpzkyxs4w4m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-2kzv7yfztf7ftioglfb3zqpzkyxs4w4m
  Stage: 1.61s.  Install: 1.44s.  Post-install: 0.09s.  Total: 3.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/meson-1.5.1-2kzv7yfztf7ftioglfb3zqpzkyxs4w4m
==> Installing py-flit-core-3.9.0-xogsdxxqawlteqixo4lryhgex7xbwsfo [81/94]
==> No binary for py-flit-core-3.9.0-xogsdxxqawlteqixo4lryhgex7xbwsfo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-xogsdxxqawlteqixo4lryhgex7xbwsfo
  Stage: 0.43s.  Install: 0.50s.  Post-install: 0.04s.  Total: 1.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-xogsdxxqawlteqixo4lryhgex7xbwsfo
==> Installing py-cython-3.0.11-stsqcvg4rjv63klfblc5qewhvnrzmreo [82/94]
==> No binary for py-cython-3.0.11-stsqcvg4rjv63klfblc5qewhvnrzmreo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-stsqcvg4rjv63klfblc5qewhvnrzmreo
  Stage: 1.13s.  Install: 2m 31.84s.  Post-install: 0.12s.  Total: 2m 33.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-cython-3.0.11-stsqcvg4rjv63klfblc5qewhvnrzmreo
==> Installing cgns-4.5.0-w56uvl5h54tp7bukyfuw26mnkr4szfw6 [83/94]
==> No binary for cgns-4.5.0-w56uvl5h54tp7bukyfuw26mnkr4szfw6 found: installing from source
==> Fetching https://github.com/CGNS/CGNS/archive/v4.5.0.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.5.0-w56uvl5h54tp7bukyfuw26mnkr4szfw6
  Stage: 2.11s.  Cmake: 1.09s.  Build: 26.66s.  Install: 0.09s.  Post-install: 0.04s.  Total: 30.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.5.0-w56uvl5h54tp7bukyfuw26mnkr4szfw6
==> Installing matio-1.5.26-5nttfwvyhh3evybhy35dgtl2q23ymxth [84/94]
==> No binary for matio-1.5.26-5nttfwvyhh3evybhy35dgtl2q23ymxth found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-5nttfwvyhh3evybhy35dgtl2q23ymxth
  Stage: 2.47s.  Autoreconf: 0.00s.  Configure: 3.63s.  Build: 14.43s.  Install: 0.12s.  Post-install: 0.04s.  Total: 20.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/matio-1.5.26-5nttfwvyhh3evybhy35dgtl2q23ymxth
==> Installing netcdf-c-4.9.2-utnoapcdb7lxci53we67kesgxwku3apq [85/94]
==> No binary for netcdf-c-4.9.2-utnoapcdb7lxci53we67kesgxwku3apq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-utnoapcdb7lxci53we67kesgxwku3apq
  Stage: 14.71s.  Autoreconf: 0.00s.  Configure: 9.18s.  Build: 10.98s.  Install: 0.60s.  Post-install: 0.04s.  Total: 35.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-utnoapcdb7lxci53we67kesgxwku3apq
==> Installing py-packaging-24.2-x6c2sbafixqf5jfjetv6pgmhvqd23q3l [86/94]
==> No binary for py-packaging-24.2-x6c2sbafixqf5jfjetv6pgmhvqd23q3l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-x6c2sbafixqf5jfjetv6pgmhvqd23q3l
  Stage: 0.53s.  Install: 0.48s.  Post-install: 0.02s.  Total: 1.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-packaging-24.2-x6c2sbafixqf5jfjetv6pgmhvqd23q3l
==> Installing trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh [87/94]
==> No binary for trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-r7kdqldkhdtk4dy4olwjuynmuqfp4aal/bin/make' '-j16'

4 errors found in build log:
     3674    [ 25%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /Utilities/Communication/comm_sort_ints.c.o
     3675    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27
             ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhvyqvp6/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46 -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphb
             gud47q4c7zrh/spack-build-iwt3q46/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47
             q4c7zrh/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3
             q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewf
             n5rphbgud47q4c7zrh/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud4
             7q4c7zrh/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q4
             6fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5
             rphbgud47q4c7zrh/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4
             c7zrh/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-tzudfnm7n5o6v
             4w6scg7mmqksznztdoj/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-riko
             er5pyeo34eaf4lfwuivnrherr7pw/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -ioauuiksnldzpe43zrowdncrhm2kydab/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/Utilities/Communic
             ation/comm_sort_ints.c.o -MF CMakeFiles/zoltan.dir/Utilities/Commu
             nication/comm_sort_ints.c.o.d -o CMakeFiles/zoltan.dir/Utilities/C
             ommunication/comm_sort_ints.c.o -c /tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/pa
             ckages/zoltan/src/Utilities/Communication/comm_sort_ints.c
     3676    [ 25%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_n_elem_attr.c.o
     3677    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27
             ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhvyqv
             p6/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-iwt
             3q46 -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46
             fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-utnoapcdb7lxc
             i53we67kesgxwku3apq/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_n_elem_attr.c.o -MF CMakeFiles/exod
             us.dir/src/deprecated/ex_put_n_elem_attr.c.o.d -o CMakeFiles/exodu
             s.dir/src/deprecated/ex_put_n_elem_attr.c.o -c /tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/
             spack-src/packages/seacas/libraries/exodus/src/deprecated/ex_put_n
             _elem_attr.c
     3678    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-jwanehfrz2cc2qyjt3ixd
             r26iaszjfwg/include/boost/math/special_functions/ellint_rj.hpp:22,
     3679                     from /tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/pamgen
             /rtcompiler/Registrar.C:14:
  >> 3680    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/boost-1.87.0-jwanehfrz2cc2qyjt3ixdr26iaszjfwg/include/bo
             ost/math/tools/config.hpp:683:10: fatal error: cuda/std/array: No 
             such file or directory
     3681      683 | #include <cuda/std/array>
     3682          |          ^~~~~~~~~~~~~~~~
     3683    compilation terminated.
  >> 3684    make[2]: *** [packages/pamgen/src/CMakeFiles/pamgen.dir/build.make
             :558: packages/pamgen/src/CMakeFiles/pamgen.dir/__/rtcompiler/Regi
             strar.C.o] Error 1
     3685    make[2]: *** Waiting for unfinished jobs....
     3686    [ 25%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_n_elem_conn.c.o
     3687    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27
             ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhvyqv
             p6/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-iwt
             3q46 -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46
             fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-utnoapcdb7lxc
             i53we67kesgxwku3apq/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_n_elem_conn.c.o -MF CMakeFiles/exod
             us.dir/src/deprecated/ex_put_n_elem_conn.c.o.d -o CMakeFiles/exodu
             s.dir/src/deprecated/ex_put_n_elem_conn.c.o -c /tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/
             spack-src/packages/seacas/libraries/exodus/src/deprecated/ex_put_n
             _elem_conn.c
     3688    [ 25%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_n_elem_num_map.c.o
     3689    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27
             ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhvyqv
             p6/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-iwt
             3q46 -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46
             fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-utnoapcdb7lxc
             i53we67kesgxwku3apq/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_n_elem_num_map.c.o -MF CMakeFiles/e
             xodus.dir/src/deprecated/ex_put_n_elem_num_map.c.o.d -o CMakeFiles
             /exodus.dir/src/deprecated/ex_put_n_elem_num_map.c.o -c /tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud4
             7q4c7zrh/spack-src/packages/seacas/libraries/exodus/src/deprecated
             /ex_put_n_elem_num_map.c
     3690    [ 25%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /Utilities/Communication/comm_destroy.c.o

     ...

     3990    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27
             ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seacas/applicat
             ions/exotxt && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhv
             yqvp6/bin/mpif90 -DADDC_ -DBuild64 -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-buil
             d-iwt3q46 -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iw
             t3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/applicati
             ons/exotxt -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/librarie
             s/supes -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3
             q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/libraries/s
             upes/mem_mgr -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/librar
             ies/supes/ext_lib -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             5.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/l
             ibraries/supes/fre_fld -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/sea
             cas/libraries/suplib -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seaca
             s/libraries/exodus_for/include -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/pack
             ages/seacas/libraries/exodus_for/test -I/tmp/hansen/spack-stage/sp
             ack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-s
             rc/packages/seacas/libraries/exodus_for -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack
             -src/packages/seacas/libraries/exodus/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh
             /spack-build-iwt3q46/packages/seacas/libraries/exodus -I/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             netcdf-c-4.9.2-utnoapcdb7lxci53we67kesgxwku3apq/include -I/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.
             0/parallel-netcdf-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx/include 
             -fcray-pointer -fdefault-real-8 -fdefault-integer-8 -fno-range-che
             ck -O2 -g -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/applicat
             ions/exotxt/et_dbiste.f -o CMakeFiles/exotxt.dir/et_dbiste.f.o
     3991    [ 28%] Building Fortran object packages/seacas/applications/exotxt
             /CMakeFiles/exotxt.dir/et_dbivtt.f.o
     3992    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27
             ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seacas/applicat
             ions/exotxt && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhv
             yqvp6/bin/mpif90 -DADDC_ -DBuild64 -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-buil
             d-iwt3q46 -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iw
             t3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/applicati
             ons/exotxt -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/librarie
             s/supes -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3
             q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/libraries/s
             upes/mem_mgr -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/librar
             ies/supes/ext_lib -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             5.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/l
             ibraries/supes/fre_fld -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/sea
             cas/libraries/suplib -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seaca
             s/libraries/exodus_for/include -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/pack
             ages/seacas/libraries/exodus_for/test -I/tmp/hansen/spack-stage/sp
             ack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-s
             rc/packages/seacas/libraries/exodus_for -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack
             -src/packages/seacas/libraries/exodus/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh
             /spack-build-iwt3q46/packages/seacas/libraries/exodus -I/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             netcdf-c-4.9.2-utnoapcdb7lxci53we67kesgxwku3apq/include -I/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.
             0/parallel-netcdf-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx/include 
             -fcray-pointer -fdefault-real-8 -fdefault-integer-8 -fno-range-che
             ck -O2 -g -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/applicat
             ions/exotxt/et_dbivtt.f -o CMakeFiles/exotxt.dir/et_dbivtt.f.o
     3993    [ 28%] Building Fortran object packages/seacas/applications/exotxt
             /CMakeFiles/exotxt.dir/et_dbpini.f.o
     3994    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27
             ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seacas/applicat
             ions/exotxt && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhv
             yqvp6/bin/mpif90 -DADDC_ -DBuild64 -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-buil
             d-iwt3q46 -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iw
             t3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/applicati
             ons/exotxt -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/librarie
             s/supes -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3
             q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/libraries/s
             upes/mem_mgr -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/librar
             ies/supes/ext_lib -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             5.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/l
             ibraries/supes/fre_fld -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/sea
             cas/libraries/suplib -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seaca
             s/libraries/exodus_for/include -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/pack
             ages/seacas/libraries/exodus_for/test -I/tmp/hansen/spack-stage/sp
             ack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-s
             rc/packages/seacas/libraries/exodus_for -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack
             -src/packages/seacas/libraries/exodus/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh
             /spack-build-iwt3q46/packages/seacas/libraries/exodus -I/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             netcdf-c-4.9.2-utnoapcdb7lxci53we67kesgxwku3apq/include -I/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.
             0/parallel-netcdf-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx/include 
             -fcray-pointer -fdefault-real-8 -fdefault-integer-8 -fno-range-che
             ck -O2 -g -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/applicat
             ions/exotxt/et_dbpini.f -o CMakeFiles/exotxt.dir/et_dbpini.f.o
     3995    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46
             '
  >> 3996    make[1]: *** [CMakeFiles/Makefile2:9020: packages/pamgen/src/CMake
             Files/pamgen.dir/all] Error 2
     3997    make[1]: *** Waiting for unfinished jobs....
     3998    [ 28%] Building Fortran object packages/seacas/applications/exotxt
             /CMakeFiles/exotxt.dir/et_dbvini.f.o
     3999    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27
             ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seacas/applicat
             ions/exotxt && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhv
             yqvp6/bin/mpif90 -DADDC_ -DBuild64 -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-buil
             d-iwt3q46 -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iw
             t3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/applicati
             ons/exotxt -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/librarie
             s/supes -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3
             q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/libraries/s
             upes/mem_mgr -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0
             -iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/librar
             ies/supes/ext_lib -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             5.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/l
             ibraries/supes/fre_fld -I/tmp/hansen/spack-stage/spack-stage-trili
             nos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/sea
             cas/libraries/suplib -I/tmp/hansen/spack-stage/spack-stage-trilino
             s-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seaca
             s/libraries/exodus_for/include -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/pack
             ages/seacas/libraries/exodus_for/test -I/tmp/hansen/spack-stage/sp
             ack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-s
             rc/packages/seacas/libraries/exodus_for -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack
             -src/packages/seacas/libraries/exodus/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh
             /spack-build-iwt3q46/packages/seacas/libraries/exodus -I/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             netcdf-c-4.9.2-utnoapcdb7lxci53we67kesgxwku3apq/include -I/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.
             0/parallel-netcdf-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx/include 
             -fcray-pointer -fdefault-real-8 -fdefault-integer-8 -fno-range-che
             ck -O2 -g -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-i
             wt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/applicat
             ions/exotxt/et_dbvini.f -o CMakeFiles/exotxt.dir/et_dbvini.f.o
     4000    [ 28%] Building CXX object packages/seacas/libraries/aprepro_lib/C
             MakeFiles/aprepro_lib.dir/apr_builtin.cc.o
     4001    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27
             ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seacas/librarie
             s/aprepro_lib && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppx
             hvyqvp6/bin/mpic++ -DEXODUS_SUPPORT -Daprepro_lib_EXPORTS -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphb
             gud47q4c7zrh/spack-build-iwt3q46 -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src/pa
             ckages/seacas/libraries/aprepro_lib -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-src
             /packages/seacas/libraries/exodus/include -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spa
             ck-build-iwt3q46/packages/seacas/libraries/exodus -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4
             .0/netcdf-c-4.9.2-utnoapcdb7lxci53we67kesgxwku3apq/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/parallel-netcdf-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkuj
             x/include -march=skylake-avx512 -mtune=skylake-avx512  -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -std
             =c++17 -fPIC -MD -MT packages/seacas/libraries/aprepro_lib/CMakeFi
             les/aprepro_lib.dir/apr_builtin.cc.o -MF CMakeFiles/aprepro_lib.di
             r/apr_builtin.cc.o.d -o CMakeFiles/aprepro_lib.dir/apr_builtin.cc.
             o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb
             27ewfn5rphbgud47q4c7zrh/spack-src/packages/seacas/libraries/aprepr
             o_lib/apr_builtin.cc
     4002    [ 28%] Building Fortran object packages/seacas/applications/exotxt
             /CMakeFiles/exotxt.dir/et_wrelb.f.o

     ...

     4140    [ 28%] Linking CXX executable epu
     4141    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27
             ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/cmake-3.31.4-xjwuoomkbskwn7fbvmt7k65ibltby5u
             z/bin/cmake -E cmake_link_script CMakeFiles/epu.dir/link.txt --ver
             bose=1
     4142    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.6-uyt6mn6azb4b4pv4zvhqq3ppxhvyqvp6/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -Wl,--depen
             dency-file=CMakeFiles/epu.dir/link.d CMakeFiles/epu.dir/EP_ExodusF
             ile.C.o CMakeFiles/epu.dir/EP_Internals.C.o CMakeFiles/epu.dir/EP_
             ParallelDisks.C.o CMakeFiles/epu.dir/EP_SystemInterface.C.o CMakeF
             iles/epu.dir/epu.C.o -o epu  -Wl,-rpath,/tmp/hansen/spack-stage/sp
             ack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-b
             uild-iwt3q46/packages/seacas/libraries/exodus:/projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4
             .9.2-utnoapcdb7lxci53we67kesgxwku3apq/lib:/projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcd
             f-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx/lib:/tmp/hansen/spack-st
             age/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/s
             pack-build-iwt3q46/packages/seacas/libraries/suplib_c:/tmp/hansen/
             spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q
             4c7zrh/spack-build-iwt3q46/packages/seacas/libraries/suplib_cpp: .
             ./../libraries/exodus/libexodus.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-u
             tnoapcdb7lxci53we67kesgxwku3apq/lib/libnetcdf.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/paralle
             l-netcdf-1.14.0-qnwpeczeyk62stcfot7kz5gnjvbjkujx/lib/libpnetcdf.so
              ../../libraries/suplib_c/libsuplib_c.so.15.0 ../../libraries/supl
             ib_cpp/libsuplib_cpp.so.15.0
     4143    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46
             '
     4144    [ 28%] Built target epu
     4145    make[1]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-iwt3q46
             '
  >> 4146    make: *** [Makefile:169: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh/spack-build-out.txt

==> Warning: Skipping build of platoanalyze-develop-tuyi7s7i2zarqxjocyfzvvo6dq3hlwgq since trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh failed
==> Warning: Skipping build of morphormtests-main-mk3eeggwdr2a63zr2xyxkdpmqyzxl52k since platoanalyze-develop-tuyi7s7i2zarqxjocyfzvvo6dq3hlwgq failed
==> Warning: Skipping build of platoengine-develop-deuoknvq5y5re675hi7g7eozshdsrzlq since trilinos-15.0.0-iwt3q46fb27ewfn5rphbgud47q4c7zrh failed
==> Installing py-pyproject-metadata-0.7.1-nghmw5ss54uhh45o7kcfyjkqrwqmfm32 [88/94]
==> No binary for py-pyproject-metadata-0.7.1-nghmw5ss54uhh45o7kcfyjkqrwqmfm32 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-nghmw5ss54uhh45o7kcfyjkqrwqmfm32
  Stage: 0.34s.  Install: 0.61s.  Post-install: 0.02s.  Total: 1.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-nghmw5ss54uhh45o7kcfyjkqrwqmfm32
==> Installing py-meson-python-0.16.0-vh4lpm5svqicod5z3imuwzcotrwc27td [89/94]
==> No binary for py-meson-python-0.16.0-vh4lpm5svqicod5z3imuwzcotrwc27td found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-vh4lpm5svqicod5z3imuwzcotrwc27td
  Stage: 0.42s.  Install: 0.90s.  Post-install: 0.02s.  Total: 1.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-vh4lpm5svqicod5z3imuwzcotrwc27td
==> Installing py-numpy-2.2.2-udyugqshfgz7et7kbysaowwosgcsm6xx [90/94]
==> No binary for py-numpy-2.2.2-udyugqshfgz7et7kbysaowwosgcsm6xx found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-2.2.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.2-udyugqshfgz7et7kbysaowwosgcsm6xx
  Stage: 4.96s.  Install: 43.83s.  Post-install: 0.25s.  Total: 49.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-numpy-2.2.2-udyugqshfgz7et7kbysaowwosgcsm6xx
==> Installing nlopt-2.9.1-lcbninf6cngb2ucboy5n7lpf46sveozy [91/94]
==> No binary for nlopt-2.9.1-lcbninf6cngb2ucboy5n7lpf46sveozy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-lcbninf6cngb2ucboy5n7lpf46sveozy
  Stage: 0.87s.  Cmake: 1.50s.  Build: 5.33s.  Install: 0.05s.  Post-install: 0.03s.  Total: 7.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nlopt-2.9.1-lcbninf6cngb2ucboy5n7lpf46sveozy
==> Error: morphormtests-main-mk3eeggwdr2a63zr2xyxkdpmqyzxl52k: Package was not installed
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
