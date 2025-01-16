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
+++ '[' -f /proc/2731028/exe ']'
++++ readlink /proc/2731028/exe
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
+ echo '{"schemaVersion":1,"label":"Today is","message":"Thu Jan 16 01:09:26 AM MST 2025","color":"blue"}'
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
 -   g7l4u7o  morphormtests@main%gcc@13.3.0+analyze_tests~cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   ofgj57d      ^cmake@3.31.4%gcc@13.3.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   5wb6zr6          ^curl@8.11.1%gcc@13.3.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   6hz6b2c              ^nghttp2@1.64.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   umsjoyk                  ^diffutils@3.10%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5sytgcm              ^openssl@3.4.0%gcc@13.3.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   5qt7u6d                  ^ca-certificates-mozilla@2023-05-30%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   hzjq7u6          ^ncurses@6.5%gcc@13.3.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   hohvj5m          ^zlib-ng@2.2.3%gcc@13.3.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kzk7346      ^esp@121Lin%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   ega7656          ^python@3.11.7%gcc@13.3.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   awmb4en              ^bzip2@1.0.8%gcc@13.3.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   byjoxqk              ^expat@2.6.4%gcc@13.3.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yz4ofrf                  ^libbsd@0.12.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   xghhf5s                      ^libmd@1.0.4%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   balma6c              ^gdbm@1.23%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   35ltbjw              ^gettext@0.23.1%gcc@13.3.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   f3ubtpk                  ^libiconv@1.17%gcc@13.3.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   ypt4dhg                  ^libxml2@2.13.5%gcc@13.3.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ykc4zwu                  ^tar@1.35%gcc@13.3.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   j6twjqo                      ^pigz@2.8%gcc@13.3.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   hjz2ion              ^libffi@3.4.6%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hnppug6              ^libxcrypt@4.4.35%gcc@13.3.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   5vnfblj              ^readline@8.2%gcc@13.3.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   pty2wtw              ^sqlite@3.46.0%gcc@13.3.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   24bc2fi              ^util-linux-uuid@2.40.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   nancxv7              ^xz@5.4.6%gcc@13.3.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   fl2y33t      ^gcc-runtime@13.3.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  k5mbueh      ^glibc@2.39%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   n5jfvrh      ^gmake@4.4.1%gcc@13.3.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   tlmbfnp      ^hdf5@1.12.2%gcc@13.3.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   4ajmq7u          ^openmpi@5.0.6%gcc@13.3.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   5jrmmlv              ^autoconf@2.72%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   peoatpp                  ^m4@1.4.19%gcc@13.3.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   qv3twkx                      ^libsigsegv@2.14%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ht2jur2              ^automake@1.16.5%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   a25w7wk              ^hwloc@2.11.1%gcc@13.3.0~cairo~cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   zdd65z2                  ^libpciaccess@0.17%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   4la254r                      ^util-macros@1.20.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jy2rbtl              ^libevent@2.1.12%gcc@13.3.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tlceowo              ^libtool@2.4.7%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   evyocc2                  ^findutils@4.10.0%gcc@13.3.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   mpos7cu              ^numactl@2.0.18%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   le36dez              ^openssh@9.9p1%gcc@13.3.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2k45zo5                  ^krb5@1.21.3%gcc@13.3.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2bl45a2                      ^bison@3.8.2%gcc@13.3.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   pokosli                  ^libedit@3.1-20240808%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   n32xipr              ^perl@5.40.0%gcc@13.3.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   kol6nqe                  ^berkeley-db@18.1.40%gcc@13.3.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   55obusn              ^pmix@5.0.5%gcc@13.3.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vhm743y          ^pkgconf@2.3.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hwvusvv      ^numdiff@5.9.0%gcc@13.3.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   72r3frj      ^platoanalyze@develop%gcc@13.3.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   p3e4uc2          ^arborx@v1.1%gcc@13.3.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   ettrqck          ^netlib-lapack@3.12.0%gcc@13.3.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   3rha62e          ^trilinos@15.0.0%gcc@13.3.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   vqauaqq              ^cgns@4.4.0%gcc@13.3.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   wjakgfy              ^matio@1.5.26%gcc@13.3.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qcjy7ys              ^metis@5.1.0%gcc@13.3.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   sblizd4              ^netcdf-c@4.9.2%gcc@13.3.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   xl2x7n6                  ^c-blosc@1.21.5%gcc@13.3.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   c4bybdr                      ^lz4@1.10.0%gcc@13.3.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   psmssrd                      ^snappy@1.2.1%gcc@13.3.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   5vvkhds                  ^libaec@1.0.6%gcc@13.3.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   esc6zen                  ^zstd@1.5.6%gcc@13.3.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   gc3uspn              ^openblas@0.3.29%gcc@13.3.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   bdzxuak              ^parallel-netcdf@1.14.0%gcc@13.3.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   juzpaad              ^parmetis@4.0.3%gcc@13.3.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   mnweqzh              ^zlib@1.3.1%gcc@13.3.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   z4yw3qw      ^platoengine@develop%gcc@13.3.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   qy36a2z          ^boost@1.87.0%gcc@13.3.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   glf4xu4          ^googletest@1.15.2%gcc@13.3.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   jxqayp6          ^ipopt@3.14.5%gcc@13.3.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3ahynlb              ^Tpmumps@3.0.4%gcc@13.3.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6gapklb          ^jsoncpp@1.9.6%gcc@13.3.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   6tmdgqi          ^nlopt@2.9.1%gcc@13.3.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   ekxs23e              ^python-venv@1.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   gorntuv              ^swig@4.1.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3hvyeqd                  ^pcre2@10.44%gcc@13.3.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kmwjhr5          ^py-numpy@2.2.0%gcc@13.3.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   3k4gm7d              ^py-cython@3.0.11%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   gd2gnuv                  ^py-setuptools@75.8.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   cpxv7lw              ^py-meson-python@0.16.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   uawtrsb                  ^meson@1.5.1%gcc@13.3.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   6isjvqk                      ^ninja@1.12.1%gcc@13.3.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   6c2h3zt                          ^re2c@3.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fkt4ft5                  ^py-packaging@24.2%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   k7swl5p                      ^py-flit-core@3.9.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   gvqz7nw                  ^py-pyproject-metadata@0.7.1%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   clolg44              ^py-pip@24.3.1%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   fny7hkl              ^py-wheel@0.41.2%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
==> Installing gcc-runtime-13.3.0-fl2y33t5tft3saiqwevib3k5jqrxs64e [2/91]
==> No binary for gcc-runtime-13.3.0-fl2y33t5tft3saiqwevib3k5jqrxs64e found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-13.3.0-fl2y33t5tft3saiqwevib3k5jqrxs64e
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.05s.  Total: 0.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gcc-runtime-13.3.0-fl2y33t5tft3saiqwevib3k5jqrxs64e
==> Installing boost-1.87.0-qy36a2zh4mqqgkpf44vuobkpzigvf2z2 [3/91]
==> No binary for boost-1.87.0-qy36a2zh4mqqgkpf44vuobkpzigvf2z2 found: installing from source
==> Fetching https://archives.boost.io/release/1.87.0/source/boost_1_87_0.tar.bz2
==> Fetching https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-qy36a2zh4mqqgkpf44vuobkpzigvf2z2
  Stage: 9m 53.57s.  Install: 1m 5.80s.  Post-install: 2.07s.  Total: 11m 1.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.87.0-qy36a2zh4mqqgkpf44vuobkpzigvf2z2
==> Installing gmake-4.4.1-n5jfvrhh4wsjcangbpvpbix2ghom6uqh [4/91]
==> No binary for gmake-4.4.1-n5jfvrhh4wsjcangbpvpbix2ghom6uqh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-n5jfvrhh4wsjcangbpvpbix2ghom6uqh
  Stage: 0.86s.  Install: 9.18s.  Post-install: 0.01s.  Total: 10.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gmake-4.4.1-n5jfvrhh4wsjcangbpvpbix2ghom6uqh
==> Installing ca-certificates-mozilla-2023-05-30-5qt7u6dg6skmqqtrn4wujs3srn2o3fpq [5/91]
==> No binary for ca-certificates-mozilla-2023-05-30-5qt7u6dg6skmqqtrn4wujs3srn2o3fpq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-5qt7u6dg6skmqqtrn4wujs3srn2o3fpq
  Stage: 0.38s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ca-certificates-mozilla-2023-05-30-5qt7u6dg6skmqqtrn4wujs3srn2o3fpq
==> Installing zstd-1.5.6-esc6zenliqebx6nws56jhwk7vfhbs5rq [6/91]
==> No binary for zstd-1.5.6-esc6zenliqebx6nws56jhwk7vfhbs5rq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-esc6zenliqebx6nws56jhwk7vfhbs5rq
  Stage: 0.85s.  Edit: 0.00s.  Build: 0.00s.  Install: 15.48s.  Post-install: 0.01s.  Total: 16.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zstd-1.5.6-esc6zenliqebx6nws56jhwk7vfhbs5rq
==> Installing pcre2-10.44-3hvyeqdafec6txhmp7p6r7eewabq5vab [7/91]
==> No binary for pcre2-10.44-3hvyeqdafec6txhmp7p6r7eewabq5vab found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-3hvyeqdafec6txhmp7p6r7eewabq5vab
  Stage: 1.19s.  Autoreconf: 0.00s.  Configure: 2.26s.  Build: 9.16s.  Install: 0.35s.  Post-install: 0.04s.  Total: 13.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pcre2-10.44-3hvyeqdafec6txhmp7p6r7eewabq5vab
==> Installing numdiff-5.9.0-hwvusvvq25sdvrlemp5fetrblolzeyvi [8/91]
==> No binary for numdiff-5.9.0-hwvusvvq25sdvrlemp5fetrblolzeyvi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-hwvusvvq25sdvrlemp5fetrblolzeyvi
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 2.55s.  Build: 0.13s.  Install: 0.26s.  Post-install: 0.01s.  Total: 3.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numdiff-5.9.0-hwvusvvq25sdvrlemp5fetrblolzeyvi
==> Installing lz4-1.10.0-c4bybdrappvwnro6fgjrb7tz2dvfxki5 [9/91]
==> No binary for lz4-1.10.0-c4bybdrappvwnro6fgjrb7tz2dvfxki5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-c4bybdrappvwnro6fgjrb7tz2dvfxki5
  Stage: 0.42s.  Edit: 0.00s.  Build: 7.43s.  Install: 0.07s.  Post-install: 0.01s.  Total: 7.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/lz4-1.10.0-c4bybdrappvwnro6fgjrb7tz2dvfxki5
==> Installing berkeley-db-18.1.40-kol6nqe4lrno73pudocozeaefpvdlwag [10/91]
==> No binary for berkeley-db-18.1.40-kol6nqe4lrno73pudocozeaefpvdlwag found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-kol6nqe4lrno73pudocozeaefpvdlwag
  Stage: 6.96s.  Autoreconf: 0.00s.  Configure: 7.81s.  Build: 5.72s.  Install: 0.23s.  Post-install: 0.02s.  Total: 20.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/berkeley-db-18.1.40-kol6nqe4lrno73pudocozeaefpvdlwag
==> Installing libiconv-1.17-f3ubtpkahl6da2moykiy4pnwm4wbr3eb [11/91]
==> No binary for libiconv-1.17-f3ubtpkahl6da2moykiy4pnwm4wbr3eb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-f3ubtpkahl6da2moykiy4pnwm4wbr3eb
  Stage: 1.51s.  Autoreconf: 0.00s.  Configure: 8.05s.  Build: 7.60s.  Install: 0.37s.  Post-install: 0.03s.  Total: 17.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libiconv-1.17-f3ubtpkahl6da2moykiy4pnwm4wbr3eb
==> Installing xz-5.4.6-nancxv75gyh35yfpdmzrezlnwkdbsew7 [12/91]
==> No binary for xz-5.4.6-nancxv75gyh35yfpdmzrezlnwkdbsew7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-nancxv75gyh35yfpdmzrezlnwkdbsew7
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 4.79s.  Build: 2.76s.  Install: 0.75s.  Post-install: 0.04s.  Total: 9.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/xz-5.4.6-nancxv75gyh35yfpdmzrezlnwkdbsew7
==> Installing pkgconf-2.3.0-vhm743ygditbczvocaerakreu65wqdsl [13/91]
==> No binary for pkgconf-2.3.0-vhm743ygditbczvocaerakreu65wqdsl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-vhm743ygditbczvocaerakreu65wqdsl
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 1.61s.  Build: 0.85s.  Install: 0.14s.  Post-install: 0.01s.  Total: 3.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pkgconf-2.3.0-vhm743ygditbczvocaerakreu65wqdsl
==> Installing libmd-1.0.4-xghhf5su63lyawlbne24cvjnkmzhvrvk [14/91]
==> No binary for libmd-1.0.4-xghhf5su63lyawlbne24cvjnkmzhvrvk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-xghhf5su63lyawlbne24cvjnkmzhvrvk
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 2.12s.  Build: 0.51s.  Install: 0.12s.  Post-install: 0.01s.  Total: 3.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libmd-1.0.4-xghhf5su63lyawlbne24cvjnkmzhvrvk
==> Installing openblas-0.3.29-gc3uspn6qdloxznjhttsewpsznkzr4ap [15/91]
==> No binary for openblas-0.3.29-gc3uspn6qdloxznjhttsewpsznkzr4ap found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.29/OpenBLAS-0.3.29.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-gc3uspn6qdloxznjhttsewpsznkzr4ap
  Stage: 7.00s.  Edit: 0.00s.  Build: 3m 45.52s.  Install: 1.55s.  Post-install: 0.10s.  Total: 3m 54.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.29-gc3uspn6qdloxznjhttsewpsznkzr4ap
==> Installing libsigsegv-2.14-qv3twkxfniyjljd35s6hapavp2jrbspf [16/91]
==> No binary for libsigsegv-2.14-qv3twkxfniyjljd35s6hapavp2jrbspf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-qv3twkxfniyjljd35s6hapavp2jrbspf
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 2.57s.  Build: 0.47s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libsigsegv-2.14-qv3twkxfniyjljd35s6hapavp2jrbspf
==> Installing util-macros-1.20.1-4la254r4jmcazsxtjqb3jdsezelahoxu [17/91]
==> No binary for util-macros-1.20.1-4la254r4jmcazsxtjqb3jdsezelahoxu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-4la254r4jmcazsxtjqb3jdsezelahoxu
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 1.18s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-macros-1.20.1-4la254r4jmcazsxtjqb3jdsezelahoxu
==> Installing zlib-1.3.1-mnweqzh675surs6oxeuqkxkr234lawah [18/91]
==> No binary for zlib-1.3.1-mnweqzh675surs6oxeuqkxkr234lawah found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-mnweqzh675surs6oxeuqkxkr234lawah
  Stage: 0.75s.  Edit: 0.27s.  Build: 0.49s.  Install: 0.08s.  Post-install: 0.01s.  Total: 1.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-mnweqzh675surs6oxeuqkxkr234lawah
==> Installing libffi-3.4.6-hjz2iona54dsk5j3bmqzqvctesvwdxi4 [19/91]
==> No binary for libffi-3.4.6-hjz2iona54dsk5j3bmqzqvctesvwdxi4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-hjz2iona54dsk5j3bmqzqvctesvwdxi4
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 2.60s.  Build: 1.02s.  Install: 0.15s.  Post-install: 0.01s.  Total: 4.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libffi-3.4.6-hjz2iona54dsk5j3bmqzqvctesvwdxi4
==> Installing zlib-ng-2.2.3-hohvj5m4nf7bp3deyzx4qhefmc4eljcp [20/91]
==> No binary for zlib-ng-2.2.3-hohvj5m4nf7bp3deyzx4qhefmc4eljcp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-hohvj5m4nf7bp3deyzx4qhefmc4eljcp
  Stage: 1.04s.  Autoreconf: 0.00s.  Configure: 2.38s.  Build: 1.08s.  Install: 0.06s.  Post-install: 0.01s.  Total: 4.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-ng-2.2.3-hohvj5m4nf7bp3deyzx4qhefmc4eljcp
