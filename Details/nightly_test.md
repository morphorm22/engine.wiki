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
+++ '[' -f /proc/1760950/exe ']'
++++ readlink /proc/1760950/exe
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
+ echo '{"schemaVersion":1,"label":"Today is","message":"Tue Feb 11 01:04:46 AM MST 2025","color":"blue"}'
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
 -   c2hdyd7  morphormtests@main%gcc@13.3.0+analyze_tests~cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   fzqkqxx      ^cmake@3.31.5%gcc@13.3.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   w4bnynb          ^curl@8.11.1%gcc@13.3.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   x7dcqf4              ^nghttp2@1.64.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   aq4foot                  ^diffutils@3.10%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   thztwxx              ^openssl@3.4.0%gcc@13.3.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   ydslefb                  ^ca-certificates-mozilla@2023-05-30%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   tvlsopq          ^ncurses@6.5%gcc@13.3.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   imt5cut          ^zlib-ng@2.2.3%gcc@13.3.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zuhwnqq      ^esp@121Lin%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   i757q4d          ^python@3.11.7%gcc@13.3.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   dscokky              ^bzip2@1.0.8%gcc@13.3.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   73fl5e2              ^expat@2.6.4%gcc@13.3.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   iqq2vt7                  ^libbsd@0.12.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   picurek                      ^libmd@1.0.4%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   llh7u7k              ^gdbm@1.23%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fnvzrz5              ^gettext@0.23.1%gcc@13.3.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kpxklne                  ^libiconv@1.17%gcc@13.3.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   fdagw6g                  ^libxml2@2.13.5%gcc@13.3.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   glpooix                  ^tar@1.35%gcc@13.3.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   4coi2uc                      ^pigz@2.8%gcc@13.3.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   xubuj6v              ^libffi@3.4.6%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6wbp4ig              ^libxcrypt@4.4.35%gcc@13.3.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   kxc6azv              ^readline@8.2%gcc@13.3.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   6yz6vzw              ^sqlite@3.46.0%gcc@13.3.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ynegtqv              ^util-linux-uuid@2.40.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zd6ydh6              ^xz@5.4.6%gcc@13.3.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   mpct5ld      ^gcc-runtime@13.3.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  k5mbueh      ^glibc@2.39%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wxj6mkg      ^gmake@4.4.1%gcc@13.3.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   fkjtty7      ^hdf5@1.12.2%gcc@13.3.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   6qir3d5          ^openmpi@5.0.6%gcc@13.3.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   thl2ilv              ^autoconf@2.72%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   4eoebi7                  ^m4@1.4.19%gcc@13.3.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   orr24of                      ^libsigsegv@2.14%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vllyz5b              ^automake@1.16.5%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   xfjrg7g              ^hwloc@2.11.1%gcc@13.3.0~cairo~cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   ts2wtyq                  ^libpciaccess@0.17%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   r7yobuw                      ^util-macros@1.20.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yuc7ceh              ^libevent@2.1.12%gcc@13.3.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mjmkrxg              ^libtool@2.4.7%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   frxayq3                  ^findutils@4.10.0%gcc@13.3.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   caypd47              ^numactl@2.0.18%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qlrsfbz              ^openssh@9.9p1%gcc@13.3.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ifhyxo6                  ^krb5@1.21.3%gcc@13.3.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   huqwmhp                      ^bison@3.8.2%gcc@13.3.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hq6iexy                  ^libedit@3.1-20240808%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fytoe6d              ^perl@5.40.0%gcc@13.3.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   utlwxgz                  ^berkeley-db@18.1.40%gcc@13.3.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   m553jo7              ^pmix@5.0.5%gcc@13.3.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   q7dpem4          ^pkgconf@2.3.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ltdakzf      ^numdiff@5.9.0%gcc@13.3.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7v4l5oa      ^platoanalyze@develop%gcc@13.3.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   aeqcqbg          ^arborx@v1.1%gcc@13.3.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   s6hqnxl          ^netlib-lapack@3.12.1%gcc@13.3.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake
 -   km3kjfy          ^trilinos@15.0.0%gcc@13.3.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   pauxfhj              ^cgns@4.5.0%gcc@13.3.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   2bn34ff              ^matio@1.5.26%gcc@13.3.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fqzzsxp              ^metis@5.1.0%gcc@13.3.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   5234rdi              ^netcdf-c@4.9.2%gcc@13.3.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   534m3bq                  ^c-blosc@1.21.5%gcc@13.3.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   z6m6quj                      ^lz4@1.10.0%gcc@13.3.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   uvyqcgb                      ^snappy@1.2.1%gcc@13.3.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   owdgqg6                  ^libaec@1.0.6%gcc@13.3.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   i5fqbue                  ^zstd@1.5.6%gcc@13.3.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   7whe7un              ^openblas@0.3.29%gcc@13.3.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   4wilz6s              ^parallel-netcdf@1.14.0%gcc@13.3.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jpf7aux              ^parmetis@4.0.3%gcc@13.3.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   i3dwko2              ^zlib@1.3.1%gcc@13.3.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   lqwc7mv      ^platoengine@develop%gcc@13.3.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   qe7cdbg          ^boost@1.87.0%gcc@13.3.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   yssyj5t          ^googletest@1.15.2%gcc@13.3.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   a55jl2c          ^ipopt@3.14.5%gcc@13.3.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lzcyuz5              ^Tpmumps@3.0.4%gcc@13.3.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rbw6u4x          ^jsoncpp@1.9.6%gcc@13.3.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   wnmwgtu          ^nlopt@2.9.1%gcc@13.3.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   u5atfzk              ^python-venv@1.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   7o653qd              ^swig@4.1.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ncw6z2e                  ^pcre2@10.44%gcc@13.3.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vnxsidq          ^py-numpy@2.2.2%gcc@13.3.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   skfcvvv              ^py-cython@3.0.11%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   4nejjeg                  ^py-setuptools@75.8.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   flimlul              ^py-meson-python@0.16.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   ihzyqsl                  ^meson@1.5.1%gcc@13.3.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   vnpeyvp                      ^ninja@1.12.1%gcc@13.3.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   alzyubi                          ^re2c@3.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   32ex5av                  ^py-packaging@24.2%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   xez7zvr                      ^py-flit-core@3.9.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   wtinnev                  ^py-pyproject-metadata@0.7.1%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   heyhwxx              ^py-pip@24.3.1%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   t4btbsm              ^py-wheel@0.41.2%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.05s.  Total: 0.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gcc-runtime-13.3.0-mpct5ldlnow4qd7om77her2nyfmakwhk
==> Installing ca-certificates-mozilla-2023-05-30-ydslefbyqg5yymdsdlkd3h2qukiej2pv [3/91]
==> No binary for ca-certificates-mozilla-2023-05-30-ydslefbyqg5yymdsdlkd3h2qukiej2pv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-ydslefbyqg5yymdsdlkd3h2qukiej2pv
  Stage: 0.46s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ca-certificates-mozilla-2023-05-30-ydslefbyqg5yymdsdlkd3h2qukiej2pv
==> Installing boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya [4/91]
==> No binary for boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Fetching https://mirror.spack.io/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya
  Stage: 32.46s.  Install: 1m 5.02s.  Post-install: 2.14s.  Total: 1m 39.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.87.0-qe7cdbg5mxkciqmycssne3ibk3zljgya
==> Installing gmake-4.4.1-wxj6mkgxtmqxiykkwvmkolu35lnnj2jt [5/91]
==> No binary for gmake-4.4.1-wxj6mkgxtmqxiykkwvmkolu35lnnj2jt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wxj6mkgxtmqxiykkwvmkolu35lnnj2jt
  Stage: 0.75s.  Install: 9.12s.  Post-install: 0.01s.  Total: 9.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gmake-4.4.1-wxj6mkgxtmqxiykkwvmkolu35lnnj2jt
==> Installing xz-5.4.6-zd6ydh63xlhfguzfwkifncr3phoz4heq [6/91]
==> No binary for xz-5.4.6-zd6ydh63xlhfguzfwkifncr3phoz4heq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-zd6ydh63xlhfguzfwkifncr3phoz4heq
  Stage: 1.00s.  Autoreconf: 0.00s.  Configure: 4.79s.  Build: 2.76s.  Install: 0.77s.  Post-install: 0.04s.  Total: 9.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/xz-5.4.6-zd6ydh63xlhfguzfwkifncr3phoz4heq
==> Installing zlib-1.3.1-i3dwko2d7xnavqtd5vm2rrxja6cjck7j [7/91]
==> No binary for zlib-1.3.1-i3dwko2d7xnavqtd5vm2rrxja6cjck7j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-i3dwko2d7xnavqtd5vm2rrxja6cjck7j
  Stage: 1.13s.  Edit: 0.28s.  Build: 0.49s.  Install: 0.09s.  Post-install: 0.01s.  Total: 2.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-i3dwko2d7xnavqtd5vm2rrxja6cjck7j
==> Installing pkgconf-2.3.0-q7dpem4cwohlf4b55bjikxeorzuog3c4 [8/91]
==> No binary for pkgconf-2.3.0-q7dpem4cwohlf4b55bjikxeorzuog3c4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-q7dpem4cwohlf4b55bjikxeorzuog3c4
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 1.67s.  Build: 0.86s.  Install: 0.14s.  Post-install: 0.01s.  Total: 3.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pkgconf-2.3.0-q7dpem4cwohlf4b55bjikxeorzuog3c4
==> Installing zlib-ng-2.2.3-imt5cut7an2oqxso5foojiltru27hnfu [9/91]
==> No binary for zlib-ng-2.2.3-imt5cut7an2oqxso5foojiltru27hnfu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-imt5cut7an2oqxso5foojiltru27hnfu
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 2.40s.  Build: 1.09s.  Install: 0.07s.  Post-install: 0.01s.  Total: 4.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-ng-2.2.3-imt5cut7an2oqxso5foojiltru27hnfu
==> Installing numdiff-5.9.0-ltdakzfwgfzzoqv4gvdd2j6cx7j4acuk [10/91]
==> No binary for numdiff-5.9.0-ltdakzfwgfzzoqv4gvdd2j6cx7j4acuk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-ltdakzfwgfzzoqv4gvdd2j6cx7j4acuk
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 2.58s.  Build: 0.14s.  Install: 0.27s.  Post-install: 0.01s.  Total: 3.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numdiff-5.9.0-ltdakzfwgfzzoqv4gvdd2j6cx7j4acuk
==> Installing pcre2-10.44-ncw6z2efdnfqx6xirk7fsfsjbiv4eayf [11/91]
==> No binary for pcre2-10.44-ncw6z2efdnfqx6xirk7fsfsjbiv4eayf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-ncw6z2efdnfqx6xirk7fsfsjbiv4eayf
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 2.30s.  Build: 9.21s.  Install: 0.36s.  Post-install: 0.04s.  Total: 12.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pcre2-10.44-ncw6z2efdnfqx6xirk7fsfsjbiv4eayf
==> Installing libffi-3.4.6-xubuj6v7n6gmsi4gb2ighew7uykmt4ln [12/91]
==> No binary for libffi-3.4.6-xubuj6v7n6gmsi4gb2ighew7uykmt4ln found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-xubuj6v7n6gmsi4gb2ighew7uykmt4ln
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 2.66s.  Build: 1.03s.  Install: 0.16s.  Post-install: 0.01s.  Total: 4.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libffi-3.4.6-xubuj6v7n6gmsi4gb2ighew7uykmt4ln
==> Installing zstd-1.5.6-i5fqbuet7z6tkcawi7auwimdcosnq236 [13/91]
==> No binary for zstd-1.5.6-i5fqbuet7z6tkcawi7auwimdcosnq236 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-i5fqbuet7z6tkcawi7auwimdcosnq236
  Stage: 0.73s.  Edit: 0.00s.  Build: 0.00s.  Install: 15.24s.  Post-install: 0.01s.  Total: 16.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zstd-1.5.6-i5fqbuet7z6tkcawi7auwimdcosnq236
==> Installing util-macros-1.20.1-r7yobuwpcahvtdt2gcut5vo4hjwdgcyr [14/91]
==> No binary for util-macros-1.20.1-r7yobuwpcahvtdt2gcut5vo4hjwdgcyr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-r7yobuwpcahvtdt2gcut5vo4hjwdgcyr
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-macros-1.20.1-r7yobuwpcahvtdt2gcut5vo4hjwdgcyr
==> Installing libmd-1.0.4-picurek7dup5zd3mewrrscdumihgkqr6 [15/91]
==> No binary for libmd-1.0.4-picurek7dup5zd3mewrrscdumihgkqr6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-picurek7dup5zd3mewrrscdumihgkqr6
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 2.12s.  Build: 0.52s.  Install: 0.12s.  Post-install: 0.01s.  Total: 3.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libmd-1.0.4-picurek7dup5zd3mewrrscdumihgkqr6
==> Installing libiconv-1.17-kpxklnepuvgxjmwruzqqgn42vr6h2mbf [16/91]
==> No binary for libiconv-1.17-kpxklnepuvgxjmwruzqqgn42vr6h2mbf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-kpxklnepuvgxjmwruzqqgn42vr6h2mbf
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 8.23s.  Build: 7.61s.  Install: 0.38s.  Post-install: 0.03s.  Total: 17.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libiconv-1.17-kpxklnepuvgxjmwruzqqgn42vr6h2mbf
==> Installing lz4-1.10.0-z6m6quj65dhkgcvuzdv6pyg7j56ilzis [17/91]
==> No binary for lz4-1.10.0-z6m6quj65dhkgcvuzdv6pyg7j56ilzis found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-z6m6quj65dhkgcvuzdv6pyg7j56ilzis
  Stage: 0.43s.  Edit: 0.00s.  Build: 7.45s.  Install: 0.06s.  Post-install: 0.01s.  Total: 7.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/lz4-1.10.0-z6m6quj65dhkgcvuzdv6pyg7j56ilzis
==> Installing berkeley-db-18.1.40-utlwxgzwjaun4osudyj5y3cb24fdv3c7 [18/91]
==> No binary for berkeley-db-18.1.40-utlwxgzwjaun4osudyj5y3cb24fdv3c7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-utlwxgzwjaun4osudyj5y3cb24fdv3c7
  Stage: 4.77s.  Autoreconf: 0.00s.  Configure: 8.01s.  Build: 5.78s.  Install: 0.24s.  Post-install: 0.02s.  Total: 18.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/berkeley-db-18.1.40-utlwxgzwjaun4osudyj5y3cb24fdv3c7
==> Installing libsigsegv-2.14-orr24ofddinrzbaeft3zvrlelor64ipt [19/91]
==> No binary for libsigsegv-2.14-orr24ofddinrzbaeft3zvrlelor64ipt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-orr24ofddinrzbaeft3zvrlelor64ipt
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 2.60s.  Build: 0.46s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libsigsegv-2.14-orr24ofddinrzbaeft3zvrlelor64ipt
==> Installing openblas-0.3.29-7whe7unkohcsxoun2l5uguzu32rebtwl [20/91]
==> No binary for openblas-0.3.29-7whe7unkohcsxoun2l5uguzu32rebtwl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-7whe7unkohcsxoun2l5uguzu32rebtwl
  Stage: 4.15s.  Edit: 0.00s.  Build: 3m 46.95s.  Install: 1.58s.  Post-install: 0.10s.  Total: 3m 52.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.29-7whe7unkohcsxoun2l5uguzu32rebtwl
==> Installing util-linux-uuid-2.40.2-ynegtqv5vfonvskvz2dg4gwufbj7lpuw [21/91]
==> No binary for util-linux-uuid-2.40.2-ynegtqv5vfonvskvz2dg4gwufbj7lpuw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-ynegtqv5vfonvskvz2dg4gwufbj7lpuw
  Stage: 3.26s.  Autoreconf: 0.00s.  Configure: 10.09s.  Build: 0.58s.  Install: 0.27s.  Post-install: 0.03s.  Total: 14.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-linux-uuid-2.40.2-ynegtqv5vfonvskvz2dg4gwufbj7lpuw
==> Installing ncurses-6.5-tvlsopqlyh32smo7ionsauxsoracjpxz [22/91]
==> No binary for ncurses-6.5-tvlsopqlyh32smo7ionsauxsoracjpxz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-tvlsopqlyh32smo7ionsauxsoracjpxz
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 20.08s.  Build: 14.24s.  Install: 3.75s.  Post-install: 0.40s.  Total: 39.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ncurses-6.5-tvlsopqlyh32smo7ionsauxsoracjpxz
==> Installing pigz-2.8-4coi2ucmsjiaru5reolyvn5zh4bwlcqn [23/91]
==> No binary for pigz-2.8-4coi2ucmsjiaru5reolyvn5zh4bwlcqn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-4coi2ucmsjiaru5reolyvn5zh4bwlcqn
  Stage: 0.34s.  Edit: 0.00s.  Build: 1.30s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pigz-2.8-4coi2ucmsjiaru5reolyvn5zh4bwlcqn