==> Installing diffutils-3.10-umsjoykxgcbfsypk5qzdwvgpmvvddqhr [21/91]
==> No binary for diffutils-3.10-umsjoykxgcbfsypk5qzdwvgpmvvddqhr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-umsjoykxgcbfsypk5qzdwvgpmvvddqhr
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 18.02s.  Build: 1.43s.  Install: 0.34s.  Post-install: 0.02s.  Total: 20.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/diffutils-3.10-umsjoykxgcbfsypk5qzdwvgpmvvddqhr
==> Installing util-linux-uuid-2.40.2-24bc2fica6fqjtvvc7lg5gufmpfucdqo [22/91]
==> No binary for util-linux-uuid-2.40.2-24bc2fica6fqjtvvc7lg5gufmpfucdqo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-24bc2fica6fqjtvvc7lg5gufmpfucdqo
  Stage: 4.77s.  Autoreconf: 0.00s.  Configure: 9.86s.  Build: 0.56s.  Install: 0.27s.  Post-install: 0.03s.  Total: 15.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-linux-uuid-2.40.2-24bc2fica6fqjtvvc7lg5gufmpfucdqo
==> Installing ncurses-6.5-hzjq7u6uxvf22irufsnebpgfi5lmacpc [23/91]
==> No binary for ncurses-6.5-hzjq7u6uxvf22irufsnebpgfi5lmacpc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-hzjq7u6uxvf22irufsnebpgfi5lmacpc
  Stage: 16.22s.  Autoreconf: 0.00s.  Configure: 19.92s.  Build: 14.24s.  Install: 3.70s.  Post-install: 0.35s.  Total: 54.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ncurses-6.5-hzjq7u6uxvf22irufsnebpgfi5lmacpc
==> Installing libbsd-0.12.2-yz4ofrfofjiy54g2d6kiode372vg7hkn [24/91]
==> No binary for libbsd-0.12.2-yz4ofrfofjiy54g2d6kiode372vg7hkn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-yz4ofrfofjiy54g2d6kiode372vg7hkn
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 3.86s.  Build: 1.06s.  Install: 0.18s.  Post-install: 0.04s.  Total: 5.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libbsd-0.12.2-yz4ofrfofjiy54g2d6kiode372vg7hkn
==> Installing libpciaccess-0.17-zdd65z2urubyws66ush4mydagovtoxhr [25/91]
==> No binary for libpciaccess-0.17-zdd65z2urubyws66ush4mydagovtoxhr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-zdd65z2urubyws66ush4mydagovtoxhr
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 2.53s.  Build: 0.71s.  Install: 0.12s.  Post-install: 0.01s.  Total: 3.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libpciaccess-0.17-zdd65z2urubyws66ush4mydagovtoxhr
==> Installing swig-4.1.1-gorntuvembt7qjzhpvned2zadofffnzi [26/91]
==> No binary for swig-4.1.1-gorntuvembt7qjzhpvned2zadofffnzi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-gorntuvembt7qjzhpvned2zadofffnzi
  Stage: 2.38s.  Autoreconf: 0.00s.  Configure: 3.75s.  Build: 3.64s.  Install: 1.81s.  Post-install: 0.11s.  Total: 11.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/swig-4.1.1-gorntuvembt7qjzhpvned2zadofffnzi
==> Installing pigz-2.8-j6twjqoy2y2c66b4v2vta7ldrvlncqd5 [27/91]
==> No binary for pigz-2.8-j6twjqoy2y2c66b4v2vta7ldrvlncqd5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-j6twjqoy2y2c66b4v2vta7ldrvlncqd5
  Stage: 0.42s.  Edit: 0.00s.  Build: 1.28s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pigz-2.8-j6twjqoy2y2c66b4v2vta7ldrvlncqd5
==> Installing libxml2-2.13.5-ypt4dhgvati5go3zcyp2qbtn62dja7e2 [28/91]
==> No binary for libxml2-2.13.5-ypt4dhgvati5go3zcyp2qbtn62dja7e2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-ypt4dhgvati5go3zcyp2qbtn62dja7e2/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-ypt4dhgvati5go3zcyp2qbtn62dja7e2/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-ypt4dhgvati5go3zcyp2qbtn62dja7e2
  Stage: 1.97s.  Autoreconf: 0.00s.  Configure: 2.27s.  Build: 5.52s.  Install: 0.18s.  Post-install: 0.03s.  Total: 10.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxml2-2.13.5-ypt4dhgvati5go3zcyp2qbtn62dja7e2
==> Installing bzip2-1.0.8-awmb4enuju4hyltpcv5b5ntugfzwroz2 [29/91]
==> No binary for bzip2-1.0.8-awmb4enuju4hyltpcv5b5ntugfzwroz2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-awmb4enuju4hyltpcv5b5ntugfzwroz2
  Stage: 0.52s.  Install: 1.76s.  Post-install: 0.01s.  Total: 2.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bzip2-1.0.8-awmb4enuju4hyltpcv5b5ntugfzwroz2
==> Installing nghttp2-1.64.0-6hz6b2cg7r2p54u3goybo7exmiefyxlt [30/91]
==> No binary for nghttp2-1.64.0-6hz6b2cg7r2p54u3goybo7exmiefyxlt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-6hz6b2cg7r2p54u3goybo7exmiefyxlt
  Stage: 16.19s.  Autoreconf: 0.00s.  Configure: 5.97s.  Build: 2.62s.  Install: 0.18s.  Post-install: 0.01s.  Total: 25.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nghttp2-1.64.0-6hz6b2cg7r2p54u3goybo7exmiefyxlt
==> Installing m4-1.4.19-peoatppcqczovdqelzrxvmrr37mi4rqu [31/91]
==> No binary for m4-1.4.19-peoatppcqczovdqelzrxvmrr37mi4rqu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-peoatppcqczovdqelzrxvmrr37mi4rqu
  Stage: 1.10s.  Autoreconf: 0.00s.  Configure: 21.90s.  Build: 3.25s.  Install: 0.40s.  Post-install: 0.02s.  Total: 26.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/m4-1.4.19-peoatppcqczovdqelzrxvmrr37mi4rqu
==> Installing libedit-3.1-20240808-pokoslinrbljehmaeafnqwgbuywzn75z [32/91]
==> No binary for libedit-3.1-20240808-pokoslinrbljehmaeafnqwgbuywzn75z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-pokoslinrbljehmaeafnqwgbuywzn75z
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 3.18s.  Build: 1.71s.  Install: 0.14s.  Post-install: 0.01s.  Total: 5.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libedit-3.1-20240808-pokoslinrbljehmaeafnqwgbuywzn75z
==> Installing readline-8.2-5vnfbljxzuy6f4wluyemtmgmrwnrpi4x [33/91]
==> No binary for readline-8.2-5vnfbljxzuy6f4wluyemtmgmrwnrpi4x found: installing from source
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
==> readline: Successfully installed readline-8.2-5vnfbljxzuy6f4wluyemtmgmrwnrpi4x
  Stage: 4.80s.  Autoreconf: 0.00s.  Configure: 3.43s.  Build: 1.19s.  Install: 0.09s.  Post-install: 0.02s.  Total: 9.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/readline-8.2-5vnfbljxzuy6f4wluyemtmgmrwnrpi4x
==> Installing expat-2.6.4-byjoxqke4ipgmecee3gg3uqto3axmq3q [34/91]
==> No binary for expat-2.6.4-byjoxqke4ipgmecee3gg3uqto3axmq3q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-byjoxqke4ipgmecee3gg3uqto3axmq3q
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 2.85s.  Build: 3.62s.  Install: 0.16s.  Post-install: 0.01s.  Total: 7.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/expat-2.6.4-byjoxqke4ipgmecee3gg3uqto3axmq3q
==> Installing hwloc-2.11.1-a25w7wkxfshihuh6icqsqxqedom3rdln [35/91]
==> No binary for hwloc-2.11.1-a25w7wkxfshihuh6icqsqxqedom3rdln found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-a25w7wkxfshihuh6icqsqxqedom3rdln
  Stage: 1.75s.  Autoreconf: 0.00s.  Configure: 7.32s.  Build: 5.85s.  Install: 0.44s.  Post-install: 0.08s.  Total: 15.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-a25w7wkxfshihuh6icqsqxqedom3rdln
==> Installing tar-1.35-ykc4zwuanznq7rk4dzqw2lqyaokpf4ii [36/91]
==> No binary for tar-1.35-ykc4zwuanznq7rk4dzqw2lqyaokpf4ii found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-ykc4zwuanznq7rk4dzqw2lqyaokpf4ii
  Stage: 1.58s.  Autoreconf: 0.00s.  Configure: 21.37s.  Build: 2.30s.  Install: 0.28s.  Post-install: 0.06s.  Total: 25.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tar-1.35-ykc4zwuanznq7rk4dzqw2lqyaokpf4ii
==> Installing bison-3.8.2-2bl45a2ovvgukn6l6umg5j3gloyxpilb [37/91]
==> No binary for bison-3.8.2-2bl45a2ovvgukn6l6umg5j3gloyxpilb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-2bl45a2ovvgukn6l6umg5j3gloyxpilb
  Stage: 1.66s.  Autoreconf: 0.00s.  Configure: 17.00s.  Build: 1.66s.  Install: 0.60s.  Post-install: 0.05s.  Total: 21.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bison-3.8.2-2bl45a2ovvgukn6l6umg5j3gloyxpilb
==> Installing sqlite-3.46.0-pty2wtwnh4mhboadry7vmflkon3wn6wv [38/91]
==> No binary for sqlite-3.46.0-pty2wtwnh4mhboadry7vmflkon3wn6wv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-pty2wtwnh4mhboadry7vmflkon3wn6wv
  Stage: 1.39s.  Autoreconf: 0.00s.  Configure: 2.04s.  Build: 1m 5.99s.  Install: 0.13s.  Post-install: 0.04s.  Total: 1m 9.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/sqlite-3.46.0-pty2wtwnh4mhboadry7vmflkon3wn6wv
==> Installing gdbm-1.23-balma6cudnx7upi33g4jw5mhhamqiml3 [39/91]
==> No binary for gdbm-1.23-balma6cudnx7upi33g4jw5mhhamqiml3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-balma6cudnx7upi33g4jw5mhhamqiml3
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 2.69s.  Build: 1.65s.  Install: 0.37s.  Post-install: 0.02s.  Total: 5.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gdbm-1.23-balma6cudnx7upi33g4jw5mhhamqiml3
==> Installing gettext-0.23.1-35ltbjwbh2adoqj6fisoqihd6zz7csv6 [40/91]
==> No binary for gettext-0.23.1-35ltbjwbh2adoqj6fisoqihd6zz7csv6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-35ltbjwbh2adoqj6fisoqihd6zz7csv6
  Stage: 3.57s.  Autoreconf: 0.00s.  Configure: 1m 19.13s.  Build: 1m 15.31s.  Install: 7.62s.  Post-install: 0.30s.  Total: 2m 45.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gettext-0.23.1-35ltbjwbh2adoqj6fisoqihd6zz7csv6
==> Installing perl-5.40.0-n32xiprrjpcmllzm3fo7rmv44rqzfvsc [41/91]
==> No binary for perl-5.40.0-n32xiprrjpcmllzm3fo7rmv44rqzfvsc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-n32xiprrjpcmllzm3fo7rmv44rqzfvsc/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-n32xiprrjpcmllzm3fo7rmv44rqzfvsc/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-n32xiprrjpcmllzm3fo7rmv44rqzfvsc
  Stage: 5.47s.  Configure: 34.09s.  Build: 25.88s.  Install: 15.35s.  Post-install: 0.43s.  Total: 1m 21.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/perl-5.40.0-n32xiprrjpcmllzm3fo7rmv44rqzfvsc
==> Installing findutils-4.10.0-evyocc22bhalygucc5ghcxjt5mkkp2r2 [42/91]
==> No binary for findutils-4.10.0-evyocc22bhalygucc5ghcxjt5mkkp2r2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-evyocc22bhalygucc5ghcxjt5mkkp2r2
  Stage: 1.50s.  Autoreconf: 0.00s.  Configure: 26.01s.  Build: 2.78s.  Install: 0.76s.  Post-install: 0.03s.  Total: 31.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/findutils-4.10.0-evyocc22bhalygucc5ghcxjt5mkkp2r2
==> Installing openssl-3.4.0-5sytgcmgz5sf6c5owouttpr4hq6jp3jl [43/91]
==> No binary for openssl-3.4.0-5sytgcmgz5sf6c5owouttpr4hq6jp3jl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-5sytgcmgz5sf6c5owouttpr4hq6jp3jl
  Stage: 4.41s.  Install: 33.96s.  Post-install: 0.05s.  Total: 38.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssl-3.4.0-5sytgcmgz5sf6c5owouttpr4hq6jp3jl
==> Installing autoconf-2.72-5jrmmlvpj74yqshahbvk5nyc6orq5n2b [44/91]
==> No binary for autoconf-2.72-5jrmmlvpj74yqshahbvk5nyc6orq5n2b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-5jrmmlvpj74yqshahbvk5nyc6orq5n2b
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.13s.  Install: 0.06s.  Post-install: 0.02s.  Total: 2.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/autoconf-2.72-5jrmmlvpj74yqshahbvk5nyc6orq5n2b
==> Installing libxcrypt-4.4.35-hnppug6hmnby3krdglnq2aj7fhxiiisg [45/91]
==> No binary for libxcrypt-4.4.35-hnppug6hmnby3krdglnq2aj7fhxiiisg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-hnppug6hmnby3krdglnq2aj7fhxiiisg
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 3.02s.  Build: 1.63s.  Install: 0.13s.  Post-install: 0.01s.  Total: 5.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxcrypt-4.4.35-hnppug6hmnby3krdglnq2aj7fhxiiisg
==> Installing libtool-2.4.7-tlceowobqzh45byntzfkffhmsu75aiad [46/91]
==> No binary for libtool-2.4.7-tlceowobqzh45byntzfkffhmsu75aiad found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-tlceowobqzh45byntzfkffhmsu75aiad
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 3.54s.  Build: 0.98s.  Install: 0.21s.  Post-install: 0.02s.  Total: 5.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libtool-2.4.7-tlceowobqzh45byntzfkffhmsu75aiad
==> Installing krb5-1.21.3-2k45zo5m47nc643r7baywz6yogzxuzx2 [47/91]
==> No binary for krb5-1.21.3-2k45zo5m47nc643r7baywz6yogzxuzx2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-2k45zo5m47nc643r7baywz6yogzxuzx2
  Stage: 2.44s.  Autoreconf: 0.00s.  Configure: 8.07s.  Build: 10.69s.  Install: 0.59s.  Post-install: 0.05s.  Total: 21.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/krb5-1.21.3-2k45zo5m47nc643r7baywz6yogzxuzx2
==> Installing curl-8.11.1-5wb6zr6wwz3kaewism3tglhq63zpxcgn [48/91]
==> No binary for curl-8.11.1-5wb6zr6wwz3kaewism3tglhq63zpxcgn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-5wb6zr6wwz3kaewism3tglhq63zpxcgn
  Stage: 1.57s.  Autoreconf: 0.00s.  Configure: 11.25s.  Build: 5.28s.  Install: 0.36s.  Post-install: 0.02s.  Total: 18.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/curl-8.11.1-5wb6zr6wwz3kaewism3tglhq63zpxcgn
==> Installing libevent-2.1.12-jy2rbtl3hu7hmydaux2anrnav55lvptb [49/91]
==> No binary for libevent-2.1.12-jy2rbtl3hu7hmydaux2anrnav55lvptb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-jy2rbtl3hu7hmydaux2anrnav55lvptb
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 6.31s.  Build: 3.25s.  Install: 0.32s.  Post-install: 0.03s.  Total: 10.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libevent-2.1.12-jy2rbtl3hu7hmydaux2anrnav55lvptb
==> Installing automake-1.16.5-ht2jur2pqoiauurhc4yrgxyvcbgasbd4 [50/91]
==> No binary for automake-1.16.5-ht2jur2pqoiauurhc4yrgxyvcbgasbd4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-ht2jur2pqoiauurhc4yrgxyvcbgasbd4
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 1.25s.  Build: 0.22s.  Install: 0.09s.  Post-install: 0.03s.  Total: 2.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/automake-1.16.5-ht2jur2pqoiauurhc4yrgxyvcbgasbd4
==> Installing python-3.11.7-ega7656j7eqflpttr324pajfmlizgsj5 [51/91]
==> No binary for python-3.11.7-ega7656j7eqflpttr324pajfmlizgsj5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-ega7656j7eqflpttr324pajfmlizgsj5
  Stage: 5.92s.  Configure: 19.96s.  Build: 19.58s.  Install: 4.59s.  Post-install: 1.19s.  Total: 51.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/python-3.11.7-ega7656j7eqflpttr324pajfmlizgsj5
==> Installing openssh-9.9p1-le36dezv6tnctigsgunqebs6n3t4vyux [52/91]
==> No binary for openssh-9.9p1-le36dezv6tnctigsgunqebs6n3t4vyux found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-le36dezv6tnctigsgunqebs6n3t4vyux
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 21.68s.  Build: 3.30s.  Install: 0.16s.  Post-install: 0.03s.  Total: 26.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssh-9.9p1-le36dezv6tnctigsgunqebs6n3t4vyux
==> Installing cmake-3.31.4-ofgj57d4ust3kviwak3ribpmuz6g4uak [53/91]
==> No binary for cmake-3.31.4-ofgj57d4ust3kviwak3ribpmuz6g4uak found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.31.4/cmake-3.31.4.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.4-ofgj57d4ust3kviwak3ribpmuz6g4uak
  Stage: 3.90s.  Bootstrap: 42.41s.  Build: 1m 51.69s.  Install: 2.21s.  Post-install: 1.89s.  Total: 2m 42.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cmake-3.31.4-ofgj57d4ust3kviwak3ribpmuz6g4uak
==> Installing pmix-5.0.5-55obusn35nw3urqhbkowkbc4wi3j6xfm [54/91]
==> No binary for pmix-5.0.5-55obusn35nw3urqhbkowkbc4wi3j6xfm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-55obusn35nw3urqhbkowkbc4wi3j6xfm
  Stage: 3.30s.  Autoreconf: 0.00s.  Configure: 12.29s.  Build: 42.28s.  Install: 1.79s.  Post-install: 0.09s.  Total: 59.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pmix-5.0.5-55obusn35nw3urqhbkowkbc4wi3j6xfm
==> Installing numactl-2.0.18-mpos7cuvcsi4q6y4v564g4vc2ctlpyfd [55/91]
==> No binary for numactl-2.0.18-mpos7cuvcsi4q6y4v564g4vc2ctlpyfd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-mpos7cuvcsi4q6y4v564g4vc2ctlpyfd
  Stage: 0.48s.  Autoreconf: 3.16s.  Configure: 1.46s.  Build: 1.32s.  Install: 0.17s.  Post-install: 0.02s.  Total: 6.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numactl-2.0.18-mpos7cuvcsi4q6y4v564g4vc2ctlpyfd
==> Installing re2c-3.1-6c2h3ztxwuden26pmvv2wxvx5jjtr2wt [56/91]
==> No binary for re2c-3.1-6c2h3ztxwuden26pmvv2wxvx5jjtr2wt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-6c2h3ztxwuden26pmvv2wxvx5jjtr2wt
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 2.38s.  Build: 15.15s.  Install: 0.21s.  Post-install: 0.10s.  Total: 18.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/re2c-3.1-6c2h3ztxwuden26pmvv2wxvx5jjtr2wt
==> Installing python-venv-1.0-ekxs23erbzbsrd6brwenga7gpdjatxid [57/91]
==> No binary for python-venv-1.0-ekxs23erbzbsrd6brwenga7gpdjatxid found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-ekxs23erbzbsrd6brwenga7gpdjatxid
  Stage: 0.00s.  Install: 0.04s.  Post-install: 0.02s.  Total: 0.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/python-venv-1.0-ekxs23erbzbsrd6brwenga7gpdjatxid
==> Installing esp-121Lin-kzk7346i3jcskjfku2bzbawydkexuhe7 [58/91]
==> No binary for esp-121Lin-kzk7346i3jcskjfku2bzbawydkexuhe7 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-kzk7346i3jcskjfku2bzbawydkexuhe7
  Stage: 1m 19.40s.  Install: 0.33s.  Post-install: 0.86s.  Total: 1m 20.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/esp-121Lin-kzk7346i3jcskjfku2bzbawydkexuhe7
==> Installing snappy-1.2.1-psmssrdv4pgo7yzkluvdz2yjpx5u2533 [59/91]
==> No binary for snappy-1.2.1-psmssrdv4pgo7yzkluvdz2yjpx5u2533 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-psmssrdv4pgo7yzkluvdz2yjpx5u2533
  Stage: 0.60s.  Cmake: 1.78s.  Build: 1.39s.  Install: 0.03s.  Post-install: 0.02s.  Total: 3.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/snappy-1.2.1-psmssrdv4pgo7yzkluvdz2yjpx5u2533
==> Installing googletest-1.15.2-glf4xu4ju2grfwvcwteb24dj25nkuxii [60/91]
==> No binary for googletest-1.15.2-glf4xu4ju2grfwvcwteb24dj25nkuxii found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-glf4xu4ju2grfwvcwteb24dj25nkuxii
  Stage: 0.70s.  Cmake: 0.29s.  Build: 12.06s.  Install: 0.05s.  Post-install: 0.03s.  Total: 13.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/googletest-1.15.2-glf4xu4ju2grfwvcwteb24dj25nkuxii
==> Installing netlib-lapack-3.12.0-ettrqck4u3gwi6i7igv2ve2xjwpgdow7 [61/91]
==> No binary for netlib-lapack-3.12.0-ettrqck4u3gwi6i7igv2ve2xjwpgdow7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eac9570f8e0ad6f30ce4b963f4f033f0f643e7c3912fc9ee6cd99120675ad48b.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.12.0-ettrqck4u3gwi6i7igv2ve2xjwpgdow7
  Stage: 2.30s.  Cmake: 2.61s.  Build: 35.20s.  Install: 0.70s.  Post-install: 0.05s.  Total: 40.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netlib-lapack-3.12.0-ettrqck4u3gwi6i7igv2ve2xjwpgdow7
==> Installing jsoncpp-1.9.6-6gapklbdrg4hujcyy5o7cowcvaff2hqw [62/91]
==> No binary for jsoncpp-1.9.6-6gapklbdrg4hujcyy5o7cowcvaff2hqw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-6gapklbdrg4hujcyy5o7cowcvaff2hqw
  Stage: 0.53s.  Cmake: 0.57s.  Build: 2.59s.  Install: 0.04s.  Post-install: 0.03s.  Total: 3.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/jsoncpp-1.9.6-6gapklbdrg4hujcyy5o7cowcvaff2hqw
==> Installing arborx-v1.1-p3e4uc22rxcq4exx7d5nv3af7l22ky4t [63/91]
==> No binary for arborx-v1.1-p3e4uc22rxcq4exx7d5nv3af7l22ky4t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-p3e4uc22rxcq4exx7d5nv3af7l22ky4t
  Stage: 0.64s.  Cmake: 0.14s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/arborx-v1.1-p3e4uc22rxcq4exx7d5nv3af7l22ky4t
==> Installing libaec-1.0.6-5vvkhdshfc2sriuow6xg6goil2aju4rn [64/91]
==> No binary for libaec-1.0.6-5vvkhdshfc2sriuow6xg6goil2aju4rn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-5vvkhdshfc2sriuow6xg6goil2aju4rn
  Stage: 1.03s.  Cmake: 0.28s.  Build: 0.64s.  Install: 0.04s.  Post-install: 0.02s.  Total: 2.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libaec-1.0.6-5vvkhdshfc2sriuow6xg6goil2aju4rn
==> Installing metis-5.1.0-qcjy7ysaekwp2nirs47bygp63bb2z5qp [65/91]
==> No binary for metis-5.1.0-qcjy7ysaekwp2nirs47bygp63bb2z5qp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-qcjy7ysaekwp2nirs47bygp63bb2z5qp
  Stage: 1.56s.  Cmake: 0.38s.  Build: 1.61s.  Install: 0.07s.  Post-install: 0.02s.  Total: 3.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-qcjy7ysaekwp2nirs47bygp63bb2z5qp
==> Installing openmpi-5.0.6-4ajmq7u2sk4fl4pulklhifegzmj7e7aa [66/91]
==> No binary for openmpi-5.0.6-4ajmq7u2sk4fl4pulklhifegzmj7e7aa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-4ajmq7u2sk4fl4pulklhifegzmj7e7aa
  Stage: 10.38s.  Autoreconf: 0.00s.  Configure: 52.36s.  Build: 1m 38.64s.  Install: 9.56s.  Post-install: 0.40s.  Total: 2m 51.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openmpi-5.0.6-4ajmq7u2sk4fl4pulklhifegzmj7e7aa
==> Installing ninja-1.12.1-6isjvqkuwt4dodm4qp4ocz3ea2qy7vya [67/91]
==> No binary for ninja-1.12.1-6isjvqkuwt4dodm4qp4ocz3ea2qy7vya found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-6isjvqkuwt4dodm4qp4ocz3ea2qy7vya/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-6isjvqkuwt4dodm4qp4ocz3ea2qy7vya/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-6isjvqkuwt4dodm4qp4ocz3ea2qy7vya
  Stage: 1.45s.  Configure: 17.85s.  Install: 0.01s.  Post-install: 0.03s.  Total: 19.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ninja-1.12.1-6isjvqkuwt4dodm4qp4ocz3ea2qy7vya
==> Installing py-pip-24.3.1-clolg444hnfzza7oh3bg7la5jtd3zwio [68/91]
==> No binary for py-pip-24.3.1-clolg444hnfzza7oh3bg7la5jtd3zwio found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-clolg444hnfzza7oh3bg7la5jtd3zwio
  Stage: 0.87s.  Install: 1.67s.  Post-install: 0.13s.  Total: 2.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-pip-24.3.1-clolg444hnfzza7oh3bg7la5jtd3zwio
==> Installing c-blosc-1.21.5-xl2x7n6bwmoz6byxsrtk3xvy6224gntv [69/91]
==> No binary for c-blosc-1.21.5-xl2x7n6bwmoz6byxsrtk3xvy6224gntv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-xl2x7n6bwmoz6byxsrtk3xvy6224gntv
  Stage: 1.03s.  Cmake: 0.21s.  Build: 0.76s.  Install: 0.04s.  Post-install: 0.02s.  Total: 2.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/c-blosc-1.21.5-xl2x7n6bwmoz6byxsrtk3xvy6224gntv
==> Installing Tpmumps-3.0.4-3ahynlb4aavtoxwibe4yk2shoyvfhnwg [70/91]
==> No binary for Tpmumps-3.0.4-3ahynlb4aavtoxwibe4yk2shoyvfhnwg found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-3ahynlb4aavtoxwibe4yk2shoyvfhnwg
  Stage: 1.21s.  Autoreconf: 1.69s.  Configure: 2.23s.  Build: 12.56s.  Install: 0.08s.  Post-install: 0.02s.  Total: 17.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/Tpmumps-3.0.4-3ahynlb4aavtoxwibe4yk2shoyvfhnwg
==> Installing parallel-netcdf-1.14.0-bdzxuaklkcdcbtsdqzdd5pb6i7plo2tf [71/91]
==> No binary for parallel-netcdf-1.14.0-bdzxuaklkcdcbtsdqzdd5pb6i7plo2tf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-bdzxuaklkcdcbtsdqzdd5pb6i7plo2tf
  Stage: 1.09s.  Autoreconf: 0.00s.  Configure: 10.25s.  Build: 33.23s.  Install: 0.49s.  Post-install: 0.05s.  Total: 45.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-bdzxuaklkcdcbtsdqzdd5pb6i7plo2tf
==> Installing hdf5-1.12.2-tlmbfnp7mxgwpfcqvu2vsxmki2ynnusi [72/91]
==> No binary for hdf5-1.12.2-tlmbfnp7mxgwpfcqvu2vsxmki2ynnusi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-tlmbfnp7mxgwpfcqvu2vsxmki2ynnusi
  Stage: 3.25s.  Cmake: 9.40s.  Build: 26.70s.  Install: 0.51s.  Post-install: 0.38s.  Total: 40.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hdf5-1.12.2-tlmbfnp7mxgwpfcqvu2vsxmki2ynnusi
==> Installing parmetis-4.0.3-juzpaadws73o5reqnjtz4olvgqgzd473 [73/91]
==> No binary for parmetis-4.0.3-juzpaadws73o5reqnjtz4olvgqgzd473 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-juzpaadws73o5reqnjtz4olvgqgzd473
  Stage: 1.74s.  Cmake: 0.27s.  Build: 1.28s.  Install: 0.05s.  Post-install: 0.03s.  Total: 3.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parmetis-4.0.3-juzpaadws73o5reqnjtz4olvgqgzd473
==> Installing py-wheel-0.41.2-fny7hklyrwyzff2hl562xl7lxumex3sd [74/91]
==> No binary for py-wheel-0.41.2-fny7hklyrwyzff2hl562xl7lxumex3sd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-fny7hklyrwyzff2hl562xl7lxumex3sd
  Stage: 0.29s.  Install: 0.33s.  Post-install: 0.03s.  Total: 0.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-wheel-0.41.2-fny7hklyrwyzff2hl562xl7lxumex3sd
==> Installing py-setuptools-75.8.0-gd2gnuvtmt53mbn72ysssuqehsbb3gku [75/91]
==> No binary for py-setuptools-75.8.0-gd2gnuvtmt53mbn72ysssuqehsbb3gku found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-75.8.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-75.8.0-gd2gnuvtmt53mbn72ysssuqehsbb3gku
  Stage: 1.18s.  Install: 0.83s.  Post-install: 0.14s.  Total: 2.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-setuptools-75.8.0-gd2gnuvtmt53mbn72ysssuqehsbb3gku
==> Installing ipopt-3.14.5-jxqayp6o64ek66bv6lbwi77cq5pij4b4 [76/91]
==> No binary for ipopt-3.14.5-jxqayp6o64ek66bv6lbwi77cq5pij4b4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-jxqayp6o64ek66bv6lbwi77cq5pij4b4
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 4.31s.  Build: 1m 32.69s.  Install: 0.46s.  Post-install: 0.03s.  Total: 1m 38.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ipopt-3.14.5-jxqayp6o64ek66bv6lbwi77cq5pij4b4
==> Installing matio-1.5.26-wjakgfy5yfkbx7gvrolhzt44webq2ky4 [77/91]
==> No binary for matio-1.5.26-wjakgfy5yfkbx7gvrolhzt44webq2ky4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-wjakgfy5yfkbx7gvrolhzt44webq2ky4
  Stage: 2.62s.  Autoreconf: 0.00s.  Configure: 3.74s.  Build: 16.98s.  Install: 0.12s.  Post-install: 0.04s.  Total: 23.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/matio-1.5.26-wjakgfy5yfkbx7gvrolhzt44webq2ky4