==> Installing swig-4.1.1-7o653qdon2pe75rghzmjxc5d6a4goskk [24/91]
==> No binary for swig-4.1.1-7o653qdon2pe75rghzmjxc5d6a4goskk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-7o653qdon2pe75rghzmjxc5d6a4goskk
  Stage: 1.61s.  Autoreconf: 0.00s.  Configure: 3.77s.  Build: 3.67s.  Install: 1.88s.  Post-install: 0.11s.  Total: 11.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/swig-4.1.1-7o653qdon2pe75rghzmjxc5d6a4goskk
==> Installing libpciaccess-0.17-ts2wtyqpblyuuaakbltfhydk7ijzw6aa [25/91]
==> No binary for libpciaccess-0.17-ts2wtyqpblyuuaakbltfhydk7ijzw6aa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-ts2wtyqpblyuuaakbltfhydk7ijzw6aa
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 2.60s.  Build: 0.70s.  Install: 0.11s.  Post-install: 0.01s.  Total: 3.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libpciaccess-0.17-ts2wtyqpblyuuaakbltfhydk7ijzw6aa
==> Installing libbsd-0.12.2-iqq2vt7yvpx76v2ktvsrairnixnyeexx [26/91]
==> No binary for libbsd-0.12.2-iqq2vt7yvpx76v2ktvsrairnixnyeexx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-iqq2vt7yvpx76v2ktvsrairnixnyeexx
  Stage: 5.57s.  Autoreconf: 0.00s.  Configure: 3.86s.  Build: 1.07s.  Install: 0.19s.  Post-install: 0.04s.  Total: 10.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libbsd-0.12.2-iqq2vt7yvpx76v2ktvsrairnixnyeexx
==> Installing libxml2-2.13.5-fdagw6g5gjltm5hd2af4on5s45k7megk [27/91]
==> No binary for libxml2-2.13.5-fdagw6g5gjltm5hd2af4on5s45k7megk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-fdagw6g5gjltm5hd2af4on5s45k7megk/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-fdagw6g5gjltm5hd2af4on5s45k7megk/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-fdagw6g5gjltm5hd2af4on5s45k7megk
  Stage: 1.67s.  Autoreconf: 0.00s.  Configure: 2.33s.  Build: 5.55s.  Install: 0.18s.  Post-install: 0.03s.  Total: 9.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxml2-2.13.5-fdagw6g5gjltm5hd2af4on5s45k7megk
==> Installing diffutils-3.10-aq4footais333rtkkejzm4zrqek6ebar [28/91]
==> No binary for diffutils-3.10-aq4footais333rtkkejzm4zrqek6ebar found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-aq4footais333rtkkejzm4zrqek6ebar
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 18.12s.  Build: 1.46s.  Install: 0.33s.  Post-install: 0.02s.  Total: 20.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/diffutils-3.10-aq4footais333rtkkejzm4zrqek6ebar
==> Installing readline-8.2-kxc6azviq6lm6gslz5dkhwuj3fhxcphz [29/91]
==> No binary for readline-8.2-kxc6azviq6lm6gslz5dkhwuj3fhxcphz found: installing from source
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
==> readline: Successfully installed readline-8.2-kxc6azviq6lm6gslz5dkhwuj3fhxcphz
  Stage: 3.53s.  Autoreconf: 0.00s.  Configure: 3.43s.  Build: 1.18s.  Install: 0.09s.  Post-install: 0.02s.  Total: 8.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/readline-8.2-kxc6azviq6lm6gslz5dkhwuj3fhxcphz
==> Installing libedit-3.1-20240808-hq6iexyviwb2vwjnim2u4yuv2vijtd7w [30/91]
==> No binary for libedit-3.1-20240808-hq6iexyviwb2vwjnim2u4yuv2vijtd7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-hq6iexyviwb2vwjnim2u4yuv2vijtd7w
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 3.24s.  Build: 1.71s.  Install: 0.15s.  Post-install: 0.01s.  Total: 5.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libedit-3.1-20240808-hq6iexyviwb2vwjnim2u4yuv2vijtd7w
==> Installing expat-2.6.4-73fl5e2eabvyv26zfez4l7px6lxd55v7 [31/91]
==> No binary for expat-2.6.4-73fl5e2eabvyv26zfez4l7px6lxd55v7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-73fl5e2eabvyv26zfez4l7px6lxd55v7
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 2.90s.  Build: 3.62s.  Install: 0.17s.  Post-install: 0.01s.  Total: 7.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/expat-2.6.4-73fl5e2eabvyv26zfez4l7px6lxd55v7
==> Installing hwloc-2.11.1-xfjrg7gfkusg2os2a7qcmmqel74kgqlg [32/91]
==> No binary for hwloc-2.11.1-xfjrg7gfkusg2os2a7qcmmqel74kgqlg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-xfjrg7gfkusg2os2a7qcmmqel74kgqlg
  Stage: 1.24s.  Autoreconf: 0.00s.  Configure: 7.42s.  Build: 5.86s.  Install: 0.45s.  Post-install: 0.09s.  Total: 15.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-xfjrg7gfkusg2os2a7qcmmqel74kgqlg
==> Installing m4-1.4.19-4eoebi7h7axb6t56ifmflrtwwgopvwor [33/91]
==> No binary for m4-1.4.19-4eoebi7h7axb6t56ifmflrtwwgopvwor found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-4eoebi7h7axb6t56ifmflrtwwgopvwor
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 22.00s.  Build: 3.26s.  Install: 0.38s.  Post-install: 0.02s.  Total: 26.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/m4-1.4.19-4eoebi7h7axb6t56ifmflrtwwgopvwor
==> Installing nghttp2-1.64.0-x7dcqf4iazfcxro6rhjzptt3rhjviqet [34/91]
==> No binary for nghttp2-1.64.0-x7dcqf4iazfcxro6rhjzptt3rhjviqet found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-x7dcqf4iazfcxro6rhjzptt3rhjviqet
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 6.02s.  Build: 2.62s.  Install: 0.18s.  Post-install: 0.01s.  Total: 9.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nghttp2-1.64.0-x7dcqf4iazfcxro6rhjzptt3rhjviqet
==> Installing bzip2-1.0.8-dscokkyspkaujwkegqqhvsie63xznynq [35/91]
==> No binary for bzip2-1.0.8-dscokkyspkaujwkegqqhvsie63xznynq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-dscokkyspkaujwkegqqhvsie63xznynq
  Stage: 0.52s.  Install: 1.76s.  Post-install: 0.01s.  Total: 2.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bzip2-1.0.8-dscokkyspkaujwkegqqhvsie63xznynq
==> Installing sqlite-3.46.0-6yz6vzwxgyjmnur5ne3fqtwlosturied [36/91]
==> No binary for sqlite-3.46.0-6yz6vzwxgyjmnur5ne3fqtwlosturied found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-6yz6vzwxgyjmnur5ne3fqtwlosturied
  Stage: 0.95s.  Autoreconf: 0.00s.  Configure: 2.06s.  Build: 1m 6.27s.  Install: 0.13s.  Post-install: 0.04s.  Total: 1m 9.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/sqlite-3.46.0-6yz6vzwxgyjmnur5ne3fqtwlosturied
==> Installing gdbm-1.23-llh7u7kmdyf2zaldmufm66mm576rztlg [37/91]
==> No binary for gdbm-1.23-llh7u7kmdyf2zaldmufm66mm576rztlg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-llh7u7kmdyf2zaldmufm66mm576rztlg
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 2.76s.  Build: 1.65s.  Install: 0.37s.  Post-install: 0.02s.  Total: 5.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gdbm-1.23-llh7u7kmdyf2zaldmufm66mm576rztlg
==> Installing bison-3.8.2-huqwmhpqajqctulpvhceibl4aqobqsrs [38/91]
==> No binary for bison-3.8.2-huqwmhpqajqctulpvhceibl4aqobqsrs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-huqwmhpqajqctulpvhceibl4aqobqsrs
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 17.25s.  Build: 1.68s.  Install: 0.63s.  Post-install: 0.05s.  Total: 20.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bison-3.8.2-huqwmhpqajqctulpvhceibl4aqobqsrs
==> Installing tar-1.35-glpooix4zhae3ccutoxsd67ezeeeargv [39/91]
==> No binary for tar-1.35-glpooix4zhae3ccutoxsd67ezeeeargv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-glpooix4zhae3ccutoxsd67ezeeeargv
  Stage: 1.10s.  Autoreconf: 0.00s.  Configure: 21.51s.  Build: 2.30s.  Install: 0.29s.  Post-install: 0.01s.  Total: 25.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tar-1.35-glpooix4zhae3ccutoxsd67ezeeeargv
==> Installing perl-5.40.0-fytoe6demmvnmgh5zkr5wwh2maf7gyb3 [40/91]
==> No binary for perl-5.40.0-fytoe6demmvnmgh5zkr5wwh2maf7gyb3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-fytoe6demmvnmgh5zkr5wwh2maf7gyb3/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-fytoe6demmvnmgh5zkr5wwh2maf7gyb3/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-fytoe6demmvnmgh5zkr5wwh2maf7gyb3
  Stage: 4.09s.  Configure: 34.26s.  Build: 25.93s.  Install: 15.35s.  Post-install: 0.44s.  Total: 1m 20.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/perl-5.40.0-fytoe6demmvnmgh5zkr5wwh2maf7gyb3
==> Installing gettext-0.23.1-fnvzrz55ruybzqgegyp7rjtmnyt3l3x3 [41/91]
==> No binary for gettext-0.23.1-fnvzrz55ruybzqgegyp7rjtmnyt3l3x3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-fnvzrz55ruybzqgegyp7rjtmnyt3l3x3
  Stage: 2.55s.  Autoreconf: 0.00s.  Configure: 1m 19.83s.  Build: 1m 20.85s.  Install: 7.73s.  Post-install: 0.30s.  Total: 2m 51.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gettext-0.23.1-fnvzrz55ruybzqgegyp7rjtmnyt3l3x3
==> Installing openssl-3.4.0-thztwxxtaxtkow7ehzfwwkqa42idhmlw [42/91]
==> No binary for openssl-3.4.0-thztwxxtaxtkow7ehzfwwkqa42idhmlw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-thztwxxtaxtkow7ehzfwwkqa42idhmlw
  Stage: 3.12s.  Install: 34.05s.  Post-install: 0.05s.  Total: 37.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssl-3.4.0-thztwxxtaxtkow7ehzfwwkqa42idhmlw
==> Installing libxcrypt-4.4.35-6wbp4igazq2bfr2xevkrd4zvg3lhezcp [43/91]
==> No binary for libxcrypt-4.4.35-6wbp4igazq2bfr2xevkrd4zvg3lhezcp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-6wbp4igazq2bfr2xevkrd4zvg3lhezcp
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 3.08s.  Build: 1.64s.  Install: 0.13s.  Post-install: 0.02s.  Total: 5.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxcrypt-4.4.35-6wbp4igazq2bfr2xevkrd4zvg3lhezcp
==> Installing autoconf-2.72-thl2ilv7viwe4wiykcd7th3exghp3jhr [44/91]
==> No binary for autoconf-2.72-thl2ilv7viwe4wiykcd7th3exghp3jhr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-thl2ilv7viwe4wiykcd7th3exghp3jhr
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.13s.  Install: 0.07s.  Post-install: 0.03s.  Total: 2.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/autoconf-2.72-thl2ilv7viwe4wiykcd7th3exghp3jhr
==> Installing findutils-4.10.0-frxayq3hxvev5c35e2mswhbnnsat2lnc [45/91]
==> No binary for findutils-4.10.0-frxayq3hxvev5c35e2mswhbnnsat2lnc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-frxayq3hxvev5c35e2mswhbnnsat2lnc
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 26.10s.  Build: 2.78s.  Install: 0.78s.  Post-install: 0.03s.  Total: 30.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/findutils-4.10.0-frxayq3hxvev5c35e2mswhbnnsat2lnc
==> Installing libevent-2.1.12-yuc7ceh6yfjfnjw7ppplciiy53bkbjsp [46/91]
==> No binary for libevent-2.1.12-yuc7ceh6yfjfnjw7ppplciiy53bkbjsp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-yuc7ceh6yfjfnjw7ppplciiy53bkbjsp
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 6.47s.  Build: 3.26s.  Install: 0.32s.  Post-install: 0.03s.  Total: 10.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libevent-2.1.12-yuc7ceh6yfjfnjw7ppplciiy53bkbjsp
==> Installing curl-8.11.1-w4bnynbyhcaha4kodxuaegk2qon5eyy2 [47/91]
==> No binary for curl-8.11.1-w4bnynbyhcaha4kodxuaegk2qon5eyy2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-w4bnynbyhcaha4kodxuaegk2qon5eyy2
  Stage: 1.33s.  Autoreconf: 0.00s.  Configure: 11.28s.  Build: 5.31s.  Install: 0.38s.  Post-install: 0.02s.  Total: 18.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/curl-8.11.1-w4bnynbyhcaha4kodxuaegk2qon5eyy2
==> Installing python-3.11.7-i757q4dycmnba36drbsy345u365awrny [48/91]
==> No binary for python-3.11.7-i757q4dycmnba36drbsy345u365awrny found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-i757q4dycmnba36drbsy345u365awrny
  Stage: 3.99s.  Configure: 20.03s.  Build: 19.68s.  Install: 4.60s.  Post-install: 1.20s.  Total: 49.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/python-3.11.7-i757q4dycmnba36drbsy345u365awrny
==> Installing automake-1.16.5-vllyz5br6rj5bhewfozajxgd5vus2u66 [49/91]
==> No binary for automake-1.16.5-vllyz5br6rj5bhewfozajxgd5vus2u66 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-vllyz5br6rj5bhewfozajxgd5vus2u66
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 1.27s.  Build: 0.23s.  Install: 0.10s.  Post-install: 0.03s.  Total: 2.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/automake-1.16.5-vllyz5br6rj5bhewfozajxgd5vus2u66
==> Installing krb5-1.21.3-ifhyxo6qvhv4xfyl7vt6k6gc3rd6otlq [50/91]
==> No binary for krb5-1.21.3-ifhyxo6qvhv4xfyl7vt6k6gc3rd6otlq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-ifhyxo6qvhv4xfyl7vt6k6gc3rd6otlq
  Stage: 1.65s.  Autoreconf: 0.00s.  Configure: 8.18s.  Build: 10.66s.  Install: 0.60s.  Post-install: 0.05s.  Total: 21.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/krb5-1.21.3-ifhyxo6qvhv4xfyl7vt6k6gc3rd6otlq
==> Installing libtool-2.4.7-mjmkrxg4mkpw7vtrw2peazl46zsiz3sy [51/91]
==> No binary for libtool-2.4.7-mjmkrxg4mkpw7vtrw2peazl46zsiz3sy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-mjmkrxg4mkpw7vtrw2peazl46zsiz3sy
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 3.61s.  Build: 0.98s.  Install: 0.22s.  Post-install: 0.02s.  Total: 5.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libtool-2.4.7-mjmkrxg4mkpw7vtrw2peazl46zsiz3sy
==> Installing pmix-5.0.5-m553jo7mmczgyzeqxa2d7fsbl57yc2kb [52/91]
==> No binary for pmix-5.0.5-m553jo7mmczgyzeqxa2d7fsbl57yc2kb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-m553jo7mmczgyzeqxa2d7fsbl57yc2kb
  Stage: 2.45s.  Autoreconf: 0.00s.  Configure: 12.54s.  Build: 42.41s.  Install: 1.80s.  Post-install: 0.09s.  Total: 59.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pmix-5.0.5-m553jo7mmczgyzeqxa2d7fsbl57yc2kb
==> Installing cmake-3.31.5-fzqkqxx52iydclkvxm5t23aozj7zobej [53/91]
==> No binary for cmake-3.31.5-fzqkqxx52iydclkvxm5t23aozj7zobej found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/66/66fb53a145648be56b46fa9e8ccade3a4d0dfc92e401e52ce76bdad1fea43d27.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.5-fzqkqxx52iydclkvxm5t23aozj7zobej
  Stage: 2.55s.  Bootstrap: 42.80s.  Build: 1m 52.07s.  Install: 2.21s.  Post-install: 1.90s.  Total: 2m 41.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cmake-3.31.5-fzqkqxx52iydclkvxm5t23aozj7zobej