==> Installing netcdf-c-4.9.2-sblizd4zzhwk67eswccmmi5kt43zjpml [78/91]
==> No binary for netcdf-c-4.9.2-sblizd4zzhwk67eswccmmi5kt43zjpml found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-sblizd4zzhwk67eswccmmi5kt43zjpml
  Stage: 4.68s.  Autoreconf: 0.00s.  Configure: 9.14s.  Build: 12.13s.  Install: 0.60s.  Post-install: 0.04s.  Total: 26.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-sblizd4zzhwk67eswccmmi5kt43zjpml
==> Installing cgns-4.4.0-vqauaqqw5aoqxdfqonmifdeanidvtxsr [79/91]
==> No binary for cgns-4.4.0-vqauaqqw5aoqxdfqonmifdeanidvtxsr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-vqauaqqw5aoqxdfqonmifdeanidvtxsr
  Stage: 1.07s.  Cmake: 0.88s.  Build: 26.68s.  Install: 0.09s.  Post-install: 0.04s.  Total: 28.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.4.0-vqauaqqw5aoqxdfqonmifdeanidvtxsr
==> Installing py-flit-core-3.9.0-k7swl5p7ecar66bympquqzxnhbhw2jt5 [80/91]
==> No binary for py-flit-core-3.9.0-k7swl5p7ecar66bympquqzxnhbhw2jt5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-k7swl5p7ecar66bympquqzxnhbhw2jt5
  Stage: 0.52s.  Install: 0.48s.  Post-install: 0.04s.  Total: 1.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-flit-core-3.9.0-k7swl5p7ecar66bympquqzxnhbhw2jt5
==> Installing py-cython-3.0.11-3k4gm7dbsqhhnoq4hr4itwugqjafck25 [81/91]
==> No binary for py-cython-3.0.11-3k4gm7dbsqhhnoq4hr4itwugqjafck25 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-3k4gm7dbsqhhnoq4hr4itwugqjafck25
  Stage: 0.99s.  Install: 2m 46.94s.  Post-install: 0.12s.  Total: 2m 48.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-cython-3.0.11-3k4gm7dbsqhhnoq4hr4itwugqjafck25
==> Installing meson-1.5.1-uawtrsb5rw757eectukic4cv5yewo57o [82/91]
==> No binary for meson-1.5.1-uawtrsb5rw757eectukic4cv5yewo57o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-uawtrsb5rw757eectukic4cv5yewo57o
  Stage: 1.60s.  Install: 1.42s.  Post-install: 0.09s.  Total: 3.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/meson-1.5.1-uawtrsb5rw757eectukic4cv5yewo57o
==> Installing trilinos-15.0.0-3rha62e2gyninhkg2tz4sgftr37dsq42 [83/91]
==> No binary for trilinos-15.0.0-3rha62e2gyninhkg2tz4sgftr37dsq42 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-3rha62e2gyninhkg2tz4sgftr37dsq42
  Stage: 38.59s.  Cmake: 10.09s.  Build: 13m 27.85s.  Install: 3.39s.  Post-install: 3.00s.  Total: 14m 23.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-3rha62e2gyninhkg2tz4sgftr37dsq42
==> Installing py-packaging-24.2-fkt4ft5pazzrpcza3naylaphjryewjkq [84/91]
==> No binary for py-packaging-24.2-fkt4ft5pazzrpcza3naylaphjryewjkq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-fkt4ft5pazzrpcza3naylaphjryewjkq
  Stage: 0.55s.  Install: 0.49s.  Post-install: 0.02s.  Total: 1.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-packaging-24.2-fkt4ft5pazzrpcza3naylaphjryewjkq
==> Installing py-pyproject-metadata-0.7.1-gvqz7nwzas73csyucprv3uiavsjrvjha [85/91]
==> No binary for py-pyproject-metadata-0.7.1-gvqz7nwzas73csyucprv3uiavsjrvjha found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-gvqz7nwzas73csyucprv3uiavsjrvjha
  Stage: 0.34s.  Install: 0.60s.  Post-install: 0.02s.  Total: 1.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-pyproject-metadata-0.7.1-gvqz7nwzas73csyucprv3uiavsjrvjha
==> Installing py-meson-python-0.16.0-cpxv7lwqnpelzothpglfcuyye24ezw2n [86/91]
==> No binary for py-meson-python-0.16.0-cpxv7lwqnpelzothpglfcuyye24ezw2n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-cpxv7lwqnpelzothpglfcuyye24ezw2n
  Stage: 0.50s.  Install: 0.90s.  Post-install: 0.02s.  Total: 1.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-meson-python-0.16.0-cpxv7lwqnpelzothpglfcuyye24ezw2n
==> Installing py-numpy-2.2.0-kmwjhr5sy6qev34pkopy4p66iznafdgf [87/91]
==> No binary for py-numpy-2.2.0-kmwjhr5sy6qev34pkopy4p66iznafdgf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/14/140dd80ff8981a583a60980be1a655068f8adebf7a45a06a6858c873fcdcd4a0.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.0-kmwjhr5sy6qev34pkopy4p66iznafdgf
  Stage: 4.74s.  Install: 49.02s.  Post-install: 0.25s.  Total: 54.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-numpy-2.2.0-kmwjhr5sy6qev34pkopy4p66iznafdgf
==> Installing nlopt-2.9.1-6tmdgqi3q3ee6tkuzcxhk7j3hlrhweoi [88/91]
==> No binary for nlopt-2.9.1-6tmdgqi3q3ee6tkuzcxhk7j3hlrhweoi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-6tmdgqi3q3ee6tkuzcxhk7j3hlrhweoi
  Stage: 0.91s.  Cmake: 1.48s.  Build: 5.89s.  Install: 0.05s.  Post-install: 0.03s.  Total: 8.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nlopt-2.9.1-6tmdgqi3q3ee6tkuzcxhk7j3hlrhweoi
==> Installing platoengine-develop-z4yw3qwuhs5kaumh5sv3xiadjtkq4mdm [89/91]
==> No binary for platoengine-develop-z4yw3qwuhs5kaumh5sv3xiadjtkq4mdm found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoengine-develop-z4yw3qwuhs5kaumh5sv3xiadjtkq4mdm/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-z4yw3qwuhs5kaumh5sv3xiadjtkq4mdm
  Stage: 0.00s.  Cmake: 1.95s.  Build: 2m 13.82s.  Install: 0.75s.  Post-install: 1.00s.  Total: 2m 17.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoengine-develop-z4yw3qwuhs5kaumh5sv3xiadjtkq4mdm
==> Installing platoanalyze-develop-72r3frjso4zlvedy3nj3gbbdhblwkhri [90/91]
==> No binary for platoanalyze-develop-72r3frjso4zlvedy3nj3gbbdhblwkhri found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoanalyze-develop-72r3frjso4zlvedy3nj3gbbdhblwkhri/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-72r3frjso4zlvedy3nj3gbbdhblwkhri
  Stage: 0.00s.  Cmake: 1.85s.  Build: 14m 38.18s.  Install: 2.17s.  Post-install: 3.44s.  Total: 14m 45.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoanalyze-develop-72r3frjso4zlvedy3nj3gbbdhblwkhri
==> Installing morphormtests-main-g7l4u7os4aw25xdtfhfkdyyfadm2y5wj [91/91]
==> No binary for morphormtests-main-g7l4u7os4aw25xdtfhfkdyyfadm2y5wj found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/morphormtests-main-g7l4u7os4aw25xdtfhfkdyyfadm2y5wj/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-g7l4u7os4aw25xdtfhfkdyyfadm2y5wj
  Stage: 0.00s.  Cmake: 0.70s.  Build: 0.01s.  Install: 0.02s.  Post-install: 0.05s.  Total: 0.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/morphormtests-main-g7l4u7os4aw25xdtfhfkdyyfadm2y5wj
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
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.03 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.59 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.05 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   12.04 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  12.04 sec*proc (1 test)
small    =   0.68 sec*proc (4 tests)

Total Test time (real) =  12.72 sec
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
 2/88 Test  #2: runPlatoMainUnitTester ................................   Passed   12.18 sec
      Start  3: runPlatoOperationsUnitTester
 3/88 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.05 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/88 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.01 sec
      Start  5: runPlatoToolsUnitTester
 5/88 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.03 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/88 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed   16.44 sec
      Start  7: Analyze_MassProp3D_MMA
 7/88 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  149.48 sec
      Start  8: Analyze_CompMin2D_OC
 8/88 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.94 sec
      Start  9: Analyze_PruneRefine_2D
 9/88 Test  #9: Analyze_PruneRefine_2D ................................   Passed    7.65 sec
      Start 10: Analyze_PruneRefine_3D
10/88 Test #10: Analyze_PruneRefine_3D ................................   Passed   73.63 sec
      Start 11: Analyze_LocalConstraint_3D
11/88 Test #11: Analyze_LocalConstraint_3D ............................   Passed   13.16 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/88 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   39.37 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/88 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.91 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/88 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   50.20 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/88 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  214.32 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/88 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.27 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/88 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  518.55 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/88 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  128.06 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/88 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  127.96 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/88 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   18.19 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/88 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  345.46 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/88 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  160.13 sec
      Start 23: Analyze_NLMech2D_MMA
23/88 Test #23: Analyze_NLMech2D_MMA ..................................   Passed  101.83 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/88 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   37.93 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/88 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  139.89 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/88 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    7.01 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/88 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   88.77 sec
      Start 28: Analyze_MultiScenario
28/88 Test #28: Analyze_MultiScenario .................................   Passed  163.85 sec
      Start 29: Analyze_Mech2D_Inverse_MMA
29/88 Test #29: Analyze_Mech2D_Inverse_MMA ............................   Passed    5.31 sec
      Start 30: Analyze_NLThermoMech2D_MMA
30/88 Test #30: Analyze_NLThermoMech2D_MMA ............................   Passed  102.76 sec
      Start 31: Analyze_Thermal_Radiation_MMA
31/88 Test #31: Analyze_Thermal_Radiation_MMA .........................   Passed   40.81 sec
      Start 32: Analyze_ParallelESP_MMA
32/88 Test #32: Analyze_ParallelESP_MMA ...............................***Failed    0.29 sec
      Start 33: Elastic_Tet4_timing
33/88 Test #33: Elastic_Tet4_timing ...................................   Passed    0.00 sec
      Start 34: Elastic_Tet4_regression
34/88 Test #34: Elastic_Tet4_regression ...............................   Passed   49.80 sec
      Start 35: Elastic_Tet4_regression_parallel
35/88 Test #35: Elastic_Tet4_regression_parallel ......................   Passed   14.67 sec
      Start 36: Elastic_Tri3_timing
36/88 Test #36: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 37: Elastic_Tri3_regression
37/88 Test #37: Elastic_Tri3_regression ...............................   Passed    0.18 sec
      Start 38: Elastic_Tri3_regression_parallel
38/88 Test #38: Elastic_Tri3_regression_parallel ......................   Passed    0.30 sec
      Start 39: JouleHeating_Tet4_timing
39/88 Test #39: JouleHeating_Tet4_timing ..............................   Passed    0.00 sec
      Start 40: JouleHeating_Tet4_regression
40/88 Test #40: JouleHeating_Tet4_regression ..........................   Passed    0.28 sec
      Start 41: Electrostatics_Tet4_timing
41/88 Test #41: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 42: Electrostatics_Tet4_regression
42/88 Test #42: Electrostatics_Tet4_regression ........................   Passed    0.24 sec
      Start 43: Electrostatics_Tet4_regression_parallel
43/88 Test #43: Electrostatics_Tet4_regression_parallel ...............   Passed    0.36 sec
      Start 44: ThermalConvection_Tri3_timing
44/88 Test #44: ThermalConvection_Tri3_timing .........................   Passed    0.00 sec
      Start 45: ThermalConvection_Tri3_regression
45/88 Test #45: ThermalConvection_Tri3_regression .....................   Passed    0.30 sec
      Start 46: ThermalConvection_Tri3_regression_parallel
46/88 Test #46: ThermalConvection_Tri3_regression_parallel ............   Passed    0.38 sec
      Start 47: Thermoelastic_Tet4_timing
47/88 Test #47: Thermoelastic_Tet4_timing .............................   Passed    0.00 sec
      Start 48: Thermoelastic_Tet4_regression
48/88 Test #48: Thermoelastic_Tet4_regression .........................   Passed   85.63 sec
      Start 49: Thermoelastic_Tet4_regression_parallel
49/88 Test #49: Thermoelastic_Tet4_regression_parallel ................   Passed   24.97 sec
      Start 50: Thermoelastic_Tet4_Expr_timing
50/88 Test #50: Thermoelastic_Tet4_Expr_timing ........................   Passed    0.00 sec
      Start 51: Thermoelastic_Tet4_Expr_regression
51/88 Test #51: Thermoelastic_Tet4_Expr_regression ....................   Passed   85.55 sec
      Start 52: Thermoelastic_Tet4_Expr_regression_parallel
52/88 Test #52: Thermoelastic_Tet4_Expr_regression_parallel ...........   Passed   25.15 sec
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
59/88 Test #59: runBLASUnitTests ......................................   Passed    0.16 sec
      Start 60: runPlatoMathHelpersUnitTests
60/88 Test #60: runPlatoMathHelpersUnitTests ..........................   Passed    0.17 sec
      Start 61: runCrsMatrixUtilsUnitTests
61/88 Test #61: runCrsMatrixUtilsUnitTests ............................   Passed    0.12 sec
      Start 62: runElementUnitTests
62/88 Test #62: runElementUnitTests ...................................   Passed    0.15 sec
      Start 63: runLinearMaterialModelUnitTests
63/88 Test #63: runLinearMaterialModelUnitTests .......................   Passed    0.13 sec
      Start 64: runMaterialBasisUnitTests
64/88 Test #64: runMaterialBasisUnitTests .............................   Passed    0.03 sec
      Start 65: runPlatoMaterialModelUnitTests
65/88 Test #65: runPlatoMaterialModelUnitTests ........................   Passed    0.13 sec
      Start 66: runPlatoMathTypesUnitTests
66/88 Test #66: runPlatoMathTypesUnitTests ............................   Passed    0.04 sec
      Start 67: runPlatoSpatialModelUnitTests
67/88 Test #67: runPlatoSpatialModelUnitTests .........................   Passed    0.15 sec
      Start 68: runReadDataUnitTests
68/88 Test #68: runReadDataUnitTests ..................................   Passed    0.13 sec
      Start 69: runTensorNormUnitTests
69/88 Test #69: runTensorNormUnitTests ................................   Passed    0.04 sec
      Start 70: runReadWriteUtilitiesUnitTests
70/88 Test #70: runReadWriteUtilitiesUnitTests ........................   Passed    0.14 sec
      Start 71: runAugmentedLagrangianCriterionUnitTests
71/88 Test #71: runAugmentedLagrangianCriterionUnitTests ..............   Passed    0.73 sec
      Start 72: runAugLagStressUnitTests
72/88 Test #72: runAugLagStressUnitTests ..............................   Passed    0.20 sec
      Start 73: runCriterionStateResponseUnitTests
73/88 Test #73: runCriterionStateResponseUnitTests ....................   Passed    0.17 sec
      Start 74: runEllipticNitscheUnitTests
74/88 Test #74: runEllipticNitscheUnitTests ...........................   Passed    0.16 sec
      Start 75: runElastic_Tet10UnitTests
75/88 Test #75: runElastic_Tet10UnitTests .............................   Passed    0.19 sec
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
86/88 Test #86: runVolumeAverageCriterionUnitTests ....................   Passed    0.20 sec
      Start 87: runTachoSolverUnitTests
87/88 Test #87: runTachoSolverUnitTests ...............................   Passed    0.13 sec
      Start 88: runHelmholtzFilterUnitTests
88/88 Test #88: runHelmholtzFilterUnitTests ...........................   Passed    0.20 sec

99% tests passed, 1 tests failed out of 88

Label Time Summary:
large     = 568.75 sec*proc (2 tests)
medium    = 1167.21 sec*proc (13 tests)
small     =  21.18 sec*proc (3 tests)

Total Test time (real) = 2876.20 sec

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
+ rm -rf build build-linux-ubuntu24.04-cascadelake-g7l4u7o
+ cd engine
+ rm -rf build build-linux-ubuntu24.04-cascadelake-z4yw3qw
+ cd analyze
+ rm -rf build build-linux-ubuntu24.04-cascadelake-72r3frj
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
 -   lm5ycp7  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   3rrnouh      ^cmake@3.31.4%gcc@11.4.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   v2ionmx          ^curl@8.11.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   mmangws              ^nghttp2@1.64.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jtto57w                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   47df7fa              ^openssl@3.4.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   6uksmti                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   poyrbcf          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   eqphhrk          ^zlib-ng@2.2.3%gcc@11.4.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   dw66mo5      ^cuda@11.6.2%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   qmv3rmp          ^libxml2@2.13.5%gcc@11.4.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   35ceylh              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   pn3zg3b              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   aafplkp      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   dmljjrl          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   brpsdiw              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   pvz7fsz              ^expat@2.6.4%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yn4eeh3                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   276kqdg                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   pg4ifiz              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   uufw7sy              ^gettext@0.23.1%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lkzcjlc                  ^tar@1.35%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   qwqx7vw                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   mkhapxx              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   iq65i44              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   4b7cyve              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   dv7akvy              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   liprqg4              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5uz7uoj      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  tjzktbr      ^glibc@2.39%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wydpp3y      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   c3zlinz      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   gcdlxa3          ^openmpi@5.0.6%gcc@11.4.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   cphgcs7              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   krsw2dx                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   evjrw6h                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   eznp5jx              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hkijl7m              ^hwloc@2.11.1%gcc@11.4.0~cairo+cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   ahz25gk                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   azke4en                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   j4qyisn              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wguln2t              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   4ljosyc                  ^findutils@4.10.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   d5aeuyp              ^numactl@2.0.18%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   l3ub534              ^openssh@9.9p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7fbp245                  ^krb5@1.21.3%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mftatzl                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   l4ygdj7                  ^libedit@3.1-20240808%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   czrhnyd              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   sqvw7ao                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   pil3j3t              ^pmix@5.0.5%gcc@11.4.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   n5v677f          ^pkgconf@2.3.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ssm7cws      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yky2tdw      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   x33wxu6          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu24.04-cascadelake
 -   juc7zao          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   mc3lzxa          ^netlib-lapack@3.12.0%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   jnszqgt          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   yifmrol              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   iutcjw2              ^kokkos-nvcc-wrapper@4.4.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   2rjhp5d              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cu4nxyp              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   bxdl3xb              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   hrv3atc                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   m6dzfdd                      ^lz4@1.10.0%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   2zd44kr                      ^snappy@1.2.1%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   eqg4h2s                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   xeptz4h                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   e35tohe              ^openblas@0.3.29%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   6fbdrfn              ^parallel-netcdf@1.14.0%gcc@11.4.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   xr2c2zv              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   rsgojj2              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   erthjkl      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   sjn3dwy          ^boost@1.87.0%gcc@11.4.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   nw35hdv          ^googletest@1.15.2%gcc@11.4.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   c7bklxp          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2bszuqo              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   emrqntk          ^jsoncpp@1.9.6%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   6sbbiov          ^nlopt@2.9.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   q26jttz              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   zhm4gnq              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   dm374kk                  ^pcre2@10.44%gcc@11.4.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   nw53wfa          ^py-numpy@2.2.0%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   6nq34on              ^py-cython@3.0.11%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   4z3hvc3                  ^py-setuptools@75.8.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   nep53hg              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   z6euqwd                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   by4mkie                      ^ninja@1.12.1%gcc@11.4.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   lbvjuvz                          ^re2c@3.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qew7mvb                  ^py-packaging@24.2%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   3kmropg                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   o4h3kqb                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   usvonj6              ^py-pip@24.3.1%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   mxcb6kl              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
==> Installing gcc-runtime-11.4.0-5uz7uojbovt25pp2hey7hlsk5bilgd2d [2/94]
==> No binary for gcc-runtime-11.4.0-5uz7uojbovt25pp2hey7hlsk5bilgd2d found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-5uz7uojbovt25pp2hey7hlsk5bilgd2d
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.03s.  Total: 0.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-5uz7uojbovt25pp2hey7hlsk5bilgd2d
==> Installing gmake-4.4.1-wydpp3yil2spqvepibdp6qtea3mco5uu [3/94]
==> No binary for gmake-4.4.1-wydpp3yil2spqvepibdp6qtea3mco5uu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wydpp3yil2spqvepibdp6qtea3mco5uu
  Stage: 0.05s.  Install: 8.46s.  Post-install: 0.01s.  Total: 8.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wydpp3yil2spqvepibdp6qtea3mco5uu
==> Installing boost-1.87.0-sjn3dwyzk5ovaycpboqkcnfevfulf3yv [4/94]
==> No binary for boost-1.87.0-sjn3dwyzk5ovaycpboqkcnfevfulf3yv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-sjn3dwyzk5ovaycpboqkcnfevfulf3yv
  Stage: 15.28s.  Install: 1m 2.69s.  Post-install: 2.14s.  Total: 1m 20.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-sjn3dwyzk5ovaycpboqkcnfevfulf3yv
==> Installing ca-certificates-mozilla-2023-05-30-6uksmtildlszzuac64n6jydr3qtxucvo [5/94]
==> No binary for ca-certificates-mozilla-2023-05-30-6uksmtildlszzuac64n6jydr3qtxucvo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-6uksmtildlszzuac64n6jydr3qtxucvo
  Stage: 0.00s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-6uksmtildlszzuac64n6jydr3qtxucvo
==> Installing libffi-3.4.6-mkhapxxfab44q7tosotuyfjgk5urtkpg [6/94]
==> No binary for libffi-3.4.6-mkhapxxfab44q7tosotuyfjgk5urtkpg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-mkhapxxfab44q7tosotuyfjgk5urtkpg
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.51s.  Build: 0.87s.  Install: 0.15s.  Post-install: 0.01s.  Total: 3.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libffi-3.4.6-mkhapxxfab44q7tosotuyfjgk5urtkpg
==> Installing pcre2-10.44-dm374kkwsm6ybh73242bvbye56te5fsk [7/94]
==> No binary for pcre2-10.44-dm374kkwsm6ybh73242bvbye56te5fsk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-dm374kkwsm6ybh73242bvbye56te5fsk
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 2.20s.  Build: 11.16s.  Install: 0.40s.  Post-install: 0.04s.  Total: 14.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pcre2-10.44-dm374kkwsm6ybh73242bvbye56te5fsk
==> Installing libmd-1.0.4-276kqdgo5a3j3xhnrnfspeshwcv3f375 [8/94]
==> No binary for libmd-1.0.4-276kqdgo5a3j3xhnrnfspeshwcv3f375 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-276kqdgo5a3j3xhnrnfspeshwcv3f375
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.01s.  Build: 0.49s.  Install: 0.12s.  Post-install: 0.01s.  Total: 2.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libmd-1.0.4-276kqdgo5a3j3xhnrnfspeshwcv3f375
==> Installing zlib-ng-2.2.3-eqphhrksonfvxhm4buhmu4k4zv7uagej [9/94]
==> No binary for zlib-ng-2.2.3-eqphhrksonfvxhm4buhmu4k4zv7uagej found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-eqphhrksonfvxhm4buhmu4k4zv7uagej
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 1.99s.  Build: 0.88s.  Install: 0.07s.  Post-install: 0.01s.  Total: 3.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.3-eqphhrksonfvxhm4buhmu4k4zv7uagej
==> Installing zstd-1.5.6-xeptz4hqiujqpeb7vjzd2cb3oociy3yo [10/94]
==> No binary for zstd-1.5.6-xeptz4hqiujqpeb7vjzd2cb3oociy3yo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-xeptz4hqiujqpeb7vjzd2cb3oociy3yo
  Stage: 0.05s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.10s.  Post-install: 0.01s.  Total: 12.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zstd-1.5.6-xeptz4hqiujqpeb7vjzd2cb3oociy3yo
==> Installing lz4-1.10.0-m6dzfdd2to2o5kpup5upgmggi5borl4n [11/94]
==> No binary for lz4-1.10.0-m6dzfdd2to2o5kpup5upgmggi5borl4n found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-m6dzfdd2to2o5kpup5upgmggi5borl4n
  Stage: 0.02s.  Edit: 0.00s.  Build: 5.77s.  Install: 0.07s.  Post-install: 0.01s.  Total: 5.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/lz4-1.10.0-m6dzfdd2to2o5kpup5upgmggi5borl4n
==> Installing numdiff-5.9.0-ssm7cwsof6pqxc6qdtqlrcpvj6ovzwp3 [12/94]
==> No binary for numdiff-5.9.0-ssm7cwsof6pqxc6qdtqlrcpvj6ovzwp3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-ssm7cwsof6pqxc6qdtqlrcpvj6ovzwp3
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.42s.  Build: 0.13s.  Install: 0.26s.  Post-install: 0.01s.  Total: 2.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-ssm7cwsof6pqxc6qdtqlrcpvj6ovzwp3
==> Installing libsigsegv-2.14-evjrw6hp6cwizm3woly5cqxqvjuzcsoq [13/94]
==> No binary for libsigsegv-2.14-evjrw6hp6cwizm3woly5cqxqvjuzcsoq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-evjrw6hp6cwizm3woly5cqxqvjuzcsoq
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.47s.  Build: 0.44s.  Install: 0.09s.  Post-install: 0.01s.  Total: 3.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-evjrw6hp6cwizm3woly5cqxqvjuzcsoq
==> Installing util-macros-1.20.1-azke4enrfhki2iqrztowlqqdkk532ckv [14/94]
==> No binary for util-macros-1.20.1-azke4enrfhki2iqrztowlqqdkk532ckv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-azke4enrfhki2iqrztowlqqdkk532ckv
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-azke4enrfhki2iqrztowlqqdkk532ckv
==> Installing pkgconf-2.3.0-n5v677fpkjzdosl46nbtuv4gavxoo6x3 [15/94]
==> No binary for pkgconf-2.3.0-n5v677fpkjzdosl46nbtuv4gavxoo6x3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-n5v677fpkjzdosl46nbtuv4gavxoo6x3
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 1.57s.  Build: 0.80s.  Install: 0.14s.  Post-install: 0.01s.  Total: 2.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pkgconf-2.3.0-n5v677fpkjzdosl46nbtuv4gavxoo6x3
==> Installing berkeley-db-18.1.40-sqvw7aornttmgveo7rqpdzqihvluc7bt [16/94]
==> No binary for berkeley-db-18.1.40-sqvw7aornttmgveo7rqpdzqihvluc7bt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-sqvw7aornttmgveo7rqpdzqihvluc7bt
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 7.46s.  Build: 5.14s.  Install: 0.23s.  Post-install: 0.02s.  Total: 13.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-sqvw7aornttmgveo7rqpdzqihvluc7bt
==> Installing openblas-0.3.29-e35tohenc5lszgygtuk3wyat5mawsyjn [17/94]
==> No binary for openblas-0.3.29-e35tohenc5lszgygtuk3wyat5mawsyjn found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-e35tohenc5lszgygtuk3wyat5mawsyjn
  Stage: 0.71s.  Edit: 0.00s.  Build: 3m 31.66s.  Install: 1.32s.  Post-install: 0.10s.  Total: 3m 33.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-0.3.29-e35tohenc5lszgygtuk3wyat5mawsyjn
==> Installing zlib-1.3.1-rsgojj25exjv3jqoqfdermlwanne7bhr [18/94]
==> No binary for zlib-1.3.1-rsgojj25exjv3jqoqfdermlwanne7bhr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-rsgojj25exjv3jqoqfdermlwanne7bhr
  Stage: 0.03s.  Edit: 0.24s.  Build: 0.43s.  Install: 0.08s.  Post-install: 0.01s.  Total: 0.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1-rsgojj25exjv3jqoqfdermlwanne7bhr
==> Installing libiconv-1.17-35ceylhll2ub7uz5e4cmytw2on4wc5zw [19/94]
==> No binary for libiconv-1.17-35ceylhll2ub7uz5e4cmytw2on4wc5zw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-35ceylhll2ub7uz5e4cmytw2on4wc5zw
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.81s.  Build: 6.65s.  Install: 0.38s.  Post-install: 0.03s.  Total: 15.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libiconv-1.17-35ceylhll2ub7uz5e4cmytw2on4wc5zw
==> Installing xz-5.4.6-pn3zg3b3pfnvegd7b4wczkwk7cwq72n3 [20/94]
==> No binary for xz-5.4.6-pn3zg3b3pfnvegd7b4wczkwk7cwq72n3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-pn3zg3b3pfnvegd7b4wczkwk7cwq72n3
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 4.43s.  Build: 2.54s.  Install: 0.75s.  Post-install: 0.05s.  Total: 8.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/xz-5.4.6-pn3zg3b3pfnvegd7b4wczkwk7cwq72n3
==> Installing libbsd-0.12.2-yn4eeh3ef5wvczfw5dlojxujjnxe3fgj [21/94]
==> No binary for libbsd-0.12.2-yn4eeh3ef5wvczfw5dlojxujjnxe3fgj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-yn4eeh3ef5wvczfw5dlojxujjnxe3fgj
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 3.69s.  Build: 1.01s.  Install: 0.19s.  Post-install: 0.04s.  Total: 4.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-yn4eeh3ef5wvczfw5dlojxujjnxe3fgj
==> Installing pigz-2.8-qwqx7vwigzthxvako5shpshyjn7cd7lz [22/94]
==> No binary for pigz-2.8-qwqx7vwigzthxvako5shpshyjn7cd7lz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-qwqx7vwigzthxvako5shpshyjn7cd7lz
  Stage: 0.01s.  Edit: 0.00s.  Build: 1.13s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pigz-2.8-qwqx7vwigzthxvako5shpshyjn7cd7lz