==> Installing re2c-3.1-alzyubisngauulu3i2bjy5utvfuw4hbv [54/91]
==> No binary for re2c-3.1-alzyubisngauulu3i2bjy5utvfuw4hbv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-alzyubisngauulu3i2bjy5utvfuw4hbv
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 2.42s.  Build: 15.10s.  Install: 0.21s.  Post-install: 0.10s.  Total: 18.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/re2c-3.1-alzyubisngauulu3i2bjy5utvfuw4hbv
==> Installing esp-121Lin-zuhwnqqrvacm2eecqan7oz6zeqked3t4 [55/91]
==> No binary for esp-121Lin-zuhwnqqrvacm2eecqan7oz6zeqked3t4 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-zuhwnqqrvacm2eecqan7oz6zeqked3t4
  Stage: 53.78s.  Install: 0.34s.  Post-install: 0.86s.  Total: 55.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/esp-121Lin-zuhwnqqrvacm2eecqan7oz6zeqked3t4
==> Installing python-venv-1.0-u5atfzk7smknj5mwnpc2eak5jtas5qfg [56/91]
==> No binary for python-venv-1.0-u5atfzk7smknj5mwnpc2eak5jtas5qfg found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-u5atfzk7smknj5mwnpc2eak5jtas5qfg
  Stage: 0.00s.  Install: 0.04s.  Post-install: 0.02s.  Total: 0.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/python-venv-1.0-u5atfzk7smknj5mwnpc2eak5jtas5qfg
==> Installing openssh-9.9p1-qlrsfbzk5uwiukomukkigakzuu5pjezh [57/91]
==> No binary for openssh-9.9p1-qlrsfbzk5uwiukomukkigakzuu5pjezh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-qlrsfbzk5uwiukomukkigakzuu5pjezh
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 21.62s.  Build: 3.30s.  Install: 0.30s.  Post-install: 0.03s.  Total: 26.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssh-9.9p1-qlrsfbzk5uwiukomukkigakzuu5pjezh
==> Installing numactl-2.0.18-caypd47nimbsbbu3rszltlqskkglp3h4 [58/91]
==> No binary for numactl-2.0.18-caypd47nimbsbbu3rszltlqskkglp3h4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-caypd47nimbsbbu3rszltlqskkglp3h4
  Stage: 0.42s.  Autoreconf: 3.18s.  Configure: 1.49s.  Build: 1.31s.  Install: 0.18s.  Post-install: 0.02s.  Total: 6.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numactl-2.0.18-caypd47nimbsbbu3rszltlqskkglp3h4
==> Installing arborx-v1.1-aeqcqbgcnuug6oa5kphvacong7aalltl [59/91]
==> No binary for arborx-v1.1-aeqcqbgcnuug6oa5kphvacong7aalltl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-aeqcqbgcnuug6oa5kphvacong7aalltl
  Stage: 0.41s.  Cmake: 0.15s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/arborx-v1.1-aeqcqbgcnuug6oa5kphvacong7aalltl
==> Installing libaec-1.0.6-owdgqg62dg6c77bn35rgux347jrny74f [60/91]
==> No binary for libaec-1.0.6-owdgqg62dg6c77bn35rgux347jrny74f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-owdgqg62dg6c77bn35rgux347jrny74f
  Stage: 0.74s.  Cmake: 0.29s.  Build: 0.64s.  Install: 0.05s.  Post-install: 0.02s.  Total: 1.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libaec-1.0.6-owdgqg62dg6c77bn35rgux347jrny74f
==> Installing snappy-1.2.1-uvyqcgbp6kzxn57je4zfx2xov2co77wg [61/91]
==> No binary for snappy-1.2.1-uvyqcgbp6kzxn57je4zfx2xov2co77wg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-uvyqcgbp6kzxn57je4zfx2xov2co77wg
  Stage: 0.55s.  Cmake: 1.84s.  Build: 1.40s.  Install: 0.03s.  Post-install: 0.02s.  Total: 3.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/snappy-1.2.1-uvyqcgbp6kzxn57je4zfx2xov2co77wg
==> Installing netlib-lapack-3.12.1-s6hqnxlbnkybh6kgwdefmvkrf6itpse4 [62/91]
==> No binary for netlib-lapack-3.12.1-s6hqnxlbnkybh6kgwdefmvkrf6itpse4 found: installing from source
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
==> netlib-lapack: Successfully installed netlib-lapack-3.12.1-s6hqnxlbnkybh6kgwdefmvkrf6itpse4
  Stage: 2.35s.  Cmake: 3.50s.  Build: 1m 12.81s.  Install: 0.76s.  Post-install: 0.08s.  Total: 1m 19.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netlib-lapack-3.12.1-s6hqnxlbnkybh6kgwdefmvkrf6itpse4
==> Installing googletest-1.15.2-yssyj5tjnb4pfj4ftpffwaqiwahp52ky [63/91]
==> No binary for googletest-1.15.2-yssyj5tjnb4pfj4ftpffwaqiwahp52ky found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-yssyj5tjnb4pfj4ftpffwaqiwahp52ky
  Stage: 0.77s.  Cmake: 0.29s.  Build: 12.07s.  Install: 0.05s.  Post-install: 0.03s.  Total: 13.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/googletest-1.15.2-yssyj5tjnb4pfj4ftpffwaqiwahp52ky
==> Installing metis-5.1.0-fqzzsxpxumv6yrjmoxvaf6qr2tuu5xx3 [64/91]
==> No binary for metis-5.1.0-fqzzsxpxumv6yrjmoxvaf6qr2tuu5xx3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-fqzzsxpxumv6yrjmoxvaf6qr2tuu5xx3
  Stage: 1.13s.  Cmake: 0.40s.  Build: 1.63s.  Install: 0.07s.  Post-install: 0.02s.  Total: 3.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-fqzzsxpxumv6yrjmoxvaf6qr2tuu5xx3
==> Installing jsoncpp-1.9.6-rbw6u4xbzzx5dj35t5ytyiu3dyycuga6 [65/91]
==> No binary for jsoncpp-1.9.6-rbw6u4xbzzx5dj35t5ytyiu3dyycuga6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-rbw6u4xbzzx5dj35t5ytyiu3dyycuga6
  Stage: 0.57s.  Cmake: 0.53s.  Build: 2.60s.  Install: 0.05s.  Post-install: 0.03s.  Total: 3.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/jsoncpp-1.9.6-rbw6u4xbzzx5dj35t5ytyiu3dyycuga6
==> Installing ninja-1.12.1-vnpeyvpcwbt33cjxe56dqy4dc2t6y6i4 [66/91]
==> No binary for ninja-1.12.1-vnpeyvpcwbt33cjxe56dqy4dc2t6y6i4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-vnpeyvpcwbt33cjxe56dqy4dc2t6y6i4/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-vnpeyvpcwbt33cjxe56dqy4dc2t6y6i4/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-vnpeyvpcwbt33cjxe56dqy4dc2t6y6i4
  Stage: 1.06s.  Configure: 17.74s.  Install: 0.01s.  Post-install: 0.03s.  Total: 18.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ninja-1.12.1-vnpeyvpcwbt33cjxe56dqy4dc2t6y6i4
==> Installing py-pip-24.3.1-heyhwxxpfdetnsd5b3v7v2it7zc2qpc7 [67/91]
==> No binary for py-pip-24.3.1-heyhwxxpfdetnsd5b3v7v2it7zc2qpc7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-heyhwxxpfdetnsd5b3v7v2it7zc2qpc7
  Stage: 0.90s.  Install: 1.65s.  Post-install: 0.13s.  Total: 2.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-pip-24.3.1-heyhwxxpfdetnsd5b3v7v2it7zc2qpc7
==> Installing openmpi-5.0.6-6qir3d5d4wk2s5htlrbzzuiruz6awxte [68/91]
==> No binary for openmpi-5.0.6-6qir3d5d4wk2s5htlrbzzuiruz6awxte found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-6qir3d5d4wk2s5htlrbzzuiruz6awxte
  Stage: 8.08s.  Autoreconf: 0.00s.  Configure: 53.05s.  Build: 1m 39.04s.  Install: 9.58s.  Post-install: 0.40s.  Total: 2m 50.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openmpi-5.0.6-6qir3d5d4wk2s5htlrbzzuiruz6awxte
==> Installing c-blosc-1.21.5-534m3bq7kpmtxoylf4jbbs4iieynui4g [69/91]
==> No binary for c-blosc-1.21.5-534m3bq7kpmtxoylf4jbbs4iieynui4g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-534m3bq7kpmtxoylf4jbbs4iieynui4g
  Stage: 0.87s.  Cmake: 0.22s.  Build: 0.76s.  Install: 0.04s.  Post-install: 0.02s.  Total: 1.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/c-blosc-1.21.5-534m3bq7kpmtxoylf4jbbs4iieynui4g
==> Installing Tpmumps-3.0.4-lzcyuz57yx3iume3ayid4fvu5mvlj4v5 [70/91]
==> No binary for Tpmumps-3.0.4-lzcyuz57yx3iume3ayid4fvu5mvlj4v5 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-lzcyuz57yx3iume3ayid4fvu5mvlj4v5
  Stage: 1.30s.  Autoreconf: 1.46s.  Configure: 2.29s.  Build: 12.55s.  Install: 0.08s.  Post-install: 0.02s.  Total: 17.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/Tpmumps-3.0.4-lzcyuz57yx3iume3ayid4fvu5mvlj4v5
==> Installing py-wheel-0.41.2-t4btbsmawkpyhbbtyngxaa4leblibmtu [71/91]
==> No binary for py-wheel-0.41.2-t4btbsmawkpyhbbtyngxaa4leblibmtu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-t4btbsmawkpyhbbtyngxaa4leblibmtu
  Stage: 0.41s.  Install: 0.36s.  Post-install: 0.03s.  Total: 0.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-wheel-0.41.2-t4btbsmawkpyhbbtyngxaa4leblibmtu
==> Installing py-setuptools-75.8.0-4nejjeg2glviq2bsc5mhwalid642ro5d [72/91]
==> No binary for py-setuptools-75.8.0-4nejjeg2glviq2bsc5mhwalid642ro5d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e3/e3982f444617239225d675215d51f6ba05f845d4eec313da4418fdbb56fb27e3.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-75.8.0-4nejjeg2glviq2bsc5mhwalid642ro5d
  Stage: 0.86s.  Install: 0.82s.  Post-install: 0.14s.  Total: 1.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-setuptools-75.8.0-4nejjeg2glviq2bsc5mhwalid642ro5d
==> Installing parallel-netcdf-1.14.0-4wilz6sbq2napbth2m4ez2stjtbh6wou [73/91]
==> No binary for parallel-netcdf-1.14.0-4wilz6sbq2napbth2m4ez2stjtbh6wou found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-4wilz6sbq2napbth2m4ez2stjtbh6wou
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 10.51s.  Build: 33.27s.  Install: 0.51s.  Post-install: 0.05s.  Total: 45.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-4wilz6sbq2napbth2m4ez2stjtbh6wou
==> Installing hdf5-1.12.2-fkjtty7ucopjdy3x7gopesxnqwriwvoc [74/91]
==> No binary for hdf5-1.12.2-fkjtty7ucopjdy3x7gopesxnqwriwvoc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-fkjtty7ucopjdy3x7gopesxnqwriwvoc
  Stage: 4.51s.  Cmake: 9.46s.  Build: 26.77s.  Install: 0.51s.  Post-install: 0.37s.  Total: 41.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hdf5-1.12.2-fkjtty7ucopjdy3x7gopesxnqwriwvoc
==> Installing parmetis-4.0.3-jpf7auxiyve46ylbxh2d6cqplltljltl [75/91]
==> No binary for parmetis-4.0.3-jpf7auxiyve46ylbxh2d6cqplltljltl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-jpf7auxiyve46ylbxh2d6cqplltljltl
  Stage: 1.25s.  Cmake: 0.30s.  Build: 1.29s.  Install: 0.05s.  Post-install: 0.03s.  Total: 3.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parmetis-4.0.3-jpf7auxiyve46ylbxh2d6cqplltljltl
==> Installing ipopt-3.14.5-a55jl2cl2ia3qdfhuz75yfp425jcs4t7 [76/91]
==> No binary for ipopt-3.14.5-a55jl2cl2ia3qdfhuz75yfp425jcs4t7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-a55jl2cl2ia3qdfhuz75yfp425jcs4t7
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 4.42s.  Build: 1m 33.04s.  Install: 0.46s.  Post-install: 0.03s.  Total: 1m 38.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ipopt-3.14.5-a55jl2cl2ia3qdfhuz75yfp425jcs4t7
==> Installing py-flit-core-3.9.0-xez7zvroahlzs7lxwktkf2i2clt7igwr [77/91]
==> No binary for py-flit-core-3.9.0-xez7zvroahlzs7lxwktkf2i2clt7igwr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-xez7zvroahlzs7lxwktkf2i2clt7igwr
  Stage: 0.49s.  Install: 0.47s.  Post-install: 0.04s.  Total: 1.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-flit-core-3.9.0-xez7zvroahlzs7lxwktkf2i2clt7igwr
==> Installing meson-1.5.1-ihzyqslfd63jywb2tsu52tduaydc5ztg [78/91]
==> No binary for meson-1.5.1-ihzyqslfd63jywb2tsu52tduaydc5ztg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-ihzyqslfd63jywb2tsu52tduaydc5ztg
  Stage: 1.09s.  Install: 1.41s.  Post-install: 0.09s.  Total: 2.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/meson-1.5.1-ihzyqslfd63jywb2tsu52tduaydc5ztg
==> Installing py-cython-3.0.11-skfcvvvpzi5nrgfz742lnkaxbqgyba3l [79/91]
==> No binary for py-cython-3.0.11-skfcvvvpzi5nrgfz742lnkaxbqgyba3l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-skfcvvvpzi5nrgfz742lnkaxbqgyba3l
  Stage: 0.91s.  Install: 2m 47.17s.  Post-install: 0.12s.  Total: 2m 48.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-cython-3.0.11-skfcvvvpzi5nrgfz742lnkaxbqgyba3l
==> Installing netcdf-c-4.9.2-5234rdi7vs6fbaq2j535icljglbxxq55 [80/91]
==> No binary for netcdf-c-4.9.2-5234rdi7vs6fbaq2j535icljglbxxq55 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-5234rdi7vs6fbaq2j535icljglbxxq55
  Stage: 3.32s.  Autoreconf: 0.00s.  Configure: 9.28s.  Build: 12.19s.  Install: 0.60s.  Post-install: 0.04s.  Total: 25.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-5234rdi7vs6fbaq2j535icljglbxxq55
==> Installing cgns-4.5.0-pauxfhjngylfdglwwj33jbbbknpekche [81/91]
==> No binary for cgns-4.5.0-pauxfhjngylfdglwwj33jbbbknpekche found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c72355219318755ba0a8646a8e56ee1c138cf909c1d738d258d2774fa4b529e9.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.5.0-pauxfhjngylfdglwwj33jbbbknpekche
  Stage: 0.73s.  Cmake: 1.07s.  Build: 29.45s.  Install: 0.09s.  Post-install: 0.04s.  Total: 31.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.5.0-pauxfhjngylfdglwwj33jbbbknpekche
==> Installing matio-1.5.26-2bn34ff634hlpe7jk355vnpkn27l7lyp [82/91]
==> No binary for matio-1.5.26-2bn34ff634hlpe7jk355vnpkn27l7lyp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-2bn34ff634hlpe7jk355vnpkn27l7lyp
  Stage: 2.01s.  Autoreconf: 0.00s.  Configure: 3.76s.  Build: 16.95s.  Install: 0.12s.  Post-install: 0.04s.  Total: 22.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/matio-1.5.26-2bn34ff634hlpe7jk355vnpkn27l7lyp
==> Installing py-packaging-24.2-32ex5avwbpwbhwghv37hchg7l5zw4ln3 [83/91]
==> No binary for py-packaging-24.2-32ex5avwbpwbhwghv37hchg7l5zw4ln3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-32ex5avwbpwbhwghv37hchg7l5zw4ln3
  Stage: 0.62s.  Install: 0.47s.  Post-install: 0.02s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-packaging-24.2-32ex5avwbpwbhwghv37hchg7l5zw4ln3