==> Installing util-linux-uuid-2.40.2-liprqg4jguaei6ux5ueefdslb7343wss [23/94]
==> No binary for util-linux-uuid-2.40.2-liprqg4jguaei6ux5ueefdslb7343wss found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-liprqg4jguaei6ux5ueefdslb7343wss
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 9.58s.  Build: 0.53s.  Install: 0.27s.  Post-install: 0.03s.  Total: 10.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-liprqg4jguaei6ux5ueefdslb7343wss
==> Installing libpciaccess-0.17-ahz25gk6g4wcfrjnnfzpgzyphbp4htzk [24/94]
==> No binary for libpciaccess-0.17-ahz25gk6g4wcfrjnnfzpgzyphbp4htzk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-ahz25gk6g4wcfrjnnfzpgzyphbp4htzk
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.44s.  Build: 0.67s.  Install: 0.11s.  Post-install: 0.01s.  Total: 3.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-ahz25gk6g4wcfrjnnfzpgzyphbp4htzk
==> Installing ncurses-6.5-poyrbcfhaeyxv6zazx2iab3hbqidlsfm [25/94]
==> No binary for ncurses-6.5-poyrbcfhaeyxv6zazx2iab3hbqidlsfm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-poyrbcfhaeyxv6zazx2iab3hbqidlsfm
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 19.31s.  Build: 13.07s.  Install: 3.56s.  Post-install: 0.35s.  Total: 36.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ncurses-6.5-poyrbcfhaeyxv6zazx2iab3hbqidlsfm
==> Installing swig-4.1.1-zhm4gnqzv453lq2btk76qyrhrjkqcp52 [26/94]
==> No binary for swig-4.1.1-zhm4gnqzv453lq2btk76qyrhrjkqcp52 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-zhm4gnqzv453lq2btk76qyrhrjkqcp52
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 3.66s.  Build: 3.96s.  Install: 1.84s.  Post-install: 0.11s.  Total: 9.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/swig-4.1.1-zhm4gnqzv453lq2btk76qyrhrjkqcp52
==> Installing diffutils-3.10-jtto57wkgsjfczxfg5mjfzqledvtztoo [27/94]
==> No binary for diffutils-3.10-jtto57wkgsjfczxfg5mjfzqledvtztoo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-jtto57wkgsjfczxfg5mjfzqledvtztoo
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 17.33s.  Build: 1.33s.  Install: 0.33s.  Post-install: 0.02s.  Total: 19.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/diffutils-3.10-jtto57wkgsjfczxfg5mjfzqledvtztoo
==> Installing libxml2-2.13.5-qmv3rmp2dqv7nkw2d5qz3c43lcrwojw5 [28/94]
==> No binary for libxml2-2.13.5-qmv3rmp2dqv7nkw2d5qz3c43lcrwojw5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-qmv3rmp2dqv7nkw2d5qz3c43lcrwojw5/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-qmv3rmp2dqv7nkw2d5qz3c43lcrwojw5/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-qmv3rmp2dqv7nkw2d5qz3c43lcrwojw5
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 2.24s.  Build: 4.69s.  Install: 0.18s.  Post-install: 0.03s.  Total: 7.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxml2-2.13.5-qmv3rmp2dqv7nkw2d5qz3c43lcrwojw5
==> Installing expat-2.6.4-pvz7fszp6nutdpbigfiqzvddlvd3m6vf [29/94]
==> No binary for expat-2.6.4-pvz7fszp6nutdpbigfiqzvddlvd3m6vf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-pvz7fszp6nutdpbigfiqzvddlvd3m6vf
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 2.74s.  Build: 3.60s.  Install: 0.17s.  Post-install: 0.01s.  Total: 6.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/expat-2.6.4-pvz7fszp6nutdpbigfiqzvddlvd3m6vf
==> Installing readline-8.2-4b7cyvekdivcljq45l7qrftbla6577zh [30/94]
==> No binary for readline-8.2-4b7cyvekdivcljq45l7qrftbla6577zh found: installing from source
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
==> readline: Successfully installed readline-8.2-4b7cyvekdivcljq45l7qrftbla6577zh
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 3.27s.  Build: 1.02s.  Install: 0.09s.  Post-install: 0.02s.  Total: 4.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/readline-8.2-4b7cyvekdivcljq45l7qrftbla6577zh
==> Installing libedit-3.1-20240808-l4ygdj7mgug75ivsmu3s73ttmtvy4pai [31/94]
==> No binary for libedit-3.1-20240808-l4ygdj7mgug75ivsmu3s73ttmtvy4pai found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-l4ygdj7mgug75ivsmu3s73ttmtvy4pai
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 3.08s.  Build: 1.57s.  Install: 0.14s.  Post-install: 0.01s.  Total: 4.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libedit-3.1-20240808-l4ygdj7mgug75ivsmu3s73ttmtvy4pai
==> Installing nghttp2-1.64.0-mmangwshvsfthhb34f5ytmndcjlwxvxh [32/94]
==> No binary for nghttp2-1.64.0-mmangwshvsfthhb34f5ytmndcjlwxvxh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-mmangwshvsfthhb34f5ytmndcjlwxvxh
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 5.80s.  Build: 2.44s.  Install: 0.18s.  Post-install: 0.01s.  Total: 8.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nghttp2-1.64.0-mmangwshvsfthhb34f5ytmndcjlwxvxh
==> Installing bzip2-1.0.8-brpsdiwoufwhiwjipjiqm63dhki7yi2q [33/94]
==> No binary for bzip2-1.0.8-brpsdiwoufwhiwjipjiqm63dhki7yi2q found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-brpsdiwoufwhiwjipjiqm63dhki7yi2q
  Stage: 0.03s.  Install: 1.57s.  Post-install: 0.01s.  Total: 1.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-brpsdiwoufwhiwjipjiqm63dhki7yi2q
==> Installing m4-1.4.19-krsw2dxb4vln5yfygextkmytjoc4d35r [34/94]
==> No binary for m4-1.4.19-krsw2dxb4vln5yfygextkmytjoc4d35r found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-krsw2dxb4vln5yfygextkmytjoc4d35r
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 20.96s.  Build: 2.90s.  Install: 0.38s.  Post-install: 0.02s.  Total: 24.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/m4-1.4.19-krsw2dxb4vln5yfygextkmytjoc4d35r
==> Installing cuda-11.6.2-dw66mo5tvp26bgty43nt2d2kcljwkzb4 [35/94]
==> No binary for cuda-11.6.2-dw66mo5tvp26bgty43nt2d2kcljwkzb4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/99/99b7a73dcc52a52cef4c1fceb4a60c3015ac9b6404082c1677d9efdaba1d4593
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.6.2-dw66mo5tvp26bgty43nt2d2kcljwkzb4
  Stage: 11m 58.85s.  Install: 1m 10.82s.  Post-install: 5.75s.  Total: 13m 15.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-dw66mo5tvp26bgty43nt2d2kcljwkzb4
==> Installing sqlite-3.46.0-dv7akvylj76237w76ecvhicgfrh7gm5w [36/94]
==> No binary for sqlite-3.46.0-dv7akvylj76237w76ecvhicgfrh7gm5w found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-dv7akvylj76237w76ecvhicgfrh7gm5w
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 1.96s.  Build: 1m 1.57s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1m 3.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-dv7akvylj76237w76ecvhicgfrh7gm5w
==> Installing gdbm-1.23-pg4ifizj4t27v4izxkhvd4t2ggnjl5z5 [37/94]
==> No binary for gdbm-1.23-pg4ifizj4t27v4izxkhvd4t2ggnjl5z5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-pg4ifizj4t27v4izxkhvd4t2ggnjl5z5
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.60s.  Build: 1.55s.  Install: 0.38s.  Post-install: 0.02s.  Total: 4.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gdbm-1.23-pg4ifizj4t27v4izxkhvd4t2ggnjl5z5
==> Installing tar-1.35-lkzcjlc2gdaqfb4ax6l4mmrkgykgwa7m [38/94]
==> No binary for tar-1.35-lkzcjlc2gdaqfb4ax6l4mmrkgykgwa7m found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-lkzcjlc2gdaqfb4ax6l4mmrkgykgwa7m
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 20.50s.  Build: 2.12s.  Install: 0.29s.  Post-install: 0.01s.  Total: 23.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tar-1.35-lkzcjlc2gdaqfb4ax6l4mmrkgykgwa7m
==> Installing bison-3.8.2-mftatzlhxvdszm2svmpdny325r7faped [39/94]
==> No binary for bison-3.8.2-mftatzlhxvdszm2svmpdny325r7faped found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-mftatzlhxvdszm2svmpdny325r7faped
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 16.50s.  Build: 1.53s.  Install: 0.61s.  Post-install: 0.05s.  Total: 18.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bison-3.8.2-mftatzlhxvdszm2svmpdny325r7faped
==> Installing hwloc-2.11.1-hkijl7mejyfszqnbceofybdmq7naw4ho [40/94]
==> No binary for hwloc-2.11.1-hkijl7mejyfszqnbceofybdmq7naw4ho found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-hkijl7mejyfszqnbceofybdmq7naw4ho
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.44s.  Build: 5.50s.  Install: 0.46s.  Post-install: 0.08s.  Total: 13.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-hkijl7mejyfszqnbceofybdmq7naw4ho
==> Installing kokkos-nvcc-wrapper-4.4.01-iutcjw2j4spiyigfwcxvmlexncjvxy2v [41/94]
==> No binary for kokkos-nvcc-wrapper-4.4.01-iutcjw2j4spiyigfwcxvmlexncjvxy2v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3f7096d17eaaa4004c7497ac082bf1ae3ff47b5104149e54af021a89414c3682.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.4.01-iutcjw2j4spiyigfwcxvmlexncjvxy2v
  Stage: 1.12s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.4.01-iutcjw2j4spiyigfwcxvmlexncjvxy2v
==> Installing perl-5.40.0-czrhnydl2uq5yfub44amwb5cnregkumm [42/94]
==> No binary for perl-5.40.0-czrhnydl2uq5yfub44amwb5cnregkumm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-czrhnydl2uq5yfub44amwb5cnregkumm/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-czrhnydl2uq5yfub44amwb5cnregkumm/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-czrhnydl2uq5yfub44amwb5cnregkumm
  Stage: 0.50s.  Configure: 33.02s.  Build: 24.90s.  Install: 15.41s.  Post-install: 0.42s.  Total: 1m 14.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/perl-5.40.0-czrhnydl2uq5yfub44amwb5cnregkumm
==> Installing gettext-0.23.1-uufw7syict5h7ciru7becj452rz3lqbt [43/94]
==> No binary for gettext-0.23.1-uufw7syict5h7ciru7becj452rz3lqbt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-uufw7syict5h7ciru7becj452rz3lqbt
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 1m 16.43s.  Build: 1m 10.06s.  Install: 7.68s.  Post-install: 0.30s.  Total: 2m 35.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gettext-0.23.1-uufw7syict5h7ciru7becj452rz3lqbt
==> Installing libxcrypt-4.4.35-iq65i44kyjlpce2egsqtawab74xi7zli [44/94]
==> No binary for libxcrypt-4.4.35-iq65i44kyjlpce2egsqtawab74xi7zli found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-iq65i44kyjlpce2egsqtawab74xi7zli
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 2.91s.  Build: 1.50s.  Install: 0.14s.  Post-install: 0.01s.  Total: 4.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-iq65i44kyjlpce2egsqtawab74xi7zli
==> Installing autoconf-2.72-cphgcs7v2skcx6n6457qxkimwwtxlsq6 [45/94]
==> No binary for autoconf-2.72-cphgcs7v2skcx6n6457qxkimwwtxlsq6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-cphgcs7v2skcx6n6457qxkimwwtxlsq6
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.13s.  Install: 0.06s.  Post-install: 0.03s.  Total: 1.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/autoconf-2.72-cphgcs7v2skcx6n6457qxkimwwtxlsq6
==> Installing openssl-3.4.0-47df7faxxagcyl2tbgmedfldy47ymy47 [46/94]
==> No binary for openssl-3.4.0-47df7faxxagcyl2tbgmedfldy47ymy47 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-47df7faxxagcyl2tbgmedfldy47ymy47
  Stage: 0.38s.  Install: 32.58s.  Post-install: 0.05s.  Total: 33.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssl-3.4.0-47df7faxxagcyl2tbgmedfldy47ymy47
==> Installing findutils-4.10.0-4ljosyc447vstxif4sjj7fvqqvqbc5i6 [47/94]
==> No binary for findutils-4.10.0-4ljosyc447vstxif4sjj7fvqqvqbc5i6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-4ljosyc447vstxif4sjj7fvqqvqbc5i6
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 25.00s.  Build: 2.62s.  Install: 0.79s.  Post-install: 0.03s.  Total: 28.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/findutils-4.10.0-4ljosyc447vstxif4sjj7fvqqvqbc5i6
==> Installing automake-1.16.5-eznp5jxa7q4ais5rsdezmjyodj6t76gk [48/94]
==> No binary for automake-1.16.5-eznp5jxa7q4ais5rsdezmjyodj6t76gk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-eznp5jxa7q4ais5rsdezmjyodj6t76gk
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 1.19s.  Build: 0.21s.  Install: 0.09s.  Post-install: 0.03s.  Total: 1.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/automake-1.16.5-eznp5jxa7q4ais5rsdezmjyodj6t76gk
==> Installing python-3.11.7-dmljjrl7iocs6qiyx2oxa3x35fs77ve7 [49/94]
==> No binary for python-3.11.7-dmljjrl7iocs6qiyx2oxa3x35fs77ve7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-dmljjrl7iocs6qiyx2oxa3x35fs77ve7
  Stage: 0.26s.  Configure: 19.35s.  Build: 17.92s.  Install: 4.60s.  Post-install: 1.19s.  Total: 43.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-3.11.7-dmljjrl7iocs6qiyx2oxa3x35fs77ve7
==> Installing libevent-2.1.12-j4qyisnybttmrqfu5rms7cdmlwlvcrxb [50/94]
==> No binary for libevent-2.1.12-j4qyisnybttmrqfu5rms7cdmlwlvcrxb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-j4qyisnybttmrqfu5rms7cdmlwlvcrxb
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 6.02s.  Build: 3.02s.  Install: 0.32s.  Post-install: 0.03s.  Total: 9.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libevent-2.1.12-j4qyisnybttmrqfu5rms7cdmlwlvcrxb
==> Installing curl-8.11.1-v2ionmx4igub3r4a6serho2r62e6ttbz [51/94]
==> No binary for curl-8.11.1-v2ionmx4igub3r4a6serho2r62e6ttbz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-v2ionmx4igub3r4a6serho2r62e6ttbz
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 10.97s.  Build: 4.95s.  Install: 0.37s.  Post-install: 0.02s.  Total: 16.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/curl-8.11.1-v2ionmx4igub3r4a6serho2r62e6ttbz
==> Installing libtool-2.4.7-wguln2twnn7phrjz2jk2tq7i4uoavvtd [52/94]
==> No binary for libtool-2.4.7-wguln2twnn7phrjz2jk2tq7i4uoavvtd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-wguln2twnn7phrjz2jk2tq7i4uoavvtd
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 3.51s.  Build: 0.91s.  Install: 0.22s.  Post-install: 0.02s.  Total: 4.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libtool-2.4.7-wguln2twnn7phrjz2jk2tq7i4uoavvtd
==> Installing krb5-1.21.3-7fbp245n6oo34za6qt5prg5gzpzp3t7a [53/94]
==> No binary for krb5-1.21.3-7fbp245n6oo34za6qt5prg5gzpzp3t7a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-7fbp245n6oo34za6qt5prg5gzpzp3t7a
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 7.86s.  Build: 10.20s.  Install: 0.59s.  Post-install: 0.05s.  Total: 18.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/krb5-1.21.3-7fbp245n6oo34za6qt5prg5gzpzp3t7a
==> Installing esp-121Lin-aafplkp3qytgfqttdbrtt53wo2l5qyhv [54/94]
==> No binary for esp-121Lin-aafplkp3qytgfqttdbrtt53wo2l5qyhv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-aafplkp3qytgfqttdbrtt53wo2l5qyhv
  Stage: 6.61s.  Install: 0.34s.  Post-install: 0.85s.  Total: 7.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-aafplkp3qytgfqttdbrtt53wo2l5qyhv
==> Installing re2c-3.1-lbvjuvzmqh3g4igg6xtnm23gt7s6jc6d [55/94]
==> No binary for re2c-3.1-lbvjuvzmqh3g4igg6xtnm23gt7s6jc6d found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-lbvjuvzmqh3g4igg6xtnm23gt7s6jc6d
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 2.30s.  Build: 14.31s.  Install: 0.21s.  Post-install: 0.10s.  Total: 17.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/re2c-3.1-lbvjuvzmqh3g4igg6xtnm23gt7s6jc6d
==> Installing python-venv-1.0-q26jttzspkqviut5ifmkbenc4hitezlb [56/94]
==> No binary for python-venv-1.0-q26jttzspkqviut5ifmkbenc4hitezlb found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-q26jttzspkqviut5ifmkbenc4hitezlb
  Stage: 0.00s.  Install: 0.04s.  Post-install: 0.02s.  Total: 0.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-venv-1.0-q26jttzspkqviut5ifmkbenc4hitezlb