==> Installing trilinos-15.0.0-km3kjfyhodxegvbq374obbe5e23thhv2 [84/91]
==> No binary for trilinos-15.0.0-km3kjfyhodxegvbq374obbe5e23thhv2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-km3kjfyhodxegvbq374obbe5e23thhv2
  Stage: 25.87s.  Cmake: 10.35s.  Build: 13m 23.10s.  Install: 3.37s.  Post-install: 3.00s.  Total: 14m 6.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-km3kjfyhodxegvbq374obbe5e23thhv2
==> Installing py-pyproject-metadata-0.7.1-wtinnevgvffsrjnmdp4czvwb2elgvbpu [85/91]
==> No binary for py-pyproject-metadata-0.7.1-wtinnevgvffsrjnmdp4czvwb2elgvbpu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-wtinnevgvffsrjnmdp4czvwb2elgvbpu
  Stage: 0.48s.  Install: 0.59s.  Post-install: 0.02s.  Total: 1.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-pyproject-metadata-0.7.1-wtinnevgvffsrjnmdp4czvwb2elgvbpu
==> Installing py-meson-python-0.16.0-flimluluv7kjhjc7dtm6qc2sebphyvee [86/91]
==> No binary for py-meson-python-0.16.0-flimluluv7kjhjc7dtm6qc2sebphyvee found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-flimluluv7kjhjc7dtm6qc2sebphyvee
  Stage: 0.76s.  Install: 0.90s.  Post-install: 0.02s.  Total: 1.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-meson-python-0.16.0-flimluluv7kjhjc7dtm6qc2sebphyvee
==> Installing py-numpy-2.2.2-vnxsidqpwzw3m7jmvyo3nbr4w5ucguox [87/91]
==> No binary for py-numpy-2.2.2-vnxsidqpwzw3m7jmvyo3nbr4w5ucguox found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ed/ed6906f61834d687738d25988ae117683705636936cc605be0bb208b23df4d8f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.2-vnxsidqpwzw3m7jmvyo3nbr4w5ucguox
  Stage: 3.34s.  Install: 49.39s.  Post-install: 0.25s.  Total: 53.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-numpy-2.2.2-vnxsidqpwzw3m7jmvyo3nbr4w5ucguox
==> Installing nlopt-2.9.1-wnmwgtugft7v2m4kso6e5coh2xuvliej [88/91]
==> No binary for nlopt-2.9.1-wnmwgtugft7v2m4kso6e5coh2xuvliej found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-wnmwgtugft7v2m4kso6e5coh2xuvliej
  Stage: 0.77s.  Cmake: 1.54s.  Build: 5.92s.  Install: 0.05s.  Post-install: 0.03s.  Total: 8.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nlopt-2.9.1-wnmwgtugft7v2m4kso6e5coh2xuvliej
==> Installing platoengine-develop-lqwc7mvpshgqfbnzndwrmrgkkzplzp5g [89/91]
==> No binary for platoengine-develop-lqwc7mvpshgqfbnzndwrmrgkkzplzp5g found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoengine-develop-lqwc7mvpshgqfbnzndwrmrgkkzplzp5g/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-lqwc7mvpshgqfbnzndwrmrgkkzplzp5g
  Stage: 0.00s.  Cmake: 1.95s.  Build: 2m 18.12s.  Install: 0.75s.  Post-install: 1.00s.  Total: 2m 22.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoengine-develop-lqwc7mvpshgqfbnzndwrmrgkkzplzp5g
==> Installing platoanalyze-develop-7v4l5oa37zea62qdszln2uufz43locqn [90/91]
==> No binary for platoanalyze-develop-7v4l5oa37zea62qdszln2uufz43locqn found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoanalyze-develop-7v4l5oa37zea62qdszln2uufz43locqn/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-7v4l5oa37zea62qdszln2uufz43locqn
  Stage: 0.00s.  Cmake: 1.89s.  Build: 14m 36.87s.  Install: 2.15s.  Post-install: 3.47s.  Total: 14m 44.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/platoanalyze-develop-7v4l5oa37zea62qdszln2uufz43locqn
==> Installing morphormtests-main-c2hdyd75ct66jf357tvzvebwvrcaz7rs [91/91]
==> No binary for morphormtests-main-c2hdyd75ct66jf357tvzvebwvrcaz7rs found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/morphormtests-main-c2hdyd75ct66jf357tvzvebwvrcaz7rs/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-c2hdyd75ct66jf357tvzvebwvrcaz7rs
  Stage: 0.00s.  Cmake: 0.72s.  Build: 0.01s.  Install: 0.02s.  Post-install: 0.05s.  Total: 0.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/morphormtests-main-c2hdyd75ct66jf357tvzvebwvrcaz7rs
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
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.63 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.05 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   12.25 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  12.25 sec*proc (1 test)
small    =   0.73 sec*proc (4 tests)

Total Test time (real) =  12.98 sec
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
 1/88 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    0.60 sec
      Start  2: runPlatoMainUnitTester
 2/88 Test  #2: runPlatoMainUnitTester ................................   Passed   12.21 sec
      Start  3: runPlatoOperationsUnitTester
 3/88 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.05 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/88 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.01 sec
      Start  5: runPlatoToolsUnitTester
 5/88 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.03 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/88 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed   16.56 sec
      Start  7: Analyze_MassProp3D_MMA
 7/88 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  150.54 sec
      Start  8: Analyze_CompMin2D_OC
 8/88 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.97 sec
      Start  9: Analyze_PruneRefine_2D
 9/88 Test  #9: Analyze_PruneRefine_2D ................................   Passed    7.66 sec
      Start 10: Analyze_PruneRefine_3D
10/88 Test #10: Analyze_PruneRefine_3D ................................   Passed   73.77 sec
      Start 11: Analyze_LocalConstraint_3D
11/88 Test #11: Analyze_LocalConstraint_3D ............................   Passed   13.15 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/88 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   39.67 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/88 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.82 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/88 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   49.91 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/88 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  213.46 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/88 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.27 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/88 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  518.46 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/88 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  128.12 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/88 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  127.93 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/88 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   18.13 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/88 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  345.05 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/88 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  160.33 sec
      Start 23: Analyze_NLMech2D_MMA
23/88 Test #23: Analyze_NLMech2D_MMA ..................................   Passed  102.04 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/88 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   38.09 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/88 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  140.75 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/88 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    7.01 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/88 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   89.30 sec
      Start 28: Analyze_MultiScenario
28/88 Test #28: Analyze_MultiScenario .................................   Passed  163.19 sec
      Start 29: Analyze_Mech2D_Inverse_MMA
29/88 Test #29: Analyze_Mech2D_Inverse_MMA ............................   Passed    5.26 sec
      Start 30: Analyze_NLThermoMech2D_MMA
30/88 Test #30: Analyze_NLThermoMech2D_MMA ............................   Passed  103.22 sec
      Start 31: Analyze_Thermal_Radiation_MMA
31/88 Test #31: Analyze_Thermal_Radiation_MMA .........................   Passed   40.83 sec
      Start 32: Analyze_ParallelESP_MMA
32/88 Test #32: Analyze_ParallelESP_MMA ...............................***Failed    0.29 sec
      Start 33: Elastic_Tet4_timing
33/88 Test #33: Elastic_Tet4_timing ...................................   Passed    0.00 sec
      Start 34: Elastic_Tet4_regression
34/88 Test #34: Elastic_Tet4_regression ...............................   Passed   49.86 sec
      Start 35: Elastic_Tet4_regression_parallel
35/88 Test #35: Elastic_Tet4_regression_parallel ......................   Passed   14.63 sec
      Start 36: Elastic_Tri3_timing
36/88 Test #36: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 37: Elastic_Tri3_regression
37/88 Test #37: Elastic_Tri3_regression ...............................   Passed    0.17 sec
      Start 38: Elastic_Tri3_regression_parallel
38/88 Test #38: Elastic_Tri3_regression_parallel ......................   Passed    0.31 sec
      Start 39: JouleHeating_Tet4_timing
39/88 Test #39: JouleHeating_Tet4_timing ..............................   Passed    0.00 sec
      Start 40: JouleHeating_Tet4_regression
40/88 Test #40: JouleHeating_Tet4_regression ..........................   Passed    0.29 sec
      Start 41: Electrostatics_Tet4_timing
41/88 Test #41: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 42: Electrostatics_Tet4_regression
42/88 Test #42: Electrostatics_Tet4_regression ........................   Passed    0.23 sec
      Start 43: Electrostatics_Tet4_regression_parallel
43/88 Test #43: Electrostatics_Tet4_regression_parallel ...............   Passed    0.36 sec
      Start 44: ThermalConvection_Tri3_timing
44/88 Test #44: ThermalConvection_Tri3_timing .........................   Passed    0.00 sec
      Start 45: ThermalConvection_Tri3_regression
45/88 Test #45: ThermalConvection_Tri3_regression .....................   Passed    0.30 sec
      Start 46: ThermalConvection_Tri3_regression_parallel
46/88 Test #46: ThermalConvection_Tri3_regression_parallel ............   Passed    0.39 sec
      Start 47: Thermoelastic_Tet4_timing
47/88 Test #47: Thermoelastic_Tet4_timing .............................   Passed    0.00 sec
      Start 48: Thermoelastic_Tet4_regression
48/88 Test #48: Thermoelastic_Tet4_regression .........................   Passed   85.70 sec
      Start 49: Thermoelastic_Tet4_regression_parallel
49/88 Test #49: Thermoelastic_Tet4_regression_parallel ................   Passed   25.05 sec
      Start 50: Thermoelastic_Tet4_Expr_timing
50/88 Test #50: Thermoelastic_Tet4_Expr_timing ........................   Passed    0.00 sec
      Start 51: Thermoelastic_Tet4_Expr_regression
51/88 Test #51: Thermoelastic_Tet4_Expr_regression ....................   Passed   85.52 sec
      Start 52: Thermoelastic_Tet4_Expr_regression_parallel
52/88 Test #52: Thermoelastic_Tet4_Expr_regression_parallel ...........   Passed   25.04 sec
      Start 53: MechTotalLagrangian_Hex8_timing
53/88 Test #53: MechTotalLagrangian_Hex8_timing .......................   Passed    0.00 sec
      Start 54: MechTotalLagrangian_Hex8_regression
54/88 Test #54: MechTotalLagrangian_Hex8_regression ...................   Passed    0.16 sec
      Start 55: ThermoMechTotalLagrangian_Hex8_timing
55/88 Test #55: ThermoMechTotalLagrangian_Hex8_timing .................   Passed    0.01 sec
      Start 56: ThermoMechTotalLagrangian_Hex8_regression
56/88 Test #56: ThermoMechTotalLagrangian_Hex8_regression .............   Passed    0.16 sec
      Start 57: runRealArrayUnitTests
57/88 Test #57: runRealArrayUnitTests .................................   Passed    0.04 sec
      Start 58: runExpressionParserUnitTests
58/88 Test #58: runExpressionParserUnitTests ..........................   Passed    0.03 sec
      Start 59: runBLASUnitTests
59/88 Test #59: runBLASUnitTests ......................................   Passed    0.16 sec
      Start 60: runPlatoMathHelpersUnitTests
60/88 Test #60: runPlatoMathHelpersUnitTests ..........................   Passed    0.18 sec
      Start 61: runCrsMatrixUtilsUnitTests
61/88 Test #61: runCrsMatrixUtilsUnitTests ............................   Passed    0.13 sec
      Start 62: runElementUnitTests
62/88 Test #62: runElementUnitTests ...................................   Passed    0.14 sec
      Start 63: runLinearMaterialModelUnitTests
63/88 Test #63: runLinearMaterialModelUnitTests .......................   Passed    0.13 sec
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
69/88 Test #69: runTensorNormUnitTests ................................   Passed    0.03 sec
      Start 70: runReadWriteUtilitiesUnitTests
70/88 Test #70: runReadWriteUtilitiesUnitTests ........................   Passed    0.13 sec
      Start 71: runAugmentedLagrangianCriterionUnitTests
71/88 Test #71: runAugmentedLagrangianCriterionUnitTests ..............   Passed    0.73 sec
      Start 72: runAugLagStressUnitTests
72/88 Test #72: runAugLagStressUnitTests ..............................   Passed    0.20 sec
      Start 73: runCriterionStateResponseUnitTests
73/88 Test #73: runCriterionStateResponseUnitTests ....................   Passed    0.18 sec
      Start 74: runEllipticNitscheUnitTests
74/88 Test #74: runEllipticNitscheUnitTests ...........................   Passed    0.19 sec
      Start 75: runElastic_Tet10UnitTests
75/88 Test #75: runElastic_Tet10UnitTests .............................   Passed    0.27 sec
      Start 76: runElastostaticTotalLagrangianUnitTests
76/88 Test #76: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.17 sec
      Start 77: runElastostaticUnitTests
77/88 Test #77: runElastostaticUnitTests ..............................   Passed    0.19 sec
      Start 78: runElectroelasticUnitTests
78/88 Test #78: runElectroelasticUnitTests ............................   Passed    0.14 sec
      Start 79: runElectrostaticsUnitTests
79/88 Test #79: runElectrostaticsUnitTests ............................   Passed    0.22 sec
      Start 80: runElectroThermalUnitTests
80/88 Test #80: runElectroThermalUnitTests ............................   Passed    0.15 sec
      Start 81: runSolutionFunctionUnitTests
81/88 Test #81: runSolutionFunctionUnitTests ..........................   Passed    0.15 sec
      Start 82: runSolverInterfaceUnitTests
82/88 Test #82: runSolverInterfaceUnitTests ...........................   Passed    0.18 sec
      Start 83: runThermoelasticUnitTests
83/88 Test #83: runThermoelasticUnitTests .............................   Passed    0.15 sec
      Start 84: runThermoelastostaticTotalLagrangianUnitTests
84/88 Test #84: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.17 sec
      Start 85: runThermostaticUnitTests
85/88 Test #85: runThermostaticUnitTests ..............................   Passed    0.16 sec
      Start 86: runVolumeAverageCriterionUnitTests
86/88 Test #86: runVolumeAverageCriterionUnitTests ....................   Passed    0.20 sec
      Start 87: runTachoSolverUnitTests
87/88 Test #87: runTachoSolverUnitTests ...............................   Passed    0.13 sec
      Start 88: runHelmholtzFilterUnitTests
88/88 Test #88: runHelmholtzFilterUnitTests ...........................   Passed    0.21 sec

99% tests passed, 1 tests failed out of 88

Label Time Summary:
large     = 568.38 sec*proc (2 tests)
medium    = 1169.13 sec*proc (13 tests)
small     =  21.10 sec*proc (3 tests)

Total Test time (real) = 2878.14 sec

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
+ rm -rf build build-linux-ubuntu24.04-cascadelake-c2hdyd7
+ cd engine
+ rm -rf build build-linux-ubuntu24.04-cascadelake-lqwc7mv
+ cd analyze
+ rm -rf build build-linux-ubuntu24.04-cascadelake-7v4l5oa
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
 -   5ncud2c  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   zz2ab5d      ^cmake@3.31.5%gcc@11.4.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   ksm323u          ^curl@8.11.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   acq6xsz              ^nghttp2@1.64.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   q5wu65p                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7akjl45              ^openssl@3.4.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   2u7w5ts                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   vhn3vqv          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   5uvopqc          ^zlib-ng@2.2.3%gcc@11.4.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   o5aczqk      ^cuda@11.6.2%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   avpdwfa          ^libxml2@2.13.5%gcc@11.4.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fw6psw2              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   ozbsc7m              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   zyjyqeq      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   gmi7trk          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   2hknn73              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   d6vi47e              ^expat@2.6.4%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ywdy4gb                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6o3txp2                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3z2gqd6              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mow7bbe              ^gettext@0.23.1%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   avinzbi                  ^tar@1.35%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   uoq7xmb                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   etnzjhk              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   amyhtjw              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   bl74tmm              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   6sjbjav              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tkcycew              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sn26j4v      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  tjzktbr      ^glibc@2.39%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wtz54yi      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   kvv4oph      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   z2h3niy          ^openmpi@5.0.6%gcc@11.4.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   edvhk63              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   p53uh2d                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   qrwnyov                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rndmfbl              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cxirxff              ^hwloc@2.11.1%gcc@11.4.0~cairo+cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   jkzgaqb                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   i5p4vif                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3lhwahg              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kk5wani              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qbhsise                  ^findutils@4.10.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   5nkmnz2              ^numactl@2.0.18%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vvh76oo              ^openssh@9.9p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   c7tx7ik                  ^krb5@1.21.3%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   evjjrjp                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   iy5ydqw                  ^libedit@3.1-20240808%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   a67mrel              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   lvnlvry                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   rntfqob              ^pmix@5.0.5%gcc@11.4.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sawn762          ^pkgconf@2.3.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ji6pjnq      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   eaesklu      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   brzdl25          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu24.04-cascadelake
 -   au2awk6          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   hrmxiii          ^netlib-lapack@3.12.1%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake
 -   vw6oa3g          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   3xgozgf              ^cgns@4.5.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   ou5ykrl              ^kokkos-nvcc-wrapper@4.5.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   roudpdl              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   an6rico              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   mznh4dx              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   bavvayr                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   qomriut                      ^lz4@1.10.0%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   e65m2tr                      ^snappy@1.2.1%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   dacdm5k                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   rsnljox                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   sf4jt5f              ^openblas@0.3.29%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   5pp5oox              ^parallel-netcdf@1.14.0%gcc@11.4.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   me2calh              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   63utpom              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   ltwcbsn      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   tv4ateh          ^boost@1.87.0%gcc@11.4.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   wko2klv          ^googletest@1.15.2%gcc@11.4.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   c4db3rf          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   n7essp2              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   pr33i3u          ^jsoncpp@1.9.6%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   pegt75q          ^nlopt@2.9.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   2atl4ru              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   zyheppx              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   dg5fwa5                  ^pcre2@10.44%gcc@11.4.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mgxakcx          ^py-numpy@2.2.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   75w3m5w              ^py-cython@3.0.11%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   d4c6aj2                  ^py-setuptools@75.8.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   ma6jatj              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   ys2mvqw                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   ta7xavl                      ^ninja@1.12.1%gcc@11.4.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   uxaygb2                          ^re2c@3.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   l4gpz3m                  ^py-packaging@24.2%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   sp4ttgc                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   2sugw6f                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   7owdeii              ^py-pip@24.3.1%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   gsok6td              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