==> Installing pmix-5.0.5-pil3j3tiw3g4i6kvxtibcvw7fkn3yrgc [57/94]
==> No binary for pmix-5.0.5-pil3j3tiw3g4i6kvxtibcvw7fkn3yrgc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-pil3j3tiw3g4i6kvxtibcvw7fkn3yrgc
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 11.98s.  Build: 39.49s.  Install: 1.81s.  Post-install: 0.09s.  Total: 54.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pmix-5.0.5-pil3j3tiw3g4i6kvxtibcvw7fkn3yrgc
==> Installing cmake-3.31.4-3rrnouhgfahdji3t6n4fjn5ufqbbyqmi [58/94]
==> No binary for cmake-3.31.4-3rrnouhgfahdji3t6n4fjn5ufqbbyqmi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a6/a6130bfe75f5ba5c73e672e34359f7c0a1931521957e8393a5c2922c8b0f7f25.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.4-3rrnouhgfahdji3t6n4fjn5ufqbbyqmi
  Stage: 0.42s.  Bootstrap: 42.92s.  Build: 1m 51.03s.  Install: 2.29s.  Post-install: 1.96s.  Total: 2m 38.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cmake-3.31.4-3rrnouhgfahdji3t6n4fjn5ufqbbyqmi
==> Installing numactl-2.0.18-d5aeuypnu4sfn4u5hyzg4k5mlbzfyvde [59/94]
==> No binary for numactl-2.0.18-d5aeuypnu4sfn4u5hyzg4k5mlbzfyvde found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-d5aeuypnu4sfn4u5hyzg4k5mlbzfyvde
  Stage: 0.01s.  Autoreconf: 3.16s.  Configure: 1.46s.  Build: 1.17s.  Install: 0.18s.  Post-install: 0.02s.  Total: 6.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numactl-2.0.18-d5aeuypnu4sfn4u5hyzg4k5mlbzfyvde
==> Installing openssh-9.9p1-l3ub534aykzzfyh3gj3otqaamsfpqcsn [60/94]
==> No binary for openssh-9.9p1-l3ub534aykzzfyh3gj3otqaamsfpqcsn found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-l3ub534aykzzfyh3gj3otqaamsfpqcsn
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 20.43s.  Build: 3.00s.  Install: 0.23s.  Post-install: 0.03s.  Total: 23.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssh-9.9p1-l3ub534aykzzfyh3gj3otqaamsfpqcsn
==> Installing ninja-1.12.1-by4mkiezjdl3jhxpw6jl5e5rhv56nz47 [61/94]
==> No binary for ninja-1.12.1-by4mkiezjdl3jhxpw6jl5e5rhv56nz47 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-by4mkiezjdl3jhxpw6jl5e5rhv56nz47/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-by4mkiezjdl3jhxpw6jl5e5rhv56nz47/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-by4mkiezjdl3jhxpw6jl5e5rhv56nz47
  Stage: 0.04s.  Configure: 16.27s.  Install: 0.01s.  Post-install: 0.03s.  Total: 16.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ninja-1.12.1-by4mkiezjdl3jhxpw6jl5e5rhv56nz47
==> Installing py-pip-24.3.1-usvonj62jvxtcczqnowjrkprersoqhtq [62/94]
==> No binary for py-pip-24.3.1-usvonj62jvxtcczqnowjrkprersoqhtq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-usvonj62jvxtcczqnowjrkprersoqhtq
  Stage: 0.01s.  Install: 1.62s.  Post-install: 0.14s.  Total: 1.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pip-24.3.1-usvonj62jvxtcczqnowjrkprersoqhtq
==> Installing libaec-1.0.6-eqg4h2syigpci4s3m4jwf5s2vdyujque [63/94]
==> No binary for libaec-1.0.6-eqg4h2syigpci4s3m4jwf5s2vdyujque found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-eqg4h2syigpci4s3m4jwf5s2vdyujque
  Stage: 0.04s.  Cmake: 0.27s.  Build: 0.56s.  Install: 0.04s.  Post-install: 0.02s.  Total: 0.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libaec-1.0.6-eqg4h2syigpci4s3m4jwf5s2vdyujque
==> Installing jsoncpp-1.9.6-emrqntkpsxrxqz2qyghtguzlfrg6dynd [64/94]
==> No binary for jsoncpp-1.9.6-emrqntkpsxrxqz2qyghtguzlfrg6dynd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-emrqntkpsxrxqz2qyghtguzlfrg6dynd
  Stage: 0.01s.  Cmake: 0.51s.  Build: 2.36s.  Install: 0.04s.  Post-install: 0.03s.  Total: 2.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-emrqntkpsxrxqz2qyghtguzlfrg6dynd
==> Installing googletest-1.15.2-nw35hdv3gtenikyvgeqgku6go3gdhuyr [65/94]
==> No binary for googletest-1.15.2-nw35hdv3gtenikyvgeqgku6go3gdhuyr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-nw35hdv3gtenikyvgeqgku6go3gdhuyr
  Stage: 0.02s.  Cmake: 0.27s.  Build: 11.50s.  Install: 0.05s.  Post-install: 0.03s.  Total: 11.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.2-nw35hdv3gtenikyvgeqgku6go3gdhuyr
==> Installing metis-5.1.0-cu4nxypl5uk4homfg3ptt627jiby56uy [66/94]
==> No binary for metis-5.1.0-cu4nxypl5uk4homfg3ptt627jiby56uy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-cu4nxypl5uk4homfg3ptt627jiby56uy
  Stage: 0.10s.  Cmake: 0.37s.  Build: 1.43s.  Install: 0.07s.  Post-install: 0.02s.  Total: 2.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-cu4nxypl5uk4homfg3ptt627jiby56uy
==> Installing snappy-1.2.1-2zd44kry5pxh74lvwovgwtbzg3g2docj [67/94]
==> No binary for snappy-1.2.1-2zd44kry5pxh74lvwovgwtbzg3g2docj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-2zd44kry5pxh74lvwovgwtbzg3g2docj
  Stage: 0.02s.  Cmake: 1.64s.  Build: 1.17s.  Install: 0.02s.  Post-install: 0.01s.  Total: 2.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/snappy-1.2.1-2zd44kry5pxh74lvwovgwtbzg3g2docj
==> Installing arborx-v1.1-juc7zaottnrnzybbxf2grou7d3y5vvou [68/94]
==> No binary for arborx-v1.1-juc7zaottnrnzybbxf2grou7d3y5vvou found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-juc7zaottnrnzybbxf2grou7d3y5vvou
  Stage: 0.01s.  Cmake: 0.14s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/arborx-v1.1-juc7zaottnrnzybbxf2grou7d3y5vvou
==> Installing netlib-lapack-3.12.0-mc3lzxag44co4v7fqbxhhvsxqqm33viq [69/94]
==> No binary for netlib-lapack-3.12.0-mc3lzxag44co4v7fqbxhhvsxqqm33viq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ea/eac9570f8e0ad6f30ce4b963f4f033f0f643e7c3912fc9ee6cd99120675ad48b.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.12.0-mc3lzxag44co4v7fqbxhhvsxqqm33viq
  Stage: 0.25s.  Cmake: 2.54s.  Build: 32.93s.  Install: 0.75s.  Post-install: 0.05s.  Total: 36.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-mc3lzxag44co4v7fqbxhhvsxqqm33viq
==> Installing openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpder [70/94]
==> No binary for openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpder found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpder
  Stage: 3.92s.  Autoreconf: 0.00s.  Configure: 50.66s.  Build: 1m 33.50s.  Install: 9.65s.  Post-install: 0.41s.  Total: 2m 38.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpder
==> Installing py-setuptools-75.8.0-4z3hvc374fnnijpsw7zm2ne6ysgrcfju [71/94]
==> No binary for py-setuptools-75.8.0-4z3hvc374fnnijpsw7zm2ne6ysgrcfju found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e3/e3982f444617239225d675215d51f6ba05f845d4eec313da4418fdbb56fb27e3.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-75.8.0-4z3hvc374fnnijpsw7zm2ne6ysgrcfju
  Stage: 0.01s.  Install: 0.84s.  Post-install: 0.14s.  Total: 1.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-setuptools-75.8.0-4z3hvc374fnnijpsw7zm2ne6ysgrcfju
==> Installing py-wheel-0.41.2-mxcb6klgowucfochzncatyoijzliqxxl [72/94]
==> No binary for py-wheel-0.41.2-mxcb6klgowucfochzncatyoijzliqxxl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-mxcb6klgowucfochzncatyoijzliqxxl
  Stage: 0.00s.  Install: 0.32s.  Post-install: 0.03s.  Total: 0.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-mxcb6klgowucfochzncatyoijzliqxxl
==> Installing c-blosc-1.21.5-hrv3atctlkyodvyvrfpcg7ybm7xg6q7a [73/94]
==> No binary for c-blosc-1.21.5-hrv3atctlkyodvyvrfpcg7ybm7xg6q7a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-hrv3atctlkyodvyvrfpcg7ybm7xg6q7a
  Stage: 0.05s.  Cmake: 0.21s.  Build: 0.68s.  Install: 0.04s.  Post-install: 0.02s.  Total: 1.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-hrv3atctlkyodvyvrfpcg7ybm7xg6q7a
==> Installing Tpmumps-3.0.4-2bszuqosnxd55riawbfr3efcxpfcr5gm [74/94]
==> No binary for Tpmumps-3.0.4-2bszuqosnxd55riawbfr3efcxpfcr5gm found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-2bszuqosnxd55riawbfr3efcxpfcr5gm
  Stage: 1.27s.  Autoreconf: 1.44s.  Configure: 2.19s.  Build: 11.58s.  Install: 0.08s.  Post-install: 0.02s.  Total: 16.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-2bszuqosnxd55riawbfr3efcxpfcr5gm
==> Installing hdf5-1.12.2-c3zlinz67n4pp25maigtzd5b6w2res2p [75/94]
==> No binary for hdf5-1.12.2-c3zlinz67n4pp25maigtzd5b6w2res2p found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-c3zlinz67n4pp25maigtzd5b6w2res2p
  Stage: 0.19s.  Cmake: 9.84s.  Build: 23.51s.  Install: 0.53s.  Post-install: 0.37s.  Total: 34.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-c3zlinz67n4pp25maigtzd5b6w2res2p
==> Installing parallel-netcdf-1.14.0-6fbdrfnho626mt337h2slbourr4uxp6a [76/94]
==> No binary for parallel-netcdf-1.14.0-6fbdrfnho626mt337h2slbourr4uxp6a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-6fbdrfnho626mt337h2slbourr4uxp6a
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 10.18s.  Build: 31.31s.  Install: 0.51s.  Post-install: 0.05s.  Total: 42.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-6fbdrfnho626mt337h2slbourr4uxp6a
==> Installing parmetis-4.0.3-xr2c2zv2tyjrcjsswj5qmcff7eb5cu2z [77/94]
==> No binary for parmetis-4.0.3-xr2c2zv2tyjrcjsswj5qmcff7eb5cu2z found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-xr2c2zv2tyjrcjsswj5qmcff7eb5cu2z
  Stage: 0.06s.  Cmake: 0.28s.  Build: 1.17s.  Install: 0.06s.  Post-install: 0.03s.  Total: 1.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-xr2c2zv2tyjrcjsswj5qmcff7eb5cu2z
==> Installing amgx-2.3.0-x33wxu6lmtedhr3uipvkxt374sngduye [78/94]
==> No binary for amgx-2.3.0-x33wxu6lmtedhr3uipvkxt374sngduye found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-x33wxu6lmtedhr3uipvkxt374sngduye
  Stage: 0.94s.  Cmake: 3.99s.  Build: 5m 18.68s.  Install: 2.87s.  Post-install: 4.43s.  Total: 5m 31.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/amgx-2.3.0-x33wxu6lmtedhr3uipvkxt374sngduye
==> Installing meson-1.5.1-z6euqwdg5m43a5wwranmaesoxzdxcc3j [79/94]
==> No binary for meson-1.5.1-z6euqwdg5m43a5wwranmaesoxzdxcc3j found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-z6euqwdg5m43a5wwranmaesoxzdxcc3j
  Stage: 0.10s.  Install: 1.42s.  Post-install: 0.09s.  Total: 1.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/meson-1.5.1-z6euqwdg5m43a5wwranmaesoxzdxcc3j
==> Installing py-flit-core-3.9.0-3kmropgfzcm3qbc5ydtp2ouggiga2bco [80/94]
==> No binary for py-flit-core-3.9.0-3kmropgfzcm3qbc5ydtp2ouggiga2bco found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-3kmropgfzcm3qbc5ydtp2ouggiga2bco
  Stage: 0.01s.  Install: 0.47s.  Post-install: 0.04s.  Total: 0.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-3kmropgfzcm3qbc5ydtp2ouggiga2bco
==> Installing py-cython-3.0.11-6nq34oni7qaahlshchntl7tbqi72umt3 [81/94]
==> No binary for py-cython-3.0.11-6nq34oni7qaahlshchntl7tbqi72umt3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-6nq34oni7qaahlshchntl7tbqi72umt3
  Stage: 0.05s.  Install: 2m 31.75s.  Post-install: 0.12s.  Total: 2m 31.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-cython-3.0.11-6nq34oni7qaahlshchntl7tbqi72umt3
==> Installing ipopt-3.14.5-c7bklxp4ngr2dh24fmynk6jplfamyxzi [82/94]
==> No binary for ipopt-3.14.5-c7bklxp4ngr2dh24fmynk6jplfamyxzi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-c7bklxp4ngr2dh24fmynk6jplfamyxzi
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 4.19s.  Build: 1m 33.46s.  Install: 0.49s.  Post-install: 0.03s.  Total: 1m 38.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-c7bklxp4ngr2dh24fmynk6jplfamyxzi
==> Installing cgns-4.4.0-yifmrolasepdf5fky4jotrjol3qoprnu [83/94]
==> No binary for cgns-4.4.0-yifmrolasepdf5fky4jotrjol3qoprnu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-yifmrolasepdf5fky4jotrjol3qoprnu
  Stage: 0.03s.  Cmake: 0.89s.  Build: 24.21s.  Install: 0.08s.  Post-install: 0.04s.  Total: 25.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.4.0-yifmrolasepdf5fky4jotrjol3qoprnu
==> Installing matio-1.5.26-2rjhp5dclsd6jb3ha5dcw76c7whasans [84/94]
==> No binary for matio-1.5.26-2rjhp5dclsd6jb3ha5dcw76c7whasans found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-2rjhp5dclsd6jb3ha5dcw76c7whasans
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 3.62s.  Build: 14.39s.  Install: 0.13s.  Post-install: 0.04s.  Total: 18.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/matio-1.5.26-2rjhp5dclsd6jb3ha5dcw76c7whasans
==> Installing netcdf-c-4.9.2-bxdl3xb5pujze72enxxcqxi7kwlbhkco [85/94]
==> No binary for netcdf-c-4.9.2-bxdl3xb5pujze72enxxcqxi7kwlbhkco found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-bxdl3xb5pujze72enxxcqxi7kwlbhkco
  Stage: 0.22s.  Autoreconf: 0.00s.  Configure: 9.06s.  Build: 11.12s.  Install: 0.60s.  Post-install: 0.04s.  Total: 21.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bxdl3xb5pujze72enxxcqxi7kwlbhkco
==> Installing py-packaging-24.2-qew7mvbc72p43q3jkwu5aw3ppejxrp72 [86/94]
==> No binary for py-packaging-24.2-qew7mvbc72p43q3jkwu5aw3ppejxrp72 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-qew7mvbc72p43q3jkwu5aw3ppejxrp72
  Stage: 0.01s.  Install: 0.48s.  Post-install: 0.02s.  Total: 0.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-packaging-24.2-qew7mvbc72p43q3jkwu5aw3ppejxrp72