==> Installing gmake-4.4.1-wtz54yifc76vho4ce3sfnbkypiqp4ees [3/94]
==> No binary for gmake-4.4.1-wtz54yifc76vho4ce3sfnbkypiqp4ees found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wtz54yifc76vho4ce3sfnbkypiqp4ees
  Stage: 0.05s.  Install: 8.40s.  Post-install: 0.01s.  Total: 8.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wtz54yifc76vho4ce3sfnbkypiqp4ees
==> Installing ca-certificates-mozilla-2023-05-30-2u7w5tsdjgc5ohvzvisvdvugsv37k5cm [4/94]
==> No binary for ca-certificates-mozilla-2023-05-30-2u7w5tsdjgc5ohvzvisvdvugsv37k5cm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-2u7w5tsdjgc5ohvzvisvdvugsv37k5cm
  Stage: 0.00s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-2u7w5tsdjgc5ohvzvisvdvugsv37k5cm
==> Installing boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2 [5/94]
==> No binary for boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2
  Stage: 15.31s.  Install: 1m 2.75s.  Post-install: 2.12s.  Total: 1m 20.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2
==> Installing zlib-ng-2.2.3-5uvopqcngvgpusdjeom3xlmnp2j54pkr [6/94]
==> No binary for zlib-ng-2.2.3-5uvopqcngvgpusdjeom3xlmnp2j54pkr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-5uvopqcngvgpusdjeom3xlmnp2j54pkr
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 2.00s.  Build: 0.88s.  Install: 0.07s.  Post-install: 0.01s.  Total: 3.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.3-5uvopqcngvgpusdjeom3xlmnp2j54pkr
==> Installing pcre2-10.44-dg5fwa5nxk77gpzzbu2oacmpi3qcj3po [7/94]
==> No binary for pcre2-10.44-dg5fwa5nxk77gpzzbu2oacmpi3qcj3po found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-dg5fwa5nxk77gpzzbu2oacmpi3qcj3po
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 2.26s.  Build: 11.16s.  Install: 0.37s.  Post-install: 0.04s.  Total: 14.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pcre2-10.44-dg5fwa5nxk77gpzzbu2oacmpi3qcj3po
==> Installing util-macros-1.20.1-i5p4vifvxehzcfusuljyrmwkbk5vos43 [8/94]
==> No binary for util-macros-1.20.1-i5p4vifvxehzcfusuljyrmwkbk5vos43 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-i5p4vifvxehzcfusuljyrmwkbk5vos43
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-i5p4vifvxehzcfusuljyrmwkbk5vos43
==> Installing lz4-1.10.0-qomriutw7k4kczwmizti6typj4jok5jz [9/94]
==> No binary for lz4-1.10.0-qomriutw7k4kczwmizti6typj4jok5jz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-qomriutw7k4kczwmizti6typj4jok5jz
  Stage: 0.01s.  Edit: 0.00s.  Build: 5.83s.  Install: 0.07s.  Post-install: 0.01s.  Total: 5.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/lz4-1.10.0-qomriutw7k4kczwmizti6typj4jok5jz
==> Installing openblas-0.3.29-sf4jt5fqttzd4yg46cay4kxqz7fo2bsm [10/94]
==> No binary for openblas-0.3.29-sf4jt5fqttzd4yg46cay4kxqz7fo2bsm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-sf4jt5fqttzd4yg46cay4kxqz7fo2bsm
  Stage: 0.71s.  Edit: 0.00s.  Build: 3m 33.26s.  Install: 1.32s.  Post-install: 0.10s.  Total: 3m 35.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-0.3.29-sf4jt5fqttzd4yg46cay4kxqz7fo2bsm
==> Installing libiconv-1.17-fw6psw2vjj3cfvqgiytsim4qdkugl2ud [11/94]
==> No binary for libiconv-1.17-fw6psw2vjj3cfvqgiytsim4qdkugl2ud found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-fw6psw2vjj3cfvqgiytsim4qdkugl2ud
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.81s.  Build: 6.63s.  Install: 0.38s.  Post-install: 0.03s.  Total: 14.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libiconv-1.17-fw6psw2vjj3cfvqgiytsim4qdkugl2ud
==> Installing libsigsegv-2.14-qrwnyovlsj3r5pgjqctxy6ljgxzs4fwm [12/94]
==> No binary for libsigsegv-2.14-qrwnyovlsj3r5pgjqctxy6ljgxzs4fwm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-qrwnyovlsj3r5pgjqctxy6ljgxzs4fwm
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.48s.  Build: 0.44s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-qrwnyovlsj3r5pgjqctxy6ljgxzs4fwm
==> Installing numdiff-5.9.0-ji6pjnqezzi26m64jicxd4dnk5zrs7sl [13/94]
==> No binary for numdiff-5.9.0-ji6pjnqezzi26m64jicxd4dnk5zrs7sl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-ji6pjnqezzi26m64jicxd4dnk5zrs7sl
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.45s.  Build: 0.13s.  Install: 0.27s.  Post-install: 0.01s.  Total: 2.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-ji6pjnqezzi26m64jicxd4dnk5zrs7sl
==> Installing libffi-3.4.6-etnzjhkbg72mefp3udaoxajkh4jcpfbw [14/94]
==> No binary for libffi-3.4.6-etnzjhkbg72mefp3udaoxajkh4jcpfbw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-etnzjhkbg72mefp3udaoxajkh4jcpfbw
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.61s.  Build: 0.89s.  Install: 0.16s.  Post-install: 0.01s.  Total: 3.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libffi-3.4.6-etnzjhkbg72mefp3udaoxajkh4jcpfbw
==> Installing berkeley-db-18.1.40-lvnlvryda2eit7lqt2ujcu2srgratliv [15/94]
==> No binary for berkeley-db-18.1.40-lvnlvryda2eit7lqt2ujcu2srgratliv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-lvnlvryda2eit7lqt2ujcu2srgratliv
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 7.59s.  Build: 5.13s.  Install: 0.24s.  Post-install: 0.02s.  Total: 13.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-lvnlvryda2eit7lqt2ujcu2srgratliv
==> Installing zstd-1.5.6-rsnljox6gfjvwg5pm4vihv6y7s4233yx [16/94]
==> No binary for zstd-1.5.6-rsnljox6gfjvwg5pm4vihv6y7s4233yx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-rsnljox6gfjvwg5pm4vihv6y7s4233yx
  Stage: 0.05s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.15s.  Post-install: 0.01s.  Total: 12.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zstd-1.5.6-rsnljox6gfjvwg5pm4vihv6y7s4233yx
==> Installing zlib-1.3.1-63utpome7tabvjhfpeiy6svupkj22cnz [17/94]
==> No binary for zlib-1.3.1-63utpome7tabvjhfpeiy6svupkj22cnz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-63utpome7tabvjhfpeiy6svupkj22cnz
  Stage: 0.03s.  Edit: 0.24s.  Build: 0.43s.  Install: 0.09s.  Post-install: 0.01s.  Total: 0.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1-63utpome7tabvjhfpeiy6svupkj22cnz
==> Installing pkgconf-2.3.0-sawn762sffor4csd3xoybfcotz26qyh6 [18/94]
==> No binary for pkgconf-2.3.0-sawn762sffor4csd3xoybfcotz26qyh6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-sawn762sffor4csd3xoybfcotz26qyh6
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 1.62s.  Build: 0.82s.  Install: 0.14s.  Post-install: 0.01s.  Total: 2.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pkgconf-2.3.0-sawn762sffor4csd3xoybfcotz26qyh6
==> Installing xz-5.4.6-ozbsc7mdtmcixfhtepu57ikjc5h42b7f [19/94]
==> No binary for xz-5.4.6-ozbsc7mdtmcixfhtepu57ikjc5h42b7f found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-ozbsc7mdtmcixfhtepu57ikjc5h42b7f
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 4.46s.  Build: 2.53s.  Install: 0.77s.  Post-install: 0.04s.  Total: 8.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/xz-5.4.6-ozbsc7mdtmcixfhtepu57ikjc5h42b7f
==> Installing libmd-1.0.4-6o3txp2r2wkj4a57cgps627ocudzqnmh [20/94]
==> No binary for libmd-1.0.4-6o3txp2r2wkj4a57cgps627ocudzqnmh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-6o3txp2r2wkj4a57cgps627ocudzqnmh
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.07s.  Build: 0.50s.  Install: 0.12s.  Post-install: 0.01s.  Total: 2.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libmd-1.0.4-6o3txp2r2wkj4a57cgps627ocudzqnmh
==> Installing pigz-2.8-uoq7xmbozwzhfjxjpfrh7sd4ovhpxpit [21/94]
==> No binary for pigz-2.8-uoq7xmbozwzhfjxjpfrh7sd4ovhpxpit found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-uoq7xmbozwzhfjxjpfrh7sd4ovhpxpit
  Stage: 0.01s.  Edit: 0.00s.  Build: 1.12s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pigz-2.8-uoq7xmbozwzhfjxjpfrh7sd4ovhpxpit
==> Installing diffutils-3.10-q5wu65puz7hakkhk2e5jsuehlbflnkds [22/94]
==> No binary for diffutils-3.10-q5wu65puz7hakkhk2e5jsuehlbflnkds found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-q5wu65puz7hakkhk2e5jsuehlbflnkds
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 17.40s.  Build: 1.33s.  Install: 0.35s.  Post-install: 0.02s.  Total: 19.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/diffutils-3.10-q5wu65puz7hakkhk2e5jsuehlbflnkds
==> Installing libpciaccess-0.17-jkzgaqbgmuuqnksmkh6ajbl4c44vctpd [23/94]
==> No binary for libpciaccess-0.17-jkzgaqbgmuuqnksmkh6ajbl4c44vctpd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-jkzgaqbgmuuqnksmkh6ajbl4c44vctpd
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.53s.  Build: 0.66s.  Install: 0.12s.  Post-install: 0.01s.  Total: 3.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-jkzgaqbgmuuqnksmkh6ajbl4c44vctpd
==> Installing swig-4.1.1-zyheppxaq2d2ki6txs6xbs6yta2etqz2 [24/94]
==> No binary for swig-4.1.1-zyheppxaq2d2ki6txs6xbs6yta2etqz2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-zyheppxaq2d2ki6txs6xbs6yta2etqz2
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 3.69s.  Build: 3.96s.  Install: 1.86s.  Post-install: 0.11s.  Total: 9.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/swig-4.1.1-zyheppxaq2d2ki6txs6xbs6yta2etqz2
==> Installing util-linux-uuid-2.40.2-tkcycewcja6rfqpdy7ylyzcwhgmdjhjx [25/94]
==> No binary for util-linux-uuid-2.40.2-tkcycewcja6rfqpdy7ylyzcwhgmdjhjx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-tkcycewcja6rfqpdy7ylyzcwhgmdjhjx
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 9.85s.  Build: 0.54s.  Install: 0.27s.  Post-install: 0.03s.  Total: 11.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-tkcycewcja6rfqpdy7ylyzcwhgmdjhjx
==> Installing ncurses-6.5-vhn3vqvwde6as3tciqrky4ftzdf34rj7 [26/94]
==> No binary for ncurses-6.5-vhn3vqvwde6as3tciqrky4ftzdf34rj7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-vhn3vqvwde6as3tciqrky4ftzdf34rj7
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 19.42s.  Build: 13.10s.  Install: 3.70s.  Post-install: 0.36s.  Total: 36.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ncurses-6.5-vhn3vqvwde6as3tciqrky4ftzdf34rj7
==> Installing libxml2-2.13.5-avpdwfafeuvu63nk6rcf2bcwjv2rlq3e [27/94]
==> No binary for libxml2-2.13.5-avpdwfafeuvu63nk6rcf2bcwjv2rlq3e found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-avpdwfafeuvu63nk6rcf2bcwjv2rlq3e/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-avpdwfafeuvu63nk6rcf2bcwjv2rlq3e/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-avpdwfafeuvu63nk6rcf2bcwjv2rlq3e
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 2.28s.  Build: 4.71s.  Install: 0.18s.  Post-install: 0.03s.  Total: 7.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxml2-2.13.5-avpdwfafeuvu63nk6rcf2bcwjv2rlq3e
==> Installing libbsd-0.12.2-ywdy4gbo2jtzuh4v7sl5o7lgu6hrtkwr [28/94]
==> No binary for libbsd-0.12.2-ywdy4gbo2jtzuh4v7sl5o7lgu6hrtkwr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-ywdy4gbo2jtzuh4v7sl5o7lgu6hrtkwr
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 3.74s.  Build: 1.01s.  Install: 0.19s.  Post-install: 0.04s.  Total: 5.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-ywdy4gbo2jtzuh4v7sl5o7lgu6hrtkwr
==> Installing nghttp2-1.64.0-acq6xszg37knl2hnfgqovgmvvidnv2wk [29/94]
==> No binary for nghttp2-1.64.0-acq6xszg37knl2hnfgqovgmvvidnv2wk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-acq6xszg37knl2hnfgqovgmvvidnv2wk
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 5.90s.  Build: 2.46s.  Install: 0.18s.  Post-install: 0.01s.  Total: 8.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nghttp2-1.64.0-acq6xszg37knl2hnfgqovgmvvidnv2wk
==> Installing bzip2-1.0.8-2hknn73tjw4kohf5qcbxe3orplgvhp33 [30/94]
==> No binary for bzip2-1.0.8-2hknn73tjw4kohf5qcbxe3orplgvhp33 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-2hknn73tjw4kohf5qcbxe3orplgvhp33
  Stage: 0.03s.  Install: 1.60s.  Post-install: 0.01s.  Total: 1.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-2hknn73tjw4kohf5qcbxe3orplgvhp33
==> Installing m4-1.4.19-p53uh2dgg5j4c4znvv3rcqqzhwxtczrg [31/94]
==> No binary for m4-1.4.19-p53uh2dgg5j4c4znvv3rcqqzhwxtczrg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-p53uh2dgg5j4c4znvv3rcqqzhwxtczrg
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 20.99s.  Build: 2.90s.  Install: 0.38s.  Post-install: 0.02s.  Total: 24.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/m4-1.4.19-p53uh2dgg5j4c4znvv3rcqqzhwxtczrg
==> Installing libedit-3.1-20240808-iy5ydqwxpb6osw6bhnqinrigab4suipi [32/94]
==> No binary for libedit-3.1-20240808-iy5ydqwxpb6osw6bhnqinrigab4suipi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-iy5ydqwxpb6osw6bhnqinrigab4suipi
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 3.13s.  Build: 1.57s.  Install: 0.14s.  Post-install: 0.01s.  Total: 4.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libedit-3.1-20240808-iy5ydqwxpb6osw6bhnqinrigab4suipi
==> Installing readline-8.2-bl74tmmfsbcjiifeielij32gi6dlly7z [33/94]
==> No binary for readline-8.2-bl74tmmfsbcjiifeielij32gi6dlly7z found: installing from source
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
==> readline: Successfully installed readline-8.2-bl74tmmfsbcjiifeielij32gi6dlly7z
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 3.30s.  Build: 1.08s.  Install: 0.09s.  Post-install: 0.02s.  Total: 4.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/readline-8.2-bl74tmmfsbcjiifeielij32gi6dlly7z
==> Installing cuda-11.6.2-o5aczqkjaluguypggka7nellc6kb7phe [34/94]
==> No binary for cuda-11.6.2-o5aczqkjaluguypggka7nellc6kb7phe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/99/99b7a73dcc52a52cef4c1fceb4a60c3015ac9b6404082c1677d9efdaba1d4593
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.6.2-o5aczqkjaluguypggka7nellc6kb7phe
  Stage: 7m 35.11s.  Install: 1m 10.67s.  Post-install: 5.65s.  Total: 8m 51.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-o5aczqkjaluguypggka7nellc6kb7phe
==> Installing expat-2.6.4-d6vi47ea2xe6seabwp5zejwiaxckc2ok [35/94]
==> No binary for expat-2.6.4-d6vi47ea2xe6seabwp5zejwiaxckc2ok found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-d6vi47ea2xe6seabwp5zejwiaxckc2ok
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 2.78s.  Build: 3.63s.  Install: 0.16s.  Post-install: 0.01s.  Total: 6.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/expat-2.6.4-d6vi47ea2xe6seabwp5zejwiaxckc2ok
==> Installing tar-1.35-avinzbiwmal4yoi3sf7szgencraa53o3 [36/94]
==> No binary for tar-1.35-avinzbiwmal4yoi3sf7szgencraa53o3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-avinzbiwmal4yoi3sf7szgencraa53o3
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 21.28s.  Build: 2.12s.  Install: 0.30s.  Post-install: 0.01s.  Total: 23.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tar-1.35-avinzbiwmal4yoi3sf7szgencraa53o3
==> Installing bison-3.8.2-evjjrjpfwv2mmxru6kgcvbjpdiepb6sd [37/94]
==> No binary for bison-3.8.2-evjjrjpfwv2mmxru6kgcvbjpdiepb6sd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-evjjrjpfwv2mmxru6kgcvbjpdiepb6sd
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 16.64s.  Build: 1.53s.  Install: 0.63s.  Post-install: 0.05s.  Total: 19.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bison-3.8.2-evjjrjpfwv2mmxru6kgcvbjpdiepb6sd
==> Installing gdbm-1.23-3z2gqd6ps4nifszuw3hiivzk44unzdsg [38/94]
==> No binary for gdbm-1.23-3z2gqd6ps4nifszuw3hiivzk44unzdsg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-3z2gqd6ps4nifszuw3hiivzk44unzdsg
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.70s.  Build: 1.56s.  Install: 0.38s.  Post-install: 0.02s.  Total: 4.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gdbm-1.23-3z2gqd6ps4nifszuw3hiivzk44unzdsg
==> Installing sqlite-3.46.0-6sjbjavanf4gpld66gicapgzaafeyh7o [39/94]
==> No binary for sqlite-3.46.0-6sjbjavanf4gpld66gicapgzaafeyh7o found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-6sjbjavanf4gpld66gicapgzaafeyh7o
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 2.01s.  Build: 1m 0.81s.  Install: 0.13s.  Post-install: 0.04s.  Total: 1m 3.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-6sjbjavanf4gpld66gicapgzaafeyh7o
==> Installing hwloc-2.11.1-cxirxffis6xp23wungis3twgdltyp4z5 [40/94]
==> No binary for hwloc-2.11.1-cxirxffis6xp23wungis3twgdltyp4z5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-cxirxffis6xp23wungis3twgdltyp4z5
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.55s.  Build: 5.52s.  Install: 0.46s.  Post-install: 0.08s.  Total: 13.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-cxirxffis6xp23wungis3twgdltyp4z5
==> Installing kokkos-nvcc-wrapper-4.5.01-ou5ykrlloy4lvb6gkpd5lropyz2mgo6l [41/94]
==> No binary for kokkos-nvcc-wrapper-4.5.01-ou5ykrlloy4lvb6gkpd5lropyz2mgo6l found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.5.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.5.01-ou5ykrlloy4lvb6gkpd5lropyz2mgo6l
  Stage: 35.97s.  Install: 0.00s.  Post-install: 0.01s.  Total: 36.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.5.01-ou5ykrlloy4lvb6gkpd5lropyz2mgo6l
==> Installing gettext-0.23.1-mow7bbelj3rg7xlati4lk3fyd7t6b7rf [42/94]
==> No binary for gettext-0.23.1-mow7bbelj3rg7xlati4lk3fyd7t6b7rf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-mow7bbelj3rg7xlati4lk3fyd7t6b7rf
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 1m 17.30s.  Build: 1m 10.15s.  Install: 7.77s.  Post-install: 0.30s.  Total: 2m 36.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gettext-0.23.1-mow7bbelj3rg7xlati4lk3fyd7t6b7rf
==> Installing perl-5.40.0-a67mreldrgrfrc7upmmyqazhgxyrbk24 [43/94]
==> No binary for perl-5.40.0-a67mreldrgrfrc7upmmyqazhgxyrbk24 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-a67mreldrgrfrc7upmmyqazhgxyrbk24/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-a67mreldrgrfrc7upmmyqazhgxyrbk24/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-a67mreldrgrfrc7upmmyqazhgxyrbk24
  Stage: 0.50s.  Configure: 35.83s.  Build: 24.96s.  Install: 15.40s.  Post-install: 0.43s.  Total: 1m 17.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/perl-5.40.0-a67mreldrgrfrc7upmmyqazhgxyrbk24
==> Installing findutils-4.10.0-qbhsiserg5s2xnfypfng6l5h4rnoqqss [44/94]
==> No binary for findutils-4.10.0-qbhsiserg5s2xnfypfng6l5h4rnoqqss found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-qbhsiserg5s2xnfypfng6l5h4rnoqqss
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 25.17s.  Build: 2.63s.  Install: 0.79s.  Post-install: 0.03s.  Total: 28.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/findutils-4.10.0-qbhsiserg5s2xnfypfng6l5h4rnoqqss
==> Installing autoconf-2.72-edvhk63y62pz2otyfuoipgqgvjeqct2u [45/94]
==> No binary for autoconf-2.72-edvhk63y62pz2otyfuoipgqgvjeqct2u found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-edvhk63y62pz2otyfuoipgqgvjeqct2u
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.13s.  Install: 0.07s.  Post-install: 0.02s.  Total: 1.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/autoconf-2.72-edvhk63y62pz2otyfuoipgqgvjeqct2u
==> Installing openssl-3.4.0-7akjl45wcutxp7sttdaxwf6rlfk6brgq [46/94]
==> No binary for openssl-3.4.0-7akjl45wcutxp7sttdaxwf6rlfk6brgq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-7akjl45wcutxp7sttdaxwf6rlfk6brgq
  Stage: 0.38s.  Install: 32.52s.  Post-install: 0.05s.  Total: 33.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssl-3.4.0-7akjl45wcutxp7sttdaxwf6rlfk6brgq
==> Installing libxcrypt-4.4.35-amyhtjw45xuzcvjhfbovsjfy7r5of2lv [47/94]
==> No binary for libxcrypt-4.4.35-amyhtjw45xuzcvjhfbovsjfy7r5of2lv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-amyhtjw45xuzcvjhfbovsjfy7r5of2lv
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 2.95s.  Build: 1.51s.  Install: 0.14s.  Post-install: 0.02s.  Total: 4.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-amyhtjw45xuzcvjhfbovsjfy7r5of2lv
==> Installing libtool-2.4.7-kk5wanik6w4lkicwtt4h7u7w6nhammct [48/94]
==> No binary for libtool-2.4.7-kk5wanik6w4lkicwtt4h7u7w6nhammct found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-kk5wanik6w4lkicwtt4h7u7w6nhammct
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 3.47s.  Build: 0.92s.  Install: 0.22s.  Post-install: 0.02s.  Total: 4.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libtool-2.4.7-kk5wanik6w4lkicwtt4h7u7w6nhammct
==> Installing automake-1.16.5-rndmfblqrk3zuylsxl5goon754eprmqv [49/94]
==> No binary for automake-1.16.5-rndmfblqrk3zuylsxl5goon754eprmqv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-rndmfblqrk3zuylsxl5goon754eprmqv
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 1.19s.  Build: 0.22s.  Install: 0.09s.  Post-install: 0.03s.  Total: 1.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/automake-1.16.5-rndmfblqrk3zuylsxl5goon754eprmqv
==> Installing libevent-2.1.12-3lhwahg3wu4kfvrbnudx6776rxxu2x6q [50/94]
==> No binary for libevent-2.1.12-3lhwahg3wu4kfvrbnudx6776rxxu2x6q found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-3lhwahg3wu4kfvrbnudx6776rxxu2x6q
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 6.13s.  Build: 3.03s.  Install: 0.32s.  Post-install: 0.03s.  Total: 9.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libevent-2.1.12-3lhwahg3wu4kfvrbnudx6776rxxu2x6q
==> Installing krb5-1.21.3-c7tx7ikxtmndpmdqwjujakz72ryl3d4t [51/94]
==> No binary for krb5-1.21.3-c7tx7ikxtmndpmdqwjujakz72ryl3d4t found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-c7tx7ikxtmndpmdqwjujakz72ryl3d4t
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 7.87s.  Build: 10.30s.  Install: 0.61s.  Post-install: 0.05s.  Total: 19.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/krb5-1.21.3-c7tx7ikxtmndpmdqwjujakz72ryl3d4t
==> Installing curl-8.11.1-ksm323u6myv4bwmn5ej7ybsny66jamea [52/94]
==> No binary for curl-8.11.1-ksm323u6myv4bwmn5ej7ybsny66jamea found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-ksm323u6myv4bwmn5ej7ybsny66jamea
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 10.87s.  Build: 4.98s.  Install: 0.38s.  Post-install: 0.02s.  Total: 16.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/curl-8.11.1-ksm323u6myv4bwmn5ej7ybsny66jamea
==> Installing python-3.11.7-gmi7trkqiloerr3lyvqepv5yagxc24td [53/94]
==> No binary for python-3.11.7-gmi7trkqiloerr3lyvqepv5yagxc24td found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-gmi7trkqiloerr3lyvqepv5yagxc24td
  Stage: 0.27s.  Configure: 19.39s.  Build: 17.93s.  Install: 4.63s.  Post-install: 1.21s.  Total: 43.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-3.11.7-gmi7trkqiloerr3lyvqepv5yagxc24td
==> Installing numactl-2.0.18-5nkmnz2u3poxs4tacl3hagvh5wkz3fd7 [54/94]
==> No binary for numactl-2.0.18-5nkmnz2u3poxs4tacl3hagvh5wkz3fd7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-5nkmnz2u3poxs4tacl3hagvh5wkz3fd7
  Stage: 0.01s.  Autoreconf: 3.20s.  Configure: 1.50s.  Build: 1.18s.  Install: 0.17s.  Post-install: 0.02s.  Total: 6.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numactl-2.0.18-5nkmnz2u3poxs4tacl3hagvh5wkz3fd7
==> Installing pmix-5.0.5-rntfqobdh76lw2ky4yvfp3vydyjzapvm [55/94]
==> No binary for pmix-5.0.5-rntfqobdh76lw2ky4yvfp3vydyjzapvm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-rntfqobdh76lw2ky4yvfp3vydyjzapvm
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 12.33s.  Build: 39.71s.  Install: 1.83s.  Post-install: 0.09s.  Total: 54.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pmix-5.0.5-rntfqobdh76lw2ky4yvfp3vydyjzapvm
==> Installing openssh-9.9p1-vvh76ooykzle6f5itpya73qpggcgz4on [56/94]
==> No binary for openssh-9.9p1-vvh76ooykzle6f5itpya73qpggcgz4on found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-vvh76ooykzle6f5itpya73qpggcgz4on
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 20.62s.  Build: 2.99s.  Install: 0.24s.  Post-install: 0.03s.  Total: 24.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssh-9.9p1-vvh76ooykzle6f5itpya73qpggcgz4on
==> Installing cmake-3.31.5-zz2ab5dgj7yna36mvwc3d6kdifpgfwqg [57/94]
==> No binary for cmake-3.31.5-zz2ab5dgj7yna36mvwc3d6kdifpgfwqg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/66/66fb53a145648be56b46fa9e8ccade3a4d0dfc92e401e52ce76bdad1fea43d27.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.5-zz2ab5dgj7yna36mvwc3d6kdifpgfwqg
  Stage: 0.42s.  Bootstrap: 43.27s.  Build: 1m 50.19s.  Install: 2.27s.  Post-install: 1.96s.  Total: 2m 38.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cmake-3.31.5-zz2ab5dgj7yna36mvwc3d6kdifpgfwqg
==> Installing esp-121Lin-zyjyqeqx4hsa5bs5d4f37so45t3gbkqx [58/94]
==> No binary for esp-121Lin-zyjyqeqx4hsa5bs5d4f37so45t3gbkqx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-zyjyqeqx4hsa5bs5d4f37so45t3gbkqx
  Stage: 6.62s.  Install: 0.35s.  Post-install: 0.87s.  Total: 7.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-zyjyqeqx4hsa5bs5d4f37so45t3gbkqx
==> Installing python-venv-1.0-2atl4ruuyto47q2vb6oyhhokpp6xdebp [59/94]
==> No binary for python-venv-1.0-2atl4ruuyto47q2vb6oyhhokpp6xdebp found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-2atl4ruuyto47q2vb6oyhhokpp6xdebp
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-venv-1.0-2atl4ruuyto47q2vb6oyhhokpp6xdebp
==> Installing re2c-3.1-uxaygb256dz7hl5eexxqryspodzlxqfo [60/94]
==> No binary for re2c-3.1-uxaygb256dz7hl5eexxqryspodzlxqfo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-uxaygb256dz7hl5eexxqryspodzlxqfo
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 2.33s.  Build: 14.30s.  Install: 0.22s.  Post-install: 0.10s.  Total: 17.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/re2c-3.1-uxaygb256dz7hl5eexxqryspodzlxqfo
==> Installing openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nkvt [61/94]
==> No binary for openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nkvt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nkvt
  Stage: 3.96s.  Autoreconf: 0.00s.  Configure: 51.70s.  Build: 1m 33.88s.  Install: 9.74s.  Post-install: 0.41s.  Total: 2m 39.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nkvt
==> Installing arborx-v1.1-au2awk63pwmuzyhhk6n32cfjikooikoe [62/94]
==> No binary for arborx-v1.1-au2awk63pwmuzyhhk6n32cfjikooikoe found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-au2awk63pwmuzyhhk6n32cfjikooikoe
  Stage: 0.01s.  Cmake: 0.13s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/arborx-v1.1-au2awk63pwmuzyhhk6n32cfjikooikoe
==> Installing snappy-1.2.1-e65m2trp3ikjwhebbbcajgcs334lmrfz [63/94]
==> No binary for snappy-1.2.1-e65m2trp3ikjwhebbbcajgcs334lmrfz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-e65m2trp3ikjwhebbbcajgcs334lmrfz
  Stage: 0.02s.  Cmake: 1.65s.  Build: 1.19s.  Install: 0.03s.  Post-install: 0.02s.  Total: 2.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/snappy-1.2.1-e65m2trp3ikjwhebbbcajgcs334lmrfz
==> Installing metis-5.1.0-an6ricohkbpouy3o5laq7hhwozpptr6i [64/94]
==> No binary for metis-5.1.0-an6ricohkbpouy3o5laq7hhwozpptr6i found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-an6ricohkbpouy3o5laq7hhwozpptr6i
  Stage: 0.10s.  Cmake: 0.37s.  Build: 1.46s.  Install: 0.07s.  Post-install: 0.02s.  Total: 2.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-an6ricohkbpouy3o5laq7hhwozpptr6i
==> Installing jsoncpp-1.9.6-pr33i3ujudqqqqkjvknvjjqzm66onm56 [65/94]
==> No binary for jsoncpp-1.9.6-pr33i3ujudqqqqkjvknvjjqzm66onm56 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-pr33i3ujudqqqqkjvknvjjqzm66onm56
  Stage: 0.01s.  Cmake: 0.51s.  Build: 2.36s.  Install: 0.04s.  Post-install: 0.03s.  Total: 2.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-pr33i3ujudqqqqkjvknvjjqzm66onm56