==> Installing trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw [87/94]
==> No binary for trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wydpp3yil2spqvepibdp6qtea3mco5uu/bin/make' '-j16'

4 errors found in build log:
     3768    [ 27%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /zz/zz_obj_list.c.o
     3769    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfu
             sjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpder/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lm
             gkuanc5diylw/spack-build-jnszqgt/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuan
             c5diylw/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnsz
             qgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjn
             sz24lmgkuanc5diylw/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkua
             nc5diylw/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqg
             tvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz
             24lmgkuanc5diylw/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5
             diylw/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-cu4nxypl5uk4h
             omfg3ptt627jiby56uy/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-xr2c
             2zv2tyjrcjsswj5qmcff7eb5cu2z/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -rsgojj25exjv3jqoqfdermlwanne7bhr/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/zz/zz_obj_list.c.o
              -MF CMakeFiles/zoltan.dir/zz/zz_obj_list.c.o.d -o CMakeFiles/zolt
             an.dir/zz/zz_obj_list.c.o -c /tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages
             /zoltan/src/zz/zz_obj_list.c
     3770    [ 27%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_partial_nodal_var.c.o
     3771    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfu
             sjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpd
             er/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jns
             zqgt -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgt
             vqfusjnsz24lmgkuanc5diylw/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-j
             nszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bxdl3xb5pujze
             72enxxcqxi7kwlbhkco/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-6fbdrfnho626mt337h2slbourr4uxp6a/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_partial_nodal_var.c.o -MF CMakeFile
             s/exodus.dir/src/deprecated/ex_put_partial_nodal_var.c.o.d -o CMak
             eFiles/exodus.dir/src/deprecated/ex_put_partial_nodal_var.c.o -c /
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjns
             z24lmgkuanc5diylw/spack-src/packages/seacas/libraries/exodus/src/d
             eprecated/ex_put_partial_nodal_var.c
     3772    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-sjn3dwyzk5ovaycpboqkc
             nfevfulf3yv/include/boost/math/special_functions/ellint_rj.hpp:22,
     3773                     from /tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/pamgen
             /rtcompiler/Registrar.C:14:
  >> 3774    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/boost-1.87.0-sjn3dwyzk5ovaycpboqkcnfevfulf3yv/include/bo
             ost/math/tools/config.hpp:683:10: fatal error: cuda/std/array: No 
             such file or directory
     3775      683 | #include <cuda/std/array>
     3776          |          ^~~~~~~~~~~~~~~~
     3777    compilation terminated.
  >> 3778    make[2]: *** [packages/pamgen/src/CMakeFiles/pamgen.dir/build.make
             :558: packages/pamgen/src/CMakeFiles/pamgen.dir/__/rtcompiler/Regi
             strar.C.o] Error 1
     3779    make[2]: *** Waiting for unfinished jobs....
     3780    [ 27%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_partial_node_num_map.c.o
     3781    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfu
             sjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpd
             er/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jns
             zqgt -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgt
             vqfusjnsz24lmgkuanc5diylw/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-j
             nszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bxdl3xb5pujze
             72enxxcqxi7kwlbhkco/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-6fbdrfnho626mt337h2slbourr4uxp6a/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_partial_node_num_map.c.o -MF CMakeF
             iles/exodus.dir/src/deprecated/ex_put_partial_node_num_map.c.o.d -
             o CMakeFiles/exodus.dir/src/deprecated/ex_put_partial_node_num_map
             .c.o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqg
             tvqfusjnsz24lmgkuanc5diylw/spack-src/packages/seacas/libraries/exo
             dus/src/deprecated/ex_put_partial_node_num_map.c
     3782    [ 27%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /zz/zz_rand.c.o
     3783    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfu
             sjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpder/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lm
             gkuanc5diylw/spack-build-jnszqgt/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuan
             c5diylw/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnsz
             qgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjn
             sz24lmgkuanc5diylw/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkua
             nc5diylw/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqg
             tvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz
             24lmgkuanc5diylw/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5
             diylw/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-cu4nxypl5uk4h
             omfg3ptt627jiby56uy/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-xr2c
             2zv2tyjrcjsswj5qmcff7eb5cu2z/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -rsgojj25exjv3jqoqfdermlwanne7bhr/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/zz/zz_rand.c.o -MF
              CMakeFiles/zoltan.dir/zz/zz_rand.c.o.d -o CMakeFiles/zoltan.dir/z
             z/zz_rand.c.o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/zoltan/src/
             zz/zz_rand.c
     3784    [ 27%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_partial_node_set.c.o

     ...

     3957    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfu
             sjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/seacas/applicat
             ions/exodiff && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf
             4xpder/bin/mpicc  -I/tmp/hansen/spack-stage/spack-stage-trilinos-1
             5.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt -I/tmp/
             hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24l
             mgkuanc5diylw/spack-src/packages/seacas/applications/exodiff -I/tm
             p/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz2
             4lmgkuanc5diylw/spack-src/packages/seacas/libraries/exodus/include
              -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfu
             sjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/seacas/librarie
             s/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jns
             zqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/seacas/libraries/
             suplib_c -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jns
             zqgtvqfusjnsz24lmgkuanc5diylw/spack-src/packages/seacas/libraries/
             suplib_cpp -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bxdl3xb5pujze72enxxcq
             xi7kwlbhkco/include -isystem /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-6fbd
             rfnho626mt337h2slbourr4uxp6a/include -O2 -g -DNDEBUG -MD -MT packa
             ges/seacas/applications/exodiff/CMakeFiles/test_generate_exo_files
             .dir/test_generate_exo_files.c.o -MF CMakeFiles/test_generate_exo_
             files.dir/test_generate_exo_files.c.o.d -o CMakeFiles/test_generat
             e_exo_files.dir/test_generate_exo_files.c.o -c /tmp/hansen/spack-s
             tage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/
             spack-src/packages/seacas/applications/exodiff/test_generate_exo_f
             iles.c
     3958    [ 27%] Building CXX object packages/seacas/applications/epu/CMakeF
             iles/epu.dir/EP_ParallelDisks.C.o
     3959    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfu
             sjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpd
             er/bin/mpic++  -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgk
             uanc5diylw/spack-src/packages/seacas/applications/epu -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkua
             nc5diylw/spack-src/packages/seacas/libraries/exodus/include -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24
             lmgkuanc5diylw/spack-build-jnszqgt/packages/seacas/libraries/exodu
             s -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqf
             usjnsz24lmgkuanc5diylw/spack-src/packages/seacas/libraries/suplib_
             c -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqf
             usjnsz24lmgkuanc5diylw/spack-src/packages/seacas/libraries/suplib_
             cpp -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bxdl3xb5pujze72enxxcqxi7kwlb
             hkco/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-6fbdrfnho62
             6mt337h2slbourr4uxp6a/include -march=skylake-avx512 -mtune=skylake
             -avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_86  
             -O2 -g -DNDEBUG -std=c++17 -MD -MT packages/seacas/applications/ep
             u/CMakeFiles/epu.dir/EP_ParallelDisks.C.o -MF CMakeFiles/epu.dir/E
             P_ParallelDisks.C.o.d -o CMakeFiles/epu.dir/EP_ParallelDisks.C.o -
             c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfus
             jnsz24lmgkuanc5diylw/spack-src/packages/seacas/applications/epu/EP
             _ParallelDisks.C
     3960    [ 27%] Linking CXX executable test_generate_exo_files
     3961    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfu
             sjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/seacas/applicat
             ions/exodiff && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/cmake-3.31.4-3rrnouhgfahdji3t6n4fjn5ufqb
             byqmi/bin/cmake -E cmake_link_script CMakeFiles/test_generate_exo_
             files.dir/link.txt --verbose=1
     3962    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt
             '
  >> 3963    make[1]: *** [CMakeFiles/Makefile2:9020: packages/pamgen/src/CMake
             Files/pamgen.dir/all] Error 2
     3964    make[1]: *** Waiting for unfinished jobs....
     3965    [ 27%] Building CXX object packages/seacas/applications/epu/CMakeF
             iles/epu.dir/EP_SystemInterface.C.o
     3966    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfu
             sjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpd
             er/bin/mpic++  -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgk
             uanc5diylw/spack-src/packages/seacas/applications/epu -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkua
             nc5diylw/spack-src/packages/seacas/libraries/exodus/include -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24
             lmgkuanc5diylw/spack-build-jnszqgt/packages/seacas/libraries/exodu
             s -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqf
             usjnsz24lmgkuanc5diylw/spack-src/packages/seacas/libraries/suplib_
             c -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqf
             usjnsz24lmgkuanc5diylw/spack-src/packages/seacas/libraries/suplib_
             cpp -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bxdl3xb5pujze72enxxcqxi7kwlb
             hkco/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-6fbdrfnho62
             6mt337h2slbourr4uxp6a/include -march=skylake-avx512 -mtune=skylake
             -avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_86  
             -O2 -g -DNDEBUG -std=c++17 -MD -MT packages/seacas/applications/ep
             u/CMakeFiles/epu.dir/EP_SystemInterface.C.o -MF CMakeFiles/epu.dir
             /EP_SystemInterface.C.o.d -o CMakeFiles/epu.dir/EP_SystemInterface
             .C.o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqg
             tvqfusjnsz24lmgkuanc5diylw/spack-src/packages/seacas/applications/
             epu/EP_SystemInterface.C
     3967    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpder/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -Wl,--depen
             dency-file=CMakeFiles/test_generate_exo_files.dir/link.d CMakeFile
             s/test_generate_exo_files.dir/test_generate_exo_files.c.o -o test_
             generate_exo_files  -Wl,-rpath,/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnsz
             qgt/packages/seacas/libraries/exodus:/projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bxdl
             3xb5pujze72enxxcqxi7kwlbhkco/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-
             6fbdrfnho626mt337h2slbourr4uxp6a/lib:/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-buil
             d-jnszqgt/packages/seacas/libraries/suplib_c:/tmp/hansen/spack-sta
             ge/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/sp
             ack-build-jnszqgt/packages/seacas/libraries/suplib_cpp ../../libra
             ries/exodus/libexodus.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bxdl3xb5puj
             ze72enxxcqxi7kwlbhkco/lib/libnetcdf.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1
             .14.0-6fbdrfnho626mt337h2slbourr4uxp6a/lib/libpnetcdf.so ../../lib
             raries/suplib_c/libsuplib_c.so.15.0 ../../libraries/suplib_cpp/lib
             suplib_cpp.so.15.0
     3968    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt
             '
     3969    [ 27%] Built target test_generate_exo_files

     ...

     4077    [ 27%] Linking CXX executable epu
     4078    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfu
             sjnsz24lmgkuanc5diylw/spack-build-jnszqgt/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/cmake-3.31.4-3rrnouhgfahdji3t6n4fjn5ufqbbyqm
             i/bin/cmake -E cmake_link_script CMakeFiles/epu.dir/link.txt --ver
             bose=1
     4079    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.6-gcdlxa3tf2ecdqsnnmqiqhfidf4xpder/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -Wl,--depen
             dency-file=CMakeFiles/epu.dir/link.d CMakeFiles/epu.dir/EP_ExodusF
             ile.C.o CMakeFiles/epu.dir/EP_Internals.C.o CMakeFiles/epu.dir/EP_
             ParallelDisks.C.o CMakeFiles/epu.dir/EP_SystemInterface.C.o CMakeF
             iles/epu.dir/epu.C.o -o epu  -Wl,-rpath,/tmp/hansen/spack-stage/sp
             ack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-b
             uild-jnszqgt/packages/seacas/libraries/exodus:/projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4
             .9.2-bxdl3xb5pujze72enxxcqxi7kwlbhkco/lib:/projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcd
             f-1.14.0-6fbdrfnho626mt337h2slbourr4uxp6a/lib:/tmp/hansen/spack-st
             age/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/s
             pack-build-jnszqgt/packages/seacas/libraries/suplib_c:/tmp/hansen/
             spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc
             5diylw/spack-build-jnszqgt/packages/seacas/libraries/suplib_cpp: .
             ./../libraries/exodus/libexodus.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-b
             xdl3xb5pujze72enxxcqxi7kwlbhkco/lib/libnetcdf.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/paralle
             l-netcdf-1.14.0-6fbdrfnho626mt337h2slbourr4uxp6a/lib/libpnetcdf.so
              ../../libraries/suplib_c/libsuplib_c.so.15.0 ../../libraries/supl
             ib_cpp/libsuplib_cpp.so.15.0
     4080    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt
             '
     4081    [ 27%] Built target epu
     4082    make[1]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-jnszqgt
             '
  >> 4083    make: *** [Makefile:169: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw/spack-build-out.txt

==> Warning: Skipping build of platoengine-develop-erthjkltsae6o3qdyisljusr5tflipoa since trilinos-15.0.0-jnszqgtvqfusjnsz24lmgkuanc5diylw failed
==> Warning: Skipping build of platoanalyze-develop-yky2tdwgarlhtotdvkuye45qbqyq4yin since platoengine-develop-erthjkltsae6o3qdyisljusr5tflipoa failed
==> Warning: Skipping build of morphormtests-main-lm5ycp7sku3ohyga4gjmevxffoxbaq6p since platoanalyze-develop-yky2tdwgarlhtotdvkuye45qbqyq4yin failed
==> Installing py-pyproject-metadata-0.7.1-o4h3kqbgsuuqleh6d7o2htyewveoi36l [88/94]
==> No binary for py-pyproject-metadata-0.7.1-o4h3kqbgsuuqleh6d7o2htyewveoi36l found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-o4h3kqbgsuuqleh6d7o2htyewveoi36l
  Stage: 0.01s.  Install: 0.58s.  Post-install: 0.02s.  Total: 0.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-o4h3kqbgsuuqleh6d7o2htyewveoi36l
==> Installing py-meson-python-0.16.0-nep53hg6pzfwj6rcu36bh67edzrvzpos [89/94]
==> No binary for py-meson-python-0.16.0-nep53hg6pzfwj6rcu36bh67edzrvzpos found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-nep53hg6pzfwj6rcu36bh67edzrvzpos
  Stage: 0.01s.  Install: 0.91s.  Post-install: 0.02s.  Total: 1.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-nep53hg6pzfwj6rcu36bh67edzrvzpos
==> Installing py-numpy-2.2.0-nw53wfam6ndtc5pid3fw2gwlfiyzmghg [90/94]
==> No binary for py-numpy-2.2.0-nw53wfam6ndtc5pid3fw2gwlfiyzmghg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/14/140dd80ff8981a583a60980be1a655068f8adebf7a45a06a6858c873fcdcd4a0.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.0-nw53wfam6ndtc5pid3fw2gwlfiyzmghg
  Stage: 0.26s.  Install: 43.79s.  Post-install: 0.25s.  Total: 44.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-numpy-2.2.0-nw53wfam6ndtc5pid3fw2gwlfiyzmghg
==> Installing nlopt-2.9.1-6sbbiovtfw6sempaxidhoet6a4lwgcpp [91/94]
==> No binary for nlopt-2.9.1-6sbbiovtfw6sempaxidhoet6a4lwgcpp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-6sbbiovtfw6sempaxidhoet6a4lwgcpp
  Stage: 0.02s.  Cmake: 1.51s.  Build: 5.37s.  Install: 0.05s.  Post-install: 0.04s.  Total: 7.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nlopt-2.9.1-6sbbiovtfw6sempaxidhoet6a4lwgcpp
==> Error: morphormtests-main-lm5ycp7sku3ohyga4gjmevxffoxbaq6p: Package was not installed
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