==> Installing libaec-1.0.6-dacdm5kc7xsxnctjdebq4xpr2ior2ppw [66/94]
==> No binary for libaec-1.0.6-dacdm5kc7xsxnctjdebq4xpr2ior2ppw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-dacdm5kc7xsxnctjdebq4xpr2ior2ppw
  Stage: 0.04s.  Cmake: 0.29s.  Build: 0.58s.  Install: 0.04s.  Post-install: 0.02s.  Total: 1.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libaec-1.0.6-dacdm5kc7xsxnctjdebq4xpr2ior2ppw
==> Installing googletest-1.15.2-wko2klvomtjqc5ospnjp5743lo5ptwit [67/94]
==> No binary for googletest-1.15.2-wko2klvomtjqc5ospnjp5743lo5ptwit found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-wko2klvomtjqc5ospnjp5743lo5ptwit
  Stage: 0.02s.  Cmake: 0.29s.  Build: 11.48s.  Install: 0.05s.  Post-install: 0.03s.  Total: 11.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.2-wko2klvomtjqc5ospnjp5743lo5ptwit
==> Installing netlib-lapack-3.12.1-hrmxiiiwyeupod6r5hqurpuyjs4mfmbu [68/94]
==> No binary for netlib-lapack-3.12.1-hrmxiiiwyeupod6r5hqurpuyjs4mfmbu found: installing from source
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
==> netlib-lapack: Successfully installed netlib-lapack-3.12.1-hrmxiiiwyeupod6r5hqurpuyjs4mfmbu
  Stage: 0.26s.  Cmake: 3.43s.  Build: 1m 8.39s.  Install: 0.78s.  Post-install: 0.08s.  Total: 1m 13.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.1-hrmxiiiwyeupod6r5hqurpuyjs4mfmbu
==> Installing py-pip-24.3.1-7owdeiiuo3wghda7wm4h3n5xmnmyys5t [69/94]
==> No binary for py-pip-24.3.1-7owdeiiuo3wghda7wm4h3n5xmnmyys5t found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-7owdeiiuo3wghda7wm4h3n5xmnmyys5t
  Stage: 0.01s.  Install: 1.64s.  Post-install: 0.14s.  Total: 1.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pip-24.3.1-7owdeiiuo3wghda7wm4h3n5xmnmyys5t
==> Installing ninja-1.12.1-ta7xavl2gatekbd74gyye6bgmkdnwz4o [70/94]
==> No binary for ninja-1.12.1-ta7xavl2gatekbd74gyye6bgmkdnwz4o found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-ta7xavl2gatekbd74gyye6bgmkdnwz4o/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-ta7xavl2gatekbd74gyye6bgmkdnwz4o/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-ta7xavl2gatekbd74gyye6bgmkdnwz4o
  Stage: 0.05s.  Configure: 16.23s.  Install: 0.01s.  Post-install: 0.03s.  Total: 16.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ninja-1.12.1-ta7xavl2gatekbd74gyye6bgmkdnwz4o
==> Installing hdf5-1.12.2-kvv4ophqkrdz2kl64lygjdkijlmkfxei [71/94]
==> No binary for hdf5-1.12.2-kvv4ophqkrdz2kl64lygjdkijlmkfxei found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-kvv4ophqkrdz2kl64lygjdkijlmkfxei
  Stage: 0.20s.  Cmake: 9.54s.  Build: 23.65s.  Install: 0.53s.  Post-install: 0.37s.  Total: 34.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-kvv4ophqkrdz2kl64lygjdkijlmkfxei
==> Installing parallel-netcdf-1.14.0-5pp5ooxfo5mznso7cogu24axkkr5goz5 [72/94]
==> No binary for parallel-netcdf-1.14.0-5pp5ooxfo5mznso7cogu24axkkr5goz5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-5pp5ooxfo5mznso7cogu24axkkr5goz5
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 10.46s.  Build: 31.41s.  Install: 0.51s.  Post-install: 0.05s.  Total: 42.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-5pp5ooxfo5mznso7cogu24axkkr5goz5
==> Installing amgx-2.3.0-brzdl25ggrw7bwuxmckhmby7o7as45u5 [73/94]
==> No binary for amgx-2.3.0-brzdl25ggrw7bwuxmckhmby7o7as45u5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-brzdl25ggrw7bwuxmckhmby7o7as45u5
  Stage: 0.97s.  Cmake: 4.03s.  Build: 5m 18.70s.  Install: 2.82s.  Post-install: 4.45s.  Total: 5m 31.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/amgx-2.3.0-brzdl25ggrw7bwuxmckhmby7o7as45u5
==> Installing c-blosc-1.21.5-bavvayrb62cqx4zkstaqrcx36zb2elm3 [74/94]
==> No binary for c-blosc-1.21.5-bavvayrb62cqx4zkstaqrcx36zb2elm3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-bavvayrb62cqx4zkstaqrcx36zb2elm3
  Stage: 0.05s.  Cmake: 0.21s.  Build: 0.69s.  Install: 0.04s.  Post-install: 0.02s.  Total: 1.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-bavvayrb62cqx4zkstaqrcx36zb2elm3
==> Installing parmetis-4.0.3-me2calh2xfqmaaj663xb2fffzjnh2ueb [75/94]
==> No binary for parmetis-4.0.3-me2calh2xfqmaaj663xb2fffzjnh2ueb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-me2calh2xfqmaaj663xb2fffzjnh2ueb
  Stage: 0.06s.  Cmake: 0.27s.  Build: 1.17s.  Install: 0.06s.  Post-install: 0.03s.  Total: 1.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-me2calh2xfqmaaj663xb2fffzjnh2ueb
==> Installing Tpmumps-3.0.4-n7essp2tyuaghoibwdqhd2sh62mekass [76/94]
==> No binary for Tpmumps-3.0.4-n7essp2tyuaghoibwdqhd2sh62mekass found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-n7essp2tyuaghoibwdqhd2sh62mekass
  Stage: 1.28s.  Autoreconf: 1.16s.  Configure: 2.20s.  Build: 11.63s.  Install: 0.08s.  Post-install: 0.02s.  Total: 16.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-n7essp2tyuaghoibwdqhd2sh62mekass
==> Installing py-wheel-0.41.2-gsok6td3tckvm3pukixel2xbfpxycxd3 [77/94]
==> No binary for py-wheel-0.41.2-gsok6td3tckvm3pukixel2xbfpxycxd3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-gsok6td3tckvm3pukixel2xbfpxycxd3
  Stage: 0.00s.  Install: 0.31s.  Post-install: 0.03s.  Total: 0.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-gsok6td3tckvm3pukixel2xbfpxycxd3
==> Installing py-setuptools-75.8.0-d4c6aj2tnscaladfbwxbrfvbkpwynb4o [78/94]
==> No binary for py-setuptools-75.8.0-d4c6aj2tnscaladfbwxbrfvbkpwynb4o found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e3/e3982f444617239225d675215d51f6ba05f845d4eec313da4418fdbb56fb27e3.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-75.8.0-d4c6aj2tnscaladfbwxbrfvbkpwynb4o
  Stage: 0.01s.  Install: 0.81s.  Post-install: 0.14s.  Total: 1.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-setuptools-75.8.0-d4c6aj2tnscaladfbwxbrfvbkpwynb4o
==> Installing matio-1.5.26-roudpdlsh3el2xrygqakjov25yyktpg3 [79/94]
==> No binary for matio-1.5.26-roudpdlsh3el2xrygqakjov25yyktpg3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-roudpdlsh3el2xrygqakjov25yyktpg3
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 3.78s.  Build: 14.48s.  Install: 0.12s.  Post-install: 0.04s.  Total: 18.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/matio-1.5.26-roudpdlsh3el2xrygqakjov25yyktpg3
==> Installing cgns-4.5.0-3xgozgfs5bqvechixhjtt5wrmfiuq6th [80/94]
==> No binary for cgns-4.5.0-3xgozgfs5bqvechixhjtt5wrmfiuq6th found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c72355219318755ba0a8646a8e56ee1c138cf909c1d738d258d2774fa4b529e9.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.5.0-3xgozgfs5bqvechixhjtt5wrmfiuq6th
  Stage: 0.03s.  Cmake: 1.11s.  Build: 26.74s.  Install: 0.09s.  Post-install: 0.04s.  Total: 28.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.5.0-3xgozgfs5bqvechixhjtt5wrmfiuq6th
==> Installing netcdf-c-4.9.2-mznh4dxwzeqsqr6cezbo6csixhxf4364 [81/94]
==> No binary for netcdf-c-4.9.2-mznh4dxwzeqsqr6cezbo6csixhxf4364 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-mznh4dxwzeqsqr6cezbo6csixhxf4364
  Stage: 0.21s.  Autoreconf: 0.00s.  Configure: 9.22s.  Build: 11.03s.  Install: 0.60s.  Post-install: 0.04s.  Total: 21.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mznh4dxwzeqsqr6cezbo6csixhxf4364
==> Installing ipopt-3.14.5-c4db3rforhmr6smmpjy44bpdsmxqpbhb [82/94]
==> No binary for ipopt-3.14.5-c4db3rforhmr6smmpjy44bpdsmxqpbhb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-c4db3rforhmr6smmpjy44bpdsmxqpbhb
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 4.24s.  Build: 1m 33.53s.  Install: 0.48s.  Post-install: 0.03s.  Total: 1m 38.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-c4db3rforhmr6smmpjy44bpdsmxqpbhb
==> Installing py-flit-core-3.9.0-sp4ttgcztcuhfuo5ugz3rfhjupqbpx36 [83/94]
==> No binary for py-flit-core-3.9.0-sp4ttgcztcuhfuo5ugz3rfhjupqbpx36 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-sp4ttgcztcuhfuo5ugz3rfhjupqbpx36
  Stage: 0.01s.  Install: 0.50s.  Post-install: 0.04s.  Total: 0.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-sp4ttgcztcuhfuo5ugz3rfhjupqbpx36
==> Installing py-cython-3.0.11-75w3m5wrdm4uay56lvyg2ue6hxxlcdwm [84/94]
==> No binary for py-cython-3.0.11-75w3m5wrdm4uay56lvyg2ue6hxxlcdwm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-75w3m5wrdm4uay56lvyg2ue6hxxlcdwm
  Stage: 0.05s.  Install: 2m 31.53s.  Post-install: 0.12s.  Total: 2m 31.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-cython-3.0.11-75w3m5wrdm4uay56lvyg2ue6hxxlcdwm
==> Installing meson-1.5.1-ys2mvqwjteicwi45oxctqthkmgq7nacd [85/94]
==> No binary for meson-1.5.1-ys2mvqwjteicwi45oxctqthkmgq7nacd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-ys2mvqwjteicwi45oxctqthkmgq7nacd
  Stage: 0.10s.  Install: 1.44s.  Post-install: 0.09s.  Total: 1.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/meson-1.5.1-ys2mvqwjteicwi45oxctqthkmgq7nacd
==> Installing trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4 [86/94]
==> No binary for trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wtz54yifc76vho4ce3sfnbkypiqp4ees/bin/make' '-j16'

6 errors found in build log:
     3654    [ 25%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_n_node_num_map.c.o
     3655    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nk
             vt/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6
             oa3g -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3g
             tz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-v
             w6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mznh4dxwzeqsq
             r6cezbo6csixhxf4364/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-5pp5ooxfo5mznso7cogu24axkkr5goz5/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_n_node_num_map.c.o -MF CMakeFiles/e
             xodus.dir/src/deprecated/ex_put_n_node_num_map.c.o.d -o CMakeFiles
             /exodus.dir/src/deprecated/ex_put_n_node_num_map.c.o -c /tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhh
             ihwhfdm4/spack-src/packages/seacas/libraries/exodus/src/deprecated
             /ex_put_n_node_num_map.c
     3656    [ 25%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_n_node_set.c.o
     3657    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nk
             vt/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6
             oa3g -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3g
             tz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-v
             w6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mznh4dxwzeqsq
             r6cezbo6csixhxf4364/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-5pp5ooxfo5mznso7cogu24axkkr5goz5/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_n_node_set.c.o -MF CMakeFiles/exodu
             s.dir/src/deprecated/ex_put_n_node_set.c.o.d -o CMakeFiles/exodus.
             dir/src/deprecated/ex_put_n_node_set.c.o -c /tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spa
             ck-src/packages/seacas/libraries/exodus/src/deprecated/ex_put_n_no
             de_set.c
     3658    In file included from /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/boost-1.87.0-tv4atehxarozpuenqqqg4
             ytp6u44wen2/include/boost/math/special_functions/ellint_rj.hpp:22,
     3659                     from /tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/pamgen
             /rtcompiler/Registrar.C:14:
  >> 3660    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/boost-1.87.0-tv4atehxarozpuenqqqg4ytp6u44wen2/include/bo
             ost/math/tools/config.hpp:683:10: fatal error: cuda/std/array: No 
             such file or directory
     3661      683 | #include <cuda/std/array>
     3662          |          ^~~~~~~~~~~~~~~~
     3663    compilation terminated.
  >> 3664    make[2]: *** [packages/pamgen/src/CMakeFiles/pamgen.dir/build.make
             :558: packages/pamgen/src/CMakeFiles/pamgen.dir/__/rtcompiler/Regi
             strar.C.o] Error 1
     3665    make[2]: *** Waiting for unfinished jobs....
     3666    [ 25%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_n_node_set_df.c.o
     3667    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/librarie
             s/exodus && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nk
             vt/bin/mpicc -Dexodus_EXPORTS -I/tmp/hansen/spack-stage/spack-stag
             e-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6
             oa3g -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3g
             tz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-v
             w6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seaca
             s/libraries/exodus -isystem /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mznh4dxwzeqsq
             r6cezbo6csixhxf4364/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             4.0-5pp5ooxfo5mznso7cogu24axkkr5goz5/include -O2 -g -DNDEBUG -std=
             gnu99 -fPIC -MD -MT packages/seacas/libraries/exodus/CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_n_node_set_df.c.o -MF CMakeFiles/ex
             odus.dir/src/deprecated/ex_put_n_node_set_df.c.o.d -o CMakeFiles/e
             xodus.dir/src/deprecated/ex_put_n_node_set_df.c.o -c /tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihw
             hfdm4/spack-src/packages/seacas/libraries/exodus/src/deprecated/ex
             _put_n_node_set_df.c
     3668    [ 25%] Building C object packages/zoltan/src/CMakeFiles/zoltan.dir
             /timer/timer_params.c.o
     3669    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/zoltan/src && /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nkvt/bin/mpicc 
             -Dzoltan_EXPORTS -I/tmp/hansen/spack-stage/spack-stage-trilinos-15
             .0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2
             rkhhihwhfdm4/spack-build-vw6oa3g/packages/zoltan/src -I/tmp/hansen
             /spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhi
             hwhfdm4/spack-src/packages/zoltan/src/include -I/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4
             /spack-src/packages/zoltan/src/all -I/tmp/hansen/spack-stage/spack
             -stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/
             packages/zoltan/src/coloring -I/tmp/hansen/spack-stage/spack-stage
             -trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packag
             es/zoltan/src/graph -I/tmp/hansen/spack-stage/spack-stage-trilinos
             -15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/zoltan
             /src/ha -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6o
             a3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/zoltan/src/hier -I
             /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk
             6umwb2rkhhihwhfdm4/spack-src/packages/zoltan/src/hsfc -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhh
             ihwhfdm4/spack-src/packages/zoltan/src/lb -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spa
             ck-src/packages/zoltan/src/matrix -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/p
             ackages/zoltan/src/order -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/z
             oltan/src/par -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.
             0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/zoltan/src/p
             arams -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3
             gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/zoltan/src/tpls -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6u
             mwb2rkhhihwhfdm4/spack-src/packages/zoltan/src/phg -I/tmp/hansen/s
             pack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihw
             hfdm4/spack-src/packages/zoltan/src/rcb -I/tmp/hansen/spack-stage/
             spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack
             -src/packages/zoltan/src/reftree -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/pa
             ckages/zoltan/src/simple -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/z
             oltan/src/timer -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.
             0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/zoltan/src
             /Utilities/Communication -I/tmp/hansen/spack-stage/spack-stage-tri
             linos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/z
             oltan/src/Utilities/DDirectory -I/tmp/hansen/spack-stage/spack-sta
             ge-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/pack
             ages/zoltan/src/Utilities/Timer -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/pac
             kages/zoltan/src/Utilities/shared -I/tmp/hansen/spack-stage/spack-
             stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/p
             ackages/zoltan/src/zz -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-an6ricohkbpou
             y3o5laq7hhwozpptr6i/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-me2c
             alh2xfqmaaj663xb2fffzjnh2ueb/include -isystem /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1
             -63utpome7tabvjhfpeiy6svupkj22cnz/include -O2 -g -DNDEBUG -fPIC -M
             D -MT packages/zoltan/src/CMakeFiles/zoltan.dir/timer/timer_params
             .c.o -MF CMakeFiles/zoltan.dir/timer/timer_params.c.o.d -o CMakeFi
             les/zoltan.dir/timer/timer_params.c.o -c /tmp/hansen/spack-stage/s
             pack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-
             src/packages/zoltan/src/timer/timer_params.c
     3670    [ 25%] Building C object packages/seacas/libraries/exodus/CMakeFil
             es/exodus.dir/src/deprecated/ex_put_n_one_attr.c.o

     ...

     3930    [ 27%] Building CXX object packages/seacas/applications/conjoin/CM
             akeFiles/conjoin.dir/Conjoin.C.o
     3931    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/applicat
             ions/conjoin && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl
             44nkvt/bin/mpic++  -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umw
             b2rkhhihwhfdm4/spack-src/packages/seacas/applications/conjoin -I/t
             mp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6u
             mwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries/exodus/includ
             e -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4
             itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/librari
             es/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw
             6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries
             /suplib_c -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw
             6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries
             /suplib_cpp -isystem /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mznh4dxwzeqsqr6cezbo
             6csixhxf4364/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-5pp
             5ooxfo5mznso7cogu24axkkr5goz5/include -march=skylake-avx512 -mtune
             =skylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch
             =sm_86  -O2 -g -DNDEBUG -std=c++17 -MD -MT packages/seacas/applica
             tions/conjoin/CMakeFiles/conjoin.dir/Conjoin.C.o -MF CMakeFiles/co
             njoin.dir/Conjoin.C.o.d -o CMakeFiles/conjoin.dir/Conjoin.C.o -c /
             tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6
             umwb2rkhhihwhfdm4/spack-src/packages/seacas/applications/conjoin/C
             onjoin.C
     3932    [ 27%] Linking CXX shared library libkokkoscore.so
     3933    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/kokkos/core/src
              && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/cmake-3.31.5-zz2ab5dgj7yna36mvwc3d6kdifpgfwqg/bin/cm
             ake -E cmake_link_script CMakeFiles/kokkoscore.dir/link.txt --verb
             ose=1
     3934    nvlink fatal   : Could not open input file '/usr/lib/x86_64-linux-
             gnu/librt.a'
     3935    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nkvt/bin/mpic+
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
             2.11.1-cxirxffis6xp23wungis3twgdltyp4z5/lib:::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::: /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-o5ac
             zqkjaluguypggka7nellc6kb7phe/lib64/libcufft.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6
             .2-o5aczqkjaluguypggka7nellc6kb7phe/lib64/libcublas.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c
             uda-11.6.2-o5aczqkjaluguypggka7nellc6kb7phe/lib64/libcublasLt.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/cuda-11.6.2-o5aczqkjaluguypggka7nellc6kb7phe/lib64/libcul
             ibos.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascad
             elake/gcc-11.4.0/cuda-11.6.2-o5aczqkjaluguypggka7nellc6kb7phe/lib6
             4/libcudart.so -ldl /usr/lib/x86_64-linux-gnu/librt.a /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hw
             loc-2.11.1-cxirxffis6xp23wungis3twgdltyp4z5/lib/libhwloc.so /usr/l
             ib/x86_64-linux-gnu/libdl.a
  >> 3936    make[2]: *** [packages/kokkos/core/src/CMakeFiles/kokkoscore.dir/b
             uild.make:448: packages/kokkos/core/src/libkokkoscore.so.15.0] Err
             or 1
     3937    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g
             '
  >> 3938    make[1]: *** [CMakeFiles/Makefile2:6590: packages/kokkos/core/src/
             CMakeFiles/kokkoscore.dir/all] Error 2
     3939    make[1]: *** Waiting for unfinished jobs....
     3940    [ 27%] Building CXX object packages/seacas/libraries/aprepro_lib/C
             MakeFiles/aprepro_lib.dir/apr_init.cc.o
     3941    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/librarie
             s/aprepro_lib && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4g
             l44nkvt/bin/mpic++ -DEXODUS_SUPPORT -Daprepro_lib_EXPORTS -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2
             rkhhihwhfdm4/spack-build-vw6oa3g -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/pa
             ckages/seacas/libraries/aprepro_lib -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src
             /packages/seacas/libraries/exodus/include -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spa
             ck-build-vw6oa3g/packages/seacas/libraries/exodus -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4
             .0/netcdf-c-4.9.2-mznh4dxwzeqsqr6cezbo6csixhxf4364/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/parallel-netcdf-1.14.0-5pp5ooxfo5mznso7cogu24axkkr5goz
             5/include -march=skylake-avx512 -mtune=skylake-avx512  -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -std
             =c++17 -fPIC -MD -MT packages/seacas/libraries/aprepro_lib/CMakeFi
             les/aprepro_lib.dir/apr_init.cc.o -MF CMakeFiles/aprepro_lib.dir/a
             pr_init.cc.o.d -o CMakeFiles/aprepro_lib.dir/apr_init.cc.o -c /tmp
             /hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umw
             b2rkhhihwhfdm4/spack-src/packages/seacas/libraries/aprepro_lib/apr
             _init.cc
     3942    [ 27%] Building CXX object packages/seacas/applications/epu/CMakeF
             iles/pepu.dir/EP_SystemInterface.C.o
     3943    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nk
             vt/bin/mpic++ -DSEACAS_HAVE_MPI -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-v
             w6oa3g -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa
             3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/applications
             /epu -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3g
             tz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-v
             w6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seaca
             s/libraries/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/
             libraries/suplib_c -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/
             libraries/suplib_cpp -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mznh4dxwzeq
             sqr6cezbo6csixhxf4364/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1
             .14.0-5pp5ooxfo5mznso7cogu24axkkr5goz5/include -march=skylake-avx5
             12 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures-t
             his -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -MD -MT packages/seaca
             s/applications/epu/CMakeFiles/pepu.dir/EP_SystemInterface.C.o -MF 
             CMakeFiles/pepu.dir/EP_SystemInterface.C.o.d -o CMakeFiles/pepu.di
             r/EP_SystemInterface.C.o -c /tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/
             seacas/applications/epu/EP_SystemInterface.C
     3944    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g
             '
  >> 3945    make[1]: *** [CMakeFiles/Makefile2:9020: packages/pamgen/src/CMake
             Files/pamgen.dir/all] Error 2
     3946    [ 27%] Building CXX object packages/seacas/applications/epu/CMakeF
             iles/epu.dir/epu.C.o
     3947    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nk
             vt/bin/mpic++  -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0
             .0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g -I/tmp/han
             sen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rk
             hhihwhfdm4/spack-src/packages/seacas/applications/epu -I/tmp/hanse
             n/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhh
             ihwhfdm4/spack-src/packages/seacas/libraries/exodus/include -I/tmp
             /hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umw
             b2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/libraries/exodu
             s -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4
             itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries/suplib_
             c -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4
             itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries/suplib_
             cpp -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mznh4dxwzeqsqr6cezbo6csixhxf
             4364/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-5pp5ooxfo5m
             znso7cogu24axkkr5goz5/include -march=skylake-avx512 -mtune=skylake
             -avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_86  
             -O2 -g -DNDEBUG -std=c++17 -MD -MT packages/seacas/applications/ep
             u/CMakeFiles/epu.dir/epu.C.o -MF CMakeFiles/epu.dir/epu.C.o.d -o C
             MakeFiles/epu.dir/epu.C.o -c /tmp/hansen/spack-stage/spack-stage-t
             rilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages
             /seacas/applications/epu/epu.C
     3948    [ 27%] Building CXX object packages/seacas/libraries/aprepro_lib/C
             MakeFiles/aprepro_lib.dir/apr_builtin.cc.o
     3949    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/librarie
             s/aprepro_lib && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4g
             l44nkvt/bin/mpic++ -DEXODUS_SUPPORT -Daprepro_lib_EXPORTS -I/tmp/h
             ansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2
             rkhhihwhfdm4/spack-build-vw6oa3g -I/tmp/hansen/spack-stage/spack-s
             tage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/pa
             ckages/seacas/libraries/aprepro_lib -I/tmp/hansen/spack-stage/spac
             k-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src
             /packages/seacas/libraries/exodus/include -I/tmp/hansen/spack-stag
             e/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spa
             ck-build-vw6oa3g/packages/seacas/libraries/exodus -isystem /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4
             .0/netcdf-c-4.9.2-mznh4dxwzeqsqr6cezbo6csixhxf4364/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/parallel-netcdf-1.14.0-5pp5ooxfo5mznso7cogu24axkkr5goz
             5/include -march=skylake-avx512 -mtune=skylake-avx512  -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -std
             =c++17 -fPIC -MD -MT packages/seacas/libraries/aprepro_lib/CMakeFi
             les/aprepro_lib.dir/apr_builtin.cc.o -MF CMakeFiles/aprepro_lib.di
             r/apr_builtin.cc.o.d -o CMakeFiles/aprepro_lib.dir/apr_builtin.cc.
             o -c /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz
             4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries/aprepr
             o_lib/apr_builtin.cc
     3950    [ 27%] Building CXX object packages/seacas/applications/epu/CMakeF
             iles/pepu.dir/pepu.C.o
     3951    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nk
             vt/bin/mpic++ -DSEACAS_HAVE_MPI -I/tmp/hansen/spack-stage/spack-st
             age-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-v
             w6oa3g -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa
             3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/applications
             /epu -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3g
             tz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/libraries/exod
             us/include -I/tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-v
             w6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seaca
             s/libraries/exodus -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/
             libraries/suplib_c -I/tmp/hansen/spack-stage/spack-stage-trilinos-
             15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-src/packages/seacas/
             libraries/suplib_cpp -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-mznh4dxwzeq
             sqr6cezbo6csixhxf4364/include -isystem /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1
             .14.0-5pp5ooxfo5mznso7cogu24axkkr5goz5/include -march=skylake-avx5
             12 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures-t
             his -arch=sm_86  -O2 -g -DNDEBUG -std=c++17 -MD -MT packages/seaca
             s/applications/epu/CMakeFiles/pepu.dir/pepu.C.o -MF CMakeFiles/pep
             u.dir/pepu.C.o.d -o CMakeFiles/pepu.dir/pepu.C.o -c /tmp/hansen/sp
             ack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwh
             fdm4/spack-src/packages/seacas/applications/epu/pepu.C

     ...

     4022    [ 27%] Linking CXX executable pepu
     4023    cd /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4i
             trk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/applicat
             ions/epu && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/cmake-3.31.5-zz2ab5dgj7yna36mvwc3d6kdifpgfwq
             g/bin/cmake -E cmake_link_script CMakeFiles/pepu.dir/link.txt --ve
             rbose=1
     4024    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.6-z2h3niy7x2btfvdigbz7dtu4gl44nkvt/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86  -O2 -g -DNDEBUG -Wl,--depen
             dency-file=CMakeFiles/pepu.dir/link.d CMakeFiles/pepu.dir/EP_Exodu
             sFile.C.o CMakeFiles/pepu.dir/EP_Internals.C.o CMakeFiles/pepu.dir
             /EP_ParallelDisks.C.o CMakeFiles/pepu.dir/EP_SystemInterface.C.o C
             MakeFiles/pepu.dir/pepu.C.o -o pepu  -Wl,-rpath,/tmp/hansen/spack-
             stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4
             /spack-build-vw6oa3g/packages/seacas/libraries/exodus:/projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ne
             tcdf-c-4.9.2-mznh4dxwzeqsqr6cezbo6csixhxf4364/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parall
             el-netcdf-1.14.0-5pp5ooxfo5mznso7cogu24axkkr5goz5/lib:/tmp/hansen/
             spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhih
             whfdm4/spack-build-vw6oa3g/packages/seacas/libraries/suplib_c:/tmp
             /hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umw
             b2rkhhihwhfdm4/spack-build-vw6oa3g/packages/seacas/libraries/supli
             b_cpp: ../../libraries/exodus/libexodus.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c
             -4.9.2-mznh4dxwzeqsqr6cezbo6csixhxf4364/lib/libnetcdf.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0
             /parallel-netcdf-1.14.0-5pp5ooxfo5mznso7cogu24axkkr5goz5/lib/libpn
             etcdf.so ../../libraries/suplib_c/libsuplib_c.so.15.0 ../../librar
             ies/suplib_cpp/libsuplib_cpp.so.15.0
     4025    make[2]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g
             '
     4026    [ 27%] Built target pepu
     4027    make[1]: Leaving directory '/tmp/hansen/spack-stage/spack-stage-tr
             ilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-vw6oa3g
             '
  >> 4028    make: *** [Makefile:169: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4/spack-build-out.txt

==> Warning: Skipping build of platoengine-develop-ltwcbsn3tnrqgmcx6cjbfgcizxfuqlrs since trilinos-15.0.0-vw6oa3gtz4itrk6umwb2rkhhihwhfdm4 failed
==> Warning: Skipping build of platoanalyze-develop-eaesklubbtmsnreqt42t4k2fbru7hsos since platoengine-develop-ltwcbsn3tnrqgmcx6cjbfgcizxfuqlrs failed
==> Warning: Skipping build of morphormtests-main-5ncud2ctv6mlfph5tmne376p6tduo3et since platoanalyze-develop-eaesklubbtmsnreqt42t4k2fbru7hsos failed
==> Installing py-packaging-24.2-l4gpz3mycdk5y2o7cvyldvmzkislel3y [87/94]
==> No binary for py-packaging-24.2-l4gpz3mycdk5y2o7cvyldvmzkislel3y found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-l4gpz3mycdk5y2o7cvyldvmzkislel3y
  Stage: 0.01s.  Install: 0.47s.  Post-install: 0.02s.  Total: 0.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-packaging-24.2-l4gpz3mycdk5y2o7cvyldvmzkislel3y
==> Installing py-pyproject-metadata-0.7.1-2sugw6fsljxv3j5uohh27alavjgjion6 [88/94]
==> No binary for py-pyproject-metadata-0.7.1-2sugw6fsljxv3j5uohh27alavjgjion6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-2sugw6fsljxv3j5uohh27alavjgjion6
  Stage: 0.01s.  Install: 0.60s.  Post-install: 0.02s.  Total: 0.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-2sugw6fsljxv3j5uohh27alavjgjion6
==> Installing py-meson-python-0.16.0-ma6jatjmc3ujkcnmfwrkcofrmd57pwjc [89/94]
==> No binary for py-meson-python-0.16.0-ma6jatjmc3ujkcnmfwrkcofrmd57pwjc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-ma6jatjmc3ujkcnmfwrkcofrmd57pwjc
  Stage: 0.01s.  Install: 0.92s.  Post-install: 0.02s.  Total: 1.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-ma6jatjmc3ujkcnmfwrkcofrmd57pwjc
==> Installing py-numpy-2.2.2-mgxakcxqmcapjujogjseagk222776eqt [90/94]
==> No binary for py-numpy-2.2.2-mgxakcxqmcapjujogjseagk222776eqt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ed/ed6906f61834d687738d25988ae117683705636936cc605be0bb208b23df4d8f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.2-mgxakcxqmcapjujogjseagk222776eqt
  Stage: 0.26s.  Install: 43.38s.  Post-install: 0.26s.  Total: 43.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-numpy-2.2.2-mgxakcxqmcapjujogjseagk222776eqt
==> Installing nlopt-2.9.1-pegt75q4qxci6x3o6astd4sa442l46lc [91/94]
==> No binary for nlopt-2.9.1-pegt75q4qxci6x3o6astd4sa442l46lc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-pegt75q4qxci6x3o6astd4sa442l46lc
  Stage: 0.02s.  Cmake: 1.46s.  Build: 5.35s.  Install: 0.05s.  Post-install: 0.04s.  Total: 6.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nlopt-2.9.1-pegt75q4qxci6x3o6astd4sa442l46lc
==> Error: morphormtests-main-5ncud2ctv6mlfph5tmne376p6tduo3et: Package was not installed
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
